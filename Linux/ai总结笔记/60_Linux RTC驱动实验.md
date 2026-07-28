---
tags:
  - Linux
  - ARM
  - 驱动开发
  - RTC
  - 实时时钟
status: 已完成
---

# Linux RTC驱动实验

## 实验目标

学习Linux **RTC驱动**开发，掌握RTC子系统框架，理解实时时钟的工作原理。

> [!tip] 前置知识
> 本篇基于 [[59_Linux LCD驱动实验]] 的内容，假设你已经掌握：
> - I2C/SPI通信
> - platform驱动框架
> - 设备树配置

---

## 一、RTC子系统简介

### 1.1 RTC设备文件

```bash
ls /dev/rtc*
# /dev/rtc0

# 查看RTC信息
cat /sys/class/rtc/rtc0/name
# snvs_rtc  或  pcf8563
```

### 1.2 RTC驱动架构

```
┌─────────────────────────────────────────────────┐
│                  应用层                          │
│  hwclock / date / ioctl(RTC_RD_TIME)            │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│              RTC核心层 (rtc-dev.c)               │
│  struct rtc_device / rtc_class_ops              │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│              RTC芯片驱动                         │
│  读写RTC寄存器 / I2C/SPI通信                    │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│              RTC硬件芯片                         │
│  PCF8563 / DS1307 / SNVS_RTC                    │
└─────────────────────────────────────────────────┘
```

---

## 二、rtc_class_ops结构体

### 2.1 结构体定义

```c
struct rtc_class_ops {
    int (*open)(struct device *);
    void (*release)(struct device *);
    int (*ioctl)(struct device *, unsigned int, unsigned long);
    int (*read_time)(struct device *, struct rtc_time *);   // 读时间
    int (*set_time)(struct device *, struct rtc_time *);    // 设置时间
    int (*read_alarm)(struct device *, struct rtc_wkalrm *);
    int (*set_alarm)(struct device *, struct rtc_wkalrm *);
    /* ... */
};
```

### 2.2 rtc_time结构体

```c
struct rtc_time {
    int tm_sec;    // 秒 (0-59)
    int tm_min;    // 分 (0-59)
    int tm_hour;   // 时 (0-23)
    int tm_mday;   // 日 (1-31)
    int tm_mon;    // 月 (0-11，0=一月)
    int tm_year;   // 年 (从1900开始)
    int tm_wday;   // 星期 (0-6，0=周日)
    int tm_yday;   // 一年中的第几天
    int tm_isdst;  // 夏令时标志
};
```

---

## 三、RTC驱动示例（PCF8563）

### 3.1 PCF8563简介

| 特性 | 说明 |
|------|------|
| 接口 | I2C |
| 地址 | 0x51 |
| 功能 | 时钟、日历、闹钟 |
| 精度 | ±2分钟/月 |

### 3.2 I2C读写函数

```c
static int pcf8563_read(struct i2c_client *client, u8 reg, u8 *buf, int len)
{
    struct i2c_msg msgs[2];

    /* 写寄存器地址 */
    msgs[0].addr = client->addr;
    msgs[0].flags = 0;
    msgs[0].len = 1;
    msgs[0].buf = &reg;

    /* 读数据 */
    msgs[1].addr = client->addr;
    msgs[1].flags = I2C_M_RD;
    msgs[1].len = len;
    msgs[1].buf = buf;

    return i2c_transfer(client->adapter, msgs, 2);
}
```

### 3.3 读取时间

```c
static int pcf8563_read_time(struct device *dev, struct rtc_time *tm)
{
    struct i2c_client *client = to_i2c_client(dev);
    u8 buf[7];

    /* 读取7个时间寄存器 (0x02-0x08) */
    pcf8563_read(client, 0x02, buf, 7);

    /* BCD转二进制 */
    tm->tm_sec = bcd2bin(buf[0] & 0x7F);
    tm->tm_min = bcd2bin(buf[1] & 0x7F);
    tm->tm_hour = bcd2bin(buf[2] & 0x3F);
    tm->tm_mday = bcd2bin(buf[3] & 0x3F);
    tm->tm_wday = buf[4] & 0x07;
    tm->tm_mon = bcd2bin(buf[5] & 0x1F) - 1;  // 0-11
    tm->tm_year = bcd2bin(buf[6]) + 100;       // 从2000年开始

    return rtc_valid_tm(tm);
}
```

---

## 四、RTC测试命令

### 4.1 hwclock命令

```bash
# 查看硬件时间
hwclock -r
# 2026-07-27 15:30:00.123456+0800

# 设置硬件时间
hwclock --set --date="2026-07-27 15:30:00"

# 同步硬件时间到系统时间
hwclock -s

# 同步系统时间到硬件时间
hwclock -w
```

### 4.2 date命令

```bash
# 查看系统时间
date
# Mon Jul 27 15:30:00 CST 2026

# 设置系统时间
date -s "2026-07-27 15:30:00"
```

---

## 五、闹钟功能

### 5.1 设置闹钟

```c
static int pcf8563_set_alarm(struct device *dev, struct rtc_wkalrm *alarm)
{
    struct i2c_client *client = to_i2c_client(dev);
    u8 buf[4];

    /* 设置闹钟时间 */
    buf[0] = bin2bcd(alarm->time.tm_min);
    buf[1] = bin2bcd(alarm->time.tm_hour);
    buf[2] = bin2bcd(alarm->time.tm_mday);
    buf[3] = 0x80;  // 禁用星期闹钟

    /* 写入寄存器 */
    pcf8563_write(client, 0x09, buf, 4);

    /* 使能闹钟中断 */
    if (alarm->enabled)
        pcf8563_write_reg(client, 0x01, 0x02);

    return 0;
}
```

---

## 相关笔记

- [[59_Linux LCD驱动实验]] - 显示驱动
- [[25_RTC实时时钟实验]] - RTC硬件
- [[61_Linux I2C驱动实验]] - I2C驱动
