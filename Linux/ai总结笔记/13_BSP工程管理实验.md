---
tags:
  - Linux
  - ARM
  - 裸机开发
  - BSP
  - 工程管理
  - Makefile
status: 已完成
---

# BSP工程管理实验

## 实验目标

学习如何对裸机工程进行**模块化管理**，将不同功能的源码文件分目录存放，参考STM32的工程结构，实现代码的分类化和模块化，便于维护和阅读。

> [!tip] 前置知识
> 本篇基于 [[08_2 Makefile与工具链笔记]] 的内容，假设你已经掌握：
> - Makefile的基本语法和编写方法
> - GCC交叉编译器的使用
> - 链接脚本的作用和编写
> - [[07C语言下LED]] 中LED驱动的实现

---

## 一、为什么要进行工程管理？

### 1.1 问题：代码混乱

在前面的章节中，所有源码文件都放在工程根目录下：

```
问题工程目录结构：
├── start.S
├── main.c
├── main.h
├── cc.h
├── fsl_common.h
├── fsl_iomuxc.h
├── MCIMX6Y2.h
├── Makefile
└── imx6ul.lds
```

> [!warning] 这样做的问题
> - 文件少时还行，但当工程文件达到几十、上百个时，目录会**混乱不堪**
> - 所有功能代码都写在 `main.c` 中，**难以维护**
> - 无法复用驱动代码，每次新工程都要**复制粘贴**

### 1.2 解决方案：参考STM32工程结构

我们可以参考STM32的工程目录结构：

```
STM32工程结构（参考）：
├── HARDWARE/          ← 硬件驱动
├── STM32F10x_FWLib/   ← 官方库
├── CORE/              ← 核心文件
├── OBJ/               ← 编译输出
└── USER/              ← 用户代码
```

---

## 二、BSP工程目录结构设计

### 2.1 目录规划

本实验创建的工程目录结构：

```
5_ledc_bsp/
├── bsp/                    ← Board Support Package（板级支持包）
│   ├── clk/                ← 时钟驱动
│   │   ├── bsp_clk.h
│   │   └── bsp_clk.c
│   ├── delay/              ← 延时驱动
│   │   ├── bsp_delay.h
│   │   └── bsp_delay.c
│   └── led/                ← LED驱动
│       ├── bsp_led.h
│       └── bsp_led.c
├── imx6ul/                 ← 芯片相关文件（NXP官方SDK）
│   ├── cc.h
│   ├── MCIMX6Y2.h
│   ├── fsl_common.h
│   ├── fsl_iomuxc.h
│   └── imx6ul.h            ← 总头文件
├── obj/                    ← 编译输出目录（.o文件）
├── project/                ← 工程文件
│   ├── start.S             ← 启动文件
│   └── main.c              ← 主程序
├── Makefile                ← 构建脚本
└── imx6ul.lds              ← 链接脚本
```

### 2.2 目录职责说明

| 目录 | 作用 | 存放内容 |
|------|------|----------|
| `bsp/` | 板级驱动 | 各外设驱动的 `.h` 和 `.c` 文件 |
| `imx6ul/` | 芯片SDK | NXP官方提供的头文件和库文件 |
| `obj/` | 编译输出 | 所有 `.o` 文件，便于清理 |
| `project/` | 用户代码 | 启动文件和主程序 |

> [!note] BSP是什么？
> BSP = Board Support Package（板级支持包），是介于硬件和应用之间的驱动层代码。
> 
> - **硬件层**：GPIO、UART、I2C等外设寄存器
> - **BSP层**：封装好的驱动函数（如 `led_init()`、`clk_enable()`）
> - **应用层**：调用BSP函数实现业务逻辑

---

## 三、代码模块化实现

### 3.1 芯片总头文件 — imx6ul.h

```c
#ifndef __IMX6UL_H
#define __IMX6UL_H

#include "cc.h"           // 数据类型定义
#include "MCIMX6Y2.h"     // 寄存器定义（NXP官方SDK）
#include "fsl_common.h"   // 通用工具函数
#include "fsl_iomuxc.h"   // IO复用配置函数

#endif
```

