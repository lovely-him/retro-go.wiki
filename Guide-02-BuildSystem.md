# 02 构建系统

> **本篇目标**:读完你应该能自己编译出固件,并且清楚每一个产物是从哪一步、由哪个脚本生成的。
>
> **前置知识**:会用命令行;对 ESP-IDF 有基本概念即可,不需要熟悉。
>
> **对应上游文档**:[构建指南(译)](Doc-BUILDING) 是命令手册,本篇解释**为什么是这样**。

---

## 一句话结论

> **retro-go 不能用 `idf.py` 直接编译。** 必须用它自己的包装脚本 `rg_tool.py`。

这不是作者的偏好,而是结构上的必然 —— 下面会解释清楚。

---

## 第一层理解:retro-go 不是"一个程序",而是"5 个程序 + 1 个打包器"

打开仓库根目录,你会看到 5 个平级的目录,每一个都是一个**独立完整的 ESP-IDF 工程**:

| 目录 | 产物 | 内容 | 实测体积(P4/RISC-V) |
|---|---|---|---|
| `launcher/` | `launcher.bin` | 启动器、GUI、设置、Wi-Fi 文件管理器 | 591 KB |
| `retro-core/` | `retro-core.bin` | **8 个系统合一**:NES / GB / GBC / SNES / SMS / GG / Coleco / PCE / Lynx / Game&Watch | 1.16 MB |
| `gwenesis/` | `gwenesis.bin` | Sega Genesis / Mega Drive(含 M68K + Z80 双 CPU) | 1.15 MB |
| `prboom-go/` | `prboom-go.bin` | DOOM(支持 mod) | 1015 KB |
| `fmsx/` | `fmsx.bin` | MSX / MSX2 | 815 KB |

每个目录里都有自己的 `CMakeLists.txt`、`main/`、`components/`。它们**共享**根目录的 `components/retro-go/`(框架)和 `base.cmake`(公共编译选项)。

```
retro-go/
├── base.cmake              ← 5 个工程共享的 CMake 宏
├── rg_tool.py              ← 构建入口(250 行 Python)
├── components/retro-go/    ← 共享框架 + 16 个硬件 target
├── launcher/               ← ESP-IDF 工程 1
├── retro-core/             ← ESP-IDF 工程 2
│   └── components/         ← 7 个模拟器核心源码在这里
├── gwenesis/               ← ESP-IDF 工程 3
├── prboom-go/              ← ESP-IDF 工程 4
├── fmsx/                   ← ESP-IDF 工程 5
└── tools/
    ├── mkfw.py             ← 把 5 个 bin 打包成一个镜像
    └── patches/            ← 需要打给 ESP-IDF 本身的补丁
```

### 为什么要拆成 5 个?

**因为放不下。** ESP32 的内存和 flash 都很紧张,不可能把所有模拟器链进一个巨大的 ELF。

拆开后,每个 app 是独立固件,烧到各自的 flash 分区,运行时通过 **OTA 分区跳转**切换(详见 [03 运行时架构](Guide-03-RuntimeArch))。

### 那为什么 `retro-core` 里又塞了 8 个系统?

上游 `BUILDING.md` 给的答案是**体积**:

> The reason for the bundling is simply size, together they account for a mere **700KB instead of almost 3MB** when they were built separately.

分开编译时,每个 app 都要各自链一份 libc、FreeRTOS 胶水、retro-go 框架 —— 这些重复开销远大于核心本身。合在一起就只付一次。

**代价**是这 8 个系统无法单独裁剪。`rg_tool.py build-fw launcher prboom-go` 可以只编启动器和 DOOM,但没法"只要 NES 不要 SNES"。

---

## 第二层理解:CMake 的三个层次

### 层次 1:`base.cmake` —— 5 个工程的公共部分

全文只有 30 行,但每一行都有讲究:

```cmake
include($ENV{IDF_PATH}/tools/cmake/project.cmake)
set(EXTRA_COMPONENT_DIRS "${CMAKE_CURRENT_LIST_DIR}/components")
```

第一行说明它用的是 **IDF 的现代 CMake 构建系统**(不是 IDF 3.x 时代的 `make/project.mk`)。第二行把根目录的 `components/` 加进来,这样 5 个工程都能找到共享的 `retro-go` 组件。

