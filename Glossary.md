# 术语表

> 本页面是本 wiki **唯一**的术语解释处。按 [编写规范](Wiki-Style-Guide) 第 4 节,其它页面首次出现某术语时只给一次中英对照,不展开解释,一律链接到这里。
>
> 写新页面遇到本表没有的术语,**先加进本表,再继续写**。

---

## 芯片与工具链

| 术语 | 全称 / 英文 | 解释 |
|---|---|---|
| **ESP32** | — | Espressif 的 SoC 系列总称。原版 ESP32 是双核 **Xtensa** LX6 @ 240 MHz |
| **Xtensa** | — | Tensilica 的可定制 CPU 架构。ESP32 / S2 / S3 用它。retro-go 的多数优化针对它 |
| **RISC-V** | — | 开放指令集架构。**ESP32-P4 / C3 / C6 / H2 用它**,不是 Xtensa。移植到这些芯片时工具链换成 `riscv32-esp-elf` |
| **ESP32-P4** | — | Espressif 的高性能 RISC-V SoC:双核 HP @ 400 MHz + 单核 LP @ 40 MHz,**无射频**,有 MIPI-DSI/CSI、2D DMA、片内 LDO |
| **ESP32-S3** | — | 双核 Xtensa LX7 @ 240 MHz,带 AI 指令扩展。retro-go 有 `esp32s3-devkit-c` target |
| **ESP-IDF** | ESP32 IoT Development Framework | Espressif 官方 SDK。retro-go 支持 **4.4 ~ 5.3**,P4 移植实测用到 5.5.4 |
| **`idf.py`** | — | IDF 的命令行构建工具。**retro-go 不能直接用它**,必须用 `rg_tool.py` |
| **`export.sh`** | — | IDF 的环境激活脚本,设置 `IDF_PATH`、工具链和 `idf.py` 的 PATH。`rg_tool.py` 硬性要求 `IDF_PATH` 已设 |
| **esptool** | — | 烧录工具。`esptool.py write_flash 0x0 xxx.img` 整片烧录 |
| **parttool.py** | — | IDF 的分区操作工具,可按**分区名**读写单个分区。`rg_tool.py flash` 用它做单 app 增量刷写 |
| **PSRAM** | Pseudo-Static RAM | 外挂/封装内的伪静态内存,也叫 SPIRAM。容量大但比内部 SRAM 慢。**retro-go 的硬性要求** |
| **SRAM** | Static RAM | 芯片内部内存,快但小(ESP32 约 520 KB)。帧缓冲、音频缓冲优先放这里 |
| **LDO** | Low-Dropout regulator | 低压差线性稳压器。P4 有**片内可编程 LDO**(LDO_VO1~VO4),用 `esp_ldo_acquire_channel()` 申请 |
| **L2 cache** | — | P4 的二级缓存,可配 128/256 KB、缓存行 64/128 B。CPU 经它访问 PSRAM,因此有 cache 一致性问题 |

---

## 构建系统