> [!tip] 设计思路
> 创建一个总头文件，包含所有芯片相关的头文件。其他驱动只需要 `#include "imx6ul.h"` 即可，无需关心具体包含哪些文件。

### 3.2 LED驱动模块 — bsp_led

**bsp_led.h：**

```c
#ifndef __BSP_LED_H
#define __BSP_LED_H

#include "imx6ul.h"       // 包含芯片头文件

// LED编号定义
#define LED0  0

// LED状态定义（在cc.h中已定义，这里列出供参考）
// #define ON    1
// #define OFF   0

// 函数声明
void led_init(void);                    // LED初始化
void led_switch(int led, int status);   // LED开关控制

#endif
```

**bsp_led.c：**

```c
#include "bsp_led.h"

/*
 * @description : 初始化LED对应的GPIO
 * @param       : 无
 * @return      : 无
 */
void led_init(void)
{
    /* 1、初始化IO复用 */
    // GPIO1_IO03 复用为 GPIO 功能（ALT5）
    IOMUXC_SetPinMux(IOMUXC_GPIO1_IO03_GPIO1_IO03, 0);

    /* 2、配置GPIO1_IO03的IO属性 */
    // bit[16:0] : HYS关闭
    // bit[15:14]: 10 默认下拉
    // bit[13]   : 0 keeper功能
    // bit[12]   : 1 pull/keeper使能
    // bit[11]   : 0 关闭开路输出
    // bit[7:6]  : 10 速度100MHz
    // bit[5:3]  : 110 R0/6驱动能力
    // bit[0]    : 0 低转换率
    IOMUXC_SetPinConfig(IOMUXC_GPIO1_IO03_GPIO1_IO03, 0x10B0);

    /* 3、初始化GPIO，GPIO1_IO03设置为输出 */
    GPIO1->GDIR |= (1 << 3);  // bit[3] = 1，输出模式

    /* 4、设置GPIO1_IO03输出低电平，打开LED0 */
    GPIO1->DR &= ~(1 << 3);   // bit[3] = 0，输出低电平
}

/*
 * @description     : LED控制函数，控制LED打开还是关闭
 * @param - led     : 要控制的LED灯编号
 * @param - status  : 0-关闭LED，1-打开LED
 * @return          : 无
 */
void led_switch(int led, int status)
{
    switch(led)
    {
        case LED0:
            if(status == ON)
                GPIO1->DR &= ~(1 << 3);   // 输出低电平，打开LED
            else if(status == OFF)
                GPIO1->DR |= (1 << 3);    // 输出高电平，关闭LED
            break;
    }
}
```

> [!note] 代码要点
> 1. 使用NXP官方SDK函数 `IOMUXC_SetPinMux()` 和 `IOMUXC_SetPinConfig()` 配置引脚
> 2. 通过位操作 `|=` 和 `&=~` 修改寄存器，避免影响其他位
> 3. LED低电平点亮（硬件设计决定）

### 3.3 时钟驱动模块 — bsp_clk

**bsp_clk.h：**

```c
#ifndef __BSP_CLK_H
#define __BSP_CLK_H

#include "imx6ul.h"

// 函数声明
void clk_enable(void);  // 使能所有外设时钟

#endif
```

**bsp_clk.c：**

```c
#include "bsp_clk.h"

/*
 * @description : 使能I.MX6U所有外设时钟
 * @param       : 无
 * @return      : 无
 */
void clk_enable(void)
{
    // CCM_CCGR0~CCM_CCGR6 这7个寄存器控制所有外设时钟
    // 每2位控制一个外设，0b11 = 使能时钟
    // 设置为0xFFFFFFFF = 使能所有外设时钟
    CCM->CCGR0 = 0xFFFFFFFF;
    CCM->CCGR1 = 0xFFFFFFFF;
    CCM->CCGR2 = 0xFFFFFFFF;
    CCM->CCGR3 = 0xFFFFFFFF;
    CCM->CCGR4 = 0xFFFFFFFF;
    CCM->CCGR5 = 0xFFFFFFFF;
    CCM->CCGR6 = 0xFFFFFFFF;
}
```

