---
tags:
  - STM32
  - 标准库
  - BKP
  - RTC
  - 实时时钟
status: 已完成
---

# 09 - BKP备份与RTC实时时钟

## Unix时间戳

### 什么是时间戳

Unix时间戳（Unix Timestamp）定义为从UTC/GMT的1970年1月1日0时0分0秒开始所经过的秒数（只用秒来计数，永不进位），不考虑闰秒。

**特点**：
- 时间戳是一个计数器数值
- 存储在秒计数器中（32位或64位）
- 世界上所有时区的秒计数器相同，不同时区通过添加偏移得到当地时间

### 时间戳的优势

1. **简化硬件电路**：直接弄一个很大的秒寄存器，不需要考虑年月日进位
2. **时间间隔计算方便**
3. **存储方便**：只需要一个很大的变量表示秒数

### 时间戳的缺点

比较占用软件资源，每次进行秒计数器和日期转换时，都需要经过复杂计算。但C语言已经提供了time.h模块。

### 时间转换

**在线工具**：https://tool.lu/timestamp/

**C语言time.h模块**：
- time_t：秒计数器数据类型（int64位）
- struct tm：日期时间数据类型
- char*：字符串数据类型

---

## BKP备份寄存器

### BKP简介

BKP（Backup Registers）备份寄存器可用于存储用户应用程序数据。当VDD电源被切断时，它们仍然由VBAT维持供电。

**主要特性**：
- 当系统在待机模式下被唤醒，或系统复位或电源复位时，它们也不会被复位
- TAMPER引脚产生的侵入事件将所有备份寄存器内容清除
- 用户数据存储容量：20字节（中容量和小容量）/ 84字节（大容量和互联型）

### BKP基本结构

```
VDD（主电源）→ 电源切换电路 → 后备区域（BKP + RTC）
                ↑
            VBAT（备用电池）
```

**后备区域特性**：
- 当VDD主电源掉电时，后备区域仍然可以由VBAT的备用电池供电
- 当VDD主电源上电时，后备区域会由VBAT切换到VDD，可以节省电池电量

### BKP配置步骤

```c
// 1. 开启PWR和BKP时钟
RCC_APB1PeriphClockCmd(RCC_APB1Periph_PWR | RCC_APB1Periph_BKP, ENABLE);

// 2. 使能对BKP的访问
PWR_BackupAccessCmd(ENABLE);

// 3. 写入备份寄存器
BKP_WriteBackupRegister(BKP_DR1, 0x1234);

// 4. 读取备份寄存器
uint16_t data = BKP_ReadBackupRegister(BKP_DR1);
```

---

## RTC实时时钟

### RTC简介

RTC（Real Time Clock）实时时钟是一个独立的定时器，可为系统提供时钟和日历的功能。

**主要特性**：
- RTC和时钟配置系统处于后备区域，系统复位时数据不清零
- VDD断电后可借助VBAT供电继续走时
- 32位的可编程计数器，可对应Unix时间戳的秒计数器
- 20位的可编程预分频器，可适配不同频率的输入时钟

### RTC时钟源

| 时钟源 | 频率 | 特点 |
|--------|------|------|
| HSE/128 | 8MHz/128 | 外部高速时钟分频 |
| LSE | 32.768KHz | 外部低速晶振，计算方便 |
| LSI | 40KHz | 内部低速RC振荡器 |

**推荐使用LSE**：32.768KHz = 2^15，设计一个15位计数器即可1秒自然溢出一次。

### RTC框图

```
时钟源（LSE/LSI/HSE）→ 预分频器 → 秒计数器 → 闹钟寄存器
                        ↓
                    分频器
                        ↓
                    闹钟匹配 → 闹钟中断
```

### RTC基本结构

```
APB1总线 → RTC接口 → 预分频器 → 秒计数器
                ↓
            闹钟比较
                ↓
            闹钟中断
```

### RTC配置步骤

```c
// 1. 开启PWR和BKP时钟
RCC_APB1PeriphClockCmd(RCC_APB1Periph_PWR | RCC_APB1Periph_BKP, ENABLE);

// 2. 使能对BKP和RTC的访问
PWR_BackupAccessCmd(ENABLE);

// 3. 使能LSE时钟
RCC_LSEConfig(RCC_LSE_ON);
while(RCC_GetFlagStatus(RCC_FLAG_LSERDY) == RESET);

// 4. 选择LSE作为RTC时钟
RCC_RTCCLKConfig(RCC_RTCCLKSource_LSE);

// 5. 使能RTC时钟
RCC_RTCCLKCmd(ENABLE);

// 6. 等待RTC寄存器同步
RTC_WaitForSynchro();
RTC_WaitForLastTask();

// 7. 配置预分频器（32768 → 1Hz）
RTC_SetPrescaler(32767);
RTC_WaitForLastTask();

// 8. 设置计数器初始值
RTC_SetCounter(0);
RTC_WaitForLastTask();

// 10. 启动RTC
RTC_Cmd(ENABLE);
```