| 术语 | 解释 |
|---|---|
| **`rg_tool.py`** | retro-go 自己的构建入口(250 行 Python)。`idf.py` 管不了"多工程 + 分区打包 + 按名刷写",所以必须有它 |
| **app** | retro-go 语境下指 5 个独立 ESP-IDF 工程之一:`launcher` / `retro-core` / `prboom-go` / `gwenesis` / `fmsx` |
| **组件(component)** | ESP-IDF 的构建单元。`components/retro-go/` 是 5 个 app 共享的组件 |
| **`register_component()`** | IDF 3.x 时代的**遗留**组件注册宏,IDF 5.5 仍保留。retro-go 全部用它,配合 `COMPONENT_SRCDIRS` / `COMPONENT_REQUIRES` 等空格分隔的字符串变量 |
| **`COMPONENT_REQUIRES`** | 遗留 API 里声明公共依赖的变量。注意它是**空格分隔的字符串**,不是 CMake 列表 |
| **`base.cmake`** | 5 个 app 共享的 CMake 宏定义,含 `rg_setup_compile_options()` |
| **`sdkconfig`** | IDF 的板级/功能配置文件,由 Kconfig 生成 |
| **`SDKCONFIG_DEFAULTS`** | IDF 环境变量,指向"播种"用的默认配置文件。**只在 `<app>/sdkconfig` 不存在时生效**,改了 defaults 必须 `clean` 才会重新播种 |
| **Kconfig** | 内核风格的配置系统。`menuconfig` 是它的交互界面 |
| **`menuconfig`** | `idf.py menuconfig`,图形化编辑 sdkconfig |
| **vendored** | 把第三方代码**直接复制进仓库**,而不是用 git submodule 引用。retro-go 的所有核心和库都是 vendored,因此零外部依赖 |
| **target** | retro-go 语境下指一个**受支持的板卡**,对应 `components/retro-go/targets/<名字>/` 目录 |
| **`env.py`** | target 目录里的文件,被 `rg_tool.py` 用 `exec()` 在模块级执行,可覆盖任意全局变量(`IDF_TARGET`、`FW_FORMAT`、`PROJECT_APPS` 等) |

---

## Flash 与分区

| 术语 | 解释 |
|---|---|
| **分区表** | 描述 flash 布局的表,烧在 `0x8000`。**retro-go 有两份互不相同的分区表**,见 [02 构建系统](Guide-02-BuildSystem) |
| **`partitions.csv`** | 分区表的文本源格式。retro-go 仓库里**没有**这个文件,由 `rg_tool.py` 在构建时现写一份 3 MB 的假表 |
| **`factory` 分区** | IDF 默认分区表里那个 1 MB 的 app 分区。**看到它出现在报错里,说明 target 的 sdkconfig 漏配了自定义分区表** |
| **OTA** | Over-The-Air。**在 retro-go 里被借用为"多程序槽位"机制**,不一定涉及无线更新 |
| **OTA 分区槽位** | 类型为 `app`、子类型 `ota_0`~`ota_15` 的分区。retro-go 把每个 app 放一个槽位,靠切换启动槽位来换程序 |
| **`otadata`** | 记录"下次从哪个 OTA 槽位启动"的分区 |
| **`esp_ota_set_boot_partition()`** | IDF API,设置下次启动的分区。retro-go 的 app 切换就靠它 + 重启 |
| **NVS** | Non-Volatile Storage,IDF 的键值存储,底层是 flash 分区。retro-go 用它存设置 |
| **`.fw`** | odroid / esplay 的私有固件格式,**拷到 SD 卡由设备自己的 bootloader 刷入**。只有 `FW_FORMAT` 为 `odroid`/`esplay` 的 target 能产出 |
| **`.img`** | 完整 flash 镜像,用 `esptool.py write_flash 0x0` 整片烧。`FW_FORMAT="none"` 的 target 走这条路 |
| **`mkfw.py`** | `tools/` 下的打包脚本。内置 esp32 / esp32s3 / **esp32p4** 三种芯片的 bootloader 偏移 |
| **`PROJECT_APPS`** | `rg_tool.py` 里的字典,声明每个 app 的 `type / subtype / size`。**bin 超出声明尺寸时会自动扩容并告警** |
| **`app_check_size`** | IDF 的构建后检查,验证 app.bin 装得下分区。retro-go 靠那份 3 MB 假分区表让它通过 |

---

## 显示

