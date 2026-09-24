# retro-go 中文文档

> 本 wiki 是 [lovely-him/retro-go](https://github.com/lovely-him/retro-go) 的配套中文文档,
> 服务于 **ESP32-P4-WIFI6-DEV-KIT 移植**工作。
>
> 上游项目:[ducalex/retro-go](https://github.com/ducalex/retro-go) · GPL-2.0 · 文档基线 commit `4ced1206`(2026-01-19)

---

## 这是什么

retro-go 是运行在 ESP32 系列芯片上的复古游戏模拟器前端,包含一个启动器和十余个高度优化的模拟器核心。本 fork 在上游基础上增加 **ESP32-P4** 板卡支持。

本 wiki 不重复上游文档,而是补三件上游没有的事:

1. **中文译文** —— 上游核心文档的中译,便于查阅
2. **教程** —— 面向"想读懂并修改 retro-go"的学习路径。上游文档默认读者已熟悉 ESP-IDF 与项目结构
3. **P4 移植实战** —— 本 fork 的完整移植过程、决策依据与踩坑记录

---

## 建议阅读顺序

**如果你刚接触 retro-go**,按顺序读完「学习笔记」即可,它是自足的:

1. [01 项目总览](Guide-01-Overview)
2. [02 构建系统](Guide-02-BuildSystem)
3. [03 运行时架构](Guide-03-RuntimeArch)
4. [04 硬件抽象层与 target 机制](Guide-04-HAL-And-Targets)
5. [05 显示管线](Guide-05-DisplayPipeline)
6. [06 像素格式与字节序](Guide-06-PixelFormats)
7. [07 模拟器核心](Guide-07-EmulatorCores)

**如果你只想编译**,直接看 [02 构建系统](Guide-02-BuildSystem) 和 [构建指南(译)](Doc-BUILDING)。

**如果你要移植到新板卡**,读 [移植指南(译)](Doc-PORTING) 和 [04 硬件抽象层](Guide-04-HAL-And-Targets),再看 [P4 移植专题](P4-01-Board-And-Gap) 作为完整实例。

**遇到不认识的术语**,查 [术语表](Glossary)。

---

## 当前移植状态

| 阶段 | 内容 | 状态 |
|---|---|---|
| **P0** | target 三件套 + 全部 5 个 app 编译通过 + 产出 `.img` | 完成 |
| **P1** | MIPI-DSI 显示驱动(JD9365 / 800×1280 / 2.5× 放大) | 代码完成、编译通过,**待上板验证** |
| **P2** | SD 卡(SDMMC 4-bit + LDO_VO4 + GPIO45 上电时序) | 未开始 |
| **P3** | 输入(GT911 触摸虚拟按键 + USB HID 双路) | 未开始 |
| **P4** | 音频(ES8311 codec) | 未开始 |
| **P5** | 跑通一个 Game Boy ROM | 未开始 |
| **P6** | Wi-Fi(ESP-Hosted + ESP32-C6) | 可选,可能长期不做 |

详细过程见 [P4 移植专题](P4-01-Board-And-Gap)。

> **注意:** P1 及之后的内容包含**尚未在硬件上验证**的设计与结论。若上板后发现问题,相关页面会被修订,请以页面顶部的修订记录为准。

---

## 内容分类

### 上游文档中译

译自上游 7 篇核心文档。每篇顶部标注上游基线 commit 与翻译日期;如有冲突以英文原文为准。

| 页面 | 译自 | 内容 |
|---|---|---|
| [项目简介](Doc-README) | `README.md` | 支持的系统、安装、使用说明 |
| [构建指南](Doc-BUILDING) | `BUILDING.md` | 环境准备、`rg_tool.py` 用法、崩溃日志 |
| [移植指南](Doc-PORTING) | `PORTING.md` | 如何为新 ESP32 设备添加 target |
| [主题制作](Doc-THEMING) | `THEMING.md` | 启动器图片与主题格式 |
| [本地化](Doc-LOCALIZATION) | `LOCALIZATION.md` | 翻译字符串的添加方式 |
| [联机对战](Doc-NETPLAY) | `components/retro-go/libs/netplay/NETPLAY.md` | Netplay 功能说明 |
| [框架与支持设备](Doc-Framework) | `components/retro-go/README.md` | 16 个 target 的支持状态一览 |

**未翻译的内容及原因**:第三方库文档(cJSON / miniz / lodepng,占上游 md 总量的 48%)属于 vendored 上游文档,翻译会与原文漂移、且其许可证要求保留原文;`CHANGELOG.md`(483 行版本历史)上游每次发版都会变;各模拟器核心与主题的 `README.md` 多为 3~8 行存根。这些请直接查阅主仓库原文。

### 学习笔记(教程)

面向"想读懂并修改 retro-go"的读者,按依赖顺序编排。

| 页面 | 内容 |
|---|---|
| [01 项目总览](Guide-01-Overview) | retro-go 是什么、与同类项目的区别、代码地图 |
| [02 构建系统](Guide-02-BuildSystem) | 为什么不能用 `idf.py`、`rg_tool.py` 的职责、两份互不相同的分区表、`.fw` 与 `.img` |
| [03 运行时架构](Guide-03-RuntimeArch) | 5 个 app 如何通过 OTA 分区跳转切换、`configNs` 运行时分发 |
| [04 硬件抽象层与 target 机制](Guide-04-HAL-And-Targets) | `rg_*` 框架、target 三件套、`config.h` 零 include 约定 |
| [05 显示管线](Guide-05-DisplayPipeline) | surface → `rg_display` → 驱动;SPI GRAM 模型与 DPI 帧缓冲模型的根本差异 |
| [06 像素格式与字节序](Guide-06-PixelFormats) | RGB565 大小端为何存在、调色板路径、为什么改起来牵一发动全身 |
| [07 模拟器核心](Guide-07-EmulatorCores) | vendored 源码、port 文件的职责、各核心的来源与许可 |
| [术语表](Glossary) | DSI / DPI / DBI / GRAM / PSRAM / LDO / OTA 分区 …… |

### ESP32-P4 移植实战

本 fork 的核心内容。既是移植记录,也是「学习笔记」各篇知识的综合应用实例。

**这一类目前一篇都还没写。** 原因是 P1 的显示驱动尚未上板验证,现在写下来的设计与结论很可能是错的;等验证通过再一次性写准,比先写再返工划算。

| 页面 | 内容 | 状态 |
|---|---|---|
| [01 板卡与差距分析](P4-01-Board-And-Gap) | 板卡硬件事实、与 retro-go 三个隐含假设的冲突 | 未开始 |
| [02 target 搭建与 P0 编译](P4-02-Target-Setup) | target 三件套,以及编译期踩的三个坑 | 未开始 |
| [03 MIPI-DSI 显示驱动](P4-03-Display-Driver) | 驱动设计、拷贝模型 vs 零拷贝、放大与字节序、cache 一致性 | 未开始 |
| [04 SD 卡](P4-04-Storage) | SDMMC 4-bit、LDO_VO4、GPIO45 上电时序 | 未开始 |
| [05 输入](P4-05-Input) | GT911 触摸虚拟按键、USB HID | 未开始 |
| [06 音频](P4-06-Audio) | ES8311 codec 驱动 | 未开始 |

其余页面里指向 `P4-01`~`P4-06` 的链接目前都是死链,等这一类写完后会自动接上。

---

## 编写规范

**[Wiki 编写规范](Wiki-Style-Guide)** 是本 wiki 的唯一风格准绳。

任何人(包括 AI)续写或修订页面前必须先读完它。已有页面的风格可作参考,但两者冲突时以规范为准。规范本身持续积累 —— 遇到新的排版决策或术语争议,**先在规范里登记规则,再写页面**。

---

## 与上游的关系

- 本 fork **不向上游提交 PR**,只定期同步上游更新
- 对上游文件的改动尽可能小:截至 P1 完成,上游文件累计只改了 **12 行**,其余全部是新增文件。详见 [P4-02](P4-02-Target-Setup)
- 因此本 wiki 的译文以**上游**为基准,而不是以本 fork 为基准

## 许可

retro-go 采用 **GPL-2.0**。译文属于演绎作品,原创笔记同样遵循该许可证。详见 [许可声明](License)。
