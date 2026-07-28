---
tags:
  - Linux
  - ARM
  - 系统移植
  - U-Boot
  - 移植
status: 已完成
---

# U-Boot移植

## 实验目标

将NXP官方U-Boot**移植**到正点原子I.MX6ULL开发板。

> [!tip] 前置知识
> 本篇基于 [[32_U-Boot启动流程详解]] 的内容，假设你已经掌握：
> - U-Boot启动流程
> - Makefile分析

---

## 一、U-Boot移植流程

### 1.1 移植思路

```
NXP官方U-Boot
    │
    ├── 参考：I.MX6ULL EVK开发板
    │
    ▼
修改配置、驱动、设备树
    │
    ▼
适配正点原子ALPHA开发板
```

> [!note] 核心思想
> 不是从零开始写，而是在**官方U-Boot**基础上修改，适配自己的硬件。

### 1.2 移植步骤

1. 找到参考开发板的配置文件
2. 编译并测试官方U-Boot
3. 创建自己的开发板配置
4. 修改驱动（时钟、DDR、网络等）
5. 修改设备树
6. 测试验证

---

## 二、查找参考配置

### 2.1 配置文件位置

```
configs/
├── mx6ull_14x14_evk_emmc_defconfig  ← NXP官方EMMC
├── mx6ull_14x14_evk_nand_defconfig  ← NXP官方NAND
└── ...
```

### 2.2 选择配置文件

| 核心板 | 配置文件 |
|--------|----------|
| 512MB DDR + 8GB EMMC | `mx6ull_14x14_evk_emmc_defconfig` |
| 256MB DDR + 512MB NAND | `mx6ull_14x14_evk_nand_defconfig` |

---

## 三、编译官方U-Boot

### 3.1 编译命令

```bash
# 清理
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- distclean

# 配置（NXP官方EVK开发板）
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- mx6ull_14x14_evk_emmc_defconfig

# 编译
make V=1 ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -j16
```

### 3.2 编译脚本

```bash
#!/bin/bash
# mx6ull_14x14_evk_emmc.sh

make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- distclean
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- mx6ull_14x14_evk_emmc_defconfig
make V=1 ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -j16
```

### 3.3 烧写测试

```bash
chmod 777 imxdownload
./imxdownload u-boot.bin /dev/sdd
```

**测试结果：**
- NXP官方U-Boot可以在正点原子开发板上启动
- DDR识别正确（512MB）
- SD卡/EMMC驱动正常

---

## 四、创建自己的开发板

### 4.1 添加开发板配置

**步骤：**

1. 复制NXP官方配置文件
```bash
cp configs/mx6ull_14x14_evk_emmc_defconfig configs/mx6ull_14x14_alientek_emmc_defconfig
```

2. 修改配置文件中的板子名称

3. 添加开发板对应的头文件
```c
// include/configs/mx6ull_alientek_emmc.h
#ifndef __MX6ULL_ALIENTEK_EMMC_CONFIG_H
#define __MX6ULL_ALIENTEK_EMMC_CONFIG_H

#include "mx6ullevk.h"

/* 自定义配置 */
#define CONFIG_SYS_MMC_ENV_DEV  1
#define CONFIG_SYS_FSL_USDHC_NUM 2

#endif
```

4. 修改Board相关文件
```
board/freescale/mx6ullalientek/
├── mx6ullalientek.c
├── Kconfig
├── MAINTAINERS
├── Makefile
└── imximage.cfg
```

### 4.2 修改Kconfig

```kconfig
# board/freescale/mx6ullalientek/Kconfig
config TARGET_MX6ULL_ALIENTEK_EMMC
    bool "Support i.MX6ULL ALIENTEK EMMC Board"
    select MX6ULL
    select DM
    select DM_THERMAL

config SYS_BOARD
    default "mx6ullalientek"

config SYS_VENDOR
    default "freescale"

config SYS_CONFIG_NAME
    default "mx6ull_alientek_emmc"
```

