---
tags:
  - Linux
  - ARM
  - 驱动开发
  - 触摸屏
  - I2C
  - INPUT子系统
  - 多点触控
status: 已完成
---

# Linux多点电容触摸屏实验

## 实验目标

学习Linux **电容触摸屏驱动**开发，掌握I2C触摸芯片驱动编写，理解多点触控协议。

> [!tip] 前置知识
> 本篇基于 [[63_Linux RS232_485_GPS驱动实验]] 的内容，假设你已经掌握：
> - I2C驱动框架
> - INPUT子系统
> - 中断处理

---

## 一、触摸屏驱动架构

### 1.1 架构图

```
┌─────────────────────────────────────────────────────────┐
│                      应用层                              │
│  tslib / evdev / Qt触摸事件                             │
└──────────────────────────────┬──────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────┐
│              INPUT子系统                                │
│  EV_ABS / ABS_MT_POSITION_X / ABS_MT_POSITION_Y       │
└──────────────────────────────┬──────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────┐
│              触摸屏驱动 (I2C)                           │
│  FT5X06 / GT911 / GT928                                │
└──────────────────────────────┬──────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────┐
│              触摸屏硬件                                 │
└─────────────────────────────────────────────────────────┘
```

---

## 二、多点触控协议

### 2.1 协议类型

| 协议 | 说明 | 推荐度 |
|------|------|--------|
| Protocol A | 每次上报所有触点 | 不推荐 |
| **Protocol B** | 使用slot跟踪触点 | **推荐** |

### 2.2 事件类型

| 事件 | 说明 |
|------|------|
| ABS_MT_SLOT | 触摸点槽位 |
| ABS_MT_TRACKING_ID | 触摸点ID |
| ABS_MT_POSITION_X | X坐标 |
| ABS_MT_POSITION_Y | Y坐标 |
| ABS_MT_TOUCH_MAJOR | 触摸面积 |

---

## 三、FT5X06驱动编写

### 3.1 设备树配置

```dts
&i2c1 {
    ft5x06: ft5x06@38 {
        compatible = "edt,ft5x06";
        reg = <0x38>;
        interrupt-parent = <&gpio1>;
        interrupts = <9 IRQ_TYPE_EDGE_FALLING>;
        reset-gpios = <&gpio5 9 GPIO_ACTIVE_LOW>;
        touchscreen-size-x = <1024>;
        touchscreen-size-y = <600>;
    };
};
```

### 3.2 触摸数据读取

```c
static irqreturn_t ft5x06_interrupt(int irq, void *dev_id)
{
    struct ft5x06_data *data = dev_id;
    u8 buf[32];
    int i, touch_num;

    /* 读取触摸数据 */
    i2c_smbus_read_i2c_block_data(data->client, 0x02, 1, &touch_num);

    for (i = 0; i < touch_num; i++) {
        i2c_smbus_read_i2c_block_data(data->client, 0x03 + i * 6, 6, buf);

        /* 解析坐标 */
        int x = ((buf[0] & 0x0F) << 8) | buf[1];
        int y = ((buf[2] & 0x0F) << 8) | buf[3];
        int id = (buf[2] >> 4) & 0x0F;

        /* 上报多点触控事件 */
        input_mt_slot(data->inputdev, id);
        input_mt_report_slot_state(data->inputdev, MT_TOOL_FINGER, true);
        input_report_abs(data->inputdev, ABS_MT_POSITION_X, x);
        input_report_abs(data->inputdev, ABS_MT_POSITION_Y, y);
    }

    input_mt_report_pointer_emulation(data->inputdev, true);
    input_sync(data->inputdev);

    return IRQ_HANDLED;
}
```

---

## 四、触摸屏测试

```bash
# 查看触摸设备
cat /proc/bus/input/devices

# 使用evtest测试
evtest /dev/input/event1

# 使用tslib测试
ts_test
```

---

## 相关笔记

- [[63_Linux RS232_485_GPS驱动实验]] - 串口驱动
- [[58_Linux INPUT子系统实验]] - INPUT子系统
- [[28_多点电容触摸屏实验]] - 触摸屏硬件
