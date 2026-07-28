---
tags: [FreeRTOS, 视频笔记, ARM]
status: active
---

# ARM架构简明教程

## 一、ARM 架构概述

### 1.1 RISC 架构

> [!info] RISC 定义
> ARM 芯片属于精简指令集计算机（RISC：Reduced Instruction Set Computing），指令简单高效。

![image-20230822131637146](../../Assets/09_arm.png)

### 1.2 RISC 特点

| 特点 | 说明 |
| :--- | :--- |
| 内存访问 | 只有读（Load）、写（Store）指令 |
| 数据运算 | 在 CPU 内部寄存器中完成 |
| 指令复杂度 | 简单，易于设计和流水线优化 |
| 功耗 | 较低，适合嵌入式设备 |

### 1.3 RISC 执行示例

对于乘法运算 `a = a * b`，在 RISC 中需要4条汇编指令：

| 步骤 | 操作 | 指令类型 |
| :--- | :--- | :--- |
| 1 | 读取变量 a 的值 | Load |
| 2 | 读取变量 b 的值 | Load |
| 3 | 计算 a * b | ALU 运算 |
| 4 | 将结果写回 a | Store |

---

## 二、CPU 内部寄存器

### 2.1 问题引入

> [!question] 思考
> 在 CPU 内部，用什么来保存 a、b、a*b 这些临时数据？

### 2.2 通用寄存器

![image-20230822131813848](../../Assets/10_cpu.png)

无论是 Cortex-M3/M4 还是 Cortex-A7，CPU 内部都有 R0、R1、……、R15 寄存器，它们可以用来"暂存"数据。

![image-20230822131905257](../../Assets/11_regs.png)

### 2.3 特殊寄存器

| 寄存器 | 别名 | 全称 | 功能 |
| :--- | :--- | :--- | :--- |
| R0-R12 | - | - | 通用寄存器，用于数据暂存 |
| R13 | SP | Stack Pointer | 栈指针，指向当前栈顶 |
| R14 | LR | Link Register | 链接寄存器，保存函数返回地址 |
| R15 | PC | Program Counter | 程序计数器，指向当前指令地址 |

> [!tip] 关键理解
> - **SP（R13）**：每个任务/函数有自己的栈空间，SP 指向栈顶
> - **LR（R14）**：调用子函数时，返回地址保存在这里
> - **PC（R15）**：写入新值可实现跳转

---

## 三、ARM 汇编指令

### 3.1 指令分类

| 指令类型 | 指令 | 功能 | 示例 |
| :--- | :--- | :--- | :--- |
| 读内存 | LDR | Load，从内存读取数据 | `LDR R0, [R1, #4]` |
| 写内存 | STR | Store，向内存写入数据 | `STR R0, [R1, #4]` |
| 加法 | ADD | 加法运算 | `ADD R0, R1, R2` |
| 减法 | SUB | 减法运算 | `SUB R0, R1, R2` |
| 比较 | CMP | 比较两个值 | `CMP R0, R1` |
| 跳转 | B | 直接跳转 | `B main` |
| 调用跳转 | BL | 跳转并保存返回地址 | `BL function` |

### 3.2 指令详解

**读内存：Load**

```shell
# 示例
LDR  R0, [R1, #4]  ; 读地址"R1+4", 得到的4字节数据存入R0
```

**写内存：Store**

```shell
# 示例
STR  R0, [R1, #4]  ; 把R0的4字节数据写入地址"R1+4"
```

**加减运算**

```shell
ADD R0, R1, R2  ; R0 = R1 + R2
ADD R0, R0, #1  ; R0 = R0 + 1
SUB R0, R1, R2  ; R0 = R1 - R2
SUB R0, R0, #1  ; R0 = R0 - 1
```

**比较**

```shell
CMP R0, R1  ; 结果保存在PSR(程序状态寄存器)
```

**跳转**

```shell
B  main      ; Branch, 直接跳转
BL main      ; Branch and Link, 先把返回地址保存在LR寄存器里再跳转
```

### 3.3 BL 指令图解

```mermaid
graph LR
    A[当前指令地址] -->|BL main| B[保存下一条指令地址到LR]
    B --> C[跳转到main函数]
    C --> D[执行main函数]
    D --> E[通过LR返回]
```

> [!note] BL vs B
> - **B**：单纯跳转，不保存返回地址（用于循环等场景）
> - **BL**：跳转并保存返回地址到 LR（用于函数调用）

---

## 四、C 函数的反汇编

### 4.1 示例 C 函数

```c
int add(volatile int a, volatile int b)
{
    volatile int sum;
    sum = a + b;
    return sum;
}
```

### 4.2 Keil 生成反汇编

![image-20230822132428937](../../Assets/12_keil_dis.png)

命令行方式生成反汇编：

```shell
fromelf --text -a -c --output=xxx.dis xxx.axf
```

### 4.3 反汇编代码分析

```shell
    i.add
    add
        0x08002f34:    b503        ..      PUSH     {r0,r1,lr}
        0x08002f36:    b081        ..      SUB      sp,sp,#4
        0x08002f38:    e9dd0101    ....    LDRD     r0,r1,[sp,#4]
        0x08002f3c:    4408        .D      ADD      r0,r0,r1
        0x08002f3e:    9000        ..      STR      r0,[sp,#0]
        0x08002f40:    bd0e        ..      POP      {r1-r3,pc}
```

### 4.4 逐行解析

| 地址 | 指令 | 说明 |
| :--- | :--- | :--- |
| 0x08002f34 | PUSH {r0,r1,lr} | 保存参数和返回地址到栈 |
| 0x08002f36 | SUB sp,sp,#4 | 在栈上分配4字节局部变量空间 |
| 0x08002f38 | LDRD r0,r1,[sp,#4] | 从栈加载参数 a 和 b |
| 0x08002f3c | ADD r0,r0,r1 | 计算 a + b |
| 0x08002f3e | STR r0,[sp,#0] | 将结果保存到局部变量 sum |
| 0x08002f40 | POP {r1-r3,pc} | 恢复寄存器，返回调用者 |

> [!important] 函数调用约定
> - 函数参数通过 R0-R3 传递
> - 返回值通过 R0 传递
> - 函数调用前需保存 LR（因为会嵌套调用）
> - 局部变量在栈上分配空间

---

## 五、总结

### 5.1 关键知识点

- ARM 使用 RISC 架构，指令简洁高效
- CPU 内部有16个寄存器（R0-R15）
- SP 指向栈顶，LR 保存返回地址，PC 指向当前指令
- BL 指令用于函数调用，自动保存返回地址
- 函数调用时参数用 R0-R3，返回值用 R0

### 5.2 与 FreeRTOS 的关系

> [!tip] 关联知识
> - **任务切换**：FreeRTOS 切换任务时，需要保存和恢复所有寄存器（上下文切换）
> - **栈管理**：每个任务有自己的栈，SP 在任务切换时会改变
> - **函数调用**：任务函数的调用遵循 ARM 调用约定

---

## 相关笔记

- [[ARM的简单讲解|ARM架构]]
- [[栈]]
- [[堆]]
- [[06_堆和栈详解|堆和栈详解]]
- [[FreeRTOS整体了解|FreeRTOS整体]]