| 术语 | 全称 / 英文 | 解释 |
|---|---|---|
| **SPI 屏** | — | 通过 SPI 总线接收像素的屏,**自带 GRAM**。ILI9341 / ST7789 属此类。retro-go 原本只支持这种 |
| **GRAM** | Graphics RAM | 屏幕控制器**内部**的显存。MCU 把像素流过去存着,屏自己刷新。所以 MCU 侧只需很小的缓冲 |
| **DPI 屏** | Display Parallel Interface | **无 GRAM**,SoC 必须持续从自己内存里的帧缓冲扫描输出。MIPI-DSI 视频模式属于此类 |
| **MIPI DSI** | Display Serial Interface | 高速串行显示接口,差分信号。P4 支持 2~4 lane |
| **D-PHY** | — | MIPI 的物理层规范。P4 的 DSI D-PHY **需要独立 2.5 V 供电**,由片内 LDO_VO3 提供 |
| **DPI 面板(在 DSI 语境下)** | — | DSI 的**视频模式**:像素流连续发送,像并口屏一样。对应 `esp_lcd_new_panel_dpi()` |
| **DBI** | Display Bus Interface | DSI 的**命令模式**:只发命令和参数,不发连续像素。retro-go 的 DSI 驱动用 DBI 发 DCS 命令、用 DPI 出图 |
| **DCS** | Display Command Set | MIPI 定义的标准命令集。如 `0x01` SWRESET、`0x11` SLPOUT、`0x29` DISPON、`0x36` MADCTL、`0x3A` COLMOD |
| **MADCTL** | Memory Access Control | DCS `0x36`,控制扫描方向与 **RGB/BGR 子像素顺序**。注意它管的是**元素顺序**,不是字节序 |
| **COLMOD** | Color Mode | DCS `0x3A`,控制色深。RGB565 = `0x55`,RGB666 = `0x66`,RGB888 = `0x77` |
| **帧缓冲(framebuffer)** | — | 内存里的一整屏像素。DPI 屏必须有。800×1280×RGB565 = **2 MB** |
| **surface** | — | retro-go 的图像抽象(`rg_surface_t`),含宽高、stride、像素格式、可选调色板 |
| **stride** | — | 一行像素在内存里占的**字节数**,可能大于 `width × 每像素字节`(有填充时) |
| **条带(strip)** | — | retro-go 的渲染单位:`LCD_BUFFER_LENGTH = RG_SCREEN_WIDTH × 4` 个像素,即 4 行。**这是为 SPI 屏的小 DMA 块设计的** |
| **脏行检测** | — | `rg_display.c` 用 `screen_line_checksum[]` 逐行算校验和,跳过未变化的行。由 `RG_SCREEN_PARTIAL_UPDATES` 控制 |
| **cache 一致性** | — | CPU 经 cache 写内存,DMA 直接读物理内存,两者可能不一致。需 `esp_cache_msync()` 回刷 |
| **`esp_cache_msync()`** | — | IDF 的 cache 同步 API,来自 `esp_mm` 组件。方向标志 `ESP_CACHE_MSYNC_FLAG_DIR_C2M` = cache 写回内存 |
| **撕裂(tearing)** | — | 屏幕正在扫描输出时你改了帧缓冲,导致上半屏是旧帧、下半屏是新帧。靠多缓冲 + 场消隐同步解决 |
| **vsync / 场消隐** | — | 帧之间的空白期,此时切换缓冲不会撕裂。IDF 的 `on_refresh_done` 回调是挂点 |
| **DMA2D / 2D DMA** | — | P4 的二维 DMA 引擎,能做带 stride 的块拷贝。**IDF 5.5 的 DPI 驱动不支持**(`use_dma2d` 直接返回 `ESP_ERR_NOT_SUPPORTED`) |
| **RGB565** | — | 16 位色:红 5 位、绿 6 位、蓝 5 位。retro-go 全链路用它 |
| **字节序 / 大小端** | — | 16 位值在内存里高字节在前(BE)还是低字节在前(LE)。retro-go 内部用 **BE**,因为 SPI 屏按地址顺序发字节且要求 MSB first。DPI 帧缓冲要 **LE**。详见 [06 像素格式与字节序](Guide-06-PixelFormats) |
| **ILI9341 / ST7789** | — | 两种常见的 SPI 屏控制器。retro-go 唯一的显示驱动 `drivers/display/ili9341.h` 同时支持两者 |
| **JD9365** | — | MIPI-DSI 屏控制器,Waveshare 10.1-DSI-TOUCH-A 用它。**无公开 datasheet** |
| **GT911** | — | Goodix 的电容触摸控制器,I2C 接口 |
| **逻辑分辨率** | — | 本 fork 引入的概念:`RG_SCREEN_WIDTH/HEIGHT` 不再等于面板物理分辨率,而是 GUI 布局用的虚拟尺寸,由驱动放大到面板 |

