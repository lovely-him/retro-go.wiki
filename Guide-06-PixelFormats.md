# 06 像素格式与字节序

> **本篇目标**:读完你能解释 retro-go 为什么全链路使用大端 RGB565,知道这个决定渗透到了哪些文件,以及在换用内存映射屏幕时有哪些应对方案及其代价。
>
> **前置知识**:读完 [05 显示管线](Guide-05-DisplayPipeline)。
>
> **对应上游文档**:上游完全没有讨论这件事。本篇是从代码里梳理出来的。

---

## 一句话结论

> **大端 RGB565 不是一个"选择",而是 SPI 屏的两个硬件事实叠加出来的必然结果:SPI 按内存地址顺序发字节,而面板要求每个像素的高字节先到。**
>
> 换成内存映射的 DPI 屏后,这个前提消失了,但整条链路已经按它建好了。

---

## 第一层理解:RGB565 的两种字节序

RGB565 是 16 位色:红 5 位、绿 6 位、蓝 5 位。作为一个 `uint16_t`,它的位布局是:

```
位:  15 14 13 12 11 | 10  9  8  7  6  5 |  4  3  2  1  0
     R  R  R  R  R  | G  G  G  G  G  G  |  B  B  B  B  B
```

retro-go 的 `C_RGB()` 宏(`rg_gui.h:147`)生成的就是这个布局:

```c
#define C_RGB(r, g, b) ((((r) >> 3) << 11) | (((g) >> 2) << 5) | (((b) & 0x1F)))
```

**注意:它不做任何字节交换。** 生成的是 CPU 原生(小端)的 `uint16_t`。

现在把这个 16 位值放进内存。Xtensa 和 RISC-V 都是小端:

```
数值:  0xABCD  (R=0b10101, G=0b011110, B=0b01101)

小端内存布局(地址递增 ->):
  地址 +0: 0xCD   (低字节)
  地址 +1: 0xAB   (高字节)

大端内存布局:
  地址 +0: 0xAB   (高字节)
  地址 +1: 0xCD   (低字节)
```

---

## 第二层理解:为什么 SPI 屏要求大端

SPI 屏(ILI9341 / ST7789)的像素数据是通过 **SPI 字节流**发送的。两个硬件事实:

1. **SPI 按内存地址顺序逐字节发送**
2. **MIPI DCS 规定 16 位色的高字节先发**(MSB first)

如果直接把小端内存发出去,面板会先收到 `0xCD`、再收到 `0xAB`,把它理解成 `0xCDAB` —— 红蓝通道错乱,颜色完全不对。

**解决办法**:在写进发送缓冲之前,把每个 `uint16_t` 的两个字节换过来。这样内存里的字节顺序就变成"高字节在低地址",SPI 按地址顺序发出时正好是 MSB first。

这就是 retro-go 全链路使用大端的原因。**它不是设计偏好,是被 SPI 的字节流性质逼出来的。**

---

## 第三层理解:交换发生在哪些地方

### 显示层:4 处

| 位置 | 代码 | 说明 |
|---|---|---|
| `rg_display.c:178` | `RENDER_LINE(uint16_t, (buffer[x] << 8) \| (buffer[x] >> 8))` | 主渲染路径。源是 `RG_PIXEL_565_LE` 时交换 |
| `rg_display.c:87-91` | `blend_pixels()` 里 3 次 rotate | 先转 LE 做位运算,算完转回 BE |
| `rg_display.c:557-565` | `rg_display_write_rect()` | 认 `RG_DISPLAY_WRITE_NOSWAP` 标志,但那是**调用方**传的 |
| `rg_display.c:577` | `color_be = (color_le << 8) \| (color_le >> 8)` | `rg_display_clear_rect()` |

注意 `write_update()` 的三条渲染分支(`rg_display.c:174-180`):

```c
if (format & RG_PIXEL_PALETTE)
    RENDER_LINE(uint8_t, palette[buffer[x]])          // 不交换 —— 调色板已是 BE
else if (format == RG_PIXEL_565_LE)
    RENDER_LINE(uint16_t, (buffer[x] << 8) | (buffer[x] >> 8))   // 交换
else
    RENDER_LINE(uint16_t, buffer[x])                  // 已是 BE,直通
```

### 表面转换层:4 处

`rg_surface.c` 已经**双向支持** LE 和 BE:

```c
141:        if (dest->format == RG_PIXEL_565_LE)   /* 直通 */
145:        else if (dest->format == RG_PIXEL_565_BE)
147:            COPY_PIXELS_1(SRC_PIXEL, ((uint16_t *)dst)[x] = (pixel << 8) | (pixel >> 8));
164:    else if (source->format == RG_PIXEL_565_LE)
168:    else if (source->format == RG_PIXEL_565_BE)
170:        COPY_PIXELS(((uint16_t *)src)[src_x]; pixel = (pixel << 8) | (pixel >> 8));
172:    else if (source->format == RG_PIXEL_PAL565_LE)
176:    else if (source->format == RG_PIXEL_PAL565_BE)
178:        COPY_PIXELS(source->palette[src[src_x]]; pixel = (pixel << 8) | (pixel >> 8));
240:    else if (dest->format == RG_PIXEL_565_BE)
245:            *ptr++ = (color << 8) | (color >> 8);
```

