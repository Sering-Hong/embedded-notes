---
tags:
  - Linux
  - ARM
  - 驱动开发
  - LED
  - GPIO
  - ioremap
status: 已完成
---

# 嵌入式Linux LED驱动开发实验

## 实验目标

编写第一个真正的Linux LED驱动，掌握**地址映射**和**IO内存访问**。

> [!tip] 前置知识
> 本篇基于 [[40_字符设备驱动开发]] 的内容，假设你已经掌握：
> - 字符设备驱动框架
> - Linux模块编程

---

## 一、Linux驱动开发要点

### 1.1 与裸机的区别

| 方面 | 裸机 | Linux驱动 |
|------|------|-----------|
| 地址访问 | 直接访问物理地址 | 需要地址映射 |
| 框架 | 无 | 必须符合Linux框架 |
| 编译 | 交叉编译直接运行 | 编译为内核模块 |

### 1.2 地址映射原理

```
物理地址空间                    虚拟地址空间
┌─────────────┐              ┌─────────────┐
│ 0x020E0068  │   ioremap    │ 0xF8000000  │
│ (GPIO寄存器) │ ──────────→ │ (映射后)     │
└─────────────┘              └─────────────┘

MMU将物理地址映射到虚拟地址
驱动程序操作虚拟地址，MMU自动转换为物理地址
```

---

## 二、地址映射函数

### 2.1 ioremap函数

**功能：** 将物理地址映射为虚拟地址

```c
#include <asm/io.h>

// 函数原型
void __iomem *ioremap(phys_addr_t phys_addr, size_t size);

// 参数：
//   phys_addr: 物理起始地址
//   size: 映射大小（字节）
// 返回值：映射后的虚拟地址

// 使用示例
#define GPIO1_DR_BASE   (0x0209C000)
static void __iomem *GPIO1_DR;

GPIO1_DR = ioremap(GPIO1_DR_BASE, 4);  // 映射4字节
```

### 2.2 iounmap函数

**功能：** 释放ioremap映射

```c
void iounmap(volatile void __iomem *addr);

// 使用示例
iounmap(GPIO1_DR);
```

---

## 三、IO内存访问函数

### 3.1 读操作函数

```c
u8  readb(const volatile void __iomem *addr)   // 8位读
u16 readw(const volatile void __iomem *addr)   // 16位读
u32 readl(const volatile void __iomem *addr)   // 32位读
```

### 3.2 写操作函数

```c
void writeb(u8 value, volatile void __iomem *addr)   // 8位写
void writew(u16 value, volatile void __iomem *addr)   // 16位写
void writel(u32 value, volatile void __iomem *addr)   // 32位写
```

### 3.3 使用示例

```c
// 读取GPIO1_DR寄存器
u32 val = readl(GPIO1_DR);

// 写入GPIO1_DR寄存器
writel(0x08, GPIO1_DR);  // 设置GPIO1_IO03输出高电平
```

> [!warning] 不要直接使用指针
> Linux内核推荐使用readl/writel，而不是直接解引用指针。

---

## 四、LED驱动实现

### 4.1 GPIO寄存器定义

```c
/* GPIO寄存器物理地址 */
#define GPIO1_DR_BASE           (0x0209C000)
#define GPIO1_GDIR_BASE         (0x0209C004)
#define GPIO1_PSR_BASE          (0x0209C008)

/* IO复用寄存器 */
#define SW_MUX_GPIO1_IO03_BASE  (0x020E0068)
#define SW_PAD_GPIO1_IO03_BASE  (0x020E02F4)

/* 时钟寄存器 */
#define CCM_CCGR1_BASE          (0x020C406C)
```

### 4.2 虚拟地址变量

```c
static void __iomem *IMX6U_GPIO1_DR;
static void __iomem *IMX6U_GPIO1_GDIR;
static void __iomem *IMX6U_SW_MUX_GPIO1_IO03;
static void __iomem *IMX6U_SW_PAD_GPIO1_IO03;
static void __iomem *IMX6U_CCM_CCGR1;
```

### 4.3 LED驱动完整代码

