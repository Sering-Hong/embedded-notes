---
tags:
  - Linux
  - ARM
  - 驱动开发
  - INPUT子系统
  - input_dev
  - 按键
  - 事件驱动
status: 已完成
---

# Linux INPUT子系统实验

## 实验目标

学习Linux **INPUT子系统**框架，掌握输入设备（按键、触摸屏、鼠标、键盘等）的驱动开发方法。

> [!tip] 前置知识
> 本篇基于 [[57_Linux MISC驱动实验]] 的内容，假设你已经掌握：
> - 字符设备驱动基础
> - platform驱动框架
> - 中断处理机制

---

## 一、INPUT子系统简介

### 1.1 什么是INPUT子系统？

INPUT子系统是Linux内核中专门处理**输入设备**的框架。它为各种输入设备提供了统一的接口。

| 输入设备 | 事件类型 | 示例 |
|----------|----------|------|
| 按键 | EV_KEY | KEY_0, KEY_ENTER |
| 鼠标 | EV_REL | REL_X, REL_Y |
| 触摸屏 | EV_ABS | ABS_X, ABS_Y |
| 键盘 | EV_KEY | KEY_A~KEY_Z |

### 1.2 INPUT子系统架构

```
┌─────────────────────────────────────────────────────────┐
│                     应用层                               │
│  读取 /dev/input/eventX 获取输入事件                     │
└──────────────────────────────┬──────────────────────────┘
                               │ read() / poll()
                               ▼
┌─────────────────────────────────────────────────────────┐
│                  INPUT核心层 (input.c)                   │
│  管理所有输入设备，分发事件                               │
└──────────┬──────────────────────────────┬───────────────┘
           │                              │
           ▼                              ▼
┌─────────────────────┐      ┌─────────────────────┐
│   INPUT事件处理器    │      │    驱动程序          │
│  evdev.c / mousedev │      │  input_register_device│
└─────────────────────┘      └─────────────────────┘
```

---

## 二、input_dev结构体

### 2.1 结构体定义

```c
struct input_dev {
    const char *name;              // 设备名称
    const char *phys;              // 设备物理路径
    const char *uniq;              // 唯一标识符
    struct input_id id;            // 设备ID

    unsigned long evbit[BITS_TO_LONGS(EV_CNT)];  // 事件类型位图
    unsigned long keybit[BITS_TO_LONGS(KEY_CNT)]; // 按键值位图
    unsigned long relbit[BITS_TO_LONGS(REL_CNT)]; // 相对坐标位图
    unsigned long absbit[BITS_TO_LONGS(ABS_CNT)]; // 绝对坐标位图

    /* ... 其他成员 ... */
};
```

### 2.2 事件类型

| 事件类型 | 宏定义 | 说明 |
|----------|--------|------|
| EV_SYN | 0x00 | 同步事件 |
| EV_KEY | 0x01 | 按键事件 |
| EV_REL | 0x02 | 相对坐标 |
| EV_ABS | 0x03 | 绝对坐标 |
| EV_REP | 0x14 | 重复事件 |

---

## 三、INPUT设备注册与注销

### 3.1 申请input_dev

```c
/* 申请一个input_dev */
struct input_dev *input_allocate_device(void);

/* 释放input_dev */
void input_free_device(struct input_dev *dev);
```

### 3.2 注册input_dev

```c
/* 注册input_dev */
int input_register_device(struct input_dev *dev);

/* 注销input_dev */
void input_unregister_device(struct input_dev *dev);
```

### 3.3 使用示例

```c
static struct input_dev *inputdev;

static int __init xxx_init(void)
{
    /* 1. 申请input_dev */
    inputdev = input_allocate_device();
    if (!inputdev) {
        return -ENOMEM;
    }

    /* 2. 设置input_dev */
    inputdev->name = "test-input";
    inputdev->evbit[0] = BIT_MASK(EV_KEY);       // 支持按键事件
    set_bit(KEY_0, inputdev->keybit);             // 支持KEY_0

    /* 3. 注册input_dev */
    input_register_device(inputdev);

    return 0;
}

static void __exit xxx_exit(void)
{
    /* 注销并释放input_dev */
    input_unregister_device(inputdev);
    input_free_device(inputdev);
}
```

