---
tags:
  - Linux
  - ARM
  - 系统移植
  - Linux内核
  - 移植
status: 已完成
---

# Linux内核移植

## 实验目标

将NXP官方Linux内核**移植**到正点原子I.MX6U-ALPHA开发板。

> [!tip] 前置知识
> 本篇基于 [[36_Linux内核启动流程]] 的内容，假设你已经掌握：
> - Linux内核编译
> - U-Boot使用

---

## 一、内核移植流程

### 1.1 移植思路

```
NXP官方Linux内核
    │
    ├── 参考：I.MX6ULL EVK开发板
    │
    ▼
修改设备树、驱动
    │
    ▼
适配正点原子ALPHA开发板
```

### 1.2 移植步骤

1. 编译NXP官方内核
2. 测试官方内核能否启动
3. 修改设备树适配自己的硬件
4. 修改驱动（网络、LCD等）
5. 测试验证

---

## 二、编译NXP官方内核

### 2.1 修改顶层Makefile

```makefile
# 直接在Makefile中定义
ARCH = arm
CROSS_COMPILE = arm-linux-gnueabihf-
```

### 2.2 配置并编译

```bash
# 清理
make clean

# 配置（使用mfg配置文件）
make imx_v7_mfg_defconfig

# 编译
make -j16
```

### 2.3 编译产物

| 文件 | 位置 | 说明 |
|------|------|------|
| zImage | `arch/arm/boot/` | 内核镜像 |
| imx6ull-14x14-evk.dtb | `arch/arm/boot/dts/` | NXP官方设备树 |

---

## 三、测试官方内核

### 3.1 测试命令

```bash
# 在U-Boot中执行
tftp 80800000 zImage
tftp 83000000 imx6ull-14x14-evk.dtb
bootz 80800000 - 83000000
```

### 3.2 测试结果

- NXP官方内核可以在正点原子开发板上启动
- 需要设置正确的bootargs

```bash
setenv bootargs 'console=ttymxc0,115200 root=/dev/mmcblk1p2 rootwait rw'
saveenv
```

---

## 四、修改设备树

### 4.1 设备树文件位置

```
arch/arm/boot/dts/
├── imx6ull-14x14-evk.dts       ← NXP官方
├── imx6ull-14x14-evk-btwifi.dts
└── ...
```

### 4.2 创建自己的设备树

```bash
# 复制NXP官方设备树
cp arch/arm/boot/dts/imx6ull-14x14-evk.dts arch/arm/boot/dts/imx6ull-alientek-emmc.dts
```

### 4.3 修改设备树

```dts
/* imx6ull-alientek-emmc.dts */

/ {
    model = "Freescale i.MX6ULL ALIENTEK EMMC Board";
    compatible = "fsl,imx6ull-alientek-emmc", "fsl,imx6ull";

    memory {
        reg = <0x80000000 0x20000000>;  /* 512MB */
    };

    /* 修改LCD配置 */
    lcdif: lcdif@021c8000 {
        ...
    };

    /* 修改网络配置 */
    fec1: ethernet@02188000 {
        ...
    };
    ...
};
```

### 4.4 修改Makefile

```makefile
# arch/arm/boot/dts/Makefile
dtb-$(CONFIG_SOC_IMX6ULL) += \
    imx6ull-14x14-evk.dtb \
    imx6ull-alientek-emmc.dtb  # 添加
```

---

## 五、修改驱动

### 5.1 网络驱动

**修改设备树中的FEC配置：**

```dts
&fec1 {
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_enet1>;
    phy-mode = "rmii";
    phy-handle = <&ethphy0>;
    status = "okay";

    mdio {
        #address-cells = <1>;
        #size-cells = <0>;

        ethphy0: ethernet-phy@0 {
            reg = <0>;
        };
    };
};
```

### 5.2 LCD驱动

**修改设备树中的LCD配置：**

```dts
&lcdif {
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_lcdif_dat
                 &pinctrl_lcdif_ctrl>;
    display = <&display0>;
    status = "okay";

    display0: display {
        bits-per-pixel = <24>;
        bus-width = <24>;

        display-timings {
            native-mode = <&timing0>;
            timing0: timing0 {
                clock-frequency = <51200000>;
                hactive = <1024>;
                vactive = <600>;
                hsync-len = <20>;
                hback-porch = <140>;
                hfront-porch = <160>;
                vsync-len = <3>;
                vback-porch = <20>;
                vfront-porch = <12>;
            };
        };
    };
};
```

---

## 六、编译脚本

### 6.1 完整编译脚本

```bash
#!/bin/sh
# mx6ull_alientek_emmc.sh

make distclean
make imx_v7_mfg_defconfig
make -j16

# 复制编译产物
cp arch/arm/boot/zImage /home/user/tftpboot/
cp arch/arm/boot/dts/imx6ull-alientek-emmc.dtb /home/user/tftpboot/

echo "编译完成！"
```

---

## 七、测试验证

### 7.1 测试命令

```bash
# U-Boot中执行
tftp 80800000 zImage
tftp 83000000 imx6ull-alientek-emmc.dtb
bootz 80800000 - 83000000
```

### 7.2 测试项目

| 测试项 | 预期结果 |
|--------|----------|
| 内核启动 | 正常启动 |
| 网络 | 能ping通 |
| LCD | 正常显示 |
| 串口 | 正常输出 |

---

## 八、常见问题

### 8.1 内核启动失败

**检查项：**
1. 设备树是否正确
2. bootargs是否正确
3. 根文件系统是否存在

### 8.2 网络不通

**检查项：**
1. 设备树中FEC配置
2. PHY地址是否正确
3. 网络驱动是否加载

### 8.3 LCD不显示

**检查项：**
1. 设备树中LCD时序
2. 背光是否开启
3. LCD驱动是否加载

---

## 相关笔记

- [[35_Linux内核顶层Makefile详解]] — 内核编译
- [[36_Linux内核启动流程]] — 启动流程
- [[38_根文件系统构建]] — 根文件系统

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第37章
- NXP官方Linux源码