```cmake
macro(rg_setup_compile_options)
    component_compile_options(
        -D${RG_BUILD_TARGET}=1
        -DRETRO_GO=1
        -fjump-tables -ftree-switch-conversion
        ${ARGV}
    )
```

`-D${RG_BUILD_TARGET}=1` 是**选板卡的关键**。`rg_tool.py` 会传入 `-DRG_BUILD_TARGET=RG_TARGET_ODROID_GO` 之类的值,这里把它变成 C 预处理宏。于是 `components/retro-go/config.h` 就能靠 `#if defined(RG_TARGET_XXX)` 选中对应板卡的配置(见 [04 HAL 与 target 机制](Guide-04-HAL-And-Targets))。

```cmake
    if(IDF_TARGET STREQUAL "esp32")
        component_compile_options(-mfix-esp32-psram-cache-issue -mfix-esp32-psram-cache-strategy=memw)
    endif()
```

这段上面有一段很坦诚的注释,值得原文一读:

> The PSRAM cache bug is responsible for many subtile bugs and crashes. The workaround has a significant performance impact but the alternative is instability... Enabling the fix here instead of sdkconfig prevents the new libc and wifi from being linked in which increases size and reduces performance further. It's not entirely safe but retro-go has been built with the workaround fully disabled for years, so clearly this compromise should be "fine".

翻译:原版 ESP32 有个 PSRAM cache 硬件 bug。在 `sdkconfig` 里开修复会连带链入新版 libc 和 wifi(体积涨、性能降),所以作者选择在编译选项里开,并且只开影响最小的 `memw` 策略。

**注意这个 `if` 只针对 `esp32`**。ESP32-S3、P4 没有这个 bug,所以不会加上 —— 这也是为什么 P4 移植不需要动这里。

### 层次 2:各 app 的 `CMakeLists.txt` —— 5 行

以 `retro-core/CMakeLists.txt` 为例,全文:

```cmake
cmake_minimum_required(VERSION 3.5)
set(COMPONENTS "main retro-go nofrendo gnuboy pce-go gw-emulator handy smsplus snes9x")
set(RG_ENABLE_NETWORKING 0)
include(../base.cmake)
project(retro-core)
```

第 2 行列出了这个 app 包含哪些组件 —— **7 个模拟器核心就是在这里被纳入构建的**。想给 `retro-core` 增删核心,改这一行。

### 层次 3:组件的 `CMakeLists.txt` —— 遗留 API

`components/retro-go/CMakeLists.txt` 用的是 IDF 4.x 时代的**遗留组件写法**:

```cmake
set(COMPONENT_SRCDIRS ". drivers/audio fonts libs/netplay libs/lodepng")
set(COMPONENT_ADD_INCLUDEDIRS ". libs/netplay libs/lodepng")
if((IDF_VERSION_MAJOR EQUAL 5) AND (IDF_VERSION_MINOR GREATER 2)) # esp-idf 5.3+
    set(COMPONENT_REQUIRES "spi_flash fatfs app_update json nvs_flash esp_adc esp_timer esp_psram esp_wifi esp_http_client esp_driver_ledc driver")
elseif(IDF_VERSION_MAJOR EQUAL 5) # esp-idf 5.0 - 5.2
    set(COMPONENT_REQUIRES "...")
else() # esp-idf 4.1 - 4.4
    set(COMPONENT_REQUIRES "...")
endif()

register_component()
```

`register_component()` 是 IDF 的兼容宏(在 IDF 5.5 里仍然存在,位于 `tools/cmake/component.cmake`)。它内部会调 `spaces2list()` 把空格分隔的字符串转成 CMake 列表,再转调现代的 `idf_component_register()`。

**三个 `if` 分支处理的是 IDF 组件改名的历史包袱**:

| 组件 | IDF 4.x | IDF 5.0–5.2 | IDF 5.3+ |
|---|---|---|---|
| ADC 校准 | `esp_adc_cal` | `esp_adc` | `esp_adc` |
| PSRAM | (在别处) | `esp_psram` | `esp_psram` |
| LEDC | (在 `driver` 里) | (在 `driver` 里) | `esp_driver_ledc` |
| 通用驱动 | `driver` | — | `driver` |

