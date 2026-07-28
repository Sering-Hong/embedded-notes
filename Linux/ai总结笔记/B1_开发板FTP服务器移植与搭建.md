---
tags:
  - Linux
  - ARM
  - 网络服务
  - FTP
  - vsftpd
status: 已完成
---

# 开发板FTP服务器移植与搭建

## 实验目标

学习在开发板上搭建**FTP服务器**，实现文件传输功能。

> [!tip] 前置知识
> 本篇基于 [[A3_Ubuntu-base根文件系统构建]] 的内容，假设你已经掌握：
> - Linux网络配置
> - 交叉编译

---

## 一、vsftpd移植

### 1.1 下载源码

```bash
wget https://security.appspot.com/downloads/vsftpd-3.0.5.tar.gz
tar -xzf vsftptd-3.0.5.tar.gz
cd vsftpd-3.0.5
```

### 1.2 交叉编译

```bash
# 修改Makefile
CC = arm-linux-gnueabihf-gcc

# 编译
make

# 安装到目标板
cp vsftpd /usr/sbin/
cp vsftpd.conf /etc/
```

---

## 二、配置vsftpd

```bash
# /etc/vsftpd.conf
listen=YES
anonymous_enable=NO
local_enable=YES
write_enable=YES
local_umask=022
chroot_local_user=YES
```

---

## 三、启动与测试

```bash
# 启动vsftpd
vsftpd &

# 从PC连接
ftp 192.168.1.100
```

---

## 相关笔记

- [[B2_开发板OpenSSH移植与使用]] - SSH服务
- [[B3_嵌入式GDB调试搭建与使用]] - GDB调试
