---
tags:
  - Linux
  - ARM
  - 驱动开发
  - LED
  - GPIO子系统
  - leds-gpio
status: 已完成
---

# Linux自带的LED灯驱动实验

## 实验目标

学习使用**Linux内核自带的LED驱动**（`leds-gpio.c`），掌握设备树配置LED节点的方法，理解内核驱动框架的设计思想。

> [!tip] 前置知识
> 本篇基于 [[55_设备树下的platform驱动编写]] 的内容，假设你已经掌握：
> - platform驱动框架
> - 设备树语法与配置
> - pinctrl和gpio子系统
> - 字符设备驱动基础

---

## 一、为什么使用内核自带驱动？

### 1.1 自己写 vs 用内核的

| 方式 | 优点 | 缺点 |
|------|------|------|
| **自己写驱动** | 完全掌控，学习价值高 | 代码量大，维护困难 |
| **用内核自带的** | 代码质量高，经过验证 | 灵活性受限 |

> [!note] 内核自带驱动的优势
> Linux内核已经为常见外设（LED、按键、I2C、SPI等）提供了标准驱动框架。使用这些驱动可以：
> 1. 减少重复造轮子
> 2. 代码经过社区审查，质量有保障
> 3. 符合Linux驱动设计规范

### 1.2 LED驱动源码位置

```bash
# 内核LED驱动目录
drivers/leds/
├── leds-gpio.c          # GPIO控制的LED驱动（本章重点）
├── leds-pwm.c           # PWM控制的LED（呼吸灯）
├── leds-class.c         # LED类框架
└── ...
```

---

## 二、leds-gpio.c驱动分析

### 2.1 驱动框架

```
┌─────────────────────────────────────────────────┐
│                  应用层                          │
│  echo 1 > /sys/class/leds/led0/brightness       │
└──────────────────────┬──────────────────────────┘
                       │ sysfs接口
                       ▼
┌─────────────────────────────────────────────────┐
│              LED类框架 (leds-class.c)            │
│  brightness / max_brightness / trigger           │
└──────────────────────┬──────────────────────────┘
                       │ led_classdev操作
                       ▼
┌─────────────────────────────────────────────────┐
│           GPIO LED驱动 (leds-gpio.c)            │
│  gpio_led_set() → gpio_set_value()              │
└──────────────────────┬──────────────────────────┘
                       │ GPIO子系统
                       ▼
┌─────────────────────────────────────────────────┐
│                 GPIO硬件                          │
└─────────────────────────────────────────────────┘
```

### 2.2 platform_driver结构体

```c
static struct platform_driver gpio_led_driver = {
    .probe      = gpio_led_probe,      // 匹配成功后调用
    .remove     = gpio_led_remove,     // 卸载时调用
    .driver     = {
        .name   = "leds-gpio",         // 驱动名称
        .of_match_table = of_gpio_leds_match,  // 设备树匹配表
    },
};
```

> [!warning] 驱动名称
> `driver.name` 必须与设备树中的 `compatible` 属性匹配，否则probe函数不会被调用！

### 2.3 设备树匹配表

```c
static const struct of_device_id of_gpio_leds_match[] = {
    { .compatible = "gpio-leds" },     // 匹配gpio-leds节点
    {},                                // 空条目表示结束
};
```

---

## 三、设备树配置

### 3.1 设备树节点格式

```dts
/ {
    gpio-leds {
        compatible = "gpio-leds";      // 必须是gpio-leds

        led0 {
            label = "led0";            // LED名称（在/sys/class/leds/下显示）
            gpios = <&gpio1 3 GPIO_ACTIVE_LOW>;  // GPIO引脚，低电平点亮
            default-state = "on";      // 默认状态：on/off/keep
            linux,default-trigger = "heartbeat";  // 默认触发器
        };

        led1 {
            label = "led1";
            gpios = <&gpio1 5 GPIO_ACTIVE_HIGH>;  // 高电平点亮
            default-state = "off";
        };
    };
};
```