这就是 retro-go 能同时支持 IDF 4.4 到 5.3 的原因 —— **不是代码里到处写版本判断,而是把差异集中在依赖声明这一处**。

再往下是优化等级的精细控制:

```cmake
component_compile_options(-Os ...)          # 默认 -Os,因为 cache 小、且这里多数代码不吃性能
set_source_files_properties(
    rg_audio.c rg_display.c rg_utils.c rg_surface.c libs/lodepng/lodepng.c
    PROPERTIES COMPILE_FLAGS -O2)            # 但这几个吃性能,单独给 -O2
```

---

## 第三层理解:`rg_tool.py` 做了 4 件 `idf.py` 做不到的事

`idf.py` 一次只能管一个工程。retro-go 有 5 个工程要按正确顺序编译、按正确地址打包、按分区名单独刷写。这就是 `rg_tool.py`(250 行 Python)存在的理由。

### ① 向每个工程注入 target 与开关

`rg_tool.py:113` 的 `build_app()`:

```python
args = [IDF_PY, "app"]
args.append(f"-DRG_PROJECT_APP={app}")
args.append(f"-DRG_PROJECT_VER={PROJECT_VER}")
args.append(f"-DRG_BUILD_TARGET=RG_TARGET_{re.sub(r'[^A-Z0-9]', '_', device_type.upper())}")
args.append(f"-DRG_BUILD_RELEASE={1 if is_release else 0}")
args.append(f"-DRG_ENABLE_PROFILING={1 if with_profiling else 0}")
args.append(f"-DRG_ENABLE_NETWORKING={0 if no_networking else 1}")
run(args, cwd=os.path.join(os.getcwd(), app))
```

注意 `device_type` 到宏名的转换:目录名 `esp32-p4-wifi6-devkit` → 大写 → 非字母数字全换成下划线 → `RG_TARGET_ESP32_P4_WIFI6_DEVKIT`。**所以 target 目录名一旦定了就不能随便改**,它同时是命令行参数、C 宏名和镜像文件名后缀。

`PROJECT_VER` 是自动从 git 取的:

```python
PROJECT_VER = os.getenv("PROJECT_VER") or subprocess.check_output(
    "git describe --tags --abbrev=5 --dirty --always", shell=True).decode().rstrip()
```

这就是为什么产物文件名长这样:`retro-go_1.46-8-g4ced1-dirty_esp32-p4-wifi6-devkit.img`。`-dirty` 表示工作区有未提交改动。

### ② 动态生成一份"假的"分区表

`rg_tool.py:123`:

```python
with open("partitions.csv", "w") as f:
    f.write("# This table isn't used, it's just needed to avoid esp-idf build failures.\n")
    f.write("dummy, app, ota_0, 65536, 3145728\n")
```

**这行注释是理解整个构建系统的钥匙。** 详见下一节。

### ③ 单 app 增量刷写

开发时改了一个核心,不想重刷 6 MB 的整片镜像。`rg_tool.py:130` 的 `flash_app()`:

```python
if not os.path.exists("partitions.bin"):
    run([ESPTOOL_PY, "read_flash", "0x8000", "0x1000", "partitions.bin"], check=False)
    run([GEN_ESP32PART_PY, "partitions.bin"], check=False)

run([PARTTOOL_PY, "--partition-table-file", "partitions.bin",
     "write_partition", "--partition-name", app, "--input", app_bin])
```

思路很巧:**先从设备的 0x8000 把真实分区表读回来**,再用 `parttool.py` 按分区**名字**写入。这样就不需要在本地维护分区表 —— 设备上是什么就用什么。

前提是这台设备曾经被完整刷过一次(`install` 命令)。

### ④ 加载 target 的 `env.py`

`rg_tool.py:186`:

```python
if os.path.exists(f"components/retro-go/targets/{args.target}/env.py"):
    with open(f"components/retro-go/targets/{args.target}/env.py", "rb") as f:
        exec(f.read())
```