---

## 四、事件上报

### 4.1 上报函数

```c
/* 上报指定类型的事件 */
void input_event(struct input_dev *dev, unsigned int type,
                 unsigned int code, int value);

/* 上报按键事件（快捷函数） */
void input_report_key(struct input_dev *dev, unsigned int code, int value);

/* 上报相对坐标事件 */
void input_report_rel(struct input_dev *dev, unsigned int code, int value);

/* 上报绝对坐标事件 */
void input_report_abs(struct input_dev *dev, unsigned int code, int value);

/* 同步事件，通知应用层 */
void input_sync(struct input_dev *dev);
```

### 4.2 按键事件上报示例

```c
static irqreturn_t gpio_key_isr(int irq, void *dev_id)
{
    struct gpio_key_data *data = dev_id;
    int value;

    /* 读取GPIO电平 */
    value = gpio_get_value(data->gpio);

    /* 上报按键事件 */
    input_report_key(data->inputdev, KEY_0, value);  // 1按下，0松开
    input_sync(data->inputdev);  // 同步事件

    return IRQ_HANDLED;
}
```

### 4.3 事件上报流程

```
硬件中断
    │
    ▼
input_report_key(dev, KEY_0, 1)  ← 上报按键按下
    │
    ▼
input_sync(dev)                  ← 同步事件
    │
    ▼
evdev_pass_values()              ← 传递给应用层
    │
    ▼
应用程序 read() 获取事件
```

---

## 五、应用层读取事件

### 5.1 input_event结构体

```c
struct input_event {
    struct timeval time;   // 时间戳
    __u16 type;            // 事件类型
    __u16 code;            // 事件代码
    __s32 value;           // 事件值
};
```

### 5.2 应用程序代码

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <stdlib.h>
#include <string.h>
#include <linux/input.h>

int main(int argc, char *argv[])
{
    int fd;
    struct input_event event;

    if (argc != 2) {
        printf("Usage: %s <input/eventX>\n", argv[0]);
        return -1;
    }

    /* 打开输入设备 */
    fd = open(argv[1], O_RDONLY);
    if (fd < 0) {
        printf("open %s failed!\n", argv[1]);
        return -1;
    }

    while (1) {
        /* 读取输入事件 */
        if (read(fd, &event, sizeof(event)) == sizeof(event)) {
            switch (event.type) {
            case EV_KEY:
                printf("Key %s: %s\n",
                       event.code == KEY_0 ? "KEY_0" : "Unknown",
                       event.value ? "Pressed" : "Released");
                break;

            case EV_SYN:
                printf("Sync event\n");
                break;
            }
        }
    }

    close(fd);
    return 0;
}
```

---

## 六、完整驱动示例（GPIO按键）

### 6.1 驱动代码

```c
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/init.h>
#include <linux/input.h>
#include <linux/interrupt.h>
#include <linux/of.h>
#include <linux/of_gpio.h>
#include <linux/platform_device.h>

struct gpio_key_data {
    int gpio;
    int irq;
    struct input_dev *inputdev;
};

static irqreturn_t gpio_key_isr(int irq, void *dev_id)
{
    struct gpio_key_data *data = dev_id;
    int value;

    /* 延时消抖 */
    mdelay(20);

    /* 读取GPIO电平 */
    value = gpio_get_value(data->gpio);

    /* 上报按键事件 */
    input_report_key(data->inputdev, KEY_0, !value);  // 低电平按下
    input_sync(data->inputdev);

    return IRQ_HANDLED;
}

