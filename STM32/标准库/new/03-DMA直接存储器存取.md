---
tags:
  - STM32
  - 标准库
  - DMA
  - 数据传输
status: 已完成
---

# 03 - DMA直接存储器存取

## DMA简介

### 什么是DMA

DMA（Direct Memory Access）直接存储器存取，可以提供外设和存储器或者存储器和存储器之间的高速数据传输，无须CPU干预，节省了CPU的资源。

### STM32F103C8T6 DMA资源

- DMA1：7个通道
- DMA2：5个通道（本芯片没有）
- 每个通道都支持软件触发和特定的硬件触发

### DMA优势

- 减轻CPU负担，提高系统效率
- 支持高速数据传输
- 可实现存储器到存储器的数据搬运

---

## 存储器映像

### STM32存储器结构

```
程序存储器（Flash）：0x08000000 开始
系统存储器（BootLoader）：0x1FFFF000 开始
选项字节：0x1FFFF800 开始
SRAM：0x20000000 开始
外设寄存器：0x40000000 开始
```

### 存储器类型

| 类型 | 特点 | 用途 |
|------|------|------|
| ROM（只读存储器） | 掉电不丢失 | 程序存储 |
| RAM（随机存储器） | 掉电丢失 | 运行时数据存储 |

**Flash**：ROM的一种，只能读取，写入需要特殊操作
**SRAM**：可随意读写，用于运行时数据存储

---

## DMA框图分析

### 主要组件

```
外设（ADC、USART等）→ DMA通道 → 存储器（SRAM）
                ↑
          DMA请求（硬件/软件触发）
                ↑
            仲裁器
```

### 关键概念

**寄存器**：连接软件和硬件的桥梁，外设是寄存器，寄存器就是存储器

**仲裁器**：
- 多个通道可以独立转运数据
- 但DMA总线只有一条，分时复用
- 如果DMA和CPU同时访问，DMA会暂停CPU的访问

**AHB从设备**：DMA作为外设的寄存器，连接在AHB总线上，CPU可以通过这条路线对DMA进行参数配置

---

## DMA基本结构

### 传输参数

- **外设地址**：源地址或目标地址
- **存储器地址**：源地址或目标地址
- **传输方向**：外设→存储器 / 存储器→外设 / 存储器→存储器
- **传输计数器**：传输次数，传输完成后为0

### 地址自增

- 外设地址：一般不自增（如ADC数据寄存器）
- 存储器地址：一般自增（数组地址）

### 传输完成

当传输计数器等于0时，DMA停止转运
- 如果需要重新传输，必须先关闭DMA
- 再对传输计数器写入大于0的值

---

## DMA请求

### 触发源类型

**软件触发**：
- 由程序代码触发
- 用于存储器到存储器的传输
- M2M位=1时选择软件触发

**硬件触发**：
- 由外设触发（如ADC转换完成、USART接收完成）
- 每个通道的硬件触发源不同

### 通道映射

| 通道 | 硬件触发源 |
|------|-----------|
| DMA1通道1 | ADC1 |
| DMA1通道2 | USART1_TX、SPI1_TX |
| DMA1通道3 | USART1_RX、SPI1_RX |
| DMA1通道4 | USART2_TX、SPI2_TX |
| DMA1通道5 | USART2_RX、SPI2_RX |
| DMA1通道6 | USART3_TX |
| DMA1通道7 | USART3_RX |

---

## 数据宽度与对齐

### 数据宽度

每个数据转运的站点都有数据宽度参数：
- 8位（字节）
- 16位（半字）
- 32位（字）

### 对齐规则

| 源宽度 | 目标宽度 | 处理方式 |
|--------|----------|----------|
| 8位 | 8位 | 正常传输 |
| 8位 | 16位 | 高位补0 |
| 8位 | 32位 | 高位补0 |
| 16位 | 8位 | 高位舍弃 |
| 16位 | 16位 | 正常传输 |
| 16位 | 32位 | 高位补0 |
| 32位 | 8位 | 高位舍弃 |
| 32位 | 16位 | 高位舍弃 |
| 32位 | 32位 | 正常传输 |

**注意**：传输数目是指搬运的数据个数，不是字节数

---

## DMA配置步骤

### 基本配置流程

1. 开启DMA时钟
2. 配置DMA_InitTypeDef结构体
3. 使能DMA通道
4. 配置外设DMA请求

### 关键配置代码

