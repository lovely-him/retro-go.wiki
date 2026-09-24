# 07 模拟器核心

> **本篇目标**:读完你知道 10 个核心分别从哪来、放在哪、怎么被接进框架,并且能自己解剖任意一个 port 文件。
>
> **前置知识**:读完 [03 运行时架构](Guide-03-RuntimeArch)(知道 `rg_handlers_t` 契约)和 [05 显示管线](Guide-05-DisplayPipeline)。
>
> **对应上游文档**:上游没有专门文档。各核心目录下有 `CREDITS` 说明来源。

---

## 一句话结论

> **核心是 vendored 进来的第三方代码,retro-go 的原创价值不在核心,而在 port 文件。**
>
> 想理解"怎么把一个模拟器接到 retro-go 上",读一个 `main_*.c` 就够了 —— 它们都只有 200~400 行,且结构高度一致。

---

## 第一层理解:10 个核心的清单

| 系统 | 核心目录 | 文件数 | 源码体积 | 语言 | 上游 | 许可证 |
|---|---|---|---|---|---|---|
| NES(含 NSF / PAL / FDS) | `retro-core/components/nofrendo/` | 92 | 8.3 MB | C | nofrendo | `COPYING` 18 KB,GPL 系 |
| GB / GBC | `retro-core/components/gnuboy/` | 17 | 1.0 MB | C | gnuboy | `COPYING` 18 KB |
| SNES | `retro-core/components/snes9x/` | 50 | 890 KB | **C++** | snes9x | `src/LICENSE` 7 KB |
| SMS / GG / Coleco / SG-1000 | `retro-core/components/smsplus/` | 42 | 471 KB | C | smsplus-gx | `COPYING` 18 KB |
| Atari Lynx | `retro-core/components/handy/` | 22 | 383 KB | **C++** | handy (K. Wilkins) | `license.txt` **908 字节**,zlib 风格 |
| PC Engine / TurboGrafx | `retro-core/components/pce-go/` | 19 | 227 KB | C | pce-go | `COPYING` 18 KB |
| Game & Watch | `retro-core/components/gw-emulator/` | 23 | 148 KB | C | bzhxx/LCD-Game-Shrinker | `LICENSE` 35 KB |
| Genesis / Mega Drive | `gwenesis/components/gwenesis/` | 44 | 4.4 MB | C | gwenesis | `LICENSE` 34 KB |
| DOOM(含 mod) | `prboom-go/components/prboom/` | 163 | 7.0 MB | C | prboom | `COPYING` 18 KB |
| MSX / MSX2 | `fmsx/components/fmsx/` | 84 | 1.1 MB | C | fMSX | **无许可文件** |

合计约 **12 MB 的 C/C++ 源码**,全部在仓库里。

> **注意:** `fmsx/` 是唯一没有许可文件的 app。上游 fMSX(Marat Fayzullin)是"免费但非商业"许可。**有商用意图的话这一项必须先查清。**

### 为什么是 vendored 而不是 submodule

| | vendored(retro-go 的做法) | submodule(RetroESP32 的做法) |
|---|---|---|
| `git clone` 后能否直接编译 | **能,零外部依赖** | 不能,要 `submodule update --init` |
| 上游仓库被删/改分支 | 不受影响 | **全断** |
| 能否深度改造核心 | 能,改动就在仓库里 | 别扭,要维护自己的 fork |
| 同步上游核心更新 | 手工 diff | `git submodule update` |

上游 `BUILDING.md` 明确写了:

> you can also download a zip from the project's front page and extract it if you want, **Retro-Go has no external dependencies**.

RetroESP32 是反面教材:它的 12 个 submodule 里,`IlyaMZP/emulator-launcher-odroid-go`、`mattkj/super-go-play`、`pitpo/go-play` 的上游都已失效或分支不存在。

**代价**:retro-go 的核心是**大幅改造过**的,想同步上游新版本基本等于重新移植。这是有意的取舍 —— 优化和兼容性比跟进上游更重要。

---

## 第二层理解:核心怎么被纳入构建

### `retro-core` 的组件列表

`retro-core/CMakeLists.txt` 全文 5 行:

```cmake
cmake_minimum_required(VERSION 3.5)
set(COMPONENTS "main retro-go nofrendo gnuboy pce-go gw-emulator handy smsplus snes9x")
set(RG_ENABLE_NETWORKING 0)
include(../base.cmake)
project(retro-core)
```

