# 01 项目总览

> **本篇目标**:读完你能对着仓库说出"这个目录是干什么的",知道 retro-go 由哪几部分组成,以及它和同类项目的根本区别在哪。
>
> **前置知识**:会 C 语言。不需要熟悉 ESP-IDF,也不需要模拟器开发经验。
>
> **对应上游文档**:[项目简介(译)](Doc-README) 列出了功能清单和安装步骤;本篇解释**它到底是什么、为什么长这样**。

---

## 一句话结论

> retro-go 的本质是 **一个启动器 + 若干个独立编译的模拟器固件 + 一层为 ESP32 掌机定制的运行时框架**。
>
> 它不是 RetroArch 那种"前端动态加载核心"的架构 —— 所有东西都编译进 flash,运行时靠**切换启动分区**来换程序。

理解这一点,后面所有看起来奇怪的设计(为什么要 `rg_tool.py`、为什么有 5 个工程、为什么分区表那么复杂)都会变得顺理成章。

---

## 第一层理解:它解决什么问题

ESP32 掌机(以 Hardkernel 的 ODROID-GO 为代表)出厂固件通常功能简陋:能跑几个模拟器,但没有统一的 ROM 管理、没有收藏、没有存档槽、没有主题。

retro-go 就是来替换它的。上游自己的描述:

> Retro-Go is a firmware to play retro games on ESP32-based devices ... The project consists of a launcher and half a dozen applications that have been **heavily optimized to reduce their cpu, memory, and flash needs without reducing compatibility**!

重点是最后那句 —— **"大幅优化但不牺牲兼容性"**。这解释了代码里大量看起来"抠门"的做法:为什么优化等级要按文件精细控制,为什么 8 个系统要塞进一个 app,为什么显示驱动要用条带缓冲而不是一次分配整屏。

**约束条件**决定了整个项目的形态:

| 资源 | 典型值(ODROID-GO) | 后果 |
|---|---|---|
| CPU | ESP32 双核 Xtensa @ 240 MHz | SNES 只能"慢速"运行 |
| 内部 SRAM | 520 KB | 帧缓冲、音频缓冲都得精打细算 |
| PSRAM | 4~8 MB(外挂,慢) | 大缓冲放这里,但有 cache bug 要绕 |
| Flash | 4~16 MB | 装不下"每个模拟器一个独立 app" |
| 屏幕 | 320×240 | GUI 与字体全部按这个尺寸硬编码 |

---

## 第二层理解:支持的系统,以及核心从哪来

retro-go **不自己写模拟器核心**。它把开源核心 **vendored**(直接复制进仓库,不是 git submodule)进来,然后大幅改造以适配 ESP32。

| 系统 | 核心目录 | 文件数 | 源码体积 | 语言 | 上游 |
|---|---|---|---|---|---|
| NES(含 NSF / PAL / FDS) | `retro-core/components/nofrendo/` | 92 | 8.3 MB | C | nofrendo |
| GB / GBC | `retro-core/components/gnuboy/` | 17 | 1.0 MB | C | gnuboy |
| SNES | `retro-core/components/snes9x/` | 50 | 890 KB | C++ | snes9x |
| SMS / Game Gear / Coleco / SG-1000 | `retro-core/components/smsplus/` | 42 | 471 KB | C | smsplus-gx |
| Atari Lynx | `retro-core/components/handy/` | 22 | 383 KB | **C++** | handy (K. Wilkins) |
| PC Engine / TurboGrafx | `retro-core/components/pce-go/` | 19 | 227 KB | C | pce-go |
| Game & Watch | `retro-core/components/gw-emulator/` | 23 | 148 KB | C | bzhxx/LCD-Game-Shrinker |
| Genesis / Mega Drive | `gwenesis/components/gwenesis/` | 44 | 4.4 MB | C | gwenesis(含 M68K + Z80) |
| DOOM(含 mod) | `prboom-go/components/prboom/` | 163 | 7.0 MB | C | prboom |
| MSX / MSX2 | `fmsx/components/fmsx/` | 84 | 1.1 MB | C | fMSX(含 Z80 + EMULib) |

