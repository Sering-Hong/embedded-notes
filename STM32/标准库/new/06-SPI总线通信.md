---
tags:
  - STM32
  - 标准库
  - SPI
  - 总线通信
status: 已完成
---

# 06 - SPI总线通信

## SPI简介

### 什么是SPI

SPI（Serial Peripheral Interface）是由Motorola公司开发的一种通用数据总线，用于连接微控制器和外围设备。

**主要特点**：
- 四根通信线：SCK（串行时钟）、MOSI（主机输出从机输入）、MISO（主机输入从机输出）、SS（从机选择）
- 同步、全双工
- 支持总线挂载多设备（仅一主多从）

### SPI vs I2C

| 特性 | SPI | I2C |
|------|-----|-----|
| 通信线 | 4根 | 2根 |
| 速度 | 快（无严格限制） | 慢（100K/400KHz） |
| 双工方式 | 全双工 | 半双工 |
| 多设备 | 需要多根SS线 | 地址区分 |
| 硬件开销 | 大 | 小 |

---

## 硬件电路

### 典型电路

```
主机：
- SCK → 所有从机SCK
- MOSI → 所有从机MOSI
- MISO ← 所有从机MISO
- SS1 → 从机1的SS
- SS2 → 从机2的SS
- ...

从机：
- SCK ← 主机SCK
- MOSI ← 主机MOSI
- MISO → 主机MISO
- SS ← 主机对应SS
```

### 引脚配置

- 输出引脚：推挽输出
- 输入引脚：浮空或上拉输入

**注意**：SPI规定从机未被选中时的MISO引脚必须为高阻态

---

## 移位示意图

### 核心移位模型

```
主机移位寄存器 ←→ 从机移位寄存器
       ↓                    ↓
    MOSI引脚              MISO引脚
```

**工作原理**：
1. 移位寄存器随着SCK频率触发移位
2. 箭头方向移出的一位放到引脚上
3. 在SCK频率触发的间隔，主机和从机都进行数据采集
4. 多次后完成一个字节的数据交换

### 数据交换过程

```
时钟周期：1  2  3  4  5  6  7  8
主机发送：D7 D6 D5 D4 D3 D2 D1 D0
从机发送：D7 D6 D5 D4 D3 D2 D1 D0
```

**注意**：只收或只发的情况下，只需要忽略掉发送或者接收信号即可

---

## SPI时序基本单元

### 起始和终止条件

**起始条件**：SS从高电平切换到低电平
**终止条件**：SS从低电平切换到高电平

### 四种工作模式

SPI有两个可以配置的位：
- **CPOL（时钟极性）**：空闲状态时SCK的电平
- **CPHA（时钟相位）**：数据采样的边沿

| 模式 | CPOL | CPHA | 说明 |
|------|------|------|------|
| 模式0 | 0 | 0 | 空闲低电平，第一个边沿移入数据 |
| 模式1 | 0 | 1 | 空闲低电平，第一个边沿移出数据（常用） |
| 模式2 | 1 | 0 | 空闲高电平，第一个边沿移入数据 |
| 模式3 | 1 | 1 | 空闲高电平，第一个边沿移出数据 |

### 模式0时序

```
空闲状态：SCK=0，MISO=高阻态
起始条件：SS=0
数据传输：
  - 第一个边沿：移入数据
  - 第二个边沿：移出数据
终止条件：SS=1
```

---

## SPI时序

### 发送指令

在SPI中通常采用指令码加读写数据的模型（指令码+数据）。

**示例**：向W25Q64发送写使能指令
```
SS=0
发送指令：0x06（写使能）
SS=1
```

### 指定地址写

**过程**：
1. SS=0
2. 发送写指令（0x02）
3. 发送地址（24位，高位在前）
4. 发送数据
5. SS=1

### 指定地址读

**过程**：
1. SS=0
2. 发送读指令（0x03）
3. 发送地址（24位，高位在前）
4. 发送0xFF（提供时钟，接收数据）
5. 接收数据
6. SS=1

**注意**：如果主机继续发送数据，从机地址指针自动+1，可以实现多个地址接收

---

## W25Q64 Flash存储器

### 简介

W25Qxx系列是一种低成本、小型化、使用简单的非易失性存储器，常应用于数据存储、字库存储、固件程序存储等场景。

**主要特性**：
- 存储介质：Nor Flash
- 时钟频率：80MHz / 160MHz (Dual SPI) / 320MHz (Quad SPI)
- 存储容量：24位地址，最大16M

### W25Q64容量

- 64Mbit / 8MByte
- 地址范围：0x000000 ~ 0x7FFFFF

### 存储器结构

```
存储器（8MB）
  ↓
Block（128块，每块64KB）
  ↓
Sector（16扇区/块，每扇区4KB）
  ↓
Page（16页/扇区，每页256B）
```

### Flash操作注意事项

**写入操作**：
1. 写入操作前，必须先进行写使能
2. 每个数据位只能由1改写为0，不能由0改写为1
3. 写入数据前必须先擦除，擦除后所有数据位变为1
4. 擦除必须按最小擦除单元进行
5. 连续写入多字节时，最多写入一页的数据
6. 写入操作结束后，芯片进入忙状态

**读取操作**：
1. 直接调用读取时序，无需使能
2. 无需额外操作，没有页的限制
3. 读取操作结束后不会进入忙状态

---

## 硬件SPI配置

