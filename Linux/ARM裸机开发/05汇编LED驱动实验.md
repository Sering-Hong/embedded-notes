---
tags:
  - Linux
  - ARM
  - 裸机开发
  - 汇编
  - GPIO
  - LED
status: 已完成
---

# 汇编LED驱动实验

## 实验目标

通过 ARM 汇编语言操作 i.MX6ULL 的 GPIO 寄存器，点亮 ALPHA 开发板上的 LED 灯（连接在 **GPIO1_IO03** 引脚，**低电平点亮**）。

---

## 为什么要学 Cortex-A 汇编？

| 用途         | 说明                   |
| ---------- | -------------------- |
| 初始化 SOC 外设 | 某些硬件配置只能用汇编完成        |
| 初始化 DDR    | i.MX6U 不需要，但其他平台可能需要 |
| 设置 SP 指针   | 指向 DDR，搭建 C 语言运行环境   |

> 💡 裸机开发中汇编是第一步，后续会过渡到 C 语言。

---

## 硬件原理分析

### LED 电路连接

LED 连接在 i.MX6ULL 的 **GPIO1_IO03** 引脚上。让 LED 亮的本质就是让该引脚**输出低电平**（阳极接 VCC，阴极接 GPIO）。

### 为什么不能直接控制 GPIO？

芯片上电后，所有引脚处于**默认状态**（高阻/未定义），必须手动配置才能使用。

> 就像一把瑞士军刀，你得先把对应的刀片打开才能用。

### STM32 vs i.MX6ULL 初始化对比

| 步骤 | STM32 | i.MX6ULL |
|------|-------|----------|
| 使能时钟 | `RCC->AHB1ENR \|= xxx` | `CCGR0~CCGR6 = 0xFFFFFFFF` |
| IO 复用 | `GPIOx->MODER` | `IOMUXC_SW_MUX_CTL_xxx` |
| 电气属性 | `GPIOx->OSPEEDR` 等 | `IOMUXC_SW_PAD_CTL_xxx` |
| 输出控制 | `GPIOx->ODR` | `GPIOx_DR` |

---

## 如何查阅参考手册找寄存器？

裸机开发中最重要的技能之一就是**查手册**。寄存器地址和位域定义全部来自芯片厂商的 **Reference Manual（参考手册）**，不是靠背的。

### 找哪份文档？

对于 i.MX6ULL，核心文档是：

| 文档                   | 全称                                                  | 用途             |
| -------------------- | --------------------------------------------------- | -------------- |
| **Reference Manual** | *i.MX 6ULL Applications Processor Reference Manual* | 查寄存器地址、位域、功能描述 |
| **Data Sheet**       | *i.MX 6ULL Applications Processor Datasheet*        | 查电气参数、引脚定义、时序  |

> 💡 NXP 官网可免费下载，搜索 `i.MX6ULL Reference Manual PDF` 即可。文档编号：**IMX6ULLRM**。

### 寄存器命名规律

芯片寄存器的命名是有规律的，掌握命名规则后可以快速定位：

| 前缀          | 模块                              | 本实验涉及                                                   |
| ----------- | ------------------------------- | ------------------------------------------------------- |
| **CCM_**    | Clock Controller Module（时钟控制模块） | `CCM_CCGR0~6`                                           |
| **IOMUXC_** | IO Mux Controller（引脚复用控制器）      | `IOMUXC_SW_MUX_CTL_PAD_xxx`、`IOMUXC_SW_PAD_CTL_PAD_xxx` |
| **GPIOx_**  | General Purpose IO（通用 IO）       | `GPIO1_DR`、`GPIO1_GDIR`                                 |
| **ARM_**    | ARM 核心相关                        | —                                                       |
| **SNVS_**   | Secure Non-Volatile Storage     | —                                                       |
| **SRC_**    | System Reset Controller         | —                                                       |

### 按功能分类的记忆

| 配置阶段 | 寄存器命名模式 | 说明 |
|----------|---------------|------|
| **时钟使能** | `CCM_CCGRn` | Clock Gate Register，每 2 bit 控制一个模块 |
| **引脚复用** | `IOMUXC_SW_MUX_CTL_PAD_<引脚名>` | Software Mux Control，选功能 |
| **电气属性** | `IOMUXC_SW_PAD_CTL_PAD_<引脚名>` | Software Pad Control，配电气参数 |
| **GPIO 方向** | `GPIOx_GDIR` | General Direction Register，1=输出 |
| **GPIO 数据** | `GPIOx_DR` | Data Register，读写引脚电平 |

### 查找步骤（以 GPIO1_IO03 为例）

**步骤 1：确定引脚名**

先看原理图，找到 LED 连的是哪个引脚 → `GPIO1_IO03`。

**步骤 2：在 Reference Manual 中搜索**

