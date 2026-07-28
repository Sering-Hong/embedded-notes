---
tags:
  - Linux
  - ARM
  - 裸机开发
  - 中断
  - GPIO
  - GIC
  - Cortex-A7
status: 已完成
---

# GPIO中断实验

## 实验目标

学习Cortex-A7的**中断系统**，通过按键中断控制蜂鸣器开关。掌握GIC中断控制器配置、中断向量表、中断服务函数编写等核心技术。

> [!tip] 前置知识
> 本篇基于 [[16_主频和时钟配置实验]] 的内容，假设你已经掌握：
> - GPIO输入输出配置
> - 按键消抖原理
> - BSP工程管理方法
> - ARM处理器模式（SVC、IRQ等）

---

## 一、中断系统概述

### 1.1 为什么需要中断？

| 方式 | 原理 | 缺点 |
|------|------|------|
| **轮询** | 不断检查IO状态 | 浪费CPU资源 |
| **中断** | 事件触发自动响应 | 配置复杂但高效 |

> [!note] 中断的优势
> 中断可以让CPU在没有事件时休眠，有事件时立即响应，大大提高了系统效率。

### 1.2 STM32 vs Cortex-A7 中断对比

| 特性 | STM32 (Cortex-M) | I.MX6U (Cortex-A7) |
|------|------------------|-------------------|
| 中断控制器 | NVIC | **GIC** |
| 中断向量表 | 列举所有中断 | 只有7个异常 |
| 外设中断 | 独立向量 | 共享IRQ中断 |
| 优先级 | 抢占+子优先级 | 抢占+子优先级 |

---

## 二、Cortex-A7中断向量表

### 2.1 8个异常中断

| 向量地址 | 中断类型 | 中断模式 | 说明 |
|----------|----------|----------|------|
| 0x00 | 复位中断 (Reset) | SVC模式 | CPU复位入口 |
| 0x04 | 未定义指令中断 | Undef模式 | 指令无法识别 |
| 0x08 | 软中断 (SWI) | SVC模式 | Linux系统调用 |
| 0x0C | 指令预取中止 | 中止模式 | 预取指令出错 |
| 0x10 | 数据访问中止 | 中止模式 | 数据访问出错 |
| 0x14 | 未使用 | - | 保留 |
| 0x18 | **IRQ中断** | IRQ模式 | **外部中断** |
| 0x1C | FIQ中断 | FIQ模式 | 快速中断 |

> [!warning] 关键区别
> Cortex-A7的中断向量表**只有7个**，不像STM32那样列举所有外设中断。所有外设中断都通过IRQ中断处理！

### 2.2 中断向量表代码

```asm
.global _start

_start:
    ldr pc, =Reset_Handler       @ 复位中断
    ldr pc, =Undefined_Handler   @ 未定义指令中断
    ldr pc, =SVC_Handler         @ SVC中断
    ldr pc, =PrefAbort_Handler   @ 预取终止中断
    ldr pc, =DataAbort_Handler   @ 数据终止中断
    ldr pc, =NotUsed_Handler     @ 未使用中断
    ldr pc, =IRQ_Handler         @ IRQ中断（重点！）
    ldr pc, =FIQ_Handler         @ FIQ中断
```

### 2.3 IRQ中断处理流程

```
外设中断（GPIO、UART、Timer等）
         │
         ▼
    ┌─────────┐
    │   GIC   │  中断控制器
    └────┬────┘
         │
         ▼
    ┌─────────┐
    │ IRQ中断  │  向量表0x18
    └────┬────┘
         │
         ▼
    ┌─────────────────┐
    │ IRQ_Handler     │  汇编中断入口
    │  ├ 保存现场      │
    │  ├ 读取中断号    │
    │  ├ 调用C函数     │
    │  └ 恢复现场      │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │ system_irqhandler│  C语言中断分发
    │  ├ 查中断表      │
    │  └ 执行处理函数  │
    └─────────────────┘
```

---

## 三、GIC中断控制器

### 3.1 GIC架构

GIC (Generic Interrupt Controller) 分为两部分：

```
┌─────────────────────────────────────────────────────────┐
│                      GIC控制器                          │
├─────────────────────┬───────────────────────────────────┤
│   Distributor       │        CPU Interface              │
│   (分发器端)         │        (CPU接口端)                │
├─────────────────────┼───────────────────────────────────┤
│ • 全局中断使能       │ • 使能/关闭发送到CPU的中断        │
│ • 每个中断使能/关闭  │ • 应答中断                        │
│ • 设置优先级         │ • 通知中断处理完成                 │
│ • 设置目标处理器     │ • 设置优先级掩码                   │
│ • 设置触发模式       │ • 选择最高优先级中断               │
└─────────────────────┴───────────────────────────────────┘
```

