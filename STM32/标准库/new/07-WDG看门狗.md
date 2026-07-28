---
tags:
  - STM32
  - 标准库
  - WDG
  - 看门狗
status: 已完成
---

# 07 - WDG看门狗

## 看门狗简介

### 什么是看门狗

WDG（Watchdog）看门狗可以监控程序的运行状态，当程序因为设计漏洞、硬件故障、电磁干扰等原因出现卡死或跑飞现象时，看门狗能及时复位程序，避免程序陷入长时间的罢工状态，保证系统的可靠性和安全性。

**看门狗本质**：是一个定时器，当指定时间范围内程序没有执行喂狗（重置计数器）操作时，看门狗硬件电路就自动产生复位信号。

### STM32内置两个看门狗

- **独立看门狗（IWDG）**：独立工作，对时间精度要求较低
- **窗口看门狗（WWDG）**：要求看门狗在精确计时窗口起作用（有明确喂狗清零界限）

---

## 独立看门狗（IWDG）

### IWDG框图

```
LSI时钟（40KHz）→ 预分频器 → 计数器 → 重装载寄存器
                        ↓
                    键寄存器（控制）
                        ↓
                    复位信号
```

### IWDG键寄存器

键寄存器本质上是控制寄存器，用于控制硬件电路的工作。

**为什么要用键寄存器**：在可能存在干扰的情况下，通过在整个键寄存器写入特定值来代替控制寄存器写入一位的功能，以降低硬件电路受到干扰的概率。

**常用键值**：
- 0x5555：允许写入预分频器和重装载寄存器
- 0xCCCC：启动看门狗
- 0xAAAA：喂狗（重装载计数器）

### IWDG超时时间计算

**公式**：
```
TIWDG = TLSI × PR预分频系数 × (RL + 1)
其中：TLSI = 1 / FLSI
```

**参数说明**：
- FLSI：LSI时钟频率（40KHz，实际30~60KHz波动）
- PR：预分频系数（/4、/8、/16、/32、/64、/128、/256）
- RL：重装载值（0~4095）

**计算示例**：
- 时钟：40KHz
- 预分频：/64
- 重装载值：1250
- 超时时间：(1/40000) × 64 × 1250 = 2秒

### IWDG配置步骤

```c
// 1. 开启时钟（LSI默认开启）
RCC_LSICmd(ENABLE);
while(RCC_GetFlagStatus(RCC_FLAG_LSIRDY) == RESET);

// 2. 开启IWDG时钟
RCC_APB1PeriphClockCmd(RCC_APB1Periph_IWDG, ENABLE);

// 3. 配置预分频和重装载值
IWDG_WriteAccessCmd(IWDG_WriteAccess_Enable);
IWDG_SetPrescaler(IWDG_Prescaler_64);
IWDG_SetReload(1250);
IWDG_ReloadCounter();

// 4. 启动看门狗
IWDG_Enable();
```

### 喂狗操作

```c
// 定时喂狗（在超时时间之前）
void IWDG_Feed(void)
{
    IWDG_ReloadCounter();
}
```

---

## 窗口看门狗（WWDG）

### WWDG框图

```
APB1时钟 → 预分频器 → 计数器 → 比较器 → 复位信号
                        ↓         ↑
                    窗口寄存器（W[6:0]）
                        ↓
                    早期唤醒中断（EWI）
```

### WWDG工作特性

1. 递减计数器T[6:0]的值小于0x40时，WDG产生复位
2. 递减计数器T[6:0]在窗口W[6:0]外被重新装载时，WDG产生复位
3. 递减计数器T[6:0]等于0x40时可以产生早期唤醒中断（EWI）
4. 定期写入WWDG CR寄存器（喂狗）以避免WWDG复位

### 窗口时间概念

**最早界限**：窗口值W[6:0]
- 如果当前计数值 > 窗口值，喂狗会复位（喂得太频繁）

