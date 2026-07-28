---
tags:
  - Linux
  - ARM
  - 裸机开发
  - RTC
  - SNVS
  - 时钟
status: 已完成
---

# RTC实时时钟实验

## 实验目标

学习I.MX6U的**SNVS模块**（RTC功能），实现日期时间的读取和设置。

> [!tip] 前置知识
> 本篇基于 [[24_RGBLCD显示实验]] 的内容，假设你已经掌握：
> - 寄存器操作
> - 时间日期概念

---

## 一、I.MX6U RTC简介

### 1.1 SNVS模块

I.MX6U的RTC不在独立的"RTC"模块中，而是在**SNVS**（Secure Non-Volatile Storage）模块中。

| 模块 | 说明 | 掉电后 |
|------|------|--------|
| SNVS_HP | 高功耗域 | 断电 |
| **SNVS_LP** | **低功耗域** | **继续运行**（纽扣电池供电） |

> [!note] 为什么用SNVS_LP的RTC？
> SNVS_LP在主电源掉电后由纽扣电池继续供电，RTC时间不会丢失。

### 1.2 SRTC特性

| 特性 | 说明 |
|------|------|
| 时钟源 | 32.768KHz晶振 |
| 计数器 | 32位（参考手册说47位是错的！） |
| 时间基准 | 1970年1月1日 |
| 闹钟功能 | 支持 |

### 1.3 时间计算原理

```
SRTC计数器保存的是从1970-01-01 00:00:00开始的秒数

读取秒数 → 转换为年月日时分秒
设置时间 → 转换为秒数写入
```

---

## 二、关键寄存器

### 2.1 SNVS_HPCOMR

| 位 | 名称 | 功能 |
|----|------|------|
| bit31 | NPSWA_EN | 非特权软件访问使能（必须为1） |

### 2.2 SNVS_LPCR

| 位 | 名称 | 功能 |
|----|------|------|
| bit0 | SRTC_ENV | SRTC使能（1=使能） |

### 2.3 SRTC计数器寄存器

> [!warning] 手册错误！
> 《I.MX6ULL参考手册》说SRTC是47位，**实际是32位**！

| 寄存器 | 实际功能 |
|--------|----------|
| SNVS_LPSRTCMR | bit[14:0] = SRTC计数器高15位 |
| SNVS_LPSRTCLR | bit[31:15] = SRTC计数器低17位 |

**正确读取方式：**
```c
seconds = (SNVS_LPSRTCMR & 0x7FFF) << 17;
seconds |= (SNVS_LPSRTCLR >> 15);
```

---

## 三、时间转换

### 3.1 日期转秒数

```c
unsigned int rtc_coverdate_to_seconds(struct rtc_datetime *datetime) {
    unsigned int seconds = 0;
    unsigned int days = 0;

    // 计算从1970年到目标年的天数
    for(i = 1970; i < datetime->year; i++) {
        days += 365;
        if(rtc_isleapyear(i)) days += 1;
    }

    // 加上目标年已过去的天数
    days += monthdays[datetime->month];
    if(rtc_isleapyear(i) && (datetime->month >= 3)) days += 1;
    days += datetime->day - 1;

    // 转换为秒
    seconds = days * 86400 +
              datetime->hour * 3600 +
              datetime->minute * 60 +
              datetime->second;

    return seconds;
}
```

### 3.2 秒数转日期

```c
void rtc_getdatetime(struct rtc_datetime *datetime) {
    unsigned int seconds = rtc_getseconds();
    unsigned int days = seconds / 86400;
    unsigned int remain = seconds % 86400;

    // 计算年
    datetime->year = 1970;
    while(days >= 365) {
        if(rtc_isleapyear(datetime->year)) {
            if(days >= 366) {
                days -= 366;
                datetime->year++;
            } else break;
        } else {
            days -= 365;
            datetime->year++;
        }
    }

    // 计算月、日、时、分、秒
    // ...（省略详细代码）
}
```

### 3.3 闰年判断

```c
unsigned char rtc_isleapyear(unsigned short year) {
    if(year % 400 == 0) return 1;
    if((year % 4 == 0) && (year % 100 != 0)) return 1;
    return 0;
}
```

---

## 四、代码实现

### 4.1 头文件 bsp_rtc.h

```c
#ifndef _BSP_RTC_H
#define _BSP_RTC_H

#include "imx6ul.h"

// 宏定义
#define SECONDS_IN_A_DAY    (86400)
#define SECONDS_IN_A_HOUR   (3600)
#define SECONDS_IN_A_MINUTE (60)
#define DAYS_IN_A_YEAR      (365)
#define YEAR_RANGE_START    (1970)
#define YEAR_RANGE_END      (2099)

// 时间日期结构体
struct rtc_datetime {
    unsigned short year;    // 1970~2099
    unsigned char month;    // 1~12
    unsigned char day;      // 1~31
    unsigned char hour;     // 0~23
    unsigned char minute;   // 0~59
    unsigned char second;   // 0~59
};

// 函数声明
void rtc_init(void);
void rtc_enable(void);
void rtc_disable(void);
unsigned int rtc_coverdate_to_seconds(struct rtc_datetime *datetime);
unsigned int rtc_getseconds(void);
void rtc_setdatetime(struct rtc_datetime *datetime);
void rtc_getdatetime(struct rtc_datetime *datetime);

#endif
```

### 4.2 驱动实现 bsp_rtc.c