**`exec()` 直接执行 target 目录里的 Python 代码**,在模块级作用域。这意味着 target 可以覆盖 `rg_tool.py` 里的任何全局变量 —— `IDF_TARGET`、`FW_FORMAT`、`DEFAULT_APPS`,甚至 `PROJECT_APPS`(分区尺寸表)。

这是官方预留的 per-target 扩展点,注释里写得很清楚:

```python
# This file is injected late into rg_tool.py, you can run arbitrary python code here
# For example override python variables or set environment variables with os.putenv
```

紧接着的 `rg_tool.py:195` 还做了另一件事:

```python
if os.path.exists(f"components/retro-go/targets/{args.target}/sdkconfig"):
    os.putenv("SDKCONFIG_DEFAULTS", os.path.abspath(f"components/retro-go/targets/{args.target}/sdkconfig"))
```

把 target 的 `sdkconfig` 设为 IDF 的 `SDKCONFIG_DEFAULTS`。**注意这只在 `<app>/sdkconfig` 不存在时才生效** —— IDF 的 defaults 只用来"播种",已有的 sdkconfig 是权威的。所以改了 target 的 sdkconfig 后必须 `rg_tool.py clean <app>` 才会重新播种。

还有 target 的自动发现(`rg_tool.py:43`):

```python
TARGETS = []
for t in glob.glob("components/retro-go/targets/*/config.h"):
    TARGETS.append(os.path.basename(os.path.dirname(t)))
```

**建个目录就等于注册了一个 target**,不用改 `rg_tool.py`。

---

## 关键:有两份分区表,它们互不相同

这是整个构建系统里最反直觉的设计,也是最容易踩坑的地方。

```
构建期(每个 app 各自)              打包期(整体一次)
─────────────────────────         ─────────────────────────
partitions.csv                    tools/mkfw.py
  dummy, app, ota_0,                按 PROJECT_APPS 字典
        65536, 3145728               生成真实分区表
  ↑ 3MB 的假分区                     ↑ 写进镜像的 0x8000
  ↑ 只为骗过 IDF 的
    app_check_size 检查
```

### 构建期那份是假的

IDF 在编译每个 app 后都会跑 `check_sizes.py`,检查 `app.bin` 是否装得下分区表里的 app 分区。但 retro-go 的真实分区布局要等 5 个 app 全编完、由 `mkfw.py` 统一排布才知道。

所以 `rg_tool.py` 先写一份 **3 MB 的 dummy 分区表**把这个检查糊弄过去(3 MB 足够大,任何 app 都装得下)。

**但这份假表必须让 IDF 找到**,否则 IDF 会退回它自己的默认单 app 分区表(`factory` @ 0x10000,**只有 1 MB**),然后 `app_check_size` 就会失败:

```
Error: app partition is too small for binary retro-core.bin size 0x11d440:
  - Part 'factory' 0/0 @ 0x10000 size 0x100000 (overflow 0x1d440)
```

让 IDF 找到它的方法是 target 的 `sdkconfig` 里这三行:

```
CONFIG_PARTITION_TABLE_CUSTOM=y
CONFIG_PARTITION_TABLE_CUSTOM_FILENAME="../partitions.csv"
CONFIG_PARTITION_TABLE_FILENAME="../partitions.csv"
```

`"../partitions.csv"` 是相对**各 app 目录**的(比如 `retro-core/`),所以指向仓库根那份 `rg_tool.py` 生成的假表。

> **注意:新建 target 时漏掉这三行是高频错误。** 症状是 `launcher` 能过(它小,1 MB 装得下),但 `retro-core` 报 `factory` 分区溢出。看到这个报错不要去改分区大小,先检查 sdkconfig。

### 打包期那份才是真的

`mkfw.py` 的 `get_partitions()` 按 `PROJECT_APPS` 字典依次排布,并且**会自动扩容**:

```python
flash_size = math.ceil(max(size, len(data)) / flash_alignment) * flash_alignment

if size != 0 and len(data) > size:
    print("      > WARNING: File larger than partition (+%d bytes), increased size to %d" ...)
```

也就是说声明的尺寸只是**建议值**,bin 更大时它会扩到下一个 0x10000 对齐并告警,后续分区顺延。写进镜像的分区表是按扩容后的尺寸生成的,**自洽可用**。

