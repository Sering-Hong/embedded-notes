---
tags:
  - Linux
  - ARM
  - 裸机开发
  - PWM
  - LCD背光
status: 已完成
---

# LCD背光调节实验

## 实验目标

学习**PWM**驱动LCD背光，实现屏幕亮度调节。

> [!tip] 前置知识
> 本篇基于 [[24_RGBLCD显示实验]] 的内容，假设你已经掌握：
> - LCD显示
> - GPIO输出

---

## 一、PWM简介

### 1.1 什么是PWM？

PWM = **Pulse Width Modulation**（脉冲宽度调制）

```
占空比 50%:
┌──┐  ┌──┐  ┌──┐  ┌──┐
│  │  │  │  │  │  │  │
┘  └──┘  └──┘  └──┘  └──

占空比 75%:
┌───┐ ┌───┐ ┌───┐ ┌───┐
│   │ │   │ │   │ │   │
┘   └─┘   └─┘   └─┘   └─

占空比 25%:
┌┐  ┌┐  ┌┐  ┌┐  ┌┐  ┌┐  ┌┐  ┌┐
││  ││  ││  ││  ││  ││  ││  ││
┘└──┘└──┘└──┘└──┘└──┘└──┘└──┘└──
```

### 1.2 PWM关键参数

| 参数 | 说明 | 影响 |
|------|------|------|
| **频率** | 1秒内开关次数 | 闪烁感（越高越平滑） |
| **占空比** | 高电平时间/周期 | **亮度**（越大越亮） |

### 1.3 PWM控制背光原理

```
LCD背光控制：
  PWM高电平 → 背光亮
  PWM低电平 → 背光灭

当PWM频率足够高（>100Hz），人眼感觉不到闪烁
占空比越大 → 亮的时间越长 → 感觉越亮
```

---

## 二、I.MX6U PWM

### 2.1 PWM特性

| 特性 | 说明 |
|------|------|
| PWM数量 | 8路（PWM1~PWM8） |
| 计数器 | 16位 |
| 时钟源 | ipg_clk (66MHz) |
| 分频器 | 12位（1~4096分频） |
| FIFO | 4×16位 |

### 2.2 PWM结构

```
时钟源 (66MHz)
    │
    ▼
┌─────────┐
│ 12位分频器 │
└────┬────┘
     │
     ▼
┌─────────┐
│ 16位计数器 │ ──→ 与周期寄存器比较 → 重置
└────┬────┘
     │
     ▼
┌─────────┐
│ 采样比较   │ ──→ 与采样寄存器比较 → 翻转输出
└────┬────┘
     │
     ▼
   PWM输出
```

### 2.3 PWM频率和占空比计算

**频率计算：**
```
PWM频率 = 时钟源 / (分频值 × (周期寄存器 + 1))

示例：
时钟源 = 66MHz
分频值 = 66 (PRESCALER=65)
周期寄存器 = 1000 (PWMPR=999)

PWM频率 = 66,000,000 / (66 × 1000) = 1000Hz
```

**占空比计算：**
```
占空比 = 采样寄存器 / (周期寄存器 + 1) × 100%

示例：
采样寄存器 = 500 (PWMSAR=500)
周期寄存器 = 1000 (PWMPR=999)

占空比 = 500 / 1000 × 100% = 50%
```

---

## 三、PWM寄存器

### 3.1 PWMCR（控制寄存器）

| 位域 | 名称 | 功能 | 设置 |
|------|------|------|------|
| bit27:26 | FWM | FIFO水位线 | 0 |
| bit25 | STOPEN | 停止模式 | 1（关闭） |
| bit19:18 | POUTC | 输出模式 | 0（先高后低） |
| bit17:16 | CLKSRC | 时钟源 | 1（ipg_clk） |
| bit15:4 | PRESCALER | 分频值 | 0~4095 |
| bit3 | SWR | 软复位 | 写1复位 |
| bit2:1 | REPEAT | 重复次数 | 0（1次） |
| bit0 | EN | 使能 | 1 |

### 3.2 PWMPR（周期寄存器）

| 位域 | 名称 | 功能 |
|------|------|------|
| bit15:0 | PERIOD | 周期值 |

### 3.3 PWMSAR（采样寄存器）

| 位域 | 名称 | 功能 |
|------|------|------|
| bit15:0 | SAMPLE | 采样值（占空比） |

### 3.4 PWMSR（状态寄存器）

| 位 | 名称 | 功能 |
|----|------|------|
| bit6 | FWE | FIFO写错误 |
| bit2:0 | FIFOAV | FIFO可用数据数 |

---

## 四、代码实现

### 4.1 PWM驱动

