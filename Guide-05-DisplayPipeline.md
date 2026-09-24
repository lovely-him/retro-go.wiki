# 05 显示管线

> **本篇目标**:读完你能追踪一个像素从模拟器核心到屏幕的完整路径,理解 `rg_display.c` 每个阶段在做什么,并且能自己写一个显示驱动。
>
> **前置知识**:读完 [04 HAL 与 target 机制](Guide-04-HAL-And-Targets),知道驱动契约是那 6 个 static 函数。
>
> **对应上游文档**:上游没有显示管线的文档。`rg_display.h`(4 KB)是最好的入口,本篇是对它和 `rg_display.c`(23 KB)的梳理。

---

## 一句话结论

> **retro-go 的整个显示层是为"SPI 屏 + 屏内自带 GRAM + 字节流推送"这一种模型设计的。**
>
> 换成 DPI 屏(内存映射帧缓冲)时,需要改的不是某几行代码,而是**对驱动契约的理解**。

---

## 第一层理解:全链路总览

```
模拟器核心渲染
      |
      v
rg_surface_t           源表面,如 GB 的 160x144,格式可能是 PAL565_BE
      |
      | rg_display_submit(surface, flags)     <- 异步,投递到 display task 队列
      v
[display task]
      |
      +-- update_viewport_scaling()          计算视口、缩放步长、建映射表
      |
      +-- write_update(surface)              主渲染路径
      |     |
      |     +-- 按 4 行一条带循环:
      |     |     lcd_get_buffer(LCD_BUFFER_LENGTH)
      |     |     RENDER_LINE: 查映射表 + 解调色板 + 字节序转换
      |     |     filter_x / filter_y: 混合相邻像素
      |     |     rg_hash() 算行校验和 -> 与上次比较 -> 决定是否更新
      |     |     lcd_set_window() / lcd_send_buffer()
      |     |
      |     +-- 穿插 draw_on_screen_display() 画电量等 OSD
      |
      v
显示驱动 (drivers/display/*.h)
      |
      +-- SPI 屏: 排队 SPI 事务 -> 面板 GRAM
      +-- DPI 屏: 写入 SoC 内存里的帧缓冲 -> DSI 桥持续扫描输出
```

### `rg_display_submit()` 是异步的

`rg_display.c:492`:

```c
void rg_display_submit(const rg_surface_t *update, uint32_t flags)
{
    const int64_t time_start = rg_system_timer();

    // Those things should probably be asserted, but this is a new system let's be forgiving...
    if (!update || !update->data)
        return;

    if (display.source.width != update->width || display.source.height != update->height)
    {
        rg_display_sync(true);
        display.source.width = update->width;
        display.source.height = update->height;
        display.changed = true;
    }

    rg_task_send(display_task_queue, &(rg_task_msg_t){.dataPtr = update});

    counters.blockTime += rg_system_timer() - time_start;
    counters.totalFrames++;
}
```

有一个专门的 FreeRTOS 任务在消费队列。核心线程只在**队列满**时才阻塞,阻塞时长记进 `counters.blockTime`。

> **注意:** 传的是**指针**,不是拷贝。所以 port 文件通常用双缓冲(`updates[0]` / `updates[1]`),否则下一帧会覆盖还在被显示任务读取的数据。

`rg_display_sync(true)` 是忙等队列排空:

```c
bool rg_display_sync(bool block)
{
    while (block && rg_task_messages_waiting(display_task_queue))
        continue; // We should probably yield?
    return !rg_task_messages_waiting(display_task_queue);
}
```

那句 `// We should probably yield?` 是作者自己留的疑问。

---

## 第二层理解:`rg_surface_t` 与像素格式

```c
typedef enum
{
    RG_PIXEL_565_BE = 0x01, // 16bit RGB
    RG_PIXEL_565_LE = 0x02, // 16bit RGB
    RG_PIXEL_888    = 0x03, // 24bit RGB
    // ...
    RG_PIXEL_PALETTE = 0x80, // Use palette
    RG_PIXEL_PAL565_BE = RG_PIXEL_565_BE | RG_PIXEL_PALETTE,
    RG_PIXEL_PAL565_LE = RG_PIXEL_565_LE | RG_PIXEL_PALETTE,
    RG_PIXEL_PAL888 = RG_PIXEL_888 | RG_PIXEL_PALETTE,
    // ...
} rg_pixel_format_t;

#define RG_PIXEL_GET_SIZE(format) \
    ((format & RG_PIXEL_PALETTE) ? 1 : (((format) & RG_PIXEL_FORMAT) == RG_PIXEL_888 ? 3 : 2))
```

