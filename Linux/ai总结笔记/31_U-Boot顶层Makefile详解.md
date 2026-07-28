---
tags:
  - Linux
  - ARM
  - 系统移植
  - U-Boot
  - Makefile
status: 已完成
---

# U-Boot顶层Makefile详解

## 实验目标

分析U-Boot的**顶层Makefile**，了解U-Boot的编译流程。

> [!tip] 前置知识
> 本篇基于 [[30_U-Boot使用实验]] 的内容，假设你已经掌握：
> - U-Boot基本使用
> - Makefile基础语法

---

## 一、U-Boot工程目录

### 1.1 目录结构

| 目录 | 功能 |
|------|------|
| `arch/` | 架构相关代码（ARM、x86等） |
| `board/` | 板级定制代码 |
| `cmd/` | U-Boot命令实现 |
| `common/` | 通用代码 |
| `configs/` | 配置文件（xxx_defconfig） |
| `drivers/` | 驱动代码 |
| `dts/` | 设备树 |
| `include/` | 头文件 |
| `lib/` | 库文件 |
| `net/` | 网络相关 |
| `scripts/` | 构建脚本 |
| `tools/` | 工具 |

### 1.2 编译生成的文件

| 文件 | 说明 |
|------|------|
| `.config` | 最终配置文件 |
| `u-boot` | ELF格式可执行文件 |
| `u-boot.bin` | 二进制文件 |
| `u-boot.imx` | 添加头部的可烧写文件 |
| `u-boot.srec` | S-Record格式 |
| `System.map` | 符号表 |

---

## 二、Makefile分析

### 2.1 版本号

```makefile
VERSION = 2016
PATCHLEVEL = 03
SUBLEVEL =
EXTRAVERSION = -g8b546e4
```

### 2.2 命令行参数

```makefile
MAKEFLAGS += -rR --include-dir=$(CURDIR)
```

| 参数 | 说明 |
|------|------|
| `-r` | 禁用内置规则 |
| `-R` | 禁用内置变量 |
| `--include-dir` | 指定头文件搜索路径 |

### 2.3 静默输出

```makefile
ifeq ($(quiet),silent_)
  Q = @
endif
```

| 变量 | 输出 |
|------|------|
| `V=0` 或不设置 | 静默模式，只显示简短信息 |
| `V=1` | 显示完整命令 |

### 2.4 源码树与输出树

```makefile
# 源码树
srctree := $(CURDIR)

# 输出树（O=xxx指定）
ifeq ($(KBUILD_OUTPUT),)
  objtree := $(CURDIR)
else
  objtree := $(KBUILD_OUTPUT)
endif
```

---

## 三、编译流程

### 3.1 编译命令解析

```bash
# 完整编译命令
make V=1 ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -j12
```

| 参数 | 说明 |
|------|------|
| `V=1` | 显示详细编译信息 |
| `ARCH=arm` | 目标架构 |
| `CROSS_COMPILE=arm-linux-gnueabihf-` | 交叉编译器前缀 |
| `-j12` | 12线程并行编译 |

### 3.2 配置流程

```bash
# 1. 清理
make distclean

# 2. 配置（生成.config）
make mx6ull_14x14_ddr512_emmc_defconfig

# 3. 编译
make -j12
```

### 3.3 配置文件

**xxx_defconfig文件位置：** `configs/`

```
configs/
├── mx6ull_14x14_ddr512_emmc_defconfig
├── mx6ull_14x14_ddr256_nand_defconfig
└── ...
```

**配置文件内容示例：**
```
CONFIG_ARM=y
CONFIG_ARCH_MX6=y
CONFIG_TARGET_MX6ULL_ALIENTEK_EMMC=y
CONFIG_CMD_GPIO=y
CONFIG_CMD_MMC=y
...
```

---

## 四、重要Makefile变量

### 4.1 架构相关

| 变量 | 说明 | 示例 |
|------|------|------|
| `ARCH` | 目标架构 | `arm` |
| `CPU` | CPU类型 | `armv7` |
| `BOARD` | 板子名称 | `mx6ull_alientek` |
| `VENDOR` | 厂商 | `freescale` |
| `SOC` | SoC名称 | `mx6ull` |

### 4.2 编译器相关

| 变量 | 说明 | 示例 |
|------|------|------|
| `CROSS_COMPILE` | 编译器前缀 | `arm-linux-gnueabihf-` |
| `CC` | C编译器 | `$(CROSS_COMPILE)gcc` |
| `LD` | 链接器 | `$(CROSS_COMPILE)ld` |
| `OBJCOPY` | 格式转换 | `$(CROSS_COMPILE)objcopy` |

### 4.3 文件相关

| 变量 | 说明 |
|------|------|
| `HEAD-y` | 必须编译的头文件 |
| `CORE-y` | 核心代码 |
| `LIBS-y` | 库文件 |
| `OBJS-y` | 目标文件 |

---

## 五、链接脚本

### 5.1 链接脚本位置

```
arch/arm/cpu/armv7/u-boot.lds
```

### 5.2 链接脚本内容

```ld
OUTPUT_FORMAT("elf32-littlearm", "elf32-littlearm", "elf32-littlearm")
OUTPUT_ARCH(arm)
ENTRY(_start)

SECTIONS
{
    . = 0x00000000;
    . = ALIGN(4);
    .text :
    {
        *(.__image_copy_start)
        *(.vectors)
        arch/arm/cpu/armv7/start.o (.text*)
        *(.text*)
    }
    ...
}
```

---

## 六、编译目标

### 6.1 主要目标

| 目标 | 功能 |
|------|------|
| `all` | 默认目标，编译u-boot.bin等 |
| `clean` | 清理编译产物 |
| `distclean` | 完全清理（包括.config） |
| `%_defconfig` | 配置U-Boot |

### 6.2 编译产物

```
all目标生成：
├── u-boot.elf      ← ELF格式
├── u-boot.bin      ← 二进制格式
├── u-boot.imx      ← 添加IVT+DCD（可烧写）
├── u-boot.srec     ← S-Record格式
└── System.map      ← 符号表
```

---

## 七、Makefile流程图

```
make
  │
  ├── make xxx_defconfig → 生成.config
  │
  ├── include/config.mk → 读取架构、CPU等信息
  │
  ├── arch/arm/Makefile → 架构相关编译规则
  │
  ├── 编译各个目录的源文件
  │   ├── arch/arm/cpu/
  │   ├── board/
  │   ├── drivers/
  │   ├── common/
  │   └── ...
  │
  ├── 链接生成u-boot.elf
  │
  ├── objcopy生成u-boot.bin
  │
  └── 添加IVT+DCD生成u-boot.imx
```

---

## 八、编译脚本示例

```bash
#!/bin/bash
# mx6ull_alientek_emmc.sh

# 1. 清理
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- distclean

# 2. 配置
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- mx6ull_14x14_ddr512_emmc_defconfig

# 3. 编译
make V=1 ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -j12
```

---

## 九、常见问题

### 9.1 编译报错：找不到交叉编译器

**解决：** 确保交叉编译器已安装并在PATH中

### 9.2 编译报错：缺少ncurses库

**解决：** `sudo apt-get install libncurses5-dev`

### 9.3 编译报错：权限不足

**解决：** `chmod +x mx6ull_alientek_emmc.sh`

---

## 相关笔记

- [[30_U-Boot使用实验]] — U-Boot基本使用
- [[32_U-Boot启动流程详解]] — 启动流程分析
- [[33_U-Boot移植]] — U-Boot移植

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第31章
- U-Boot源码Makefile