```c
/*
 * @description : PWM初始化
 * @param - freq: PWM频率（Hz）
 * @param - duty: 占空比（0~100）
 */
void pwm_init(unsigned int freq, unsigned int duty)
{
    unsigned int period;
    unsigned int sample;

    // 1. 初始化IO（GPIO1_IO8复用为PWM1_OUT）
    IOMUXC_SetPinMux(IOMUXC_GPIO1_IO08_PWM1_OUT, 0);
    IOMUXC_SetPinConfig(IOMUXC_GPIO1_IO08_PWM1_OUT, 0x10B0);

    // 2. 软复位PWM
    PWM1->PWMCR |= (1 << 3);
    while(PWM1->PWMCR & (1 << 3));  // 等待复位完成

    // 3. 配置PWMCR
    //   CLKSRC = 1 (ipg_clk = 66MHz)
    //   PRESCALER = 65 (66分频)
    //   POUTC = 0 (先高后低)
    //   REPEAT = 0
    PWM1->PWMCR = (0 << 26) |    // FWM=0
                  (1 << 25) |    // 停止模式关闭
                  (0 << 18) |    // 先高后低
                  (1 << 16) |    // ipg_clk
                  (65 << 4) |    // 66分频
                  (0 << 1);      // 重复1次

    // 4. 计算周期和采样值
    //   PWM时钟 = 66MHz / 66 = 1MHz
    //   周期 = 1MHz / freq - 1
    period = 1000000 / freq - 1;
    sample = period * duty / 100;

    // 5. 设置周期和占空比
    PWM1->PWMPR = period;
    PWM1->PWMSAR = sample;

    // 6. 使能PWM
    PWM1->PWMCR |= (1 << 0);
}

/*
 * @description : 设置PWM占空比
 */
void pwm_setduty(unsigned int duty)
{
    unsigned int period = PWM1->PWMPR;
    unsigned int sample = period * duty / 100;
    PWM1->PWMSAR = sample;
}
```

### 4.2 背光控制

```c
/*
 * @description : LCD背光初始化
 */
void lcd_backlight_init(void)
{
    // PWM频率1KHz，初始占空比50%
    pwm_init(1000, 50);
}

/*
 * @description : 设置背光亮度
 * @param - brightness: 亮度（0~100）
 */
void lcd_set_brightness(unsigned int brightness)
{
    if(brightness > 100) brightness = 100;
    pwm_setduty(brightness);
}
```

### 4.3 主程序

```c
#include "bsp_clk.h"
#include "bsp_delay.h"
#include "bsp_led.h"
#include "bsp_lcd.h"
#include "bsp_pwm.h"
#include "stdio.h"

int main(void)
{
    int brightness = 0;
    int direction = 1;

    int_init();
    imx6u_clkinit();
    delay_init();
    clk_enable();
    led_init();
    lcd_init();
    lcd_backlight_init();  // 初始化背光PWM

    lcd_clear(WHITE);

    while(1) {
        // 呼吸灯效果
        lcd_set_brightness(brightness);
        brightness += direction * 5;

        if(brightness >= 100) direction = -1;
        if(brightness <= 0) direction = 1;

        printf("亮度: %d%%\r\n", brightness);
        delayms(50);
    }

    return 0;
}
```

---

## 五、亮度控制示例

### 5.1 亮度等级

| 亮度 | 占空比 | 效果 |
|------|--------|------|
| 0% | 0 | 全黑 |
| 25% | 25% | 暗 |
| 50% | 50% | 中等 |
| 75% | 75% | 亮 |
| 100% | 100% | 最亮 |

### 5.2 呼吸灯效果

```c
// 渐亮
for(int i = 0; i <= 100; i++) {
    lcd_set_brightness(i);
    delayms(20);
}

// 渐暗
for(int i = 100; i >= 0; i--) {
    lcd_set_brightness(i);
    delayms(20);
}
```

---

## 六、Makefile修改

```makefile
TARGET ?= backlight

INCDIRS := imx6ul \
           bsp/clk \
           # ... 其他目录
           bsp/pwm         # ← 新增

SRCDIRS := project \
           bsp/clk \
           # ... 其他目录
           bsp/pwm         # ← 新增
```

---

## 七、编译与验证

```bash
make clean
make
./imxdownload backlight.bin /dev/sdd
```

**实验现象：**
- LCD背光亮度周期性变化
- 实现呼吸灯效果

---

## 八、关键寄存器汇总

| 寄存器 | 偏移 | 功能 |
|--------|------|------|
| PWMCR | 0x00 | 控制寄存器 |
| PWMSR | 0x04 | 状态寄存器 |
| PWMIR | 0x08 | 中断寄存器 |
| PWMSAR | 0x0C | 采样寄存器 |
| PWMPR | 0x10 | 周期寄存器 |
| PWMCNR | 0x14 | 计数寄存器 |

---

## 相关笔记

- [[24_RGBLCD显示实验]] — LCD显示
- [[73_Linux PWM驱动实验]] — Linux PWM

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第29章
- 《I.MX6ULL参考手册》第40章 PWM
