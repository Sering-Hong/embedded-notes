---
tags:
  - Linux
  - ARM
  - 裸机开发
  - i.MX6ULL
  - 启动流程
  - BootROM
status: 已完成
---

# i.MX6ULL 启动方式详解

## 实验目标

理解 i.MX6ULL 的启动方式选择机制、SD 卡中 bin 文件的头部结构，以及 BootROM 的完整启动流程。

---

## 一、硬件启动方式选择

### 1. 启动模式选择（USB / 内部 BOOT）

i.MX6ULL 通过两个专用引脚 **BOOT_MODE0** 和 **BOOT_MODE1**（两个 IO）来决定启动模式：

| BOOT_MODE1 | BOOT_MODE0 | 启动模式 | 典型场景 |
|:----------:|:----------:|----------|----------|
| 0 | 0 | Boot From Fuses | 从熔丝烧录的设备启动（正常运行） |
| 0 | 1 | Serial Downloader | **USB 烧写模式**，下载固件到外部存储 |
| 1 | 0 | Internal Boot | 从内部 BOOT 启动（由 BOOT_CFG 决定设备） |
| 1 | 1 | 保留 | — |

> 💡 **典型烧写流程**：先设为 USB 模式（MODE1=0, MODE0=1），通过 USB 下载固件到 SD/eMMC/NAND；烧写完成后改为内部 BOOT 模式（MODE1=1, MODE0=0），系统从指定外设启动。

---

### 2. 启动设备选择（BOOT_CFG）

前提是 BOOT_MODE 设置为**内部 BOOT 模式**（MODE1=1, MODE0=0），此时由 **BOOT_CFG** 引脚决定从哪个存储设备启动。

**支持的启动设备：**

| 存储设备 | 说明 | 使用场景 |
|----------|------|----------|
| NOR Flash | 代码直接执行（XIP） | 体积小、启动快 |
| NAND Flash | 读取代码到 RAM 运行 | 成本低、容量大 |
| QSPI Flash | 读取代码到 RAM 运行 | 速度快、引脚少 |
| **SD / eMMC** | 读取代码到 RAM 运行 | **最常用** |
| OneNAND | 类似 NAND | — |
| EEPROM | 小容量存储 | 存配置数据 |

**BOOT_CFG 的引脚来源：**

BOOT_CFG 由 **LCD_DATA0 ~ LCD_DATA23** 共 24 根数据线配置，分为三组：

| 寄存器 | 位宽 | 说明 |
|--------|------|------|
| BOOT_CFG4 | 8 位 | 高位配置 |
| BOOT_CFG2 | 8 位 | 选择具体设备接口（如 SD 卡用哪个接口） |
| BOOT_CFG1 | 8 位 | 设备类型选择（NAND/NOR/SD 等） |

> ⚠️ **ALPHA 开发板硬件设置**：LCD_DATA0~23 大部分通过 **47K 电阻下拉接地**，即 BOOT_CFG 默认值基本全为 0。其中 BOOT_CFG2[3] 用于选择 SD 卡启动接口，BOOT_CFG1 的 bit3~7 可通过电阻跳线修改。

---

## 二、启动头文件结构

### 1. Boot ROM 做了什么？

芯片上电后，**Boot ROM**（芯片出厂固化的代码）自动执行，完成以下工作：

1. **设置内核时钟**为 **396 MHz**
2. **使能 MMU 和 Cache**（L1 Cache、L2 Cache、MMU），目的是**加速启动**
3. 根据 BOOT_CFG 设置，从指定外置存储中**读取 Image 并处理**

> 💡 Boot ROM 本身运行在片内 ROM 中，不需要 DDR，所以即使 DDR 还没初始化也能启动。

---

### 2. SD 卡中的文件布局

SD 卡中的 `load.imx` 文件结构如下（单位：字节）：

```
SD 卡地址偏移     内容
0x000 ~ 0x3FF    1KB 空白区域（预留，不存储数据）
0x400 ~ 0x41F    IVT（Image Vector Table）       32B
0x420 ~ 0x42F    Boot Data                       16B
0x430 ~ 0xBFF    DCD（Device Configuration Data）  最大 1768B
0xC00 ~ ...      用户的 bin 代码
```

**关键偏移量：**

| 偏移             | 大小     | 说明              |
| -------------- | ------ | --------------- |
| `0x000` (0)    | 1024B  | 空白预留区           |
| `0x400` (1024) | 32B    | IVT 头部          |
| `0x420` (1056) | 16B    | Boot Data       |
| `0x430` (1072) | ≤1768B | DCD 数据          |
| `0xC00` (3072) | —      | **用户 bin 代码起始** |

> 💡 **头部总大小 = 1KB 空白 + 3KB 信息 = 4KB（4096 字节）**，所以 bin 代码在 SD 卡中的起始地址为 `0xC00`（实际是 3KB 信息区结束处）。加上前面 1KB 空白，SD 卡中 bin 文件的绝对偏移为 **4096**。

