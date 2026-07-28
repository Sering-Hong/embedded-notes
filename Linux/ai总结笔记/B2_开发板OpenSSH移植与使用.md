---
tags:
  - Linux
  - ARM
  - 网络服务
  - SSH
  - OpenSSH
  - 远程登录
status: 已完成
---

# 开发板OpenSSH移植与使用

## 实验目标

学习在开发板上移植**OpenSSH**，实现远程登录和文件传输。

> [!tip] 前置知识
> 本篇基于 [[B1_开发板FTP服务器移植与搭建]] 的内容，假设你已经掌握：
> - Linux网络配置
> - 交叉编译

---

## 一、OpenSSH简介

### 1.1 什么是OpenSSH？

OpenSSH是SSH协议的开源实现，提供安全的远程登录和文件传输。

| 组件 | 说明 |
|------|------|
| sshd | SSH服务器 |
| ssh | SSH客户端 |
| scp | 安全复制 |
| sftp | 安全FTP |

---

## 二、移植OpenSSH

### 2.1 交叉编译

```bash
# 下载OpenSSH
wget https://cdn.openbsd.org/pub/OpenBSD/OpenSSH/portable/openssh-9.6p1.tar.gz
tar -xzf openssh-9.6p1.tar.gz
cd openssh-9.6p1

# 配置
./configure --host=arm-linux-gnueabihf             --prefix=/usr             --sysconfdir=/etc/ssh             --with-zlib=/path/to/zlib

# 编译
make

# 安装到目标板
make install DESTDIR=/opt/rootfs
```

---

## 三、配置与启动

```bash
# 生成主机密钥
ssh-keygen -A

# 启动sshd
/usr/sbin/sshd

# 从PC连接
ssh root@192.168.1.100
```

---

## 相关笔记

- [[B1_开发板FTP服务器移植与搭建]] - FTP服务
- [[B3_嵌入式GDB调试搭建与使用]] - GDB调试
