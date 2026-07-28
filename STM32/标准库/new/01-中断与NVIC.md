---
tags:
  - STM32
  - 标准库
  - 中断
  - NVIC
  - EXTI
  - TIM
status: 已完成
---

# 01 - 中断与NVIC

## 中断系统概述

### 什么是中断

**中断**：在主程序运行过程中，出现了特定的中断触发条件（中断源），使得CPU暂停当前正在运行的程序，转而去处理中断程序，处理完成后又返回原来被暂停的位置继续运行。

**中断的优势**：
- 提高CPU效率，避免轮询等待
- 能够及时响应突发事件
- 支持多任务并发处理

**相关概念**：
- **中断优先级**：当有多个中断源同时申请中断时，CPU会根据中断源的轻重缓急进行裁决
- **中断嵌套**：当一个中断程序正在运行时，又有新的更高优先级的中断源申请中断

### STM32的中断资源

STM32F103C8T6提供：
- 68个可屏蔽中断通道（中断源）
- 包含EXTI、TIM、ADC、USART、SPI、I2C、RTC等多个外设
- NVIC（嵌套向量中断控制器）统一管理中断

**中断向量表**：由于硬件限制，中断跳转只能跳到固定位置，编译器会自动添加跳转指令到中断函数。

---

## NVIC中断优先级管理

### NVIC简介

NVIC（Nested Vectored Interrupt Controller）是内核外设，用于管理中断的优先级和使能。

**主要功能**：
- 管理中断的使能和禁用
- 设置中断优先级
- 处理中断嵌套

### 优先级分组

NVIC的中断优先级由优先级寄存器的4位（0~15）决定，这4位可以进行切分：

| 分组方式 | 抢占优先级 | 响应优先级 | 说明 |
|---------|-----------|-----------|------|
| Group0 | 0位 | 4位 | 0级抢占，16级响应 |
| Group1 | 1位 | 3位 | 2级抢占，8级响应 |
| Group2 | 2位 | 2位 | 4级抢占，4级响应 |
| Group3 | 3位 | 1位 | 8级抢占，2级响应 |
| Group4 | 4位 | 0位 | 16级抢占，0级响应 |

**抢占优先级**：决定是否可以中断嵌套
**响应优先级**：决定多个中断同时到来时的响应顺序

### NVIC配置步骤

1. 设置中断分组（整个系统只需设置一次）
2. 初始化 NVIC_InitTypeDef 结构体
3. 配置抢占优先级和响应优先级
4. 使能中断通道

---

## EXTI外部中断

### EXTI简介

EXTI（External Interrupt）外部中断可以监测指定GPIO口的电平信号，当其指定的GPIO口产生电平变化时，EXTI将立即向NVIC发出中断申请。

**支持的触发方式**：
- 上升沿触发
- 下降沿触发
- 双边沿触发
- 软件触发

**支持的GPIO口**：所有GPIO口，但相同的Pin不能同时触发中断

**通道数**：16个GPIO_Pin，外加PVD输出、RTC闹钟、USB唤醒、以太网唤醒

### EXTI基本结构

```
GPIO引脚 → AFIO数据选择器 → EXTI通道 → NVIC中断输出
                ↓
           事件输出（触发其他外设）
```

**AFIO复用IO口电路**：用于引脚复用功能的选择和重定义

### EXTI配置步骤

1. 开启GPIO时钟和AFIO时钟
2. 配置GPIO为输入模式
3. 连接 EXTI_Line 到 GPIO_Pin
4. 配置 EXTI_InitTypeDef 结构体
5. 使能 NVIC 中断通道

---

## TIM定时器中断

### TIM简介

TIM（Timer）定时器可以对输入的时钟进行计数，并在计数值达到设定值时触发中断。是STM32中功能最强大、结构最复杂的外设。

**STM32F103C8T6定时器资源**：
- TIM1（高级定时器）
- TIM2、TIM3、TIM4（通用定时器）

### 定时器类型对比

| 类型 | 计数方式 | 时钟源 | 功能 |
|------|---------|--------|------|
| 基本定时器 | 向上计数 | 内部时钟 | 定时中断 |
| 通用定时器 | 向上/向下/中央对齐 | 内部/外部时钟 | 定时、输入捕获、输出比较、编码器 |
| 高级定时器 | 向上/向下/中央对齐 | 内部/外部时钟 | 通用定时器功能 + 互补输出、死区生成 |

### 时基单元