`RG_PIXEL_PALETTE` 是**位标志**,可以和色深或起来。带调色板的表面每像素只占 1 字节(索引),查表得到 16 位颜色 —— 这是 NES / SMS / PCE / DOOM 这类调色板机器的天然表示,能省一半以上内存和带宽。

`rg_surface.h:50` 有一句注释值得记住:

```c
// rg_image_t always contains a RG_PIXEL_565_LE surface
```

以及:

```c
#define rg_surface_resize(source, new_width, new_height) \
    rg_surface_convert(source, new_width, new_height, RG_PIXEL_565_LE)
```

**图片(封面、主题素材)统一是 LE,而模拟器输出统一是 BE。** 这个不一致是历史造成的,详见 [06 像素格式与字节序](Guide-06-PixelFormats)。

---

## 第三层理解:缩放与滤波

### 视口计算

`update_viewport_scaling()`(`rg_display.c:265`)把源表面映射到屏幕上的一个视口:

```c
    if (config.scaling == RG_DISPLAY_SCALING_FULL)
    {
        new_width = screen_width;
        new_height = screen_height;
    }
    else if (config.scaling == RG_DISPLAY_SCALING_FIT)
    {
        new_width = FLOAT_TO_INT(screen_height * ((float)src_width / src_height));
        new_height = screen_height;
        if (new_width > screen_width) {
            new_width = screen_width;
            new_height = FLOAT_TO_INT(screen_width * ((float)src_height / src_width));
        }
    }
    else if (config.scaling == RG_DISPLAY_SCALING_ZOOM)
    {
        new_width = FLOAT_TO_INT(src_width * config.custom_zoom);
        new_height = FLOAT_TO_INT(src_height * config.custom_zoom);
    }

    // Everything works better when we use even dimensions!
    new_width &= ~1;
    new_height &= ~1;

    display.viewport.left = (screen_width - new_width) / 2;
    display.viewport.top = (screen_height - new_height) / 2;
```

四种缩放模式(`rg_display.h`):

| 枚举 | 行为 |
|---|---|
| `RG_DISPLAY_SCALING_OFF` | 不缩放,居中。**像素完美**,但 GB 的 160×144 在 320×240 屏上只占一小块 |
| `RG_DISPLAY_SCALING_FIT` | 等比放大到刚好放下,可能有黑边 |
| `RG_DISPLAY_SCALING_FULL` | 拉伸填满,可能变形 |
| `RG_DISPLAY_SCALING_ZOOM` | 自定义倍数,等比 |

`new_width &= ~1` 强制偶数,作者的注释是 "Everything works better when we use even dimensions!" —— 因为后面的滤波要取相邻像素,奇数宽度会导致边界处理不一致。

### 映射表:避免内层循环里的浮点

```c
    display.viewport.step_x = (float)src_width / display.viewport.width;
    display.viewport.step_y = (float)src_height / display.viewport.height;

    for (int x = 0; x < screen_width; ++x)
        map_viewport_to_source_x[x] = FLOAT_TO_INT(x * display.viewport.step_x);
    for (int y = 0; y < screen_height; ++y)
        map_viewport_to_source_y[y] = FLOAT_TO_INT(y * display.viewport.step_y);
```

**预计算两张查找表**,渲染时内层循环只做整数索引:

```c
#define RENDER_LINE(PTR_TYPE, PIXEL) { \
    PTR_TYPE *buffer = (PTR_TYPE *)(data + map_viewport_to_source_y[y] * stride);\
    for (int xx = 0; xx < draw_width; ++xx) { \
        int x = map_viewport_to_source_x[xx]; \
        *line_buffer_ptr++ = (PIXEL); \
    } \
}
```

这是最近邻采样。**同样的技巧在任何需要缩放的驱动里都适用** —— 本 fork 的 MIPI-DSI 驱动里的 `dsi_xmap[]` 就是照这个思路做的。

函数末尾还会打印一行很有用的日志,调缩放问题时先看它:

```c
RG_LOGI("%dx%d@%.3f => %dx%d@%.3f left:%d top:%d step_x:%.2f step_y:%.2f", ...);
```

