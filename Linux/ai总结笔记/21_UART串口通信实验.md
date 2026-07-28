---
tags:
  - Linux
  - ARM
  - 裸机开发
  - UART
  - 串口
  - 通信
status: 已完成
---

# UART串口通信实验

## 实验目标

学习I.MX6U的**UART串口**驱动，实现开发板与电脑的串口通信（收发数据）。

> [!tip] 前置知识
> 本篇基于 [[20_高精度延时实验]] 的内容，假设你已经掌握：
> - 串口基本概念（波特率、数据位、停止位）
> - GPIO复用配置

---

## 一、UART简介

### 1.1 什么是UART？

UART = **Universal Asynchronous Receiver/Transmitter**（通用异步收发器）

| 特性 | 说明 |
|------|------|
| 通信方式 | **异步**（无时钟线） |
| 数据线 | TXD（发送）、RXD（接收） |
| 最少连线 | 3根（TXD、RXD、GND） |
| 最高速度 | 5Mbit/s |

### 1.2 UART通信格式

```
空闲位  起始位  数据位（8位）  校验位  停止位  空闲位
  ┌─┐   ┌─┐   ┌─┬─┬─┬─┬─┬─┬─┬─┐   ┌─┐   ┌─┐   ┌─┐
──┘ └───┘ └───┤D0│D1│D2│D3│D4│D5│D6│D7├───┤P ├───┤  ├───
              └─┴─┴─┴─┴─┴─┴─┴─┘   └─┘   └─┘
              LSB先发              可选   1/1.5/2位
```

| 位 | 功能 | 说明 |
|----|------|------|
| 空闲位 | 高电平 | 无数据传输 |
| 起始位 | 低电平 | 开始传输 |
| 数据位 | 5~8位 | 实际数据，LSB先发 |
| 校验位 | 可选 | 奇偶校验 |
| 停止位 | 高电平 | 传输结束 |

### 1.3 电平标准

| 标准 | 逻辑0 | 逻辑1 | 应用场景 |
|------|-------|-------|----------|
| **TTL** | 0V | 3.3V/5V | 开发板、单片机 |
| RS-232 | +3~+15V | -3~-15V | 工业设备 |

> [!note] 本实验使用TTL电平
> I.MX6U-ALPHA开发板通过CH340芯片将UART1转为USB接口。

### 1.4 I.MX6U UART特性

| 特性 | 说明 |
|------|------|
| UART数量 | 8个（UART1~UART8） |
| 最高速度 | 5Mbit/s |
| 停止位 | 1位或2位 |
| 校验 | 奇校验、偶校验、无 |
| 自动波特率 | 支持（最高115.2Kbit/s） |

---

## 二、UART寄存器详解

### 2.1 控制寄存器1 (UCR1)

| 位 | 名称 | 功能 |
|----|------|------|
| bit14 | ADBR | 自动波特率检测使能 |
| bit0 | UARTEN | UART使能 |

### 2.2 控制寄存器2 (UCR2)

| 位 | 名称 | 功能 | 本实验设置 |
|----|------|------|-----------|
| bit14 | IRTS | 忽略RTS引脚 | 1 |
| bit8 | PREN | 奇偶校验使能 | 0（关闭） |
| bit7 | PROE | 校验模式 | 0（偶校验） |
| bit6 | STOP | 停止位 | 0（1位） |
| bit5 | WS | 数据位长度 | 1（8位） |
| bit2 | TXEN | 发送使能 | 1 |
| bit1 | RXEN | 接收使能 | 1 |
| bit0 | SRST | 软件复位 | 1（完成） |

### 2.3 状态寄存器2 (USR2)

| 位 | 名称 | 功能 |
|----|------|------|
| bit3 | TXDC | 发送完成标志（1=完成） |
| bit0 | RDR | 接收数据就绪（1=有数据） |

### 2.4 数据寄存器

| 寄存器 | 功能 |
|--------|------|
| UTXD | 发送数据寄存器（写入） |
| URXD | 接收数据寄存器（读取） |

---

## 三、波特率计算

### 3.1 计算公式

```
Baud Rate = Ref Freq / (16 × (UBMR + 1) / (UBIR + 1))

其中：
- Ref Freq：参考时钟频率（经过RFDIV分频后）
- UBMR：寄存器UARTx_UBMR的值
- UBIR：寄存器UARTx_UBIR的值
```

### 3.2 115200波特率配置

```
时钟源：pll3_80m = 80MHz
RFDIV = 5 (0b101) → 1分频 → Ref Freq = 80MHz
UBIR = 71
UBMR = 3124

Baud Rate = 80000000 / (16 × (3124+1) / (71+1))
          = 80000000 / (16 × 3125 / 72)
          = (80000000 × 72) / (16 × 3125)
          = 115200
```

