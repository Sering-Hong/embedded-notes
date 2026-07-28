---
tags:
  - Linux
  - ARM
  - 驱动开发
  - platform
  - 设备树
  - compatible
status: 已完成
---

# 设备树下的platform驱动编写

## 实验目标

学习在**设备树**下编写platform驱动，这是现代Linux驱动开发的标准方式。

> [!tip] 前置知识
> 本篇基于 [[54_platform设备驱动实验]] 和 [[43_Linux设备树]] 的内容，假设你已经掌握：
> - platform驱动框架
> - 设备树语法
> - OF操作函数

---

## 一、设备树 vs 无设备树

### 1.1 对比

| 方面 | 无设备树 | 有设备树 |
|------|----------|----------|
| 设备信息 | `platform_device`结构体 | 设备树节点 |
| 设备注册 | `platform_device_register()` | **自动解析** |
| 修改设备 | 重新编译驱动 | **修改dtb即可** |
| 推荐程度 | 了解即可 | **推荐使用** |

### 1.2 设备树下的platform架构

```
设备树 (.dts)
    │
    │ 内核解析
    ▼
platform_device (自动生成)
    │
    │ platform总线匹配
    ▼
platform_driver (我们编写)
    │
    ▼
probe() 执行
```

---

## 二、设备树节点

### 2.1 添加设备节点

```dts
/* imx6ull-alientek-emmc.dts */

/ {
    gpioled {
        #address-cells = <1>;
        #size-cells = <1>;
        compatible = "atkalpha-gpioled";  // 关键：用于匹配驱动
        pinctrl-names = "default";
        pinctrl-0 = <&pinctrl_led>;
        led-gpio = <&gpio1 3 GPIO_ACTIVE_LOW>;
        status = "okay";
    };
};
```

> [!warning] compatible属性
> `compatible`属性值必须与驱动中的`of_match_table`匹配，否则驱动不会执行！

### 2.2 验证设备节点

```bash
# 编译设备树
make dtbs

# 启动后查看
ls /proc/device-tree/gpioled/
cat /proc/device-tree/gpioled/compatible
# 输出: atkalpha-gpioled
```

---

## 三、platform驱动编写

### 3.1 匹配表

```c
static const struct of_device_id led_of_match[] = {
    { .compatible = "atkalpha-gpioled" },  // 必须与设备树一致
    { /* Sentinel */ }                      // 必须以空项结尾
};

MODULE_DEVICE_TABLE(of, led_of_match);
```

> [!warning] 重要规则
> - 最后一个元素**必须为空**（Sentinel）
> - `compatible`字符串必须与设备树**完全一致**

### 3.2 platform_driver结构体

```c
static struct platform_driver led_driver = {
    .driver = {
        .name = "imx6ul-led",           // 驱动名字
        .of_match_table = led_of_match,  // 设备树匹配表
    },
    .probe = led_probe,       // 匹配成功后调用
    .remove = led_remove,     // 卸载时调用
};
```

### 3.3 probe函数

```c
static int led_probe(struct platform_device *pdev)
{
    struct device_node *nd;
    int gpio;

    printk("led driver and device matched!\n");

    /* 1. 查找设备节点 */
    nd = of_find_node_by_path("/gpioled");
    if (!nd) {
        printk("gpioled node not found!\n");
        return -EINVAL;
    }

    /* 2. 获取GPIO */
    gpio = of_get_named_gpio(nd, "led-gpio", 0);
    if (gpio < 0) {
        printk("can't get led-gpio\n");
        return -EINVAL;
    }

    /* 3. 申请GPIO */
    gpio_request(gpio, "led0");
    gpio_direction_output(gpio, 1);  // 默认高电平（关闭LED）

    /* 4. 注册字符设备 */
    // ... 标准字符设备注册流程

    return 0;
}
```

### 3.4 remove函数

```c
static int led_remove(struct platform_device *pdev)
{
    gpio_set_value(leddev.led0, 1);  // 关闭LED
    gpio_free(leddev.led0);          // 释放GPIO

    cdev_del(&leddev.cdev);
    unregister_chrdev_region(leddev.devid, 1);
    device_destroy(leddev.class, leddev.devid);
    class_destroy(leddev.class);

    return 0;
}
```

---

## 四、完整驱动代码

