---
tags:
  - STM32
  - 标准库
  - PWR
  - 电源控制
  - PWM
  - 低功耗
status: 已完成
---

# 08 - PWR电源控制与PWM

## PWR电源控制

### PWR简介

PWR（Power Control）电源控制负责管理STM32内部的电源供电部分，可以实现可编程电压监测器和低功耗模式的功能。

**主要功能**：
- 可编程电压监测器（PVD）：监控VDD电源电压
- 低功耗模式：降低STM32功耗，延长设备使用时间

### 电源框图

```
VDD（3.3V）→ 电压调节器 → 1.8V核心供电
                ↓
            PVD电压监测
                ↓
            低功耗模式控制
```

### 电压监测

**上电复位和掉电复位**：当VDD或VDDA电压过低时，内部电路直接产生复位

**PVD可编程电压监测器**：
- 可以指定电压阈值
- 当电压低于阈值时触发中断
- 用于执行紧急关闭任务

---

## 低功耗模式

### 模式对比

| 模式 | 功耗 | 唤醒方式 | 数据保持 | 程序恢复 |
|------|------|---------|---------|---------|
| 睡眠模式 | 中等 | 任意中断 | 保持 | 从暂停处继续 |
| 停止模式 | 较低 | EXTI中断 | 保持 | 从暂停处继续 |
| 待机模式 | 最低 | WKUP/RTC/NRST | 丢失 | 从头开始 |

### 睡眠模式

**特点**：
- 执行完WFI/WFE指令后进入
- 所有的I/O引脚保持运行模式时的状态
- 可被任意NVIC响应的中断唤醒

**唤醒方式**：
- WFI指令：可被任意中断唤醒
- WFE指令：可被唤醒事件唤醒

### 停止模式

**特点**：
- 1.8V供电区域的所有时钟都被停止
- PLL、HSI和HSE被禁止
- SRAM和寄存器内容被保留
- 所有的I/O引脚保持运行模式时的状态

**唤醒方式**：
- WFI指令：可被任意EXTI中断唤醒
- WFE指令：可被任意EXTI事件唤醒

**注意事项**：
- 唤醒后HSI被选为系统时钟
- 需要重新配置主频

### 待机模式

**特点**：
- 整个1.8V供电区域被断电
- PLL、HSI和HSE也被断电
- SRAM和寄存器内容丢失
- 所有的I/O引脚变为高阻态

**唤醒方式**：
- WKUP引脚的上升沿
- RTC闹钟事件的上升沿
- NRST引脚上外部复位
- IWDG复位

### 低功耗模式配置

```c
// 进入睡眠模式
PWR_EnterSleepMode(PWR_Regulator_ON, PWR_SLEEPEntry_WFI);

// 进入停止模式
PWR_EnterSTOPMode(PWR_Regulator_LowPower, PWR_STOPEntry_WFI);

// 进入待机模式
PWR_EnterSTANDBYMode();
```

### 停止模式唤醒后配置

```c
// 从停止模式唤醒后，需要重新配置时钟
void SystemClock_Config(void)
{
    // 启动HSE
    RCC_HSEConfig(RCC_HSE_ON);
    while(RCC_GetFlagStatus(RCC_FLAG_HSERDY) == RESET);
    
    // 配置PLL
    RCC_PLLConfig(RCC_PLLSource_HSE_Div1, RCC_PLLMul_9);
    RCC_PLLCmd(ENABLE);
    while(RCC_GetFlagStatus(RCC_FLAG_PLLRDY) == RESET);
    
    // 选择PLL作为系统时钟
    RCC_SYSCLKConfig(RCC_SYSCLKSource_PLLCLK);
    while(RCC_GetSYSCLKSource() != 0x08);
}
```

---

## TIM输出比较（PWM）

### 输出比较简介

OC（Output Compare）输出比较可以用来输出PWM波形，常用于驱动电机、LED调光等。

**主要功能**：
- 通过比较CNT与CCR寄存器值的关系，对输出电平进行置1、置0或翻转
- 用于输出一定频率和占空比的PWM波形

### PWM简介

PWM（Pulse Width Modulation）脉冲宽度调制，在具有惯性的系统中，可以通过对一系列脉冲的宽度进行调制，来等效地获得所需要的模拟参量。

