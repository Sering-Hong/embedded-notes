---
tags:
  - Linux
  - ARM
  - 系统移植
  - Yocto
  - OpenEmbedded
  - 根文件系统
status: 已完成
---

# Yocto根文件系统构建

## 实验目标

学习使用**Yocto**构建嵌入式Linux系统，掌握OpenEmbedded构建框架。

> [!tip] 前置知识
> 本篇基于 [[A1_Buildroot根文件系统构建]] 的内容，假设你已经掌握：
> - Linux系统编译
> - 交叉编译基础

---

## 一、Yocto简介

### 1.1 什么是Yocto？

Yocto项目是一个**开源协作项目**，提供模板、工具和方法，用于创建嵌入式Linux系统。

| 组件 | 说明 |
|------|------|
| BitBake | 构建引擎 |
| OpenEmbedded-Core | 核心元数据 |
| Poky | 参考发行版 |
| Layers | 元数据层 |

---

## 二、环境搭建

```bash
# 安装依赖
sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib     build-essential chrpath socat cpio python3 python3-pip python3-pexpect     xz-utils debianutils iputils-ping

# 下载Poky
git clone git://git.yoctoproject.org/poky.git
cd poky

# 切换分支
git checkout kirkstone
```

---

## 三、构建镜像

```bash
# 初始化构建环境
source oe-init-build-env

# 配置
vi conf/local.conf

# 构建
bitbake core-image-minimal
```

---

## 相关笔记

- [[A1_Buildroot根文件系统构建]] - Buildroot构建
- [[A3_Ubuntu-base根文件系统构建]] - Ubuntu根文件系统
