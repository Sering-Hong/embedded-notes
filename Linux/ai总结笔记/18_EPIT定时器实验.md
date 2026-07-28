---
tags:
  - Linux
  - ARM
  - 裸机开发
  - 定时器
  - EPIT
  - 中断
status: 已完成
---

# EPIT定时器实验

## 实验目标

学习I.MX6U的**EPIT定时器**，配置定时器周期性产生中断，在中断服务函数中翻转LED灯。

> [!tip] 前置知识
> 本篇基于 [[17_GPIO中断实验]] 的内容，假设你已经掌握：
> - Cortex-A7中断系统
> - GIC中断控制器配置
> - 中断服务函数编写

---

## 一、EPIT定时器简介

### 1.1 什么是EPIT？

EPIT = **Enhanced Periodic Interrupt Timer**（增强型周期中断定时器）

> [!note] EPIT的特点
> - **32位**向下计数器
> - **12位**分频器（1~4096分频）
> - 只做**周期性中断**，没有PWM、输入捕获等功能
> - 时钟源可选

### 1.2 EPIT vs STM32定时器

| 特性 | STM32定时器 | I.MX6U EPIT |
|------|------------|-------------|
| 计数器 | 16/32位 | 32位 |
| 功能 | 中断、PWM、捕获等 | **仅周期中断** |
| 分频器 | 16位 | 12位 |
| 工作模式 | 多种 | 2种 |

### 1.3 EPIT框图

```
                    ┌─────────────────────────────────────────────┐
                    │                 EPIT定时器                   │
 时钟源 ──────────→│  ┌─────┐    ┌─────┐    ┌─────┐    ┌─────┐ │
 (ipg_clk等)       │  │分频器│──→│计数器│──→│比较器│──→│中断  │ │
                    │  │12位 │    │32位 │    │     │    │     │ │
                    │  └─────┘    └──┬──┘    └──┬──┘    └─────┘ │
                    │                ↑          ↑                │
                    │            ┌───┴───┐  ┌───┴───┐            │
                    │            │ LR    │  │ CMPR  │            │
                    │            │加载值 │  │比较值 │            │
                    │            └───────┘  └───────┘            │
                    └─────────────────────────────────────────────┘
```

### 1.4 工作模式

| 模式 | RLD位 | 计数到0后的行为 |
|------|-------|----------------|
| **set-and-forget** | 1 | 从LR重新加载，循环计数 |
| free-running | 0 | 从0xFFFFFFFF重新开始 |

> [!tip] 推荐使用set-and-forget模式
> 该模式可以精确控制中断周期，free-running模式适合测量时间间隔。

---

## 二、EPIT寄存器详解

### 2.1 控制寄存器 EPITx_CR

| 位域 | 名称 | 功能 | 本实验设置 |
|------|------|------|-----------|
| bit25:24 | CLKSRC | 时钟源选择 | 01 (ipg_clk=66MHz) |
| bit15:4 | PRESCALAR | 分频值 | 0 (1分频) |
| bit3 | RLD | 工作模式 | 1 (set-and-forget) |
| bit2 | OCIEN | 比较中断使能 | 1 (使能) |
| bit1 | ENMOD | 初始值来源 | 1 (来自LR) |
| bit0 | EN | EPIT使能 | 1 (使能) |

**时钟源选择：**

| CLKSRC值 | 时钟源 | 频率 |
|----------|--------|------|
| 0 | 关闭 | - |
| 1 | ipg_clk | 66MHz |
| 2 | ipg_clk_highfreq | - |
| 3 | ipg_clk_32k | 32.768KHz |

### 2.2 状态寄存器 EPITx_SR

| 位 | 名称 | 功能 |
|----|------|------|
| bit0 | OCIF | 比较中断标志位（写1清除） |

### 2.3 其他寄存器

| 寄存器 | 功能 |
|--------|------|
| EPITx_LR | 加载寄存器（计数初值） |
| EPITx_CMPR | 比较寄存器（比较值） |
| EPITx_CNR | 计数寄存器（当前值，只读） |

---

## 三、定时周期计算

### 3.1 计算公式

```
Tout = (frac + 1) × value / Tclk

其中：
- Tout：中断周期（秒）
- frac：分频值（0~4095）
- value：加载值
- Tclk：时钟源频率（Hz）
```

### 3.2 计算示例

**目标：500ms中断周期**

```
Tclk = 66MHz = 66,000,000Hz
frac = 0（1分频）
Tout = 0.5s

value = Tclk × Tout / (frac + 1)
      = 66,000,000 × 0.5 / 1
      = 33,000,000
```

**常用配置：**

| 中断周期 | 分频值 | 加载值 |
|----------|--------|--------|
| 1ms | 0 | 66,000 |
| 10ms | 0 | 660,000 |
| 100ms | 0 | 6,600,000 |
| 500ms | 0 | 33,000,000 |
| 1s | 0 | 66,000,000 |

---

## 四、代码实现

### 4.1 头文件 bsp_epittimer.h

```c
#ifndef _BSP_EPITTIMER_H
#define _BSP_EPITTIMER_H

#include "imx6ul.h"

// 函数声明
void epit1_init(unsigned int frac, unsigned int value);
void epit1_irqhandler(void);

#endif
```

### 4.2 驱动实现 bsp_epittimer.c