**这一层不需要改** —— 它本来就是格式无关的。

### port 文件:8 处

每个 app 的 port 文件在创建表面时都指定了 BE 格式:

| 文件:行 | 格式 |
|---|---|
| `retro-core/main/main_nes.c:208,209` | `RG_PIXEL_PAL565_BE` |
| `retro-core/main/main_gbc.c:257,258` | `RG_PIXEL_565_BE` |
| `retro-core/main/main_gbc.c:270` | `gnuboy_init(..., GB_PIXEL_565_BE, ...)` |
| `retro-core/main/main_sms.c:110,111` | `RG_PIXEL_PAL565_BE` |
| `retro-core/main/main_pce.c:204,205` | `RG_PIXEL_PAL565_BE` |
| `retro-core/main/main_lynx.cpp:98,102` | `MIKIE_PIXEL_FORMAT_16BPP_565_BE` |
| `retro-core/main/main_lynx.cpp:205,206` | `RG_PIXEL_565_BE` |
| `prboom-go/main/main.c:550` | `RG_PIXEL_PAL565_BE` |
| `fmsx/main/main.c:435,436` | `RG_PIXEL_565_BE` |
| `gwenesis/main/main.c:217` | `RG_PIXEL_PAL565_BE` |

### 核心内部:2 处

有两个核心把 BE 当成了一个**渲染模式**,内部有分支:

```c
// retro-core/components/handy/mikie.h:141
enum
{
   MIKIE_PIXEL_FORMAT_16BPP_565=0,      // ← 这就是 LE
   MIKIE_PIXEL_FORMAT_16BPP_565_BE
};

// retro-core/components/gnuboy/gnuboy.h:87
typedef enum
{
	GB_PIXEL_PALETTED,
	GB_PIXEL_565_LE,
	GB_PIXEL_565_BE,
} gb_video_fmt_t;
```

对应的分支在 `mikie.cpp:849` 和 `lcd.c:592`。

**这是个好消息**:核心本身支持 LE,改成 LE 不需要动核心的渲染逻辑,只需要在 port 文件里换个枚举值。

---

## 关键:调色板是 port 文件预交换的

`write_update()` 的调色板分支 `palette[buffer[x]]` **不做交换**。既然输出必须统一是 BE,那调色板本身就必须是 BE。

证据在 `retro-core/main/main_nes.c:60-67`:

```c
static void build_palette(int n)
{
    uint16_t *pal = nofrendo_buildpalette(n, 16);
    for (...)
    {
        uint16_t color = (pal[i] >> 8) | ((pal[i]) << 8);   // ← LE -> BE 预交换
        updates[0]->palette[i] = color;
        updates[1]->palette[i] = color;
    }
}
```

**核心给出的是 LE 调色板,port 文件负责转成 BE 存进 surface。**

这是理解"改全链路字节序到底要动多少地方"的关键 —— 不只是换个枚举值,**每个构造调色板的地方都要跟着改**。而调色板构造散落在各个 port 文件里,形式还不一样(`main_sms.c` 用的是 `render_copy_palette()` 加 `memcpy`)。

---

## 关键:框架的"逻辑色"其实是小端

一个容易忽略的事实:**retro-go 的逻辑颜色格式是 LE,BE 只是输出到 SPI 屏时的编码。**

证据:

1. `rg_gui.h:147` 的 `C_RGB()` 不做交换 —— 所有 GUI 颜色常量都是 LE
2. `rg_surface.h:50` 注释 "rg_image_t always contains a RG_PIXEL_565_LE surface" —— 图片统一 LE
3. `rg_surface_resize()` 宏默认输出 `RG_PIXEL_565_LE`
4. `rg_display_clear_rect()` 的参数名叫 `color_le`,内部才转成 `color_be`

所以 BE 只存在于两个地方:**模拟器输出的 surface** 和 **最终推给屏的条带缓冲**。GUI 和图片走的是 LE。

这也解释了为什么 `write_update()` 的三条分支里,只有 `RG_PIXEL_565_LE` 那条要交换 —— 另外两条(调色板、已是 BE)进来时就已经是 BE 了。

---

## 换用 DPI 屏时的三个方案

DPI 屏是内存映射的:硬件按 16 位**字**读帧缓冲,不存在"字节发送顺序"的问题。你存原生小端 `uint16_t` 就行。

而且经核实,**DPI 路径上没有任何字节序控制手段**:

