# 04 硬件抽象层与 target 机制

> **本篇目标**:读完你能独立为一个新板卡添加 target,知道那三个文件各写什么、哪些宏是必须的、哪些坑一定会踩。
>
> **前置知识**:读完 [01 项目总览](Guide-01-Overview) 和 [02 构建系统](Guide-02-BuildSystem)。
>
> **对应上游文档**:[移植指南(译)](Doc-PORTING) 是操作步骤;本篇解释**机制与约定**,尤其是上游没写清楚的那部分。

---

## 一句话结论

> **一个 target 就是 `components/retro-go/targets/<名字>/` 下的三个文件。建目录等于注册,不用改任何构建脚本。**
>
> 但这套机制建立在三个隐含假设上:**SPI 屏、物理按键、哑 I2S DAC**。硬件不符合假设时,加 target 目录是不够的。

---

## 第一层理解:`rg_*` 框架的分层

`components/retro-go/` 是整个项目的原创价值所在(3.7 MB)。它是一层薄薄的 HAL + 一套 GUI 工具包:

```
      模拟器核心 (nofrendo / gnuboy / snes9x / ...)
                    |
      port 文件 (main_nes.c / main_gbc.c / ...)
                    |
   +----------------+----------------+----------------+
   |                |                |                |
rg_display      rg_audio         rg_input        rg_storage
   |                |                |                |
drivers/        drivers/        6 种输入映射     SDSPI / SDMMC
display/*.h     audio/*.c
   |                |
  面板驱动        I2S / buzzer
```

旁边还有一组不直接对应硬件的模块:

| 模块 | 大小 | 职责 |
|---|---|---|
| `rg_gui.c` | **84 KB** | 对话框、列表、菜单、图片、文本渲染。**整个 UI 都在这里** |
| `rg_system.c` | **47 KB** | 初始化、app 切换、OTA、崩溃处理、内存统计、任务管理 |
| `rg_surface.c` | 14 KB | surface 抽象与像素格式转换 |
| `rg_network.c` | 13 KB | Wi-Fi + HTTP 文件管理器 + netplay |
| `rg_utils.c` | 12 KB | CRC32、文件工具、字符串 |
| `rg_settings.c` | 5.5 KB | NVS 键值读写封装 |
| `rg_i2c.c` | 9.6 KB | I2C 与 GPIO 扩展器 |
| `rg_localization.c` | 1 KB | `_()` 宏的运行时 |
| `translations.h` | 26 KB | 多语言字符串表 |

**读代码的建议入口是头文件而不是 `.c`**:`rg_system.h`(10 KB)、`rg_display.h`、`rg_audio.h`、`rg_input.h` 都是干净的接口定义,加起来不到 30 KB,读完就有全局观。

---

## 第二层理解:target 三件套

### `config.h` —— 用纯宏描述硬件

以 `targets/odroid-go/config.h`(105 行)为例,它是注释最全的一个:

```c
// Target definition
#define RG_TARGET_NAME             "ODROID-GO"

// Storage
#define RG_STORAGE_ROOT             "/sd"
#define RG_STORAGE_SDSPI_HOST       SPI2_HOST
#define RG_STORAGE_SDSPI_SPEED      SDMMC_FREQ_DEFAULT

// Audio
#define RG_AUDIO_USE_INT_DAC        3   // 0 = Disable, 1 = GPIO25, 2 = GPIO26, 3 = Both
#define RG_AUDIO_USE_EXT_DAC        1   // 0 = Disable, 1 = Enable

// Video
#define RG_SCREEN_DRIVER            0   // 0 = ILI9341/ST7789
#define RG_SCREEN_HOST              SPI2_HOST
#define RG_SCREEN_SPEED             SPI_MASTER_FREQ_40M
#define RG_SCREEN_BACKLIGHT         1
#define RG_SCREEN_WIDTH             320
#define RG_SCREEN_HEIGHT            240
#define RG_SCREEN_ROTATE            0
#define RG_SCREEN_VISIBLE_AREA      {0, 0, 0, 0}
#define RG_SCREEN_SAFE_AREA         {0, 0, 0, 0}
#define RG_SCREEN_INIT()   \
    ILI9341_CMD(0xCF, 0x00, 0xc3, 0x30);  \
    ...二十多条寄存器初始化...

// Input
#define RG_GAMEPAD_ADC_MAP {\
    {RG_KEY_UP,    ADC_UNIT_1, ADC_CHANNEL_7, ADC_ATTEN_DB_11, 3072, 4096},\
    {RG_KEY_DOWN,  ADC_UNIT_1, ADC_CHANNEL_7, ADC_ATTEN_DB_11, 1024, 3071},\
    ...
}
#define RG_GAMEPAD_GPIO_MAP {\
    {RG_KEY_SELECT, .num = GPIO_NUM_27, .pullup = 1, .level = 0},\
    {RG_KEY_A,      .num = GPIO_NUM_32, .pullup = 1, .level = 0},\
    ...
}

// Battery
#define RG_BATTERY_DRIVER           1
#define RG_BATTERY_ADC_CHANNEL      ADC_CHANNEL_0
#define RG_BATTERY_CALC_PERCENT(raw) (((raw) * 2.f - 3500.f) / (4200.f - 3500.f) * 100.f)

// 引脚定义
#define RG_GPIO_LCD_MISO / MOSI / CLK / CS / DC / BCKL / RST
#define RG_GPIO_SDSPI_MISO / MOSI / CLK / CS
#define RG_GPIO_SND_I2S_BCK / WS / DATA
#define RG_GPIO_LED                 GPIO_NUM_2

// Updater
#define RG_UPDATER_ENABLE               1
#define RG_UPDATER_APPLICATION          RG_APP_FACTORY
#define RG_UPDATER_DOWNLOAD_LOCATION    RG_STORAGE_ROOT "/odroid/firmware"
```

### `env.py` —— 被 `exec()` 执行的 Python

```python
# This file is injected late into rg_tool.py, you can run arbitrary python code here
IDF_TARGET = "esp32"
FW_FORMAT = "odroid"      # 或 "none" -> 产出 .img
# DEFAULT_APPS = "launcher prboom-go"
```

因为 `rg_tool.py` 用 `exec()` 在**模块级**执行它,所以能覆盖 `rg_tool.py` 里的任意全局变量,包括 `PROJECT_APPS`(分区尺寸表)。这是官方的 per-target 扩展点。

### `sdkconfig` —— IDF 板级配置

被 `rg_tool.py` 设为 `SDKCONFIG_DEFAULTS`。**只在 `<app>/sdkconfig` 不存在时生效**,改了必须 `clean` 才重新播种。

上游 `PORTING.md` 列的必查项:

| 配置 | 要求 | 原因 |
|---|---|---|
| `CONFIG_ESP_MAIN_TASK_STACK_SIZE` | ≥ 8192 | retro-go 的调用链较深 |
| `CONFIG_ESP_DEFAULT_CPU_FREQ_MHZ` | 拉满 | 模拟器吃 CPU |
| `CONFIG_PM_ENABLE` | **关闭** | 动态调频会导致帧率抖动 |
| `CONFIG_SPIRAM_*` | 按板卡正确配置 | PSRAM 是硬性要求 |
| `CONFIG_ESPTOOLPY_FLASHFREQ` / `CONFIG_SPIRAM_SPEED` | 拉满 | 带宽直接影响帧率 |
| `CONFIG_FATFS_LFN_HEAP` | **开启** | ROM 文件名普遍很长 |
| `CONFIG_FATFS_API_ENCODING_UTF_8` | **开启** | 非 ASCII 文件名 |

还有一条上游没写但必须加的:

```
CONFIG_PARTITION_TABLE_CUSTOM=y
CONFIG_PARTITION_TABLE_CUSTOM_FILENAME="../partitions.csv"
CONFIG_PARTITION_TABLE_FILENAME="../partitions.csv"
```

