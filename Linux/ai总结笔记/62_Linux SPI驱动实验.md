---
tags:
  - Linux
  - ARM
  - 驱动开发
  - SPI
  - spi_driver
  - spi_device
status: 已完成
---

# Linux SPI驱动实验

## 实验目标

学习Linux **SPI驱动**框架，掌握SPI设备驱动编写方法。

> [!tip] 前置知识
> 本篇基于 [[61_Linux I2C驱动实验]] 的内容，假设你已经掌握：
> - SPI通信协议基础
> - platform驱动框架
> - 设备树配置

---

## 一、SPI子系统架构

### 1.1 架构图

```
┌─────────────────────────────────────────────────────────┐
│                      应用层                              │
│  read() / write() / ioctl()                             │
└──────────────────────────────┬──────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────┐
│                  SPI核心层 (spi.c)                       │
│  spi_sync() / spi_async()                              │
└──────────┬──────────────────────────────┬───────────────┘
           │                              │
           ▼                              ▼
┌─────────────────────┐      ┌─────────────────────┐
│   SPI适配器驱动      │      │    SPI设备驱动       │
│  (spi_master)       │      │   (spi_driver)      │
│  SPI控制器硬件操作   │      │   芯片功能实现        │
└─────────────────────┘      └─────────────────────┘
```

---

## 二、SPI设备驱动编写

### 2.1 spi_driver结构体

```c
static struct spi_driver xxx_driver = {
    .driver = {
        .name = "xxx",
        .of_match_table = xxx_of_match,
    },
    .probe = xxx_probe,
    .remove = xxx_remove,
};
```

### 2.2 SPI传输函数

```c
/* 同步传输 */
int spi_sync(struct spi_device *spi, struct spi_message *message);

/* 异步传输 */
int spi_async(struct spi_device *spi, struct spi_message *message);

/* 简单传输 */
int spi_write(struct spi_device *spi, const void *buf, size_t len);
int spi_read(struct spi_device *spi, void *buf, size_t len);
int spi_write_then_read(struct spi_device *spi,
                         const void *txbuf, unsigned n_tx,
                         void *rxbuf, unsigned n_rx);
```

---

## 三、设备树配置

```dts
&ecspi1 {
    fsl,spi-num-chipselects = <1>;
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_ecspi1>;
    cs-gpios = <&gpio4 26 GPIO_ACTIVE_LOW>;
    status = "okay";

    spidev: spidev@0 {
        compatible = "rohm,dh2228fv";
        reg = <0>;
        spi-max-frequency = <20000000>;  // 20MHz
    };
};
```

---

## 四、SPI驱动示例（ICM20608陀螺仪）

### 4.1 寄存器读写

```c
/* SPI读寄存器 */
static int icm20608_read_reg(struct spi_device *spi, u8 reg, u8 *val)
{
    u8 txdata[2];
    u8 rxdata[2];

    txdata[0] = reg | 0x80;  // 最高位置1表示读
    txdata[1] = 0xFF;

    spi_write_then_read(spi, txdata, 2, rxdata, 2);
    *val = rxdata[1];

    return 0;
}

/* SPI写寄存器 */
static int icm20608_write_reg(struct spi_device *spi, u8 reg, u8 val)
{
    u8 txdata[2];

    txdata[0] = reg & 0x7F;  // 最高位置0表示写
    txdata[1] = val;

    spi_write(spi, txdata, 2);
    return 0;
}
```

### 4.2 probe函数

```c
static int icm20608_probe(struct spi_device *spi)
{
    u8 value;

    /* 读取WHO_AM_I寄存器 */
    icm20608_read_reg(spi, 0x75, &value);
    printk("ICM20608 ID: 0x%02X\n", value);

    /* 初始化传感器 */
    icm20608_write_reg(spi, 0x6B, 0x80);  // 复位
    mdelay(100);
    icm20608_write_reg(spi, 0x6B, 0x01);  // 唤醒

    return 0;
}
```

---

## 五、SPI调试

```bash
# 查看SPI设备
ls /dev/spidev*
# /dev/spidev0.0

# 使用spidev_test工具
spidev_test -D /dev/spidev0.0 -s 1000000 -p "Hello"
```

---

## 相关笔记

- [[61_Linux I2C驱动实验]] - I2C驱动
- [[27_SPI实验]] - SPI硬件基础
- [[74_Regmap API实验]] - Regmap统一接口
