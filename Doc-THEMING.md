# 主题制作

> 译自 [`THEMING.md`](https://github.com/ducalex/retro-go/blob/master/THEMING.md)
> 上游基线 commit:`4ced1206`(2026-01-19) · 翻译日期:2026-09-24
> 本文可能已过时。如有冲突,**以英文原文为准**。

---

# Retro-Go 的主题化

本文档应当说明主题是什么、它们的结构如何、以及如何制作主题。

示例主题可以在本项目的 [themes](https://github.com/lovely-him/retro-go/tree/master/themes) 文件夹里找到。

## 主题结构

一个主题就是放在 `sd:/retro-go/themes` 下的一个文件夹,包含以下文件:

````
/retro-go/themes
└── example
    ├── background.png
    ├── background_*.png
    ├── banner_*.png
    ├── logo_*.png
    ├── preview.png
    └── theme.json
````

| 名称 | 格式 | 描述 | 是否必需 |
|--|--|--|--|
| `theme.json` | JSON | 包含主题的元数据(描述、作者、颜色等) | 是 |
| `preview.png` | PNG 160x120 | 在主题选择器里显示的主题预览图 | 否 |
| `background.png` | PNG 320x240 | 启动器的默认背景 | 否 |
| `background_<tab_name>.png` | PNG 320x240 | 启动器各分页的背景 | 否 |
| `banner_<tab_name>.png` | PNG 272x24 | 启动器各分页的横幅 | 否 |
| `logo_<tab_name>.png` | PNG 46x50 | 启动器各分页的标志 | 否 |

### theme.json

`theme.json` 文件包含该主题使用的颜色,以及一些作者元数据。

所有字段都是可选的,但**不建议省略单个值**,因为将来使用的兜底值可能在 retro-go 的不同版本之间发生变化。不过你可以自由地省略整个小节 —— 例如你只想重新设计启动器的外观而不动对话框,或者反过来。

颜色是 RGB565,可以表示为整数或十六进制字符串。某些位置也接受特殊值 `transparent`。

<details>
  <summary>查看 theme.json 示例</summary>

````json
{
    "description": "Default Retro-Go Theme",
    "website": "https://github.com/ducalex/retro-go/",
    "author": "ducalex",
    "dialog": {
        "__comment": "This section contains global dialog colors",
        "background": "0x0010",
        "foreground": "0xFFFF",
        "border": "0x6B4D",
        "header": "0xFFFF",
        "scrollbar": "0xFFFF",
        "shadow": "none",
        "item_standard": "0xFFFF",
        "item_disabled": "0x8410",
        "item_message": "0xBDF7"
    },
    "launcher_1": {
        "__comment": "This section contains launcher colors variant 1",
        "background": "0x0000",
        "foreground": "0xFFDE",
        "list_standard_bg": "transparent",
        "list_standard_fg": "0x8410",
        "list_selected_bg": "transparent",
        "list_selected_fg": "0xFFFF"
    },
    "launcher_2": {
        "__comment": "This section contains launcher colors variant 2",
        "background": "0x0000",
        "foreground": "0xFFDE",
        "list_standard_bg": "transparent",
        "list_standard_fg": "0x8410",
        "list_selected_bg": "transparent",
        "list_selected_fg": "0x07E0"
    },
    "launcher_3": {
        "__comment": "This section contains launcher colors variant 3",
        "background": "0x0000",
        "foreground": "0xFFDE",
        "list_standard_bg": "transparent",
        "list_standard_fg": "0x8410",
        "list_selected_bg": "0xFFFF",
        "list_selected_fg": "0x0000"
    },
    "launcher_4": {
        "__comment": "This section contains launcher colors variant 4",
        "background": "0x0000",
        "foreground": "0xFFDE",
        "list_standard_bg": "transparent",
        "list_standard_fg": "0xAD55",
        "list_selected_bg": "0xFFFF",
        "list_selected_fg": "0x0000"
    }
}
````
</details>

### 图片

**强烈建议**把图片文件的体积压到尽可能小,以保证加载速度。做法是保存 PNG 时使用尽可能低的位深。[pngquant](https://pngquant.org/) 这类工具也能帮上忙!

洋红色(rgb(255, 0, 255) / 0xF81F)在某些场合被用作透明色。

---

## 译者注

### 路径前缀 `sd:` 的含义

原文写的是 `sd:/retro-go/themes`。这里的 `sd:` 不是字面路径,而是指 SD 卡的挂载根。实际路径由 target 的 `RG_STORAGE_ROOT` 决定,绝大多数 target 是 `/sd`,所以完整路径是:

```
/sd/retro-go/themes/<主题名>/
```

`RG_STORAGE_ROOT` 也在 `rg_settings.c` 的 `RG_BASE_PATH_CONFIG` 等宏里被复用。

### 原文的未完成痕迹

第一句 "This document **should** document what are themes..."(本文档**应当**说明……)是作者留下的待办语气,说明这份文档作者自己认为还没写完。

实际缺失的内容包括:

- `theme.json` 各字段的**完整列表**与取值范围(示例里出现了哪些就是哪些,没有规范说明)
- `launcher_1` 到 `launcher_4` 这四个变体**分别对应什么**(推测是四种配色方案,由用户在菜单里选)
- `<tab_name>` 的**合法取值**(即启动器有哪些分页)
- 颜色值 `"none"` 与 `"transparent"` 的**区别**(示例里 `dialog.shadow` 用 `none`,列表背景用 `transparent`)

要搞清楚这些,只能读 `launcher/main/` 里加载主题的代码。

### 改动仓库内建主题需要重新生成代码

`BUILDING.md` 里有一条容易被忽略的要求:

> All images used by the launcher (headers, logos) are located in `themes/default`. If you edit them you must run the `tools/gen_images.py` script to regenerate `launcher/main/images.c`.

也就是说 `themes/default` 和 `themes/classic` 是**编译进固件**的,不是从 SD 卡读的。改了图必须跑 `tools/gen_images.py` 重新生成 `launcher/main/images.c`,否则改动不生效。

而放在 SD 卡 `/sd/retro-go/themes/` 下的主题是运行时加载的,不需要重新编译。

`tools/theme-creator.html` 是一个在浏览器里运行的主题编辑器,可以配合使用。

### 本 fork 的额外问题:图片尺寸是硬编码的 320×240

原文表格里 `background.png` 是 **PNG 320x240**,`banner` 是 272x24,`logo` 是 46x50。这些尺寸对应的是 retro-go 设计基准的 320×240 屏幕。

**本 fork 的 ESP32-P4 target 把逻辑分辨率设为 320×512**(见 [P4-03 MIPI-DSI 显示驱动](P4-03-Display-Driver)),宽度一致但高度是 2.13 倍。后果:

- `background.png`(320×240)只能覆盖屏幕上半部分,下方会留空或用背景色填充
- `banner` 和 `logo` 尺寸不受影响(它们不占满高度)
- `preview.png`(160×120)不受影响

**尚未验证实际表现** —— 需要等 P1 上板后观察。可选的应对方式:

1. 制作 320×512 的背景图(但会与上游主题不兼容)
2. 把逻辑分辨率改回 320×240(牺牲纵向空间)
3. 让背景图垂直平铺或拉伸(需要改 launcher 的加载代码)

### 洋红透明色的含义

`rgb(255, 0, 255)` = `0xF81F` 作为透明色是老式游戏美术的惯例(那个颜色在正常画面里几乎不会出现)。

> **注意:** 这与 PNG 自带的 alpha 通道是两回事。原文说"在某些场合被用作透明色",意味着**不是所有图片都支持洋红透明**,具体哪些支持需要读代码确认。

### 与封面图的区别

主题(theme)和封面图(cover art / romart)是两套独立机制:

| | 主题 | 封面图 |
|---|---|---|
| 路径 | `/sd/retro-go/themes/<名>/` | `/sd/romart/<系统>/` |
| 内容 | 配色 + 背景 + 横幅 + 标志 | 每个游戏一张封面 |
| 命名 | 固定文件名 | 按游戏名或按 CRC32 |
| 文档 | 本文 | `README.md` 的 "Game covers / artwork" 一节 |

封面图的说明见 [项目简介(译)](Doc-README)。

---

## 相关页面

- [项目简介(译)](Doc-README) —— 封面图、BIOS、Wi-Fi 配置
- [02 构建系统](Guide-02-BuildSystem) —— `tools/gen_images.py` 在构建流程里的位置
- [05 显示管线](Guide-05-DisplayPipeline) —— 图片统一是 `RG_PIXEL_565_LE`
- [P4-03 MIPI-DSI 显示驱动](P4-03-Display-Driver) —— 逻辑分辨率 320×512 的由来
