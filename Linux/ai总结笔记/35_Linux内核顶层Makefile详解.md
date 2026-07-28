---
tags:
  - Linux
  - ARM
  - 系统移植
  - Linux内核
  - Makefile
status: 已完成
---

# Linux内核顶层Makefile详解

## 实验目标

分析Linux内核的**顶层Makefile**，了解内核编译流程。

> [!tip] 前置知识
> 本篇基于 [[34_U-Boot图形化配置及其原理]] 的内容，假设你已经掌握：
> - U-Boot编译流程
> - Makefile基础

---

## 一、Linux内核获取

### 1.1 内核来源

| 来源 | 说明 |
|------|------|
| **kernel.org** | Linux官方源码 |
| **NXP官方** | 针对I.MX6ULL移植 |
| **正点原子** | 针对ALPHA开发板 |

### 1.2 版本选择

```bash
# NXP官方Linux 4.1.15
linux-imx-rel_imx_4.1.15_2.1.0_ga.tar.bz2

# 正点原子Linux 4.1.15
linux-imx-4.1.15-2.1.0-g8a006db.tar.bz2
```

> [!note] 版本说明
> - 4.1.15是NXP维护的版本
> - 正点原子在此基础上做了开发板适配

---

## 二、Linux内核编译

### 2.1 编译命令

```bash
# 清理
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- distclean

# 配置
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- imx_v7_defconfig

# 图形化配置（可选）
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- menuconfig

# 编译
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- all -j16
```

### 2.2 编译脚本

```bash
#!/bin/sh
# mx6ull_alientek_emmc.sh

make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- distclean
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- imx_v7_defconfig
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- menuconfig
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- all -j16
```

### 2.3 编译产物

| 文件 | 位置 | 说明 |
|------|------|------|
| **zImage** | `arch/arm/boot/` | 内核镜像 |
| **xxx.dtb** | `arch/arm/boot/dts/` | 设备树文件 |

### 2.4 依赖库

```bash
# 安装lzop库（编译需要）
sudo apt-get install lzop
```

---

## 三、Linux工程目录

### 3.1 目录结构

| 目录 | 功能 |
|------|------|
| `arch/` | 架构相关代码 |
| `block/` | 块设备驱动 |
| `crypto/` | 加密算法 |
| `Documentation/` | 文档 |
| `drivers/` | 设备驱动 |
| `firmware/` | 固件 |
| `fs/` | 文件系统 |
| `include/` | 头文件 |
| `init/` | 内核初始化 |
| `ipc/` | 进程间通信 |
| `kernel/` | 内核核心 |
| `lib/` | 库函数 |
| `mm/` | 内存管理 |
| `net/` | 网络协议栈 |
| `scripts/` | 构建脚本 |
| `security/` | 安全模块 |
| `sound/` | 音频驱动 |
| `usr/` | 用户空间代码 |
| `virt/` | 虚拟化 |

### 3.2 重要子目录

```
arch/arm/
├── boot/           ← 编译产物（zImage、dtb）
├── configs/        ← 配置文件（xxx_defconfig）
├── mach-imx/       ← I.MX6相关代码
├── kernel/         ← ARM内核代码
├── mm/             ← ARM内存管理
└── plat-imx/       ← I.MX平台代码
```

---

## 四、编译流程

### 4.1 编译流程图

```
make
  │
  ├── 1. make xxx_defconfig
  │      └── 生成 .config
  │
  ├── 2. make menuconfig（可选）
  │      └── 修改 .config
  │
  ├── 3. make all
  │      ├── 编译 vmlinux（ELF格式）
  │      ├── 编译 zImage（压缩镜像）
  │      └── 编译 dtb（设备树）
  │
  └── 产物
      ├── arch/arm/boot/zImage
      └── arch/arm/boot/dts/*.dtb
```

### 4.2 配置文件

**配置文件位置：** `arch/arm/configs/`