---

## 音频

| 术语 | 全称 / 解释 |
|---|---|
| **I2S** | Inter-IC Sound,数字音频总线。信号线:BCLK(位时钟)、WS/LRCK(声道选择)、DATA |
| **MCLK** | Master Clock,主时钟。codec 芯片通常需要,频率是采样率的 256 或 384 倍 |
| **哑 DAC** | dumb DAC,只需喂 I2S 数据、无需寄存器配置的数模转换器,如 PCM5102。retro-go 的 `drivers/audio/i2s.c` **只支持这种** |
| **codec** | 编解码器,如 ES8311。**需要 I2C 寄存器初始化**(时钟树、PLL、DAC 通路、音量),不是哑 DAC |
| **内置 DAC** | 原版 ESP32 在 GPIO25/26 上有 8 位内置 DAC。**S3、P4 都没有** |
| **PA** | Power Amplifier,功放。通常有个使能脚,注意有效电平(高有效还是低有效) |
| **sink** | retro-go 的音频输出目标抽象(`rg_audio_sink_t`),可在菜单里切换 |

---

## 存储与输入

| 术语 | 全称 / 解释 |
|---|---|
| **SDMMC** | SD 卡的原生总线模式,1/4/8 bit 并行,快 |
| **SDSPI** | 把 SD 卡当 SPI 设备用,慢但引脚少 |
| **VFS** | Virtual File System,IDF 的虚拟文件系统层。SD 卡挂载到 `RG_STORAGE_ROOT`(通常 `/sd`) |
| **FAT / FATFS** | SD 卡的文件系统。retro-go 需要长文件名(`CONFIG_FATFS_LFN_HEAP`)和 UTF-8 |
| **GPIO** | General Purpose I/O,通用输入输出脚 |
| **ADC 按键** | 多个按键经不同电阻分压接到同一个 ADC 脚,靠电压区间区分。ODROID-GO 的方向键就是这么做的 |
| **I2C GPIO 扩展器** | 通过 I2C 扩充 GPIO 的芯片。retro-go 支持 AW9523 / PCF9539 / MCP23017 / PCF8575 |
| **移位寄存器输入** | 74HC165 或 SNES 手柄那种串行读按键的方式 |
| **虚拟按键(VIRT)** | retro-go 的输入驱动之一,把组合键映射成缺失的按键,如 `START+SELECT = MENU` |
| **GT911 轮询** | GT911 的 INT 脚未接时只能主动查询坐标,而非中断触发。**在游戏主循环里轮询 I2C 会抢 CPU** |
| **USB HID** | Human Interface Device,USB 键鼠/手柄类设备协议 |
| **ESP-Hosted** | Espressif 的方案:让无射频的芯片(如 P4)通过 SDIO/SPI 借用另一颗 ESP32(如 C6)的 Wi-Fi/BT |

---

## retro-go 项目概念