> [!warning] 实际产品注意
> 实际产品中应该**只使能需要的时钟**以省电。本实验为简化操作，直接使能所有时钟。

### 3.4 延时驱动模块 — bsp_delay

**bsp_delay.h：**

```c
#ifndef __BSP_DELAY_H
#define __BSP_DELAY_H

#include "imx6ul.h"

// 函数声明
void delay(volatile unsigned int n);  // 延时n毫秒

#endif
```

**bsp_delay.c：**

```c
#include "bsp_delay.h"

/*
 * @description : 短时间延时函数
 * @param - n   : 要延时循环次数（空操作循环次数）
 * @return      : 无
 */
void delay_short(volatile unsigned int n)
{
    while(n--){}  // 空循环，消耗CPU时间
}

/*
 * @description : 延时函数，在396MHz主频下延时时间大约为1ms
 * @param - n   : 要延时的ms数
 * @return      : 无
 */
void delay(volatile unsigned int n)
{
    while(n--)
    {
        delay_short(0x7ff);  // 0x7ff = 2047次循环 ≈ 1ms
    }
}
```

> [!note] 延时原理
> - `delay_short()` 通过空循环消耗CPU时间
> - `delay()` 调用 `delay_short()` 多次，实现毫秒级延时
> - 实际延时时间与CPU主频相关，396MHz下 `0x7ff` 次循环约1ms

### 3.5 主程序 — main.c

```c
#include "bsp_clk.h"      // 时钟驱动
#include "bsp_delay.h"    // 延时驱动
#include "bsp_led.h"      // LED驱动

/*
 * @description : main函数
 * @param       : 无
 * @return      : 无
 */
int main(void)
{
    clk_enable();           // 使能所有的时钟
    led_init();             // 初始化LED

    while(1)
    {
        led_switch(LED0, ON);   // 打开LED0
        delay(500);             // 延时500ms

        led_switch(LED0, OFF);  // 关闭LED0
        delay(500);             // 延时500ms
    }

    return 0;
}
```

> [!tip] main.c的变化
> 对比之前的工程，main.c变得**非常简洁**：
> - 只包含驱动头文件
> - 只调用驱动函数
> - 专注于业务逻辑，不关心底层实现

---

## 四、通用Makefile编写

### 4.1 设计思路

本章的Makefile是一个**通用Makefile**，以后所有裸机例程都可以复用。核心思想：

```
修改变量 → 自动编译所有源文件 → 生成bin文件
```

### 4.2 完整Makefile代码

```makefile
# ============================================================
# 通用Makefile配置
# ============================================================

# 交叉编译器前缀（修改此处可切换编译器）
CROSS_COMPILE ?= arm-linux-gnueabihf-

# 目标文件名（修改此处可更改输出文件名）
TARGET ?= bsp

# ============================================================
# 编译工具定义
# ============================================================
CC      := $(CROSS_COMPILE)gcc
LD      := $(CROSS_COMPILE)ld
OBJCOPY := $(CROSS_COMPILE)objcopy
OBJDUMP := $(CROSS_COMPILE)objdump

# ============================================================
# 目录定义（根据实际工程修改）
# ============================================================

# 头文件目录（所有包含.h文件的目录）
INCDIRS := imx6ul \
           bsp/clk \
           bsp/led \
           bsp/delay

# 源文件目录（所有包含.c或.S文件的目录）
SRCDIRS := project \
           bsp/clk \
           bsp/led \
           bsp/delay

# ============================================================
# 自动生成编译参数
# ============================================================

# 给每个头文件目录添加 -I 前缀
INCLUDE := $(patsubst %, -I %, $(INCDIRS))

# 查找所有.S和.c文件（包含路径）
SFILES := $(foreach dir, $(SRCDIRS), $(wildcard $(dir)/*.S))
CFILES := $(foreach dir, $(SRCDIRS), $(wildcard $(dir)/*.c))

# 去掉路径，只保留文件名
SFILENDIR := $(notdir $(SFILES))
CFILENDIR := $(notdir $(CFILES))

# 生成.o文件路径（统一放到obj目录）
SOBJS := $(patsubst %, obj/%, $(SFILENDIR:.S=.o))
COBJS := $(patsubst %, obj/%, $(CFILENDIR:.c=.o))
OBJS  := $(SOBJS) $(COBJS)

# 设置VPATH，让make在指定目录中查找源文件
VPATH := $(SRCDIRS)

# ============================================================
# 编译规则
# ============================================================

.PHONY: clean

# 链接生成elf → 转换为bin → 反汇编
$(TARGET).bin : $(OBJS)
	$(LD) -Timx6ul.lds -o $(TARGET).elf $^
	$(OBJCOPY) -O binary -S $(TARGET).elf $@
	$(OBJDUMP) -D -m arm $(TARGET).elf > $(TARGET).dis

# 编译.S文件
$(SOBJS) : obj/%.o : %.S
	$(CC) -Wall -nostdlib -c -O2 $(INCLUDE) -o $@ $<

# 编译.c文件
$(COBJS) : obj/%.o : %.c
	$(CC) -Wall -nostdlib -c -O2 $(INCLUDE) -o $@ $<

# 清理编译产物
clean:
	rm -rf $(TARGET).elf $(TARGET).dis $(TARGET).bin $(COBJS) $(SOBJS)
```

