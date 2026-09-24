# 构建指南

> 译自 [`BUILDING.md`](https://github.com/ducalex/retro-go/blob/master/BUILDING.md)
> 上游基线 commit:`4ced1206`(2026-01-19) · 翻译日期:2026-09-24
> 本文可能已过时。如有冲突,**以英文原文为准**。

---

# 目录

- 构建 Retro-Go
- 移植 Retro-Go
- IDE 支持

# 构建 Retro-Go

## 前置条件

你需要一个可用的 [esp-idf](https://docs.espressif.com/projects/esp-idf/en/release-v4.4/esp32/get-started/index.html#get-started-get-prerequisites) 安装。**支持 4.4 到 5.3 版本。**

*注:截至 retro-go 1.44,我用的是 4.4.8。1.35 到 1.43 我用的是 4.3。1.20 到 1.34 版本用的是 ESP-IDF 4.1。*

### ESP-IDF 补丁

要获得完整功能,可能需要给 esp-idf 打补丁。补丁位于 `tools/patches`,可以打到你全局的 esp-idf 安装上,**不会影响你的其他项目/设备**。

- `sdcard-fix`:对 ODROID-GO(及其克隆板)而言这个补丁是**必需**的。
- `panic-hook`:用于帮助用户上报 bug,详见下面的《捕获崩溃日志》。该补丁是可选的,但推荐打上。

## 获取代码

推荐使用 git,但你也可以从项目主页下载 zip 并解压 —— **Retro-Go 没有外部依赖**。

retro-go 通常有两个活跃的 git 分支:

- `master` 包含最近一次发布的代码,通常经过测试且已知可用
- `dev` 包含开发中的代码,会在下次发布时合并进 master,**通常未经测试**

```
git clone -b <branch> https://github.com/ducalex/retro-go/
```

## rg_tool.py

ESP-IDF 的 `idf.py` 本身无法在一个项目里管理多个应用(构建多应用镜像、烧录到正确的分区、单条构建命令等等)。必须改用 `rg_tool.py`,它会把正确的参数传给 `idf.py` 和其他工具。

为简洁起见,本文档列出的所有命令都省略了你很可能会用到的额外参数,比如 `--target` 和 `--port`。这两个参数也可以通过环境变量指定,分别是 `RG_TOOL_TARGET` 和 `RG_TOOL_PORT`。

运行 `python rg_tool.py --help` 查看全部可用的参数和命令。

## 构建全部内容并生成固件镜像

- 生成一个 `.fw` 文件,可通过 odroid-go-firmware 或 odroid-go-multi-firmware 从 SD 卡安装:
  `python rg_tool.py build-fw`,或 `python rg_tool.py release`(清理后构建)
- 生成一个 `.img` 文件,可用 esptool.py 通过串口烧录:
  `python rg_tool.py build-img`,或 `python rg_tool.py release`(清理后构建)

想要更小的构建,你也可以指定要哪些应用,例如只要启动器 + DOOM:

1. `python rg_tool.py build-fw launcher prboom-go`

> **注意:** 名为 `retro-core` 的应用包含以下模拟器:NES、PCE、G&W、Lynx,以及 SMS/GG/COL。因此这些模拟器**无法被单独选择**。打包在一起的原因纯粹是体积 —— 合起来只占 700KB,而分开构建时接近 3MB。

## 首次烧录镜像

一旦我们成功构建了镜像文件(`.img` 或 `.fw`),就必须把它烧录到设备上。

要用 `rg_tool.py` 烧录 `.img` 文件,运行:

```
python rg_tool.py --target (target) --port (usbport) install (apps)
```

要用 `esptool.py` 烧录 `.img` 文件,运行:

```
esptool.py write_flash --flash_size detect 0x0 retro-go_*.img
```

要烧录 `.fw` 文件:

具体步骤取决于你的设备,参阅 [项目简介(译)](Doc-README) 的安装章节。

## 构建、烧录并监视单个应用,以加快开发速度

完整的 Retro-Go 镜像必须至少烧录一次(参阅上一节),但在那之后,就可以单独烧录和监视各个应用,以缩短开发迭代时间。

1. 烧录:`python rg_tool.py --port=COM3 flash prboom-go`
2. 监视:`python rg_tool.py --port=COM3 monitor prboom-go`
3. 烧录后监视:`python rg_tool.py --port=COM3 run prboom-go`

## Windows

在 Windows 上运行 `./rg_tool.py ...` 可能会调用到错误的 Python 解释器(导致构建失败),甚至可能什么都不做。这种情况下你应该改用 `python rg_tool.py ...`。

## 修改启动器的图片

启动器使用的所有图片(页眉、标志)都位于 `themes/default`。如果你编辑了它们,**必须运行 `tools/gen_images.py` 脚本来重新生成 `launcher/main/images.c`**。关于图片格式的细节,参阅 [主题制作](Doc-THEMING)。

## 更新翻译

添加新菜单项或屏上消息时,它们应当被翻译。Retro-Go 使用一套类似 gettext 的系统,作为开发者,你唯一的任务是把字符串包在 `_(...)` 里。参阅 [本地化](Doc-LOCALIZATION) 了解如何添加实际的译文。

## 捕获崩溃日志

发生 panic 时,Retro-Go 有能力把调试信息保存到 `/sd/crash.log`。这为用户提供了一条简单的途径来恢复 backtrace(往往还有更多信息),而无需安装驱动和串口软件。

一个 weak hook 被装进了 esp-idf panic 的 putchar,使我们能把每个字符保存在 RTC RAM 里。然后在系统复位之后,我们可以把那些数据搬到 SD 卡上。你会在 `tools/patches` 里找到启用此功能所需的一个小 esp-idf 补丁。

要解析 backtrace,你需要该应用的 elf 文件。如果丢了,可以通过**使用相同的 esp-idf 和 retro-go 版本**重新构建该应用来重建它。然后就可以运行:

```
xtensa-esp32-elf-addr2line -ifCe app-name/build/app-name.elf
```

# 移植 Retro-Go

## ESP32

为新的 ESP32 设备做移植的说明,见 [移植指南](Doc-PORTING)。

## 其他架构

我不想在这个仓库里维护非 ESP32 的移植,但如果我能做一些小改动来让你自己的移植更容易,请告诉我!Retro-Go 的绝对最低要求大致是:

- 处理器:200MHz 32 位小端
- 内存:2MB
- 编译器:C99(handy-go 还需要 C++03)

虽然所有应用都为了我们受限的需求被大幅修改甚至重新设计过,但我们特别注意**把 Retro-Go 和 ESP32 专属的代码严格限制在它们的 port 文件(`main.c`)里**。这使得在你自己的代码库里复用它们非常容易!

# IDE 支持

## VS Code

Retro-Go 附带一个 VS Code 工作区文件,其中包含 C/C++ 扩展的配置。

要让 intellisense 正常工作,你必须在**全局**配置文件里定义一些路径:

````json
    "retro-go.sdk-path": "C:/espressif/frameworks/esp-idf-v5.0.4",
    "retro-go.tools-path": "C:/espressif/tools/xtensa-esp32-elf/esp-2021r2-patch3-8.4.0/xtensa-esp32-elf",
````

目前不支持 Clangd,因为我还没找到办法让它在我们的多文件夹工作区里好好工作。

---

## 译者注

### IDF 版本:本文声明的 4.4~5.3 已被实践突破

原文说"支持 4.4 到 5.3",作者自己用 4.4.8。但本 fork 在 **IDF v5.5.4** 上成功构建了全部 5 个应用(ESP32-P4 / RISC-V),零编译错误。详见 [P4-02 target 搭建与 P0 编译](P4-02-Target-Setup)。

超出声明范围仍能工作的原因,是 `components/retro-go/CMakeLists.txt` 里的版本分支写的是 `IDF_VERSION_MINOR GREATER 2`(即 5.3+),5.5 会落进这个分支。**但这是巧合而非承诺** —— 5.5 上确实有两个坑:

1. `driver/i2s.h` 已被删除。`drivers/audio/i2s.c` 引用了它,但该 include 在 `#if RG_AUDIO_USE_INT_DAC || RG_AUDIO_USE_EXT_DAC` 内部,两个都设 0 即可整体编译掉
2. `driver/adc.h` 被移到了 `components/driver/deprecated/`,但该目录仍在 include 路径上(`components/driver/CMakeLists.txt` 里 `set(includes "deprecated" ...)`),所以能解析

**注意 P4 需要 IDF 5.3 以上**,4.4 无法构建 P4。

### `addr2line` 的工具名前缀取决于芯片架构

原文给的命令是 `xtensa-esp32-elf-addr2line`,那只适用于 Xtensa 芯片(ESP32 / S2 / S3)。**RISC-V 芯片(P4 / C3 / C6 / H2)要用 `riscv32-esp-elf-addr2line`。**

### "没有外部依赖"这句话的准确含义

原文说 "Retro-Go has no external dependencies"。这是指**不需要 git submodule、不需要额外下载组件**,因为所有核心和库都 vendored 在仓库里。

但它**不等于**"不需要联网"。如果引入了 IDF 的托管组件(`idf_component.yml`),首次构建仍需联网拉取。本 fork 刻意避免引入任何托管组件,原因见 [许可声明](License) 里关于 Apache-2.0 与 GPL-2.0 不兼容的说明。

### `install` 命令的参数

原文写的是 `python rg_tool.py --target (target) --port (usbport) install (apps)`。实际上 `install` 会先构建再烧录整个镜像,`(apps)` 部分决定哪些应用被打进镜像。

首次烧录建议不指定 apps(即全部),因为**分区表必须一次性写对** —— 之后才能用 `flash <app>` 做单应用增量刷写(`flash_app()` 会先从设备的 `0x8000` 读回分区表)。

### 关于 `dev` 分支

原文说 `dev` "通常未经测试"。本 fork 基于 `master`(`4ced1206`)。上游还有若干特性分支(`input-drivers`、`launcher-core`、`negeopocket`、`duke3d`、`background-previews`、`snes9x-fcipaq`、`Snes9x-1.60-old`、`test-sticky-center`),都是进行中的实验,**不要用于生产**。

### 原文未提但实际必需的 sdkconfig 配置

原文的《前置条件》没有提到 target 的 `sdkconfig` 必须包含分区表配置。缺了会撞上 IDF 默认的 1 MB `factory` 分区并导致 `app_check_size` 失败:

```
CONFIG_PARTITION_TABLE_CUSTOM=y
CONFIG_PARTITION_TABLE_CUSTOM_FILENAME="../partitions.csv"
CONFIG_PARTITION_TABLE_FILENAME="../partitions.csv"
```

完整的必需配置清单见 [04 HAL 与 target 机制](Guide-04-HAL-And-Targets)。

### 原文未提的构建产物位置

| 产物 | 位置 |
|---|---|
| 各 app 的 bin | `<app>/build/<app>.bin` |
| 各 app 的 elf | `<app>/build/<app>.elf`(解析 crash.log 要用) |
| 最终镜像 | 仓库根目录,`retro-go_<版本>_<target>.img`,**全小写** |
| 构建日志 | `<app>/build/log/idf_py_std{out,err}_output_<pid>` |

版本号来自 `git describe --tags --abbrev=5 --dirty --always`,所以工作区有未提交改动时会带 `-dirty` 后缀。

`partitions.csv` / `partitions.bin` / `sdkconfig` / `build/` / `*.img` / `*.fw` / `*.zip` 都在 `.gitignore` 里。

### 关于 VS Code 配置

原文要求在**全局**配置里设 `retro-go.sdk-path` 和 `retro-go.tools-path`。注意示例给的是 `xtensa-esp32-elf` 路径 —— 如果你的目标是 RISC-V 芯片(P4/C 系列),要换成 `riscv32-esp-elf` 的路径,否则 intellisense 会报找不到头文件。

---

## 相关页面

- [02 构建系统](Guide-02-BuildSystem) —— 本篇的机制详解(两份分区表、`rg_tool.py` 的四件事、`.fw` 与 `.img` 的区别)
- [移植指南(译)](Doc-PORTING) —— 添加新 target 的步骤
- [04 HAL 与 target 机制](Guide-04-HAL-And-Targets) —— target 三件套详解
- [P4-02 target 搭建与 P0 编译](P4-02-Target-Setup) —— 一个完整的从零构建实例