### 3.2 中断类型

| 类型 | 全称 | 说明 | ID范围 |
|------|------|------|--------|
| **SGI** | Software-generated Interrupt | 软件触发，多核通信 | ID0~ID15 |
| **PPI** | Private Peripheral Interrupt | 私有中断，特定CPU | ID16~ID31 |
| **SPI** | Shared Peripheral Interrupt | 共享中断，所有CPU | ID32~ID1019 |

### 3.3 I.MX6U中断ID

I.MX6U使用160个中断源：

```c
// GPIO中断ID（重要！）
GPIO1_Combined_0_15_IRQn = 66,   // GPIO1 IO0~15
GPIO1_Combined_16_31_IRQn = 67,  // GPIO1 IO16~31 ← 本实验用这个
```

> [!warning] GPIO中断共享
> GPIO1_IO16~IO31这16个IO共用**ID67**，需要在中断服务函数中判断具体是哪个IO。

---

## 四、CP15协处理器

### 4.1 常用寄存器

| 寄存器 | 用途 | 访问指令 |
|--------|------|----------|
| c1 | 系统控制 (SCTLR) | `MRC p15, 0, r0, c1, c0, 0` |
| c12 | 向量表基地址 (VBAR) | `MCR p15, 0, r0, c12, c0, 0` |
| c15 | GIC基地址 (CBAR) | `MRC p15, 4, r0, c15, c0, 0` |

---

## 五、代码实现

### 5.1 启动文件 start.S

```asm
.global _start

_start:
    @ ========== 中断向量表 ==========
    ldr pc, =Reset_Handler       @ 复位中断
    ldr pc, =Undefined_Handler   @ 未定义指令中断
    ldr pc, =SVC_Handler         @ SVC中断
    ldr pc, =PrefAbort_Handler   @ 预取终止中断
    ldr pc, =DataAbort_Handler   @ 数据终止中断
    ldr pc, =NotUsed_Handler     @ 未使用中断
    ldr pc, =IRQ_Handler         @ IRQ中断
    ldr pc, =FIQ_Handler         @ FIQ中断

@ ========== 复位中断处理 ==========
Reset_Handler:
    cpsid i                      @ 关闭IRQ中断

    @ 关闭I/D Cache和MMU
    mrc p15, 0, r0, c1, c0, 0   @ 读取SCTLR
    bic r0, r0, #(0x1 << 12)    @ 关闭I Cache
    bic r0, r0, #(0x1 << 2)     @ 关闭D Cache
    bic r0, r0, #0x1            @ 关闭MMU
    mcr p15, 0, r0, c1, c0, 0   @ 写回SCTLR

    @ 设置各模式栈指针
    @ IRQ模式栈
    mrs r0, cpsr
    bic r0, r0, #0x1f
    orr r0, r0, #0x12           @ IRQ模式
    msr cpsr, r0
    ldr sp, =0x80600000         @ IRQ栈顶，2MB

    @ SVC模式栈
    mrs r0, cpsr
    bic r0, r0, #0x1f
    orr r0, r0, #0x13           @ SVC模式
    msr cpsr, r0
    ldr sp, =0x80200000         @ SVC栈顶，2MB

    cpsie i                      @ 打开IRQ中断
    b main                       @ 跳转到C语言main

@ ========== IRQ中断处理函数（重点！） ==========
IRQ_Handler:
    push {lr}                    @ 保存返回地址
    push {r0-r3, r12}           @ 保存寄存器
    mrs r0, spsr                @ 保存SPSR
    push {r0}

    mrc p15, 4, r1, c15, c0, 0  @ 获取GIC基地址
    add r1, r1, #0x2000         @ CPU接口端基地址
    ldr r0, [r1, #0xc]          @ 读取GICC_IAR获取中断号

    push {r0, r1}
    cps #0x13                   @ 切换到SVC模式
    push {lr}
    ldr r2, =system_irqhandler  @ 调用C语言中断处理
    blx r2                      @ r0=中断号
    pop {lr}
    cps #0x12                   @ 切回IRQ模式

    pop {r0, r1}
    str r0, [r1, #0x10]         @ 写GICC_EOIR
    pop {r0}
    msr spsr_cxsf, r0           @ 恢复SPSR
    pop {r0-r3, r12}
    pop {lr}
    subs pc, lr, #4             @ 返回（lr-4）
```

### 5.2 通用中断驱动 bsp_int