所以告警不是错误。但更好的做法是把 `PROJECT_APPS` 声明改对 —— 通过 target 的 `env.py` 覆盖(见上文 ④),这样:
- 没有告警
- 布局是"有意设计"而非"被动扩容"
- 单 app 增量刷写在 app 略微变大后仍然可用

`rg_tool.py` 里的默认值:

```python
PROJECT_APPS = {
  # Project name  Type, SubType, Size
  'launcher':     [0, 16, 1048576],
  'retro-core':   [0, 16, 1048576],
  'prboom-go':    [0, 16,  786432],
  'gwenesis':     [0, 16, 1048576],
  'fmsx':         [0, 16,  589824],
}
```

这些数字是按 **4~8 MB flash 的掌机**定的。如果你的板子 flash 更大(比如 16 MB),完全可以在 `env.py` 里放宽。

---

## 两种产物:`.fw` 与 `.img`

| | `.fw` | `.img` |
|---|---|---|
| 命令 | `build-fw` | `build-img` |
| 格式 | odroid / esplay 私有格式 | 完整 flash 镜像 |
| 烧录方式 | 拷到 SD 卡,由**设备自己的 bootloader** 从菜单刷入 | `esptool.py write_flash 0x0` 整片烧 |
| 适用设备 | ODROID-GO、MyRetroGameCase | 其它所有设备 |
| 由谁决定 | target 的 `env.py` 里的 `FW_FORMAT` | 同左,值为 `"none"` 时走 `.img` |

`FW_FORMAT` 是 `"odroid"` / `"esplay"` 时,`build-fw` 和 `release` 会产出 `.fw`;否则 `rg_tool.py` 会打印:

```
Device doesn't support fw format, try build-img!
```

`.img` 的布局由 `mkfw.py:63` 决定,不同芯片的 bootloader 偏移不同:

```python
bootloader_offset, table_offset, prog_offset = {
    "esp32":   (0x1000, 0x8000, 0x10000),
    "esp32s3": (0x0000, 0x8000, 0x10000),
    "esp32p4": (0x2000, 0x8000, 0x10000),
}.get(chip_type)
```

**注意 `esp32p4` 已经在里面了** —— 上游早就为 P4 预留了偏移,移植时不需要动 `mkfw.py`。

镜像尾部还会追加一个信息结构,给 retro-go 内置的 OTA 更新器用:

```python
output_data += struct.pack("<8s28s28s28sII156s",
    "RG_IMG_0".encode(),    # 魔数
    name.encode(),          # 项目名
    version.encode(),       # 版本
    target.encode(),        # 目标设备
    int(time.time()),       # 时间戳
    zlib.crc32(output_data),# CRC(不含本尾部)
    b"\xff" * 156,          # 保留区
)
```

所以设备上的"关于"页面能显示版本和 target —— 信息是从镜像里读出来的。

---

## 命令速查

所有命令都在**仓库根目录**执行,且必须先激活 IDF 环境:

```bash
cd retro-go
source <你的 esp-idf 路径>/export.sh
```

`rg_tool.py` 第 48 行有硬性检查,`IDF_PATH` 没设会直接退出:

```python
IDF_PATH = os.getenv("IDF_PATH")
if not IDF_PATH:
    exit("IDF_PATH is not defined. Are you running inside esp-idf environment?")
```

### 命令

| 命令 | 作用 |
|---|---|
| `build` | 只编译,不打包 |
| `build-fw` | 编译 + 打包成 `.fw`(SD 卡刷录格式) |
| `build-img` | 编译 + 打包成 `.img`(esptool 整片烧录) |
| `release` | clean + 编译 + 同时产出 `.fw` 和 `.img` |
| `clean` | 删除各 app 的 `build/`、`sdkconfig`、`sdkconfig.old` |
| `install` | 把 `.img` 整片烧到设备(**首次必须走这个**) |
| `flash` | 单 app 增量刷写 |
| `monitor` | 串口监视(带 elf,可解析 backtrace) |
| `run` | `flash` + `monitor` |
| `profile` | 带 `-finstrument-functions` 编译并运行 |