### 滤波只在非整数倍时启用

```c
    display.viewport.filter_x = (config.filter == RG_DISPLAY_FILTER_HORIZ || config.filter == RG_DISPLAY_FILTER_BOTH) &&
                                (config.scaling && (display.viewport.width % src_width) != 0);
```

`viewport.width % src_width != 0` 意思是"不是整数倍放大"。整数倍放大时每个源像素正好对应 N 个目标像素,不会有采样错位,滤波纯属浪费。`filter_y` 同理。

四种滤波模式:`RG_DISPLAY_FILTER_OFF` / `HORIZ` / `VERT` / `BOTH`。

### 三层坐标不要搞混

```c
typedef struct
{
    struct
    {
        int real_width, real_height; // Real physical resolution
        int width, height;           // Visible resolution (minus margins)
        struct {int left, top, right, bottom;} margins;
        int format;
    } screen;
    struct
    {
        int top, left;
        int width, height;
        float step_x, step_y;
        bool filter_x, filter_y;
    } viewport;
    struct
    {
        int width, height;
    } source;
    bool changed;
} rg_display_t;
```

| 层 | 含义 | 由什么决定 |
|---|---|---|
| `screen.real_*` | 面板控制器的物理分辨率 | `RG_SCREEN_WIDTH/HEIGHT` |
| `screen.width/height` | 减去 margins 后的可见区 | `RG_SCREEN_VISIBLE_AREA` |
| `viewport.*` | 游戏画面实际占的那块 | 缩放模式 + 源尺寸 |
| `source.*` | 核心交出来的表面尺寸 | 各系统固有,如 GB 是 160×144 |

`margins` 是给"控制器分辨率大于可见区"的屏用的(比如 240×320 的控制器只接了 240×240 的屏)。**它不是缩放机制**,别拿它做 UI 适配。

获取当前状态用 `rg_display_get_info()`,返回 `const rg_display_t *`。

---

## 第四层理解:条带模型与脏行检测

### 为什么是"4 行一条带"

```c
#define LCD_BUFFER_LENGTH (RG_SCREEN_WIDTH * 4)   // In pixels     <- rg_display.c:7
```

- 太大:缓冲区占内存,且 SPI 屏的单次 DMA 传输有上限
- 太小:每行都要重设一次窗口(发 CASET/RASET/RAMWR 三条命令),开销占比过高
- 4 行是经验平衡点

320 宽的屏 → `LCD_BUFFER_LENGTH = 1280` 像素 → 2560 字节的条带缓冲。

### 主循环

`write_update()`(`rg_display.c:96`)的核心:

```c
    int lines_per_buffer = LCD_BUFFER_LENGTH / draw_width;
    int lines_remaining = draw_height;
    int window_top = -1;

    for (int y = 0; y < draw_height;)
    {
        int lines_to_copy = RG_MIN(lines_per_buffer, lines_remaining);

        // The vertical filter requires a block to start and end with unscaled lines
        if (filter_y)
        {
            while (lines_to_copy > 1 && (LINE_IS_REPEATED(y + lines_to_copy - 1) ||
                                         LINE_IS_REPEATED(y + lines_to_copy)))
                --lines_to_copy;
        }

        uint16_t *line_buffer = lcd_get_buffer(LCD_BUFFER_LENGTH);
        /* ... 填充 lines_to_copy 行 ... */

        if (need_update)
        {
            int left = display.screen.margins.left + draw_left;
            int top = display.screen.margins.top + draw_top + y - lines_to_copy;
            if (top != window_top)
                lcd_set_window(left, top, draw_width, lines_remaining);
            lcd_send_buffer(line_buffer, draw_width * lines_to_copy);
            window_top = top + lines_to_copy;
        }
        else
        {
            // Return unused buffer
            lcd_send_buffer(line_buffer, 0);
        }
    }
```

### 脏行检测

每行算一次校验和,与上一帧比较:

```c
    uint32_t checksum = 0xFFFFFFFF;
    bool need_update = !partial_update;
    /* ... 填充行 ... */
    if (partial_update)
        checksum = rg_hash((void*)(line_buffer_ptr - draw_width), draw_width * 2);

    if (screen_line_checksum[draw_top + y] != checksum)
    {
        screen_line_checksum[draw_top + y] = checksum;
        need_update = true;
    }
```

