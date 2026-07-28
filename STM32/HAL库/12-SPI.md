---
tags: [STM32, HAL库, SPI, 通信协议, W25QXX]
status: active
---

# SPI 通信协议（HAL 库）

---

## 零、CubeMX 配置步骤

> 📌 以下步骤是使用 HAL 库开发 STM32 时的标准配置流程，每个外设章节都应包含此内容。

### Step 1：SYS → 调试接口配置

1. 左侧点击 **SYS**
2. **Debug** 下拉框选择 **Serial Wire**（SWD 接口）

> ⚠️ **必须最先配置此项**，否则烧录几次后芯片会被锁死（SWD 引脚被占用）。

### Step 2：Connectivity → 启用 SPI 外设

1. 左侧点击 **Connectivity** → **SPI1**（或 SPI2）
2. **Mode** 选择 **Full-Duplex Master**（全双工主机模式）

![[Pasted image 20260718200512.png]]

**SPI 模式说明**：

| 模式 | 说明 |
|------|------|
| **Full-Duplex Master** | 全双工，主机收发同时进行（最常用） |
| Half-Duplex Master | 半双工，双向但不同时 |
| Transmit-Only Master | 只发送，主机不接收数据 |
| Receive-Only Master | 只接收，主机不发送数据 |

3. 右侧引脚图上，对应的 SCK / MISO / MOSI 引脚会**自动分配并高亮**

**Parameter Settings** 参数如下：

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| Frame Size | **8-bit** | 常用数据帧长度 |
| Prescaler | 根据需要选择 | 分频系数，决定波特率 |
| CPOL | **Low** 或 **High** | 时钟极性，见「五、时钟模式」 |
| CPHA | **1 Edge** 或 **2 Edge** | 时钟相位，见「五、时钟模式」 |
| Baud Rate Prescaler | **2/4/8/.../256** | SPI 时钟 = APB时钟 / Prescaler |
| MSB First | **Enabled** | 高位先行（大多数从机默认） |
| NSS | **Software** | 片选由软件控制（最常用） |
| TI Mode | **Disabled** | 使用标准 SPI 协议 |
| CRC Calculation | **Disabled** | 一般不需要 CRC 校验 |

> 💡 SPI1 默认引脚：**PA5 = SCK, PA6 = MISO, PA7 = MOSI**
> SPI2 默认引脚：**PB13 = SCK, PB14 = MISO, PB15 = MOSI**

![[Pasted image 20260718202122.png]]

### Step 3：GPIO → 片选引脚配置（软件 NSS）

由于多数项目使用**软件片选**，需要手动配置一个 GPIO 作为 NSS（CS）：

1. 在 **Pinout View** 中点击一个空闲 GPIO（如 **PA4**），选择 **GPIO_Output**
2. 点击该引脚，在 **GPIO Settings** 中设置：

| 参数 | 设置值 | 说明 |
|------|--------|------|
| GPIO Output Level | **High** | 默认拉高（不选中从机） |
| GPIO Mode | **Output Push-Pull** | 推挽输出 |
| GPIO Pull-up/Pull-down | **No Pull** | 无需上下拉 |
| Maximum Output Speed | **High** | 片选信号需要快速切换 |
| User Label | `SPI_CS` | 方便代码中使用 |

> ⚠️ **NSS 信号低电平有效**：主机将 NSS 拉低才能选中从机，拉高则取消选中。多个从机需要**各自独立的 NSS 线**。

### Step 4：Project Manager → 工程输出

1. **Toolchain/IDE** 选择 **MDK-ARM**（Keil）
2. ✅ 勾选 **Generate peripheral initialization as a pair of .c/.h files**
3. ✅ 勾选 **Keep User Code when re-generating**
4. 点击 **GENERATE CODE** 生成工程

### Step 5：Keil 中打开工程并编译

1. 打开工程目录下 `MDK-ARM/xxx.uvprojx` 文件
2. **Build**（F7）编译一次确认无错误
3. 在生成的 `spi.c` 中可以看到 `MX_SPI1_Init()` 函数，`main.c` 的 `main()` 中已被调用

---

## 一、SPI 基础概念

SPI（Serial Peripheral Interface，串行外设接口）是由 Motorola 公司开发的一种**同步、全双工**的数据总线协议，采用**主从架构**。

### 1.1 四条信号线

