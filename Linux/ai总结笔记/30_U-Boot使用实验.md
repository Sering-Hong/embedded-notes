---
tags:
  - Linux
  - ARM
  - 系统移植
  - U-Boot
  - bootloader
status: 已完成
---

# U-Boot使用实验

## 实验目标

学习**U-Boot**的基本使用，掌握常用U-Boot命令。

> [!tip] 前置知识
> 本篇基于 [[29_LCD背光调节实验]] 的内容，假设你已经掌握：
> - 串口终端使用
> - Linux基本概念

---

## 一、U-Boot简介

### 1.1 什么是U-Boot？

U-Boot = **Universal Boot Loader**（通用引导加载程序）

| 特性 | 说明 |
|------|------|
| 作用 | 启动Linux内核 |
| 类似于 | PC的BIOS |
| 开源 | GPL协议 |
| 支持 | 多种架构、多种启动方式 |

### 1.2 U-Boot三种版本

| 版本 | 维护者 | 特点 |
|------|--------|------|
| U-Boot官方 | 社区 | 更新快，支持广 |
| **半导体厂商** | NXP等 | 针对自家芯片优化 |
| **开发板厂商** | 正点原子等 | 针对特定开发板 |

> [!note] 实际使用
> - 学习/开发：使用**开发板厂商**的U-Boot
> - 产品量产：基于半导体厂商的U-Boot移植

### 1.3 I.MX6U U-Boot版本

| 来源 | 版本 | 说明 |
|------|------|------|
| NXP官方 | 2016.03 | 针对NXP评估板 |
| 正点原子 | 2016.03-v1.5 | 针对ALPHA开发板 |

---

## 二、U-Boot编译

### 2.1 编译命令

```bash
# 1. 清理工程
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- distclean

# 2. 配置U-Boot（EMMC核心板）
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- mx6ull_14x14_ddr512_emmc_defconfig

# 3. 编译（12线程）
make V=1 ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -j12
```

### 2.2 编译脚本

```bash
#!/bin/bash
# mx6ull_alientek_emmc.sh

make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- distclean
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- mx6ull_14x14_ddr512_emmc_defconfig
make V=1 ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -j12
```

### 2.3 配置文件

| 核心板 | 配置文件 |
|--------|----------|
| 512MB DDR + 8GB EMMC | mx6ull_14x14_ddr512_emmc_defconfig |
| 256MB DDR + 512MB NAND | mx6ull_14x14_ddr256_nand_defconfig |

### 2.4 编译产物

| 文件 | 说明 |
|------|------|
| u-boot.bin | 原始bin文件 |
| **u-boot.imx** | 添加头部的可烧写文件 |

---

## 三、U-Boot烧写与启动

### 3.1 烧写命令

```bash
chmod 777 imxdownload
./imxdownload u-boot.bin /dev/sdd
```

### 3.2 启动过程

```
上电 → U-Boot启动 → 输出信息 → 倒计时3秒
                              │
                              ▼
                    按回车 → 进入命令行
                    不按   → 启动Linux
```

### 3.3 启动信息解读

```
U-Boot 2016.03-gd3f0479 (Aug 07 2020 - 20:47:37 +0800)  ← 版本号
CPU:   Freescale i.MX6ULL rev1.1 792 MHz (running at 396 MHz)  ← CPU信息
Board: I.MX6U ALPHA|MINI  ← 板子名称
DRAM:  512 MiB  ← 内存大小
MMC:   FSL_SDHC: 0, FSL_SDHC: 1  ← SD卡和EMMC
Display: ATK-LCD-7-1024x600 (1024x600)  ← LCD型号
Hit any key to stop autoboot:  3  ← 倒计时
=>
```

---

## 四、U-Boot常用命令

### 4.1 信息查询命令

| 命令 | 功能 | 示例 |
|------|------|------|
| `bdinfo` | 查看板子信息 | `bdinfo` |
| `printenv` | 查看环境变量 | `printenv` |
| `version` | 查看版本号 | `version` |

### 4.2 环境变量操作

| 命令 | 功能 | 示例 |
|------|------|------|
| `setenv` | 设置/修改环境变量 | `setenv bootdelay 5` |
| `saveenv` | 保存环境变量到Flash | `saveenv` |
| `setenv xxx` | 删除环境变量 | `setenv author` |

**修改启动延时：**
```bash
setenv bootdelay 5
saveenv
```

**删除环境变量：**
```bash
setenv author  # 赋空值即删除
saveenv
```

> [!warning] 注意
> - uboot命令中的数字都是**十六进制**！
> - 修改后必须`saveenv`保存，否则重启失效

### 4.3 内存操作命令

| 命令 | 功能 | 格式 |
|------|------|------|
| `md` | 显示内存值 | `md[.b/.w/.l] addr [#]` |
| `nm` | 修改内存值（地址不自增） | `nm[.b/.w/.l] addr` |
| `mm` | 修改内存值（地址自增） | `mm[.b/.w/.l] addr` |
| `mw` | 填充内存 | `mw[.b/.w/.l] addr val [#]` |
| `cp` | 拷贝内存 | `cp[.b/.w/.l] src dst [#]` |
| `cmp` | 比较内存 | `cmp[.b/.w/.l] addr1 addr2 [#]` |

