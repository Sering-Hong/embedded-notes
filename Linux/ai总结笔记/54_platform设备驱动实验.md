---
tags:
  - Linux
  - ARM
  - 驱动开发
  - platform
  - 总线驱动模型
  - 设备驱动分离
status: 已完成
---

# platform设备驱动实验

## 实验目标

学习Linux **platform平台驱动模型**，理解驱动分离与分层思想，掌握platform驱动和设备的编写方法。

> [!tip] 前置知识
> 本篇基于 [[53_异步通知实验]] 的内容，假设你已经掌握：
> - 字符设备驱动框架
> - 设备树基础
> - 模块编程

---

## 一、驱动分离与分层

### 1.1 为什么需要驱动分离？

**传统方式的问题：**

```
平台A ─┐
平台B ─┼─ MPU6050驱动（每平台一份） → 代码重复！
平台C ─┘
```

**分离后：**

```
平台A I2C主机驱动 ─┐
平台B I2C主机驱动 ─┼─ 核心层 ─ MPU6050设备驱动（只需一份）
平台C I2C主机驱动 ─┘
```

### 1.2 总线-驱动-设备模型

```
┌─────────────────────────────────────────────────────────┐
│                      总线 (bus)                          │
│                    match() 匹配函数                      │
├─────────────────────┬───────────────────────────────────┤
│     驱动 (driver)    │           设备 (device)           │
│  ┌───────────────┐   │  ┌───────────────┐               │
│  │ probe()       │   │  │ 资源信息      │               │
│  │ remove()      │   │  │ - 寄存器地址  │               │
│  │ of_match_table│   │  │ - 中断号      │               │
│  └───────────────┘   │  │ - GPIO编号    │               │
│                       │  └───────────────┘               │
└─────────────────────┴───────────────────────────────────┘
```

> [!note] 核心思想
> - **驱动**：负责"怎么操作"（代码逻辑）
> - **设备**：负责"操作什么"（硬件信息）
> - **总线**：负责"匹配"驱动和设备

### 1.3 驱动分层

```
┌─────────────────────────────────────────┐
│           用户空间应用程序               │
├─────────────────────────────────────────┤
│           系统调用层 (VFS)              │
├─────────────────────────────────────────┤
│           设备驱动框架层                │
│      (input子系统、ALSA等)             │
├─────────────────────────────────────────┤
│           具体设备驱动层                │
│        (我们的驱动代码)                │
├─────────────────────────────────────────┤
│           硬件设备                      │
└─────────────────────────────────────────┘
```

---

## 二、platform总线

### 2.1 bus_type结构体

```c
struct bus_type {
    const char *name;
    int (*match)(struct device *dev, struct device_driver *drv);
    // ... 其他成员
};
```

### 2.2 platform总线实例

```c
// drivers/base/platform.c
struct bus_type platform_bus_type = {
    .name = "platform",
    .match = platform_match,
    // ...
};
```

### 2.3 匹配函数 platform_match

```c
static int platform_match(struct device *dev, struct device_driver *drv)
{
    // 1. OF类型匹配（设备树）
    if (of_driver_match_device(dev, drv))
        return 1;

    // 2. ACPI匹配
    if (acpi_driver_match_device(dev, drv))
        return 1;

    // 3. id_table匹配
    if (pdrv->id_table)
        return platform_match_id(pdrv->id_table, pdev) != NULL;

    // 4. name字段匹配
    return (strcmp(pdev->name, drv->name) == 0);
}
```

**匹配优先级：**

| 优先级 | 匹配方式 | 说明 |
|--------|----------|------|
| 1 | OF匹配 | 设备树compatible属性 |
| 2 | ACPI匹配 | ACPI设备 |
| 3 | id_table匹配 | 驱动ID表 |
| 4 | name匹配 | 设备和驱动name字段相同 |

---

## 三、platform驱动

### 3.1 platform_driver结构体

```c
struct platform_driver {
    int (*probe)(struct platform_device *);     // 匹配成功后调用
    int (*remove)(struct platform_device *);    // 卸载时调用
    void (*shutdown)(struct platform_device *);
    int (*suspend)(struct platform_device *, pm_message_t state);
    int (*resume)(struct platform_device *);
    struct device_driver driver;
    const struct platform_device_id *id_table;
};
```

