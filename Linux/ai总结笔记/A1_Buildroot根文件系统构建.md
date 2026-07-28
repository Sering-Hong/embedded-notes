---
tags:
  - Linux
  - ARM
  - 系统移植
  - Buildroot
  - 根文件系统
status: 已完成
---

# Buildroot根文件系统构建

## 实验目标

学习使用**Buildroot**构建嵌入式Linux根文件系统，掌握自动化构建工具的使用方法。

> [!tip] 前置知识
> 本篇基于 [[76_Linux ADC驱动实验]] 的内容，假设你已经掌握：
> - Linux系统编译
> - 交叉编译工具链
> - 根文件系统概念

---

## 一、Buildroot简介

### 1.1 什么是Buildroot？

Buildroot是一个**自动化构建工具**，用于生成嵌入式Linux系统的完整镜像。

| 功能 | 说明 |
|------|------|
| 交叉编译工具链 | 自动生成 |
| 根文件系统 | 自动生成 |
| 内核编译 | 可选 |
| U-Boot编译 | 可选 |
| 应用软件包 | 2000+个 |

### 1.2 Buildroot vs Yocto

| 特性 | Buildroot | Yocto |
|------|-----------|-------|
| 复杂度 | 简单 | 复杂 |
| 学习曲线 | 低 | 高 |
| 包管理 | 有限 | 强大 |
| 构建速度 | 快 | 慢 |
| 适用场景 | 小型系统 | 复杂系统 |

---

## 二、Buildroot配置

### 2.1 下载Buildroot

```bash
# 下载
wget https://buildroot.org/downloads/buildroot-2024.02.tar.gz
tar -xzf buildroot-2024.02.tar.gz
cd buildroot-2024.02

# 配置
make menuconfig
```

### 2.2 关键配置选项

```
Target options
  → Target Architecture = ARM (little endian)
  → Target Architecture Variant = cortex-A7
  → Target ABI = EABIhf

Toolchain
  → Toolchain type = Buildroot toolchain
  → C library = glibc

System configuration
  → System hostname = imx6ull
  → Root password = root

Target packages
  → 勾选需要的软件包
```

---

## 三、编译与使用

### 3.1 编译命令

```bash
# 完整编译
make

# 只编译根文件系统
make world

# 清理
make clean

# 完全清理
make distclean
```

### 3.2 输出文件

```bash
output/
├── images/
│   ├── rootfs.ext4      # ext4格式根文件系统
│   ├── rootfs.tar       # tar打包根文件系统
│   └── rootfs.cpio      # cpio格式根文件系统
├── host/                # 主机工具
├── staging/             # 交叉编译环境
└── target/              # 目标文件系统
```

---

## 四、烧写与测试

```bash
# 烧写到SD卡
dd if=output/images/rootfs.ext4 of=/dev/sdb2 bs=1M

# 或通过NFS挂载
setenv bootargs 'root=/dev/nfs nfsroot=192.168.1.100:/nfs/rootfs ...'
```

---

## 相关笔记

- [[A2_Yocto根文件系统构建]] - Yocto构建
- [[A3_Ubuntu-base根文件系统构建]] - Ubuntu根文件系统
- [[38_根文件系统构建]] - 根文件系统基础
