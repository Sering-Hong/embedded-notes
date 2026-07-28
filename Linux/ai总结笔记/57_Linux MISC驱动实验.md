---
tags:
  - Linux
  - ARM
  - 驱动开发
  - MISC
  - 杂项设备
  - miscdevice
status: 已完成
---

# Linux MISC驱动实验

## 实验目标

学习Linux **MISC驱动**框架，理解杂项设备的设计思想和使用方法，掌握简化字符设备驱动开发的技巧。

> [!tip] 前置知识
> 本篇基于 [[56_Linux自带的LED灯驱动实验]] 的内容，假设你已经掌握：
> - 字符设备驱动开发
> - platform驱动框架
> - 设备树配置

---

## 一、什么是MISC设备？

### 1.1 MISC设备简介

MISC设备（杂项设备）是Linux内核中的一种**简化字符设备**。当某些外设不适合单独分配主设备号时，可以使用MISC设备框架。

| 特性 | 字符设备 | MISC设备 |
|------|----------|----------|
| 主设备号 | 需要申请 | 固定10 |
| 次设备号 | 手动分配 | 自动分配 |
| 注册函数 | `cdev_add` | `misc_register` |
| 代码量 | 较多 | 较少 |

> [!note] 为什么需要MISC设备？
> 1. 节省主设备号资源
> 2. 简化驱动开发流程
> 3. 自动创建设备节点（`/dev/xxx`）

### 1.2 MISC设备的主设备号

```
MISC设备主设备号固定为10：
  /dev/
  ├── beep    (10, 1)    # 蜂鸣器
  ├── rtc0    (10, 135)  # RTC
  ├── ...
  └── xxx     (10, N)    # 其他MISC设备
```

---

## 二、miscdevice结构体

### 2.1 结构体定义

```c
struct miscdevice {
    int minor;                    // 次设备号（MISC_DYNAMIC_MINOR自动分配）
    const char *name;             // 设备名称（在/dev/下显示）
    const struct file_operations *fops;  // 文件操作集
    struct list_head list;        // 链表节点（内核内部使用）
    struct device *parent;        // 父设备
    struct device *this_device;   // 本设备
    const char *nodename;
    umode_t mode;
};
```

### 2.2 成员详解

| 成员 | 说明 | 示例 |
|------|------|------|
| `minor` | 次设备号 | `MISC_DYNAMIC_MINOR`（自动分配） |
| `name` | 设备名 | `"beep"` → `/dev/beep` |
| `fops` | 文件操作集 | `&beep_fops` |

> [!warning] 次设备号冲突
> 如果手动指定次设备号，必须确保不与其他MISC设备冲突。建议使用 `MISC_DYNAMIC_MINOR` 让内核自动分配。

---

## 三、MISC设备注册与注销

### 3.1 注册函数

```c
int misc_register(struct miscdevice *misc);
```

**功能**：注册一个MISC设备

**参数**：
- `misc`：miscdevice结构体指针

**返回值**：
- 0：成功
- 负数：失败

### 3.2 注销函数

```c
int misc_deregister(struct miscdevice *misc);
```

### 3.3 使用示例

```c
/* 定义MISC设备 */
static struct miscdevice beep_misc = {
    .minor = MISC_DYNAMIC_MINOR,  // 自动分配次设备号
    .name = "beep",               // 设备名称
    .fops = &beep_fops,           // 文件操作集
};

/* 在probe函数中注册 */
static int beep_probe(struct platform_device *pdev)
{
    int ret;

    /* 注册MISC设备 */
    ret = misc_register(&beep_misc);
    if (ret) {
        printk("misc_register failed!\n");
        return ret;
    }

    printk("beep probe!\n");
    return 0;
}

/* 在remove函数中注销 */
static int beep_remove(struct platform_device *pdev)
{
    /* 注销MISC设备 */
    misc_deregister(&beep_misc);
    printk("beep remove!\n");
    return 0;
}
```

---

## 四、完整MISC驱动示例（蜂鸣器）

### 4.1 驱动框架

```
┌─────────────────────────────────────────────────┐
│                  应用层                          │
│  open("/dev/beep") / ioctl(fd, BEEP_ON, 0)     │
└──────────────────────┬──────────────────────────┘
                       │ 系统调用
                       ▼
┌─────────────────────────────────────────────────┐
│              MISC设备框架                        │
│  misc_register() 自动创建/dev/beep              │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│            platform_driver                       │
│  probe() → 注册MISC设备                         │
│  beep_ioctl() → 控制GPIO                        │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│              GPIO硬件（蜂鸣器）                   │
└─────────────────────────────────────────────────┘
```

### 4.2 驱动代码