### 3.2 device_driver结构体

```c
struct device_driver {
    const char *name;
    struct bus_type *bus;
    struct module *owner;
    const struct of_device_id *of_match_table;  // 设备树匹配表
    // ...
};
```

### 3.3 of_device_id结构体

```c
struct of_device_id {
    char name[32];
    char type[32];
    char compatible[128];  // compatible字符串，用于设备树匹配
    const void *data;
};
```

### 3.4 platform驱动框架

```c
#include <linux/platform_device.h>

/* 1. 定义匹配表 */
static const struct of_device_id xxx_of_match[] = {
    { .compatible = "mycompany,my-device" },
    { /* Sentinel */ }  // 必须以空项结尾
};

/* 2. probe函数 */
static int xxx_probe(struct platform_device *pdev)
{
    // 匹配成功后执行
    // 初始化硬件、注册字符设备等
    return 0;
}

/* 3. remove函数 */
static int xxx_remove(struct platform_device *pdev)
{
    // 卸载时执行
    // 释放资源、注销字符设备等
    return 0;
}

/* 4. 定义platform_driver */
static struct platform_driver xxx_driver = {
    .driver = {
        .name = "my-device",           // 驱动名字
        .of_match_table = xxx_of_match, // 设备树匹配表
    },
    .probe = xxx_probe,
    .remove = xxx_remove,
};

/* 5. 模块入口 */
static int __init xxx_init(void)
{
    return platform_driver_register(&xxx_driver);
}

/* 6. 模块出口 */
static void __exit xxx_exit(void)
{
    platform_driver_unregister(&xxx_driver);
}

module_init(xxx_init);
module_exit(xxx_exit);
MODULE_LICENSE("GPL");
```

> [!tip] 简化写法
> 使用 `module_platform_driver(xxx_driver)` 宏替代module_init/exit：
> ```c
> module_platform_driver(xxx_driver);
> ```

---

## 四、platform设备

### 4.1 platform_device结构体

```c
struct platform_device {
    const char *name;           // 设备名字
    int id;
    struct device dev;
    u32 num_resources;
    struct resource *resource;  // 设备资源
};
```

### 4.2 resource结构体

```c
struct resource {
    resource_size_t start;  // 资源起始地址
    resource_size_t end;    // 资源结束地址
    const char *name;
    unsigned long flags;    // 资源类型
};
```

**资源类型：**

| 标志 | 说明 |
|------|------|
| `IORESOURCE_MEM` | 内存资源（寄存器地址） |
| `IORESOURCE_IRQ` | 中断资源 |

### 4.3 platform设备框架（无设备树）

```c
#include <linux/platform_device.h>

/* 1. 定义资源 */
static struct resource xxx_resources[] = {
    [0] = {
        .start = 0x0209C000,                    // GPIO1_DR地址
        .end   = 0x0209C000 + 4 - 1,
        .flags = IORESOURCE_MEM,
    },
    [1] = {
        .start = 0x0209C004,                    // GPIO1_GDIR地址
        .end   = 0x0209C004 + 4 - 1,
        .flags = IORESOURCE_MEM,
    },
};

/* 2. 定义platform_device */
static struct platform_device xxx_device = {
    .name = "my-device",  // 必须与驱动的name相同
    .id = -1,
    .num_resources = ARRAY_SIZE(xxx_resources),
    .resource = xxx_resources,
    .dev = {
        .release = xxx_release,
    },
};

/* 3. 模块入口 */
static int __init xxx_device_init(void)
{
    return platform_device_register(&xxx_device);
}

/* 4. 模块出口 */
static void __exit xxx_device_exit(void)
{
    platform_device_unregister(&xxx_device);
}

module_init(xxx_device_init);
module_exit(xxx_device_exit);
```

---

## 五、probe函数中获取资源

### 5.1 获取内存资源

```c
static int xxx_probe(struct platform_device *pdev)
{
    struct resource *res;
    void __iomem *base;

    // 获取第0个内存资源
    res = platform_get_resource(pdev, IORESOURCE_MEM, 0);
    if (!res) {
        dev_err(&pdev->dev, "No MEM resource\n");
        return -ENXIO;
    }

    // 映射寄存器
    base = ioremap(res->start, resource_size(res));

    // 使用寄存器
    writel(value, base + offset);

    return 0;
}
```