**PWM参数**：
- 频率：1/Ts
- 占空比：Ton/Ts
- 分辨率：占空比变化步距

### 输出比较通道结构

```
CNT计数器 → 比较CCR → 输出模式控制器 → OC1REF → 极性选择 → 输出使能 → IO输出
```

### 输出模式控制器

**8种模式**：
1. 冻结模式：输出停止，高低电平不变
2. 匹配时设置有效电平
3. 匹配时设置无效电平
4. 匹配时电平翻转
5. 强制为有效电平
6. 强制为无效电平
7. PWM模式1：频率和占空比都可调
8. PWM模式2：频率和占空比都可调（与模式1取反）

### PWM产生原理

**PWM频率计算**：
```
Freq = CK_PSC / (PSC + 1) / (ARR + 1)
```

**PWM占空比计算**：
```
Duty = CCR / (ARR + 1)
```

**PWM分辨率计算**：
```
Reso = 1 / (ARR + 1)
```

### PWM配置步骤

```c
// 1. 开启定时器时钟
RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM2, ENABLE);

// 2. 配置时基单元
TIM_TimeBaseInitTypeDef TIM_TimeBaseStructure;
TIM_TimeBaseStructure.TIM_Period = 999;         // ARR
TIM_TimeBaseStructure.TIM_Prescaler = 71;       // PSC
TIM_TimeBaseStructure.TIM_ClockDivision = TIM_CKD_DIV1;
TIM_TimeBaseStructure.TIM_CounterMode = TIM_CounterMode_Up;
TIM_TimeBaseInit(TIM2, &TIM_TimeBaseStructure);

// 3. 配置输出比较
TIM_OCInitTypeDef TIM_OCInitStructure;
TIM_OCInitStructure.TIM_OCMode = TIM_OCMode_PWM1;  // PWM模式1
TIM_OCInitStructure.TIM_OutputState = TIM_OutputState_Enable;
TIM_OCInitStructure.TIM_Pulse = 500;  // CCR值
TIM_OCInitStructure.TIM_OCPolarity = TIM_OCPolarity_High;
TIM_OC1Init(TIM2, &TIM_OCInitStructure);

// 4. 使能预装载
TIM_OC1PreloadConfig(TIM2, TIM_OCPreload_Enable);

// 5. 启动定时器
TIM_Cmd(TIM2, ENABLE);
```

### 修改占空比

```c
// 动态修改CCR值
void PWM_SetDuty(uint16_t duty)
{
    TIM_SetCompare1(TIM2, duty);
}
```

---

## TIM输入捕获

### 输入捕获简介

IC（Input Capture）输入捕获模式下，当通道输入引脚出现指定电平跳变时，当前CNT的值将被锁存到CCR中，可用于测量PWM波形的频率、占空比等参数。

### 频率测量方法

**测频法**：在闸门时间T内，对上升沿计次，得到N，则频率f = N/T
- 适合高频信号

**测周法**：两个上升沿内，以标准频率fc定时器计次，得到N，则频率f = fc/N
- 适合低频信号

**中界频率**：测频法与测周法误差相等的频率点

### 输入捕获配置

```c
// 1. 配置输入捕获
TIM_ICInitTypeDef TIM_ICInitStructure;
TIM_ICInitStructure.TIM_Channel = TIM_Channel_1;
TIM_ICInitStructure.TIM_ICPolarity = TIM_ICPolarity_Rising;  // 上升沿捕获
TIM_ICInitStructure.TIM_ICSelection = TIM_ICSelection_DirectTI;
TIM_ICInitStructure.TIM_ICPrescaler = TIM_ICPSC_DIV1;
TIM_ICInitStructure.TIM_ICFilter = 0x00;
TIM_IC1Config(TIM2, &TIM_ICInitStructure);

// 2. 使能捕获中断
TIM_ITConfig(TIM2, TIM_IT_CC1, ENABLE);

// 3. 启动定时器
TIM_Cmd(TIM2, ENABLE);
```

### 读取频率

```c
// 中断服务函数中读取
void TIM2_IRQHandler(void)
{
    if(TIM_GetITStatus(TIM2, TIM_IT_CC1) != RESET)
    {
        uint16_t capture = TIM_GetCapture1(TIM2);
        // 计算频率：freq = 72MHz / (PSC+1) / capture
        TIM_ClearITPendingBit(TIM2, TIM_IT_CC1);
    }
}
```