由 `RG_SCREEN_PARTIAL_UPDATES`(默认 1)控制。**效果显著**:GB 游戏大量帧只有角色周围几行变化,launcher 静止时几乎全部命中缓存。

`LINE_IS_REPEATED(y)` 是另一个优化:垂直缩放时如果两行映射到同一个源行,直接 `memcpy` 上一行而不去采样:

```c
    if (i > 0 && LINE_IS_REPEATED(y))
    {
        memcpy(line_buffer_ptr, line_buffer_ptr - draw_width, draw_width * 2);
        line_buffer_ptr += draw_width;
    }
```

---

## 关键:驱动契约的精确语义

`rg_display.c:30-37` 声明了 8 个 static 函数:

```c
static void lcd_init(void);
static void lcd_deinit(void);
static void lcd_sync(void);
static void lcd_set_rotation(int rotation);
static void lcd_set_backlight(float percent);
static void lcd_set_window(int left, int top, int width, int height);
static inline uint16_t *lcd_get_buffer(size_t length);
static inline void lcd_send_buffer(uint16_t *buffer, size_t length);
```

驱动**不需要实现全部** —— `lcd_set_rotation` 就没有任何驱动实现它(声明了但从未被调用,static 未使用不产生链接错误)。

### 三个必须搞清楚的语义

**① `lcd_send_buffer(buffer, 0)` 是合法的**

表示"归还缓冲,但没有数据要发"。脏行检测跳过未变化的条带时走这条。驱动必须能处理 `length == 0`。

`ili9341.h` 的处理:

```c
static inline void lcd_send_buffer(uint16_t *buffer, size_t length)
{
    if (length > 0)
        spi_queue_transaction(buffer, length * sizeof(*buffer), 3);
    /* ... 否则把 buffer 还回池里 ... */
}
```

**② `lcd_set_window` 的 `height` 是"剩余总行数",不是本次条带行数**

看上面主循环:`lcd_set_window(left, top, draw_width, lines_remaining)`。语义是"从 `(left, top)` 开始,宽 `draw_width`,接下来最多会发这么多行"。

**③ 连续的 `send_buffer` 不再调 `set_window`,驱动必须自己维护行游标**

`if (top != window_top)` —— 只有在不连续(中间跳过了未变化的行)时才重新设窗口。

### `rg_display_write_rect` 的循环

`rg_display.c:521` 起的这个公开 API 是给核心直接推矩形用的:

```c
    lcd_set_window(left + display.screen.margins.left, top + display.screen.margins.top, width, height);

    for (size_t y = 0; y < height;)
    {
        uint16_t *lcd_buffer = lcd_get_buffer(LCD_BUFFER_LENGTH);
        size_t num_lines = RG_MIN(LCD_BUFFER_LENGTH / width, height - y);

        // Copy line by line because stride may not match width
        for (size_t line = 0; line < num_lines; ++line)
        {
            uint16_t *src = (void *)buffer + ((y + line) * stride);
            uint16_t *dst = lcd_buffer + (line * width);
            if (flags & RG_DISPLAY_WRITE_NOSWAP)
                memcpy(dst, src, width * 2);
            else
                for (size_t i = 0; i < width; ++i)
                    dst[i] = (src[i] >> 8) | (src[i] << 8);
        }

        lcd_send_buffer(lcd_buffer, width * num_lines);
        y += num_lines;
    }
    lcd_sync();
```

**那句注释 "Copy line by line because stride may not match width" 是理解整个契约的钥匙** —— 见下一节。

### 关于 `rg_display_driver_t`:它是残留物

`rg_display.h` 里定义了一个看起来很正规的驱动结构体(8 个函数指针),**但它没被使用**。`rg_display.c:9` 有一行被注释掉的:

```c
// static rg_display_driver_t driver;
```

而所有驱动头文件里的实例都只填了 `.name`:

```c
const rg_display_driver_t rg_display_driver_ili9341 = { .name = "ili9341", };
const rg_display_driver_t rg_display_driver_dummy   = { .name = "dummy", };
```

`rg_display.c` 直接调用 static 函数,不走函数指针。**写新驱动时按 static 函数的方式实现,那个结构体填个名字保持一致即可。**

用 static 函数而非函数指针是有性能理由的:内层循环每像素都要用到,函数指针会阻止内联。

---

## 关键:SPI GRAM 模型 vs DPI 帧缓冲模型