### 5.2 获取中断资源

```c
int irq;

irq = platform_get_irq(pdev, 0);
if (irq < 0) {
    dev_err(&pdev->dev, "No IRQ resource\n");
    return irq;
}

// 申请中断
request_irq(irq, xxx_handler, IRQF_TRIGGER_FALLING, "my-device", dev);
```

### 5.3 获取自定义资源

```c
struct resource *res;

// 获取所有资源
for (i = 0; i < pdev->num_resources; i++) {
    res = platform_get_resource(pdev, IORESOURCE_MEM, i);
    if (res) {
        printk("Resource %d: %pR\n", i, res);
    }
}
```

---

## 六、完整示例：LED platform驱动

### 6.1 设备文件 (leddevice.c)

```c
#include <linux/platform_device.h>

/* 寄存器地址定义 */
#define CCM_CCGR1_BASE           (0x020C406C)
#define SW_MUX_GPIO1_IO03_BASE   (0x020E0068)
#define SW_PAD_GPIO1_IO03_BASE   (0x020E02F4)
#define GPIO1_DR_BASE            (0x0209C000)
#define GPIO1_GDIR_BASE          (0x0209C004)
#define REGISTER_LENGTH          4

/* 资源定义 */
static struct resource led_resources[] = {
    [0] = { .start = CCM_CCGR1_BASE,         .end = CCM_CCGR1_BASE + REGISTER_LENGTH - 1,         .flags = IORESOURCE_MEM },
    [1] = { .start = SW_MUX_GPIO1_IO03_BASE, .end = SW_MUX_GPIO1_IO03_BASE + REGISTER_LENGTH - 1, .flags = IORESOURCE_MEM },
    [2] = { .start = SW_PAD_GPIO1_IO03_BASE, .end = SW_PAD_GPIO1_IO03_BASE + REGISTER_LENGTH - 1, .flags = IORESOURCE_MEM },
    [3] = { .start = GPIO1_DR_BASE,          .end = GPIO1_DR_BASE + REGISTER_LENGTH - 1,          .flags = IORESOURCE_MEM },
    [4] = { .start = GPIO1_GDIR_BASE,        .end = GPIO1_GDIR_BASE + REGISTER_LENGTH - 1,        .flags = IORESOURCE_MEM },
};

/* 释放函数 */
static void led_release(struct device *dev)
{
    printk("led device released!\r\n");
}

/* platform设备 */
static struct platform_device leddevice = {
    .name = "imx6ul-led",  // 必须与驱动name相同
    .id = -1,
    .dev = { .release = led_release },
    .num_resources = ARRAY_SIZE(led_resources),
    .resource = led_resources,
};

static int __init leddevice_init(void)
{
    return platform_device_register(&leddevice);
}

static void __exit leddevice_exit(void)
{
    platform_device_unregister(&leddevice);
}

module_init(leddevice_init);
module_exit(leddevice_exit);
MODULE_LICENSE("GPL");
```

### 6.2 驱动文件 (leddriver.c)

