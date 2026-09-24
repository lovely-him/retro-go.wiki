# 03 运行时架构

> **本篇目标**:读完你能说清楚"在 launcher 里选中一个 ROM 按下 A 之后,设备到底发生了什么",以及 app 之间是怎么传递信息的。
>
> **前置知识**:读完 [01 项目总览](Guide-01-Overview),知道有 5 个独立 app。
>
> **对应上游文档**:上游没有专门讲这块的文档,只能读 `rg_system.c`。本篇是对它的梳理。

---

## 一句话结论

> **切换 app 不是函数调用,而是"改启动分区 + 重启设备"。**
>
> 从 launcher 进入一个游戏,设备会**完整重启一次**;从游戏退回 launcher,再重启一次。

第一次听到这个设计的人通常觉得难以接受 —— 但这在 ESP32 上是合理甚至唯一的选择。下面解释为什么。

---

## 第一层理解:为什么必须重启

| 约束 | 后果 |
|---|---|
| **没有 MMU** | 无法做进程隔离,一个 app 崩溃会带崩整个系统 |
| **内部 SRAM 只有 520 KB** | 装不下"launcher + 一个模拟器核心"同时驻留 |
| **核心需要大块连续内存** | snes9x、gwenesis 的工作集是几百 KB 级别,且要求连续 |
| **FreeRTOS 无卸载机制** | 一个 app 初始化过的驱动、任务、堆分配,没有干净的办法全部撤销 |

所以 retro-go 的做法是:**每次只让一个 app 活着**,切换时彻底重启,把内存和驱动状态归零。

这也解释了 [02 构建系统](Guide-02-BuildSystem) 里那个设计 —— 为什么每个 app 是独立固件、烧在独立分区。**分区布局不是存储优化,它就是运行时的"进程模型"。**

> **注意:** 重启很快。ESP32 从复位到 `app_main` 大约几百毫秒,加上核心初始化和 ROM 加载,用户感知是"一两秒的过渡动画",不是 PC 那种重启。launcher 有专门的 boot screen 掩盖这个过程。

---

## 第二层理解:切换的完整机制

核心函数是 `rg_system.c` 里的 `update_boot_config()`,以及公开的 `rg_system_switch_app()`。

### 四步流程

```
① 写启动配置到 NVS
   rg_settings_set_string(NS_BOOT, SETTING_BOOT_NAME, name)
   rg_settings_set_string(NS_BOOT, SETTING_BOOT_ARGS, args)
   rg_settings_set_number(NS_BOOT, SETTING_BOOT_FLAGS, flags)
   rg_settings_commit()
        |
        v
② 设置下次启动的分区
   esp_ota_set_boot_partition(
       esp_partition_find_first(ESP_PARTITION_TYPE_APP,
                                ESP_PARTITION_SUBTYPE_ANY, partition))
        |
        v
③ 重启
   esp_restart()
        |
        v
④ 新 app 启动后读回配置
   rg_system_init() -> 填充 rg_app_t
```

### 关键代码

`rg_system.c:130-156`:

```c
    {
        rg_settings_set_string(NS_BOOT, SETTING_BOOT_NAME, name);
        rg_settings_set_string(NS_BOOT, SETTING_BOOT_ARGS, args);
        rg_settings_set_number(NS_BOOT, SETTING_BOOT_FLAGS, flags);
        rg_settings_commit();
    }
    else
    {
        rg_storage_delete(RG_BASE_PATH_CONFIG "/boot.json");
    }
#if defined(ESP_PLATFORM)
    // Check if the OTA settings are already correct, and if so do not call esp_ota_set_boot_partition
    // This is simply to avoid an unecessary flash write...
    const esp_partition_t *current = esp_ota_get_boot_partition();
    if (partition && (!current || strncmp(current->label, partition, 16) != 0))
    {
        esp_err_t err = esp_ota_set_boot_partition(esp_partition_find_first(
                ESP_PARTITION_TYPE_APP, ESP_PARTITION_SUBTYPE_ANY, partition));
        if (err != ESP_OK)
        {
            RG_LOGE("esp_ota_set_boot_partition returned 0x%02X!", err);
            return false;
        }
    }
#endif
```

**注意那段注释和 `strncmp` 判断** —— 作者刻意检查"当前启动分区是否已经是目标",如果是就跳过写入。

> 原文:Check if the OTA settings are already correct, and if so do not call `esp_ota_set_boot_partition`. This is simply to avoid an unecessary flash write...
>
> 译:检查 OTA 设置是否已经正确,如果正确就不调用 `esp_ota_set_boot_partition`。这只是为了避免一次不必要的 flash 写入……

为什么在意这一次写入?因为 **flash 擦写有寿命**。每次切换 app 都写一次 `otadata` 分区,长期玩下来会累积。游戏退出回 launcher、launcher 再进游戏,一次游玩就是两次写入 —— 这个优化把它降到只在真正需要时写。