### 3.2 设备树属性详解

| 属性 | 说明 | 示例 |
|------|------|------|
| `compatible` | 必须是 `"gpio-leds"` | `compatible = "gpio-leds";` |
| `label` | LED名称 | `label = "led0";` |
| `gpios` | GPIO引脚定义 | `gpios = <&gpio1 3 GPIO_ACTIVE_LOW>;` |
| `default-state` | 默认状态 | `"on"` / `"off"` / `"keep"` |
| `linux,default-trigger` | 默认触发器 | `"heartbeat"` / `"none"` / `"default-on"` |

### 3.3 GPIO_ACTIVE_LOW vs GPIO_ACTIVE_HIGH

```
GPIO_ACTIVE_LOW（低电平点亮）：
  ┌─────────────────────────────────────┐
  │  GPIO输出 0 → LED亮                │
  │  GPIO输出 1 → LED灭                │
  └─────────────────────────────────────┘

GPIO_ACTIVE_HIGH（高电平点亮）：
  ┌─────────────────────────────────────┐
  │  GPIO输出 1 → LED亮                │
  │  GPIO输出 0 → LED灭                │
  └─────────────────────────────────────┘
```

> [!warning] 有源/无源LED
> - **有源LED**（开发板上直接接好）：通常是低电平点亮（GPIO_ACTIVE_LOW）
> - **无源LED**：需要自己接线，根据电路决定

---

## 四、实际配置示例

### 4.1 I.MX6U ALPHA开发板LED配置

```dts
/* 检查开发板原理图，确定LED连接的GPIO */
/* ALPHA开发板：GPIO1_IO03 → LED0 */

/ {
    gpio-leds {
        compatible = "gpio-leds";

        led0 {
            label = "red";
            gpios = <&gpio1 3 GPIO_ACTIVE_LOW>;
            default-state = "on";
            linux,default-trigger = "heartbeat";
        };
    };
};
```

### 4.2 修改pinctrl节点

```dts
/* 在iomuxc节点中添加LED引脚配置 */
pinctrl_led: ledgrp {
    fsl,pins = <
        MX6UL_PAD_GPIO1_IO03__GPIO1_IO03  0x10B0
    >;
};
```

---

## 五、编译与测试

### 5.1 使能内核驱动

```bash
make menuconfig
-> Device Drivers
   -> LED Support
      -> LED Support for GPIO connected LEDs [=y]
```

### 5.2 编译设备树

```bash
# 编译设备树
make dtbs

# 拷贝到TFTP目录
cp arch/arm/boot/dts/imx6ull-alientek-emmc.dtb /tftpboot/
```

### 5.3 测试LED

```bash
# 查看LED设备
ls /sys/class/leds/
# red

# 查看LED属性
cat /sys/class/leds/red/brightness
# 1

# 控制LED
echo 0 > /sys/class/leds/red/brightness  # 关闭
echo 1 > /sys/class/leds/red/brightness  # 打开

# 查看触发器
cat /sys/class/leds/red/trigger
# none rc-feedback kbd-scrolllock kbd-numlock ... heartbeat ...
```

### 5.4 设置心跳触发器

```bash
# 设置心跳触发器（LED自动闪烁）
echo heartbeat > /sys/class/leds/red/trigger

# 查看当前触发器
cat /sys/class/leds/red/trigger
# ... [heartbeat] ...
```

---

## 六、LED触发器机制

### 6.1 常用触发器

| 触发器 | 说明 | 使用场景 |
|--------|------|----------|
| `none` | 无触发器，手动控制 | 默认 |
| `default-on` | 默认开启 | 常亮LED |
| `heartbeat` | 心跳闪烁 | 系统运行指示 |
| `timer` | 定时闪烁 | 定时任务指示 |
| `disk-activity` | 硬盘活动 | IO指示灯 |
| `cpu0`~`cpuN` | CPU活动 | CPU占用指示 |

### 6.2 心跳触发器原理