### 4.3 Makefile变量详解

| 变量 | 作用 | 示例值 |
|------|------|--------|
| `CROSS_COMPILE` | 交叉编译器前缀 | `arm-linux-gnueabihf-` |
| `TARGET` | 目标文件名 | `bsp` |
| `INCDIRS` | 头文件目录 | `imx6ul bsp/clk bsp/led bsp/delay` |
| `SRCDIRS` | 源文件目录 | `project bsp/clk bsp/led bsp/delay` |
| `INCLUDE` | 编译器 -I 参数 | `-I imx6ul -I bsp/clk ...` |
| `SFILES` | 所有.S文件 | `project/start.S` |
| `CFILES` | 所有.c文件 | `project/main.c bsp/clk/bsp_clk.c ...` |
| `OBJS` | 所有.o文件 | `obj/start.o obj/main.o ...` |
| `VPATH` | 搜索路径 | `project bsp/clk bsp/led bsp/delay` |

### 4.4 Makefile工作流程

```
源文件 (start.S, main.c, bsp_clk.c, ...)
         │
         ▼
    ┌─────────────┐
    │  gcc -c     │  编译每个源文件
    │  生成.o文件  │
    └─────────────┘
         │
         ▼
    ┌─────────────┐
    │  ld         │  链接所有.o文件
    │  生成.elf   │
    └─────────────┘
         │
         ▼
    ┌─────────────┐
    │  objcopy    │  转换为二进制
    │  生成.bin   │
    └─────────────┘
```

---

## 五、链接脚本

```ld
SECTIONS{
    . = 0X87800000;         /* 链接起始地址（DDR中的位置） */

    .text :                 /* 代码段 */
    {
        obj/start.o         /* 启动文件放在最前面 */
        *(.text)            /* 其他代码段 */
    }

    .rodata ALIGN(4) : {*(.rodata*)}    /* 只读数据段，4字节对齐 */
    .data ALIGN(4) : {*(.data)}         /* 已初始化数据段 */
    __bss_start = .;                    /* BSS段起始地址 */
    .bss ALIGN(4) : {*(.bss) *(COMMON)} /* BSS段 */
    __bss_end = .;                      /* BSS段结束地址 */
}
```

> [!warning] 注意路径
> 链接脚本中 `obj/start.o` 的路径要与实际编译输出路径一致。

---

## 六、编译与验证

### 6.1 编译命令

```bash
# 编译
make

# 清理
make clean
```

### 6.2 烧写命令

```bash
# 给予imxdownload可执行权限（仅需一次）
chmod 777 imxdownload

# 烧写到SD卡
./imxdownload bsp.bin /dev/sdd
```

> [!warning] 烧写注意
> - 不能烧写到 `/dev/sda` 或 `sda1`，那是系统磁盘！
> - 烧写速度应为几百KB/s，如果达到几十MB/s说明烧写失败