漏了会撞上 IDF 默认的 1 MB `factory` 分区,详见 [02 构建系统](Guide-02-BuildSystem)。

---

## 关键:`config.h` 必须零 `#include`

**现存 17 个 target 的 `config.h` 全都不含任何 `#include`。** 这不是风格偏好,是硬约束。

### 为什么

`config.h` 的包含链是这样的:

```
某个模拟器核心的 .c 文件
  -> port.h -> rg_system.h:13 -> components/retro-go/config.h
       -> #if defined(RG_TARGET_XXX) -> targets/XXX/config.h
```

**`rg_system.h` 被所有核心包含。** 所以 target 的 `config.h` 里任何 `#include` 都会把那个头文件的全部内容注入到**每一个模拟器核心的编译单元**里。

### 后果:一个真实案例

某次移植中,为了让 `config.h` 复用板级头文件里的引脚宏,在里面加了一行:

```c
#include "../../../../../some-board/board.h"     // 错误做法
```

那个板级头文件为了拿到 `GPIO_NUM_x`,自己 `#include "driver/gpio.h"`。于是 `retro-core` 编译失败:

```
esp_bit_defs.h:25:17: error: expected identifier or '(' before numeric constant
   25 | #define BIT16   0x00010000
      |                 ^~~~~~~~~~
snes9x/src/cpumacro.h:199:20: note: in expansion of macro 'BIT16'
  199 | static INLINE void BIT16(void)
      |                    ^~~~~
```

`driver/gpio.h` 连带引入 `esp_bit_defs.h`,其中 `BIT0`~`BIT31` 是**对象宏**(展开成数字)。而 snes9x 把 `BIT8()` / `BIT16()` 定义成**函数**(模拟 65C816 的 BIT 指令)。宏展开后:

```c
static INLINE void BIT16(void)   →   static INLINE void 0x00010000(void)
```

**受影响的不止 snes9x**:

| 核心 | 定义的符号 |
|---|---|
| `snes9x/src/cpumacro.h:199,207` | `BIT16(void)` / `BIT8(void)` 函数 |
| `gnuboy/cpu.c:112` | `#define BIT(n,r)` |
| `smsplus/cpu/z80.c:927` | `#define BIT(bit,reg)` |
| `nofrendo/nes/cpu.c:426` | `#define BIT(cycles, read_func)` |
| `gwenesis/.../gwenesis_vdp.h:24` | `#define BIT(v, idx)` |

### 正确做法

`config.h` 里的 `GPIO_NUM_43`、`SDMMC_HOST_SLOT_0`、`SDMMC_FREQ_DEFAULT` 这些都写成**裸 token**,不带引号、不 include。它们在**真正使用它们的那个 `.c` 文件**里解析 —— 那些文件本来就 include 了对应的 IDF 头。

```c
// config.h —— 正确
#define RG_GPIO_SDSPI_CLK    GPIO_NUM_43

// rg_storage.c —— 它自己 include 了 <driver/sdmmc_host.h>,
//                  GPIO_NUM_43 在那里才需要被解析
slot_config.clk = RG_GPIO_SDSPI_CLK;
```

板级头文件仍然可以是硬件事实的唯一定义源 —— **转录数值,不要 include 文件**。

---

## 第三层理解:四个子系统的可插拔点

### 显示:`RG_SCREEN_DRIVER` 的 `#elif` 链

`rg_display.c:39-47`:

```c
#if RG_SCREEN_DRIVER == 0 || RG_SCREEN_DRIVER == 1 /* ILI9341/ST7789 */
#include "drivers/display/ili9341.h"
#elif RG_SCREEN_DRIVER == 2 /* MIPI-DSI DPI (ESP32-P4) */
#include "drivers/display/mipi_dsi.h"
#elif RG_SCREEN_DRIVER == 99
#include "drivers/display/sdl2.h"
#else
#include "drivers/display/dummy.h"
#endif
```

`PORTING.md` 明确要求用这种方式接入自定义驱动:

