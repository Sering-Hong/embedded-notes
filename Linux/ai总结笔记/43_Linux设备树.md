---
tags:
  - Linux
  - ARM
  - 驱动开发
  - 设备树
  - DTS
  - DTB
status: 已完成
---

# Linux设备树

## 实验目标

学习**设备树**（Device Tree）的语法和使用，这是现代Linux驱动开发的核心。

> [!tip] 前置知识
> 本篇基于 [[42_新字符设备驱动实验]] 的内容，假设你已经掌握：
> - Linux驱动基础
> - C语言结构体

---

## 一、什么是设备树？

### 1.1 设备树的作用

设备树（Device Tree）用**树形结构**描述硬件信息。

```
系统总线
├── CPU
├── DDR内存
├── GPIO控制器
├── I2C控制器
│   ├── I2C1
│   │   ├── FT5426 (触摸IC)
│   │   └── AP3216C (传感器)
│   └── I2C2
├── SPI控制器
│   └── ICM-20608 (六轴传感器)
├── UART控制器
└── LCD控制器
```

### 1.2 为什么需要设备树？

| 时期 | 方式 | 问题 |
|------|------|------|
| 3.x版本前 | 板级文件(.c) | 内核臃肿，维护困难 |
| **3.x版本后** | **设备树(.dts)** | **内核精简，易于维护** |

> [!note] 设备树的由来
> Linux之父Linus对ARM社区大量冗余的板级信息文件不满，ARM社区引入了设备树机制。

### 1.3 相关文件类型

| 文件 | 说明 | 用途 |
|------|------|------|
| `.dts` | Device Tree Source | 板级设备信息 |
| `.dtsi` | Device Tree Source Include | SOC级信息（可被引用） |
| `.dtb` | Device Tree Blob | 编译后的二进制文件 |
| `.dtbo` | Device Tree Blob Overlay | 叠加设备树 |

---

## 二、DTS语法

### 2.1 基本结构

```dts
/ {
    node1 {
        property1 = "value";
        property2 = <0x1234>;
        
        child-node {
            property3 = "child value";
        };
    };
    
    node2 {
        property4 = <1 2 3>;
    };
};
```

### 2.2 节点命名

```dts
// 完整名称
i2c@021a0000 {
    ...
};

// 标签引用
&i2c1 {
    ...
};
```

### 2.3 属性类型

| 类型 | 语法 | 示例 |
|------|------|------|
| 字符串 | `"..."` | `compatible = "fsl,imx6ull-gpio"` |
| 整数 | `<...>` | `reg = <0x0209C000>` |
| 整数列表 | `<...>` | `reg = <0x0209C000 0x4000>` |
| 字节串 | `[...]` | `mac-address = [00 11 22 33 44 55]` |
| 字符串列表 | `"...", "..."` | `compatible = "fsl,imx6ull", "fsl,imx6ul"` |
| 混合 | `<...> "..."` | `test = <0x1234> "hello"` |

### 2.4 标准属性

#### compatible属性

```dts
// 设备兼容性字符串，用于匹配驱动
compatible = "fsl,imx6ull-gpio", "fsl,imx6ul-gpio";
```

#### reg属性

```dts
// 寄存器地址和大小
reg = <0x0209C000 0x4000>;
// 地址: 0x0209C000
// 大小: 0x4000
```

#### status属性

```dts
status = "okay";    // 设备可用
status = "disabled"; // 设备禁用
```

#### #address-cells和#size-cells

```dts
#address-cells = <1>;  // 地址占1个单元
#size-cells = <1>;     // 大小占1个单元

reg = <0x0209C000 0x4000>;  // 地址和大小各1个单元
```

---

## 三、设备树示例

### 3.1 完整设备树示例

