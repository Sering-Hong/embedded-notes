---
tags:
  - Linux
  - ARM
  - 驱动开发
  - 蜂鸣器
  - GPIO
status: 已完成
---

# Linux蜂鸣器实验

## 实验目标

使用pinctrl和gpio子系统驱动蜂鸣器，巩固GPIO输出控制。

> [!tip] 前置知识
> 本篇基于 [[45_pinctrl和gpio子系统实验]] 的内容，假设你已经掌握：
> - pinctrl和gpio子系统
> - 设备树配置

---

## 一、硬件原理

### 1.1 蜂鸣器连接

```
蜂鸣器连接在 GPIO5_IO01 引脚
- 输出低电平：蜂鸣器响
- 输出高电平：蜂鸣器不响
```

### 1.2 设备树配置

```dts
/* pinctrl配置 */
pinctrl_beep: beepgrp {
    fsl,pins = <
        MX6UL_PAD_SNVS_TAMPER1__GPIO5_IO01  0x10B0
    >;
};

/* 蜂鸣器设备节点 */
beep {
    compatible = "atkalpha-beep";
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_beep>;
    beep-gpio = <&gpio5 1 GPIO_ACTIVE_HIGH>;
    status = "okay";
};
```

---

## 二、驱动代码

```c
/* 模块入口 */
static int __init beep_init(void)
{
    /* 1. 查找设备节点 */
    nd = of_find_compatible_node(NULL, NULL, "atkalpha-beep");

    /* 2. 获取GPIO编号 */
    beep_gpio = of_get_named_gpio(nd, "beep-gpio", 0);

    /* 3. 申请GPIO */
    gpio_request(beep_gpio, "beep");

    /* 4. 设置为输出，默认高电平（不响） */
    gpio_direction_output(beep_gpio, 1);

    /* 5. 注册字符设备 */
    ...

    return 0;
}

/* 蜂鸣器控制 */
static void beep_switch(u8 status)
{
    if (status == 0)
        gpio_set_value(beep_gpio, 1);  // 关闭
    else
        gpio_set_value(beep_gpio, 0);  // 打开
}
```

---

## 三、测试

```bash
# 加载驱动
insmod beep.ko

# 测试
./test_app /dev/beep on    # 蜂鸣器响
./test_app /dev/beep off   # 蜂鸣器不响
```

---

## 相关笔记

- [[45_pinctrl和gpio子系统实验]] — pinctrl和gpio子系统
- [[47_Linux并发与竞争]] — 并发处理

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第46章