### 分区是按"名字"找的

`esp_partition_find_first(..., partition)` 里的 `partition` 是**分区标签字符串**,比如 `"retro-core"`、`"launcher"`、`"prboom-go"`。

这些标签来自打包时 `mkfw.py` 写进镜像的分区表(见 [02 构建系统](Guide-02-BuildSystem))。**所以 `PROJECT_APPS` 字典的 key 不只是构建时的标识,它就是运行时的分区名** —— 改了它,已烧录设备上的 app 就找不到了。

### 公开 API

```c
void rg_system_switch_app(const char *part, const char *name,
                          const char *args, uint32_t flags) __attribute__((noreturn));
bool rg_system_have_app(const char *app);
void rg_system_exit(void)      __attribute__((noreturn));   // 退回 launcher
void rg_system_restart(void)   __attribute__((noreturn));   // 重启当前 app
void rg_system_shutdown(void)  __attribute__((noreturn));
void rg_system_sleep(void)     __attribute__((noreturn));
```

`__attribute__((noreturn))` 是个有用的信号:**这些函数不会返回**,调用后不需要写清理代码。

`rg_system_have_app()` 让 launcher 能判断"这个 app 到底烧进设备没有"。这很重要 —— 用户可能只烧了 `launcher retro-core` 两个 app(见 [构建指南(译)](Doc-BUILDING) 的裁剪构建),launcher 就不能显示 DOOM 的入口。

### 预定义的分区常量

`components/retro-go/config.h`:

```c
#ifndef RG_APP_LAUNCHER
#define RG_APP_LAUNCHER "launcher"
#endif

#ifndef RG_APP_FACTORY
#define RG_APP_FACTORY NULL
#endif
```

`RG_APP_FACTORY` 是 `NULL` —— 表示 factory 分区,在 ODROID-GO 那类设备上指向出厂固件。

---

## 第三层理解:`rg_app_t` —— app 之间唯一的信息载体

重启会清空所有内存。那 launcher 怎么告诉模拟器"要跑哪个 ROM"?

答案是:**通过 NVS,在重启前写、重启后读**,读出来的东西装进 `rg_app_t`。

`rg_system.h:162-190`,完整字段:

```c
typedef struct
{
    const char *name;          // app 名,如 "retro-core"
    const char *version;       // 版本,来自 -DRG_PROJECT_VER
    const char *buildDate;
    const char *buildInfo;
    const char *configNs;      // 关键:配置命名空间,retro-core 靠它决定跑哪个系统
    const char *bootArgs;      // 启动参数
    uint32_t bootFlags;        // 启动标志(如"继续上次进度")
    uint32_t indicatorsMask;
    float speed;               // 运行速度(加速/慢放)
    int sampleRate;            // 音频采样率
    int tickRate;              // 逻辑帧率
    int frameTime;
    int frameskip;
    int overclock;
    int tickTimeout;
    bool lowMemoryMode;
    bool enWatchdog;
    bool isColdBoot;           // 是冷启动还是从别的 app 切过来
    bool isLauncher;           // 当前是 launcher 吗
    bool isRelease;
    int logLevel;
    int saveSlot;              // 存档槽
    const char *romPath;       // ROM 完整路径
    rg_handlers_t handlers;    // port 文件注册的回调
    bool initialized;
} rg_app_t;
```

获取方式:

```c
rg_app_t *app = rg_system_init(AUDIO_SAMPLE_RATE, &handlers, NULL);
// 或稍后
rg_app_t *app = rg_system_get_app();
```

### `configNs` 是怎么让一个 bin 跑 8 个系统的

这是整个设计里最巧的一环。回看 `retro-core/main/main.c`(全文 33 行):

```c
void app_main(void)
{
    rg_app_t *app = rg_system_init(AUDIO_SAMPLE_RATE, NULL, NULL);
    RG_LOGI("configNs=%s", app->configNs);

    if (strcmp(app->configNs, "gbc") == 0 || strcmp(app->configNs, "gb") == 0)
        gbc_main();
    else if (strcmp(app->configNs, "nes") == 0)  nes_main();
    else if (strcmp(app->configNs, "pce") == 0)  pce_main();
    else if (strcmp(app->configNs, "sms") == 0)  sms_main();
    else if (strcmp(app->configNs, "gg")  == 0)  sms_main();
    else if (strcmp(app->configNs, "col") == 0)  sms_main();
    else if (strcmp(app->configNs, "gw")  == 0)  gw_main();
    else if (strcmp(app->configNs, "snes")== 0)  snes_main();
    else if (strcmp(app->configNs, "lnx") == 0)  lynx_main();
    else launcher_main();

    RG_PANIC("Never reached");
}
```

