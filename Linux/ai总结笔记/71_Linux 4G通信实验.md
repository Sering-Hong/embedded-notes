---
tags:
  - Linux
  - ARM
  - 驱动开发
  - 4G
  - LTE
  - PPP
  - ECM
status: 已完成
---

# Linux 4G通信实验

## 实验目标

学习Linux **4G模块**配置和使用，掌握EC20/EC600等4G模块的拨号上网方法。

> [!tip] 前置知识
> 本篇基于 [[70_Linux WIFI驱动实验]] 的内容，假设你已经掌握：
> - USB驱动基础
> - 网络配置
> - 串口通信

---

## 一、4G模块简介

### 1.1 常见4G模块

| 模块 | 厂商 | 接口 | 特点 |
|------|------|------|------|
| EC20 | 移远 | USB | 4G全网通 |
| EC600 | 移远 | USB | 4G Cat.1 |
| SIM7600 | SIMCom | USB | 4G全网通 |
| ME906 | 华为 | USB/Mini PCIe | 工业级 |

### 1.2 4G模块架构

```
┌─────────────────────────────────────────────────┐
│                  应用层                          │
│  ping / wget / curl                              │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│              网络接口 (usb0/ppp0)                │
│  DHCP / 静态IP                                   │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│              USB驱动 (cdc_ether/option)          │
│  ECM模式 / RNDIS模式 / 串口模式                  │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│              4G模块硬件                          │
│  EC20 / SIM7600                                  │
└─────────────────────────────────────────────────┘
```

---

## 二、4G模块工作模式

### 2.1 ECM模式（推荐）

ECM模式下，4G模块模拟以太网设备，自动获取IP。

```bash
# 加载驱动
modprobe cdc_ether
modprobe usbnet

# 查看网络接口
ifconfig usb0

# 自动获取IP
udhcpc -i usb0

# 测试连接
ping -I usb0 www.baidu.com
```

### 2.2 PPP拨号模式

```bash
# 安装ppp
apt-get install ppp

# 创建拨号脚本
cat > /etc/ppp/peers/4g << 'EOF'
/dev/ttyUSB0
115200
connect 'chat -v -f /etc/ppp/chat-4g'
noauth
defaultroute
usepeerdns
EOF

# 创建chat脚本
cat > /etc/ppp/chat-4g << 'EOF'
ABORT "BUSY"
ABORT "NO CARRIER"
ABORT "ERROR"
"" AT
OK AT+CGDCONT=1,"IP","cmnet"
OK ATDT*99#
CONNECT ""
EOF

# 拨号
pppd call 4g
```

---

## 三、AT命令

### 3.1 常用AT命令

| 命令 | 说明 |
|------|------|
| `AT` | 测试通信 |
| `AT+CPIN?` | SIM卡状态 |
| `AT+CSQ` | 信号强度 |
| `AT+COPS?` | 运营商信息 |
| `AT+CGDCONT=1,"IP","cmnet"` | 设置APN |
| `ATDT*99#` | 拨号上网 |

### 3.2 串口调试

```bash
# 打开串口
microcom -t 5000 /dev/ttyUSB2

# 测试AT命令
AT
OK

AT+CSQ
+CSQ: 20,99

AT+COPS?
+COPS: 0,0,"CHINA MOBILE",7
```

---

## 四、测试4G网络

```bash
# 查看网络接口
ifconfig

# 测试连接
ping -I usb0 -c 5 www.baidu.com

# 测试下载速度
wget -O /dev/null http://speedtest.tele2.net/10MB.zip

# 查看路由表
route -n
```

---

## 相关笔记

- [[70_Linux WIFI驱动实验]] - WIFI驱动
- [[67_Linux USB驱动实验]] - USB驱动
- [[72_RGB转HDMI实验]] - HDMI输出