| 术语 | 解释 |
|---|---|
| **launcher** | 启动器 app。ROM 浏览、收藏、最近游玩、设置、Wi-Fi 文件管理器都在这里 |
| **core(核心)** | 模拟器核心,如 nofrendo(NES)。**注意与 ESP-IDF 的"组件"和 CPU 的"核心"区分** |
| **port 文件** | `retro-core/main/main_<系统>.c`,把某个核心接到 retro-go 框架上的胶水层。**上游明确要求 ESP32 专属代码只能出现在这里** |
| **`configNs`** | config namespace。launcher 通过它告诉 `retro-core` 该跑哪个系统,`main.c` 据此分发 |
| **`rg_app_t`** | `rg_system_init()` 返回的结构,含 app 名、`configNs`、采样率等 |
| **`RG_KEY_*`** | retro-go 的按键位标志,共 14 个:UP/RIGHT/DOWN/LEFT/SELECT/START/MENU/OPTION/A/B/X/Y/L/R |
| **`RG_GAMEPAD_*_MAP`** | target 的 `config.h` 里定义按键映射的宏。有 ADC / GPIO / I2C / KBD / SERIAL / VIRT 六种。**定义哪个就启用哪个驱动** |
| **save state** | 即时存档。retro-go 支持每个游戏多个槽位 |
| **romart** | `/sd/romart/` 下的封面图。支持按文件名(`/romart/nes/Super Mario.png`)和按 CRC32(`/romart/nes/A/ABCDE123.png`)两种命名,**后者慢得多** |
| **netplay** | 联机对战,编译期开关 `RG_ENABLE_NETPLAY` |
| **`_()`** | retro-go 的本地化宏,类似 gettext。新增界面文字要用它包裹 |
| **`RG_LOGI` / `RG_LOGE` / `RG_LOGW`** | retro-go 的日志宏,封装在 `rg_system.h` |
| **`RG_PANIC`** | 不可恢复错误时调用,会触发崩溃日志落盘(如果打了 panic-hook 补丁) |
| **crash.log** | 打了 `panic-hook` 补丁后,崩溃信息先存 RTC RAM,重启后写到 `/sd/crash.log`。用户不需要串口就能提供 backtrace |
| **`addr2line`** | 把崩溃地址还原成源码行。Xtensa 用 `xtensa-esp32-elf-addr2line`,RISC-V 用 `riscv32-esp-elf-addr2line` |

---

## 许可证

| 术语 | 解释 |
|---|---|
| **GPL-2.0** | GNU General Public License v2。retro-go 主许可证,**有传染性**:链接/衍生的代码必须同许可发布 |
| **Apache-2.0** | 宽松许可,含专利授权。**与 GPL-2.0 不兼容**(只与 GPL-3.0 兼容)。这是本 fork 不引入 `waveshare/esp_lcd_jd9365` 组件的原因之一 |
| **CC BY-SA 4.0** | 知识共享-署名-相同方式共享。RetroESP32 用它,**传染性比 GPL 更广**(连文档和素材都要同许可) |
| **演绎作品(derivative work)** | 基于原作品改编产生的作品,**翻译属于此类**。所以本 wiki 的译文必须同为 GPL-2.0 |
| **MIT / zlib** | 极宽松许可,几乎无限制。cJSON(MIT)、lodepng(zlib)、miniz(MIT)、handy(zlib 风格) |
| **功能性事实** | 硬件寄存器地址、引脚号、时序参数等。通常认为不具著作权意义上的"表达",可以转录。本 fork 据此把 JD9365 的 DCS 序列提取进自己的 GPL 文件 |

---

## 缩写速查

| 缩写 | 展开 |
|---|---|
| BSP | Board Support Package,板级支持包 |
| DSI | Display Serial Interface |
| DPI | Display Parallel Interface(DSI 的视频模式) |
| DBI | Display Bus Interface(DSI 的命令模式) |
| DCS | Display Command Set |
| GRAM | Graphics RAM |
| HAL | Hardware Abstraction Layer |
| LDO | Low-Dropout regulator |
| MCLK | Master Clock |
| NVS | Non-Volatile Storage |
| OTA | Over-The-Air |
| PA | Power Amplifier |
| PSRAM | Pseudo-Static RAM |
| RMII | Reduced Media Independent Interface(以太网) |
| SDIO | Secure Digital Input Output |
| SoC | System on Chip |
| SPIRAM | 同 PSRAM |
| VFS | Virtual File System |
