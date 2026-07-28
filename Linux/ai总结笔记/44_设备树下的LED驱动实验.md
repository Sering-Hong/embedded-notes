---
tags:
  - Linux
  - ARM
  - 驱动开发
  - LED
  - 设备树
  - OF函数
status: 已完成
---

# 设备树下的LED驱动实验

## 实验目标

将LED驱动改为**基于设备树**的方式，学习从设备树获取硬件信息。

> [!tip] 前置知识
> 本篇基于 [[43_Linux设备树]] 和 [[42_新字符设备驱动实验]] 的内容，假设你已经掌握：
> - 设备树语法
> - 字符设备驱动框架

---

## 一、驱动改造思路

### 1.1 对比：无设备树 vs 有设备树

| 方面 | 无设备树 | 有设备树 |
|------|----------|----------|
| 硬件信息 | 驱动代码中硬编码 | 设备树中描述 |
| 地址获取 | 直接定义宏 | 从设备树读取 |
| 可移植性 | 差（修改代码） | **好（修改设备树）** |

### 1.2 改造流程

```
1. 修改设备树（添加设备节点）
2. 编译设备树（make dtbs）
3. 编写驱动（从设备树读取属性）
4. 测试验证
```

---

## 二、修改设备树

### 2.1 添加LED设备节点

在`imx6ull-alientek-emmc.dts`的根节点下添加：

```dts
/ {
    ...

    alphaled {
        #address-cells = <1>;
        #size-cells = <1>;
        compatible = "atkalpha-led";
        status = "okay";
        reg = <  0x020C406C 0x04    /* CCM_CCGR1 */
                 0x020E0068 0x04    /* SW_MUX_GPIO1_IO03 */
                 0x020E02F4 0x04    /* SW_PAD_GPIO1_IO03 */
                 0x0209C000 0x04    /* GPIO1_DR */
                 0x0209C004 0x04 >; /* GPIO1_GDIR */
    };
};
```

### 2.2 编译设备树

```bash
make dtbs
```

### 2.3 验证设备节点

```bash
# 使用新dtb启动后
ls /proc/device-tree/alphaled/
cat /proc/device-tree/alphaled/compatible
# 输出: atkalpha-led
```

---

## 三、驱动程序编写

### 3.1 从设备树获取寄存器地址

```c
#include <linux/of.h>
#include <linux/of_address.h>

struct device_node *nd;
struct resource res;
int ret;

/* 1. 查找设备节点 */
nd = of_find_compatible_node(NULL, NULL, "atkalpha-led");
if (!nd) {
    printk("设备节点未找到!\n");
    return -EINVAL;
}

/* 2. 获取reg属性（寄存器地址） */
ret = of_address_to_resource(nd, 0, &res);
/* res.start = CCM_CCGR1地址 */

ret = of_address_to_resource(nd, 1, &res);
/* res.start = SW_MUX地址 */
```

### 3.2 使用ioremap映射地址

```c
static void __iomem *IMX6U_CCM_CCGR1;
static void __iomem *IMX6U_SW_MUX_GPIO1_IO03;
static void __iomem *IMX6U_SW_PAD_GPIO1_IO03;
static void __iomem *IMX6U_GPIO1_DR;
static void __iomem *IMX6U_GPIO1_GDIR;

/* 获取reg属性值 */
u32 reg_data[10];
of_property_read_u32_array(nd, "reg", reg_data, 10);

/* ioremap地址映射 */
IMX6U_CCM_CCGR1 = ioremap(reg_data[0], reg_data[1]);
IMX6U_SW_MUX_GPIO1_IO03 = ioremap(reg_data[2], reg_data[3]);
IMX6U_SW_PAD_GPIO1_IO03 = ioremap(reg_data[4], reg_data[5]);
IMX6U_GPIO1_DR = ioremap(reg_data[6], reg_data[7]);
IMX6U_GPIO1_GDIR = ioremap(reg_data[8], reg_data[9]);
```

### 3.3 完整驱动代码