**示例：**
```bash
# 查看0x80000000开始的16字节
md.b 80000000 10

# 修改0x80000000的值
nm.l 80000000

# 填充内存
mw.l 80000000 0A0A0A0A 10

# 拷贝内存
cp.l 80000000 80000100 10

# 比较内存
cmp.l 80000000 80000100 10
```

### 4.4 网络操作命令

**网络环境变量设置：**
```bash
setenv ipaddr 192.168.1.50        # 开发板IP
setenv ethaddr b8:ae:1d:01:00:00  # MAC地址
setenv gatewayip 192.168.1.1      # 网关
setenv netmask 255.255.255.0      # 子网掩码
setenv serverip 192.168.1.253     # Ubuntu主机IP
saveenv
```

| 命令 | 功能 | 示例 |
|------|------|------|
| `ping` | 测试网络连通性 | `ping 192.168.1.253` |
| `dhcp` | 从路由器获取IP | `dhcp` |
| `nfs` | 通过NFS下载文件 | `nfs 80800000 192.168.1.253:/path/file` |
| `tftpboot` | 通过TFTP下载文件 | `tftpboot 80800000 file` |

**NFS下载示例：**
```bash
nfs 80800000 192.168.1.253:/home/user/linux/nfs/zImage
```

> [!warning] ping限制
> 只能在uboot中ping其他机器，其他机器不能ping uboot！

### 4.5 EMMC/SD卡操作命令

| 命令 | 功能 | 示例 |
|------|------|------|
| `mmc list` | 列出所有MMC设备 | `mmc list` |
| `mmc info` | 查看当前MMC信息 | `mmc info` |
| `mmc dev` | 切换MMC设备 | `mmc dev 0` |
| `mmc read` | 读取MMC数据 | `mmc read addr blk# cnt` |
| `mmc write` | 写入MMC数据 | `mmc write addr blk# cnt` |

### 4.6 FAT文件系统命令

| 命令 | 功能 | 示例 |
|------|------|------|
| `fatinfo` | 查看FAT分区信息 | `fatinfo mmc 1:1` |
| `fatls` | 列出FAT分区文件 | `fatls mmc 1:1` |
| `fstype` | 查看分区类型 | `fstype mmc 1:0` |
| `fatload` | 从FAT分区加载文件 | `fatload mmc 1:1 80800000 zImage` |

### 4.7 BOOT操作命令

| 命令 | 功能 | 示例 |
|------|------|------|
| `bootz` | 启动zImage | `bootz addr - dtb_addr` |
| `bootm` | 启动uImage | `bootm addr - dtb_addr` |
| `boot` | 执行默认启动 | `boot` |

**启动Linux示例：**
```bash
# 加载内核和设备树
fatload mmc 1:1 80800000 zImage
fatload mmc 1:1 83000000 imx6ull-alientek-emmc.dtb

# 启动内核
bootz 80800000 - 83000000
```

---

## 五、重要环境变量

### 5.1 bootcmd

**功能：** 自动启动命令，倒计时结束后自动执行

```bash
# 设置bootcmd
setenv bootcmd 'fatload mmc 1:1 80800000 zImage; fatload mmc 1:1 83000000 imx6ull.dtb; bootz 80800000 - 83000000'
saveenv
```

### 5.2 bootargs

**功能：** Linux内核启动参数

```bash
setenv bootargs 'console=ttymxc0,115200 root=/dev/mmcblk1p2 rootwait rw'
saveenv
```

---

## 六、常用操作流程

### 6.1 通过网络启动Linux

```bash
# 1. 设置网络环境变量
setenv ipaddr 192.168.1.50
setenv serverip 192.168.1.253
saveenv

# 2. 通过NFS下载内核和设备树
nfs 80800000 192.168.1.253:/home/user/nfs/zImage
nfs 83000000 192.168.1.253:/home/user/nfs/imx6ull.dtb

# 3. 启动内核
bootz 80800000 - 83000000
```

### 6.2 通过SD卡启动Linux

```bash
# 1. 从SD卡加载内核
fatload mmc 1:1 80800000 zImage
fatload mmc 1:1 83000000 imx6ull.dtb

# 2. 启动内核
bootz 80800000 - 83000000
```

---

## 七、Makefile修改

本章不需要修改Makefile，直接编译U-Boot源码。

---

## 八、编译与验证

```bash
# 编译
./mx6ull_alientek_emmc.sh

# 烧写
./imxdownload u-boot.bin /dev/sdd

# 启动后进入命令行
# 在倒计时3秒内按回车
=>
```

---

## 九、常见问题

### 9.1 网络不通

**检查项：**
1. 网线是否连接ENET2口
2. IP地址是否在同一网段
3. MAC地址是否设置

### 9.2 NFS下载失败

**检查项：**
1. Ubuntu NFS服务是否开启
2. 文件路径是否正确
3. 防火墙是否关闭

---

## 相关笔记

- [[31_U-Boot顶层Makefile详解]] — Makefile分析
- [[32_U-Boot启动流程详解]] — 启动流程
- [[33_U-Boot移植]] — U-Boot移植

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第30章
- U-Boot官方文档