第 2 行就是全部秘密:**7 个核心作为 ESP-IDF 组件被纳入**。每个核心目录下有自己的 `CMakeLists.txt`,声明源文件目录和编译选项。

想给 `retro-core` 增删核心,改这一行 + 在 `main/` 下加对应的 `main_xxx.c` + 在 `main.c` 的分发链里加一个 `else if`。

另外三个 app(`gwenesis` / `prboom-go` / `fmsx`)各自只含一个核心,结构相同。

### 为什么这 7 个被打包在一起

上游 `BUILDING.md`:

> The app named `retro-core` contains the following emulators: NES, PCE, G&W, Lynx, and SMS/GG/COL. As such, these emulators cannot be selected individually. The reason for the bundling is simply size, together they account for a mere **700KB instead of almost 3MB** when they were built separately.

分开编译时每个 app 都要各自链一份 libc、FreeRTOS 胶水、retro-go 框架。合在一起只付一次。

### 运行时靠 `configNs` 分发

见 [03 运行时架构](Guide-03-RuntimeArch)。`retro-core/main/main.c` 只有 33 行,按 `app->configNs` 字符串决定调哪个 `xxx_main()`。

---

## 关键:port 文件解剖

以 `retro-core/main/main_nes.c`(约 250 行)为样本。它的 14 个函数按职责分成 5 类:

### ① 入口

```c
void nes_main(void)        // main_nes.c:191
```

标准流程:

```c
    // 1. 读设置
    palette = rg_settings_get_number(NS_APP, SETTING_PALETTE, NES_PALETTE_PVM);

    // 2. 创建双缓冲表面
    updates[0] = rg_surface_create(NES_SCREEN_PITCH, NES_SCREEN_HEIGHT, RG_PIXEL_PAL565_BE, MEM_FAST);
    updates[1] = rg_surface_create(NES_SCREEN_PITCH, NES_SCREEN_HEIGHT, RG_PIXEL_PAL565_BE, MEM_FAST);

    // 3. 初始化核心,注册 handlers
    nofrendo_init(..., &handlers);

    // 4. 构造调色板
    build_palette(palette);

    // 5. 主循环
```

### ② 四个 handlers(填进 `rg_handlers_t`)

| 函数 | 行 | 对应回调 |
|---|---|---|
| `save_state_handler(filename)` | 39 | `saveState` |
| `load_state_handler(filename)` | 44 | `loadState` |
| `reset_handler(hard)` | 54 | `reset` |
| `screenshot_handler(filename, w, h)` | 34 | `screenshot` |

**这四个就是框架与核心之间关于"存档"的全部接口。** 框架负责管理槽位、路径、预览图(见 `rg_emu_states_t`),port 文件只需要把核心状态读写到指定文件。

### ③ 事件与视频回调

```c
static void event_handler(int event, void *arg)     // :23
static void blit_screen(uint8 *bmp)                 // :151
```

`blit_screen` 是核心每帧渲染完后调用的,它把核心的输出搬进当前 `updates[]` 表面,然后 `rg_display_submit()`。

`event_handler` 处理 `rg_event_t` 广播,比如 `RG_EVENT_REDRAW`、`RG_EVENT_LOWMEMORY`。

### ④ 调色板构造

```c
static void build_palette(int n)                    // :60
{
    uint16_t *pal = nofrendo_buildpalette(n, 16);
    for (...)
    {
        uint16_t color = (pal[i] >> 8) | ((pal[i]) << 8);   // LE -> BE
        updates[0]->palette[i] = color;
        updates[1]->palette[i] = color;
    }
}
```

**这是字节序转换的实际发生地之一。** 详见 [06 像素格式与字节序](Guide-06-PixelFormats)。

### ⑤ GUI 选项回调

```c
static rg_gui_event_t sprite_limit_cb(rg_gui_option_t *option, rg_gui_event_t event)   // :72
static rg_gui_event_t overscan_update_cb(...)                                          // :88
static rg_gui_event_t autocrop_update_cb(...)                                          // :102
static rg_gui_event_t palette_update_cb(...)                                           // :124

static void options_handler(rg_gui_option_t *dest)                                     // :182
{
    *dest++ = (rg_gui_option_t){0, _("Palette"), "-", RG_DIALOG_FLAG_NORMAL, &palette_update_cb};
    // ...
}
```

`options_handler` 往游戏内菜单追加条目,每条绑定一个回调。**注意 `_()` 宏** —— 所有界面文字都要包裹它以支持多语言(见 [本地化(译)](Doc-LOCALIZATION))。

