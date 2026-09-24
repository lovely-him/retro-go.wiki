# 联机对战

> 译自 [`components/retro-go/libs/netplay/NETPLAY.md`](https://github.com/ducalex/retro-go/blob/master/components/retro-go/libs/netplay/NETPLAY.md)
> 上游基线 commit:`4ced1206`(2026-01-19) · 翻译日期:2026-09-24
> 本文可能已过时。如有冲突,**以英文原文为准**。

---

本文档描述 Retro-Go 中联机对战(netplay)使用的网络协议。

**警告:本文档在很大程度上仍是进行中的工作,描述的是当前未经测试的 netplay 代码。随着设计缺陷和 bug 被发现,下列流程很可能会改变。**

Espressif 的文档表明 esp32 主振荡器的偏差很低(240MHz 下 ±0.01%)。实际测量中我发现设备之间的偏差要高得多,但仍低于 1%。目前我们可以安全地假定所有设备以相同速度运行。

网络栈还需要做一些调优以进一步降低延迟,但在两人对局的场景下,目前应该是够用的。

# 连接过程

- 主机启动一个 Wi-Fi 接入点(目前 SSID 未隐藏,以方便开发)。
- 客机连接到主机的接入点。
- 连接建立后,客机会从主机收到一个 `NETPLAY_PACKET_INFO`。
- 此时客机可以判断协议版本和游戏 ID 是否与自己匹配,或者放弃连接。
- 一旦主机确认所有玩家都已连接(目前只支持 1 个),它会广播一个 `NETPLAY_PACKET_READY`,其中包含玩家列表,并指示各客机对模拟器执行 zero reset。**zero reset 的意思是我们不用垃圾数据填充内存,而是使用一个已知的值,使所有玩家从完全相同的状态开始。**
- 最后,主机启动自己的模拟,向所有客机广播第一个 `NETPLAY_PACKET_SYNC_REQ`,然后进入下一节描述的流程。

# 模拟同步:NES / SMS

- `rg_netplay_sync()` 在模拟循环中读取输入(`rg_input_read_gamepad`)之后立即被调用。
- 如果该玩家是主机:
  - 广播一个 `NETPLAY_PACKET_SYNC_REQ`(`data` 字段设为自己的手柄状态)。
  - 等待从每个玩家收到 `NETPLAY_PACKET_SYNC_ACK`。
  - 最后广播一个 `NETPLAY_PACKET_SYNC_DONE`,表示模拟可以继续。
  - `rg_netplay_sync()` 返回。
- 如果该玩家是客机:
  - 等待收到 `NETPLAY_PACKET_SYNC_REQ`。
  - 广播一个 `NETPLAY_PACKET_SYNC_ACK`(`data` 字段设为自己的手柄状态)。
  - 等待收到 `NETPLAY_PACKET_SYNC_DONE`,表示模拟可以继续。
  - `rg_netplay_sync()` 返回。
- 玩家模拟一帧。

# 模拟同步:Game Boy / Game Gear

大概会与上面类似,但交换的不是 `gamepad_state_t`,而是通过 `rg_netplay_sync()` 交换串行寄存器。不过目前 Game Gear 的优先级非常低,而且从来没有人提出过这个需求。

# 状态交换

描述在联机环境下即时存档的读取/保存将如何工作。

# ROM 交换

描述联机时如何把 ROM 上传到对端的 RAM 或 SD 卡。

# 强制同步

描述某个玩家如何触发一次强制同步,使所有其他玩家镜像他当前的状态。这将是模拟失去同步时的最后手段。

---

## 译者注

### 这份文档的状态:未完成

原文最后三节(**状态交换**、**ROM 交换**、**强制同步**)**只有一句"描述……将如何工作",没有实际内容**。它们是占位小节,不是翻译遗漏。

结合原文开头的警告("very much a work in progress"、"currently untested netplay code"),可以判断:**netplay 在基线 `4ced1206` 时尚不可用**。不要按本文档去实现或调试联机功能。

### 同步模型的本质

前两节描述的是一个**锁步(lockstep)**模型:每模拟一帧之前,所有玩家必须先交换手柄状态并互相确认。

这意味着:

- **帧率由最慢的一方决定**。任何一方掉帧,所有人都会卡住
- **延迟至少是一个 RTT**。每帧都要等 ACK
- **要求所有设备的模拟完全确定性一致**。这正是 `zero reset` 存在的原因 —— 未初始化的内存是不确定性的主要来源

原文提到的"振荡器偏差低于 1%"其实与锁步模型无关(锁步不依赖时钟同步,依赖的是帧边界同步)。这段讨论更像是为另一种"按时间推进"的同步模型准备的,而那种模型最终没有采用。

### 编译开关

netplay 由 CMake 变量控制,不是 sdkconfig:

```cmake
# base.cmake
if(RG_ENABLE_NETPLAY)
    component_compile_options(-DRG_ENABLE_NETWORKING -DRG_ENABLE_NETPLAY)
elseif(RG_ENABLE_NETWORKING)
    component_compile_options(-DRG_ENABLE_NETWORKING)
endif()
```

对应的命令行开关是 `rg_tool.py --no-networking`(它把 `RG_ENABLE_NETWORKING` 设为 0)。**没有单独开启 netplay 的命令行开关** —— `retro-core/CMakeLists.txt` 里是硬编码的 `set(RG_ENABLE_NETWORKING 0)`。

### ESP32-P4 上的额外障碍

P4 **没有射频**,Wi-Fi 要通过 ESP32-C6 协处理器经 SDIO 走 ESP-Hosted 实现(见 [P4-01 板卡与差距分析](P4-01-Board-And-Gap))。所以在 P4 上启用 netplay 之前,得先解决:

1. ESP-Hosted 组件集成
2. C6 从机固件烧录
3. `rg_network.c` 是否能在 ESP-Hosted 之上正常工作

本 fork 目前所有构建都用 `--no-networking`,netplay 不在计划内。

### 相关代码位置

- `components/retro-go/libs/netplay/` —— 协议实现
- `components/retro-go/rg_network.c`(13 KB)—— Wi-Fi、HTTP 文件管理器、netplay 的公共部分
- `RG_EVENT_TYPE_NETPLAY = 0xF40000`(`rg_system.h:114`)—— netplay 事件的类型掩码

---

## 相关页面

- [项目简介(译)](Doc-README) —— Wi-Fi 文件管理器与 NTP 的说明(这两项是可用的)
- [03 运行时架构](Guide-03-RuntimeArch) —— `rg_event_t` 事件分类
- [02 构建系统](Guide-02-BuildSystem) —— `--no-networking` 的作用