> You can clone `components/retro-go/drivers/ili9341.h` to use as a starting point. Don't forget to add it to the top of `rg_display.c`

驱动契约是 **6 个 static 函数**(不是 `rg_display_driver_t` 结构体 —— 那个结构体是残留物,见 [05 显示管线](Guide-05-DisplayPipeline)):

```c
static void lcd_init(void);
static void lcd_deinit(void);
static void lcd_sync(void);
static void lcd_set_backlight(float percent);
static void lcd_set_window(int left, int top, int width, int height);
static inline uint16_t *lcd_get_buffer(size_t length);
static inline void lcd_send_buffer(uint16_t *buffer, size_t length);
```

### 输入:6 种映射,定义哪个就启用哪个

`rg_input.c` 全部用 `#ifdef` 守卫,**不定义就完全编译掉**:

| 宏 | 驱动 | 适用场景 |
|---|---|---|
| `RG_GAMEPAD_GPIO_MAP` | GPIO | 每个键一个脚。最简单可靠 |
| `RG_GAMEPAD_ADC_MAP` | ADC | 多个键经电阻分压共用一个 ADC 脚。ODROID-GO 方向键 |
| `RG_GAMEPAD_I2C_MAP` | I2C 扩展器 | AW9523 / PCF9539 / MCP23017 / PCF8575 |
| `RG_GAMEPAD_SERIAL_MAP` | 移位寄存器 | 74HC165、SNES 手柄 |
| `RG_GAMEPAD_KBD_MAP` | 键盘 | **仅 SDL2 实现**,ESP 平台上是 `#warning "not implemented"` |
| `RG_GAMEPAD_VIRT_MAP` | 虚拟键 | 组合键映射缺失的键,如 `START+SELECT = MENU` |

**可以任意组合** —— 同时定义 GPIO 和 ADC 是常见做法(ODROID-GO 就是:方向键走 ADC,AB/Start/Select 走 GPIO)。

按键位标志共 14 个(`rg_input.h:8-25`):

```c
RG_KEY_UP RIGHT DOWN LEFT SELECT START MENU OPTION A B X Y L R
```

> **注意:** 不定义任何映射是**合法**的,`rg_input.c` 会全部编译掉、`rg_input_read_gamepad()` 恒返回 0。这在只验证显示或音频时很有用,但界面会完全无法操作。

### 音频:`rg_audio_driver_t` 与 sink 注册表

`rg_audio.h` 的驱动接口非常小:

```c
typedef struct
{
    const char *name;                                             // Required
    bool (*init)(int device, int sample_rate);                    // Required
    bool (*deinit)(void);                                         // Required
    bool (*submit)(const rg_audio_frame_t *frames, size_t count); // Required
    bool (*set_mute)(bool mute);                                  // Optional
    bool (*set_volume)(int percent);                              // Optional
    bool (*set_sample_rate)(int sample_rate);                     // Optional
    const char *(*get_error)(void);                               // Optional
} rg_audio_driver_t;
```

`rg_audio.c:16-31` 的 sink 注册表:

```c
static const rg_audio_sink_t sinks[] = {
    {&rg_audio_driver_dummy,  0, "Dummy"  },      // ← 无条件注册
#if RG_AUDIO_USE_INT_DAC
    {&rg_audio_driver_i2s,    0, "Speaker"},
#endif
#if RG_AUDIO_USE_EXT_DAC
    {&rg_audio_driver_i2s,    1, "Ext DAC"},
#endif
#if RG_AUDIO_USE_SDL2
    {&rg_audio_driver_sdl2,   0, "SDL2"   },
#endif
#if RG_AUDIO_USE_BUZZER_PIN
    {&rg_audio_driver_buzzer, 0, "Buzzer" },
#endif
};
```