```c
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/platform_device.h>
#include <linux/of.h>
#include <linux/gpio.h>

struct leddev_dev {
    dev_t devid;
    struct cdev cdev;
    struct class *class;
    struct device *device;
    int major;
    struct device_node *node;
    int led_gpio;
};

struct leddev_dev leddev;

/* LED开关 */
void led_switch(u8 sta)
{
    if (sta == 1)
        gpio_set_value(leddev.led_gpio, 0);  // 打开
    else
        gpio_set_value(leddev.led_gpio, 1);  // 关闭
}

/* file_operations */
static int led_open(struct inode *inode, struct file *filp)
{
    filp->private_data = &leddev;
    return 0;
}

static ssize_t led_write(struct file *filp, const char __user *buf,
                          size_t cnt, loff_t *ppos)
{
    u8 databuf[1];
    copy_from_user(databuf, buf, cnt);
    led_switch(databuf[0]);
    return cnt;
}

static struct file_operations led_fops = {
    .owner = THIS_MODULE,
    .open = led_open,
    .write = led_write,
};

/* probe函数 */
static int led_probe(struct platform_device *pdev)
{
    int ret;

    /* 1. 查找设备节点 */
    leddev.node = of_find_node_by_path("/gpioled");
    if (!leddev.node) {
        printk("gpioled node not found!\n");
        return -EINVAL;
    }

    /* 2. 获取GPIO */
    leddev.led_gpio = of_get_named_gpio(leddev.node, "led-gpio", 0);
    if (leddev.led_gpio < 0) {
        printk("can't get led-gpio\n");
        return -EINVAL;
    }

    /* 3. 申请并配置GPIO */
    gpio_request(leddev.led_gpio, "led");
    gpio_direction_output(leddev.led_gpio, 1);

    /* 4. 注册字符设备 */
    alloc_chrdev_region(&leddev.devid, 0, 1, "dtsplatled");
    leddev.major = MAJOR(leddev.devid);

    cdev_init(&leddev.cdev, &led_fops);
    cdev_add(&leddev.cdev, leddev.devid, 1);

    leddev.class = class_create(THIS_MODULE, "dtsplatled");
    leddev.device = device_create(leddev.class, NULL, leddev.devid,
                                   NULL, "dtsplatled");

    return 0;
}

/* remove函数 */
static int led_remove(struct platform_device *pdev)
{
    gpio_set_value(leddev.led_gpio, 1);
    gpio_free(leddev.led_gpio);

    cdev_del(&leddev.cdev);
    unregister_chrdev_region(leddev.devid, 1);
    device_destroy(leddev.class, leddev.devid);
    class_destroy(leddev.class);

    return 0;
}

/* 匹配表 */
static const struct of_device_id led_of_match[] = {
    { .compatible = "atkalpha-gpioled" },
    { /* Sentinel */ }
};

MODULE_DEVICE_TABLE(of, led_of_match);

/* platform驱动 */
static struct platform_driver led_driver = {
    .driver = {
        .name = "imx6ul-led",
        .of_match_table = led_of_match,
    },
    .probe = led_probe,
    .remove = led_remove,
};

module_platform_driver(led_driver);
MODULE_LICENSE("GPL");
```

---

## 五、驱动加载流程

```
1. insmod leddriver.ko
   │
   ▼
2. platform_driver_register()
   │
   ▼
3. 内核遍历设备树，查找compatible匹配的设备
   │
   ▼
4. 匹配成功，调用probe()
   │
   ▼
5. probe()中：
   ├── 查找设备节点
   ├── 获取GPIO
   ├── 注册字符设备
   └── 创建/dev/dtsplatled
   │
   ▼
6. 设备就绪，可以使用
```

---

## 六、验证驱动

### 6.1 查看驱动

```bash
# 查看platform驱动
ls /sys/bus/platform/drivers/
# 应该有 imx6ul-led

# 查看platform设备
ls /sys/bus/platform/devices/
# 应该有 gpioled
```

### 6.2 测试LED

```bash
# 加载驱动
depmod
modprobe leddriver.ko

# 打开LED
./ledApp /dev/dtsplatled 1

# 关闭LED
./ledApp /dev/dtsplatled 0

# 卸载驱动
rmmod leddriver.ko
```

---

## 七、OF操作函数总结

| 函数 | 功能 |
|------|------|
| `of_find_node_by_path()` | 根据路径查找设备节点 |
| `of_get_named_gpio()` | 获取GPIO编号 |
| `of_property_read_u32()` | 读取u32属性 |
| `of_property_read_string()` | 读取字符串属性 |

---

## 八、常见问题

### 8.1 驱动不执行probe

**检查：**
1. `compatible`是否与设备树**完全一致**
2. 设备树是否重新编译并烧写
3. 驱动是否加载成功

### 8.2 设备节点未创建

**检查：**
1. `class_create`和`device_create`是否成功
2. 设备名是否正确

### 8.3 GPIO获取失败

**检查：**
1. 设备树中`led-gpio`属性是否正确
2. pinctrl配置是否正确

---

## 相关笔记

- [[54_platform设备驱动实验]] — 无设备树方式
- [[43_Linux设备树]] — 设备树语法
- [[45_pinctrl和gpio子系统实验]] — GPIO子系统

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第55章
- Linux内核文档：Documentation/devicetree/
