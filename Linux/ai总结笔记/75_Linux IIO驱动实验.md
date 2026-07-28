---
tags:
  - Linux
  - ARM
  - 驱动开发
  - IIO
  - ADC
  - 传感器
  - Industrial I/O
status: 已完成
---

# Linux IIO驱动实验

## 实验目标

学习Linux **IIO子系统**框架，掌握ADC和传感器驱动开发方法。

> [!tip] 前置知识
> 本篇基于 [[74_Regmap API实验]] 的内容，假设你已经掌握：
> - I2C/SPI驱动
> - Regmap API
> - 中断处理

---

## 一、IIO子系统简介

### 1.1 什么是IIO？

IIO（Industrial I/O）是Linux内核中处理**ADC、DAC、传感器**的子系统框架。

| 应用 | 示例 |
|------|------|
| ADC | 温度、电压、电流采集 |
| DAC | 模拟信号输出 |
| 加速度计 | MPU6050 |
| 陀螺仪 | ICM20608 |
| 光传感器 | AP3216C |

### 1.2 IIO架构

```
┌─────────────────────────────────────────────────────────┐
│                      应用层                              │
│  iio_info / cat /sys/bus/iio/devices/...                │
└──────────────────────────────┬──────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────┐
│              IIO核心层 (industrialio-core.c)            │
│  iio_dev / iio_chan_spec / iio_info                     │
└──────────────────────────────┬──────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────┐
│              IIO设备驱动                                 │
│  ADC驱动 / 传感器驱动                                   │
└──────────────────────────────┬──────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────┐
│              硬件设备                                    │
│  ADC芯片 / 传感器芯片                                   │
└─────────────────────────────────────────────────────────┘
```

---

## 二、IIO设备注册

### 2.1 核心结构体

```c
struct iio_dev {
    const char *name;
    int modes;
    struct device dev;
    struct iio_chan_spec *channels;
    int num_channels;
    const struct iio_info *info;
    /* ... */
};

struct iio_info {
    const struct attribute_group *attrs;
    int (*read_raw)(struct iio_dev *, struct iio_chan_spec const *,
                    int *, int *, long);
    int (*write_raw)(struct iio_dev *, struct iio_chan_spec const *,
                     int, int, long);
};
```

### 2.2 通道定义

```c
static const struct iio_chan_spec xxx_channels[] = {
    {
        .type = IIO_VOLTAGE,           // 电压类型
        .indexed = 1,
        .channel = 0,                  // 通道0
        .info_mask_separate = BIT(IIO_CHAN_INFO_RAW),
        .info_mask_shared_by_type = BIT(IIO_CHAN_INFO_SCALE),
    },
};
```

---

## 三、IIO驱动示例

### 3.1 ADC驱动

```c
static int xxx_read_raw(struct iio_dev *indio_dev,
                        struct iio_chan_spec const *chan,
                        int *val, int *val2, long mask)
{
    struct xxx_data *data = iio_priv(indio_dev);

    switch (mask) {
    case IIO_CHAN_INFO_RAW:
        /* 读取ADC原始值 */
        *val = xxx_read_adc(data, chan->channel);
        return IIO_VAL_INT;

    case IIO_CHAN_INFO_SCALE:
        /* 返回比例因子 */
        *val = 3300;  // 3.3V = 3300mV
        *val2 = 12;   // 12位ADC
        return IIO_VAL_FRACTIONAL_LOG2;
    }

    return -EINVAL;
}

static const struct iio_info xxx_iio_info = {
    .read_raw = xxx_read_raw,
};
```

---

## 四、IIO测试

```bash
# 查看IIO设备
ls /sys/bus/iio/devices/

# 读取ADC原始值
cat /sys/bus/iio/devices/iio:device0/in_voltage0_raw

# 读取比例因子
cat /sys/bus/iio/devices/iio:device0/in_voltage_scale
```

---

## 相关笔记

- [[74_Regmap API实验]] - Regmap接口
- [[76_Linux ADC驱动实验]] - ADC驱动