| 信号线 | 全称 | 功能 | 方向 |
|--------|------|------|------|
| **MOSI** | Master Out Slave In | 主机发送，从机接收 | 主机→从机 |
| **MISO** | Master In Slave Out | 主机接收，从机发送 | 从机→主机 |
| **SCK** | Serial Clock | 时钟线，由主机产生 | 主机→从机 |
| **NSS** | Not Slave Select | 从机选择，低电平有效 | 主机→从机 |

![[Pasted image 20260718165031.png]]

### 1.2 核心特点

- **同步通信**：有专门的时钟线（SCK），收发双方步调一致
- **全双工**：MOSI 和 MISO 独立，**同时收发**数据
- **一主多从**：每个从机需要**独立的 NSS 线**（不像 I2C 靠地址寻址）
- **高速**：波特率可达**几十 Mbps**，远超 I2C 和 UART
- **硬件简单**：协议本身无应答机制，实现非常轻量

### 1.3 与 I2C 的关键区别

| 特性 | SPI | I2C |
|------|-----|-----|
| 线数 | **4根**（SCK+MOSI+MISO+NSS） | 2根（SCL+SDA） |
| 双工 | **全双工** | 半双工 |
| 多从机方式 | 每个从机一根 NSS 线 | 靠地址寻址，共享总线 |
| 速率 | 几 Mbps ~ 几十 Mbps | 100K / 400K |
| 有无应答 | ❌ 无（不保证接收方收到） | ✅ 有 ACK/NAK |

---

## 二、硬件电路设计

![[Pasted image 20260718164925.png]]

### 2.1 主从连接方式

- **SCK、MOSI、MISO 三条线**：所有从机**并联**接在一起
- **NSS 线**：每个从机**独立接一根**，主机通过拉低对应的 NSS 来选中目标从机

```
        主机
        ┌──────────┐
MOSI ───┤          ├───┬───┬─── MOSI（所有从机共用）
MISO ───┤          ├───┼───┼─── MISO（所有从机共用）
SCK  ───┤          ├───┼───┼─── SCK （所有从机共用）
NSS1 ───┤          │   │   │
NSS2 ───┤          │   │   │
NSS3 ───┤          │   │   │
        └──────────┘   │   │
                       │   │
                    从机1  从机2  从机3
                    (NSS)  (NSS)  (NSS)
```

> ⚠️ SPI **没有寻址机制**，完全靠 NSS 线区分从机。从机数量越多，主机需要的 GPIO 引脚越多。

### 2.2 W25QXX Flash 接线示例

![[Pasted image 20260718200404.png]]

以常见的 W25QXX SPI Flash 为例，接线对应关系：

| MCU 引脚 | Flash 引脚 | 功能 |
|----------|-----------|------|
| MOSI | DI（Data Input） | 主机输出从机输入 |
| MISO | DO（Data Output） | 主机输入从机输出 |
| SCK | CLK（Serial Clock） | 串行时钟 |
| NSS（GPIO） | CS（Chip Select） | 从机选择（低电平有效） |
| 3.3V | VCC | 电源 |
| GND | GND | 接地 |

### 2.3 时序图概览

![[Pasted image 20260718165653.png]]

主机选中从机 1（NSS1 拉低）后，**MOSI 和 MISO 同时传输**——主机发出 `100`（1字节），同时从机返回 `?`（1字节）。这就是全双工的含义。

---

## 三、SPI 通信流程

![[Pasted image 20260718170016.png]]

### 3.1 完整通信步骤

```
1. 主机将目标从机的 NSS 拉低        ← 选中从机
2. 主机通过 SCK 产生时钟脉冲         ← 同步时序
3. 主机在 MOSI 上发送数据            ← 同时...
4. 从机在 MISO 上返回数据            ← ...同时收发
5. 主机将 NSS 拉高                  ← 取消选中从机
```

### 3.2 为什么需要片选（NSS）？

- SPI 协议**没有应答机制**（不像 I2C 的 ACK/NAK），主机不知道从机是否收到
- 没有地址寻址能力，**必须靠硬件线**来选择通信对象
- NSS 拉低期间，从机才响应 SCK 时钟并驱动 MISO；NSS 拉高时从机**释放 MISO 线**

---

## 四、SPI 五参数详解

SPI 通信双方必须约定以下**五个参数**，否则无法正确解析数据：

![[Pasted image 20260718165546.png]]