### 参数

| 参数 | 说明 | 对应环境变量 |
|---|---|---|
| `--target=<名>` | 板卡,取值来自 `targets/*/config.h` 的目录名 | `RG_TOOL_TARGET` |
| `--port=<口>` | 串口 | `RG_TOOL_PORT` |
| `--baud=<率>` | 波特率,默认 1152000 | `RG_TOOL_BAUD` |
| `--no-networking` | 不编 Wi-Fi 相关代码 | — |
| `--fatsize=<大小>` | 在镜像里额外加一个 FAT 分区,如 `--fatsize=4M` | — |
| 位置参数 | app 名,可多个;省略或写 `all` 表示全部 | `RG_TOOL_APPS` |

### 典型流程

```bash
# 首次:全量编译并整片烧录
python rg_tool.py --target=odroid-go release
python rg_tool.py --target=odroid-go --port=/dev/ttyUSB0 install

# 日常开发:改了一个核心,只重刷 retro-core 并看日志
python rg_tool.py --target=odroid-go build retro-core
python rg_tool.py --target=odroid-go --port=/dev/ttyUSB0 run retro-core

# 只要启动器和 DOOM,减小镜像
python rg_tool.py --target=odroid-go build-fw launcher prboom-go
```

> **Windows 注意**:上游 `BUILDING.md` 提到,`./rg_tool.py` 在 Windows 上可能调错 Python 解释器甚至什么都不做,应该用 `python rg_tool.py`。

---

## 需要打给 ESP-IDF 本身的补丁

`tools/patches/` 下有 4 个文件(2 个补丁 × 2 个 IDF 大版本):

| 补丁 | 必要性 | 作用 |
|---|---|---|
| `sdcard-fix (esp-idf 4/5).diff` | **ODROID-GO 及其克隆板必须打** | 修 SD 卡问题 |
| `panic-hook (esp-idf 4/5).diff` | 可选,推荐 | 启用崩溃日志落盘 |

`panic-hook` 值得一说 —— 它解决的是"用户报 bug 但你不方便让他接串口"的问题:

> When a panic occurs, Retro-Go has the ability to save debugging information to `/sd/crash.log`. ... A weak hook is installed into esp-idf panic's putchar, allowing us to save each chars in RTC RAM. Then, after the system resets, we can move that data to the sd card.

原理:往 IDF 的 panic 输出函数装一个 **weak hook**,把每个字符存进 **RTC RAM**(复位后不丢失),重启后再从 RTC RAM 搬到 SD 卡。用户只要把 `crash.log` 发给你就行,不需要装驱动和串口软件。

拿到 backtrace 后解析:

```bash
xtensa-esp32-elf-addr2line -ifCe app-name/build/app-name.elf
```

> **注意:** elf 必须与产生 crash.log 的固件**同一次编译**,否则地址对不上。如果 elf 丢了,`BUILDING.md` 说可以用**完全相同的 IDF 版本和 retro-go 版本**重新编译一份来复现。

RISC-V 芯片(P4、C 系列)要换成 `riscv32-esp-elf-addr2line`。

---

## CI 是怎么构建的

`.github/workflows/ci.yml` + `Dockerfile`,可以直接当作"已知可用的构建配方":

```dockerfile
FROM espressif/idf:release-v4.4

WORKDIR /app
ADD . /app

RUN cd /opt/esp/idf && \
	patch --ignore-whitespace -p1 -i "/app/tools/patches/panic-hook (esp-idf 4).diff" && \
	patch --ignore-whitespace -p1 -i "/app/tools/patches/sdcard-fix (esp-idf 4).diff"

SHELL ["/bin/bash", "-c"]
RUN . /opt/esp/idf/export.sh && \
	python rg_tool.py --target=odroid-go release && \
	python rg_tool.py --target=mrgc-g32 release
```

从这里能读出几条信息:
- **CI 用的是 IDF v4.4**,不是最新版
- CI 只构建 `odroid-go` 和 `mrgc-g32` 两个 target(即 README 里标注 "Official" 的那两个)
- 其余 14 个 target **没有 CI 覆盖**,可能是坏的
- workflow 里有一步 `sudo rm -rf /opt/microsoft /usr/local/.ghcup ...` 删掉 GitHub runner 上约 18 GB 的预装软件来腾磁盘 —— 说明全量构建相当吃空间