`configNs` 同时是:

1. **分发依据** —— 决定调哪个 `xxx_main()`
2. **设置命名空间** —— `rg_settings_get_number(NS_APP, ...)` 读的 NVS 命名空间,所以 NES 的调色板设置和 SNES 的互不干扰
3. **ROM 目录名** —— launcher 按 `configNs` 找 `/sd/roms/<configNs>/`

一个字符串承担三个职责,这是它必须存在的原因。

注意 `sms` / `gg` / `col` 三个都走 `sms_main()` —— **smsplus 核心同时支持这三个系统**,靠 ROM 格式自己区分。

---

## 关键:port 文件与框架的契约是 `rg_handlers_t`

框架不知道任何具体模拟器的事。它通过 9 个回调反过来调用 port 文件。

`rg_system.h:129-140`:

```c
typedef struct
{
    bool (*loadState)(const char *filename);                         // rg_emu_load_state() handler
    bool (*saveState)(const char *filename);                         // rg_emu_save_state() handler
    bool (*reset)(bool hard);                                        // rg_emu_reset() handler
    bool (*screenshot)(const char *filename, int width, int height); // rg_emu_screenshot() handler
    void (*event)(int event, void *data);                            // listen to retro-go system events
    int (*memRead)(int addr);                                        // Used by for cheats and debugging
    int (*memWrite)(int addr, int value);                            // Used by for cheats and debugging
    void (*options)(rg_gui_option_t *dest);                          // Add extra options to rg_gui_options_menu()
    void (*about)(rg_gui_option_t *dest);                            // Add extra options to rg_gui_about_menu()
} rg_handlers_t;
```

| 回调 | 何时被调用 | 是否必需 |
|---|---|---|
| `saveState` / `loadState` | 用户在菜单里存/读即时存档 | 是,否则没有即时存档 |
| `reset` | 用户选"重置",`hard` 区分软/硬复位 | 是 |
| `screenshot` | 存档预览图、手动截图 | 可选 |
| `event` | 系统事件广播,见下表 | 可选 |
| `memRead` / `memWrite` | 金手指与调试 | 可选 |
| `options` | 往游戏内"选项"菜单追加条目 | 可选 |
| `about` | 往"关于"菜单追加条目 | 可选 |

### 系统事件

`rg_system.h:109-128`:

```c
typedef enum
{
    /* Types and masks */
    RG_EVENT_TYPE_SYSTEM  = 0xF10000,
    RG_EVENT_TYPE_POWER   = 0xF20000,
    RG_EVENT_TYPE_NETWORK = 0xF30000,
    RG_EVENT_TYPE_NETPLAY = 0xF40000,
    RG_EVENT_TYPE_MENU    = 0xF50000,
    RG_EVENT_TYPE_MASK    = 0xFF0000,

    /* Events */
    RG_EVENT_UNRESPONSIVE = RG_EVENT_TYPE_SYSTEM | 1,
    RG_EVENT_LOWMEMORY    = RG_EVENT_TYPE_SYSTEM | 2,
    RG_EVENT_REDRAW       = RG_EVENT_TYPE_SYSTEM | 3,
    RG_EVENT_SPEEDUP      = RG_EVENT_TYPE_SYSTEM | 4,
    RG_EVENT_SCREENSHOT   = RG_EVENT_TYPE_SYSTEM | 5,
    RG_EVENT_SHUTDOWN     = RG_EVENT_TYPE_POWER | 1,
    RG_EVENT_SLEEP        = RG_EVENT_TYPE_POWER | 2,
} rg_event_t;
```

事件按 `RG_EVENT_TYPE_MASK` 分类,`event` 回调里可以先判类型再分发。

`RG_EVENT_UNRESPONSIVE` 值得一提:核心卡死时框架会发这个事件,给 port 文件一个自救的机会。

---

## 存档槽机制

`rg_system.h:142-160`:

```c
typedef struct
{
    uint8_t id;
    bool is_used;
    bool is_lastused;
    size_t size;
    time_t mtime;
    char preview[RG_PATH_MAX];   // 预览图路径
    char file[RG_PATH_MAX];      // 存档文件路径
} rg_emu_slot_t;

typedef struct
{
    size_t total;
    size_t used;
    rg_emu_slot_t *lastused;
    rg_emu_slot_t *latest;
    rg_emu_slot_t slots[];       // 柔性数组
} rg_emu_states_t;
```

框架负责枚举槽位、管理 `is_lastused`、生成预览图路径;**port 文件只需要实现 `saveState` / `loadState` 两个函数**,把状态写进指定路径即可。

这是"框架做通用逻辑、port 只做核心相关部分"分工的典型例子。

---

## 完整时序:从选中 ROM 到游戏运行