static int gpio_key_probe(struct platform_device *pdev)
{
    struct gpio_key_data *data;
    int ret;

    /* 1. 分配私有数据 */
    data = devm_kzalloc(&pdev->dev, sizeof(*data), GFP_KERNEL);
    if (!data)
        return -ENOMEM;

    /* 2. 获取GPIO */
    data->gpio = of_get_named_gpio(pdev->dev.of_node, "key-gpios", 0);
    if (data->gpio < 0) {
        dev_err(&pdev->dev, "Failed to get GPIO\n");
        return data->gpio;
    }

    /* 3. 申请GPIO */
    ret = devm_gpio_request_one(&pdev->dev, data->gpio,
                                GPIOF_IN, "gpio-key");
    if (ret) {
        dev_err(&pdev->dev, "Failed to request GPIO\n");
        return ret;
    }

    /* 4. 获取中断号 */
    data->irq = gpio_to_irq(data->gpio);

    /* 5. 申请input_dev */
    data->inputdev = input_allocate_device();
    if (!data->inputdev) {
        return -ENOMEM;
    }

    /* 6. 设置input_dev */
    data->inputdev->name = "gpio-key";
    data->inputdev->evbit[0] = BIT_MASK(EV_KEY);
    set_bit(KEY_0, data->inputdev->keybit);

    /* 7. 注册input_dev */
    ret = input_register_device(data->inputdev);
    if (ret) {
        goto err_input_register;
    }

    /* 8. 注册中断 */
    ret = devm_request_irq(&pdev->dev, data->irq, gpio_key_isr,
                           IRQF_TRIGGER_FALLING | IRQF_TRIGGER_RISING,
                           "gpio-key", data);
    if (ret) {
        dev_err(&pdev->dev, "Failed to request IRQ\n");
        goto err_request_irq;
    }

    platform_set_drvdata(pdev, data);
    printk("gpio_key probe!\n");
    return 0;

err_request_irq:
    input_unregister_device(data->inputdev);
err_input_register:
    input_free_device(data->inputdev);
    return ret;
}

static int gpio_key_remove(struct platform_device *pdev)
{
    struct gpio_key_data *data = platform_get_drvdata(pdev);

    input_unregister_device(data->inputdev);
    input_free_device(data->inputdev);

    printk("gpio_key remove!\n");
    return 0;
}

static const struct of_device_id gpio_key_of_match[] = {
    { .compatible = "alientek,gpio-key" },
    { /* Sentinel */ },
};

static struct platform_driver gpio_key_driver = {
    .driver = {
        .name = "gpio-key",
        .of_match_table = gpio_key_of_match,
    },
    .probe  = gpio_key_probe,
    .remove = gpio_key_remove,
};

module_platform_driver(gpio_key_driver);

MODULE_LICENSE("GPL");
MODULE_AUTHOR("ALIENTEK");
MODULE_DESCRIPTION("GPIO Key INPUT Driver");
```

### 6.2 设备树配置

```dts
/ {
    gpio-key {
        compatible = "alientek,gpio-key";
        key-gpios = <&gpio1 18 GPIO_ACTIVE_LOW>;  // GPIO1_IO18
        interrupt-parent = <&gpio1>;
        interrupts = <18 IRQ_TYPE_EDGE_BOTH>;     // 双边沿触发
    };
};
```

---

## 七、查看输入设备信息

### 7.1 查看所有输入设备

```bash
cat /proc/bus/input/devices
```

输出示例：
```
I: Bus=0019 Vendor=0000 Product=0000 Version=0000
N: Name="gpio-key"
P: Phys=
S: Sysfs=/devices/platform/gpio-key/input/input0
U: Uniq=
H: Handlers=event0
B: PROP=0
B: EV=3
B: KEY=10000 0 0 0
```

### 7.2 使用evtest工具

```bash
# 安装evtest
apt-get install evtest

# 运行evtest
evtest /dev/input/event0
```

---

## 相关笔记

- [[57_Linux MISC驱动实验]] - MISC驱动框架
- [[49_Linux按键输入实验]] - 按键驱动
- [[51_Linux中断实验]] - 中断处理
- [[64_Linux_多点电容触摸屏实验]] - 触摸屏INPUT驱动
