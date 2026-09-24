# 本地化

> 译自 [`LOCALIZATION.md`](https://github.com/ducalex/retro-go/blob/master/LOCALIZATION.md)
> 上游基线 commit:`4ced1206`(2026-01-19) · 翻译日期:2026-09-24
> 本文可能已过时。如有冲突,**以英文原文为准**。

---

本文档描述 Retro-Go 使用的本地化协议。

# C 文件

`translation.h` 包含原始消息(英文)及其对应的译文,例如:

````c
{
    [RG_LANG_EN] = "Yes",
    [RG_LANG_FR] = "Oui",
    [RG_LANG_ES] = "Si",
},
````

如果你想添加自己的语言:

应当相应地更新枚举(在 `rg_localization.h` 里):

````c
typedef enum
{
    RG_LANG_EN,
    RG_LANG_FR,

    RG_LANG_ES, // <-- 在此添加西班牙语译文

    RG_LANG_MAX
} rg_language_t;
````

# Python 工具

`rg_locate_str.py` 是一个简单的 python 工具,它在 Retro-go 项目的每个文件里定位所有以 `_("` 模式开头的字符串。

然后该工具把这些字符串与 `translations.h` 里的进行比对,并把缺失的写入一个名为 `missing_translation.txt` 的文件。

---

## 译者注

**原文与实际文件名的不一致**:原文写的是 `translation.h`,但仓库里的实际文件是 `components/retro-go/translations.h`(带 `s`)。以实际文件为准。

**`_()` 宏的用法**:原文只提到工具会扫描 `_("` 模式,没有说明开发者该怎么做。补充如下 —— 任何要显示给用户的字符串都必须用 `_()` 包裹:

```c
*dest++ = (rg_gui_option_t){0, _("Palette"), "-", RG_DIALOG_FLAG_NORMAL, &palette_update_cb};
```

实例见 `retro-core/main/main_nes.c:184`。不加 `_()` 的字符串不会被工具扫到,也就无法翻译。

**当前支持的语言**:`rg_language_t` 里目前只有 `RG_LANG_EN` 和 `RG_LANG_FR`(上面的 `RG_LANG_ES` 是原文举例)。默认语言由 `RG_LANG_DEFAULT` 决定,兜底值在 `components/retro-go/config.h` 里是 `RG_LANG_EN`。

**相关工具**:除了 `rg_locate_str.py`,`tools/` 下还有 `font_converter.py` 和 `font_editor.py`。如果要加的语言含有现有字体不支持的字符(比如 CJK),需要先制作字体 —— 见 [主题制作](Doc-THEMING) 与 `tools/fonts/` 目录。

**为什么翻译字符串表有 26 KB**:`translations.h` 体积不小,因为它是一个二维表(每条消息 × 每种语言)。加语言会线性增加体积,在 flash 紧张的板卡上需要权衡。

---

## 相关页面

- [07 模拟器核心](Guide-07-EmulatorCores) —— port 文件里 `options_handler()` 如何用 `_()` 添加菜单项
- [04 HAL 与 target 机制](Guide-04-HAL-And-Targets) —— target 的 `config.h` 里可以覆盖 `RG_LANG_DEFAULT`