```
用户在 launcher 里选中 /sd/roms/nes/Super Mario.nes,按 A
        |
        +-- launcher 检查扩展名 -> 系统 = nes -> 目标 app = retro-core
        +-- rg_system_have_app("retro-core") -> 确认已烧录
        +-- rg_system_switch_app("retro-core", "nes", romPath, flags)
        |     +-- NVS 写入 boot name / args / flags
        |     +-- esp_ota_set_boot_partition(找到 label=="retro-core" 的分区)
        |     +-- esp_restart()                    <- 设备重启
        |
   =====+========================================== 重启边界
        |
        +-- bootloader 读 otadata -> 跳到 retro-core 分区
        +-- app_main()  (retro-core/main/main.c)
        |     +-- rg_system_init() -> 从 NVS 读回配置,填 rg_app_t
        |     |     +-- configNs = "nes", romPath = "/sd/roms/nes/..."
        |     +-- strcmp(configNs,"nes")==0 -> nes_main()
        |
        +-- nes_main()  (retro-core/main/main_nes.c:191)
        |     +-- rg_surface_create(..., RG_PIXEL_PAL565_BE, MEM_FAST) x 2
        |     +-- build_palette()
        |     +-- nofrendo_init(..., &handlers)
        |     +-- 主循环:渲染 -> rg_display_submit() -> rg_audio_submit()
        |
        +-- 用户按 MENU -> 游戏内菜单 -> 选"退出"
              +-- rg_system_exit()
                    +-- update_boot_config(RG_APP_LAUNCHER, ...)   <- rg_system.c:529
                    +-- esp_restart()                              <- 又重启一次
```

**一次完整游玩至少两次重启。** 这就是 retro-go 的"进程模型"。

---

## 异常与恢复路径

`rg_system.c` 里有几条特殊路径:

| 位置 | 行为 | 场景 |
|---|---|---|
| `rg_system.c:344` | `rg_system_switch_app(RG_APP_FACTORY, 0, 0, 0)` | 恢复模式:跳回 factory 分区 |
| `rg_system.c:529` | `update_boot_config(RG_APP_LAUNCHER, ...)` | 正常退出,回 launcher |
| `rg_system.c:903` | `esp_restart()` | 重启当前 app |
| `rg_system.c:912` | `rg_system_switch_app(RG_APP_LAUNCHER, ...)` | 异常兜底,回 launcher |

上游 `README.md` 里提到的"按住 MENU 键开机进恢复模式"就是走第一条。

**崩溃时的行为**:如果打了 `panic-hook` 补丁(见 [02 构建系统](Guide-02-BuildSystem)),panic 字符会先存进 RTC RAM,重启后写到 `/sd/crash.log`。因为启动配置在 NVS 里,重启后设备会**回到崩溃前那个 app** —— 所以 crash.log 能被正确写出。

---

## 动手:观察一次 app 切换

需要硬件。烧录后:

```bash
python rg_tool.py --target=<你的板卡> --port=<PORT> monitor launcher
```

在 launcher 里进一个游戏,串口会看到:

1. launcher 打印切换日志
2. **ESP32 的启动 ROM 信息**(说明确实重启了)
3. `retro-core` 的 `RG_LOGI("configNs=%s", ...)`
4. 核心的初始化日志

退出游戏时反向再来一遍。

**如果没有看到第 2 步的 ROM 启动信息**,说明你的理解或代码有问题 —— 切换必然经过完整重启。

---

## 小结

| 你以为 | 实际 |
|---|---|
| 切换 app 是函数调用 | 是**改启动分区 + `esp_restart()`**,一次游玩至少两次重启 |
| 分区布局只是为了省 flash | 它**就是**运行时的"进程模型" —— 没有 MMU,只能靠重启做隔离 |
| app 之间靠共享内存传数据 | 靠 **NVS**,重启前写、重启后读,装进 `rg_app_t` |
| `retro-core` 里的 8 个系统是编译期选定的 | 是**运行时**靠 `configNs` 字符串分发 |
| 框架知道每个模拟器怎么用 | 框架只认 `rg_handlers_t` 的 9 个回调,完全不知道核心细节 |
| `PROJECT_APPS` 只是构建配置 | 它的 key 就是**运行时的分区标签**,改了会导致已烧录设备找不到 app |

---

## 下一步

- 想知道 `rg_system_init()` 背后那套 `rg_*` 框架怎么组织 → [04 HAL 与 target 机制](Guide-04-HAL-And-Targets)
- 想知道 `rg_display_submit()` 之后像素怎么走到屏幕 → [05 显示管线](Guide-05-DisplayPipeline)
- 想看一个完整的 port 文件怎么写 → [07 模拟器核心](Guide-07-EmulatorCores)
- 术语不清 → [术语表](Glossary)