### 4.1 波特率

![[Pasted image 20260718165616.png]]

**波特率 = 每秒钟传输高低电压的数量（bit/s）**

SPI 总线**没有规定波特率的范围**，一般取**几兆到几十兆 bps**，远高于 I2C 和 UART。

#### 波特率选取原则

![[Pasted image 20260718165845.png]]

| 原则 | 说明 |
|------|------|
| 选择允许的最大值 | 提高效率 |
| 考虑设备所能承受的极限 | 例：某模块 ≤ **80Mbps** |
| 考虑电路板所能承受的极限 | 布线质量限制，例：≤ **10Mbps** |
| **取两者中较小值** | 最终波特率 = **10Mbps** |

> 💡 在 STM32 中，SPI 波特率 = **APBx 时钟 / Prescaler**。例如 APB2 = 72MHz，Prescaler = 8 → SPI 时钟 = **9MHz**。

### 4.2 比特位传输顺序（MSB First / LSB First）

![[Pasted image 20260718165928.png]]

以数据 `0xb51f` 为例：

| 模式 | 说明 | 传输顺序 |
|------|------|---------|
| **MSB First** | 高位先行（默认） | 先发 `0xb5`，再发 `0x1f` |
| **LSB First** | 低位先行 | 先发 `0x1f`，再发 `0xb5` |

大多数 SPI 从机默认 **MSB First**，除非器件手册特别说明。

### 4.3 数据位长度（8-bit / 16-bit）

| 长度 | 说明 |
|------|------|
| **8-bit** | 最常用，每组 1 字节 |
| **16-bit** | 每组 1 个 16 位整数，适用于 16-bit ADC/DAC 等 |

> 💡 大多数场景使用 **8-bit**，特殊外设（如某些 LCD 驱动器）会使用 16-bit。

### 4.4 时钟的极性（CPOL）

![[Pasted image 20260718170050.png]]

时钟极性决定了 **SCK 空闲状态的电平**：

| CPOL | 空闲时 SCK 电平 | 第1边沿 | 第2边沿 |
|:---:|:---:|:---:|:---:|
| **0**（低） | **低电平** | 上升沿 ↑ | 下降沿 ↓ |
| **1**（高） | **高电平** | 下降沿 ↓ | 上升沿 ↑ |

> ⚠️ 极性只决定**空闲电平**，不影响数据采样时刻——数据采样由**相位（CPHA）**决定。

### 4.5 时钟的相位（CPHA）

时钟相位决定了**在第几个边沿采样数据**：

|      CPHA       |  采样时刻   | 说明                         |
| :-------------: | :-----: | -------------------------- |
| **0**（1st Edge） | 第 1 个边沿 | 上升沿（CPOL=0）或下降沿（CPOL=1）时采样 |
| **1**（2nd Edge） | 第 2 个边沿 | 下降沿（CPOL=0）或上升沿（CPOL=1）时采样 |

---

## 五、四种 SPI 时钟模式

将 CPOL 和 CPHA 组合，得到四种标准 SPI 模式：

| 模式 | CPOL | CPHA | 空闲电平 | 采样边沿 |
|:---:|:---:|:---:|:---:|:---:|
| **Mode 0** | 0 | 0 | 低 | 第 1 边沿（上升沿） |
| **Mode 1** | 0 | 1 | 低 | 第 2 边沿（下降沿） |
| **Mode 2** | 1 | 0 | 高 | 第 1 边沿（下降沿） |
| **Mode 3** | 1 | 1 | 高 | 第 2 边沿（上升沿） |

> 💡 **Mode 0 和 Mode 3 最常用**，多数 SPI 从机默认支持其中之一。具体使用哪种，以**从机器件手册**为准。

---

## 六、SPI 协议变体

SPI 协议除了标准的 Motorola SPI 外，还有多种变体：

| 变体 | 数据线 | 帧同步 | 特点 |
|------|--------|:---:|------|
| **Motorola** | MOSI, MISO | 无 | 标准 SPI 总线（最常用） |
| **TI** | MOSI, MISO | 有 | 带帧同步信号 |
| **Microwire** | SI, SO | 无 | 简化的 SPI 总线 |
| **Dual SPI** | I/O0, I/O1 | 无 | 2 倍带宽，高速传输 |
| **Quad SPI** | I/O0~I/O3 | 无 | 4 倍带宽，超高速传输 |

