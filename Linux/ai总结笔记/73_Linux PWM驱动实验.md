---
tags:
  - Linux
  - ARM
  - 驱动开发
  - PWM
  - 背光
  - 蜂鸣器
  - 电机
status: 已完成
---

# Linux PWM驱动实验

## 实验目标

学习Linux **PWM驱动**框架，掌握PWM设备驱动编写方法。

> [!tip] 前置知识
> 本篇基于 [[72_RGB转HDMI实验]] 的内容，假设你已经掌握：
> - platform驱动框架
> - 设备树配置

---

## 一、PWM子系统简介

### 1.1 PWM原理

```
PWM信号：
  ┌─────────────────────────────────────┐
  │  周期 (Period)                      │
  │  ┌────┐                            │
  │  │    │                            │
  │  │    │                            │
  ──┘    └──────────────────────────────
  │◄────►│
  │占空比 │
  │(Duty) │

  占空比 = Duty / Period × 100%
```

### 1.2 PWM应用

| 应用 | 说明 |
|------|------|
| LED背光 | 调节亮度 |
| 蜂鸣器 | 调节音调 |
| 电机 | 调节转速 |
| 舵机 | 控制角度 |

---

## 二、PWM设备树配置

```dts
&pwm1 {
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_pwm1>;
    status = "okay";
};
```

---

## 三、PWM驱动编写

### 3.1 PWM API

```c
/* 获取PWM设备 */
struct pwm_device *pwm_get(struct device *dev, const char *con_id);

/* 配置PWM */
int pwm_config(struct pwm_device *pwm, int duty_ns, int period_ns);

/* 使能PWM */
int pwm_enable(struct pwm_device *pwm);

/* 禁用PWM */
void pwm_disable(struct pwm_device *pwm);
```

### 3.2 使用示例

```c
static int pwm_led_probe(struct platform_device *pdev)
{
    struct pwm_device *pwm;

    /* 获取PWM */
    pwm = devm_pwm_get(&pdev->dev, NULL);

    /* 配置PWM：50%占空比 */
    pwm_config(pwm, 500000, 1000000);  // 500us/1ms

    /* 使能PWM */
    pwm_enable(pwm);

    return 0;
}
```

---

## 四、PWM测试

```bash
# 查看PWM设备
ls /sys/class/pwm/

# 导出PWM
echo 0 > /sys/class/pwm/pwmchip0/export

# 设置周期（纳秒）
echo 1000000 > /sys/class/pwm/pwmchip0/pwm0/period

# 设置占空比
echo 500000 > /sys/class/pwm/pwmchip0/pwm0/duty_cycle

# 使能PWM
echo 1 > /sys/class/pwm/pwmchip0/pwm0/enable
```

---

## 相关笔记

- [[72_RGB转HDMI实验]] - HDMI输出
- [[74_Regmap API实验]] - Regmap接口