**`Dummy` 是无条件注册的。** 这是个有用的逃生口:把 `RG_AUDIO_USE_INT_DAC` 和 `RG_AUDIO_USE_EXT_DAC` 都设成 0,`drivers/audio/i2s.c` 整个文件被条件编译剔除(连带它对 IDF 5.5 已删除的 `<driver/i2s.h>` 的引用),音频路径仍然完整、只是静音。**在音频驱动还没写好的阶段,这是让工程先编过的标准做法。**

### 存储:SDSPI 或 SDMMC

`rg_storage.c` 支持两种,由 `RG_STORAGE_SDSPI_HOST` 或 `RG_STORAGE_SDMMC_HOST` 二选一决定:

```c
#if defined(RG_STORAGE_SDSPI_HOST)
#include <driver/sdspi_host.h>
#define SDCARD_DO_TRANSACTION sdspi_host_do_transaction
#elif defined(RG_STORAGE_SDMMC_HOST)
#include <driver/sdmmc_host.h>
#define SDCARD_DO_TRANSACTION sdmmc_host_do_transaction
```

> **注意:** SDMMC 分支有两个限制:
> 1. **硬编码 1-bit** —— `host_config.flags = SDMMC_HOST_FLAG_1BIT`,只设 `clk` / `cmd` / `d0`。要用 4-bit 必须改 `rg_storage.c`
> 2. **没有供电时序钩子** —— 如果你的板子需要 LDO 或电源使能脚才能给 SD 卡上电,必须在别处提前处理

---

## 动手:添加一个新 target

完整步骤,以假想的 `my-board` 为例:

### 1. 建目录与三个文件

```bash
mkdir -p components/retro-go/targets/my-board
cd components/retro-go/targets/my-board
```

`config.h` 从 `odroid-go/config.h` 复制改(它注释最全),`env.py` 从任意 target 复制改,`sdkconfig` 见下。

### 2. 注册到 `components/retro-go/config.h`

在那个长长的 `#elif` 链里加两行,**必须加在 `#else` 之前**:

```c
#elif defined(RG_TARGET_MY_BOARD)
#include "targets/my-board/config.h"
```

宏名由 `rg_tool.py:119` 从目录名推导:

```python
args.append(f"-DRG_BUILD_TARGET=RG_TARGET_{re.sub(r'[^A-Z0-9]', '_', device_type.upper())}")
```

`my-board` → 大写 → 非字母数字换下划线 → `RG_TARGET_MY_BOARD`。

### 3. 验证注册成功

```bash
python rg_tool.py --help | grep -- --target
```

`TARGETS` 是 glob 扫出来的(`rg_tool.py:43-45`),建了目录就会出现:

```python
TARGETS = []
for t in glob.glob("components/retro-go/targets/*/config.h"):
    TARGETS.append(os.path.basename(os.path.dirname(t)))
```

### 4. 编译

```bash
python rg_tool.py --target=my-board clean
python rg_tool.py --target=my-board build launcher
```

**先只编 `launcher`**,它最小、迭代最快。

### 5. sdkconfig 的正确改法

上游 `PORTING.md` 给了流程:

```bash
python rg_tool.py clean
python rg_tool.py --target=my-board build launcher   # 生成默认 sdkconfig
cd launcher
idf.py menuconfig                                    # 改
# 保存退出后,把 launcher/sdkconfig 拷回 targets/my-board/sdkconfig
```

> **注意:** `launcher/sdkconfig` 在 `.gitignore` 里(`/*/sdkconfig`),它是**生成物**。真正被版本控制的是 `targets/my-board/sdkconfig`。

---

## 现有 target 的可参考度评级

选模板前先看这张表。**CI 只覆盖 2 个**(`Dockerfile` 里只有 `odroid-go` 和 `mrgc-g32`),其余可能是坏的。

