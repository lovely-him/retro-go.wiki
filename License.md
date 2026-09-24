# 许可声明

## 为什么需要单独一页

GitHub Wiki 是一个**独立的 git 仓库**(`lovely-him/retro-go.wiki.git`),不受主仓库 [COPYING](https://github.com/lovely-him/retro-go/blob/master/COPYING) 文件的覆盖。因此本 wiki 的许可内容必须在此单独声明。

---

## 上游项目

**retro-go** — Copyright (c) Alex Duchesne (ducalex) 及各模拟器核心作者
许可证:[GNU General Public License v2.0](https://github.com/lovely-him/retro-go/blob/master/COPYING)

各模拟器核心另有自己的许可证,详见主仓库内各核心目录下的 `COPYING` / `LICENSE` / `CREDITS` 文件。

---

## 本 wiki 内容

### 1. 上游文档中译(`Doc-*` 系列)

翻译在著作权法上属于**演绎作品(derivative work)**。原作品以 GPL-2.0 发布,因此:

- 全部译文同样以 **GPL-2.0** 发布
- 每篇译文顶部保留原文链接、上游基线 commit 与翻译日期
- 原作者的版权声明保持不变

译文与英文原文冲突时,**以英文原文为准**。译文可能滞后于上游,查阅前请核对页面顶部标注的基线 commit。

### 2. 原创学习笔记(`Guide-*`、`Glossary`)

对本 wiki 作者原创内容的整理与阐述,同样以 **GPL-2.0** 发布。

这些内容大量引用并解释了 retro-go 的源代码与架构设计,构成对 GPL-2.0 作品的衍生阐述,故采用相同许可证。

### 3. P4 移植实战(`P4-*` 系列)

记录本 fork 的移植过程。其中:

- **本 fork 新增的代码**(target 配置、MIPI-DSI 驱动等)以 **GPL-2.0** 发布,与主仓库一致
- **对上游文件的少量改动**同样遵循 GPL-2.0
- 页面中引用的板卡硬件事实(引脚定义、初始化序列等)来自 [Waveshare ESP32-P4-WIFI6-DEV-KIT](https://www.waveshare.net) 的公开资料与厂商示例代码

### 4. JD9365 面板初始化序列的特别说明

`P4-03` 涉及的 200 条 DCS 初始化命令,提取自 Waveshare 官方 `esp_lcd_jd9365` 组件(**Apache-2.0**)。

**本 fork 不以组件形式依赖它**,原因是 Apache-2.0 与 GPL-2.0 不兼容(Apache-2.0 仅与 GPL-3.0 兼容)。主仓库中保存的是**寄存器地址与取值**这类功能性硬件事实,由脚本从厂商源码程序化提取,而非复制其代码表达。该面板无公开 datasheet,这是获取正确初始化序列的唯一途径。

若你认为这一处理有问题,请提 issue 讨论。

---

## 未包含的内容

本 wiki **不转载**以下第三方库的文档,它们各自的版权归原作者,且许可证要求保留原文形式:

| 库 | 上游文档位置 | 许可证 |
|---|---|---|
| cJSON | `components/retro-go/libs/cJSON/` | MIT |
| lodepng | `components/retro-go/libs/lodepng/` | zlib |
| miniz | `components/retro-go/libs/miniz/` | MIT |

请直接在主仓库中查阅。

---

## 分发

本 wiki 全部内容可通过其 git 仓库获取:

```bash
git clone https://github.com/lovely-him/retro-go.wiki.git
```

按 GPL-2.0 的要求,任何再分发必须保留本声明与原作者版权信息,并以相同许可证发布。
