# 移植指南

> 译自 [`PORTING.md`](https://github.com/ducalex/retro-go/blob/master/PORTING.md)
> 上游基线 commit:`4ced1206`(2026-01-19) · 翻译日期:2026-09-24
> 本文可能已过时。如有冲突,**以英文原文为准**。

---

# 目录

- 前置条件
- Target
- 移植
- 打补丁

# 引言

本文档描述为一个新的 ESP32 设备(retro-go 称之为 *target*)添加支持的过程。

# 前置条件

## 硬件前置条件

Retro-Go 可以运行在任何使用 esp32 芯片的设备上(**包括 s2、s3、p4 这些变体**),只要它有 PSRAM(也叫 SPIRAM 或外部 RAM)。你还需要一根串口线(大多数 esp32 设备通过 USB 暴露串口)。

## 软件前置条件

你需要一个可用的 esp-idf 安装。Retro-Go 支持许多版本,更多信息参阅 [构建指南](Doc-BUILDING)。如果你是 esp-idf/esp32 开发的新手,在尝试 retro-go 这样复杂的项目之前,你可能想先往设备里烧几个示例程序,确认一切正常。

# Target

retro-go 里的一个 target 就是一组描述某个硬件设备的文件(要用哪些驱动、GPIO、按键映射等等)。Target 是位于 `components/retro-go/targets/` 下的文件夹,通常包含以下文件:

| 名称 | 描述 |
|---|---|
| `config.h` | 这是 retro-go 的配置文件,它向 retro-go 描述你的硬件 |
| `env.py` | 这个文件被 `rg_tool.py` 导入,用于设置工具链所需的环境变量,比如 esp32 芯片型号、波特率或二进制格式 |
| `sdkconfig` | 这是你那块板子/设备的 esp-idf 配置文件 |

# 移植

Retro-Go 使用可复用的硬件组件,所以为你自己的硬件配置起来很容易。

要开始,先找到一个与你的设备最相似的 target 作为起点。克隆那个 target 的文件夹并给它一个新名字,然后把你的新 target 添加到 `components/retro-go/config.h` 里。

## Target 文件

### config.h

这个文件包含了你配置的大部分。**目前没有关于此文件中所有可定义选项的详尽文档**,但你可以参考 odroid-go 的 `config.h`,它包含了其中大部分选项。

别忘了修改 `RG_TARGET_NAME` 以匹配你的 target 文件夹名。

#### 显示

Retro-Go 只有一个输出驱动:ILI9341/ST7789。幸运的是市面上大多数屏幕都用这个控制器!

你需要定义正确的引脚分配(`RG_GPIO_LCD_*`)和正确的初始化序列(`RG_SCREEN_INIT`)。要找到所需的命令序列,你可以参考为你的显示屏/设备准备的其他示例代码。

**如果你用的不是 ILI9341/ST7789 屏幕驱动,你需要自己写一个。**

你可以克隆 `components/retro-go/drivers/ili9341.h` 作为起点。别忘了把它加到 `rg_display.c` 的顶部:

```c
#if RG_SCREEN_DRIVER == 0 /* ILI9341/ST7789 */
#include "drivers/display/ili9341.h"
#elif RG_SCREEN_DRIVER == 2             // <--
#include "drivers/display/my-driver.h"  // <--
#elif RG_SCREEN_DRIVER == 99
#include "drivers/display/sdl2.h"
#else
#include "drivers/display/dummy.h"
#endif
```

#### 输入

Retro-Go 有五种输入驱动:

- **GPIO**:按键直接接到 esp32 的某个引脚
- **ADC**:通常配合分压电阻使用,把多个按键放到 esp32 的单个引脚上
- **I2C**:也叫 GPIO 扩展器,retro-go 支持多种芯片(AW9523、PCF9539、MCP23017、PCF8575)
- **移位寄存器**:类似 SNES 手柄或 74HC165
- **虚拟按键**:如果你的设备按键不够,可以把组合键映射到缺失的键上,例如 start+select = menu

你可以在 `config.h` 里定义相应的 `RG_GAMEPAD_*_MAP` 来任意组合它们。参阅 `rg_input.h` 或其他 target 来看配置是怎么做的。

### sdkconfig

这个文件被 ESP-IDF 用来为 ESP32 本身构建代码。

Retro-Go 在大部分情况下并不关心 sdkconfig,其内容完全取决于所用的芯片/板子。但有些事项你应当记住:

- 主任务栈大小对 retro-go 而言必须至少 8KB([`CONFIG_ESP_MAIN_TASK_STACK_SIZE`](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/kconfig-reference.html#config-CONFIG_ESP_MAIN_TASK_STACK_SIZE))
- CPU 频率应设为可能的最大值,并禁用电源管理([`CONFIG_ESP_DEFAULT_CPU_FREQ_MHZ`](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/kconfig-reference.html#config-CONFIG_ESP_DEFAULT_CPU_FREQ_MHZ)、[`CONFIG_PM_ENABLE`](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/kconfig-reference.html#config-CONFIG_PM_ENABLE))
- SPIRAM 应当启用,并为你的设备正确配置([`CONFIG_SPIRAM_*`](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/kconfig-reference.html#config-CONFIG_SPIRAM_SPEED))
- Flash 和 SPIRAM 的速度应设为你的设备支持的最大值([`CONFIG_ESPTOOLPY_FLASHFREQ`](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/kconfig-reference.html#config-CONFIG_ESPTOOLPY_FLASHFREQ)、[`CONFIG_SPIRAM_SPEED`](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/kconfig-reference.html#config-CONFIG_SPIRAM_SPEED))
- FATFS 中应启用长文件名支持([`CONFIG_FATFS_LFN_HEAP`](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/kconfig-reference.html#config-fatfs-long-filenames))
- FATFS 中应启用 UTF-8 支持([`CONFIG_FATFS_API_ENCODING_UTF_8`](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/kconfig-reference.html#config-fatfs-api-encoding-utf-8))

ESP-IDF 提供了一个编辑它的工具,即 `idf.py menuconfig`,但要在 retro-go 里使用它,你必须遵循以下步骤:

1. 为你的 target 构建 launcher(这会确保选中了正确的 ESP32 板卡,并生成一份默认的 sdkconfig)
    - `./rg_tool.py clean`
    - `./rg_tool.py --target=my-target build launcher`
2. 进入 launcher 目录:`cd launcher`
3. 运行 `idf.py menuconfig` 并做你需要的修改。确保保存改动并退出。
4. 可选:用新配置测试该应用(**但此时不要运行 `rg_tool.py clean`,你的新配置会被删掉**)
    - `cd ..`
    - `./rg_tool.py --target=my-target run launcher`
5. 满意之后,把 `sdkconfig` 文件从 launcher 复制到 target 文件夹,这样它就会被所有应用使用
    - `cd ..`
    - `mv -f launcher/sdkconfig components/retro-go/targets/my-target/sdkconfig`

**注意:任何时候你修改了 target 的 `sdkconfig` 文件,都必须运行 `./rg_tool.py clean` 以确保它会被应用。**

### env.py

修改 `env.py` 里的目标板卡,使其与你的相匹配。

完成所有这些步骤之后,你应该就能用 `rg_tool` 构建你的应用了。关于构建和烧录的更多信息,见 [构建指南](Doc-BUILDING)。**务必使用 `.img` 的步骤,而不是 `.fw` 的。**

# 打补丁

并非所有事情都能通过 `config.h` 完成。有时你必须给 retro-go 打补丁,为你的硬件加入特殊代码。如果你的目标是向上游合并,这类改动会让合并更困难,但补丁本身很容易做。

构建系统会自动为当前使用的 target 定义一个常量,例如 target 名为 `my-target` 时会定义 `RG_TARGET_MY_TARGET`(名字转为大写,`-` 替换为 `_`)。

在 retro-go 的任何位置,你都可以加入包在 `#ifdef` 块里、只对你的 target 生效的代码:

```c
#ifdef RG_TARGET_MY_TARGET
// do stuff
#endif
```

---

## 译者注

以下按"原文哪里不够用"分组,记录本 fork 在 ESP32-P4-WIFI6-DEV-KIT 上实际撞到的问题。

### 显示驱动不止一个,原文给的路径也是错的

原文说 "Retro-Go has a single output driver: ILI9341/ST7789"。实际上 `rg_display.c` 顶部有四条分支:

| `RG_SCREEN_DRIVER` | 驱动头文件 | 说明 |
|---|---|---|
| `0` | `ili9341.h` | SPI 屏,上游主力 |
| `2` | `mipi_dsi.h` | 本 fork 新增,ESP32-P4 MIPI-DSI |
| `99` | `sdl2.h` | PC 端模拟器,用于开发调试 |
| 其他 | `dummy.h` | 空实现,只为链接通过 |

四个文件都在 `components/retro-go/drivers/display/` 下。原文写的 `components/retro-go/drivers/ili9341.h` **少了一层 `display/`**。

原文示例代码块里的 `RG_SCREEN_DRIVER == 2` 本来只是占位符(配着 `my-driver.h` 让你自己填),但本 fork 真的占用了 `2`。

### 驱动的真实契约不在 `rg_display_driver_t` 里

`rg_display.c:9` 那个结构体定义**是注释掉的**,各驱动实例只填了 `.name` 字段。真正需要实现的是 6~7 个 `static` 函数:

```
lcd_init / lcd_deinit / lcd_sync / lcd_set_backlight
lcd_set_window / lcd_get_buffer / lcd_send_buffer
```

`lcd_send_buffer` 有三条容易踩的隐含约定:

- `length == 0` 表示"把缓冲区还给你,本次没有数据"
- `lcd_set_window` 传入的 height 是**剩余行数**,不是本次的行数
- 连续两次 send 之间不会重新调 `set_window`,驱动必须自己维护行游标

OSD 绘制还会在帧中途打断窗口(`window_top` 被置为 `-1`)。详见 [05 显示管线](Guide-05-DisplayPipeline)。

### `dummy.h` 缺 `lcd_set_window`,是个上游缺陷

本 fork 首次构建时链接失败,四处 `undefined reference to lcd_set_window`(来自 `rg_display.c:127/234/545/581`)。原因是 `drivers/display/dummy.h` 从未实现这个函数,说明 dummy 这条路径上游自己也没测过。补一个空实现(+4 行)即可。

### 五种输入驱动,本 fork 一个都没用

ESP32-P4-WIFI6-DEV-KIT **没有物理按键**,只有 GT911 触摸屏。所以 `config.h` 里**不定义任何 `RG_GAMEPAD_*_MAP`**。

这个"什么都不定义"顺带解决了一个 IDF 5.5 的兼容问题:ADC 输入驱动引用了 legacy `driver/adc.h`,而那些调用全在 `RG_GAMEPAD_ADC_MAP` 的条件编译内部,不定义就整体编译掉了。

GT911 触摸和 USB HID 属于新增输入驱动,尚未实现。注意 GT911 的 RST 和 INT 引脚在这块板上都**没有连接**,只能轮询。

### "主任务栈至少 8KB",P4 上建议给 10KB

原文要求 `CONFIG_ESP_MAIN_TASK_STACK_SIZE >= 8192`。本 fork 的 sdkconfig 设的是 `10240` —— MIPI-DSI 的初始化路径比 SPI 深,8KB 余量偏紧。

### 原文没说清"为什么必须 `rg_tool.py clean`"

原文只说改了 target 的 `sdkconfig` 就必须 clean,没给原因。原因是:`rg_tool.py` 把 target 的 `sdkconfig` 通过 `SDKCONFIG_DEFAULTS` 传给 IDF,而 **IDF 只在 `<app>/sdkconfig` 不存在时才用 defaults 去生成它**。已经构建过的 app 目录里躺着一份旧的 `sdkconfig`,你的修改会被完全忽略。

### 原文完全没提分区表配置

target 的 `sdkconfig` 必须包含这三行,否则 IDF 会退回默认的 1 MB `factory` 分区,构建时报 `app_check_size` 失败:

```
CONFIG_PARTITION_TABLE_CUSTOM=y
CONFIG_PARTITION_TABLE_CUSTOM_FILENAME="../partitions.csv"
CONFIG_PARTITION_TABLE_FILENAME="../partitions.csv"
```

对照 `esp32-s3-devkit/sdkconfig:178-180` 和 `odroid-go/sdkconfig:200-202` 可以看到上游所有 target 都有这三行,只是文档漏写了。

还要区分**两张分区表**:构建期用的 `partitions.csv` 是 `rg_tool.py` 临时生成的 3 MB 假表,只为骗过 IDF 的 `app_check_size`;真正烧进 flash 的分区表由 `tools/mkfw.py` 在打包时按 `PROJECT_APPS` 生成。详见 [02 构建系统](Guide-02-BuildSystem)。

### `env.py` 一节过于简略

原文只有一句"修改 `env.py` 里的目标板卡"。实际上 `env.py` 里能做的最重要的事是**覆盖 `PROJECT_APPS`**,也就是每个 app 的分区尺寸:

```python
PROJECT_APPS = {
  'launcher':   [0, 16, 0x0C0000],
  'retro-core': [0, 17, 0x180000],
}
```

三元组是 `[flags, subtype, size]`。`mkfw.py` 会自动放大过小的分区并打 warning,但**不会自动缩小**,所以手动调到留 20%~25% 余量比较合适。

还有一点:`env.py` 是被 `rg_tool.py` 在模块层 `exec()` 进去的,不是 `import`。它没有独立的命名空间,写错变量名会静默污染 `rg_tool` 的全局状态。

### `mkfw.py` 里 esp32p4 的偏移量上游已经有了

不需要自己加。`tools/mkfw.py` 里已经写着:

```python
"esp32p4": (0x2000, 0x8000, 0x10000),
```

### 打补丁一节:本 fork 的原则是"加而不改"

原文说打补丁"会让上游合并更困难"。本 fork 明确不向上游提 PR、只单向同步上游更新,所以采取更严格的自律:**能用新增文件解决的,绝不动上游文件**。

截至 P1 阶段(MIPI-DSI 显示驱动写完、尚未上板验证),对上游文件的改动只有 **12 行,分布在 4 个文件**:

| 文件 | 改动 | 性质 |
|---|---|---|
| `components/retro-go/config.h` | +2 | target 注册,原文本身要求的 |
| `components/retro-go/rg_display.c` | +2 | `#elif RG_SCREEN_DRIVER == 2` 分支,原文本身要求的 |
| `components/retro-go/drivers/display/dummy.h` | +4 | 修上游缺陷 |
| `components/retro-go/CMakeLists.txt` | +6 | IDF 5+ 的组件依赖 |

新增内容全在 `targets/esp32-p4-wifi6-devkit/`(config.h、env.py、sdkconfig)和 `drivers/display/`(mipi_dsi.h、jd9365_waveshare_10p1.h)里。

这个数字**不是终值**。P2 的 SD 卡(SDMMC 4-bit + LDO_VO4 + GPIO45 上电时序)预计还要动 `rg_storage.c`,P3 的触摸与 USB HID 要新增输入驱动。届时应回来更新这张表。

### `RG_TARGET_*` 宏名规则,以及一个不能用的注入点

target 目录名 `esp32-p4-wifi6-devkit` 对应的宏是 `RG_TARGET_ESP32_P4_WIFI6_DEVKIT`(大写 + 下划线),这一条原文说得很清楚,照做即可。

但**在 `CMakeLists.txt` 里不能用 `RG_BUILD_TARGET` 做条件判断**。实测 `if(RG_BUILD_TARGET STREQUAL "...")` 里的 `message(STATUS)` 能打印出正确的值,可 IDF 解析依赖图时这个变量还不可见,于是 `list(APPEND COMPONENT_REQUIRES esp_lcd ...)` 静默失效 —— 编译命令行里没有 `-I.../esp_lcd/include`,`-- Components:` 那行也找不到 `esp_lcd`。

改用 `if(IDF_VERSION_MAJOR GREATER_EQUAL 5)`。这个变量在同一文件第 3 行就已经被使用过,可见性有保证,而且避免把 fork 专属的 target 名硬编码进共享构建逻辑。

### 许可证是选择实现方式的硬约束

厂商 BSP `waveshare/esp_lcd_jd9365` 是 **Apache-2.0**,retro-go 是 **GPL-2.0**。Apache-2.0 只与 GPL-3.0 兼容,与 GPL-2.0 不兼容,所以**不能把它作为组件引入**。

本 fork 的做法是写脚本从 `esp_lcd_jd9365.c:1232-1453` 里把那 200 条 DCS 初始化命令**程序化提取**成 `{cmd, val, delay_ms}` 三元组数组,放进自己的 GPL 头文件 `jd9365_waveshare_10p1.h`。事实性数据不受版权保护,这样既拿到了正确的初始化序列,又不引入许可证冲突。详见 [许可声明](License)。

---

## 相关页面

- [04 HAL 与 target 机制](Guide-04-HAL-And-Targets) —— target 三件套的机制详解,以及完整的必需配置清单
- [05 显示管线](Guide-05-DisplayPipeline) —— `lcd_*` 契约、SPI GRAM 模型与 DPI 帧缓冲模型的区别
- [02 构建系统](Guide-02-BuildSystem) —— 两份分区表、`rg_tool.py` 的四件事
- [构建指南(译)](Doc-BUILDING) —— 构建与烧录步骤
- [P4-01 板卡与差距分析](P4-01-Board-And-Gap) —— 本 fork 的硬件盘点
- [P4-02 target 搭建与 P0 编译](P4-02-Target-Setup) —— 本文所述流程的一个完整实例
- [P4-03 显示驱动](P4-03-Display-Driver) —— MIPI-DSI 驱动的实现过程