> 💡 CubeMX 中 **Frame Format** 参数可选择 SPI 变体类型，日常开发默认使用 **Motorola** 即可。

![[Pasted image 20260718203120.png]]

---

## 七、STM32 HAL 库 SPI 操作

### 7.1 CubeMX 配置回顾

> 详细配置步骤见笔记开头「**零、CubeMX 配置步骤**」。

![[Pasted image 20260718203151.png]]

### 7.2 HAL 库核心 API 函数

#### （1）阻塞式收发（轮询）

![[Pasted image 20260718203249.png]]

**① HAL_SPI_Transmit — 发送数据**

```c
HAL_StatusTypeDef HAL_SPI_Transmit(
    SPI_HandleTypeDef *hspi,     // SPI 句柄指针（如 &hspi1）
    uint8_t *pData,              // 要发送的数据
    uint16_t Size,               // 发送数据的数量，以字节为单位
    uint32_t Timeout             // 超时时间，单位 ms（HAL_MAX_DELAY 表示无限等待）
);
```

![[Pasted image 20260718203412.png]]

**② HAL_SPI_Receive — 接收数据**

```c
HAL_StatusTypeDef HAL_SPI_Receive(
    SPI_HandleTypeDef *hspi,     // SPI 句柄指针
    uint8_t *pData,              // 接收缓冲区
    uint16_t Size,               // 要接收数据的数量，以字节为单位
    uint32_t Timeout             // 超时时间，单位 ms
);
```

![[Pasted image 20260718204046.png]]

**③ HAL_SPI_TransmitReceive — 发送同时接收（全双工）**

```c
HAL_StatusTypeDef HAL_SPI_TransmitReceive(
    SPI_HandleTypeDef *hspi,     // SPI 句柄指针
    uint8_t *pTxData,            // 要发送的数据
    uint8_t *pRxData,            // 接收数据缓冲区
    uint16_t Size,               // 发送数据的数量 = 接收数据的数量，以字节为单位
    uint32_t Timeout             // 超时时间，单位 ms
);
```

![[Pasted image 20260718204127.png]]

#### （2）中断式收发（非阻塞）

```c
HAL_SPI_TransmitReceive_IT(...);  // 中断模式收发
HAL_SPI_Transmit_IT(...);         // 中断模式发送
HAL_SPI_Receive_IT(...);          // 中断模式接收
```

#### （3）DMA 传输（高速大批量）

```c
HAL_SPI_TransmitReceive_DMA(...); // DMA 模式收发
HAL_SPI_Transmit_DMA(...);        // DMA 模式发送
HAL_SPI_Receive_DMA(...);         // DMA 模式接收
```

### 7.3 收发方式对比

| 方式 | 函数后缀 | CPU 参与 | 适用场景 | 缺点 |
|------|---------|:---:|---------|------|
| 阻塞 | 无 | ✅ 全程等待 | 简单调试、短数据 | 阻塞主循环 |
| 中断 | `_IT` | ⚡ 中断触发时 | 中小数据量、不定长接收 | 频繁中断有开销 |
| DMA | `_DMA` | 🚀 仅配置时 | 大数据量、高速传输 | 配置较复杂 |

### 7.4 实战示例：从从机接收数据

![[Pasted image 20260718204257.png]]

从从机 1 接收 2 个字节的数据：

```c
uint8_t dataRcvd[] = {0xff, 0xff};                          // 接收缓冲区

HAL_GPIO_WritePin(_, GPIO_PIN_RESET);                       // 选中从机1（CS 拉低）
HAL_SPI_Receive(&hspi1,                                     // SPI 句柄的指针
                dataRcvd,                                    // 接收缓冲区的指针
                2,                                           // 要接收数据的数量（字节）
                HAL_MAX_DELAY);                              // 超时时间
HAL_GPIO_WritePin(_, GPIO_PIN_SET);                         // 取消选中（CS 拉高）
```

### 7.5 实战示例：全双工收发

![[Pasted image 20260718204351.png]]

发送 `(0x5a, 0x33)` 的同时接收 2 个字节：

