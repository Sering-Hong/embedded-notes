---
tags:
  - STM32
  - 标准库
  - USART
  - 串口通信
status: 已完成
---

# 04 - USART串口通信

## 通信接口概述

### 通信的目的

将一个设备的数据传送到另一个设备，扩展硬件系统。

### 通信协议

制定通信的规则，通信双方按照协议规则进行数据收发。

### 常用通信协议对比

| 名称 | 引脚 | 传输模式 | 时钟 | 电平 | 设备 |
|------|------|---------|------|------|------|
| USART | TX、RX | 全双工 | 同/异步 | 单端 | 点对点 |
| I2C | SCL、SDA | 半双工 | 同步 | 单端 | 多设备 |
| SPI | SCLK、MOSI、MISO、CS | 全双工 | 同步 | 单端 | 多设备 |
| CAN | CAN_H、CAN_L | 半双工 | 异步 | 差分 | 多设备 |
| USB | DP、DM | 半双工 | 异步 | 差分 | 点对点 |

**通信方式**：
- 全双工：打电话（同时收发）
- 半双工：对讲机（不能同时收发）
- 单工：广播（只能单向）

---

## 串口通讯协议

### 串口简介

串口是一种应用十分广泛的通讯接口，成本低、容易使用、通信线路简单，可实现两个设备的互相通信。

### 硬件电路

**基本连接**：
- TX（发送端）和RX（接收端）交叉连接
- GND（地线）必须连接
- 单向传输时只需一根通信线

**电平标准**：
- TTL电平：+3.3V或+5V表示1，0V表示0
- RS232电平：-3~-15V表示1，+3~+15V表示0
- RS485电平：两线压差+2~+6V表示1，-2~-6V表示0（差分信号）

### 串口参数

- **波特率**：串口通信的速率（决定每隔多久发送一位）
- **起始位**：标志一个数据帧的开始，固定为低电平
- **数据位**：数据帧的有效载荷（1为高电平，0为低电平，低位先行）
- **校验位**：用于数据验证（奇偶校验、和校验、CRC校验等）
- **停止位**：用于数据帧间隔，固定为高电平

### 时序波形

```
空闲状态（高电平）→ 起始位（低电平）→ 数据位（8位）→ 校验位（可选）→ 停止位（高电平）
```

---

## USART外设

### USART简介

USART（Universal Synchronous/Asynchronous Receiver/Transmitter）通用同步/异步收发器，是STM32内部集成的硬件外设。

**STM32F103C8T6 USART资源**：
- USART1（APB2总线，最高4.5Mbits/s）
- USART2（APB1总线）
- USART3（APB1总线）

**主要功能**：
- 可配置数据位长度（8/9位）
- 可配置停止位长度（0.5/1/1.5/2位）
- 可选校验位（无校验/奇校验/偶校验）
- 支持同步模式、硬件流控制、DMA、智能卡、IrDA、LIN

### USART框图

```
发送数据寄存器(TDR) → 发送移位寄存器 → TX引脚
                ↑
            发送控制
                ↑
接收数据寄存器(RDR) ← 接收移位寄存器 ← RX引脚
                ↑
            接收控制
                ↑
            波特率发生器 ← APB时钟
```

**关键寄存器**：
- DR寄存器：占用同一个地址，但硬件上是两个寄存器（TDR和RDR）
- 移位寄存器：一个发送，一个接收
- 状态寄存器：TXE（发送寄存器空）、RXNE（接收寄存器非空）

### USART基本结构

```
GPIO引脚 → 复用功能 → USART外设 → NVIC中断
                ↑
            时钟源
```

---

## 数据帧解析

### 字长设置

- 8位数据位：最常用
- 9位数据位：需要时使用

### 停止位配置

- 1位停止位：最常用
- 2位停止位：需要更高可靠性时使用

### 输入数据策略

**起始位侦测**：数据采样位置对齐正中间

**数据采样流程**：
- 三次采样规则（全一致，采样电平不同，则按次数最多的考虑）
- 但凡有不一致的就置位NE，代表有噪声

### 波特率发生器

**计算公式**：
```
波特率 = fPCLK2 / (16 × DIV)
```

**示例**：
- fPCLK2 = 72MHz
- 波特率 = 115200
- DIV = 72000000 / (16 × 115200) ≈ 39.0625

---

## USART配置步骤

### 基本配置流程

1. 开启USART和GPIO时钟
2. 配置GPIO为复用功能
3. 配置USART_InitTypeDef结构体
4. 配置NVIC（如果使用中断）
5. 使能USART

### 关键配置代码