合计约 **12 MB 的 C/C++ 模拟器源码**,全部在仓库里,`git clone` 之后**零外部依赖**(上游 `BUILDING.md` 明确写了 "Retro-Go has no external dependencies")。

每个核心目录都保留了 `COPYING` 和 `CREDITS`,来源清晰。有些还带 `PORTING` 说明(smsplus)、`tests/`(gnuboy)、`database.h`(NES 游戏数据库)、`palettes.h`(NES 调色板)。

> **注意:** "vendored 而非 submodule"是个重要区别。RetroESP32 那类项目把核心放 submodule,结果上游仓库一删就全断。retro-go 把代码复制进来,自包含,代价是同步上游核心要手工做。

---

## 第三层理解:代码地图

```
retro-go/
├── rg_tool.py              构建入口(250 行 Python),不能用 idf.py 替代
├── base.cmake              5 个工程共享的 CMake 宏
├── BUILDING.md             构建文档
├── PORTING.md              移植文档 —— 理解硬件抽象层的最佳入口
├── THEMING.md              主题制作
├── LOCALIZATION.md         多语言
├── CHANGELOG.md            版本历史
├── Dockerfile              CI 用,锁定 IDF v4.4
│
├── components/retro-go/    运行时框架 + 硬件抽象层(3.7 MB)
│   ├── rg_*.c/h            框架本体,见下表
│   ├── config.h            target 选择与默认值兜底
│   ├── drivers/
│   │   ├── audio/          i2s.c / buzzer.c / sdl2.c / dummy.c
│   │   └── display/        ili9341.h / sdl2.h / dummy.h
│   ├── fonts/              点阵字体(basic8x8 / VeraBold11,14 / DejaVu12,15)
│   ├── bitmaps/            内建位图
│   ├── libs/               cJSON / lodepng / miniz / netplay(全部 vendored)
│   ├── translations.h      多语言字符串表(26 KB)
│   ├── docs/               ILI9341.pdf / ST7789.pdf 数据手册
│   └── targets/            16 个板卡,每个 3 个文件
│
├── launcher/               启动器 app
├── retro-core/             8 系统合一 app
│   ├── main/main_*.c       port 文件(每个系统一个)
│   └── components/         7 个模拟器核心
├── gwenesis/               Genesis app
├── prboom-go/              DOOM app
├── fmsx/                   MSX app
│
├── tools/
│   ├── mkfw.py             打包 .fw / .img
│   ├── patches/            需要打给 ESP-IDF 的补丁(2 个 × 2 个版本)
│   ├── build_sdl2.sh       桌面构建脚本(证明可移植性)
│   ├── gen_images.py       主题图 → images.c
│   ├── font_converter.py   TTF → 点阵字体
│   └── font_editor.py
├── themes/                 default / classic
└── assets/                 图标等
```

### 框架本体:`components/retro-go/rg_*.c`

这才是 retro-go 真正的原创价值 —— 一套为 ESP32 掌机定制的运行时:

| 文件 | 大小 | 职责 |
|---|---|---|
| `rg_gui.c` | **84 KB** | 完整 GUI 工具包:对话框、列表、菜单、图片、文本渲染 |
| `rg_system.c` | **47 KB** | 系统核心:初始化、app 切换、OTA、崩溃处理、内存管理 |
| `translations.h` | 26 KB | 多语言字符串表 |
| `rg_display.c` | 23 KB | 显示抽象、缩放、滤波、脏行检测 |
| `rg_storage.c` | 19 KB | SD / FAT / VFS |
| `rg_surface.c` | 14 KB | surface 抽象与像素格式转换 |
| `rg_input.c` | 13 KB | 6 种输入驱动的统一层 |
| `rg_network.c` | 13 KB | Wi-Fi + HTTP 文件管理器 + netplay |
| `rg_utils.c` | 12 KB | CRC32、文件工具 |
| `rg_i2c.c` | 9.6 KB | I2C / GPIO 扩展器 |
| `rg_audio.c` | 6.3 KB | 音频 sink 抽象 |
| `rg_settings.c` | 5.5 KB | NVS 设置持久化 |
| `rg_localization.c` | 1 KB | 本地化运行时 |

配套的 `.h` 文件都是干净的接口定义。**读 `rg_system.h`(10 KB)和 `rg_display.h` 是理解框架 API 的最快路径。**