```
┌─────────────────────────────────────────────────┐
│              内核定时器                           │
│  每隔一段时间触发LED状态翻转                      │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│  亮 → 灭 → 亮 → 灭 → ...                       │
│  模拟"心跳"效果                                  │
└─────────────────────────────────────────────────┘
```

---

## 七、leds-gpio.c源码分析

### 7.1 probe函数核心流程

```c
static int gpio_led_probe(struct platform_device *pdev)
{
    struct gpio_led_platform_data *pdata;
    struct gpio_led_data *leds_data;
    int i, ret;

    /* 1. 获取平台数据（设备树解析后的数据） */
    pdata = dev_get_platdata(&pdev->dev);
    if (!pdata)
        pdata = gpio_led_get_pdata(pdev);  // 从设备树解析

    /* 2. 分配LED数据结构 */
    leds_data = devm_kzalloc(&pdev->dev,
                pdata->num_leds * sizeof(struct gpio_led_data),
                GFP_KERNEL);

    /* 3. 遍历每个LED，初始化 */
    for (i = 0; i < pdata->num_leds; i++) {
        /* 3.1 获取GPIO */
        ret = devm_gpio_request_one(&pdev->dev,
                    pdata->leds[i].gpio, GPIOF_OUT_INIT_LOW,
                    pdata->leds[i].name);

        /* 3.2 设置LED类设备 */
        leds_data[i].cdev.name = pdata->leds[i].name;
        leds_data[i].cdev.brightness_set = gpio_led_set;
        leds_data[i].cdev.brightness = LED_OFF;
        leds_data[i].cdev.max_brightness = LED_FULL;

        /* 3.3 注册LED类设备 */
        ret = devm_led_classdev_register(&pdev->dev, &leds_data[i].cdev);
    }

    platform_set_drvdata(pdev, leds_data);
    return 0;
}
```

### 7.2 gpio_led_set函数

```c
static void gpio_led_set(struct led_classdev *led_cdev,
                         enum led_brightness value)
{
    struct gpio_led_data *led_dat =
        container_of(led_cdev, struct gpio_led_data, cdev);

    /* 根据GPIO_ACTIVE_LOW标志决定是否反转 */
    int level = (value != LED_OFF);
    if (led_dat->active_low)
        level = !level;  // 低电平点亮时反转

    /* 设置GPIO电平 */
    gpio_set_value(led_dat->gpio, level);
}
```

---

## 八、扩展：PWM控制的LED（呼吸灯）

### 8.1 原理

```
PWM控制亮度：
  ┌─────────────────────────────────────┐
  │  占空比 0%   → LED灭               │
  │  占空比 50%  → LED半亮              │
  │  占空比 100% → LED全亮              │
  └─────────────────────────────────────┘
```

### 8.2 设备树配置

```dts
/ {
    pwm-leds {
        compatible = "pwm-leds";

        led-pwm {
            label = "pwm-led";
            pwms = <&pwm1 0 5000000>;  // PWM1，周期5ms
            max-brightness = <255>;
        };
    };
};
```

---

## 九、常见问题

### 9.1 LED不亮

| 可能原因 | 排查方法 |
|----------|----------|
| 设备树未配置 | 检查gpio-leds节点 |
| GPIO被占用 | `cat /sys/kernel/debug/gpio` |
| 引脚复用冲突 | 检查pinctrl配置 |
| 有源/无源搞反 | 检查GPIO_ACTIVE_LOW/HIGH |

### 9.2 驱动未加载

```bash
# 检查驱动是否编译进内核
zcat /proc/config.gz | grep LEDS_GPIO
# CONFIG_LEDS_GPIO=y

# 检查设备树是否生效
ls /sys/class/leds/
```

---

## 相关笔记

- [[55_设备树下的platform驱动编写]] - platform驱动基础
- [[45_pinctrl和gpio子系统实验]] - GPIO子系统
- [[57_Linux MISC驱动实验]] - MISC驱动框架
- [[59_Linux LCD驱动实验]] - 背光控制
