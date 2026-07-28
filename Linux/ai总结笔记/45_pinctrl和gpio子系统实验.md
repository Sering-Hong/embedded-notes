---
tags:
  - Linux
  - ARM
  - 驱动开发
  - pinctrl
  - gpio子系统
  - 设备树
status: 已完成
---

# pinctrl和gpio子系统实验

## 实验目标

学习Linux的**pinctrl**和**gpio子系统**，简化GPIO驱动开发。

> [!tip] 前置知识
> 本篇基于 [[44_设备树下的LED驱动实验]] 的内容，假设你已经掌握：
> - 设备树语法
> - GPIO寄存器操作

---

## 一、为什么需要pinctrl和gpio子系统？

### 1.1 传统方式的问题

```c
// 传统方式：手动配置每个寄存器
writel(5, SW_MUX_GPIO1_IO03);      // 复用
writel(0x10B0, SW_PAD_GPIO1_IO03); // 电气属性
writel(val, GPIO1_GDIR);           // 方向
writel(val, GPIO1_DR);             // 数据
```

**问题：**
- 代码繁琐
- 容易出错
- 不利于维护

### 1.2 子系统的优势

| 方面 | 传统方式 | 子系统方式 |
|------|----------|-----------|
| 配置 | 手动写寄存器 | 设备树描述 |
| 可移植性 | 差 | **好** |
| 代码量 | 多 | **少** |
| 维护性 | 差 | **好** |

---

## 二、pinctrl子系统

### 2.1 pinctrl的作用

pinctrl负责：
1. 获取设备树中的PIN配置信息
2. 设置PIN的复用功能
3. 设置PIN的电气属性（上下拉、速度、驱动能力）

### 2.2 设备树中配置pinctrl

```dts
&iomuxc {
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_hog_1>;

    imx6ul-evk {
        /* LED引脚配置 */
        pinctrl_led: ledgrp {
            fsl,pins = <
                MX6UL_PAD_GPIO1_IO03__GPIO1_IO03  0x10B0
            >;
        };
    };
};
```

### 2.3 fsl,pins属性格式

```
MUX_MODE  PAD_CTRL
    ↓         ↓
MX6UL_PAD_GPIO1_IO03__GPIO1_IO03  0x10B0
```

| 字段 | 说明 |
|------|------|
| `MX6UL_PAD_GPIO1_IO03__GPIO1_IO03` | 引脚宏定义 |
| `0x10B0` | 电气属性配置值 |

### 2.4 常用引脚宏定义

```c
// 位置：arch/arm/boot/dts/imx6ul-pinfunc.h

// GPIO功能
MX6UL_PAD_GPIO1_IO03__GPIO1_IO03

// UART功能
MX6UL_PAD_UART1_TX_DATA__UART1_DCE_TX
MX6UL_PAD_UART1_RX_DATA__UART1_DCE_RX

// I2C功能
MX6UL_PAD_UART1_TX_DATA__I2C1_SCL
MX6UL_PAD_UART1_RX_DATA__I2C1_SDA

// SPI功能
MX6UL_PAD_LCD_DATA20__ECSPI3_SCLK
```

---

## 三、gpio子系统

### 3.1 gpio子系统的作用

gpio子系统负责：
1. 统一GPIO操作接口
2. 从设备树获取GPIO编号
3. 提供GPIO申请、释放、读写API

### 3.2 设备树中使用GPIO

```dts
/* LED设备节点 */
alphaled {
    compatible = "atkalpha-led";
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_led>;    /* 引用pinctrl配置 */
    led-gpio = <&gpio1 3 GPIO_ACTIVE_LOW>;  /* GPIO1_IO03，低电平有效 */
    status = "okay";
};
```

### 3.3 GPIO相关API

| 函数 | 功能 | 示例 |
|------|------|------|
| `of_get_named_gpio` | 从设备树获取GPIO编号 | `gpio = of_get_named_gpio(nd, "led-gpio", 0)` |
| `gpio_request` | 申请GPIO | `gpio_request(gpio, "led")` |
| `gpio_free` | 释放GPIO | `gpio_free(gpio)` |
| `gpio_direction_output` | 设置为输出 | `gpio_direction_output(gpio, 1)` |
| `gpio_direction_input` | 设置为输入 | `gpio_direction_input(gpio)` |
| `gpio_get_value` | 读取GPIO值 | `val = gpio_get_value(gpio)` |
| `gpio_set_value` | 设置GPIO值 | `gpio_set_value(gpio, 1)` |

---

## 四、完整驱动示例

### 4.1 设备树配置

```dts
/* pinctrl配置 */
&iomuxc {
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_hog_1>;

    imx6ul-evk {
        pinctrl_led: ledgrp {
            fsl,pins = <
                MX6UL_PAD_GPIO1_IO03__GPIO1_IO03  0x10B0
            >;
        };
    };
};

/* LED设备节点 */
/ {
    alphaled {
        compatible = "atkalpha-led";
        pinctrl-names = "default";
        pinctrl-0 = <&pinctrl_led>;
        led-gpio = <&gpio1 3 GPIO_ACTIVE_LOW>;
        status = "okay";
    };
};
```