打开 PDF，用 `Ctrl+F` 搜索引脚名 `GPIO1_IO03`，会找到两类寄存器：

- `IOMUXC_SW_MUX_CTL_PAD_GPIO1_IO03` → **复用选择**
- `IOMUXC_SW_PAD_CTL_PAD_GPIO1_IO03` → **电气属性**

**步骤 3：确认地址**

每个寄存器条目会标注 **地址（Offset）**，格式类似：

```
Address: 0x020E_0068  (IOMUXC base + 0x68)
```

> ⚠️ 注意：手册中有些给的是**偏移地址（Offset）**，需要加上模块基地址才是绝对地址。i.MX6ULL 各模块基地址：

| 模块 | 基地址 |
|------|--------|
| IOMUXC | `0x020E0000` |
| CCM | `0x020C4000` |
| GPIO1 | `0x0209C000` |
| GPIO2 | `0x020A0000` |
| GPIO3 | `0x020A4000` |
| GPIO4 | `0x020A8000` |
| GPIO5 | `0x020AC000` |

**步骤 4：看位域定义**

点开寄存器条目，会有位域图（Bit Field Diagram），标明每个 bit 的名称和功能。比如：

```
IOMUXC_SW_MUX_CTL_PAD_GPIO1_IO03 (0x020E_0068)
bit[3:0]  MUX_MODE  — 0000=ALT0, ..., 0101=ALT5(GPIO)
bit[4]    SION      — 0=normal, 1=input loopback
```

### 验证地址是否正确的方法

| 方法 | 操作 |
|------|------|
| **交叉验证** | 在手册中搜索寄存器名，确认地址一致 |
| **看基地址+偏移** | 用模块基地址 + Offset 计算，和代码中的地址对比 |
| **看 NXP 官方 SDK** | NXP 提供的 `MCUXpresso SDK` 中有头文件定义了所有寄存器地址 |
| **反汇编验证** | 用 `objdump` 反汇编，看代码访问的地址是否和手册一致 |

> 💡 **经验之谈**：不同版本的芯片（如 i.MX6ULL vs i.MX6UL）寄存器地址可能不同，务必确认你查的是**对应芯片型号**的手册。

---

## 四步初始化流程详解

### 第①步：使能时钟

**为什么？** 现代 SOC 为了省电，所有外设的时钟**默认关闭**。没有时钟信号，寄存器无法工作。

**怎么操作？** i.MX6ULL 有 7 个时钟控制寄存器 **CCGR0 ~ CCGR6**，每 2 位控制一个外设模块：

| 位值 | 含义 |
|------|------|
| `00` | 关闭时钟 |
| `01` | 保留 |
| `10` | 保留 |
| `11` | **使能时钟** |

将所有寄存器设为 `0xFFFFFFFF`（全 1），即**使能所有外设时钟**。

```asm
@ 使能所有外设时钟（简单粗暴，实验阶段够用）
ldr r0, =0x020c4068     @ CCGR0 地址
ldr r1, =0xffffffff     @ 使能所有时钟
str r1, [r0]            @ 写入 CCGR0

ldr r0, =0x020c406c     @ CCGR1
str r1, [r0]
ldr r0, =0x020c4070     @ CCGR2
str r1, [r0]
ldr r0, =0x020c4074     @ CCGR3
str r1, [r0]
ldr r0, =0x020c4078     @ CCGR4
str r1, [r0]
ldr r0, =0x020c407c     @ CCGR5
str r1, [r0]
ldr r0, =0x020c4080     @ CCGR6
str r1, [r0]
```

> 💡 实际产品中应只使能需要的时钟以省电，但实验阶段全部使能更简单。

---

### 第②步：IO 复用配置（MUX）

**为什么？** 一个芯片引脚通常有**多个功能**（GPIO、UART_TX、SPI_CLK 等），同一时刻只能选一个。

**怎么操作？** 设置 **IOMUXC_SW_MUX_CTL_PAD_GPIO1_IO03** 寄存器的 **bit[3:0]**：

| 值 | 含义 |
|----|------|
| 0 | 关闭（Analog 模式） |
| 1~4 | 保留/其他功能 |
| **5** | **GPIO 模式** ← 设成这个 |
| 6 | ENET |

```asm
@ 将 GPIO1_IO03 复用为 GPIO 功能
ldr r0, =0x020E0068     @ IOMUXC_SW_MUX_CTL_PAD_GPIO1_IO03 地址
ldr r1, =0x5            @ ALT5 模式 = GPIO
str r1, [r0]
```

---

### 第③步：配置电气属性（PAD）

引脚的电气特性决定了物理层面的表现：