---

## 编码器接口

### 编码器简介

编码器接口可接收增量（正交）编码器的信号，根据编码器旋转产生的正交信号脉冲，自动控制CNT自增或自减，从而指示编码器的位置、旋转方向和旋转速度。

### 正交编码器

**工作原理**：
- 产生两路方波（A相和B相）
- 方波频率代表速度
- 二者相位比较得到方向

**计数规则**：
- A相上升沿：如果B相为低，CNT自增；如果B相为高，CNT自减
- A相下降沿：如果B相为高，CNT自增；如果B相为低，CNT自减
- B相上升沿：如果A相为高，CNT自增；如果A相为低，CNT自减
- B相下降沿：如果A相为低，CNT自增；如果A相为高，CNT自减

### 编码器配置

```c
// 配置编码器接口
TIM_EncoderInterfaceConfig(TIM2, TIM_EncoderMode_TI12, 
                           TIM_ICPolarity_Rising, TIM_ICPolarity_Rising);

// 读取计数值
int16_t speed = TIM_GetCounter(TIM2);
```

---

## 案例实践

### 案例1：PWM驱动LED呼吸灯

**功能**：使用PWM控制LED亮度渐变

**代码要点**：
```c
// 配置PWM（1KHz，50%初始占空比）
TIM_TimeBaseInitTypeDef TIM_TimeBaseStructure;
TIM_TimeBaseStructure.TIM_Period = 999;
TIM_TimeBaseStructure.TIM_Prescaler = 71;
TIM_TimeBaseInit(TIM2, &TIM_TimeBaseStructure);

TIM_OCInitTypeDef TIM_OCInitStructure;
TIM_OCInitStructure.TIM_OCMode = TIM_OCMode_PWM1;
TIM_OCInitStructure.TIM_OutputState = TIM_OutputState_Enable;
TIM_OCInitStructure.TIM_Pulse = 500;
TIM_OC1Init(TIM2, &TIM_OCInitStructure);
TIM_Cmd(TIM2, ENABLE);

// 主循环中渐变
while(1)
{
    for(int i = 0; i <= 999; i++)
    {
        TIM_SetCompare1(TIM2, i);
        Delay_ms(1);
    }
    for(int i = 999; i >= 0; i--)
    {
        TIM_SetCompare1(TIM2, i);
        Delay_ms(1);
    }
}
```

### 案例2：PWM驱动舵机

**功能**：使用PWM控制舵机角度

**舵机参数**：
- 输入PWM信号要求：周期为20ms，高电平宽度为0.5ms~2.5ms
- 角度范围：0°~180°

**代码要点**：
```c
// 配置PWM（50Hz）
TIM_TimeBaseInitTypeDef TIM_TimeBaseStructure;
TIM_TimeBaseStructure.TIM_Period = 19999;  // 20ms
TIM_TimeBaseStructure.TIM_Prescaler = 71;  // 1MHz
TIM_TimeBaseInit(TIM2, &TIM_TimeBaseStructure);

// 设置舵机角度
void Servo_SetAngle(uint8_t angle)
{
    // 角度0°~180°对应脉宽0.5ms~2.5ms
    uint16_t pulse = 500 + angle * 2000 / 180;
    TIM_SetCompare1(TIM2, pulse);
}
```

### 案例3：编码器接口测速

**功能**：使用编码器接口测量电机转速

**代码要点**：
```c
// 配置编码器
TIM_EncoderInterfaceConfig(TIM2, TIM_EncoderMode_TI12, 
                           TIM_ICPolarity_Rising, TIM_ICPolarity_Rising);

// 定时读取速度（100ms）
void TIM3_IRQHandler(void)
{
    if(TIM_GetITStatus(TIM3, TIM_IT_Update) != RESET)
    {
        int16_t speed = TIM_GetCounter(TIM2);
        TIM_SetCounter(TIM2, 0);
        // speed即为100ms内的脉冲数
        TIM_ClearITPendingBit(TIM3, TIM_IT_Update);
    }
}
```

---

## 相关笔记

- [[01-中断与NVIC]]
- [[07-WDG看门狗]]
- [[09-BKP备份与RTC实时时钟]]