```c
#include "bsp_epittimer.h"
#include "bsp_int.h"
#include "bsp_led.h"

/*
 * @description   : 初始化EPIT定时器
 *                   EPIT是32位向下计数器，时钟源使用ipg=66MHz
 * @param - frac  : 分频值，范围0~4095，对应1~4096分频
 * @param - value : 加载值（倒计数初值）
 * @return        : 无
 */
void epit1_init(unsigned int frac, unsigned int value)
{
    if(frac > 0xFFF)
        frac = 0xFFF;

    EPIT1->CR = 0;  // 先清零CR寄存器

    /*
     * CR寄存器配置：
     * bit25:24 = 01  时钟源选择Peripheral clock=66MHz
     * bit15:4  = frac 分频值
     * bit3     = 1   set-and-forget模式
     * bit2     = 1   使能比较中断
     * bit1     = 1   初始计数值来源于LR寄存器
     * bit0     = 0   先关闭EPIT1
     */
    EPIT1->CR = (1 << 24) |    // 时钟源=ipg_clk
                (frac << 4) |   // 分频值
                (1 << 3) |      // set-and-forget模式
                (1 << 2) |      // 使能比较中断
                (1 << 1);       // 初始值来自LR

    EPIT1->LR = value;          // 加载寄存器值
    EPIT1->CMPR = 0;            // 比较值=0（计数到0触发中断）

    // 使能GIC中的EPIT1中断
    GIC_EnableIRQ(EPIT1_IRQn);

    // 注册中断服务函数
    system_register_irqhandler(EPIT1_IRQn,
                                (system_irq_handler_t)epit1_irqhandler,
                                NULL);

    EPIT1->CR |= (1 << 0);     // 使能EPIT1
}

/*
 * @description : EPIT1中断处理函数
 */
void epit1_irqhandler(void)
{
    static unsigned char state = 0;

    if(EPIT1->SR & (1 << 0))    // 判断比较事件发生
    {
        state = !state;
        led_switch(LED0, state); // 翻转LED
    }

    EPIT1->SR |= (1 << 0);     // 清除中断标志位（写1清除）
}
```

> [!note] 代码要点
> 1. **先清零CR**：确保从干净状态开始配置
> 2. **CMPR=0**：计数到0时触发中断
> 3. **写1清除**：EPIT1_SR的OCIF位是写1清除

### 4.3 主程序 main.c

```c
#include "bsp_clk.h"
#include "bsp_delay.h"
#include "bsp_led.h"
#include "bsp_beep.h"
#include "bsp_key.h"
#include "bsp_int.h"
#include "bsp_epittimer.h"

int main(void)
{
    int_init();                          // 初始化中断
    imx6u_clkinit();                     // 初始化系统时钟
    clk_enable();                        // 使能所有时钟
    led_init();                          // 初始化LED
    beep_init();                         // 初始化蜂鸣器
    key_init();                          // 初始化按键

    // 初始化EPIT1：1分频，加载值=33000000，周期500ms
    epit1_init(0, 66000000 / 2);

    while(1) {
        delay(500);  // 主循环可以做其他事情
    }

    return 0;
}
```

---

## 五、Makefile修改

```makefile
TARGET ?= epit

INCDIRS := imx6ul \
           bsp/clk \
           bsp/led \
           bsp/delay \
           bsp/beep \
           bsp/gpio \
           bsp/key \
           bsp/exit \
           bsp/int \
           bsp/epittimer    # ← 新增

SRCDIRS := project \
           bsp/clk \
           bsp/led \
           bsp/delay \
           bsp/beep \
           bsp/gpio \
           bsp/key \
           bsp/exit \
           bsp/int \
           bsp/epittimer    # ← 新增
```

---

## 六、编译与验证

### 6.1 编译烧写

```bash
make clean
make
./imxdownload epit.bin /dev/sdd
```

### 6.2 实验现象

- LED0以500ms周期闪烁
- 完全由定时器中断驱动，主循环可以做其他事情

---

## 七、EPIT配置流程总结

```
┌────────────────────────────────────────────┐
│ 1. 清零CR寄存器                            │
├────────────────────────────────────────────┤
│ 2. 配置CR寄存器                            │
│    - 选择时钟源 (CLKSRC)                   │
│    - 设置分频值 (PRESCALAR)                │
│    - 选择工作模式 (RLD)                    │
│    - 使能比较中断 (OCIEN)                  │
│    - 设置初始值来源 (ENMOD)                │
├────────────────────────────────────────────┤
│ 3. 设置加载值 (LR)                         │
├────────────────────────────────────────────┤
│ 4. 设置比较值 (CMPR)                       │
├────────────────────────────────────────────┤
│ 5. 使能GIC中断 (GIC_EnableIRQ)             │
├────────────────────────────────────────────┤
│ 6. 注册中断服务函数                         │
├────────────────────────────────────────────┤
│ 7. 使能EPIT (CR.EN=1)                      │
└────────────────────────────────────────────┘
```

---

## 八、关键寄存器汇总

| 寄存器 | 偏移 | 功能 |
|--------|------|------|
| EPIT1_CR | 0x00 | 控制寄存器 |
| EPIT1_SR | 0x04 | 状态寄存器 |
| EPIT1_LR | 0x08 | 加载寄存器 |
| EPIT1_CMPR | 0x0C | 比较寄存器 |
| EPIT1_CNR | 0x10 | 计数寄存器 |

**EPIT1基地址：** 见I.MX6ULL参考手册

---

## 相关笔记

- [[17_GPIO中断实验]] — 中断系统基础
- [[19_定时器按键消抖实验]] — 定时器应用
- [[20_高精度延时实验]] — 延时实现

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第18章
- 《I.MX6ULL参考手册》第24章 EPIT