### 3.3 常用波特率配置

| 波特率 | RFDIV | UBIR | UBMR |
|--------|-------|------|------|
| 9600 | 5 | 71 | 3124 |
| 115200 | 5 | 71 | 3124 |

---

## 四、代码实现

### 4.1 头文件 bsp_uart.h

```c
#ifndef _BSP_UART_H
#define _BSP_UART_H

#include "imx6ul.h"

// 函数声明
void uart_init(void);
void uart_io_init(void);
void uart_disable(UART_Type *base);
void uart_enable(UART_Type *base);
void uart_softreset(UART_Type *base);
void uart_setbaudrate(UART_Type *base, unsigned int baudrate, unsigned int srcclock_hz);
void putc(unsigned char c);
void puts(char *str);
unsigned char getc(void);

#endif
```

### 4.2 驱动实现 bsp_uart.c

```c
#include "bsp_uart.h"

/*
 * @description : 初始化串口1，波特率115200
 */
void uart_init(void)
{
    /* 1、初始化串口IO */
    uart_io_init();

    /* 2、初始化UART1 */
    uart_disable(UART1);       // 先关闭
    uart_softreset(UART1);     // 软件复位

    UART1->UCR1 = 0;           // 清零
    UART1->UCR1 &= ~(1 << 14); // 关闭自动波特率检测

    /*
     * UCR2寄存器配置：
     * bit14 = 1  忽略RTS引脚
     * bit8  = 0  关闭奇偶校验
     * bit6  = 0  1位停止位
     * bit5  = 1  8位数据位
     * bit2  = 1  打开发送
     * bit1  = 1  打开接收
     */
    UART1->UCR2 |= (1 << 14) | (1 << 5) | (1 << 2) | (1 << 1);

    UART1->UCR3 |= (1 << 2);  // UCR3的bit2必须为1

    /*
     * 波特率设置：
     * Ref Freq = 80MHz (RFDIV=5, 1分频)
     * UBIR = 71
     * UBMR = 3124
     * Baud Rate = 80000000 / (16 × 3125 / 72) = 115200
     */
    UART1->UFCR = (5 << 7);   // RFDIV=5, 1分频
    UART1->UBIR = 71;
    UART1->UBMR = 3124;

    uart_enable(UART1);        // 使能串口
}

/*
 * @description : 初始化串口IO引脚
 *                UART1_TX -> UART1_TX_DATA
 *                UART1_RX -> UART1_RX_DATA
 */
void uart_io_init(void)
{
    // 配置IO复用
    IOMUXC_SetPinMux(IOMUXC_UART1_TX_DATA_UART1_TX, 0);
    IOMUXC_SetPinMux(IOMUXC_UART1_RX_DATA_UART1_RX, 0);

    // 配置电气属性
    IOMUXC_SetPinConfig(IOMUXC_UART1_TX_DATA_UART1_TX, 0x10B0);
    IOMUXC_SetPinConfig(IOMUXC_UART1_RX_DATA_UART1_RX, 0x10B0);
}

/*
 * @description : 关闭UART
 */
void uart_disable(UART_Type *base)
{
    base->UCR1 &= ~(1 << 0);  // UARTEN=0
}

/*
 * @description : 使能UART
 */
void uart_enable(UART_Type *base)
{
    base->UCR1 |= (1 << 0);   // UARTEN=1
}

/*
 * @description : 软件复位UART
 */
void uart_softreset(UART_Type *base)
{
    base->UCR2 &= ~(1 << 0);  // SRST=0，开始复位
    while((base->UCR2 & 0x1) == 0);  // 等待复位完成
}

/*
 * @description : 发送一个字符
 */
void putc(unsigned char c)
{
    while(((UART1->USR2 >> 3) & 0x01) == 0);  // 等待发送完成
    UART1->UTXD = c & 0xFF;                    // 发送数据
}

/*
 * @description : 发送字符串
 */
void puts(char *str)
{
    char *p = str;
    while(*p)
        putc(*p++);
}

/*
 * @description : 接收一个字符
 */
unsigned char getc(void)
{
    while((UART1->USR2 & 0x1) == 0);  // 等待接收完成
    return UART1->URXD;                 // 返回数据
}
```

> [!note] 代码要点
> 1. **先关闭再配置**：初始化前先关闭UART
> 2. **软件复位**：确保UART处于初始状态
> 3. **UCR3.bit2=1**：必须设置，参考手册要求
> 4. **等待标志位**：发送/接收前检查状态

### 4.3 主程序 main.c