### 4.2 驱动代码

```c
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/init.h>
#include <linux/fs.h>
#include <linux/cdev.h>
#include <linux/device.h>
#include <linux/of.h>
#include <linux/gpio.h>

static dev_t devid;
static struct cdev led_cdev;
static struct class *led_class;
static struct device *led_device;
static struct device_node *nd;
static int led_gpio;

/* LED开关 */
static void led_switch(u8 status)
{
    if (status == 0)
        gpio_set_value(led_gpio, 1);  // 关闭（高电平）
    else
        gpio_set_value(led_gpio, 0);  // 打开（低电平）
}

/* file_operations */
static int led_open(struct inode *inode, struct file *filp)
{
    return 0;
}

static int led_release(struct inode *inode, struct file *filp)
{
    return 0;
}

static ssize_t led_write(struct file *filp, const char __user *buf,
                          size_t count, loff_t *ppos)
{
    u8 databuf[1];
    copy_from_user(databuf, buf, count);
    led_switch(databuf[0]);
    return count;
}

static struct file_operations led_fops = {
    .owner = THIS_MODULE,
    .open = led_open,
    .release = led_release,
    .write = led_write,
};

/* 模块入口 */
static int __init led_init(void)
{
    int ret;

    /* 1. 查找设备节点 */
    nd = of_find_compatible_node(NULL, NULL, "atkalpha-led");
    if (!nd) {
        printk("设备节点未找到!\n");
        return -EINVAL;
    }

    /* 2. 从设备树获取GPIO编号 */
    led_gpio = of_get_named_gpio(nd, "led-gpio", 0);
    if (led_gpio < 0) {
        printk("获取GPIO失败!\n");
        return -EINVAL;
    }
    printk("led_gpio = %d\r\n", led_gpio);

    /* 3. 申请GPIO */
    ret = gpio_request(led_gpio, "led");
    if (ret) {
        printk("申请GPIO失败!\n");
        return -EINVAL;
    }

    /* 4. 设置GPIO为输出，默认高电平（关闭LED） */
    ret = gpio_direction_output(led_gpio, 1);
    if (ret) {
        printk("设置GPIO方向失败!\n");
        goto free_gpio;
    }

    /* 5. 注册字符设备 */
    alloc_chrdev_region(&devid, 0, 1, "dtsled");
    cdev_init(&led_cdev, &led_fops);
    cdev_add(&led_cdev, devid, 1);

    led_class = class_create(THIS_MODULE, "dtsled");
    led_device = device_create(led_class, NULL, devid, NULL, "dtsled");

    return 0;

free_gpio:
    gpio_free(led_gpio);
    return -EINVAL;
}

/* 模块出口 */
static void __exit led_exit(void)
{
    gpio_set_value(led_gpio, 1);  // 关闭LED
    gpio_free(led_gpio);          // 释放GPIO

    cdev_del(&led_cdev);
    unregister_chrdev_region(devid, 1);
    device_destroy(led_class, devid);
    class_destroy(led_class);
}

module_init(led_init);
module_exit(led_exit);
MODULE_LICENSE("GPL");
```

---

## 五、驱动流程对比

### 5.1 传统方式（第44章）

```c
// 1. 从设备树获取寄存器地址
of_property_read_u32_array(nd, "reg", regdata, 10);

// 2. ioremap地址映射
CCM_CCGR1 = ioremap(regdata[0], regdata[1]);

// 3. 直接操作寄存器
writel(5, SW_MUX_GPIO1_IO03);
writel(0x10B0, SW_PAD_GPIO1_IO03);
```

### 5.2 子系统方式（本章）

```c
// 1. 从设备树获取GPIO编号
led_gpio = of_get_named_gpio(nd, "led-gpio", 0);

// 2. 申请GPIO
gpio_request(led_gpio, "led");

// 3. 使用API操作
gpio_direction_output(led_gpio, 1);
gpio_set_value(led_gpio, 0);
```

> [!note] 关键区别
> - 传统方式：直接操作寄存器
> - 子系统方式：使用内核API，由内核底层完成寄存器操作

---

## 六、编译与测试

```bash
# 编译设备树
make dtbs

# 编译驱动
make

# 测试
insmod dtsled.ko
./test_app /dev/dtsled on
./test_app /dev/dtsled off
```

---

## 七、常见问题

### 7.1 GPIO申请失败

**原因：** GPIO被其他驱动占用

**解决：** 检查设备树中是否有其他节点使用该GPIO

### 7.2 pinctrl配置不生效

**检查：** 设备节点是否引用了pinctrl配置

---

## 相关笔记

- [[44_设备树下的LED驱动实验]] — 设备树LED驱动
- [[46_Linux蜂鸣器实验]] — 蜂鸣器驱动

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第45章
- Linux内核文档：Documentation/gpio/
