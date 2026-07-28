---
tags:
  - Linux
  - ARM
  - 驱动开发
  - 网络
  - net_device
  - 以太网
  - PHY
status: 已完成
---

# Linux网络驱动实验

## 实验目标

学习Linux **网络驱动**开发，掌握网络设备驱动框架。

> [!tip] 前置知识
> 本篇基于 [[68_Linux_块设备驱动实验]] 的内容，假设你已经掌握：
> - 网络协议基础
> - TCP/IP协议栈

---

## 一、网络驱动架构

### 1.1 架构图

```
┌─────────────────────────────────────────────────────────┐
│                      应用层                              │
│  socket / send() / recv()                               │
└──────────────────────────────┬──────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────┐
│              TCP/IP协议栈                               │
│  IP / TCP / UDP / ARP                                   │
└──────────────────────────────┬──────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────┐
│              网络设备层 (net_device)                     │
│  ndo_start_xmit / netif_rx                             │
└──────────────────────────────┬──────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────┐
│              以太网硬件                                  │
│  MAC控制器 + PHY芯片                                    │
└─────────────────────────────────────────────────────────┘
```

---

## 二、net_device结构体

### 2.1 核心操作

```c
static const struct net_device_ops xxx_netdev_ops = {
    .ndo_open = xxx_open,
    .ndo_stop = xxx_stop,
    .ndo_start_xmit = xxx_start_xmit,
    .ndo_set_rx_mode = xxx_set_rx_mode,
    .ndo_set_mac_address = xxx_set_mac_address,
    .ndo_do_ioctl = xxx_ioctl,
};
```

---

## 三、网络配置命令

```bash
# 查看网络接口
ifconfig
ip addr show

# 配置IP地址
ifconfig eth0 192.168.1.100 netmask 255.255.255.0
ip addr add 192.168.1.100/24 dev eth0

# 启用/禁用接口
ifconfig eth0 up
ifconfig eth0 down

# 测试网络连接
ping 192.168.1.1
```

---

## 相关笔记

- [[68_Linux_块设备驱动实验]] - 块设备驱动
- [[70_Linux WIFI驱动实验]] - WIFI驱动