```c
// 1. 开启时钟
RCC_AHBPeriphClockCmd(RCC_AHBPeriph_DMA1, ENABLE);

// 2. 配置DMA
DMA_InitTypeDef DMA_InitStructure;
DMA_InitStructure.DMA_PeripheralBaseAddr = (uint32_t)&ADC1->DR;  // 外设地址
DMA_InitStructure.DMA_MemoryBaseAddr = (uint32_t)adc_buffer;      // 存储器地址
DMA_InitStructure.DMA_DIR = DMA_DIR_PeripheralSRC;               // 外设到存储器
DMA_InitStructure.DMA_BufferSize = 3;                            // 传输次数
DMA_InitStructure.DMA_PeripheralInc = DMA_PeripheralInc_Disable; // 外设地址不自增
DMA_InitStructure.DMA_MemoryInc = DMA_MemoryInc_Enable;          // 存储器地址自增
DMA_InitStructure.DMA_PeripheralDataSize = DMA_PeripheralDataSize_HalfWord;  // 16位
DMA_InitStructure.DMA_MemoryDataSize = DMA_MemoryDataSize_HalfWord;          // 16位
DMA_InitStructure.DMA_Mode = DMA_Mode_Normal;                    // 正常模式
DMA_InitStructure.DMA_Priority = DMA_Priority_High;              // 高优先级
DMA_InitStructure.DMA_M2M = DMA_M2M_Disable;                    // 非存储器到存储器
DMA_Init(DMA1_Channel1, &DMA_InitStructure);

// 3. 使能DMA通道
DMA_Cmd(DMA1_Channel1, ENABLE);

// 4. 配置外设DMA请求（以ADC为例）
ADC_DMACmd(ADC1, ENABLE);
```

### 重新配置DMA

```c
// 必须先关闭DMA
DMA_Cmd(DMA1_Channel1, DISABLE);

// 重新设置传输计数器
DMA_SetCurrDataCounter(DMA1_Channel1, 3);

// 重新使能DMA
DMA_Cmd(DMA1_Channel1, ENABLE);
```

---

## 数据转运操作

### 存储器到存储器

**特点**：
- 使用软件触发
- 转运是复制转运，源数据不会消失
- 转运完成后传输计数器为0

### 外设到存储器

**特点**：
- 使用硬件触发
- 每次外设触发一次转运
- 适合ADC、USART等外设的数据采集

**示例：ADC+DMA**
- ADC单通道转换完成后产生DMA请求
- DMA将ADC_DR的数据搬运到数组
- 目的地址自增，避免数据覆盖

---

## 案例实践

### 案例1：存储器到存储器传输

**功能**：将数组DataA的数据复制到DataB

**代码要点**：
```c
uint16_t DataA[7] = {0x0001, 0x0002, 0x0003, 0x0004, 0x0005, 0x0006, 0x0007};
uint16_t DataB[7];

// 配置DMA
DMA_InitStructure.DMA_PeripheralBaseAddr = (uint32_t)DataA;
DMA_InitStructure.DMA_MemoryBaseAddr = (uint32_t)DataB;
DMA_InitStructure.DMA_DIR = DMA_DIR_PeripheralSRC;
DMA_InitStructure.DMA_BufferSize = 7;
DMA_InitStructure.DMA_PeripheralInc = DMA_PeripheralInc_Enable;
DMA_InitStructure.DMA_MemoryInc = DMA_MemoryInc_Enable;
DMA_InitStructure.DMA_PeripheralDataSize = DMA_PeripheralDataSize_HalfWord;
DMA_InitStructure.DMA_MemoryDataSize = DMA_MemoryDataSize_HalfWord;
DMA_InitStructure.DMA_M2M = DMA_M2M_Enable;  // 存储器到存储器
DMA_Init(DMA1_Channel1, &DMA_InitStructure);
DMA_Cmd(DMA1_Channel1, ENABLE);

// 等待传输完成
while(DMA_GetFlagStatus(DMA1_FLAG_TC1) == RESET);
DMA_ClearFlag(DMA1_FLAG_TC1);
```

### 案例2：ADC+DMA多通道采集

**功能**：同时采集3个ADC通道数据

**硬件连接**：
- PA0 → ADC1_IN0
- PA1 → ADC1_IN1
- PA4 → ADC1_IN4

**代码要点**：
```c
uint16_t adc_buffer[3];

// 配置DMA
DMA_InitStructure.DMA_PeripheralBaseAddr = (uint32_t)&ADC1->DR;
DMA_InitStructure.DMA_MemoryBaseAddr = (uint32_t)adc_buffer;
DMA_InitStructure.DMA_DIR = DMA_DIR_PeripheralSRC;
DMA_InitStructure.DMA_BufferSize = 3;
DMA_InitStructure.DMA_PeripheralInc = DMA_PeripheralInc_Disable;
DMA_InitStructure.DMA_MemoryInc = DMA_MemoryInc_Enable;
DMA_Init(DMA1_Channel1, &DMA_InitStructure);
DMA_Cmd(DMA1_Channel1, ENABLE);

// 配置ADC扫描模式
ADC_InitStructure.ADC_ScanConvMode = ENABLE;
ADC_InitStructure.ADC_NbrOfChannel = 3;
ADC_Init(ADC1, &ADC_InitStructure);

// 配置通道
ADC_RegularChannelConfig(ADC1, ADC_Channel_0, 1, ADC_SampleTime_239Cycles5);
ADC_RegularChannelConfig(ADC1, ADC_Channel_1, 2, ADC_SampleTime_239Cycles5);
ADC_RegularChannelConfig(ADC1, ADC_Channel_4, 3, ADC_SampleTime_239Cycles5);

// 使能DMA
ADC_DMACmd(ADC1, ENABLE);

// 启动转换
ADC_SoftwareStartConvCmd(ADC1, ENABLE);
```

---

## 相关笔记

- [[02-ADC模数转换]]
- [[04-USART串口通信]]
- [[01-中断与NVIC]]
