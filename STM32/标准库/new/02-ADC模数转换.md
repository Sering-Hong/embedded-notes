---
tags:
  - STM32
  - 标准库
  - ADC
  - 模数转换
status: 已完成
---

# 02 - ADC模数转换

## ADC简介

### 什么是ADC

ADC（Analog-Digital Converter）模拟-数字转换器，可以将引脚上连续变化的模拟电压转换为内存中存储的数字变量，建立模拟电路到数字电路的桥梁。

### STM32F103C8T6 ADC资源

- ADC1、ADC2，10个外部输入通道
- 12位分辨率（0~4095）
- 转换时间：1μs（1MHz）
- 输入电压范围：0~3.3V

### ADC基本原理

**逐次逼近型ADC工作原理**：
1. 从高位到低位依次判断是1还是0
2. 通过DAC输出电压与输入电压比较
3. 经过12次比较（12位ADC）得到近似值

**VREF参考电压**：用于比较的基准电压，一般为3.3V

---

## ADC框图分析

### 主要组件

```
模拟输入通道（18个）→ 模拟多路开关 → 模数转换器 → 数据寄存器
                                    ↑
                              触发信号（软件/硬件）
                                    ↑
                              ADCCLK（时钟）
```

### 关键参数

**通道组**：
- 规则组（常规事件）：最多16个通道
- 注入组（突发事件）：最多4个通道

**触发源**：
- 软件触发：调用代码启动转换
- 硬件触发：EXTI_11、EXTI_15等

**数据寄存器**：
- 规则组数据寄存器：16位（只使用低12位）
- 注入组数据寄存器：4个，每个16位

---

## ADC转换模式

### 规则组的四种转换模式

| 模式 | 说明 | 特点 |
|------|------|------|
| 单次转换，非扫描 | 只转换序列1的通道 | 简单，适合单通道 |
| 连续转换，非扫描 | 持续转换序列1的通道 | 自动连续，适合单通道监控 |
| 单次转换，扫描 | 转换所有配置的通道 | 适合多通道采集 |
| 连续转换，扫描 | 持续转换所有通道 | 适合多通道连续监控 |

### 扫描模式数据覆盖问题

**问题**：规则组只有一个数据寄存器，多通道扫描时会被覆盖

**解决方案**：使用DMA将数据及时搬运到内存数组

---

## ADC配置步骤

### 基本配置流程

1. 开启ADC和GPIO时钟
2. 配置GPIO为模拟输入模式
3. 配置ADC_InitTypeDef结构体
4. 配置通道和采样时间
5. 校准ADC
6. 使能ADC

### 关键配置代码

```c
// 1. 开启时钟
RCC_APB2PeriphClockCmd(RCC_APB2Periph_ADC1 | RCC_APB2Periph_GPIOA, ENABLE);

// 2. 配置GPIO（模拟输入）
GPIO_InitTypeDef GPIO_InitStructure;
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_0;
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AIN;  // 模拟输入
GPIO_Init(GPIOA, &GPIO_InitStructure);

// 3. 配置ADC
ADC_InitTypeDef ADC_InitStructure;
ADC_InitStructure.ADC_Mode = ADC_Mode_Independent;  // 独立模式
ADC_InitStructure.ADC_ScanConvMode = DISABLE;       // 非扫描
ADC_InitStructure.ADC_ContinuousConvMode = DISABLE; // 单次转换
ADC_InitStructure.ADC_ExternalTrigConv = ADC_ExternalTrigConv_None;  // 软件触发
ADC_InitStructure.ADC_DataAlign = ADC_DataAlign_Right;  // 右对齐
ADC_InitStructure.ADC_NbrOfChannel = 1;  // 1个通道
ADC_Init(ADC1, &ADC_InitStructure);

// 4. 配置通道和采样时间
ADC_RegularChannelConfig(ADC1, ADC_Channel_0, 1, ADC_SampleTime_239Cycles5);

// 5. 校准
ADC_Cmd(ADC1, ENABLE);
ADC_ResetCalibration(ADC1);
while(ADC_GetResetCalibrationStatus(ADC1));
ADC_StartCalibration(ADC1);
while(ADC_GetCalibrationStatus(ADC1));

// 6. 软件触发转换
ADC_SoftwareStartConvCmd(ADC1, ENABLE);
```

### 读取转换结果

```c
// 等待转换完成
while(!ADC_GetFlagStatus(ADC1, ADC_FLAG_EOC));

// 读取结果
uint16_t adc_value = ADC_GetConversionValue(ADC1);

// 计算电压（参考电压3.3V）
float voltage = (float)adc_value / 4095 * 3.3;
```

---

## 硬件电路设计

### 常用外围电路

**1. 电位器产生可调电压**
- 使用滑动变阻器分压
- 注意阻值不要太小

**2. 传感器输出电压电路**
- 光敏电阻、热敏电阻等可变电阻
- 串联固定电阻分压

**3. 电压转换电路**
- 用于测量高于3.3V的电压
- 使用电阻分压降压

### 注意事项

- 输入电压不能超过3.3V，否则会损坏ADC
- 建议使用运放进行信号调理
- 高频信号需要加滤波电路

---

## 案例实践

### 案例1：单通道ADC读取

**功能**：读取电位器电压并在OLED显示

**硬件连接**：
- 电位器输出 → PA0（ADC1_IN0）
- OLED → I2C接口

**代码要点**：
```c
// 主循环中读取
while(1)
{
    ADC_SoftwareStartConvCmd(ADC1, ENABLE);
    while(!ADC_GetFlagStatus(ADC1, ADC_FLAG_EOC));
    
    uint16_t adc_value = ADC_GetConversionValue(ADC1);
    float voltage = (float)adc_value / 4095 * 3.3;
    
    // 显示到OLED
    OLED_ShowFloatNum(1, 7, voltage, 2);
    
    Delay_ms(100);
}
```

### 案例2：多通道ADC扫描

**功能**：同时采集多个传感器数据（需要配合DMA）

**配置要点**：
```c
// 配置多个通道
ADC_RegularChannelConfig(ADC1, ADC_Channel_0, 1, ADC_SampleTime_239Cycles5);
ADC_RegularChannelConfig(ADC1, ADC_Channel_1, 2, ADC_SampleTime_239Cycles5);
ADC_RegularChannelConfig(ADC1, ADC_Channel_4, 3, ADC_SampleTime_239Cycles5);

// 开启扫描模式
ADC_InitStructure.ADC_ScanConvMode = ENABLE;
ADC_InitStructure.ADC_NbrOfChannel = 3;

// 配置DMA
ADC_DMACmd(ADC1, ENABLE);
```

---

## 相关笔记

- [[03-DMA直接存储器存取]]
- [[01-中断与NVIC]]