### RTC操作注意事项

1. **执行以下操作将使能对BKP和RTC的访问**：
   - 设置RCC APB1ENR的PWREN和BKPEN
   - 设置PWR CR的DBP

2. **若在读取RTC寄存器时，RTC的APB1接口曾经处于禁止状态**，则软件必须等待RTC_CRL寄存器中的RSF位被硬件置1

3. **必须设置RTC_CRL寄存器中的CNF位**，使RTC进入配置模式后，才能写入RTC PRL、RTC CNT、RTC ALR寄存器

4. **对RTC任何寄存器的写操作**，都必须在前一次写操作结束后进行

### 读取和设置时间

```c
// 读取时间戳
uint32_t RTC_GetTime(void)
{
    return RTC_GetCounter();
}

// 设置时间戳
void RTC_SetTime(uint32_t timestamp)
{
    RTC_WaitForLastTask();
    RTC_SetCounter(timestamp);
    RTC_WaitForLastTask();
}

// 时间戳转换为日期
void TimestampToDate(uint32_t timestamp, struct tm *timeinfo)
{
    time_t rawtime = (time_t)timestamp;
    localtime_r(&rawtime, timeinfo);
}

// 日期转换为时间戳
uint32_t DateToTimestamp(struct tm *timeinfo)
{
    return mktime(timeinfo);
}
```

---

## 硬件电路

### RTC外围电路

1. **备用电池**：用于VDD掉电时保持RTC走时
2. **外部低速晶振**：32.768KHz，用于RTC时钟

**电路连接**：
```
VBAT引脚 → 备用电池（3V）
OSC32_IN/OUT → 32.768KHz晶振
```

---

## 案例实践

### 案例1：读写备份寄存器

**功能**：写入和读取备份寄存器数据

**代码要点**：
```c
// 写入备份寄存器
void BKP_WriteData(uint16_t data)
{
    RCC_APB1PeriphClockCmd(RCC_APB1Periph_PWR | RCC_APB1Periph_BKP, ENABLE);
    PWR_BackupAccessCmd(ENABLE);
    BKP_WriteBackupRegister(BKP_DR1, data);
}

// 读取备份寄存器
uint16_t BKP_ReadData(void)
{
    return BKP_ReadBackupRegister(BKP_DR1);
}
```

### 案例2：实时时钟

**功能**：配置RTC并显示时间

**代码要点**：
```c
// 配置RTC
void RTC_Config(void)
{
    // 开启时钟
    RCC_APB1PeriphClockCmd(RCC_APB1Periph_PWR | RCC_APB1Periph_BKP, ENABLE);
    PWR_BackupAccessCmd(ENABLE);
    
    // 使能LSE
    RCC_LSEConfig(RCC_LSE_ON);
    while(RCC_GetFlagStatus(RCC_FLAG_LSERDY) == RESET);
    
    // 选择LSE作为RTC时钟
    RCC_RTCCLKConfig(RCC_RTCCLKSource_LSE);
    RCC_RTCCLKCmd(ENABLE);
    
    // 等待同步
    RTC_WaitForSynchro();
    RTC_WaitForLastTask();
    
    // 配置预分频器
    RTC_SetPrescaler(32767);
    RTC_WaitForLastTask();
    
    // 设置初始时间（2024-01-01 00:00:00的时间戳）
    RTC_SetCounter(1704067200);
    RTC_WaitForLastTask();
}

// 主循环中显示时间
while(1)
{
    uint32_t timestamp = RTC_GetCounter();
    struct tm timeinfo;
    TimestampToDate(timestamp, &timeinfo);
    
    // 显示到OLED
    OLED_ShowNum(1, 7, timeinfo.tm_hour, 2);
    OLED_ShowNum(1, 10, timeinfo.tm_min, 2);
    OLED_ShowNum(1, 13, timeinfo.tm_sec, 2);
    
    Delay_ms(1000);
}
```

---

## 注意事项

1. **LSE晶振起振可能需要时间**：程序可能会卡死在晶振起振的地方
2. **RTC配置需要特殊顺序**：必须等待同步、进入配置模式等
3. **时间戳溢出问题**：32位时间戳在2038年溢出
4. **备用电池电压**：一般为3V，需要定期更换

---

## 相关笔记

- [[08-PWR电源控制与PWM]]
- [[10-Flash闪存]]