```
arch/arm/configs/
├── imx_v7_defconfig          ← I.MX6默认配置
├── imx_v6_v7_defconfig       ← 通用配置
└── ...
```

### 4.3 .config文件

**位置：** 内核根目录

**功能：** 保存当前配置选项

```
CONFIG_ARCH_MX6=y
CONFIG_SMP=y
CONFIG_ARM_LPAE=y
...
```

---

## 五、Makefile分析

### 5.1 版本号

```makefile
VERSION = 4
PATCHLEVEL = 1
SUBLEVEL = 15
EXTRAVERSION =
NAME = Blurry Fish Butt
```

### 5.2 重要变量

| 变量 | 说明 |
|------|------|
| `ARCH` | 目标架构（arm） |
| `CROSS_COMPILE` | 交叉编译器前缀 |
| `KBUILD_OUTPUT` | 输出目录 |
| `KBUILD_DEFCONFIG` | 默认配置文件 |

### 5.3 编译目标

| 目标 | 功能 |
|------|------|
| `all` | 编译所有（vmlinux + zImage + dtb） |
| `vmlinux` | 编译ELF格式内核 |
| `zImage` | 编译压缩内核镜像 |
| `dtbs` | 编译设备树 |
| `modules` | 编译内核模块 |
| `clean` | 清理编译产物 |
| `distclean` | 完全清理（包括.config） |
| `%_defconfig` | 配置内核 |
| `menuconfig` | 图形化配置 |

---

## 六、内核配置

### 6.1 配置系统

```
Kconfig ──→ menuconfig ──→ .config ──→ autoconf.h ──→ 源码编译
```

### 6.2 配置文件

```
arch/arm/configs/
├── imx_v7_defconfig
├── imx_v6_v7_defconfig
└── multi_v7_defconfig
```

### 6.3 配置命令

```bash
# 使用默认配置
make imx_v7_defconfig

# 图形化配置
make menuconfig

# 保存配置
make savedefconfig
cp defconfig arch/arm/configs/my_defconfig
```

---

## 七、编译产物

### 7.1 vmlinux

```
vmlinux（ELF格式，未压缩）
    │
    ▼ objcopy
vmlinux.bin（二进制格式）
    │
    ▼ gzip/lzop压缩
vmlinux.bin.gz / vmlinux.bin.lzo
    │
    ▼ 添加解压代码
zImage（可引导的压缩内核）
```

### 7.2 设备树

```
arch/arm/boot/dts/
├── imx6ull-14x14-evk.dts
├── imx6ull-alientek-emmc.dts
└── ...
```

---

## 八、编译脚本

### 8.1 完整编译脚本

```bash
#!/bin/sh
# build_kernel.sh

# 清理
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- distclean

# 配置
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- imx_v7_defconfig

# 可选：图形化配置
# make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- menuconfig

# 编译
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- all -j16

echo "编译完成！"
echo "zImage: arch/arm/boot/zImage"
echo "DTB: arch/arm/boot/dts/*.dtb"
```

### 8.2 单独编译设备树

```bash
# 只编译设备树
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- dtbs
```

### 8.3 单独编译内核

```bash
# 只编译zImage
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- zImage -j16
```

---

## 九、常见问题

### 9.1 编译报错：lzop not found

**解决：**
```bash
sudo apt-get install lzop
```

### 9.2 编译报错：openssl/bio.h: No such file

**解决：**
```bash
sudo apt-get install libssl-dev
```

### 9.3 编译报错：bc: command not found

**解决：**
```bash
sudo apt-get install bc
```

### 9.4 编译报错：Permission denied

**解决：** 检查文件权限，不要用root编译

---

## 相关笔记

- [[36_Linux内核启动流程]] — 内核启动分析
- [[37_Linux内核移植]] — 内核移植
- [[34_U-Boot图形化配置及其原理]] — Kconfig原理

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第35章
- Linux内核文档
