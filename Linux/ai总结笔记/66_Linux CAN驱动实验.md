---
tags:
  - Linux
  - ARM
  - 驱动开发
  - CAN
  - SocketCAN
  - FlexCAN
status: 已完成
---

# Linux CAN驱动实验

## 实验目标

学习Linux **CAN驱动**框架，掌握SocketCAN编程方法。

> [!tip] 前置知识
> 本篇基于 [[65_Linux_音频驱动实验]] 的内容，假设你已经掌握：
> - CAN总线协议基础
> - platform驱动框架
> - 网络编程基础

---

## 一、SocketCAN简介

### 1.1 什么是SocketCAN？

SocketCAN是Linux内核中的CAN协议栈，使用**套接字接口**访问CAN总线。

| 特性 | 说明 |
|------|------|
| 接口类型 | 网络接口（can0, can1） |
| 编程方式 | Socket API |
| 协议 | PF_CAN |
| 工具 | can-utils |

---

## 二、CAN设备树配置

```dts
&flexcan1 {
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_flexcan1>;
    xceiver-supply = <&reg_can>;
    status = "okay";
};
```

---

## 三、CAN配置与测试

### 3.1 配置CAN接口

```bash
# 设置CAN比特率
ip link set can0 type can bitrate 500000

# 启动CAN接口
ip link set can0 up

# 查看CAN接口
ip -details link show can0
```

### 3.2 CAN收发测试

```bash
# 发送CAN帧
cansend can0 123#DEADBEEF

# 接收CAN帧
candump can0

# CAN回环测试
cangen can0
```

---

## 四、CAN编程示例

```c
#include <stdio.h>
#include <sys/socket.h>
#include <linux/can.h>
#include <linux/can/raw.h>
#include <net/if.h>
#include <sys/ioctl.h>

int main(void)
{
    int s;
    struct sockaddr_can addr;
    struct ifreq ifr;
    struct can_frame frame;

    /* 创建CAN套接字 */
    s = socket(PF_CAN, SOCK_RAW, CAN_RAW);

    /* 绑定到can0 */
    strcpy(ifr.ifr_name, "can0");
    ioctl(s, SIOCGIFINDEX, &ifr);

    addr.can_family = AF_CAN;
    addr.can_ifindex = ifr.ifr_ifindex;
    bind(s, (struct sockaddr *)&addr, sizeof(addr));

    /* 发送CAN帧 */
    frame.can_id = 0x123;
    frame.can_dlc = 4;
    frame.data[0] = 0xDE;
    frame.data[1] = 0xAD;
    frame.data[2] = 0xBE;
    frame.data[3] = 0xEF;

    write(s, &frame, sizeof(frame));

    close(s);
    return 0;
}
```

---

## 相关笔记

- [[65_Linux_音频驱动实验]] - 音频驱动
- [[67_Linux USB驱动实验]] - USB驱动