- `esp_lcd_dpi_panel_config_t` 的字段只有 `pixel_format` / `in_color_format` / `out_color_format`,而 `lcd_color_format_t` 的取值是 `RGB565 / RGB666 / RGB888 / YUV422 / GRAY8` —— **没有字节序变体**
- `lcd_rgb_data_endian_t data_endian` 确实存在(`hal/lcd_types.h:30`),但它是 `esp_lcd_panel_dev_config_t` 的字段,**只被 SPI/I80 面板驱动消费**(全仓唯一使用者是 `esp_lcd_panel_st7789.c:114`)
- MIPI DCS `0x36`(MADCTL)的 BGR 位控制的是**子像素元素顺序**,不是字节序;`0x3A`(COLMOD)只管色深

### 方案对比

| | 方案 A:驱动内交换 | 方案 B:面板接受交换过的数据 | 方案 C:全链路改 LE |
|---|---|---|---|
| 做法 | 在新驱动的 blit 循环里 `(v<<8)\|(v>>8)` | 找面板的字节交换寄存器 | 改 `rg_display.c` 4 处 + 8 个 port 文件 + 各核心调色板构造 |
| 可行性 | 可行 | **不可行**(上面已核实无此手段) | 可行,核心已有 LE 模式 |
| 改动范围 | **仅新驱动文件** | — | 跨 5 个 app、约 12 个文件 |
| 对其它 target 的风险 | **零** | — | 需用默认保持 BE 的宏隔离 |
| 同步上游 | **零冲突** | — | 核心渲染路径每次同步都可能冲突 |
| 运行时代价 | 交换次数多约 6 倍(见下) | — | 更省 |
| 主要不确定性 | 无 | — | 各核心调色板构造点分散,需逐个核对 |

### 方案 A 的代价到底多大

放大后,驱动侧处理的像素数远多于显示层:

```
write_update 处理【逻辑】像素:GB 游戏视口约 320x288 ≈ 92K
驱动 blit 处理【面板】像素:同一区域放大 2.5 倍后约 800x720 ≈ 576K
```

**像素数多约 6 倍**,所以方案 A 的交换次数比方案 C 省下的多 6 倍。

但交换只是每次迭代里 3 条 ALU 指令,而每次迭代的主导成本是 **PSRAM 写入**。实测估计占 blit 时间 **5~15%**,不是数量级差异。

> **注意:** 这个 5~15% 是**估算**,尚未实测。方案 A 的代价可以用 `rg_display_get_counters()` 的 `blockTime` / `busyTime` 和 `RG_ENABLE_PROFILING` 测出来。先测再决定是否值得做方案 C。

### 为什么本 fork 选了方案 A

不是因为它更快(它更慢),而是:

1. **改动范围最小** —— 全部在新驱动文件里,上游文件零改动
2. **一次只动一个变量** —— 显示驱动首次上板时,如果颜色不对,能确定是驱动的问题而不是全链路重构的问题
3. **可回退** —— 如果实测发现交换真是瓶颈,再做方案 C,此时已有可对比的基线

这是典型的"先正确、再测量、后优化"。

---

## 常见错误对照表

| 症状 | 真正原因 | 修法 |
|---|---|---|
| 画面红蓝对调 | 字节序搞反了(该交换的没交换,或不该交换的交换了) | 检查驱动 blit 里的 rotate 方向 |
| 画面颜色完全错乱、像噪点 | 把 BE 数据当 RGB888 或反之 | 确认 `pixel_format` / `in_color_format` / `out_color_format` 三者一致 |
| 红绿位置对但偏色 | MADCTL 的 BGR 位设错 | `0x36` 写 `0x00`(RGB)或 `0x08`(BGR) |
| GUI 颜色对但游戏画面颜色不对 | 调色板没跟着改 | 检查 port 文件的 `build_palette()` |
| 只有部分区域颜色错 | 脏行检测跳过了需要重刷的行 | 临时设 `RG_SCREEN_PARTIAL_UPDATES 0` 验证 |

---

## 小结

| 你以为 | 实际 |
|---|---|
| 大端是作者的设计偏好 | 是 SPI"按地址顺序发字节 + 面板要 MSB first"逼出来的 |
| retro-go 全链路都是大端 | **逻辑色是 LE**(`C_RGB()`、图片、`rg_surface_resize`),BE 只存在于模拟器 surface 和推屏缓冲 |
| 改字节序就是换个枚举值 | 还要改**每个调色板构造点**,它们散落在各 port 文件且形式不一 |
| 核心只支持 BE | handy 和 gnuboy 都有 LE 模式,`rg_surface.c` 也双向支持 |
| DPI 屏可以配置字节序 | **不能**。`data_endian` 只服务 SPI/I80 面板,MADCTL 的 BGR 位是元素顺序不是字节序 |
| 驱动内交换代价很大 | 交换次数多约 6 倍,但只占 blit 时间 5~15%(估算,待实测) |

---

## 下一步

- 想知道这套格式在各核心里怎么落地 → [07 模拟器核心](Guide-07-EmulatorCores)
- 想看方案 A 的完整实现 → [P4-03 MIPI-DSI 显示驱动](P4-03-Display-Driver)
- 想回顾交换发生在管线的哪一步 → [05 显示管线](Guide-05-DisplayPipeline)
- 术语不清 → [术语表](Glossary)