```c
// 中断处理函数类型
typedef void (*system_irq_handler_t)(unsigned int giccIar, void *param);

// 中断处理结构体
typedef struct _sys_irq_handle {
    system_irq_handler_t irqHandler;
    void *userParam;
} sys_irq_handle_t;

// 中断服务函数表（160个中断源）
static sys_irq_handle_t irqTable[NUMBER_OF_INT_VECTORS];

// 中断初始化
void int_init(void) {
    GIC_Init();                      // 初始化GIC
    system_irqtable_init();          // 初始化中断表
    __set_VBAR((uint32_t)0x87800000); // 设置中断向量表偏移
}

// 注册中断处理函数
void system_register_irqhandler(IRQn_Type irq,
                                 system_irq_handler_t handler,
                                 void *userParam) {
    irqTable[irq].irqHandler = handler;
    irqTable[irq].userParam = userParam;
}

// C语言中断分发函数
void system_irqhandler(unsigned int giccIar) {
    uint32_t intNum = giccIar & 0x3FFUL;

    if((intNum == 1020) || (intNum >= NUMBER_OF_INT_VECTORS))
        return;

    irqTable[intNum].irqHandler(intNum, irqTable[intNum].userParam);
}
```

### 5.3 GPIO中断配置

```c
// 中断触发类型
typedef enum _gpio_interrupt_mode {
    kGPIO_NoIntmode = 0,
    kGPIO_IntLowLevel = 1,
    kGPIO_IntHighLevel = 2,
    kGPIO_IntRisingEdge = 3,
    kGPIO_IntFallingEdge = 4,
    kGPIO_IntRisingOrFallingEdge = 5,
} gpio_interrupt_mode_t;

// 使能GPIO中断
void gpio_enableint(GPIO_Type* base, unsigned int pin) {
    base->IMR |= (1 << pin);
}

// 清除中断标志位（写1清除）
void gpio_clearintflags(GPIO_Type* base, unsigned int pin) {
    base->ISR |= (1 << pin);
}
```

### 5.4 按键中断驱动 bsp_exit

```c
void exit_init(void) {
    gpio_pin_config_t key_config;

    // 1、设置IO复用
    IOMUXC_SetPinMux(IOMUXC_UART1_CTS_B_GPIO1_IO18, 0);
    IOMUXC_SetPinConfig(IOMUXC_UART1_CTS_B_GPIO1_IO18, 0xF080);

    // 2、初始化GPIO为中断模式
    key_config.direction = kGPIO_DigitalInput;
    key_config.interruptMode = kGPIO_IntFallingEdge;  // 下降沿触发
    gpio_init(GPIO1, 18, &key_config);

    // 3、使能GIC中断
    GIC_EnableIRQ(GPIO1_Combined_16_31_IRQn);  // ID67

    // 4、注册中断服务函数
    system_register_irqhandler(GPIO1_Combined_16_31_IRQn,
                                (system_irq_handler_t)gpio1_io18_irqhandler,
                                NULL);

    // 5、使能GPIO中断
    gpio_enableint(GPIO1, 18);
}

// 中断处理函数
void gpio1_io18_irqhandler(void) {
    static unsigned char state = 0;

    delay(10);  // 消抖
    if(gpio_pinread(GPIO1, 18) == 0) {
        state = !state;
        beep_switch(state);
    }

    gpio_clearintflags(GPIO1, 18);  // 清除中断标志
}
```

---

## 六、内存布局

```
DDR内存布局 (0x80000000 ~ 0x9FFFFFFF)
┌─────────────────────┐ 0x87800000
│   代码区 (.text)     │ ← 中断向量表在此
├─────────────────────┤
│   数据区 (.data)     │
├─────────────────────┤ 0x80600000
│   IRQ栈 (2MB)       │
├─────────────────────┤ 0x80200000
│   SVC栈 (2MB)       │
├─────────────────────┤ 0x80000000
```

---

## 七、中断处理流程总结

```
按键按下 (下降沿)
    │
    ▼
GPIO1_IO18中断 → GIC (ID67) → IRQ中断
    │
    ▼
IRQ_Handler (汇编)
    ├ 保存现场
    ├ 读取GICC_IAR获取中断号
    ├ 调用system_irqhandler
    └ 恢复现场，返回
    │
    ▼
gpio1_io18_irqhandler (C语言)
    ├ 消抖
    ├ 切换蜂鸣器
    └ 清除中断标志
```

---

## 相关笔记

- [[15_按键输入实验]] — GPIO轮询方式
- [[16_主频和时钟配置实验]] — 时钟系统
- [[18_EPIT定时器实验]] — 定时器中断

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第17章
- 《ARM GIC控制器V2.0.pdf》