---

### 3. IVT（Image Vector Table）

IVT 大小为 **32 字节**（8 条 4 字节记录），是启动头的核心索引表：

| 字段 | 大小 | 内容 |
|------|------|------|
| Header | 4B | 魔数 `0xD1`（标识 i.MX 映像） |
| Entry | 4B | 用户代码入口地址（bin 的起始地址） |
| DCDCD Point | 4B | DCD 数据地址 |
| Boot Data | 4B | Boot Data 结构地址 |
| IVT | 4B | IVT 自身地址 |
| Reserved | 12B | 保留，填 0 |

> 💡 IVT 告诉 Boot ROM 三件事：程序从哪执行（Entry）、DDR 怎么初始化（DCD）、启动参数在哪（Boot Data）。

---

### 4. DCD（Device Configuration Data）

DCD 数据用于**配置 i.MX6ULL 内部寄存器**，核心作用是在不依赖 DDR 的情况下完成 DDR 初始化。

**DCD 执行的关键操作：**

| 步骤 | 操作 | 目的 |
|------|------|------|
| 1 | CCRG0~CCGR6 全部写为 `0xFFFFFFFF` | 打开**所有外设时钟** |
| 2 | 设置 DDR 控制器寄存器 | 初始化 **DDR 内存** |

DCD 数据中包含的命令类型：

| 命令             | 说明              |
| -------------- | --------------- |
| **Write Data** | 往指定地址写入配置值（最常用） |
| **Check Data** | 检查某个地址的值是否符合预期  |
| **NOP**        | 空操作，用于时序延迟      |
| **Unlock**     | 解锁目标寄存器的写保护     |

> 💡 DCD 数据很多是从 NXP 官方 `u-boot.imx` 文件中提取并修改而来的，无需手动编写。

---

## 三、完整启动流程

### BootROM 启动流程图

```
上电
  ↓
Boot ROM 运行（片内固化代码）
  ↓ 读取 BOOT_MODE 引脚
  ├── USB 模式 → 进入串口下载，等待烧写
  └── 内部 BOOT 模式
        ↓ 读取 BOOT_CFG 引脚，确定启动设备
        ↓ 从 SD 卡 0x400 地址读取 IVT 头部
        ↓ 执行 DCD 脚本（打开时钟 + 初始化 DDR）
        ↓ 将 SD 卡中 bin 代码拷贝到 DDR 内存
        ↓ CPU 跳转到 DDR，执行用户程序
```

### 步骤拆解

| 步骤 | 执行者 | 操作 | 说明 |
|:----:|--------|------|------|
| ① | 硬件 | **上电** | 电源稳定后复位 CPU |
| ② | Boot ROM | **读取 IVT 头部** | 从 SD 卡 1KB 偏移处读取，知道程序要放哪 |
| ③ | Boot ROM | **执行 DCD 脚本** | 打开所有时钟，配置 DDR 控制器，点亮 DDR |
| ④ | Boot ROM | **拷贝 bin 到 DDR** | 从 SD 卡读取用户代码到 DDR 内存指定地址 |
| ⑤ | CPU | **跳转执行** | PC 跳转到 DDR 中的用户代码入口，开始运行 |

> [!note] 核心要点
> - Boot ROM 解决了"DDR 还没初始化，代码往哪跑"的问题 → **先用 DCD 初始化 DDR，再把代码拷贝进去**
> - 整个启动过程**不需要 CPU 干预**，硬件自动完成，CPU 只需在最后一步接管
> - bin 文件前面的头部（IVT + Boot Data + DCD）是启动的关键，没有头部就无法启动

---

## 总结

**一句话概括：i.MX6ULL 的启动本质是 Boot ROM 读取 SD 卡中的头部信息 → 初始化 DDR → 拷贝代码到 DDR → CPU 跳转执行。**

```
上电 → Boot ROM 运行
  ↓ 读取 BOOT_CFG 确定启动设备
读取 SD 卡 1KB 偏移处的 IVT 头部
  ↓
执行 DCD：打开所有时钟 + 初始化 DDR
  ↓
将 bin 代码拷贝到 DDR 内存
  ↓
CPU 跳转到 DDR 运行用户程序
```

> [!note] 启动头速查
> | 结构 | 偏移 | 大小 | 作用 |
> |------|------|------|------|
> | 空白区 | `0x000` | 1024B | 预留，不存储数据 |
> | IVT | `0x400` | 32B | 入口地址、DCD/Boot Data 地址索引 |
> | Boot Data | `0x420` | 16B | 启动参数（镜像大小、加载地址等） |
> | DCD | `0x430` | ≤1768B | DDR 初始化配置脚本 |
> | 用户 bin | `0xC00` | — | 实际程序代码 |
