---
tags:
  - Linux
  - ARM
  - 系统移植
  - Ubuntu
  - 根文件系统
  - debootstrap
status: 已完成
---

# Ubuntu-base根文件系统构建

## 实验目标

学习使用**Ubuntu-base**构建根文件系统，获得完整的桌面级Linux环境。

> [!tip] 前置知识
> 本篇基于 [[A2_Yocto根文件系统构建]] 的内容，假设你已经掌握：
> - Linux系统基础
> - chroot环境

---

## 一、Ubuntu-base简介

### 1.1 什么是Ubuntu-base？

Ubuntu-base是Ubuntu官方提供的**最小根文件系统**，可以在此基础上构建完整的Ubuntu系统。

| 特性 | 说明 |
|------|------|
| 包管理 | apt |
| 软件源 | Ubuntu官方 |
| 大小 | ~70MB (压缩) |
| 适用场景 | 需要完整Linux环境 |

---

## 二、构建步骤

### 2.1 下载Ubuntu-base

```bash
# 下载Ubuntu-base (以20.04为例)
wget http://cdimage.ubuntu.com/ubuntu-base/releases/20.04/release/ubuntu-base-20.04-base-armhf.tar.gz
```

### 2.2 创建根文件系统

```bash
# 创建目录
sudo mkdir -p /opt/rootfs

# 解压
sudo tar -xzf ubuntu-base-20.04-base-armhf.tar.gz -C /opt/rootfs

# 安装QEMU
sudo apt-get install qemu-user-static

# 复制QEMU
sudo cp /usr/bin/qemu-arm-static /opt/rootfs/usr/bin/

# 挂载必要的目录
sudo mount -t proc /proc /opt/rootfs/proc
sudo mount -t sysfs /sys /opt/rootfs/sys
sudo mount -o bind /dev /opt/rootfs/dev
sudo mount -o bind /dev/pts /opt/rootfs/dev/pts
```

### 2.3 chroot配置

```bash
# 进入chroot环境
sudo chroot /opt/rootfs

# 在chroot中执行
apt-get update
apt-get install -y vim openssh-server net-tools

# 设置root密码
passwd root

# 配置网络
echo "auto eth0" >> /etc/network/interfaces
echo "iface eth0 inet dhcp" >> /etc/network/interfaces

# 退出chroot
exit
```

---

## 三、打包与烧写

```bash
# 卸载挂载点
sudo umount /opt/rootfs/proc
sudo umount /opt/rootfs/sys
sudo umount /opt/rootfs/dev/pts
sudo umount /opt/rootfs/dev

# 打包
cd /opt/rootfs
sudo tar -czf /tmp/rootfs.tar.gz .

# 烧写到SD卡
sudo dd if=/tmp/rootfs.tar.gz of=/dev/sdb2 bs=1M
```

---

## 相关笔记

- [[A1_Buildroot根文件系统构建]] - Buildroot构建
- [[A2_Yocto根文件系统构建]] - Yocto构建
- [[38_根文件系统构建]] - 根文件系统基础