这是换屏时最容易误判的地方。

| | SPI 屏(ILI9341/ST7789) | DPI 屏(MIPI-DSI 视频模式) |
|---|---|---|
| 屏内有 GRAM 吗 | **有** | **没有** |
| 谁负责刷新 | 屏自己 | **SoC 持续扫描输出** |
| MCU 侧内存 | 只需条带缓冲(几 KB) | 需完整帧缓冲(800×1280×2 = **2 MB**) |
| `send_buffer` 的语义 | 排队一个异步 DMA 事务 | 同步写入内存 |
| `lcd_sync` 的语义 | 等 DMA 排空 | 无事可做(但要处理 cache 回刷) |
| 部分更新 | 天然支持(设小窗口推几条线) | 支持,但**扫描带宽恒定**,与是否更新无关 |
| 撕裂 | 不会(屏有自己的刷新节奏) | **会**,除非多缓冲 + 场消隐同步 |
| cache 一致性 | 不涉及 | **必须 `esp_cache_msync` 回刷** |

### 为什么"传帧缓冲指针给 `lcd_get_buffer`"行不通

直觉上,既然 DPI 屏是内存映射的,让 `lcd_get_buffer()` 直接返回帧缓冲里的地址不就零拷贝了?

**不行,因为调用方控制内存布局。** 回看 `rg_display_write_rect`:

```c
uint16_t *dst = lcd_buffer + (line * width);      // 行距 = width
```

调用方假定拿到的是**行距为 `width` 的紧凑缓冲**。而帧缓冲的行距必须是 `real_width`(比如 800)。

当 `width < real_width` 时(模拟器输出几乎总是如此 —— GB 是 160×144,放大 4 倍也才 640×576,居中在 800×1280 里),直接返回帧缓冲指针会让**每行都写错位置**,画面呈斜切错乱。

要支持零拷贝,必须重写 `write_update` 和 `rg_display_write_rect` 的内层循环 —— 那是 23 KB 里最核心、最性能敏感的部分,而且会影响所有 target。

**结论:拷贝不是低效,它是这个契约的必然结果。**

### DPI 屏的额外负担:cache 一致性

帧缓冲在 PSRAM,CPU 经 L2 cache 写入,而 DSI 桥直接读物理内存。IDF 自己的 `esp_lcd_panel_dpi.c` 在每次 `draw_bitmap` 后都做:

```c
esp_cache_msync(addr, size, ESP_CACHE_MSYNC_FLAG_DIR_C2M | ESP_CACHE_MSYNC_FLAG_UNALIGNED);
```

自己写驱动时必须照做,否则画面不更新或出现随机斑块。

一个实用技巧:**按整行跨度回刷,而不是只刷脏列**。干净的 cache line 回刷不产生总线流量,换来的是每次 `send_buffer` 只需一次 `msync` 调用而不是每行一次。

### 一个反直觉的性能事实

DPI 屏的扫描是**持续**的:

```
800 x 1280 x 2 字节 x 60 Hz = 123 MB/s 的 PSRAM 读带宽,恒定开销
```

**这与你画不画东西无关。** 相比之下,我们的拷贝最坏情况(整屏重绘)再加 123 MB/s 写,最多让 PSRAM 流量翻倍 —— 而脏行检测保证实际重绘远小于整屏。

所以:**扫描带宽才是不可优化的恒定成本,拷贝不是决定成败的因素。**

---

## OSD 为什么穿插在渲染循环里

`draw_on_screen_display()`(`rg_display.c:47`)画电量、音量、亮度这些指示器。它不是在帧末一次性画,而是**跟着渲染进度穿插**:

```c
        // Drawing the OSD as we progress reduces flicker compared to doing it once at the end
        if (osd_next_call && draw_top + y >= osd_next_call)
        {
            osd_next_call = draw_on_screen_display(0, draw_top + y);
            window_top = -1;
        }
```

作者注释说明理由:

> Drawing the OSD as we progress reduces flicker compared to doing it once at the end
>
> 译:边渲染边画 OSD,比帧末一次画完的闪烁更少

如果帧末再画,OSD 区域会被写两次(先被游戏内容覆盖,再被 OSD 覆盖),在 SPI 屏上能看到闪烁。穿插着画就只写一次。

