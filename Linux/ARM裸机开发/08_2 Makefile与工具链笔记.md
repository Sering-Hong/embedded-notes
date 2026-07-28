---
tags:
  - Linux
  - ARM
  - 裸机开发
  - Makefile
  - 工具链
status: 已完成
---

# Makefile 交叉编译工具链与变量

> [!info] 定位
> 本文是 [[08_3 模仿stm32的驱动开发|驱动开发]] 过程中 Makefile 相关知识的整理，作为工具链参考查阅。内容来源于构建裸机程序时用到的交叉编译工具链、Makefile 变量机制和构建流程。

---

## 一、核心变量定义与作用

在 Makefile 中，定义这些变量是为了指定构建项目时所需的**目标文件列表**以及 **ARM 交叉编译工具链（Cross-Compiler Toolchain）**。

| 变量定义 | 核心含义 / 对应工具 | 详细作用与应用场景 |
|---|---|---|
| `objs := start.o main.o` | **目标文件列表 (Object Files)** | 声明生成最终可执行文件所需的所有中间 `.o` 文件（如汇编启动文件 `start.o` 和 C 主程序 `main.o`）。 |
| `ld := arm-linux-gnueabihf-ld` | **GNU 链接器 (Linker)** | 负责将所有的 `.o` 目标文件合并/链接成一个完整的二进制可执行文件（ELF 格式），解决函数与变量的跨文件地址引用。 |
| `gcc := arm-linux-gnueabihf-gcc` | **GNU C 编译器 (Compiler)** | 将 C 语言源码（`.c`）或者汇编源码（`.s`）编译/汇编成机器可识别的目标文件（`.o`）。 |
| `objcopy := arm-linux-gnueabihf-objcopy` | **目标格式转换工具 (Objcopy)** | 将包含调试信息和段头信息的 ELF 格式文件剥离，提取出**纯裸机二进制文件（`.bin`）**，以便烧录到开发板/单片机中。 |
| `objdump := arm-linux-gnueabihf-objdump` | **反汇编工具 (Disassembler)** | 将编译好的 `.o` 或 ELF 文件**反编译回汇编代码**。常用于生成反汇编文件（`.dis`），辅助排查指针越界、HardFault 崩溃或分析底层指令。 |

---

## 二、工具链名称前缀解析

交叉编译工具链名称 `arm-linux-gnueabihf-` 的每个部分都代表特定的体系架构与硬件规范：

$$\text{arm} - \text{linux} - \text{gnueabi} \text{hf}$$

| 部分 | 含义 |
|---|---|
| **`arm`** | 目标 CPU 架构为 ARM 架构。 |
| **`linux`** | 目标运行环境/应用二进制接口（ABI）规范。 |
| **`gnueabi`** | 基于 GNU 组织的嵌入式应用二进制接口（Embedded Application Binary Interface）。 |
| **`hf` (Hard-Float)** | **硬件浮点**。表示编译器生成代码时，直接调用 ARM 硬件浮点协处理器（如 VFP / NEON）的指令，提升浮点运算速度。 |

> [!tip] 与其他工具链的区别
> 如果是**裸机开发**（不运行 Linux 操作系统），通常使用 `arm-none-eabi-gcc` 而非 `arm-linux-gnueabihf-gcc`。其中 `none` 表示没有操作系统，`eabi` 表示嵌入式 ABI。本系列实验中两者均可使用。

---

## 三、Makefile 变量机制

### 3.1 为什么说它像宏定义？

- **文本替换机制**：在 Makefile 中，定义 `gcc := arm-linux-gnueabihf-gcc` 后，后续规则中使用 `$(gcc)` 的地方，在构建时都会被 **make** 工具直接展开替换为对应的工具路径，与 C 语言中的 `#define` 预处理替换高度一致。
- **一改全改，易于维护**：如果未来需要更换为裸机工具链（如 `arm-none-eabi-gcc`），只需修改顶部变量定义，无需修改所有编译指令。

### 3.2 赋值操作符的区别

#### `:=`（直接赋值 / 即时展开）

在定义这一行时，变量的值就被固定（像 C 语言的 `#define`），是最推荐用于指定工具链路径的赋值方式。

```makefile
A := $(B)   # 此时 B 为空，A 被固定为空
B = hello
# $(A) 的结果为空（A 在定义时已经固定）
```

#### `=`（递归赋值 / 延迟展开）

变量的值只有在真正被引用使用时才去解析，如果后续更改了变量值，前面引用的地方也会随之改变。

```makefile
A = $(B)    # 先记下"A 依赖 B"（此时不解析）
B = hello
# $(A) 的结果为 hello（使用时才去查找 B 的最新值）
```

#### `+=`（追加赋值）

用于向已有变量追加内容，不会覆盖原值：

```makefile
CFLAGS = -Wall
CFLAGS += -O2        # CFLAGS 现在是 "-Wall -O2"
CFLAGS += -g         # CFLAGS 现在是 "-Wall -O2 -g"
```

