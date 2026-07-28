---
tags:
  - Linux
  - ARM
  - 系统移植
  - U-Boot
  - 启动流程
status: 已完成
---

# U-Boot启动流程详解

## 实验目标

分析U-Boot的**启动流程**，了解从上电到启动Linux内核的完整过程。

> [!tip] 前置知识
> 本篇基于 [[31_U-Boot顶层Makefile详解]] 的内容，假设你已经掌握：
> - U-Boot编译流程
> - ARM汇编基础

---

## 一、链接脚本分析

### 1.1 链接脚本位置

```
arch/arm/cpu/armv7/u-boot.lds  ← 源码中的模板
u-boot.lds                      ← 编译后生成
```

### 1.2 关键内容

```ld
OUTPUT_FORMAT("elf32-littlearm")
OUTPUT_ARCH(arm)
ENTRY(_start)           ← 入口点

SECTIONS
{
    . = 0x00000000;
    .text :
    {
        *(.__image_copy_start)
        *(.vectors)
        arch/arm/cpu/armv7/start.o (.text*)  ← start.S最先执行
        *(.text*)
    }
    ...
}
```

> [!note] 关键点
> - 入口点：`_start`
> - 第一个执行的文件：`arch/arm/cpu/armv7/start.o`
> - 向量表在`.vectors`段

---

## 二、启动流程概述

### 2.1 启动流程图

```
上电/复位
    │
    ▼
┌─────────────────────────────────────┐
│ _start (arch/arm/lib/vectors.S)     │
│  └── 中断向量表                      │
│  └── reset (arch/arm/cpu/armv7/start.S) │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ reset函数                           │
│  ├── 设置CPU为SVC模式               │
│  ├── 关闭中断                       │
│  ├── 关闭MMU和Cache                 │
│  └── 跳转到lowlevel_init           │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ lowlevel_init                       │
│  ├── 初始化时钟                     │
│  ├── 初始化串口                     │
│  └── 初始化其他硬件                 │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ _main (arch/arm/lib/crt0.S)        │
│  ├── 设置栈指针                     │
│  ├── 调用board_init_f              │
│  └── 重定位代码到DDR               │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ board_init_f (common/board_f.c)    │
│  ├── 初始化串口、定时器等           │
│  ├── 计算DDR地址                    │
│  └── 准备重定位                     │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ relocate_code                       │
│  └── 将U-Boot从Flash拷贝到DDR       │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ board_init_r (common/board_r.c)    │
│  ├── 初始化所有外设                 │
│  ├── 初始化网络、USB等              │
│  └── 进入主循环                     │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ main_loop                           │
│  ├── 倒计时                         │
│  ├── 检测按键                       │
│  └── 启动Linux或进入命令行          │
└─────────────────────────────────────┘
```

---

## 三、关键函数分析

### 3.1 reset函数

**位置：** `arch/arm/cpu/armv7/start.S`

```asm
reset:
    /* 设置CPU为SVC模式 */
    mrs r0, cpsr
    bic r0, r0, #0x1f
    orr r0, r0, #0x13
    msr cpsr, r0

    /* 关闭中断 */
    cpsid i

    /* 关闭MMU和Cache */
    mrc p15, 0, r0, c1, c0, 0
    bic r0, r0, #0x00002000  @ 关闭V位
    bic r0, r0, #0x00000007  @ 关闭C、M位
    mcr p15, 0, r0, c1, c0, 0

    /* 跳转到lowlevel_init */
    b lowlevel_init
```

### 3.2 lowlevel_init

**位置：** `arch/arm/cpu/armv7/lowlevel_init.S`

功能：
1. 设置栈指针
2. 调用`s_init`进行系统初始化
3. 返回

### 3.3 board_init_f

**位置：** `common/board_f.c`

功能：
1. 初始化串口
2. 初始化定时器
3. 初始化DDR
4. 计算重定位地址
5. 准备重定位

### 3.4 board_init_r

**位置：** `common/board_r.c`

功能：
1. 初始化Flash/EMMC
2. 初始化网络
3. 初始化USB
4. 初始化环境变量
5. 进入主循环

---

## 四、启动阶段详解

### 4.1 第一阶段：汇编初始化

```
_start
  │
  ▼
中断向量表
  │
  ▼
reset
  │
  ├── 1. 设置SVC模式
  ├── 2. 关闭中断
  ├── 3. 关闭MMU/Cache
  │
  ▼
lowlevel_init
  │
  ├── 1. 设置栈
  ├── 2. 初始化时钟
  ├── 3. 初始化串口
  │
  └── 返回
```