```c
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/init.h>
#include <linux/fs.h>
#include <linux/cdev.h>
#include <linux/io.h>

#define LED_MAJOR   200
#define LED_NAME    "led"

/* GPIO寄存器 */
#define GPIO1_DR_BASE           (0x0209C000)
#define GPIO1_GDIR_BASE         (0x0209C004)
#define SW_MUX_GPIO1_IO03_BASE  (0x020E0068)
#define SW_PAD_GPIO1_IO03_BASE  (0x020E02F4)
#define CCM_CCGR1_BASE          (0x020C406C)

static void __iomem *GPIO1_DR;
static void __iomem *GPIO1_GDIR;
static void __iomem *SW_MUX_GPIO1_IO03;
static void __iomem *SW_PAD_GPIO1_IO03;
static void __iomem *CCM_CCGR1;

static struct cdev led_cdev;
static struct class *led_class;
static struct device *led_device;

/* LED开关 */
void led_switch(u8 status)
{
    u32 val = 0;
    val = readl(GPIO1_DR);
    if(status == 0)      // 关闭
        val |= (1 << 3);
    else                 // 打开
        val &= ~(1 << 3);
    writel(val, GPIO1_DR);
}

/* open */
static int led_open(struct inode *inode, struct file *filp)
{
    return 0;
}

/* release */
static int led_release(struct inode *inode, struct file *filp)
{
    return 0;
}

/* write */
static ssize_t led_write(struct file *filp, const char __user *buf,
                          size_t count, loff_t *ppos)
{
    int ret;
    u8 databuf[1];

    ret = copy_from_user(databuf, buf, count);
    if(ret < 0)
        return -EFAULT;

    led_switch(databuf[0]);
    return 0;
}

/* file_operations */
static struct file_operations led_fops = {
    .owner = THIS_MODULE,
    .open = led_open,
    .release = led_release,
    .write = led_write,
};

/* 模块入口 */
static int __init led_init(void)
{
    u32 val = 0;

    /* 1. 地址映射 */
    CCM_CCGR1 = ioremap(CCM_CCGR1_BASE, 4);
    SW_MUX_GPIO1_IO03 = ioremap(SW_MUX_GPIO1_IO03_BASE, 4);
    SW_PAD_GPIO1_IO03 = ioremap(SW_PAD_GPIO1_IO03_BASE, 4);
    GPIO1_GDIR = ioremap(GPIO1_GDIR_BASE, 4);
    GPIO1_DR = ioremap(GPIO1_DR_BASE, 4);

    /* 2. 使能GPIO1时钟 */
    val = readl(CCM_CCGR1);
    val &= ~(3 << 26);
    val |= (3 << 26);
    writel(val, CCM_CCGR1);

    /* 3. 设置IO复用为GPIO */
    writel(5, SW_MUX_GPIO1_IO03);

    /* 4. 设置IO属性 */
    writel(0x10B0, SW_PAD_GPIO1_IO03);

    /* 5. 设置GPIO1_IO03为输出 */
    val = readl(GPIO1_GDIR);
    val |= (1 << 3);
    writel(val, GPIO1_GDIR);

    /* 6. 默认关闭LED */
    val = readl(GPIO1_DR);
    val |= (1 << 3);
    writel(val, GPIO1_DR);

    /* 7. 注册字符设备 */
    register_chrdev_region(MKDEV(LED_MAJOR, 0), 1, LED_NAME);
    cdev_init(&led_cdev, &led_fops);
    cdev_add(&led_cdev, MKDEV(LED_MAJOR, 0), 1);

    /* 8. 创建设备节点 */
    led_class = class_create(THIS_MODULE, LED_NAME);
    led_device = device_create(led_class, NULL, MKDEV(LED_MAJOR, 0),
                               NULL, LED_NAME);

    return 0;
}

/* 模块出口 */
static void __exit led_exit(void)
{
    /* 取消地址映射 */
    iounmap(CCM_CCGR1);
    iounmap(SW_MUX_GPIO1_IO03);
    iounmap(SW_PAD_GPIO1_IO03);
    iounmap(GPIO1_GDIR);
    iounmap(GPIO1_DR);

    /* 注销设备 */
    cdev_del(&led_cdev);
    unregister_chrdev_region(MKDEV(LED_MAJOR, 0), 1);
    device_destroy(led_class, MKDEV(LED_MAJOR, 0));
    class_destroy(led_class);
}

module_init(led_init);
module_exit(led_exit);
MODULE_LICENSE("GPL");
MODULE_AUTHOR("ALIENTEK");
```

---

## 五、测试应用程序

```c
#include <stdio.h>
#include <unistd.h>
#include <fcntl.h>

int main(int argc, char *argv[])
{
    int fd;
    unsigned char buf[1];

    if(argc != 3) {
        printf("Usage: %s <dev> <on|off>\n", argv[0]);
        return -1;
    }

    fd = open(argv[1], O_RDWR);
    if(fd < 0) {
        printf("open %s failed!\n", argv[1]);
        return -1;
    }

    if(!strcmp(argv[2], "on"))
        buf[0] = 1;
    else
        buf[0] = 0;

    write(fd, buf, 1);
    close(fd);

    return 0;
}
```

---

## 六、编译与测试

### 6.1 编译驱动

```makefile
obj-m := led.o

KDIR := /home/user/linux/kernel
PWD := $(shell pwd)

all:
    make -C $(KDIR) M=$(PWD) modules

clean:
    make -C $(KDIR) M=$(PWD) clean
```

### 6.2 测试命令

```bash
# 编译
make

# 拷贝到开发板
scp led.ko root@192.168.1.50:/lib/modules/

# 加载驱动
insmod led.ko

# 测试
./test_app /dev/led on    # 点亮
./test_app /dev/led off   # 熄灭

# 卸载驱动
rmmod led
```

---

## 七、Makefile修改

本章使用内核Makefile编译驱动模块。

---

## 八、常见问题

### 8.1 insmod报错：Invalid module format

**原因：** 内核版本不匹配

**解决：** 使用编译内核时的同一套工具链编译驱动

### 8.2 设备节点未创建

**检查：** `class_create`和`device_create`是否成功

---

## 相关笔记

- [[40_字符设备驱动开发]] — 字符设备框架
- [[42_新字符设备驱动实验]] — 新字符设备框架

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第41章