---

## 关键:四层架构,ESP32 代码只该出现在第三层

```
┌────────────────────────────────────────────────┐
│ ① 模拟器核心  nofrendo / gnuboy / snes9x / ...  │  纯 C/C++,零 ESP 代码
├────────────────────────────────────────────────┤
│ ② port 文件   main_nes.c / main_gbc.c / ...     │  唯一的胶水层
├────────────────────────────────────────────────┤
│ ③ 框架        components/retro-go/rg_*.c        │  ESP32 抽象
├────────────────────────────────────────────────┤
│ ④ target      targets/<板卡>/config.h           │  纯宏,描述硬件
└────────────────────────────────────────────────┘
```

上游 `BUILDING.md` 对此有明确承诺:

> special care is taken to keep Retro-Go and ESP32-specific code **exclusively in their port file (main.c)**. This makes reusing them in your own codebase very easy!

**这不是空话,有证据:retro-go 能编译成 Windows/Linux 桌面程序。** `tools/build_sdl2.sh` 用 gcc + SDL2 直接编出 `launcher.exe` 和 `retro-core.exe`,完全绕开 ESP-IDF:

```bash
CC="gcc"
CFLAGS="-DRG_TARGET_SDL2 -DRETRO_GO ... -Dapp_main=SDL_Main $(sdl2-config --cflags)"
$CC $CFLAGS $INCLUDES -Iretro-core/components/gnuboy ... \
    retro-core/components/nofrendo/nes/*.c \
    retro-core/main/*.c -o retro-core.exe
```

(上游 `components/retro-go/README.md` 的支持列表里 `sdl2` 标注为 "Broken",所以别指望开箱即用 —— 但它证明了架构上的可移植性。)

### port 文件长什么样

`retro-core/main/main.c` **全文只有 33 行**,是个纯分发器:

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
    else if (strcmp(app->configNs, "gw")  == 0)  gw_main();
    else if (strcmp(app->configNs, "snes")== 0)  snes_main();
    else if (strcmp(app->configNs, "lnx") == 0)  lynx_main();
    else launcher_main();

    RG_PANIC("Never reached");
}
```

**一个 bin 装 8 个系统,靠 `configNs` 在运行时决定跑哪个。** 上游 `BUILDING.md` 解释了为什么这么打包:

> The reason for the bundling is simply size, together they account for a mere **700KB instead of almost 3MB** when they were built separately.

各 port 文件的规模:

```
retro-core/main/
├── main.c            33 行   分发器
├── main_snes.c       12.8 KB
├── main_gbc.c        11.8 KB
├── main_nes.c        10.0 KB
├── main_lynx.cpp      8.7 KB  ← C++(handy 核心是 C++)
├── main_sms.c         8.3 KB  ← SMS / GG / Coleco / SG-1000 共用
├── main_gw.c          7.8 KB
├── main_pce.c         6.5 KB
└── shared.h
```

**想理解"怎么把一个模拟器核心接到 retro-go 上",读 `main_nes.c`(10 KB)是最合适的** —— 它完整展示了:创建 surface、注册视频/音频回调、主循环、存档、菜单。

---

## 硬件抽象:16 个 target

一个 target 就是 `components/retro-go/targets/<名字>/` 下的三个文件:

| 文件 | 作用 |
|---|---|
| `config.h` | 用纯宏描述硬件:引脚、屏幕、按键映射、电池公式 |
| `env.py` | 被 `rg_tool.py` 用 `exec()` 执行,设置芯片型号、固件格式等 |
| `sdkconfig` | ESP-IDF 板级配置 |

上游支持列表(`components/retro-go/README.md`):

| target | 备注 |
|---|---|
| `odroid-go` | **Official** |
| `mrgc-g32` | **Official** |
| `mrgc-gbm` | |
| `retro-esp32` | |
| `redroid-go` | |
| `esplay-micro` | |
| `esp32s3-devkit-c` | |
| `t-deck-plus` | |
| `fri3d-2024` | |
| `byteboi-rev1` | |
| `brutzelboy` | |
| `crokpocket` | |
| `nullnano` | |
| `rachel-esp32` | |
| `retro-ruler` | |
| `vmu` | |
| `esplay-s3` | **Broken** |
| `qtpy-gamer` | **Broken** |
| `sdl2` | **Broken**(桌面构建) |

**只有 `odroid-go` 和 `mrgc-g32` 有 CI 覆盖**(见 `Dockerfile`),其余 14 个可能是坏的。移植时选参考模板要注意这点。

详细机制见 [04 HAL 与 target 机制](Guide-04-HAL-And-Targets)。

---

## 附加能力

除了"能玩游戏",retro-go 还有一批容易被忽略的功能:

| 能力 | 实现位置 | 说明 |
|---|---|---|
| Wi-Fi 文件管理器 | `rg_network.c` | 设备起 HTTP 服务,PC 浏览器访问 `http://192.168.x.x/` 直接传 ROM |
| NTP 时间同步 | `rg_network.c` | 连网后自动执行,**不可关闭** |
| Netplay 联机 | `libs/netplay/` | 编译期开关 `RG_ENABLE_NETPLAY` |
| 多语言 | `translations.h` + `rg_localization.c` | 类 gettext,用 `_(...)` 包裹字符串 |
| 主题 | `themes/` + `tools/gen_images.py` | 改图后要重新生成 `launcher/main/images.c` |
| 封面图 | `/sd/romart/` | 支持按文件名和按 CRC32 两种命名 |
| 多存档槽 | `rg_storage.c` | 每个游戏多个 save state |
| 崩溃日志落盘 | `tools/patches/panic-hook` | panic 字符存 RTC RAM,重启后写 `/sd/crash.log` |
| Profiling | `RG_ENABLE_PROFILING` | 加 `-finstrument-functions` |
| 内置 OTA 更新器 | `rg_system.c` | 从 GitHub releases 检查并自更新 |