### 6.3 实验现象

LED0以500ms的时间间隔亮灭，现象与上一章相同。

---

## 七、如何添加新的驱动模块？

### 7.1 添加步骤

假设要添加 **蜂鸣器驱动**：

1. **创建目录**：`bsp/beep/`
2. **创建文件**：`bsp_beep.h` 和 `bsp_beep.c`
3. **修改Makefile**：
   ```makefile
   # 添加头文件目录
   INCDIRS := imx6ul \
              bsp/clk \
              bsp/led \
              bsp/delay \
              bsp/beep    # ← 新增

   # 添加源文件目录
   SRCDIRS := project \
              bsp/clk \
              bsp/led \
              bsp/delay \
              bsp/beep    # ← 新增
   ```
4. **在main.c中使用**：
   ```c
   #include "bsp_beep.h"  // 包含头文件
   // 调用驱动函数
   ```

### 7.2 Makefile修改模板

| 修改位置 | 变量 | 添加内容 |
|---------|------|----------|
| 头文件目录 | `INCDIRS` | `bsp/新模块名 \` |
| 源文件目录 | `SRCDIRS` | `bsp/新模块名 \` |

> [!tip] 通用Makefile的优势
> - 只需修改两个变量，无需修改编译规则
> - 自动查找目录下的所有 `.c` 和 `.S` 文件
> - 编译产物统一放到 `obj/` 目录，便于清理

---

## 八、工程管理对比

### 8.1 改进前后对比

| 方面 | 改进前 | 改进后 |
|------|--------|--------|
| 文件组织 | 所有文件在同一目录 | 按功能分目录 |
| main.c | 包含所有代码 | 只包含业务逻辑 |
| 驱动复用 | 复制粘贴 | 直接拷贝bsp目录 |
| Makefile | 每次手动修改 | 通用Makefile，改两行即可 |
| 编译产物 | 散落各处 | 统一在obj目录 |

### 8.2 代码量对比

| 文件 | 改进前 | 改进后 |
|------|--------|--------|
| main.c | ~100行 | ~30行 |
| 驱动代码 | 写在main.c中 | 独立的bsp_xxx.c文件 |
| 头文件 | 写在main.h中 | 独立的bsp_xxx.h文件 |

---

## 九、常见问题

### 9.1 编译错误：找不到头文件

**原因**：Makefile中的 `INCDIRS` 没有包含所有头文件目录

**解决**：检查所有 `.h` 文件所在的目录，添加到 `INCDIRS` 中

### 9.2 链接错误：undefined reference

**原因**：Makefile中的 `SRCDIRS` 没有包含所有源文件目录

**解决**：检查所有 `.c` 和 `.S` 文件所在的目录，添加到 `SRCDIRS` 中

### 9.3 程序运行异常

**原因**：链接脚本中 `start.o` 的路径不正确

**解决**：确保链接脚本中的路径与实际编译输出路径一致

---

## 十、本章小结

### 重点回顾

1. **工程管理的必要性**：文件多了必须分类管理
2. **BSP架构思想**：硬件驱动与应用逻辑分离
3. **通用Makefile**：通过修改变量适配不同工程
4. **模块化添加**：新驱动只需创建目录、修改两个变量

### 知识图谱

```
工程管理
├── 目录结构设计
│   ├── bsp/        ← 驱动层
│   ├── imx6ul/     ← 芯片SDK
│   ├── project/    ← 应用层
│   └── obj/        ← 编译输出
├── 通用Makefile
│   ├── INCDIRS     ← 头文件目录
│   ├── SRCDIRS     ← 源文件目录
│   └── VPATH       ← 搜索路径
└── 链接脚本
    └── 指定内存布局
```

---

## 相关笔记

- [[08_2 Makefile与工具链笔记]] — Makefile基础知识
- [[07C语言下LED]] — C语言LED驱动实现
- [[08_3 模仿stm32的驱动开发]] — 寄存器封装方法
- [[09使用官方的库进行闪灯实验]] — NXP官方SDK使用

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第13章
- NXP官方SDK文档