```c
uint8_t txData[] = {0x5a, 0x33};                            // 要发送的数据
uint8_t rxData[2];                                          // 接收缓冲区

HAL_GPIO_WritePin(_, GPIO_PIN_RESET);                       // 选中从机1
HAL_SPI_TransmitReceive(&hspi1,                             // SPI 句柄的指针
                         txData,                             // 要发送的数据
                         rxData,                             // 接收数据缓冲区
                         2,                                  // 数量
                         HAL_MAX_DELAY);                     // 超时时间
HAL_GPIO_WritePin(_, GPIO_PIN_SET);                         // 取消选中
```

> ⚠️ **关键**：每次通信必须**手动控制 CS**——传输前拉低，传输后拉高。漏拉高会导致从机一直占用 MISO 线。

### 7.6 常用 SPI 设备速查

| 设备 | 典型 SPI 模式 | 用途 |
|------|:---:|------|
| W25Q64 Flash | Mode 0 / Mode 3 | SPI Flash 存储 |
| ST7735 LCD | Mode 0 | TFT 彩色显示屏 |
| ADXL345 | Mode 3 | 加速度传感器 |
| NRF24L01 | Mode 0 / Mode 1 | 2.4G 无线模块 |
| SD Card（SPI 模式）| Mode 0 | SD 卡数据读写 |
| MAX6675 | Mode 1 | 热电偶温度传感器 |

---

## 八、W25QXX Flash 存储器

### 8.1 Flash 数据结构

W25QXX 系列 Flash 存储器的数据组织结构：

| 层级 | 容量 | 说明 |
|------|------|------|
| **Block（块）** | 64KB | 大块擦除单位 |
| **Sector（扇区）** | **4KB** | ⚠️ **擦除的最小单元** |
| **Page（页）** | **256 Byte** | ⚠️ **写入的最小单元** |

### 8.2 Flash 数据写入流程

> ⚠️ Flash 的核心限制：**只能将 1 写为 0，不能将 0 写为 1**。因此写入前必须先擦除（全部置 1），且擦除只能按扇区（4KB）或块（64KB）进行。

```
写使能 → 扇区擦除 → 延迟 100ms → 写使能 → 页编程 → 延迟 10ms
```

**要点总结**：

| 操作 | 最小单位 | 典型耗时 |
|------|---------|---------|
| 擦除 | 扇区（4KB） | ~100ms |
| 写入 | 页（256 Byte） | ~10ms |
| 读取 | 任意字节 | 极快 |

---

## 九、常见问题与调试技巧

### 9.1 通信失败排查清单

| 检查项 | 说明 |
|--------|------|
| ✅ SPI 模式是否匹配 | CPOL / CPHA 必须与从机手册一致，否则数据错位 |
| ✅ 波特率是否过高 | 超过从机或 PCB 承受极限会导致信号质量差 |
| ✅ CS 片选是否正确 | 是否每次通信前后正确拉低/拉高？ |
| ✅ 时钟极性/相位 | Mode 0 和 Mode 3 最常用，可优先尝试 |
| ✅ MSB/LSB 顺序 | 是否与从机默认一致？ |
| ✅ 电源与接线 | VCC/GND 是否正确？MOSI/MISO 是否接反？ |

### 9.2 调试建议

1. **先用 Mode 0 尝试**——大多数从机默认支持
2. **用逻辑分析仪抓波形**——SPI 无应答，无法通过返回值判断，必须看波形
3. **降低波特率排查**——先用 Prescaler=128 降速验证，再逐步提高
4. **检查 CS 时序**——很多 SPI 问题出在 CS 拉高/拉低的时机不对

---

## 十、I2C vs SPI vs UART 对比

| 特性 | I2C | SPI | UART |
|------|-----|-----|------|
| 线数 | **2根**（SCL+SDA） | 4根（SCK+MOSI+MISO+CS） | 2根（TX+RX） |
| 速度 | 100K~1M | 可达几十MHz | 通常 ≤115200bps |
| 半/全双工 | 半双工 | **全双工** | 全双工 |
| 多设备 | ✅ 自带寻址 | 需要额外CS线 | 仅一对一 |
| 复杂度 | 中等 | 简单 | 简单 |
| 典型场景 | 传感器、EEPROM | Flash、LCD屏 | GPS、蓝牙模块 |

> **选型建议**：引脚紧张、设备少、速度要求不高 → I2C；速度要求高 → SPI；简单点对点通信 → UART。

---

> **相关笔记**：[[raw/STM32/HAL库/11-I2C|11-I2C]] · [[raw/STM32/HAL库/10-UART串口|10-UART串口]]