注意 `window_top = -1` —— OSD 自己会调 `lcd_set_window`,把主循环的窗口状态打乱了,所以强制下次重新设窗口。**这是驱动维护行游标时必须容忍的:窗口会被中途打断。**

---

## `blend_pixels()`:16 位色的快速平均

滤波要混合相邻像素。`rg_display.c:80`:

```c
{
    // Fast path (taken 80-90% of the time)
    if (a == b)
        return a;

    // Not the original author, but a good explanation is found at:
    // https://medium.com/@luc.trudeau/fast-averaging-of-high-color-16-bit-pixels-cb4ac7fd1488
    a = (a << 8) | (a >> 8);
    b = (b << 8) | (b >> 8);
    unsigned s = a ^ b;
    unsigned v = ((s & 0xF7DEU) >> 1) + (a & b) + (s & 0x0821U);
    return (v << 8) | (v >> 8);

    // This is my attempt at averaging two 565BE values without swapping bytes (3x the speed of the code above)
    // return (((a ^ b) & 0b1101111011110110U) >> 1) + (a & b);
}
```

三个细节:

1. **`if (a == b) return a` 的快速路径占 80-90%** —— 相邻像素相同的概率很高
2. 那个位运算技巧避免了逐通道拆分:先把两个 565 值的差异位右移 1 位(带掩码防止通道间进位),再加上公共部分
3. **它先把 BE 换成 LE 再算,算完换回 BE** —— 因为 `0xF7DE` / `0x0821` 这两个掩码是按 LE 位布局设计的

最后那条被注释掉的代码是作者自己尝试的"不交换字节的 BE 版本",标注 **3x the speed**。这说明字节序转换的成本作者也意识到了。详见 [06 像素格式与字节序](Guide-06-PixelFormats)。

---

## 动手:改一个缩放行为试试

最容易观察的实验是关掉脏行检测。在 target 的 `config.h` 里加:

```c
#define RG_SCREEN_PARTIAL_UPDATES 0
```

重编后每帧都会全量推送。在 SPI 屏上能明显看到帧率下降(尤其是 launcher 这种大面积静止的界面);在 DPI 屏上看不出区别,因为扫描带宽本来就是恒定的。

这个实验能让你直观感受到脏行检测省了多少。

另一个实验:把 `RG_DISPLAY_SCALING_FIT` 改成 `FULL`,看画面被拉伸变形 —— 这能让你直观理解 viewport 与 source 的关系。

---

## 小结

| 你以为 | 实际 |
|---|---|
| `rg_display_submit()` 同步渲染 | **异步**,投递到 display task 队列,传的是指针不是拷贝 |
| 缩放时每像素做浮点运算 | 预计算 `map_viewport_to_source_x/y[]` 查找表,内层纯整数索引 |
| 滤波总是生效 | 只在**非整数倍**缩放时启用 |
| `margins` 可以用来做分辨率适配 | 它是给"控制器比可见区大"的屏用的,与缩放无关 |
| 图片和模拟器输出用同一种像素格式 | 图片统一 LE,模拟器输出统一 BE |
| 驱动通过 `rg_display_driver_t` 函数指针调用 | 那个结构体是**残留物**,`rg_display.c` 直接调 static 函数 |
| `lcd_get_buffer` 可以返回帧缓冲地址实现零拷贝 | **不行**。调用方按 `width` 紧凑排布,帧缓冲需要 `real_width` 行距 |
| `lcd_send_buffer` 总是有数据 | `length == 0` 表示归还缓冲,必须处理 |
| `lcd_set_window` 的 height 是本次行数 | 是**剩余总行数**;且连续推送时不再调用,驱动要自己维护游标 |
| 窗口一次设好用到帧末 | OSD 会中途打断,`window_top = -1` 强制重设 |
| DPI 屏的拷贝是主要性能瓶颈 | 恒定的是**扫描带宽**(800×1280×2×60Hz = 123 MB/s),拷贝最坏只让它翻倍 |

---

## 下一步

- 想知道为什么全链路是大端 RGB565、改起来为什么牵一发动全身 → [06 像素格式与字节序](Guide-06-PixelFormats)
- 想看一个 DPI 屏驱动的完整实现(含上面所有契约的落地) → [P4-03 MIPI-DSI 显示驱动](P4-03-Display-Driver)
- 想知道核心怎么把画面交出来 → [07 模拟器核心](Guide-07-EmulatorCores)
- 术语不清 → [术语表](Glossary)