```dts
/ {
    model = "Freescale i.MX6ULL ALIENTEK Board";
    compatible = "fsl,imx6ull-alientek", "fsl,imx6ull";

    chosen {
        stdout-path = &uart1;
    };

    memory {
        reg = <0x80000000 0x20000000>;  // 512MB
    };

    /* GPIO控制器 */
    gpio1: gpio@0209c000 {
        compatible = "fsl,imx6ul-gpio", "fsl,imx35-gpio";
        reg = <0x0209c000 0x4000>;
        interrupts = <GIC_SPI 66 IRQ_TYPE_LEVEL_HIGH>,
                     <GIC_SPI 67 IRQ_TYPE_LEVEL_HIGH>;
        gpio-controller;
        #gpio-cells = <2>;
        interrupt-controller;
        #interrupt-cells = <2>;
    };

    /* I2C控制器 */
    i2c1: i2c@021a0000 {
        #address-cells = <1>;
        #size-cells = <0>;
        compatible = "fsl,imx6ul-i2c", "fsl,imx21-i2c";
        reg = <0x021a0000 0x4000>;
        clocks = <&clks IMX6UL_CLK_I2C1>;
        status = "okay";

        /* AP3216C传感器 */
        ap3216c@1e {
            compatible = "alientek,ap3216c";
            reg = <0x1e>;
        };
    };

    /* UART串口 */
    uart1: serial@02020000 {
        compatible = "fsl,imx6ul-uart", "fsl,imx21-uart";
        reg = <0x02020000 0x4000>;
        interrupts = <GIC_SPI 26 IRQ_TYPE_LEVEL_HIGH>;
        clocks = <&clks IMX6UL_CLK_UART1_IPG>,
                 <&clks IMX6UL_CLK_UART1_SERIAL>;
        clock-names = "ipg", "per";
        status = "okay";
    };
};
```

---

## 四、设备树在驱动中的使用

### 4.1 获取设备树节点

```c
// 通过设备获取节点
struct device_node *np;
np = dev->of_node;

// 通过compatible查找节点
np = of_find_compatible_node(NULL, NULL, "fsl,imx6ul-gpio");
```

### 4.2 读取属性值

```c
int ret;
u32 reg[2];
const char *status;

// 读取reg属性
ret = of_property_read_u32_array(np, "reg", reg, 2);

// 读取status属性
ret = of_property_read_string(np, "status", &status);

// 读取整数属性
u32 value;
ret = of_property_read_u32(np, "my-property", &value);
```

### 4.3 常用OF操作函数

| 函数 | 功能 |
|------|------|
| `of_find_compatible_node` | 根据compatible查找节点 |
| `of_property_read_u32` | 读取u32属性 |
| `of_property_read_string` | 读取字符串属性 |
| `of_get_named_gpio` | 获取GPIO编号 |
| `of_address_to_resource` | 获取寄存器地址 |

---

## 五、设备树编译

### 5.1 编译命令

```bash
# 编译所有设备树
make dtbs

# 编译指定设备树
make imx6ull-alientek-emmc.dtb

# 也可以单独使用dtc工具
dtc -I dts -O dtb -o xxx.dtb xxx.dts
dtc -I dtb -O dts -o xxx.dts xxx.dtb
```

### 5.2 反编译

```bash
# 查看dtb内容
dtc -I dtb -O dts -o output.dts imx6ull-alientek-emmc.dtb
```

---

## 六、设备树加载流程

```
U-Boot
  │
  ▼ 将dtb加载到内存
  │
  ▼ 传递dtb地址给内核（r2寄存器）
  │
  ▼ Linux内核
  │
  ├── 解析dtb
  ├── 创建device_node树
  ├── 匹配platform_device和platform_driver
  └── 调用probe函数
```

---

## 七、Makefile修改

本章为语法学习，无需修改Makefile。

---

## 八、常见问题

### 8.1 设备树修改后不生效

**检查：** 是否重新编译dtb并烧写

### 8.2 驱动无法匹配设备树

**检查：** compatible字符串是否一致

---

## 相关笔记

- [[44_设备树下的LED驱动实验]] — 设备树驱动实例
- [[45_pinctrl和gpio子系统实验]] — GPIO子系统

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第43章
- Linux内核文档：Documentation/devicetree/