> [!tip] 选择建议
> **一句话记忆**：工具链和固定路径用 **`:=`**（安全稳妥）；依赖后续变量变化的规则用 **`=`**（灵活延时）；追加内容用 **`+=`**。

> [!warning] 常见陷阱：自引用死循环
> **绝不能自引用**：写 `CFLAGS = $(CFLAGS) -O2` 会引发死循环报错（make 会报 "Circular variable dropped"）。追加内容请统一使用 `+=`。

---

## 四、Makefile 中的 `$` 符号与变量引用

### 4.1 核心定义

在 Makefile 中，`$` 的主要作用就是 **"解引用" 或 "读取变量的值"**。

- **`A`**：只是变量的名号（代表变量标识）。
- **`$(A)` 或 `${A}`**：才是**真正取出来里面存的内容**。

### 4.2 与 C/C++ 概念的直观类比

| Makefile 语法 | 行为逻辑 | C/C++ 类比 |
|---|---|---|
| **`A = $(B)`** | **动态引用**：`A` 不保存具体数值，只建立对 `B` 的引用关系。`B` 的值变了，`$(A)` 拿到的值也跟着变。 | `int& A = B;` **（引用）** 或 `int* A = &B;` **（指针）** |
| **`A := $(B)`** | **值拷贝（快照）**：在定义这一行时，把 `$(B)` 这一刻的值拷贝一份给 `A`，后续 `B` 怎么变都影响不到 `A`。 | `int A = B;` **（值传递 / 按值拷贝）** |

### 4.3 语法注意事项

- **括号是必须的**：如果变量名超过一个字符，必须加括号（如 `$(gcc)` 或 `${gcc}`）。如果只写 `$gcc`，Make 会将其解析为 **`$g` 变量紧跟 `cc` 字符串**，容易导致极其隐蔽的 Bug。
- **转义写法**：如果在 Makefile 命令里需要使用 Shell 本身的 `$` 符号（例如 Shell 脚本里的变量），需要写成双美元符号 **`$$`** 进行转义。

### 4.4 自动变量

在 Makefile 的规则中，有一些特殊变量（自动变量）会根据上下文自动赋值：

| 变量 | 含义 | 示例 |
|---|---|---|
| `$@` | 当前规则的**目标文件名** | `%.o: %.c` 中 `$@` 就是生成的 `.o` 文件 |
| `$<` | 当前规则的**第一个依赖文件名** | `%.o: %.c` 中 `$<` 就是对应的 `.c` 文件 |
| `$^` | 所有依赖文件的列表 | 用于链接多个 `.o` 文件 |
| `$?` | 所有比目标**更新**的依赖文件 | 增量编译时使用 |

```makefile
# 示例：$< 是第一个依赖（.c 文件），$@ 是目标（.o 文件）
%.o: %.c
	$(gcc) -Wall -c $< -o $@
# 等价于：arm-linux-gnueabihf-gcc -Wall -c main.c -o main.o
```

---

## 五、典型构建工作流

### 5.1 完整 Makefile 示例

```makefile
# 1. 变量定义
objs    := start.o main.o
ld      := arm-linux-gnueabihf-ld
gcc     := arm-linux-gnueabihf-gcc
objcopy := arm-linux-gnueabihf-objcopy
objdump := arm-linux-gnueabihf-objdump

# 2. 最终目标：生成 bin 文件并导出反汇编
all: $(objs)
	$(ld) -Ttext 0x87800000 $(objs) -o main.elf
	$(objcopy) -O binary -S main.elf main.bin
	$(objdump) -D main.elf > main.dis

# 3. 编译规则
%.o: %.c
	$(gcc) -Wall -c $< -o $@

%.o: %.s
	$(gcc) -Wall -c $< -o $@
```

### 5.2 构建流程示意

```
start.s ──┐
           ├── gcc ──→ .o ──→ ld ──→ .elf ──→ objcopy ──→ .bin（烧录用）
main.c  ──┘                    │
                                └──→ objdump ──→ .dis（调试用）
```

### 5.3 各步骤详解

| 步骤 | 命令 | 说明 |
|---|---|---|
| **编译** | `gcc -Wall -c $< -o $@` | 将 `.c` 或 `.s` 编译为 `.o` 目标文件。`-Wall` 开启所有警告。 |
| **链接** | `ld -Ttext 0x87800000 $(objs) -o main.elf` | 将所有 `.o` 链接为 ELF 文件。`-Ttext 0x87800000` 指定代码段起始地址。 |
| **格式转换** | `objcopy -O binary -S main.elf main.bin` | 从 ELF 中剥离调试信息，提取纯二进制 `.bin` 文件（用于烧录）。 |
| **反汇编** | `objdump -D main.elf > main.dis` | 将 ELF 反汇编为可读的汇编代码，保存到 `.dis` 文件（用于调试分析）。 |

---

## 相关笔记

- [[08_3 模仿stm32的驱动开发]] — 驱动开发主线
- [[08_1 GCC链接脚本与内存布局]] — 链接脚本语法（`-T` 参数指定链接脚本）