回调返回 `rg_gui_event_t`,框架据此决定是否重绘、是否关闭菜单。

### 特殊:NSF 音乐模式

```c
static void nsf_draw_overlay(void)      // :165
```

NES 的 `.nsf` 是纯音乐文件,没有画面。这个函数在游戏运行时叠加一个音乐信息层。

**这类"某系统特有的额外功能"就是 port 文件存在的意义** —— 框架不可能预知每个核心需要什么。

---

## 双缓冲:为什么是 `updates[0]` / `updates[1]`

因为 `rg_display_submit()` 传的是**指针**,而且是异步的(见 [05 显示管线](Guide-05-DisplayPipeline))。

如果只有一个表面:

```
核心渲染第 N 帧 -> submit(指针) -> 核心立刻开始渲染第 N+1 帧
                                    ^
                                    显示任务还在读第 N 帧的数据 -> 画面撕裂/错乱
```

双缓冲让核心和显示任务各用一块,交替切换:

```c
currentUpdate = (currentUpdate == updates[0]) ? updates[1] : updates[0];
```

`main_sms.c` 里能看到 `updates[currentUpdate == updates[0]]` 这种写法 —— 取"另一个"缓冲。

> **注意:** 有些 port 文件用 `MEM_FAST`(内部 SRAM),有些用 `MEM_ANY`(允许 PSRAM)。选择依据是表面大小与访问频率:GB 的 160×144 很小可以放内部 RAM,NES 的 256×240 就要看情况。**放 PSRAM 会慢,但省内部 RAM。**

---

## 各核心的特殊约束

移植或改造时要注意这些"不规则"之处:

### handy(Lynx)是 C++

`main_lynx.cpp` 是唯一的 `.cpp` port 文件。`mikie.h` 里是 `class CMikie : public CLynxBase`。

上游 `BUILDING.md` 提到非 ESP32 移植的最低要求时特别注明:

> Compiler: C99 (**and C++03 for handy-go**)

### snes9x 有一段 MIPS 内联汇编

`retro-core/components/snes9x/src/tile.c:183,270` 有 `__asm__ __volatile__`,但被条件保护:

```c
#if defined(__MIPSEL) && defined(__GNUC__) && !defined(NO_ASM)
```

那是给 MIPS 设备(如 Dingoo)用的。**在 Xtensa 和 RISC-V 上都走 C 回退路径,不是移植障碍。**

(仓库里还有个 `snes9x-fcipaq` 分支,`fcipaq` 就是那个 MIPS 优化版。)

### smsplus 一个核心支持四个系统

`main_sms.c` 同时服务 SMS / Game Gear / Colecovision / SG-1000,靠 ROM 格式自己区分。`configNs` 是 `sms` / `gg` / `col` 三个不同值,但都分发到 `sms_main()`。

目录里还有 `coleco_bios.h` —— Coleco 需要 BIOS。

### gw-emulator 需要预先打包的 ROM

上游 `README.md`:

> The roms must be packed with [LCD-Game-Shrinker](https://github.com/bzhxx/LCD-Game-Shrinker)

Game & Watch 的 ROM 不能直接用,要先经过那个工具处理。

### nofrendo 目录特别大

8.3 MB / 92 个文件,其中大头是 `mappers/`(NES 有上百种卡带映射芯片)和 `docs/`。还带 `database.h`(游戏数据库,用于识别特定游戏的特殊处理)和 `palettes.h`(多套调色板)。

### gwenesis 含两个 CPU

`src/cpus/M68K/` 和 `src/cpus/Z80/` —— Genesis 是 M68K 主 CPU + Z80 音频 CPU 的双处理器架构。

### fmsx 含通用 Z80 与 EMULib

`src/Z80/` 和 `src/EMULib/` 是 fMSX 作者的可复用库,不只服务 MSX。

---

## 核心目录结构的规律

大部分核心遵循相似的分文件方式,认得出来就能快速定位:

| 文件 | 职责 |
|---|---|
| `cpu.c` | CPU 模拟(6502 / Z80 / 68000 / H6280 …) |
| `lcd.c` / `vdp.c` / `gfx.c` / `render.c` | 视频 |
| `sound.c` / `psg.c` | 音频 |
| `hw.c` / `system.c` / `pio.c` | 主板/外围 |
| `state.c` | 即时存档的序列化 |
| `loadrom.c` / `cart.c` | ROM 加载 |
| `tables.h` / `*instr.h` / `*mak.h` | 指令表(常由脚本生成) |
| `config.h` | 核心自己的编译期开关 |
| `CREDITS` | 来源与作者 |

例如 gnuboy 只有 17 个文件,一目了然:

```
gnuboy/
├── cpu.c / cpu.h        Z80 变体
├── lcd.c / lcd.h        PPU
├── sound.c / sound.h    APU
├── hw.c / hw.h          主板
├── gnuboy.c / gnuboy.h  顶层接口 ← port 文件主要调这个
├── tables.h             指令表
├── CREDITS / COPYING
├── docs/
└── tests/
```

---

## 动手:替换或新增一个核心

### 替换现有核心(比如换个 SNES 核心)

1. 把新核心放进 `retro-core/components/<新名字>/`,配好它自己的 `CMakeLists.txt`
2. 改 `retro-core/CMakeLists.txt` 的 `COMPONENTS`,把 `snes9x` 换成新名字
3. 重写 `retro-core/main/main_snes.c` —— 这是工作量最大的部分
4. `main.c` 的分发链不用动(`configNs == "snes"` 仍然调 `snes_main()`)

仓库里的 `Snes9x-1.60-old` 和 `snes9x-fcipaq` 分支就是这类尝试的痕迹。

### 新增一个系统

1. 核心放进 `retro-core/components/<名字>/`
2. 加进 `COMPONENTS`
3. 写 `retro-core/main/main_<系统>.c`,实现 `rg_handlers_t` 的回调
4. 在 `retro-core/main/main.c` 的分发链里加 `else if (strcmp(app->configNs, "xxx") == 0) xxx_main();`
5. 在 `retro-core/main/shared.h` 里声明 `xxx_main()`
6. **launcher 侧**:让它认识新的 `configNs`(ROM 目录名、扩展名、显示名)
7. 如果核心需要 BIOS,在 `README.md` 的 BIOS 章节补上路径

### port 文件的最小骨架

```c
#include "shared.h"

static rg_surface_t *updates[2];
static rg_surface_t *currentUpdate;

static bool save_state_handler(const char *filename) { /* ... */ return true; }
static bool load_state_handler(const char *filename) { /* ... */ return true; }
static bool reset_handler(bool hard)                 { /* ... */ return true; }
static bool screenshot_handler(const char *f, int w, int h) { /* ... */ return true; }
static void event_handler(int event, void *arg)      { /* ... */ }
static void options_handler(rg_gui_option_t *dest)   { /* ... */ }

static rg_handlers_t handlers = {
    .loadState = load_state_handler,
    .saveState = save_state_handler,
    .reset = reset_handler,
    .screenshot = screenshot_handler,
    .event = event_handler,
    .options = options_handler,
};

void xxx_main(void)
{
    rg_app_t *app = rg_system_init(SAMPLE_RATE, &handlers, NULL);
    /* 读设置 -> 创建表面 -> 初始化核心 -> 主循环 */
    rg_system_exit();
}
```

**所有 port 文件都是这个形状的变体。** 认准它,读任何一个都很快。

---

## 小结

| 你以为 | 实际 |
|---|---|
| retro-go 的核心是作者写的 | 全部 vendored 自第三方,作者做的是**改造与适配** |
| 核心通过 submodule 管理 | **直接复制进仓库**,零外部依赖 |
| 核心是原版开源模拟器 | 都被大幅改造过以适应 ESP32 的内存与性能约束 |
| 接一个核心要改框架 | 只需写一个 200~400 行的 port 文件,框架通过 `rg_handlers_t` 反向调用 |
| 所有核心都是 C | handy 和 snes9x 是 **C++** |
| 每个系统一个核心 | smsplus 一个核心支持 4 个系统;retro-core 一个 bin 装 8 个系统 |
| 所有核心的许可都一样 | 各不相同,`fmsx` 甚至没有许可文件 |

---

## 下一步

- 想回顾 app 之间怎么切换 → [03 运行时架构](Guide-03-RuntimeArch)
- 想知道 surface 之后像素怎么走 → [05 显示管线](Guide-05-DisplayPipeline)
- 想知道为什么 port 文件里要做字节序转换 → [06 像素格式与字节序](Guide-06-PixelFormats)
- 想看一个完整移植里核心是怎么被验证的 → [P4-02 target 搭建与 P0 编译](P4-02-Target-Setup)
- 术语不清 → [术语表](Glossary)
