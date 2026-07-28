---
tags:
  - Linux
  - ARM
  - 裸机开发
  - ADC
  - 模数转换
  - 电压采集
status: 已完成
---

# ADC实验

## 实验目标

学习I.MX6U的**ADC模块**，掌握模拟信号采集方法。

> [!tip] 前置知识
> 本篇基于 [[B4_VSCode+gdbserver图形化调试]] 的内容，假设你已经掌握：
> - C语言编程
> - 寄存器操作

---

## 一、I.MX6U ADC简介

### 1.1 ADC参数

| 参数 | 值 |
|------|-----|
| 分辨率 | 10位 |
| 通道数 | 10个 (ADC1_IN0~IN9) |
| 参考电压 | 3.3V |
| 采样率 | 最高1MHz |

### 1.2 ADC引脚

| 通道 | 引脚 | 功能 |
|------|------|------|
| ADC1_IN0 | GPIO1_IO00 | ADC输入0 |
| ADC1_IN1 | GPIO1_IO01 | ADC输入1 |
| ... | ... | ... |

---

## 二、ADC寄存器

### 2.1 主要寄存器

| 寄存器 | 地址 | 说明 |
|--------|------|------|
| ADC_HC0 | 0x02198000 | 控制寄存器 |
| ADC_HS | 0x02198004 | 状态寄存器 |
| ADC_R0 | 0x0219800C | 数据寄存器 |
| ADC_CFG | 0x02198014 | 配置寄存器 |

### 2.2 HC0寄存器位域

```
  31        8  7    6  5    0
  ┌──────────┬──────┬────────┐
  │ Reserved │ AIE  │  ADCH  │
  └──────────┴──────┴────────┘

  ADCH[5:0] : 通道选择 (0-9)
  AIE[7]    : 中断使能
```

---

## 三、ADC驱动代码

### 3.1 初始化

```c
/* ADC寄存器地址 */
#define ADC_HC0     (0x02198000)
#define ADC_HS      (0x02198004)
#define ADC_R0      (0x0219800C)
#define ADC_CFG     (0x02198014)

/* ADC初始化 */
void adc_init(void)
{
    unsigned int reg;

    /* 使能ADC时钟 */
    reg = readl(CCM_CCGR1);
    reg |= (3 << 16);  // ADC1时钟使能
    writel(reg, CCM_CCGR1);

    /* 配置ADC */
    writel(0x00, ADC_CFG);  // 12位模式，ADCK = IPG_CLK/4
}
```

### 3.2 读取ADC值

```c
/* 读取ADC值 */
unsigned int adc_read(unsigned char channel)
{
    /* 配置通道 */
    writel(channel, ADC_HC0);

    /* 等待转换完成 */
    while (!(readl(ADC_HS) & (1 << 0)))
        ;

    /* 读取结果 */
    return readl(ADC_R0) & 0xFFF;
}
```

### 3.3 主函数

```c
int main(void)
{
    unsigned int adc_value;
    float voltage;

    /* 初始化ADC */
    adc_init();

    while (1) {
        /* 读取通道0 */
        adc_value = adc_read(0);

        /* 计算电压值 */
        voltage = adc_value * 3.3 / 4096.0;

        printf("ADC: %d, Voltage: %.2fV\n", adc_value, voltage);

        delay_ms(1000);
    }

    return 0;
}
```

---

## 四、实验现象

```
ADC: 2048, Voltage: 1.65V
ADC: 1024, Voltage: 0.82V
ADC: 3072, Voltage: 2.47V
```

---

## 相关笔记

- [[76_Linux ADC驱动实验]] - Linux ADC驱动
- [[B4_VSCode+gdbserver图形化调试]] - 图形化调试
