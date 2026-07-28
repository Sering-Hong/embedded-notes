---
tags:
  - Linux
  - ARM
  - 驱动开发
  - 按键
  - GPIO输入
  - 轮询
status: 已完成
---

# Linux按键输入实验

## 实验目标

学习Linux下**GPIO输入**驱动，实现按键读取。

> [!tip] 前置知识
> 本篇基于 [[48_Linux并发与竞争实验]] 的内容，假设你已经掌握：
> - pinctrl和gpio子系统
> - 字符设备驱动框架

---

## 一、硬件原理

### 1.1 按键连接

```
KEY0 连接在 GPIO1_IO18 引脚
- 未按下：高电平（上拉电阻）
- 按下：低电平（接地）
```

### 1.2 设备树配置

```dts
/* pinctrl配置 */
pinctrl_key: keygrp {
    fsl,pins = <
        MX6UL_PAD_UART1_CTS_B__GPIO1_IO18  0xF080  /* 22K上拉 */
    >;
};

/* 按键设备节点 */
key {
    compatible = "atkalpha-key";
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_key>;
    key-gpio = <&gpio1 18 GPIO_ACTIVE_LOW>;
    status = "okay";
};
```

---

## 二、驱动代码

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
static struct cdev key_cdev;
static struct class *key_class;
static struct device *key_device;
static struct device_node *nd;
static int key_gpio;

/* 读取按键值 */
static int key_read_value(void)
{
    return gpio_get_value(key_gpio);
}

/* file_operations */
static int key_open(struct inode *inode, struct file *filp)
{
    return 0;
}

static int key_release(struct inode *inode, struct file *filp)
{
    return 0;
}

static ssize_t key_read(struct file *filp, char __user *buf,
                         size_t count, loff_t *ppos)
{
    int ret;
    unsigned char key_value;

    key_value = key_read_value();

    ret = copy_to_user(buf, &key_value, sizeof(key_value));

    return sizeof(key_value);
}

static struct file_operations key_fops = {
    .owner = THIS_MODULE,
    .open = key_open,
    .release = key_release,
    .read = key_read,
};

/* 模块入口 */
static int __init key_init(void)
{
    int ret;

    /* 1. 查找设备节点 */
    nd = of_find_compatible_node(NULL, NULL, "atkalpha-key");
    if (!nd) {
        printk("设备节点未找到!\n");
        return -EINVAL;
    }

    /* 2. 获取GPIO编号 */
    key_gpio = of_get_named_gpio(nd, "key-gpio", 0);
    if (key_gpio < 0) {
        printk("获取GPIO失败!\n");
        return -EINVAL;
    }

    /* 3. 申请GPIO */
    ret = gpio_request(key_gpio, "key");
    if (ret) {
        printk("申请GPIO失败!\n");
        return -EINVAL;
    }

    /* 4. 设置为输入 */
    ret = gpio_direction_input(key_gpio);
    if (ret) {
        printk("设置GPIO方向失败!\n");
        goto free_gpio;
    }

    /* 5. 注册字符设备 */
    alloc_chrdev_region(&devid, 0, 1, "key");
    cdev_init(&key_cdev, &key_fops);
    cdev_add(&key_cdev, devid, 1);

    key_class = class_create(THIS_MODULE, "key");
    key_device = device_create(key_class, NULL, devid, NULL, "key");

    return 0;

free_gpio:
    gpio_free(key_gpio);
    return -EINVAL;
}

/* 模块出口 */
static void __exit key_exit(void)
{
    gpio_free(key_gpio);

    cdev_del(&key_cdev);
    unregister_chrdev_region(devid, 1);
    device_destroy(key_class, devid);
    class_destroy(key_class);
}

module_init(key_init);
module_exit(key_exit);
MODULE_LICENSE("GPL");
```

---

## 三、测试应用程序

```c
#include <stdio.h>
#include <unistd.h>
#include <fcntl.h>

int main(int argc, char *argv[])
{
    int fd;
    unsigned char key_value;

    fd = open("/dev/key", O_RDWR);
    if (fd < 0) {
        printf("open failed!\n");
        return -1;
    }

    while (1) {
        read(fd, &key_value, sizeof(key_value));
        if (key_value == 0) {
            printf("KEY0 Pressed!\n");
        }
        usleep(100000);  // 100ms
    }

    close(fd);
    return 0;
}
```

---

## 四、编译与测试

```bash
# 编译驱动
make

# 加载驱动
insmod key.ko

# 测试
./test_app
# 按下KEY0会输出: KEY0 Pressed!
```

---

## 五、GPIO输入API总结

| 函数 | 功能 |
|------|------|
| `gpio_direction_input` | 设置为输入模式 |
| `gpio_get_value` | 读取GPIO值 |

---

## 相关笔记

- [[45_pinctrl和gpio子系统实验]] — GPIO子系统
- [[50_Linux 内核定时器实验]] — 定时器消抖

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第49章