```c
#include "bsp_clk.h"
#include "bsp_delay.h"
#include "bsp_led.h"
#include "bsp_beep.h"
#include "bsp_key.h"
#include "bsp_int.h"
#include "bsp_uart.h"

int main(void)
{
    unsigned char a = 0;
    unsigned char state = OFF;

    int_init();           // 初始化中断
    imx6u_clkinit();      // 初始化系统时钟
    delay_init();         // 初始化延时
    clk_enable();         // 使能所有时钟
    led_init();           // 初始化LED
    beep_init();          // 初始化蜂鸣器
    uart_init();          // 初始化串口115200

    while(1) {
        puts("请输入1个字符:");   // 发送提示
        a = getc();               // 接收字符
        putc(a);                  // 回显
        puts("\r\n");
        puts("您输入的字符为:");
        putc(a);
        puts("\r\n\r\n");

        state = !state;
        led_switch(LED0, state);  // LED闪烁
    }

    return 0;
}
```

---

## 五、串口通信流程

```
┌─────────────────────────────────────────────────────────┐
│ 发送数据                                                 │
│   │                                                     │
│   ▼                                                     │
│ 检查USR2.TXDC（发送完成？）                              │
│   │                                                     │
│   ▼                                                     │
│ 写入UTXD寄存器                                          │
│   │                                                     │
│   ▼                                                     │
│ 硬件自动发送（起始位+数据位+停止位）                      │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│ 接收数据                                                 │
│   │                                                     │
│   ▼                                                     │
│ 硬件自动接收（检测起始位，采样数据位）                    │
│   │                                                     │
│   ▼                                                     │
│ 检查USR2.RDR（有数据？）                                 │
│   │                                                     │
│   ▼                                                     │
│ 读取URXD寄存器                                          │
└─────────────────────────────────────────────────────────┘
```

---

## 六、Makefile修改

```makefile
TARGET ?= uart

INCDIRS := imx6ul \
           bsp/clk \
           bsp/led \
           bsp/delay \
           bsp/beep \
           bsp/gpio \
           bsp/key \
           bsp/exit \
           bsp/int \
           bsp/epittimer \
           bsp/keyfilter \
           bsp/uart         # ← 新增

SRCDIRS := project \
           bsp/clk \
           bsp/led \
           bsp/delay \
           bsp/beep \
           bsp/gpio \
           bsp/key \
           bsp/exit \
           bsp/int \
           bsp/epittimer \
           bsp/keyfilter \
           bsp/uart         # ← 新增
```

---

## 七、编译与验证

```bash
make clean
make
./imxdownload uart.bin /dev/sdd
```

**实验现象：**
- 打开SecureCRT，连接串口（115200, 8N1）
- 开发板发送"请输入1个字符:"
- 在SecureCRT输入字符，开发板回显
- LED0不断闪烁

---

## 八、UART配置流程总结

```
┌────────────────────────────────────────────┐
│ 1. 初始化IO引脚                            │
│    - TX引脚复用为UART_TX                   │
│    - RX引脚复用为UART_RX                   │
├────────────────────────────────────────────┤
│ 2. 关闭UART (UCR1.UARTEN=0)               │
├────────────────────────────────────────────┤
│ 3. 软件复位 (UCR2.SRST=0，等待完成)        │
├────────────────────────────────────────────┤
│ 4. 配置UCR2                                │
│    - 数据位、停止位、校验、收发使能         │
├────────────────────────────────────────────┤
│ 5. 配置UCR3 (bit2必须为1)                  │
├────────────────────────────────────────────┤
│ 6. 设置波特率                              │
│    - UFCR.RFDIV = 分频值                   │
│    - UBIR = 值1                            │
│    - UBMR = 值2                            │
├────────────────────────────────────────────┤
│ 7. 使能UART (UCR1.UARTEN=1)               │
└────────────────────────────────────────────┘
```

---

## 九、关键寄存器汇总

| 寄存器 | 偏移 | 功能 |
|--------|------|------|
| UCR1 | 0x80 | 控制寄存器1 |
| UCR2 | 0x84 | 控制寄存器2 |
| UCR3 | 0x88 | 控制寄存器3 |
| UFCR | 0x90 | FIFO控制（含RFDIV） |
| USR2 | 0x98 | 状态寄存器2 |
| UTXD | 0x40 | 发送数据 |
| URXD | 0x00 | 接收数据 |
| UBIR | 0xA4 | 波特率分频1 |
| UBMR | 0xA8 | 波特率分频2 |

---

## 相关笔记

- [[22_串口格式化函数移植实验]] — printf重定向
- [[63_Linux RS232_485_GPS驱动实验]] — Linux串口驱动

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第21章
- 《I.MX6ULL参考手册》第55章 UART