---

## 许可:GPL-2.0,但各核心另有许可

整体是 **GPL-2.0**(`COPYING`)。但每个核心保留自己的许可证:

| 核心 | 许可文件 | 大小 |
|---|---|---|
| nofrendo / gnuboy / pce-go / smsplus | `COPYING` | 约 18 KB,GPL 系 |
| handy | `license.txt` | **908 字节**,zlib 风格宽松许可 |
| gw-emulator | `LICENSE` | 35 KB |
| gwenesis | `LICENSE` | 34 KB |
| snes9x | `src/LICENSE` | 7 KB(历史上曾是"非商业"许可,后放开,**商用前务必自行确认**) |
| **fmsx** | **无** | **目录里没有任何许可文件** |

> **注意:** `fmsx/` 是全仓唯一没有许可文件的 app。上游 fMSX(Marat Fayzullin)是"免费但非商业"许可。**如果有商用意图,这一项必须先查清。**

框架自带的第三方库:`cJSON`(MIT)、`lodepng`(zlib)、`miniz`(MIT)。

---

## 与同类项目的区别

### vs RetroESP32

|RetroESP32| 是 retro-go 的**下游用户** —— 它把 retro-go 作为 git submodule 之一(`Emulators/retro-go`)。

| | retro-go | RetroESP32 |
|---|---|---|
| 定位 | 模拟器前端 + 核心 | 启动器 + ROM 管理器,核心靠 submodule |
| 最后实质更新 | 活跃(2026-01 仍在 push) | 停在 2021~2022 |
| ESP-IDF | 4.4 ~ 5.3 | **v3.2(已 EOL)** |
| 构建系统 | CMake | 老式 Make(`make/project.mk`) |
| 外部依赖 | **零** | 12 个 submodule,多个上游已失效 |
| 支持芯片 | esp32 / s2 / s3 / **p4** | 仅原版 esp32 |
| 模拟器源码 | 仓库内,完整 | 几乎全在 submodule 里 |
| 许可 | GPL-2.0 | CC BY-SA 4.0 |

**结论:要做新项目,直接用 retro-go。** RetroESP32 的价值在于它的 launcher GUI 设计和多分区 OTA 方案,可以作为参考读物。

### vs RetroArch

| | RetroArch | retro-go |
|---|---|---|
| 架构 | 前端 + 动态加载核心(libretro) | 全部静态编译进 flash |
| 切换程序 | 进程内切换 | **切换启动分区 + 重启** |
| 核心来源 | libretro 标准接口 | vendored 后逐个手工改造 |
| 目标平台 | 通用 | ESP32 系列为主 |

