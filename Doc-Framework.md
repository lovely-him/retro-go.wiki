# 框架与支持设备

> 译自 [`components/retro-go/README.md`](https://github.com/ducalex/retro-go/blob/master/components/retro-go/README.md)
> 上游基线 commit:`4ced1206`(2026-01-19) · 翻译日期:2026-09-24
> 本文可能已过时。如有冲突,**以英文原文为准**。

---

# 描述

Retro-Go 的共享库(或者说框架)提供了一条把模拟器移植到 ODROID-GO 乃至一般 ESP32 上的简便途径。

# 支持的设备

| 名称 | 备注 |
|---|---|
| byteboi-rev1 | |
| esp32s3-devkit-c | |
| esplay-micro | |
| esplay-s3 | Broken |
| fri3d-2024 | |
| mrgc-g32 | Official |
| mrgc-gbm | |
| nullnano | |
| odroid-go | Official |
| qtpy-gamer | Broken |
| rachel-esp32 | |
| redroid-go | |
| retro-esp32 | |
| retro-ruler | |
| sdl2 | Broken |
| t-deck-plus | |

每个名称在上游原文里都链接到对应的 `targets/<名字>/docs/README.md`。

# 致谢

## Retro-Go
- Alex Duchesne (ducalex)

## Go-Play
- crashoverride / hardkernel

## cJSON
- Dave Gamble (DaveGamble)

## lodepng
- Lode Vandevenne (lvandeve)

# 许可证

GPLv2(见仓库根的 `COPYING`)

---

## 译者注

### 重要:上面这张表与仓库实际内容不同步

**不要把它当作 target 的权威列表。** 对照 `components/retro-go/targets/` 目录(基线 `4ced1206`)的实际内容:

**表里有、但目录不存在的**(2 个):`esplay-s3`、`qtpy-gamer`。两者都标注 Broken,目录已被移除但表格没更新。

**目录存在、但表里没有的**(3 个):`brutzelboy`、`crokpocket`、`vmu`。

**表里的名字与实际目录名不一致的**(2 个):

| 表中名称 | 实际目录名 |
|---|---|
| `esp32s3-devkit-c` | `esp32-s3-devkit` |
| `retro-ruler` | `retro-ruler-V1` |

这两个不一致会导致照抄表里的名字执行 `--target=` 时失败。`rg_tool.py` 的合法取值来自 glob 扫描目录:

```python
TARGETS = []
for t in glob.glob("components/retro-go/targets/*/config.h"):
    TARGETS.append(os.path.basename(os.path.dirname(t)))
```

### 权威的 target 列表

**任何时候都应该用这条命令获取实时列表**,而不是查文档:

```bash
python rg_tool.py --help | grep -A2 -- --target
```

基线 `4ced1206` 时共 **17 个** target 目录:

```
brutzelboy      byteboi-rev1    crokpocket      esp32-s3-devkit
esplay-micro    fri3d-2024      mrgc-g32        mrgc-gbm
nullnano        odroid-go       rachel-esp32    redroid-go
retro-esp32     retro-ruler-V1  sdl2            t-deck-plus
vmu
```

加上本 fork 新增的 `esp32-p4-wifi6-devkit`,共 18 个。

### 关于 "Official" 与 CI 覆盖

表中标注 `Official` 的 `odroid-go` 和 `mrgc-g32`,正是 `Dockerfile` 里 CI 构建的那两个:

```dockerfile
RUN . /opt/esp/idf/export.sh && \
	python rg_tool.py --target=odroid-go release && \
	python rg_tool.py --target=mrgc-g32 release
```

**其余 15 个 target 没有 CI 覆盖**,可能是坏的。选移植参考模板时要注意这点,详见 [04 HAL 与 target 机制](Guide-04-HAL-And-Targets) 的可参考度评级表。

### 关于致谢里未列出的部分

原文致谢只列了 Retro-Go、Go-Play、cJSON、lodepng 四项,**没有列 10 个模拟器核心**(nofrendo、gnuboy、snes9x、smsplus、handy、pce-go、gw-emulator、gwenesis、prboom、fmsx),也没列 miniz。

各核心的来源与作者记录在它们自己目录下的 `CREDITS` 文件里。完整清单见 [07 模拟器核心](Guide-07-EmulatorCores)。

### 关于 "GPLv2" 的说明

原文只写了 `GPLv2` 并链接到 `COPYING`。需要补充的是:**各模拟器核心另有自己的许可证**,并非全部 GPLv2。例如 handy 的 `license.txt` 只有 908 字节(zlib 风格宽松许可),而 `fmsx/` 目录下**没有任何许可文件**(上游 fMSX 是"免费但非商业"许可)。

有商用意图的话必须逐个核对,详见 [许可声明](License) 与 [07 模拟器核心](Guide-07-EmulatorCores)。

---

## 相关页面

- [04 HAL 与 target 机制](Guide-04-HAL-And-Targets) —— target 三件套怎么写
- [移植指南(译)](Doc-PORTING) —— 添加新 target 的官方步骤
- [07 模拟器核心](Guide-07-EmulatorCores) —— 10 个核心的来源与许可