```c
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/init.h>
#include <linux/fs.h>
#include <linux/cdev.h>
#include <linux/device.h>
#include <linux/of.h>
#include <linux/of_address.h>
#include <asm/io.h>

static dev_t devid;
static struct cdev led_cdev;
static struct class *led_class;
static struct device *led_device;
static struct device_node *nd;

/* 寄存器虚拟地址 */
static void __iomem *CCM_CCGR1;
static void __iomem *SW_MUX_GPIO1_IO03;
static void __iomem *SW_PAD_GPIO1_IO03;
static void __iomem *GPIO1_DR;
static void __iomem *GPIO1_GDIR;

/* LED开关 */
static void led_switch(u8 status)
{
    u32 val = readl(GPIO1_DR);
    if (status == 0)       // 关闭
        val |= (1 << 3);
    else                   // 打开
        val &= ~(1 << 3);
    writel(val, GPIO1_DR);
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
    u32 regdata[10];
    u32 val;
    int ret;

    /* 1. 查找设备节点 */
    nd = of_find_compatible_node(NULL, NULL, "atkalpha-led");
    if (!nd) {
        printk("alphaled节点未找到!\n");
        return -EINVAL;
    }

    /* 2. 从设备树获取寄存器地址 */
    ret = of_property_read_u32_array(nd, "reg", regdata, 10);
    if (ret < 0) {
        printk("读取reg属性失败!\n");
        return -EINVAL;
    }

    /* 3. 地址映射 */
    CCM_CCGR1 = ioremap(regdata[0], regdata[1]);
    SW_MUX_GPIO1_IO03 = ioremap(regdata[2], regdata[3]);
    SW_PAD_GPIO1_IO03 = ioremap(regdata[4], regdata[5]);
    GPIO1_DR = ioremap(regdata[6], regdata[7]);
    GPIO1_GDIR = ioremap(regdata[8], regdata[9]);

    /* 4. 初始化GPIO */
    val = readl(CCM_CCGR1);
    val &= ~(3 << 26);
    val |= (3 << 26);  // 使能GPIO1时钟
    writel(val, CCM_CCGR1);

    writel(5, SW_MUX_GPIO1_IO03);      // 复用为GPIO
    writel(0x10B0, SW_PAD_GPIO1_IO03); // 电气属性

    val = readl(GPIO1_GDIR);
    val |= (1 << 3);                   // 输出模式
    writel(val, GPIO1_GDIR);

    val = readl(GPIO1_DR);
    val |= (1 << 3);                   // 默认关闭LED
    writel(val, GPIO1_DR);

    /* 5. 注册字符设备 */
    alloc_chrdev_region(&devid, 0, 1, "dtsled");
    cdev_init(&led_cdev, &led_fops);
    cdev_add(&led_cdev, devid, 1);

    led_class = class_create(THIS_MODULE, "dtsled");
    led_device = device_create(led_class, NULL, devid, NULL, "dtsled");

    return 0;
}

/* 模块出口 */
static void __exit led_exit(void)
{
    iounmap(CCM_CCGR1);
    iounmap(SW_MUX_GPIO1_IO03);
    iounmap(SW_PAD_GPIO1_IO03);
    iounmap(GPIO1_DR);
    iounmap(GPIO1_GDIR);

    cdev_del(&led_cdev);
    unregister_chrdev_region(devid, 1);
    device_destroy(led_class, devid);
    class_destroy(led_class);
}

module_init(led_init);
module_exit(led_exit);
MODULE_LICENSE("GPL");
MODULE_AUTHOR("ALIENTEK");
```

---

## 四、测试应用程序

```c
#include <stdio.h>
#include <unistd.h>
#include <fcntl.h>

int main(int argc, char *argv[])
{
    int fd;
    unsigned char buf[1];

    if (argc != 3) {
        printf("Usage: %s <dev> <on|off>\n", argv[0]);
        return -1;
    }

    fd = open(argv[1], O_RDWR);
    if (fd < 0) {
        printf("open %s failed!\n", argv[1]);
        return -1;
    }

    buf[0] = strcmp(argv[2], "on") ? 0 : 1;
    write(fd, buf, 1);
    close(fd);

    return 0;
}
```

---

## 五、编译与测试

```bash
# 编译设备树
make dtbs

# 编译驱动
make

# 拷贝到开发板并测试
insmod dtsled.ko
./test_app /dev/dtsled on
./test_app /dev/dtsled off
```

---

## 六、关键OF函数

| 函数 | 功能 | 示例 |
|------|------|------|
| `of_find_compatible_node` | 查找节点 | `of_find_compatible_node(NULL, NULL, "atkalpha-led")` |
| `of_property_read_u32_array` | 读取u32数组 | `of_property_read_u32_array(nd, "reg", data, 10)` |
| `of_property_read_string` | 读取字符串 | `of_property_read_string(nd, "compatible", &str)` |
| `of_address_to_resource` | 获取地址资源 | `of_address_to_resource(nd, 0, &res)` |

---

## 七、常见问题

### 7.1 设备节点未找到

**检查：** compatible字符串是否与设备树一致

### 7.2 寄存器地址错误

**检查：** 设备树reg属性是否正确

---

## 相关笔记

- [[43_Linux设备树]] — 设备树语法
- [[45_pinctrl和gpio子系统实验]] — GPIO子系统

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第44章