| target | 芯片 | CI | 适合当模板吗 |
|---|---|---|---|
| `odroid-go` | ESP32 | **有** | **最佳**。注释最全,是所有 target 的事实标准 |
| `mrgc-g32` | ESP32 | **有** | 好。与 odroid-go 类似 |
| `retro-esp32` | ESP32 | 无 | 一般 |
| `redroid-go` | ESP32 | 无 | 一般 |
| `esplay-micro` | ESP32 | 无 | 一般 |
| `esp32-s3-devkit` | ESP32-S3 | 无 | **名字有误导性** —— 它只是把 odroid-go 的引脚重映射到 S3,仍然是 SPI ILI9341 320×240 + ADC/GPIO 手柄 |
| `t-deck-plus` | ESP32-S3 | 无 | 特殊:有物理键盘 |
| `byteboi-rev1` / `brutzelboy` / `crokpocket` / `nullnano` / `rachel-esp32` / `retro-ruler-V1` / `vmu` / `fri3d-2024` / `mrgc-gbm` | 各异 | 无 | 按需 |
| `esplay-s3` / `qtpy-gamer` / `sdl2` | — | 无 | 上游标注 **Broken** |

**如果新板卡的屏幕不是 SPI 的 ILI9341/ST7789,没有任何现成 target 能当模板** —— 显示驱动必须从零写。参见 [P4-03 MIPI-DSI 显示驱动](P4-03-Display-Driver) 的完整实例。

---

## 常见错误对照表

| 症状 | 真正原因 | 修法 |
|---|---|---|
| `app partition is too small ... Part 'factory' ... 0x100000` | sdkconfig 漏了 `CONFIG_PARTITION_TABLE_*` 三行 | 补上,然后 `clean` 该 app |
| 核心编译报 `expected identifier or '(' before numeric constant`,涉及 `BIT8` / `BIT16` | `config.h` 里有 `#include`,泄漏了 `esp_bit_defs.h` 的 `BITn` 宏 | 去掉 include,改成裸 token |
| `--target=xxx` 报 invalid choice | 目录名与 `config.h` 不匹配,或 `config.h` 不存在 | 检查 glob 能否扫到 |
| `RG_TARGET_XXX` 宏对不上 | 目录名含非字母数字字符,转换规则没算对 | 按 `re.sub(r'[^A-Z0-9]', '_', name.upper())` 手算一遍 |
| 改了 target 的 sdkconfig 但不生效 | IDF 的 defaults 只在 sdkconfig 不存在时播种 | `rg_tool.py clean <app>` |
| 切换 `--target` 后报 target 不匹配 | `build/CMakeCache.txt` 缓存了旧芯片 | `rg_tool.py clean <app>` |
| 新加的组件依赖不生效,但 `message()` 显示变量值正确 | 见 [P4-02](P4-02-Target-Setup):`RG_BUILD_TARGET` 在依赖图计算那一趟不可见 | 改用 `IDF_VERSION_MAJOR` 判断 |
| 界面完全无响应 | 没定义任何 `RG_GAMEPAD_*_MAP` | 至少定义一个,或临时用 `RG_GAMEPAD_VIRT_MAP` |

---

## 小结

| 你以为 | 实际 |
|---|---|
| 加 target 要改构建脚本 | **建目录就等于注册**,`rg_tool.py` glob 扫描 |
| `config.h` 里可以 include 板级头文件 | **绝对不能**。它会被注入每一个模拟器核心的编译单元 |
| 三个文件都是必需的 | `env.py` 和 `sdkconfig` 缺失时 `rg_tool.py` 会跳过,但结果几乎肯定不对 |
| target 机制能适配任何硬件 | 它假设了 SPI 屏、物理按键、哑 DAC。**三条都不满足时需要写新驱动** |
| 挑个最像的 target 改改就行 | 先看有没有 CI 覆盖。16 个里只有 2 个有 |

---

## 下一步

- 想知道显示驱动那 6 个函数的精确语义 → [05 显示管线](Guide-05-DisplayPipeline)
- 想知道为什么全链路是大端 RGB565 → [06 像素格式与字节序](Guide-06-PixelFormats)
- 想看一个硬件完全不符合三条假设的完整移植 → [P4-01 板卡与差距分析](P4-01-Board-And-Gap)
- 只想要操作步骤 → [移植指南(译)](Doc-PORTING)