```c
// 1. 开启时钟
RCC_APB2PeriphClockCmd(RCC_APB2Periph_USART1 | RCC_APB2Periph_GPIOA, ENABLE);

// 2. 配置GPIO
GPIO_InitTypeDef GPIO_InitStructure;
// TX引脚（PA9）：复用推挽输出
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_9;
GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_PP;
GPIO_Init(GPIOA, &GPIO_InitStructure);

// RX引脚（PA10）：浮空输入
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_10;
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IN_FLOATING;
GPIO_Init(GPIOA, &GPIO_InitStructure);

// 3. 配置USART
USART_InitTypeDef USART_InitStructure;
USART_InitStructure.USART_BaudRate = 115200;
USART_InitStructure.USART_WordLength = USART_WordLength_8b;
USART_InitStructure.USART_StopBits = USART_StopBits_1;
USART_InitStructure.USART_Parity = USART_Parity_No;
USART_InitStructure.USART_HardwareFlowControl = USART_HardwareFlowControl_None;
USART_InitStructure.USART_Mode = USART_Mode_Rx | USART_Mode_Tx;
USART_Init(USART1, &USART_InitStructure);

// 4. 使能USART
USART_Cmd(USART1, ENABLE);
```

### 发送数据

```c
// 方法1：阻塞发送
void USART_SendData(USART_TypeDef* USARTx, uint16_t Data);
FlagStatus USART_GetFlagStatus(USART_TypeDef* USARTx, uint16_t USART_FLAG);

// 示例
USART_SendData(USART1, 'A');
while(USART_GetFlagStatus(USART1, USART_FLAG_TXE) == RESET);  // 等待发送完成
```

### 接收数据

```c
// 方法1：查询接收
uint16_t USART_ReceiveData(USART_TypeDef* USARTx);

// 示例
while(USART_GetFlagStatus(USART1, USART_FLAG_RXNE) == RESET);  // 等待接收完成
uint8_t data = USART_ReceiveData(USART1);
```

### 中接收配置

```c
// 使能接收中断
USART_ITConfig(USART1, USART_IT_RXNE, ENABLE);

// 配置NVIC
NVIC_InitTypeDef NVIC_InitStructure;
NVIC_InitStructure.NVIC_IRQChannel = USART1_IRQn;
NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 3;
NVIC_InitStructure.NVIC_IRQChannelSubPriority = 3;
NVIC_InitStructure.NVIC_IRQChannelCmd = ENABLE;
NVIC_Init(&NVIC_InitStructure);

// 中断服务函数
void USART1_IRQHandler(void)
{
    if(USART_GetITStatus(USART1, USART_IT_RXNE) != RESET)
    {
        uint8_t data = USART_ReceiveData(USART1);
        // 处理接收数据
    }
}
```

---

## 串口数据包

### HEX数据包

**数据包的作用**：把单独的数据打包起来，方便进行多字节通讯。

**固定包长，含包头包尾**：
```
包头 + 数据1 + 数据2 + ... + 包尾
```

**可变包长，含包头包尾**：
```
包头 + 数据长度 + 数据1 + 数据2 + ... + 包尾
```

### 文本数据包

每个字节多了一层编码和译码，呈现为文本格式，可以有效避免数据载荷和包头包尾重复的问题。

### 数据包接收

使用状态机处理接收逻辑：
1. 状态0：等待包头
2. 状态1：接收数据
3. 状态2：接收包尾

---

## CH340模块

### 简介

CH340是一款USB转串口芯片，用于连接电脑和STM32。

**注意事项**：
- 供电跳线帽最好不要拿掉
- 通讯电平不一致没关系，模块供电正确就行
- LED指示灯用于显示收发状态

---

## 案例实践

### 案例1：串口发送

**功能**：通过串口发送字符串

**代码要点**：
```c
void USART_SendString(USART_TypeDef* USARTx, char *str)
{
    while(*str)
    {
        USART_SendData(USARTx, *str++);
        while(USART_GetFlagStatus(USARTx, USART_FLAG_TXE) == RESET);
    }
}

// 使用
USART_SendString(USART1, "Hello STM32!\r\n");
```

### 案例2：串口接收

**功能**：通过串口接收数据并回显

**代码要点**：
```c
// 中断接收
void USART1_IRQHandler(void)
{
    if(USART_GetITStatus(USART1, USART_IT_RXNE) != RESET)
    {
        uint8_t data = USART_ReceiveData(USART1);
        USART_SendData(USART1, data);  // 回显
    }
}
```

### 案例3：串口收发HEX数据包

**功能**：通过串口收发HEX格式的数据包

**数据包格式**：
```
包头（0xFF）+ 数据1 + 数据2 + 数据3 + 包尾（0xFE）
```

---

## 相关笔记

- [[03-DMA直接存储器存取]]
- [[05-I2C总线通信]]
- [[06-SPI总线通信]]