### 4.3 修改顶层Kconfig

```kconfig
# 在适当位置添加
source "board/freescale/mx6ullalientek/Kconfig"
```

---

## 五、修改驱动

### 5.1 时钟配置

**修改文件：** `board/freescale/mx6ullalientek/mx6ullalientek.c`

```c
static struct clk_setting {
    ...
} clock_config = {
    /* PLL配置 */
    .pll = 792,  // 792MHz
    ...
};
```

### 5.2 DDR配置

**修改文件：** `board/freescale/mx6ullalientek/lpddr3_timing.c`

根据DDR芯片型号修改时序参数。

### 5.3 网络配置

**修改文件：** `board/freescale/mx6ullalientek/mx6ullalientek.c`

```c
static iomux_v3_cfg_t const fec1_pads[] = {
    MX6_PAD_ENET1_TX_EN__ENET1_TX_EN | MUX_PAD_CTRL(ENET_PAD_CTRL),
    MX6_PAD_ENET1_TX_DATA0__ENET1_TDATA00 | MUX_PAD_CTRL(ENET_PAD_CTRL),
    ...
};
```

---

## 六、修改设备树

### 6.1 设备树文件位置

```
arch/arm/boot/dts/
├── imx6ull-14x14-evk.dts       ← NXP官方
└── imx6ull-alientek-emmc.dts   ← 正点原子
```

### 6.2 设备树修改内容

```dts
/* imx6ull-alientek-emmc.dts */

/ {
    model = "Freescale i.MX6ULL ALIENTEK EMMC Board";
    compatible = "fsl,imx6ull-alientek-emmc", "fsl,imx6ull";

    memory {
        reg = <0x80000000 0x20000000>;  /* 512MB */
    };

    ...
};
```

---

## 七、编译测试

### 7.1 编译脚本

```bash
#!/bin/bash
# mx6ull_alientek_emmc.sh

make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- distclean
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- mx6ull_14x14_alientek_emmc_defconfig
make V=1 ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -j16
```

### 7.2 测试项目

| 测试项 | 命令 | 预期结果 |
|--------|------|----------|
| 启动 | - | 正常启动 |
| DDR | `bdinfo` | 512MB |
| SD卡 | `mmc dev 0; mmc info` | 识别正确 |
| EMMC | `mmc dev 1; mmc info` | 识别正确 |
| 网络 | `ping 192.168.1.1` | 通 |

---

## 八、移植要点

### 8.1 需要修改的文件

| 文件 | 修改内容 |
|------|----------|
| `configs/xxx_defconfig` | 配置文件 |
| `include/configs/xxx.h` | 板级配置头文件 |
| `board/vendor/board/` | 板级驱动代码 |
| `arch/arm/boot/dts/xxx.dts` | 设备树 |

### 8.2 关键配置项

```c
/* include/configs/mx6ull_alientek_emmc.h */

/* DDR配置 */
#define CONFIG_SYS_SDRAM_BASE       0x80000000
#define CONFIG_SYS_MEMTEST_START    0x80000000

/* EMMC配置 */
#define CONFIG_SYS_MMC_ENV_DEV      1
#define CONFIG_SYS_FSL_USDHC_NUM    2

/* 网络配置 */
#define CONFIG_FEC_MXC_PHYADDR      0
#define CONFIG_NETMASK              255.255.255.0
```

---

## 九、常见问题

### 9.1 编译报错：找不到板子

**解决：** 检查Kconfig配置是否正确

### 9.2 DDR初始化失败

**解决：** 检查DDR时序参数，使用ddr_stress_tester校准

### 9.3 网络不通

**解决：** 检查PHY地址、RGMII配置

---

## 相关笔记

- [[30_U-Boot使用实验]] — U-Boot基本使用
- [[32_U-Boot启动流程详解]] — 启动流程分析
- [[34_U-Boot图形化配置及其原理]] — 图形化配置

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第33章
- NXP官方U-Boot源码
