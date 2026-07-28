---
tags:
  - Linux
  - ARM
  - 驱动开发
  - ADC
  - IIO
  - 模数转换
status: 已完成
---

# Linux ADC驱动实验

## 实验目标

学习Linux **ADC驱动**开发，掌握IIO ADC驱动框架，实现模拟信号采集。

> [!tip] 前置知识
> 本篇基于 [[75_Linux IIO驱动实验]] 的内容，假设你已经掌握：
> - IIO子系统
> - Regmap API
> - 设备树配置

---

## 一、I.MX6U ADC简介

### 1.1 ADC参数

| 参数 | 值 |
|------|-----|
| 分辨率 | 10位 |
| 通道数 | 10个 |
| 参考电压 | 3.3V |
| 采样率 | 最高1MHz |

### 1.2 ADC设备树

```dts
&adc1 {
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_adc1>;
    vref-supply = <&reg_vref_3v3>;
    status = "okay";
};
```

---

## 二、ADC驱动编写

### 2.1 IIO通道定义

```c
static const struct iio_chan_spec imx6ul_adc_channels[] = {
    {
        .type = IIO_VOLTAGE,
        .indexed = 1,
        .channel = 0,
        .info_mask_separate = BIT(IIO_CHAN_INFO_RAW),
        .info_mask_shared_by_type = BIT(IIO_CHAN_INFO_SCALE),
    },
    /* ... 其他通道 ... */
};
```

### 2.2 read_raw实现

```c
static int imx6ul_adc_read_raw(struct iio_dev *indio_dev,
                                struct iio_chan_spec const *chan,
                                int *val, int *val2, long mask)
{
    struct imx6ul_adc *adc = iio_priv(indio_dev);

    switch (mask) {
    case IIO_CHAN_INFO_RAW:
        /* 启动ADC转换 */
        writel(chan->channel | ADC_ADCHC, adc->regs + ADC_HC0);

        /* 等待转换完成 */
        while (!(readl(adc->regs + ADC_HS) & ADC_COCO0))
            cpu_relax();

        /* 读取ADC值 */
        *val = readl(adc->regs + ADC_R0) & 0xFFF;
        return IIO_VAL_INT;

    case IIO_CHAN_INFO_SCALE:
        /* 3.3V / 2^12 */
        *val = 3300;
        *val2 = 12;
        return IIO_VAL_FRACTIONAL_LOG2;
    }

    return -EINVAL;
}
```

---

## 三、ADC测试

```bash
# 查看ADC设备
ls /sys/bus/iio/devices/

# 读取原始值
cat /sys/bus/iio/devices/iio:device0/in_voltage0_raw
# 2048

# 计算电压值
# 电压 = 原始值 × 3300 / 4096 (mV)
# 2048 × 3300 / 4096 ≈ 1650 mV = 1.65V
```

---

## 四、ADC应用程序

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int read_adc(int channel)
{
    char path[256];
    char buf[16];
    FILE *fp;
    int value;

    /* 构建sysfs路径 */
    snprintf(path, sizeof(path),
             "/sys/bus/iio/devices/iio:device0/in_voltage%d_raw",
             channel);

    /* 读取原始值 */
    fp = fopen(path, "r");
    if (!fp) {
        perror("fopen failed");
        return -1;
    }

    fgets(buf, sizeof(buf), fp);
    fclose(fp);

    value = atoi(buf);
    return value;
}

int main(int argc, char *argv[])
{
    int channel = 0;
    int raw_value;
    float voltage;

    if (argc > 1)
        channel = atoi(argv[1]);

    raw_value = read_adc(channel);
    if (raw_value < 0)
        return -1;

    /* 计算电压值 */
    voltage = raw_value * 3.3 / 4096.0;

    printf("ADC Channel %d: %d (%.2fV)\n", channel, raw_value, voltage);

    return 0;
}
```

---

## 相关笔记

- [[75_Linux IIO驱动实验]] - IIO子系统
- [[C1_ADC实验]] - ADC硬件实验