retro-go 借鉴了 RetroArch 的**视觉风格**(上游 README:"Drawing inspiration from the popular RetroArch"),但架构完全不同 —— 因为 ESP32 上没有动态加载的余地。

### vs ESPlay

ESPlay(`esplay-retro-emulation`)是 retro-go 的前身之一,retro-go 的 `rg_*` 框架和 target 机制都源于它。ESPlay 现在基本停止维护。

---

## 动手:读代码的推荐路径

不要从 `rg_system.c`(47 KB)开始,会淹死。按这个顺序:

| 步骤 | 读什么 | 花多久 | 收获 |
|---|---|---|---|
| 1 | `BUILDING.md` + `PORTING.md` | 20 分钟 | 全局观:怎么编、怎么加板卡 |
| 2 | `rg_tool.py`(250 行) | 15 分钟 | 构建与分区机制,见 [02 构建系统](Guide-02-BuildSystem) |
| 3 | `targets/odroid-go/config.h`(105 行) | 10 分钟 | 硬件描述长什么样,注释最全 |
| 4 | `components/retro-go/rg_system.h`(10 KB) | 20 分钟 | 框架 API 全貌 |
| 5 | `retro-core/main/main.c`(33 行) | 5 分钟 | app 分发机制 |
| 6 | `retro-core/main/main_nes.c`(10 KB) | 30 分钟 | **一个完整的 port 文件怎么写** |
| 7 | 你关心的核心 | 按需 | — |

前 6 步加起来不到 2 小时,读完就能改代码了。

---

## 常见误解对照表

| 误解 | 实际 |
|---|---|
| retro-go 是一个 ESP-IDF 工程 | 是 **5 个**独立工程 + 1 个 Python 包装器 + 1 个打包器 |
| 用 git submodule 管理模拟器核心 | **vendored**,直接复制进仓库,零外部依赖 |
| 核心是原版开源模拟器 | 都被**大幅改造**过以适应 ESP32 的内存与性能约束 |
| 像 RetroArch 那样动态加载核心 | 全部静态编译,靠切换 OTA 分区来换程序 |
| 只能跑在 ESP32 上 | 有 SDL2 桌面构建路径(虽然标注 Broken),架构上可移植 |
| 所有 16 个 target 都能用 | 只有 `odroid-go` 和 `mrgc-g32` 有 CI 覆盖,3 个明确标注 Broken |
| GPL-2.0 覆盖全部内容 | 各模拟器核心有自己的许可证,`fmsx` 甚至没有许可文件 |

---

## 小结

| 你以为 | 实际 |
|---|---|
| 一个模拟器合集 | 一个**为受限硬件重新设计的运行时框架** + 一堆被改造过的 vendored 核心 |
| 代码都在核心里 | 原创价值集中在 `components/retro-go/`(3.7 MB 框架),核心是借来的 |
| 换板子要改很多代码 | 加一个 target 目录(3 个文件)即可,**前提是硬件符合框架的三个假设**:SPI 屏、物理按键、哑 I2S DAC |
| ESP32 代码到处都是 | 被严格隔离在 port 文件和 `rg_*` 框架里,核心是干净的 C/C++ |

最后一条是理解移植难度的关键。当硬件**不符合**那三个假设时(比如 ESP32-P4 的 MIPI-DSI 触摸屏开发板),移植就不是"加个 target 目录"那么简单了 —— 这正是 [P4 移植专题](P4-01-Board-And-Gap) 要讲的内容。

---

## 下一步

- 想知道这 5 个 app 怎么编译、怎么打包 → [02 构建系统](Guide-02-BuildSystem)
- 想知道它们烧进设备后怎么互相切换 → [03 运行时架构](Guide-03-RuntimeArch)
- 想知道 target 那三个文件具体写什么 → [04 HAL 与 target 机制](Guide-04-HAL-And-Targets)
- 想看一个硬件完全不符合框架假设的移植实例 → [P4-01 板卡与差距分析](P4-01-Board-And-Gap)
- 遇到不认识的术语 → [术语表](Glossary)