```c
#include "bsp_rtc.h"
#include "stdio.h"

/*
 * @description : 初始化RTC
 */
void rtc_init(void)
{
    // 允许访问SNVS寄存器
    SNVS->HPCOMR |= (1 << 31);

    // 首次使用需要设置时间
    #if 0
    struct rtc_datetime rtcdate;
    rtcdate.year = 2026;
    rtcdate.month = 7;
    rtcdate.day = 27;
    rtcdate.hour = 15;
    rtcdate.minute = 0;
    rtcdate.second = 0;
    rtc_setdatetime(&rtcdate);
    #endif

    rtc_enable();  // 使能RTC
}

/*
 * @description : 使能RTC
 */
void rtc_enable(void)
{
    SNVS->LPCR |= (1 << 0);  // SRTC_ENV=1
    while(!(SNVS->LPCR & 0x01));  // 等待使能完成
}

/*
 * @description : 关闭RTC
 */
void rtc_disable(void)
{
    SNVS->LPCR &= ~(1 << 0);  // SRTC_ENV=0
    while(SNVS->LPCR & 0x01);  // 等待关闭完成
}

/*
 * @description : 获取RTC秒数
 */
unsigned int rtc_getseconds(void)
{
    unsigned int seconds = 0;

    // 正确读取方式（手册有误！）
    seconds = (SNVS->LPSRTCMR & 0x7FFF) << 17;
    seconds |= (SNVS->LPSRTCLR >> 15);

    return seconds;
}

/*
 * @description : 设置RTC时间
 */
void rtc_setdatetime(struct rtc_datetime *datetime)
{
    unsigned int seconds = 0;

    rtc_disable();  // 先关闭RTC
    seconds = rtc_coverdate_to_seconds(datetime);

    SNVS->LPSRTCMR = (unsigned int)(seconds >> 17);
    SNVS->LPSRTCLR = (unsigned int)(seconds << 15);

    rtc_enable();   // 重新使能RTC
}

/*
 * @description : 获取RTC时间
 */
void rtc_getdatetime(struct rtc_datetime *datetime)
{
    unsigned int seconds = rtc_getseconds();
    // 将秒数转换为日期时间（代码省略）
}
```

### 4.3 主程序 main.c

```c
#include "bsp_clk.h"
#include "bsp_delay.h"
#include "bsp_led.h"
#include "bsp_rtc.h"
#include "stdio.h"

int main(void)
{
    struct rtc_datetime rtcdate;

    int_init();
    imx6u_clkinit();
    delay_init();
    clk_enable();
    led_init();
    rtc_init();  // 初始化RTC

    while(1) {
        rtc_getdatetime(&rtcdate);
        printf("当前时间: %d-%02d-%02d %02d:%02d:%02d\r\n",
               rtcdate.year, rtcdate.month, rtcdate.day,
               rtcdate.hour, rtcdate.minute, rtcdate.second);

        led_switch(LED0, !gpio_pinread(GPIO1, 3));
        delayms(1000);
    }

    return 0;
}
```

---

## 五、首次使用设置时间

首次使用RTC时需要设置时间，取消`rtc_init()`中的`#if 0`：

```c
void rtc_init(void)
{
    SNVS->HPCOMR |= (1 << 31);

    #if 1  // 首次使用打开，设置好时间后关闭
    struct rtc_datetime rtcdate;
    rtcdate.year = 2026;
    rtcdate.month = 7;
    rtcdate.day = 27;
    rtcdate.hour = 15;
    rtcdate.minute = 30;
    rtcdate.second = 0;
    rtc_setdatetime(&rtcdate);
    #endif

    rtc_enable();
}
```

> [!note] 设置时间步骤
> 1. 编译并烧写程序（`#if 1`）
> 2. 运行一次，时间已设置
> 3. 修改代码（`#if 0`），重新编译烧写
> 4. 之后每次上电都会保持时间

---

## 六、Makefile修改

```makefile
TARGET ?= rtc

INCDIRS := imx6ul \
           bsp/clk \
           # ... 其他目录
           bsp/rtc         # ← 新增

SRCDIRS := project \
           bsp/clk \
           # ... 其他目录
           bsp/rtc         # ← 新增
```

---

## 七、编译与验证

```bash
make clean
make
./imxdownload rtc.bin /dev/sdd
```

**实验现象：**
- 串口每秒打印当前时间
- LED0不断闪烁

---

## 八、关键寄存器汇总

| 寄存器 | 偏移 | 功能 |
|--------|------|------|
| SNVS_HPCOMR | 0x04 | 控制寄存器（bit31必须为1） |
| SNVS_LPCR | 0x38 | 电源控制（bit0=SRTC使能） |
| SNVS_LPSRTCMR | 0x50 | SRTC计数器高15位 |
| SNVS_LPSRTCLR | 0x54 | SRTC计数器低17位 |
| SNVS_LPTAR | 0x5C | 闹钟寄存器 |

---

## 九、常见问题

### 9.1 时间读取错误

**原因：** 按照手册说的47位读取是错误的

**解决：** 使用32位读取方式：
```c
seconds = (SNVS->LPSRTCMR & 0x7FFF) << 17;
seconds |= (SNVS->LPSRTCLR >> 15);
```

### 9.2 掉电后时间丢失

**原因：** 纽扣电池没电或未安装

**解决：** 安装纽扣电池（CR2032）

---

## 相关笔记

- [[60_Linux RTC驱动实验]] — Linux RTC驱动
- [[20_高精度延时实验]] — 定时器

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第25章
- 《I.MX6UL参考手册》第46章 SNVS
- NXP SDK: fsl_snvs_hp.c
- Linux内核: rtc-snvs.c