| 属性 | 作用 |
|------|------|
| **压摆率（Slew Rate）** | 信号变化速度，太快有 EMI 干扰，太慢信号质量差 |
| **驱动能力（Drive Strength）** | 能输出多大的电流，驱动 LED 需要足够 |
| **上下拉（Pull Up/Down）** | 引脚悬空时保持确定电平，防止噪声 |
| **开漏（Open Drain）** | 适合线与逻辑，这里用不到 |
| **速度** | 引脚支持的最高频率 |

**IOMUXC_SW_PAD_CTL_PAD_GPIO1_IO03** 寄存器位域详解（地址 `0x020e02f4`）：

| 位域 | 值 | 含义 |
|------|-----|------|
| bit0 | 0 | 低速率 |
| bit5:3 | 110 | R0/6 驱动能力 |
| bit7:6 | 10 | 100MHz 速度 |
| bit11 | 0 | 关闭开漏输出 |
| bit12 | 1 | 使能 pull/keeper |
| bit13 | 0 | keeper 模式 |
| bit15:14 | 00 | 100k 下拉 |
| bit16 | 0 | 禁止 HYS（滞后） |

> 计算：`0 0 00 0 1 0 10 110 0` = `0x10B0`

```asm
@ 配置 GPIO1_IO03 的电气属性
ldr r0, =0x020e02f4     @ IOMUXC_SW_PAD_CTL_PAD_GPIO1_IO03 地址
ldr r1, =0x10b0         @ 配置值
str r1, [r0]
```

---

### 第④步：配置 GPIO 方向 + 控制电平

前三步是"准备工作"，现在终于可以控制 GPIO 了。

**方向寄存器** `GPIO1_GDIR`（`0x0209c004`）：bit3=1 表示**输出方向**。

**数据寄存器** `GPIO1_DR`（`0x0209c000`）：bit3=0 输出**低电平**，LED 点亮。

```asm
@ 设置 GPIO1_IO03 为输出方向
ldr r0, =0x0209c004     @ GPIO1_GDIR 地址
ldr r1, =0x8            @ bit3=1，输出方向
str r1, [r0]

@ 控制 LED：输出低电平，点亮 LED
ldr r0, =0x0209c000     @ GPIO1_DR 地址
ldr r1, =0              @ 输出低电平
str r1, [r0]
```

> 💡 LED 是低电平点亮（阳极接 VCC，阴极接 GPIO），所以写 0 点亮。

---

## 汇编指令速查

本实验只用到两条核心指令：

| 指令 | 作用 | 示例 |
|------|------|------|
| `LDR Rn, =addr/value` | 把地址或常数加载到寄存器 | `LDR R0, =0x020c4068` |
| `STR Rn, [Rn]` | 把值存到指定内存地址（写入寄存器） | `STR R1, [R0]` |

本质就是**往特定的内存地址写入特定的值**。i.MX6ULL 的寄存器都是**内存映射（Memory-Mapped）**的，每个寄存器对应一个固定的物理地址。

---

## 完整汇编代码

```asm
.global _start          @ 声明 _start 为全局符号，作为程序入口点

_start:
    @ ========== 第一步：使能所有外设时钟 ==========
    @ CCM_CCGR0~CCGR6 控制所有外设时钟的使能
    @ 写入 0xFFFFFFFF 使能所有时钟
    ldr r0, =0x020c4068     @ CCGR0
    ldr r1, =0xffffffff
    str r1, [r0]

    ldr r0, =0x020c406c     @ CCGR1
    str r1, [r0]
    ldr r0, =0x020c4070     @ CCGR2
    str r1, [r0]
    ldr r0, =0x020c4074     @ CCGR3
    str r1, [r0]
    ldr r0, =0x020c4078     @ CCGR4
    str r1, [r0]
    ldr r0, =0x020c407c     @ CCGR5
    str r1, [r0]
    ldr r0, =0x020c4080     @ CCGR6
    str r1, [r0]

    @ ========== 第二步：配置 GPIO1_IO03 复用为 GPIO ==========
    @ IOMUXC_SW_MUX_CTL_PAD_GPIO1_IO03 bit[3:0] = 5 (ALT5 = GPIO)
    ldr r0, =0x020E0068
    ldr r1, =0x5
    str r1, [r0]

    @ ========== 第三步：配置电气属性 ==========
    @ IOMUXC_SW_PAD_CTL_PAD_GPIO1_IO03 = 0x10B0
    ldr r0, =0x020e02f4
    ldr r1, =0x10b0
    str r1, [r0]

    @ ========== 第四步：设置 GPIO 方向为输出 ==========
    @ GPIO1_GDIR bit3 = 1 表示输出方向
    ldr r0, =0x0209c004
    ldr r1, =0x8
    str r1, [r0]

    @ ========== 第五步：控制 LED 亮灭 ==========
    @ GPIO1_DR bit3 = 0 输出低电平，LED 点亮
    ldr r0, =0x0209c000
    ldr r1, =0
    str r1, [r0]

    @ ========== 第六步：死循环保持状态 ==========
loop:
    b loop                  @ 无限跳转，程序停留在此处
```