```c
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/init.h>
#include <linux/fs.h>
#include <linux/miscdevice.h>
#include <linux/uaccess.h>
#include <linux/io.h>
#include <linux/of.h>
#include <linux/of_gpio.h>
#include <linux/platform_device.h>

/* 蜂鸣器IO地址映射后的虚拟地址 */
static void __iomem *IMX6U_CCM_CCGR1;
static void __iomem *SW_MUX_GPIO1_IO03;
static void __iomem *SW_PAD_GPIO1_IO03;
static void __iomem *GPIO1_GDIR;
static void __iomem *GPIO1_DR;

/* 蜂鸣器控制命令 */
#define BEEP_ON   _IO('B', 0)   // 开启蜂鸣器
#define BEEP_OFF  _IO('B', 1)   // 关闭蜂鸣器

/* 文件操作集 */
static int beep_open(struct inode *inode, struct file *filp)
{
    return 0;
}

static int beep_release(struct inode *inode, struct file *filp)
{
    return 0;
}

static long beep_ioctl(struct file *filp, unsigned int cmd, unsigned long arg)
{
    switch (cmd) {
    case BEEP_ON:
        /* 设置GPIO输出高电平，蜂鸣器响 */
        writel(readl(GPIO1_DR) | (1 << 3), GPIO1_DR);
        break;

    case BEEP_OFF:
        /* 设置GPIO输出低电平，蜂鸣器停 */
        writel(readl(GPIO1_DR) & ~(1 << 3), GPIO1_DR);
        break;

    default:
        return -EINVAL;
    }
    return 0;
}

/* 文件操作集 */
static const struct file_operations beep_fops = {
    .owner          = THIS_MODULE,
    .open           = beep_open,
    .release        = beep_release,
    .unlocked_ioctl = beep_ioctl,
};

/* MISC设备 */
static struct miscdevice beep_misc = {
    .minor = MISC_DYNAMIC_MINOR,
    .name  = "beep",
    .fops  = &beep_fops,
};

/* platform_driver probe函数 */
static int beep_probe(struct platform_device *pdev)
{
    int ret;

    /* 1. 获取设备树属性 */
    /* ... 设备树解析代码 ... */

    /* 2. 初始化GPIO */
    /* ... GPIO初始化代码 ... */

    /* 3. 注册MISC设备 */
    ret = misc_register(&beep_misc);
    if (ret) {
        printk("misc_register failed!\n");
        return ret;
    }

    printk("beep probe!\n");
    return 0;
}

/* platform_driver remove函数 */
static int beep_remove(struct platform_device *pdev)
{
    /* 注销MISC设备 */
    misc_deregister(&beep_misc);
    printk("beep remove!\n");
    return 0;
}

/* 设备树匹配表 */
static const struct of_device_id beep_of_match[] = {
    { .compatible = "alientek,beep" },
    { /* Sentinel */ },
};

/* platform_driver */
static struct platform_driver beep_driver = {
    .driver = {
        .name = "beep",
        .of_match_table = beep_of_match,
    },
    .probe  = beep_probe,
    .remove = beep_remove,
};

module_platform_driver(beep_driver);

MODULE_LICENSE("GPL");
MODULE_AUTHOR("ALIENTEK");
MODULE_DESCRIPTION("BEEP MISC Driver");
```

### 4.3 应用程序

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <stdlib.h>
#include <string.h>
#include <sys/ioctl.h>

/* 蜂鸣器控制命令 */
#define BEEP_ON   _IO('B', 0)
#define BEEP_OFF  _IO('B', 1)

int main(int argc, char *argv[])
{
    int fd, ret;
    char *filename;

    if (argc != 2) {
        printf("Usage: %s <dev/xxx>\n", argv[0]);
        return -1;
    }

    filename = argv[1];

    /* 打开蜂鸣器设备 */
    fd = open(filename, O_RDWR);
    if (fd < 0) {
        printf("open %s failed!\n", filename);
        return -1;
    }

    /* 蜂鸣器响 */
    ioctl(fd, BEEP_ON);
    sleep(1);

    /* 蜂鸣器停 */
    ioctl(fd, BEEP_OFF);

    close(fd);
    return 0;
}
```

---

## 五、MISC设备注册流程

### 5.1 内部实现原理

```c
/* misc_register内部会做以下事情： */
int misc_register(struct miscdevice *misc)
{
    /* 1. 如果次设备号是MISC_DYNAMIC_MINOR，自动分配 */
    if (misc->minor == MISC_DYNAMIC_MINOR) {
        /* 从misc_minors数组中找一个空闲位置 */
    }

    /* 2. 初始化设备 */
    misc->this_device = device_create(misc_class, misc->parent,
                                      MKDEV(MISC_MAJOR, misc->minor),
                                      misc, "%s", misc->name);

    /* 3. 加入misc_list链表 */
    list_add(&misc->list, &misc_list);

    return 0;
}
```

### 5.2 设备节点自动创建

```
misc_register
    │
    ▼
device_create
    │
    ▼
/dev/beep  ← 自动创建
```

---

## 六、MISC设备与字符设备对比

### 6.1 代码量对比

| 操作 | 字符设备 | MISC设备 |
|------|----------|----------|
| 申请设备号 | `alloc_chrdev_region` | 自动（主设备号10） |
| 初始化cdev | `cdev_init` + `cdev_add` | 不需要 |
| 创建类 | `class_create` | 不需要 |
| 创建设备 | `device_create` | 自动 |
| 注销 | 逐个注销 | `misc_deregister` |

### 6.2 适用场景

| 场景 | 推荐方式 |
|------|----------|
| 简单外设（蜂鸣器、LED） | MISC设备 |
| 复杂设备（摄像头、网卡） | 字符设备 |
| 需要自定义主设备号 | 字符设备 |

---

## 七、常见问题

### 7.1 misc_register失败

```bash
# 检查次设备号是否冲突
cat /proc/misc

# 检查设备节点是否存在
ls -la /dev/beep
```

### 7.2 应用程序无法打开设备

```bash
# 检查权限
chmod 666 /dev/beep

# 或者使用sudo
sudo ./beep_app /dev/beep
```

---

## 相关笔记

- [[56_Linux自带的LED灯驱动实验]] - LED驱动
- [[40_字符设备驱动开发]] - 字符设备基础
- [[54_platform设备驱动实验]] - platform驱动
- [[46_Linux蜂鸣器实验]] - 蜂鸣器硬件
