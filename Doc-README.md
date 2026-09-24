# 项目说明

> 译自 [`README.md`](https://github.com/ducalex/retro-go/blob/master/README.md)
> 上游基线 commit:`4ced1206`(2026-01-19) · 翻译日期:2026-09-24
> 本文可能已过时。如有冲突,**以英文原文为准**。

---

# 目录

- 描述
- 安装
- 使用
- 常见问题
- 开发
- 致谢
- 许可

# 描述

Retro-Go 是一个用于在基于 ESP32 的设备上玩复古游戏的固件(官方支持的是 ODROID-GO 和 MRGC-G32,其他设备见[这份列表](https://github.com/ducalex/retro-go/blob/master/components/retro-go/README.md))。项目由一个 launcher 和六七个应用组成,这些应用都经过了深度优化,在不降低兼容性的前提下压缩了 CPU、内存和 flash 的占用。

## 支持的系统

- 任天堂:**NES、SNES(慢)、Gameboy、Gameboy Color、Game & Watch**
- 世嘉:**SG-1000、Master System、Mega Drive / Genesis、Game Gear**
- Coleco:**Colecovision**
- NEC:**PC Engine**
- Atari:**Lynx**
- 其他:**DOOM**(含 mod)

## Retro-Go 的特性

- 游戏内菜单
- 收藏夹与最近游玩
- GB 调色板、RTC 调整与保存
- NES 调色板、PAL ROM、NSF 支持
- 更多模拟器与应用
- 缩放与滤镜选项
- 更好的性能与兼容性
- 加速 / 快进
- 可定制的 launcher
- 封面图与存档截图预览
- 每个游戏多个存档槽
- WiFi 文件管理器
- 以及更多

## 截图

原文此处内嵌了 `assets/retro-go-preview.jpg`,可在[上游仓库](https://github.com/ducalex/retro-go#screenshots)查看。

# 安装

## ODROID-GO

1. 从[发布页](https://github.com/ducalex/retro-go/releases/)下载 `retro-go_1.x_odroid-go.fw`,复制到 SD 卡的 `/odroid/firmware`
2. 按住 B 键开机
3. 在文件列表里选中 retro-go 并烧录

## MyRetroGameCase G32 (GBC)

1. 从[发布页](https://github.com/ducalex/retro-go/releases/)下载 `retro-go_1.x_mrgc-g32.fw`,复制到 SD 卡的 `/espgbc/firmware`
2. 按住 MENU(音量旋钮)开机
3. 在文件列表里选中 retro-go 并烧录

## 其他设备

1. 从[发布页](https://github.com/ducalex/retro-go/releases/)下载适合你设备的 `.img`
2. 用 USB 线把设备连到电脑
3. 用 esptool 烧录镜像:
   - [命令行版](https://github.com/espressif/esptool/releases/):执行 `esptool.py write_flash --flash_size detect 0x0 retro-go_*.img`
   - [网页版](https://espressif.github.io/esptool-js/):连接设备,点 Erase Flash,然后选中你的 `.img` 文件并把地址设为 `0x0`,最后点 Program

你的设备可能需要额外步骤(比如开机时按住某个键)、不同的 esptool 参数,或者特殊的线材。如果上面的步骤失败,你可能需要向厂商询问烧录新固件的方法。

如果你的设备尚未被支持,或者没有预编译版本,可以查阅下面的[开发](#开发)一节了解如何为你的设备构建。

# 使用

## 游戏封面 / 美术图

游戏封面应放在 SD 卡根目录的 `romart` 文件夹里。你可以在[这里](https://github.com/ducalex/retro-go-covers)获取现成的封面包。Retro-Go 也兼容更老的 Go-Play romart 包。

你可以自己创建 PNG 图片(160x168,8bit)来补齐缺失的封面。支持两种命名方式:

- **基于文件名**:`/romart/nes/Super Mario.png`(注意**不带** ROM 扩展名)
- **基于 CRC32**:`/romart/nes/A/ABCDE123.png`,其中 `nes` 与 ROM 所在文件夹同名,`ABCDE123` 是该游戏的 CRC32(在 launcher 里按 A 再选 Properties 可以查到),`A` 是 CRC32 的首字符

**注意:** 基于 CRC32 的方式(现成封面包用的就是这种)比基于文件名的方式**慢得多**。它的用处在于:即使文件名千差万别,只要 CRC 相同就能命中同一张图。但如果你是自己生成封面,建议用基于文件名的格式,并把 SD 卡上所有基于 CRC 的封面删掉,以提升响应速度。

## BIOS 文件

部分模拟器支持加载 BIOS。文件应放在以下位置:

- GB:`/retro-go/bios/gb_bios.bin`
- GBC:`/retro-go/bios/gbc_bios.bin`
- FDS:`/retro-go/bios/fds_bios.bin`
- MSX:在 `/retro-go/bios/msx/` 文件夹里放入 `MSX.ROM`、`MSX2.ROM`、`MSX2EXT.ROM`、`MSX2P.ROM`、`MSX2PEXT.ROM`、`FMPAC.ROM`、`DISK.ROM`、`MSXDOS2.ROM`、`PAINTER.ROM`、`KANJI.ROM`

## Game & Watch

ROM 必须用 [LCD-Game-Shrinker](https://github.com/bzhxx/LCD-Game-Shrinker) 打包,教程见[这里](https://gist.github.com/DNA64/16fed499d6bd4664b78b4c0a9638e4ef)。

## WiFi

要使用 WiFi,你需要创建配置文件 `/retro-go/config/wifi.json`。最多可以定义 4 个不同的网络,之后在菜单里选择。内容格式如下:

```json
{
  "ssid0": "my-network",
  "password0": "my-password",
  "ssid1": "my-other-network",
  "password1": "my-password",
  "ssid2": "my-third-network",
  "password2": "my-password",
  "ssid3": "my-last-network",
  "password3": "my-password"
}
```

### 时间同步

时间同步在 launcher 里、成功连上网络之后立即进行。方式是访问 `pool.ntp.org` 走 NTP,**目前无法关闭**。时区可以在 launcher 的选项菜单里配置。

### 文件管理器

你可以在 retro-go 的 *about* 菜单里找到设备的 IP。然后在 PC 上访问 `http://192.168.x.x/` 即可打开文件管理器。

## 外部 DAC(耳机)

Retro-Go 支持 [ODROID-GO 的外部 DAC 改装](https://github.com/backofficeshow/odroid-go-audio-hat),可以通过耳机输出高质量音频。在菜单里切到 `Audio Out: Ext DAC` 即可启用。

引脚定义:

| GO 引脚 | PCM5102A 引脚 |
|---|---|
| 1 | GND |
| 2 | - |
| 3 | LCK |
| 4 | DIN |
| 5 | BCK |
| 6 | VIN |
| 7 | - |
| 8 | - |
| 9 | - |
| 10 | - |

# 常见问题

## 黑屏 / 反复重启

Retro-Go 通常能自动检测并处理应用崩溃和卡死。但如果你确实陷进了启动循环,可以在开机时按住 `DOWN` 键回到 launcher。

## 音质

GO 上的音量没有被正确衰减,导致高音量档位过响、低音量档位又因为 DAC 分辨率不足而失真。一个快速改善办法是剪断其中一根喇叭线,串联一个 `33 欧姆左右`的电阻。焊接效果更好但不是必须的,把线拧紧固也能用。[更彻底的方案见这里](https://wiki.odroid.com/odroid_go/silent_volume)。另外你也可以用前文提到的耳机 DAC 改装。

## Game Boy SRAM(即存档 / 电池 / 备份 RAM)

在 Retro-Go 里,**即时存档(save state)能给你最好、最可靠的存档体验**。话虽如此,如果你确实需要或想用 SRAM 存档,请继续往下看。SRAM 格式与 VisualBoyAdvance 兼容,所以可以用它来导入或导出存档。

你可以在选项菜单里配置自动 SRAM 保存。延迟设长一些能减少卡顿,代价是断电太快会丢数据。另外注意:**恢复**一个游戏时,如果存在即时存档,Retro-Go 会优先使用即时存档。

## ZIP 文件

现在大多数 Retro-Go 应用都支持 ZIP 文件。ZIP 压缩包里**应当只含一个 ROM 文件,别的东西都不要放**。ZIP 支持还取决于可用内存,不幸的是较大的 ROM 在某些设备上可能加载失败。

# 开发

如果你想构建或修改 Retro-Go,可以在以下文档里找到帮助:

- 构建说明:[构建指南(译)](Doc-BUILDING)
- 主题制作说明:[主题制作(译)](Doc-THEMING)
- 移植说明:[移植指南(译)](Doc-PORTING)
- 翻译说明:[本地化(译)](Doc-LOCALIZATION)

# 致谢

- NES/GBC/SMS 模拟器和基础库最初来自 crashoverride 的[官方 Go-Play 固件](https://github.com/othercrashoverride/go-play)的 "Triforce" 分支,作者包括 crashoverride、Nemo1984 以及许多其他人
- launcher 的设计最初受 [pelle7 的 go-emu](https://github.com/pelle7/odroid-go-emu-launcher) 启发 / 复制而来
- PCE-GO 是 [HuExpress](https://github.com/kallisti5/huexpress) 的分支,[pelle7 的移植版](https://github.com/pelle7/odroid-go-pcengine-huexpress/)被用作参考
- Lynx 模拟器是 [libretro-handy](https://github.com/libretro/libretro-handy) 的移植
- SNES 模拟器是 [Snes9x 2005](https://github.com/libretro/snes9x2005) 的移植
- DOOM 引擎是 [PrBoom 2.5.0](http://prboom.sourceforge.net/) 的移植
- Genesis 模拟器是 bzhxx 的 [Gwenesis](https://github.com/bzhxx/gwenesis/) 的移植
- Game & Watch 模拟器是 bzhxx 的 [lcd-game-emulator](https://github.com/bzhxx/lcd-game-emulator) 的移植
- MSX 模拟器是 Marat Fayzullin 的 [fMSX](https://fms.komkon.org/fMSX/) 的移植
- PNG 支持由 [lodepng](https://github.com/lvandeve/lodepng/) 提供
- PCE 封面图来自 [Christian_Haitian](https://github.com/christianhaitian)
- 部分图标来自 [Rokey](https://iconarchive.com/show/seed-icons-by-rokey.html)
- 背景图来自 [es-theme-gbz35](https://github.com/rxbrad/es-theme-gbz35)
- 特别感谢 [RGHandhelds](https://www.rghandhelds.com/) 和 [MyRetroGamecase](https://www.myretrogamecase.com/) 寄来一台 [G32](https://www.myretrogamecase.com/products/game-mini-g32-esp32-retro-gaming-console-1) 设备
- 感谢 [ODROID-GO](https://forum.odroid.com/viewtopic.php?f=159&t=37599) 社区对 retro-go 开发的鼓励

# 许可

本项目中的所有内容都以 [GPLv2 许可证](https://github.com/ducalex/retro-go/blob/master/COPYING) 授权,以下组件除外:

- `fmsx/components/fmsx`(MSX 模拟器,自定义非商业许可)
- `handy-go/components/handy`(Lynx 模拟器,zlib)

---

## 译者注

### "六七个应用"的实际构成

原文说 "a launcher and half a dozen applications"。落到构建系统上是 **5 个独立的 ESP-IDF 工程**:

| 工程 | 内容 |
|---|---|
| `launcher` | 文件浏览、封面、设置、WiFi 文件管理器 |
| `retro-core` | 8 个系统的核心,运行时按 `app->configNs` 字符串分派 |
| `prboom-go` | DOOM |
| `gwenesis` | Mega Drive / Genesis |
| `fmsx` | MSX |

`retro-core` 里那 8 个系统是 NES、SNES、GB、GBC、SMS、GG、SG-1000、Colecovision、PC Engine、Lynx、Game & Watch 中的一部分,加上 PCE 与 Lynx 的独立工程,总共 **10 个模拟器核心**。它们不是"应用",而是被打包进同一个可执行体里。详见 [03 运行时架构](Guide-03-RuntimeArch)。

应用之间切换的机制是**改 OTA boot 分区再 `esp_restart()`**,不是常规的函数调用返回。这是理解 retro-go 分区表设计的关键。

### SNES 标注"慢",但在 P4 上结论会变

原文在 SNES 后面标了 `(slow)`,那是针对 240 MHz Xtensa ESP32 说的。本 fork 的目标 ESP32-P4 是 **400 MHz 双核 RISC-V**,且 P4 rev v3.0+ 会自动选中 400 MHz。SNES 的可用性会明显改善,但**尚未在硬件上实测**。

### WiFi 一节对本 fork 基本不适用

ESP32-P4 **本身没有射频**。这块板卡的 WiFi 是通过一颗 ESP32-C6 走 SDIO(ESP-Hosted 协议)提供的,占用 SDMMC slot1。

这意味着:

- `wifi.json`、NTP 时间同步、Web 文件管理器这三项功能**默认不可用**
- 要启用必须引入 ESP-Hosted 组件,而它是 Apache-2.0 许可 —— 与本仓库的 GPL-2.0 存在冲突,详见 [许可声明](License)
- 构建时用 `--no-networking` 可以整体编译掉网络代码。实测 `esp_wifi` 在 P4 上仍能链接通过,所以这个开关**不是必需的**,只是为了减小体积

### 封面 160x168 与本 fork 的逻辑分辨率不匹配

原文要求封面是 160x168 的 8bit PNG。本 fork 的逻辑分辨率是 **320x512**(物理屏 800x1280,放大 2.5 倍),launcher 的布局坐标和上游一致,所以封面尺寸应当仍是 160x168 —— 但**主题背景图是硬编码的 320x240**,与 320x512 不符。这一点在 [主题制作(译)](Doc-THEMING) 里已标注为待验证。

### 本 fork 的目标设备不在官方支持列表里

原文说官方支持 ODROID-GO 和 MRGC-G32。ESP32-P4-WIFI6-DEV-KIT 是本 fork 自行添加的 target,目录名 `esp32-p4-wifi6-devkit`,对应宏 `RG_TARGET_ESP32_P4_WIFI6_DEVKIT`。

### `.fw` 与 `.img` 的区别,以及本 fork 只用 `.img`

原文的安装一节里,ODROID-GO 和 G32 用 `.fw`,其他设备用 `.img`。区别是:

- `.fw` 是给设备**自带的固件刷写器**读的,带一个头部结构
- `.img` 是**完整 flash 镜像**,从 `0x0` 开始直接写,用 esptool 烧

本 fork 的 `env.py` 里设了 `FW_FORMAT = "none"`,即**只产出 `.img`**。原文那句"务必使用 `.img` 的步骤,而不是 `.fw` 的"就是针对这种情况。

### 常见问题一节大部分是 ODROID-GO 专属的

四条里只有两条对本 fork 有意义:

| 原文条目 | 对本 fork 是否适用 |
|---|---|
| 黑屏 / 反复重启 | **不适用** —— 解决办法是开机按住 `DOWN` 键,而这块板卡没有物理按键。等价手段尚未设计 |
| 音质 | **不适用** —— 整条是 ODROID-GO 的喇叭硬件改装。本板卡用 ES8311 codec 走 I2S1,PA 使能在 GPIO53(高有效) |
| Game Boy SRAM | **适用** —— 纯软件行为,与硬件无关 |
| ZIP 文件 | **适用,且条件更好** —— 原文说 ZIP 支持取决于可用内存,本板卡有 32 MB PSRAM(HEX 模式) |

黑屏那条值得单独记一笔:retro-go 靠"开机时按住某个键"来逃回 launcher,这是所有 target 的通用逃生舱。本板卡没有按键,所以**必须用触摸屏或 USB HID 实现等价功能**,否则一旦某个 app 崩溃就只能重烧固件。这属于 P3 输入阶段要解决的问题。

### 音频在本 fork 里是关闭的

原文没有独立讲音频,但值得一提:IDF 5.5 **删除了 `driver/i2s.h`**,而 `drivers/audio/i2s.c` 引用了它。好在那个 include 位于 `#if RG_AUDIO_USE_INT_DAC || RG_AUDIO_USE_EXT_DAC` 内部,本 fork 的 `config.h` 把两者都设成 `0`,于是整段被编译掉,P0 构建得以通过。

ES8311 的正确驱动属于后续阶段,需要按 IDF 5.5 的 `driver/i2s_std.h` 新 API 重写。

### 许可一节漏了一个对本 fork 影响最大的冲突

原文列出的两个例外(fmsx 非商业、handy zlib)都是**仓库内已有的** vendored 代码,不影响你构建。真正会卡住移植工作的是**外部组件的许可证**:

Apache-2.0 只与 GPL-3.0 兼容,与 GPL-2.0 **不兼容**。所以任何 Apache-2.0 的组件(包括乐鑫官方 BSP、`waveshare/esp_lcd_jd9365`、ESP-Hosted)都**不能作为依赖引入本仓库**。

规避办法是提取事实性数据而非引用代码。本 fork 处理 JD9365 屏幕初始化序列时就是这么做的:写脚本从厂商源码里把那 200 条 DCS 命令提取成 `{cmd, val, delay_ms}` 数组,放进自己的 GPL 头文件。完整说明见 [许可声明](License)。

---

## 相关页面

- [01 项目全景](Guide-01-Overview) —— 这个仓库到底是什么、怎么读
- [03 运行时架构](Guide-03-RuntimeArch) —— 5 个工程、10 个核心、OTA 切换机制
- [07 模拟器核心](Guide-07-EmulatorCores) —— 各核心的来源与移植方式
- [构建指南(译)](Doc-BUILDING) —— 构建与烧录步骤
- [移植指南(译)](Doc-PORTING) —— 添加新 target 的步骤
- [主题制作(译)](Doc-THEMING) —— 定制 launcher 外观
- [本地化(译)](Doc-LOCALIZATION) —— 添加翻译
- [许可声明](License) —— GPLv2 与各核心的许可证差异
- [P4-01 板卡与差距分析](P4-01-Board-And-Gap) —— 本 fork 的硬件盘点