**核心组件**：
- 预分频器（PSC）：16位，分频系数0~65535
- 计数器（CNT）：16位
- 自动重装载寄存器（ARR）：16位

**关键公式**：
```
计数器计数频率：CK_CNT = CK_PSC / (PSC + 1)
定时器溢出频率：CK_CNT_OV = CK_CNT / (ARR + 1)
```

### 定时器中断配置步骤

1. 开启定时器时钟
2. 配置时基单元（PSC、ARR）
3. 配置 NVIC_InitTypeDef 结构体
4. 使能更新中断
5. 启动定时器

---

## RCC时钟树

### 时钟源

**内部时钟**：
- HSI：内部8MHz高速RC振荡器
- LSI：内部40KHz低速RC振荡器（看门狗时钟）

**外部时钟**：
- HSE：外部4~16MHz高速晶振（一般接8MHz）
- LSE：外部32.768KHz低速晶振（RTC时钟）

### 时钟配置

**启动过程**：
1. 以内部时钟8MHz启动
2. 启动外部时钟
3. 进入PLL锁相环进行倍频（8MHz × 9 = 72MHz）

**CSS（时钟安全系统）**：当外部时钟失效时，自动切换到内部时钟

### 时钟分配

- SYSCLK：系统时钟，最高72MHz
- HCLK：AHB总线时钟
- PCLK1：APB1总线时钟，最高36MHz
- PCLK2：APB2总线时钟，最高72MHz

---

## 案例实践

### 案例1：外部中断计次

**功能**：使用外部中断对射式红外传感器进行计次

**硬件连接**：
- 传感器输出 → PA0（EXTI0）

**代码要点**：
```c
// 1. 开启时钟
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA | RCC_APB2Periph_AFIO, ENABLE);

// 2. 配置GPIO
GPIO_InitTypeDef GPIO_InitStructure;
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_0;
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;  // 上拉输入
GPIO_Init(GPIOA, &GPIO_InitStructure);

// 3. 配置EXTI
GPIO_EXTILineConfig(GPIO_PortSourceGPIOA, GPIO_PinSource0);

EXTI_InitTypeDef EXTI_InitStructure;
EXTI_InitStructure.EXTI_Line = EXTI_Line0;
EXTI_InitStructure.EXTI_Mode = EXTI_Mode_Interrupt;
EXTI_InitStructure.EXTI_Trigger = EXTI_Trigger_Falling;  // 下降沿触发
EXTI_InitStructure.EXTI_LineCmd = ENABLE;
EXTI_Init(&EXTI_InitStructure);

// 4. 配置NVIC
NVIC_InitTypeDef NVIC_InitStructure;
NVIC_InitStructure.NVIC_IRQChannel = EXTI0_IRQn;
NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 2;
NVIC_InitStructure.NVIC_IRQChannelSubPriority = 0;
NVIC_InitStructure.NVIC_IRQChannelCmd = ENABLE;
NVIC_Init(&NVIC_InitStructure);
```

### 案例2：定时器中断

**功能**：使用TIM2产生1秒定时中断，控制LED闪烁

**代码要点**：
```c
// 1. 开启时钟
RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM2, ENABLE);

// 2. 配置时基单元
TIM_TimeBaseInitTypeDef TIM_TimeBaseStructure;
TIM_TimeBaseStructure.TIM_Period = 9999;        // ARR
TIM_TimeBaseStructure.TIM_Prescaler = 7199;     // PSC
TIM_TimeBaseStructure.TIM_ClockDivision = TIM_CKD_DIV1;
TIM_TimeBaseStructure.TIM_CounterMode = TIM_CounterMode_Up;
TIM_TimeBaseInit(TIM2, &TIM_TimeBaseStructure);

// 3. 配置中断
TIM_ITConfig(TIM2, TIM_IT_Update, ENABLE);

// 4. 配置NVIC
NVIC_InitTypeDef NVIC_InitStructure;
NVIC_InitStructure.NVIC_IRQChannel = TIM2_IRQn;
NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 1;
NVIC_InitStructure.NVIC_IRQChannelSubPriority = 0;
NVIC_InitStructure.NVIC_IRQChannelCmd = ENABLE;
NVIC_Init(&NVIC_InitStructure);

// 5. 启动定时器
TIM_Cmd(TIM2, ENABLE);
```

---

## 相关笔记

- [[02-ADC模数转换]]
- [[03-DMA直接存储器存取]]
- [[08-PWR电源控制与PWM]]