### 4.2 第二阶段：C语言初始化

```
_main (crt0.S)
  │
  ├── 1. 设置C语言栈
  ├── 2. 调用board_init_f
  │
  ▼
board_init_f
  │
  ├── 1. 初始化串口
  ├── 2. 初始化定时器
  ├── 3. 初始化DDR
  ├── 4. 计算重定位地址
  │
  ▼
relocate_code
  │
  ├── 将U-Boot从Flash拷贝到DDR
  │
  ▼
board_init_r
  │
  ├── 1. 初始化所有外设
  ├── 2. 初始化环境变量
  ├── 3. 初始化网络/USB
  │
  └── 进入main_loop
```

### 4.3 第三阶段：主循环

```
main_loop
  │
  ├── 1. 读取bootdelay
  ├── 2. 倒计时
  │
  ├── 按键按下 → 进入命令行
  │
  └── 超时 → 执行bootcmd启动Linux
```

---

## 五、重要数据结构

### 5.1 gd_t（全局数据）

```c
typedef struct global_data {
    bd_t *bd;           // 板子信息
    unsigned long flags;
    unsigned long baudrate;  // 波特率
    unsigned long cpu_clk;   // CPU时钟
    unsigned long bus_clk;   // 总线时钟
    unsigned long ram_size;  // 内存大小
    unsigned long reloc_off; // 重定位偏移
    ...
} gd_t;
```

### 5.2 bd_t（板子信息）

```c
typedef struct bd_info {
    unsigned long bi_memstart;    // 内存起始地址
    unsigned long bi_memsize;     // 内存大小
    unsigned long bi_flashstart;  // Flash起始地址
    unsigned long bi_flashsize;   // Flash大小
    unsigned long bi_sramstart;   // SRAM起始地址
    unsigned long bi_sramsize;    // SRAM大小
    ...
} bd_t;
```

---

## 六、代码重定位

### 6.1 为什么需要重定位？

```
Flash中的U-Boot：
┌─────────────┐ 0x87800000
│ U-Boot代码  │
└─────────────┘

重定位后（DDR中）：
┌─────────────┐ 0x8FF00000
│ U-Boot代码  │ ← 重定位到这里
└─────────────┘
```

> [!note] 重定位目的
> - Flash读取速度慢，DDR快
> - 释放Flash空间给其他用途
> - 统一链接地址

### 6.2 重定位过程

1. 计算U-Boot大小
2. 计算目标地址（DDR末尾）
3. 拷贝代码到DDR
4. 修改链接地址
5. 跳转到DDR执行

---

## 七、启动流程源码位置

| 阶段 | 文件 | 函数 |
|------|------|------|
| 入口 | `arch/arm/lib/vectors.S` | `_start` |
| 复位 | `arch/arm/cpu/armv7/start.S` | `reset` |
| 底层初始化 | `arch/arm/cpu/armv7/lowlevel_init.S` | `lowlevel_init` |
| C入口 | `arch/arm/lib/crt0.S` | `_main` |
| 板级初始化f | `common/board_f.c` | `board_init_f` |
| 重定位 | `arch/arm/lib/relocate.S` | `relocate_code` |
| 板级初始化r | `common/board_r.c` | `board_init_r` |
| 主循环 | `common/main.c` | `main_loop` |

---

## 八、启动参数传递

### 8.1 bootcmd

```bash
# 自动启动命令
setenv bootcmd 'fatload mmc 1:1 80800000 zImage; bootz 80800000'
saveenv
```

### 8.2 bootargs

```bash
# Linux内核启动参数
setenv bootargs 'console=ttymxc0,115200 root=/dev/mmcblk1p2 rootwait rw'
saveenv
```

---

## 九、Makefile修改

本章为源码分析，无需修改Makefile。

---

## 十、常见问题

### 9.1 启动卡在某处

**调试方法：**
1. 添加串口打印
2. 使用JTAG调试
3. 检查时钟配置

### 9.2 DDR初始化失败

**检查项：**
1. DDR时序参数
2. DDR电压配置
3. DDR型号匹配

---

## 相关笔记

- [[31_U-Boot顶层Makefile详解]] — Makefile分析
- [[33_U-Boot移植]] — U-Boot移植

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第32章
- U-Boot源码