### STM32F103C8T6 SPI资源

- SPI1（APB2总线，72MHz）
- SPI2（APB1总线，36MHz）

### SPI配置步骤

1. 开启SPI和GPIO时钟
2. 配置GPIO为复用功能
3. 配置SPI_InitTypeDef结构体
4. 使能SPI

### 关键配置代码

```c
// 1. 开启时钟
RCC_APB2PeriphClockCmd(RCC_APB2Periph_SPI1 | RCC_APB2Periph_GPIOA, ENABLE);

// 2. 配置GPIO
GPIO_InitTypeDef GPIO_InitStructure;
// SCK（PA5）、MOSI（PA7）：复用推挽输出
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_5 | GPIO_Pin_7;
GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_PP;
GPIO_Init(GPIOA, &GPIO_InitStructure);

// MISO（PA6）：浮空输入
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_6;
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IN_FLOATING;
GPIO_Init(GPIOA, &GPIO_InitStructure);

// SS（PA4）：推挽输出（软件控制）
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_4;
GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_Out_PP;
GPIO_Init(GPIOA, &GPIO_InitStructure);

// 3. 配置SPI
SPI_InitTypeDef SPI_InitStructure;
SPI_InitStructure.SPI_Direction = SPI_Direction_2Lines_FullDuplex;  // 全双工
SPI_InitStructure.SPI_Mode = SPI_Mode_Master;  // 主机模式
SPI_InitStructure.SPI_DataSize = SPI_DataSize_8b;  // 8位数据
SPI_InitStructure.SPI_CPOL = SPI_CPOL_Low;  // 空闲低电平
SPI_InitStructure.SPI_CPHA = SPI_CPHA_1Edge;  // 第一个边沿采样
SPI_InitStructure.SPI_NSS = SPI_NSS_Soft;  // 软件控制SS
SPI_InitStructure.SPI_BaudRatePrescaler = SPI_BaudRatePrescaler_2;  // 2分频
SPI_InitStructure.SPI_FirstBit = SPI_FirstBit_MSB;  // 高位先行
SPI_InitStructure.SPI_CRCPolynomial = 7;
SPI_Init(SPI1, &SPI_InitStructure);

// 4. 使能SPI
SPI_Cmd(SPI1, ENABLE);
```

### 发送和接收数据

```c
// 发送一个字节
uint8_t SPI_SendByte(uint8_t byte)
{
    while(SPI_I2S_GetFlagStatus(SPI1, SPI_I2S_FLAG_TXE) == RESET);  // 等待发送缓冲区空
    SPI_I2S_SendData(SPI1, byte);
    while(SPI_I2S_GetFlagStatus(SPI1, SPI_I2S_FLAG_RXNE) == RESET);  // 等待接收缓冲区非空
    return SPI_I2S_ReceiveData(SPI1);
}

// SS控制
void SPI_SS_Low(void)
{
    GPIO_ResetBits(GPIOA, GPIO_Pin_4);
}

void SPI_SS_High(void)
{
    GPIO_SetBits(GPIOA, GPIO_Pin_4);
}
```

---

## 案例实践

### 案例1：硬件SPI读写W25Q64

**功能**：通过硬件SPI读写W25Q64 Flash存储器

**代码要点**：
```c
// 读取ID
uint16_t W25Q64_ReadID(void)
{
    uint16_t id;
    SPI_SS_Low();
    SPI_SendByte(0x90);  // 读取ID指令
    SPI_SendByte(0x00);
    SPI_SendByte(0x00);
    SPI_SendByte(0x00);
    id = SPI_SendByte(0xFF) << 8;
    id |= SPI_SendByte(0xFF);
    SPI_SS_High();
    return id;
}

// 页编程
void W25Q64_PageProgram(uint32_t addr, uint8_t *data, uint16_t len)
{
    // 写使能
    SPI_SS_Low();
    SPI_SendByte(0x06);
    SPI_SS_High();
    
    // 页编程
    SPI_SS_Low();
    SPI_SendByte(0x02);  // 写指令
    SPI_SendByte((addr >> 16) & 0xFF);
    SPI_SendByte((addr >> 8) & 0xFF);
    SPI_SendByte(addr & 0xFF);
    for(int i = 0; i < len; i++)
    {
        SPI_SendByte(data[i]);
    }
    SPI_SS_High();
    
    // 等待写完成
    while(W25Q64_IsBusy());
}

// 读取数据
void W25Q64_ReadData(uint32_t addr, uint8_t *data, uint32_t len)
{
    SPI_SS_Low();
    SPI_SendByte(0x03);  // 读指令
    SPI_SendByte((addr >> 16) & 0xFF);
    SPI_SendByte((addr >> 8) & 0xFF);
    SPI_SendByte(addr & 0xFF);
    for(int i = 0; i < len; i++)
    {
        data[i] = SPI_SendByte(0xFF);
    }
    SPI_SS_High();
}
```

### 软件SPI vs 硬件SPI

**软件SPI**：
- 使用GPIO模拟SPI时序
- 灵活性高，可适配任何引脚
- 速度较慢，占用CPU资源

**硬件SPI**：
- 使用SPI外设硬件自动产生时序
- 速度快，不占用CPU资源
- 引脚固定，灵活性较低

---

## 相关笔记

- [[05-I2C总线通信]]
- [[04-USART串口通信]]
- [[03-DMA直接存储器存取]]
