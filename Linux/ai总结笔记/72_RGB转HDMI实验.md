---
tags:
  - Linux
  - ARM
  - 驱动开发
  - HDMI
  - RGB转HDMI
  - 显示输出
status: 已完成
---

# RGB转HDMI实验

## 实验目标

学习使用**RGB转HDMI**芯片（如SiI9022/TFP410），实现HDMI显示输出。

> [!tip] 前置知识
> 本篇基于 [[71_Linux 4G通信实验]] 的内容，假设你已经掌握：
> - LCD驱动
> - I2C驱动
> - 设备树配置

---

## 一、RGB转HDMI简介

### 1.1 常见转换芯片

| 芯片 | 厂商 | 接口 | 特点 |
|------|------|------|------|
| SiI9022 | Lattice | I2C | 支持1080p |
| TFP410 | TI | I2C | 低功耗 |
| ADV7513 | ADI | I2C | 高性能 |

### 1.2 硬件连接

```
I.MX6U LCD接口 → RGB信号 → SiI9022 → HDMI接口
                                    ↑
                                    I2C配置
```

---

## 二、设备树配置

```dts
&i2c1 {
    hdmi@39 {
        compatible = "sil,sii9022";
        reg = <0x39>;
        reset-gpios = <&gpio5 9 GPIO_ACTIVE_LOW>;
        video-input-interface = "rgb24";
    };
};

&lcdif {
    display = <&display0>;
    display0: display0 {
        bits-per-pixel = <24>;
        display-timings {
            native-mode = <&timing0>;
            timing0: timing0 {
                clock-frequency = <148500000>;
                hactive = <1920>;
                vactive = <1080>;
                hsync-len = <44>;
                hfront-porch = <88>;
                hback-porch = <148>;
                vsync-len = <5>;
                vfront-porch = <4>;
                vback-porch = <36>;
            };
        };
    };
};
```

---

## 三、HDMI测试

```bash
# 查看显示设备
ls /dev/fb*

# 设置分辨率
fbset -fb /dev/fb0 -xres 1920 -yres 1080

# 测试显示
fb-test -f /dev/fb0
```

---

## 相关笔记

- [[71_Linux 4G通信实验]] - 4G通信
- [[59_Linux LCD驱动实验]] - LCD驱动
- [[73_Linux PWM驱动实验]] - PWM驱动