```c
#include <linux/platform_device.h>

/* 寄存器虚拟地址 */
static void __iomem *IMX6U_CCM_CCGR1;
static void __iomem *SW_MUX_GPIO1_IO03;
static void __iomem *SW_PAD_GPIO1_IO03;
static void __iomem *GPIO1_DR;
static void __iomem *GPIO1_GDIR;

/* LED开关 */
void led0_switch(u8 sta)
{
    u32 val = 0;
    if (sta == LEDON) {
        val = readl(GPIO1_DR);
        val &= ~(1 << 3);
        writel(val, GPIO1_DR);
    } else {
        val = readl(GPIO1_DR);
        val |= (1 << 3);
        writel(val, GPIO1_DR);
    }
}

/* probe函数 */
static int led_probe(struct platform_device *pdev)
{
    int i;
    struct resource *ledsource[5];
    int ressize[5];

    printk("led driver and device has matched!\r\n");

    /* 1. 获取资源 */
    for (i = 0; i < 5; i++) {
        ledsource[i] = platform_get_resource(pdev, IORESOURCE_MEM, i);
        if (!ledsource[i]) {
            return -ENXIO;
        }
        ressize[i] = resource_size(ledsource[i]);
    }

    /* 2. 映射寄存器 */
    IMX6U_CCM_CCGR1 = ioremap(ledsource[0]->start, ressize[0]);
    SW_MUX_GPIO1_IO03 = ioremap(ledsource[1]->start, ressize[1]);
    SW_PAD_GPIO1_IO03 = ioremap(ledsource[2]->start, ressize[2]);
    GPIO1_DR = ioremap(ledsource[3]->start, ressize[3]);
    GPIO1_GDIR = ioremap(ledsource[4]->start, ressize[4]);

    /* 3. 初始化GPIO */
    // 使能时钟
    writel(0xFFFFFFFF, IMX6U_CCM_CCGR1);
    // 配置复用
    writel(5, SW_MUX_GPIO1_IO03);
    writel(0x10B0, SW_PAD_GPIO1_IO03);
    // 设置输出
    writel(1 << 3, GPIO1_GDIR);
    // 默认关闭LED
    writel(1 << 3, GPIO1_DR);

    /* 4. 注册字符设备 */
    // ... 标准字符设备注册流程

    return 0;
}

/* remove函数 */
static int led_remove(struct platform_device *pdev)
{
    // 释放资源
    iounmap(IMX6U_CCM_CCGR1);
    iounmap(SW_MUX_GPIO1_IO03);
    iounmap(SW_PAD_GPIO1_IO03);
    iounmap(GPIO1_DR);
    iounmap(GPIO1_GDIR);

    // 注销字符设备
    cdev_del(&leddev.cdev);
    unregister_chrdev_region(leddev.devid, 1);
    device_destroy(leddev.class, leddev.devid);
    class_destroy(leddev.class);

    return 0;
}

/* platform驱动 */
static struct platform_driver led_driver = {
    .driver = {
        .name = "imx6ul-led",  // 必须与设备name相同
    },
    .probe = led_probe,
    .remove = led_remove,
};

module_platform_driver(led_driver);
MODULE_LICENSE("GPL");
```

---

## 七、platform驱动 vs 传统驱动

| 方面 | 传统驱动 | platform驱动 |
|------|----------|-------------|
| 设备信息 | 硬编码在驱动中 | **分离到设备/设备树** |
| 初始化位置 | `module_init()` | **`probe()`** |
| 清理位置 | `module_exit()` | **`remove()`** |
| 可移植性 | 差 | **好** |
| 代码复用 | 低 | **高** |

---

## 八、platform设备 vs 设备树

| 方面 | platform_device | 设备树 |
|------|-----------------|--------|
| 设备信息 | C代码中定义 | .dts文件中描述 |
| 修改 | 需要重新编译 | 修改dtb即可 |
| 推荐程度 | 了解即可 | **推荐使用** |

---

## 九、编译与测试

```bash
# 编译设备模块
make

# 加载设备（先加载设备，再加载驱动）
insmod leddevice.ko
insmod leddriver.ko

# 测试
./ledApp /dev/platled 1  # 打开LED
./ledApp /dev/platled 0  # 关闭LED

# 卸载（先卸载驱动，再卸载设备）
rmmod leddriver
rmmod leddevice
```

---

## 十、关键API总结

| API | 功能 |
|-----|------|
| `platform_driver_register()` | 注册platform驱动 |
| `platform_driver_unregister()` | 注销platform驱动 |
| `platform_device_register()` | 注册platform设备 |
| `platform_device_unregister()` | 注销platform设备 |
| `platform_get_resource()` | 获取设备资源 |
| `platform_get_irq()` | 获取中断号 |

---

## 十一、常见问题

### 11.1 驱动和设备不匹配

**检查：** `name`字段是否一致（大小写敏感）

### 11.2 probe不执行

**检查：**
1. 设备和驱动是否都加载
2. name是否匹配
3. of_match_table是否正确（设备树方式）

### 11.3 资源获取失败

**检查：** resource数组索引是否正确

---

## 相关笔记

- [[55_设备树下的platform驱动编写]] — 设备树方式
- [[40_字符设备驱动开发]] — 字符设备基础
- [[43_Linux设备树]] — 设备树语法

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第54章
- Linux内核文档：Documentation/driver-model/