**最晚界限**：0x40
- 如果当前计数值 < 0x40，喂狗会复位（喂得太晚）

**正确喂狗时机**：窗口值 < 当前计数值 < 0x40

### WWDG超时时间计算

**公式**：
```
TWWDG = TPCLK1 × 4096 × WDGTB预分频系数 × (T[5:0] + 1)
TWIN = TPCLK1 × 4096 × WDGTB预分频系数 × (T[5:0] - W[5:0])
```

**参数说明**：
- TPCLK1：APB1时钟周期（1/36MHz）
- WDGTB：预分频系数（/1、/2、/4、/8）
- T[6:0]：计数器初始值（0x40~0x7F）
- W[6:0]：窗口值（0x00~0x3F）

### WWDG配置步骤

```c
// 1. 开启WWDG时钟
RCC_APB1PeriphClockCmd(RCC_APB1Periph_WWDG, ENABLE);

// 2. 配置预分频和窗口值
WWDG_SetPrescaler(WWDG_Prescaler_8);
WWDG_SetWindowValue(0x50);

// 3. 配置计数器初始值并启动
WWDG_Enable(0x7F);  // 最大值

// 4. 配置早期唤醒中断（可选）
WWDG_EnableIT();
```

### 喂狗操作

```c
// 在窗口范围内喂狗
void WWDG_Feed(void)
{
    // 当前计数值必须在窗口值和0x40之间
    WWDG_SetCounter(0x7F);  // 重装载计数器
}
```

---

## IWDG和WWDG对比

| 特性 | IWDG | WWDG |
|------|------|------|
| 时钟源 | LSI（40KHz） | APB1（36MHz） |
| 计数方式 | 向下计数 | 向下计数 |
| 窗口功能 | 无 | 有 |
| 超时时间 | 较长（秒级） | 较短（毫秒级） |
| 适用场景 | 低精度监控 | 高精度监控 |
| 配置复杂度 | 简单 | 较复杂 |

### 使用建议

- **一般应用**：使用IWDG即可
- **高可靠性要求**：使用WWDG
- **超时时间要求精确**：使用WWDG

---

## 案例实践

### 案例1：独立看门狗

**功能**：使用IWDG监控程序，2秒内必须喂狗

**代码要点**：
```c
// 配置IWDG：2秒超时
IWDG_WriteAccessCmd(IWDG_WriteAccess_Enable);
IWDG_SetPrescaler(IWDG_Prescaler_64);
IWDG_SetReload(1250);
IWDG_ReloadCounter();
IWDG_Enable();

// 主循环中喂狗
while(1)
{
    // 正常程序处理
    Delay_ms(500);
    
    // 喂狗（必须在2秒内执行）
    IWDG_ReloadCounter();
}
```

### 案例2：窗口看门狗

**功能**：使用WWDG监控程序，在指定时间窗口内喂狗

**代码要点**：
```c
// 配置WWDG
RCC_APB1PeriphClockCmd(RCC_APB1Periph_WWDG, ENABLE);
WWDG_SetPrescaler(WWDG_Prescaler_8);
WWDG_SetWindowValue(0x50);
WWDG_Enable(0x7F);

// 主循环中喂狗
while(1)
{
    // 正常程序处理
    Delay_ms(100);
    
    // 喂狗（必须在窗口范围内）
    // 当前计数值必须在0x50和0x40之间
    if(WWDG_GetCounter() > 0x50)
    {
        WWDG_SetCounter(0x7F);
    }
}
```

---

## 注意事项

1. **看门狗一旦启动，无法停止**（只能通过复位）
2. **喂狗时机要准确**：太早或太晚都会复位
3. **中断服务程序中也要喂狗**：防止中断导致主循环无法喂狗
4. **WWDG窗口值必须大于0x40**：否则无法正常工作

---

## 相关笔记

- [[01-中断与NVIC]]
- [[08-PWR电源控制与PWM]]
