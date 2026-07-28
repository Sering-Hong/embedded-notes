---
tags:
  - Linux
  - ARM
  - 驱动开发
  - USB
  - usb_driver
  - Gadget
status: 已完成
---

# Linux USB驱动实验

## 实验目标

学习Linux **USB驱动**框架，掌握USB设备驱动和Gadget驱动编写方法。

> [!tip] 前置知识
> 本篇基于 [[66_Linux CAN驱动实验]] 的内容，假设你已经掌握：
> - USB协议基础
> - platform驱动框架

---

## 一、USB子系统架构

### 1.1 架构图

```
┌─────────────────────────────────────────────────────────┐
│                      应用层                              │
│  libusb / usbutils                                      │
└──────────────────────────────┬──────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────┐
│              USB核心层 (usbcore)                         │
│  usb_device / usb_interface / urb                       │
└──────────┬──────────────────────────────┬───────────────┘
           │                              │
           ▼                              ▼
┌─────────────────────┐      ┌─────────────────────┐
│   USB主机控制器驱动   │      │    USB设备驱动       │
│  (HCD)              │      │   (usb_driver)      │
│  EHCI/xHCI          │      │   U盘/摄像头         │
└─────────────────────┘      └─────────────────────┘
```

---

## 二、USB设备驱动编写

### 2.1 usb_driver结构体

```c
static struct usb_driver xxx_driver = {
    .name = "xxx",
    .probe = xxx_probe,
    .disconnect = xxx_disconnect,
    .id_table = xxx_id_table,
};
```

### 2.2 USB设备ID表

```c
static const struct usb_device_id xxx_id_table[] = {
    { USB_DEVICE(0x1234, 0x5678) },  // VID:PID
    { }  // 终止符
};
```

---

## 三、USB Gadget驱动

### 3.1 什么是Gadget驱动？

Gadget驱动让嵌入式设备作为**USB设备**连接到电脑。

| 类型 | 说明 |
|------|------|
| mass_storage | U盘 |
| serial | USB串口 |
| ethernet | USB网卡 |
| rndis | 网络设备 |

---

## 四、USB调试命令

```bash
# 查看USB设备
lsusb

# 查看USB设备详细信息
lsusb -v

# 查看内核日志中的USB信息
dmesg | grep -i usb
```

---

## 相关笔记

- [[66_Linux CAN驱动实验]] - CAN驱动
- [[68_Linux_块设备驱动实验]] - 块设备驱动