---

## 编译流程

裸机代码的编译分为四步：

| 步骤 | 工具 | 作用 | 产物 |
|------|------|------|------|
| 1 | `arm-linux-gnueabihf-gcc` | 将 .s/.c 编译为 .o 目标文件 | `led.o` |
| 2 | `arm-linux-gnueabihf-ld` | 将 .o 链接为 ELF 可执行文件 | `led.elf` |
| 3 | `arm-linux-gnueabihf-objcopy` | 将 ELF 转为纯二进制 bin 文件 | `led.bin` |
| 4 | `arm-linux-gnueabihf-objdump` | 将 ELF 反汇编（调试用） | `led.dis` |

### 链接起始地址

对于 i.MX6ULL，代码运行在 RAM 中：

| 内存类型 | 地址范围 | 说明 |
|----------|----------|------|
| 内部 RAM | `0x900000 ~ 0x91FFFF` | 片内 SRAM |
| 外部 DDR（512MB） | `0x80000000 ~ 0x9FFFFFFF` | ALPHA 开发板 |
| 外部 DDR（256MB） | `0x80000000 ~ 0x8FFFFFFF` | — |

本实验链接起始地址为 **`0x87800000`**。

> ⚠️ bin 文件的运行地址一定要和链接起始地址一致（位置无关代码除外）。

### 编译命令

```bash
# 编译
arm-linux-gnueabihf-gcc -g -c led.s -o led.o

# 链接（指定起始地址 0x87800000）
arm-linux-gnueabihf-ld -Ttext 0x87800000 led.o -o led.elf

# 转为 bin
arm-linux-gnueabihf-objcopy -O binary -g -S led.elf led.bin

# 反汇编（调试用）
arm-linux-gnueabihf-objdump -D led.elf > led.dis
```

### Makefile

```makefile
led.bin : led.s
	arm-linux-gnueabihf-gcc -g -c led.s -o led.o
	arm-linux-gnueabihf-ld -Ttext 0x87800000 led.o -o led.elf
	arm-linux-gnueabihf-objcopy -O binary -S -g led.elf led.bin
	arm-linux-gnueabihf-objdump -D led.elf > led.dis

clean:
	rm -f *.o led.bin led.elf led.dis
```

---

## 烧写到 SD 卡

i.MX6ULL 不能直接运行 bin 文件，需要先添加**头部信息**（包含 DDR 初始化参数）。SOC 内部 boot ROM 会读取头部、初始化 DDR，然后将 bin 拷贝到指定位置。

使用正点原子提供的 `imxdownload` 工具完成烧写：

```bash
# 1. 给予执行权限
chmod 777 imxdownload

# 2. 烧写（替换 /dev/sdf 为你的 SD 卡设备）
./imxdownload led.bin /dev/sdf
```

> ⚠️ `imxdownload` 会自动向 `led.bin` 添加头部，生成 `load.imx` 文件，最终烧写到 SD 卡的**绝对地址**上（不是简单拷贝）。

### 烧写流程总结

| 步骤 | 操作 |
|------|------|
| 1 | 确认 SD 卡设备名：`ls /dev/sd*` |
| 2 | `chmod 777 imxdownload` |
| 3 | `./imxdownload led.bin /dev/sdX` |
| 4 | 将 SD 卡插入开发板，拨动开关从 SD 卡启动 |

---

## 总结

**一句话概括：嵌入式开发的核心就是"先配置，后使用"，每一步都是在跟硬件寄存器打交道。**

```
上电 → 时钟关闭（一切不工作）
  ↓ 使能时钟
引脚功能未知（不一定是 GPIO）
  ↓ 配置 MUX
引脚电气特性默认（可能不适合驱动负载）
  ↓ 配置 PAD
GPIO 方向不确定（可能是输入）
  ↓ 配置 GDIR
  ↓
终于可以控制电平了 → LED 亮/灭
```

> [!note] 关键寄存器速查
> | 寄存器 | 地址 | 作用 |
> |--------|------|------|
> | CCM_CCGR0~6 | `0x020c4068~0x020c4080` | 外设时钟使能 |
> | IOMUXC_SW_MUX_CTL_PAD_GPIO1_IO03 | `0x020E0068` | IO 复用为 GPIO |
> | IOMUXC_SW_PAD_CTL_PAD_GPIO1_IO03 | `0x020e02f4` | 电气属性配置 |
> | GPIO1_GDIR | `0x0209c004` | GPIO 方向控制 |
> | GPIO1_DR | `0x0209c000` | GPIO 数据输出 |