---

## 动手:完整走一遍

```bash
cd retro-go
source <esp-idf>/export.sh

# 1. 看看有哪些 target 可选
python rg_tool.py --help

# 2. 全量编译(第一次会比较久)
python rg_tool.py --target=odroid-go build

# 3. 打包
python rg_tool.py --target=odroid-go build-img

# 4. 看产物
ls -lh *.img
```

**每一步应该看到什么:**

- 第 2 步:5 段 `Building app 'xxx'`,每段结尾有
  ```
  xxx.bin binary size 0xNNNNN bytes. Smallest app partition is 0x300000 bytes. NN% free.
  ```
  **`0x300000` = 3 MB 就是那份假分区表**。如果这里显示 `0x100000`(1 MB),说明 sdkconfig 的三行分区配置漏了。

- 第 3 步:先跑一遍编译(增量,很快),然后
  ```
  === Step: Packing ===
  Building firmware image with: launcher retro-core prboom-go gwenesis fmsx
  Partitions:
    [0]: type=0, subtype=16, size=1048576 (52% used), label=launcher
    ...
  Flash size: 5.062 MB
  File 'retro-go_xxx.img' successfully created.
  ```
  这个 `Partitions:` 列表就是**真实分区表**,`size` 是实际占位(含自动扩容),`% used` 是 bin 占比。

---

## 常见错误对照表

| 报错 | 真正原因 | 修法 |
|---|---|---|
| `IDF_PATH is not defined` | 没 `source export.sh` | 先激活 IDF 环境 |
| `app partition is too small ... Part 'factory' ... size 0x100000` | target 的 `sdkconfig` 漏了 `CONFIG_PARTITION_TABLE_*` 三行 | 补上,然后 `clean` 该 app 重编 |
| `WARNING: File larger than partition (+N bytes)` | `PROJECT_APPS` 声明的尺寸小于实际 bin | 在 target 的 `env.py` 里覆盖 `PROJECT_APPS` |
| `Device doesn't support fw format, try build-img!` | 该 target 的 `FW_FORMAT` 是 `"none"` | 改用 `build-img` |
| 改了 target 的 `sdkconfig` 但没生效 | IDF 的 defaults 只在 sdkconfig 不存在时播种 | `rg_tool.py clean <app>` 后重编 |
| 切换 `--target` 后报 target 不匹配 | `build/CMakeCache.txt` 里缓存了旧芯片 | `rg_tool.py clean <app>` |
| 组件头文件找不到,但 `message()` 显示依赖已加 | 见 [P4-02](P4-02-Target-Setup) 的 `RG_BUILD_TARGET` 可见性坑 | 改用 `IDF_VERSION_MAJOR` 判断 |

---

## 小结

| 你以为 | 实际 |
|---|---|
| retro-go 是一个 ESP-IDF 工程 | 是 **5 个**独立工程 + 1 个 Python 包装器 + 1 个打包器 |
| 用 `idf.py build` 就能编 | 必须用 `rg_tool.py`,它负责注入 target、生成分区表、按序编译、打包 |
| 分区表在仓库里 | 仓库里**没有** `partitions.csv`。构建期那份是 `rg_tool.py` 现写的 3 MB 假表,真实分区表由 `mkfw.py` 在打包时生成 |
| 分区尺寸超了会失败 | 不会,`mkfw.py` 自动扩容并告警 |
| target 要在某处注册 | 不用,`rg_tool.py` glob 扫 `targets/*/config.h` 自动发现 |

---

## 下一步

- 想知道这 5 个 app 烧进设备后**怎么互相切换** → [03 运行时架构](Guide-03-RuntimeArch)
- 想知道 `--target` 背后那三个文件各是什么 → [04 HAL 与 target 机制](Guide-04-HAL-And-Targets)
- 想看一个从零添加 target 的完整实例(含全部踩坑) → [P4-02 target 搭建与 P0 编译](P4-02-Target-Setup)
- 只想查命令 → [构建指南(译)](Doc-BUILDING)
