---
tags:
  - Linux
  - ARM
  - 驱动开发
  - I2C
  - i2c_driver
  - i2c_adapter
status: 已完成
---

# Linux I2C驱动实验

## 实验目标

学习Linux **I2C驱动**框架，掌握I2C设备驱动编写方法，理解I2C子系统架构。

> [!tip] 前置知识
> 本篇基于 [[60_Linux RTC驱动实验]] 的内容，假设你已经掌握：
> - I2C通信协议基础
> - platform驱动框架
> - 设备树配置

---

## 一、I2C子系统架构

### 1.1 架构图

```
┌─────────────────────────────────────────────────────────┐
│                      应用层                              │
│  read() / write() / ioctl()                             │
└──────────────────────────────┬──────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────┐
│                  I2C核心层 (i2c-core.c)                 │
│  i2c_transfer() / i2c_smbus_read_byte_data()           │
└──────────┬──────────────────────────────┬───────────────┘
           │                              │
           ▼                              ▼
┌─────────────────────┐      ┌─────────────────────┐
│   I2C适配器驱动      │      │    I2C设备驱动       │
│  (i2c_adapter)      │      │   (i2c_driver)      │
│  I2C控制器硬件操作   │      │   芯片功能实现        │
└─────────────────────┘      └─────────────────────┘
```

### 1.2 核心结构体

| 结构体 | 说明 |
|--------|------|
| `i2c_adapter` | I2C适配器（控制器） |
| `i2c_driver` | I2C设备驱动 |
| `i2c_client` | I2C设备实例 |
| `i2c_msg` | I2C消息 |

---

## 二、I2C设备驱动编写

### 2.1 i2c_driver结构体

```c
static struct i2c_driver xxx_driver = {
    .driver = {
        .name = "xxx",
        .of_match_table = xxx_of_match,
    },
    .probe = xxx_probe,
    .remove = xxx_remove,
    .id_table = xxx_id_table,
};
```

### 2.2 I2C读写操作

```c
/* 单字节读 */
int i2c_smbus_read_byte_data(const struct i2c_client *client, u8 command);

/* 单字节写 */
int i2c_smbus_write_byte_data(const struct i2c_client *client,
                               u8 command, u8 value);

/* 多字节读 */
int i2c_smbus_read_i2c_block_data(const struct i2c_client *client,
                                   u8 command, u8 length, u8 *values);
```

### 2.3 设备树配置

```dts
&i2c1 {
    clock-frequency = <100000>;  // 100KHz

    pcf8563: pcf8563@51 {
        compatible = "nxp,pcf8563";
        reg = <0x51>;            // I2C地址
    };
};
```

---

## 三、完整I2C驱动示例

### 3.1 AP3216C驱动（光距离传感器）

```c
#include <linux/module.h>
#include <linux/i2c.h>

/* AP3216C寄存器定义 */
#define AP3216C_SYSTEMCONG  0x00
#define AP3216C_IRDATALOW   0x0A
#define AP3216C_ALSDATALOW  0x0C

struct ap3216c_data {
    struct i2c_client *client;
};

/* I2C读取多字节 */
static int ap3216c_read(struct i2c_client *client, u8 reg, u8 *buf, int len)
{
    struct i2c_msg msgs[2];

    msgs[0].addr = client->addr;
    msgs[0].flags = 0;
    msgs[0].len = 1;
    msgs[0].buf = &reg;

    msgs[1].addr = client->addr;
    msgs[1].flags = I2C_M_RD;
    msgs[1].len = len;
    msgs[1].buf = buf;

    return i2c_transfer(client->adapter, msgs, 2);
}

/* 读取传感器数据 */
static int ap3216c_read_data(struct ap3216c_data *data)
{
    u8 buf[6];
    u16 ir, als, ps;

    /* 读取6字节数据 */
    ap3216c_read(data->client, AP3216C_IRDATALOW, buf, 6);

    /* 解析数据 */
    ir = buf[0] | ((buf[1] & 0x03) << 8);   // IR数据
    als = buf[2] | (buf[3] << 8);            // ALS数据
    ps = buf[4] | ((buf[5] & 0x3F) << 8);   // PS数据

    printk("IR=%d, ALS=%d, PS=%d\n", ir, als, ps);
    return 0;
}

/* probe函数 */
static int ap3216c_probe(struct i2c_client *client)
{
    struct ap3216c_data *data;

    /* 分配私有数据 */
    data = devm_kzalloc(&client->dev, sizeof(*data), GFP_KERNEL);
    data->client = client;

    /* 初始化AP3216C */
    i2c_smbus_write_byte_data(client, AP3216C_SYSTEMCONG, 0x04);  // 复位
    mdelay(50);
    i2c_smbus_write_byte_data(client, AP3216C_SYSTEMCONG, 0x03);  // 使能

    i2c_set_clientdata(client, data);
    printk("ap3216c probe!\n");
    return 0;
}

/* 设备树匹配表 */
static const struct of_device_id ap3216c_of_match[] = {
    { .compatible = "liteon,ap3216c" },
    { /* Sentinel */ },
};

/* I2C驱动 */
static struct i2c_driver ap3216c_driver = {
    .driver = {
        .name = "ap3216c",
        .of_match_table = ap3216c_of_match,
    },
    .probe = ap3216c_probe,
};

module_i2c_driver(ap3216c_driver);

MODULE_LICENSE("GPL");
```

---

## 四、I2C调试技巧

### 4.1 i2c-tools工具

```bash
# 检测I2C总线上的设备
i2cdetect -y 0     # 总线0
i2cdetect -y 1     # 总线1

# 读取寄存器
i2cget -y 0 0x51 0x02

# 写入寄存器
i2cset -y 0 0x51 0x00 0x04
```

### 4.2 查看I2C适配器

```bash
ls /dev/i2c-*
# /dev/i2c-0  /dev/i2c-1

cat /sys/bus/i2c/devices/0-0051/name
# pcf8563
```

---

## 相关笔记

- [[60_Linux RTC驱动实验]] - RTC驱动
- [[26_I2C实验]] - I2C硬件基础
- [[62_Linux SPI驱动实验]] - SPI驱动
