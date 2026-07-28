---
tags:
  - Linux
  - ARM
  - 裸机开发
  - Makefile
  - 工程管理
  - 自动化
status: 已完成
---

# 通用Makefile详解：自动化语法与多目录管理

## 实验目标

掌握通用Makefile的编写方法，学会使用Makefile自动化函数管理多目录项目，实现"修改变量即可适配不同工程"的目标。

> [!tip] 前置知识
> 本篇基于 [[08_2 Makefile与工具链笔记]] 的内容，假设你已经掌握：
> - Makefile的基本语法和变量机制
> - 交叉编译工具链的使用
> - 自动变量（`$@`、`$<`、`$^`）的含义
> - 简单Makefile的编写方法

---

## 一、为什么需要通用Makefile？

### 1.1 问题：简单Makefile的局限性

在 [[08_2 Makefile与工具链笔记]] 中，我们使用的Makefile是这样的：

```makefile
# 简单Makefile（单目录项目）
objs := start.o main.o

all: $(objs)
	$(ld) -Ttext 0x87800000 $(objs) -o main.elf
	$(objcopy) -O binary -S main.elf main.bin

%.o: %.c
	$(gcc) -Wall -c $< -o $@
```

**这种Makefile的问题：**

| 问题 | 说明 | 后果 |
|------|------|------|
| 手动列出所有.o文件 | `objs := start.o main.o` | 添加新文件要手动修改 |
| 不支持多目录 | 所有文件必须在同一目录 | 无法模块化管理 |
| 头文件路径固定 | 没有`-I`选项 | 移动文件位置会报错 |
| 编译产物散落 | .o文件和源码混在一起 | 难以清理 |

### 1.2 解决方案：通用Makefile

通用Makefile的核心思想：

```
修改变量 → 自动扫描源文件 → 自动生成编译参数 → 生成bin文件
```

**优势：**

| 方面 | 简单Makefile | 通用Makefile |
|------|--------------|--------------|
| 添加新文件 | 手动修改`objs`变量 | 自动扫描，无需修改 |
| 多目录支持 | 不支持 | 完全支持 |
| 头文件管理 | 手动指定 | 自动生成`-I`参数 |
| 编译产物 | 散落各处 | 统一在`obj/`目录 |
| 复用性 | 每次重写 | 修改两个变量即可复用 |

---

## 二、核心知识点：Makefile自动化函数

要读懂通用Makefile，需要先掌握这几个核心"武器"：

### 2.1 条件赋值 `?=`

```makefile
CROSS_COMPILE ?= arm-linux-gnueabihf-
```

**作用**：如果该变量**前面没有被定义过**，就赋值；如果环境变量或命令行里已经定义过了，就用原有的值。

**使用场景**：设置默认值，但允许用户覆盖。

```bash
# 使用默认值
make

# 覆盖默认值
make CROSS_COMPILE=arm-none-eabi-
```

### 2.2 模式替换函数 `patsubst`

```makefile
$(patsubst 模式, 替换格式, 目标字符串)
```

**作用**：把符合某种格式的字符串批量替换成另一种格式。

**示例**：

```makefile
# 原始列表
DIRS := imx6ul bsp/clk bsp/led

# 给每个目录添加 -I 前缀
INCLUDE := $(patsubst %, -I %, $(DIRS))

# 结果：INCLUDE = -I imx6ul -I bsp/clk -I bsp/led
```

**解析**：
- `%` 是通配符，匹配列表中的每一项
- `-I %` 表示在每一项前面加上 `-I `
- `$(DIRS)` 是要处理的列表

### 2.3 通配符扩展函数 `wildcard`

```makefile
$(wildcard 匹配模式)
```

**作用**：查找匹配某种格式的文件列表。

**示例**：

```makefile
# 查找当前目录下所有.c文件
CFILES := $(wildcard *.c)

# 查找指定目录下的.c文件
CFILES := $(wildcard project/*.c)
CFILES := $(wildcard bsp/clk/*.c)
```

**注意**：`wildcard`只在当前目录或指定目录下查找，不会递归查找子目录。

### 2.4 循环遍历函数 `foreach`

```makefile
$(foreach 变量, 列表, 处理表达式)
```

**作用**：类似于C语言的`for`循环，依次把列表里的项取出来进行处理。

**示例**：

```makefile
# 源文件目录列表
SRCDIRS := project bsp/clk bsp/led

# 遍历每个目录，查找所有.c文件
CFILES := $(foreach dir, $(SRCDIRS), $(wildcard $(dir)/*.c))
```

**运作过程**：

| 循环次数 | `dir`的值 | `wildcard`展开 | 结果 |
|----------|-----------|----------------|------|
| 第1次 | `project` | `$(wildcard project/*.c)` | `project/main.c` |
| 第2次 | `bsp/clk` | `$(wildcard bsp/clk/*.c)` | `bsp/clk/bsp_clk.c` |
| 第3次 | `bsp/led` | `$(wildcard bsp/led/*.c)` | `bsp/led/bsp_led.c` |

**最终结果**：`CFILES = project/main.c bsp/clk/bsp_clk.c bsp/led/bsp_led.c`

### 2.5 去除路径函数 `notdir`

```makefile
$(notdir 文件路径列表)
```

**作用**：只保留文件名，去掉前面的目录路径。

**示例**：

```makefile
# 带路径的文件列表
CFILES := project/main.c bsp/clk/bsp_clk.c bsp/led/bsp_led.c

# 去除路径，只保留文件名
CFILENDIR := $(notdir $(CFILES))

# 结果：CFILENDIR = main.c bsp_clk.c bsp_led.c
```

### 2.6 后缀替换

```makefile
$(变量:原后缀=新后缀)
```

**作用**：把变量中所有以指定后缀结尾的字符串，替换为新的后缀。

**示例**：

```makefile
# 文件名列表
CFILENDIR := main.c bsp_clk.c bsp_led.c

# 把.c替换为.o
COBJS := $(CFILENDIR:.c=.o)

# 结果：COBJS = main.o bsp_clk.o bsp_led.o
```

### 2.7 特殊变量 `VPATH`

```makefile
VPATH := 目录1 目录2 目录3
```

**作用**：告诉`make`工具，如果当前目录下找不到指定的依赖源文件，就去`VPATH`指定的这些子目录里挨个寻找。

**为什么需要它？**

因为前面我们把所有的目标`.o`文件都改写成了`obj/main.o`这种形式，去掉了解析原源文件的目录。当`make`执行编译规则需要寻找`main.c`时，当前目录下是没有`main.c`的，`VPATH`会告诉`make`："去`project`、`bsp/clk`这些目录里找，肯定能找到`main.c`"。

---

## 三、通用Makefile逐行拆解

### 3.1 第一部分：基础变量与工具链定义

```makefile
CROSS_COMPILE  ?=arm-linux-gnueabihf-
TARGET         ?=ledc
```

**解析**：
- **`CROSS_COMPILE ?= ...`**：定义交叉编译器前缀。如果命令行没指定，默认用`arm-linux-gnueabihf-`。
- **`TARGET ?= ledc`**：定义最终输出的目标文件名（最终生成`ledc.bin`、`ledc.elf`等）。

```makefile
CC			 := $(CROSS_COMPILE)gcc
LD			 := $(CROSS_COMPILE)ld
OBJCOPY		 := $(CROSS_COMPILE)objcopy
OBJDUMP		 := $(CROSS_COMPILE)objdump
```

**解析**：用`:=`（直接赋值）组合出编译器、链接器、格式转换工具和反汇编工具的完整命令名称。

### 3.2 第二部分：目录与头文件路径配置

```makefile
INCDIRS     := imx6ul \
				bsp/clk \
				bsp/led \
				bsp/delay

SRCDIRS      := project \
				bsp/clk \
				bsp/led \
				bsp/delay
```

**解析**：
- **`INCDIRS`**：记录所有**头文件（.h）所在的目录**列表。
- **`SRCDIRS`**：记录所有**源文件（.c/.S）所在的目录**列表。
- `\`是换行续行符，方便阅读。

```makefile
INCLUDE      := $(patsubst %, -I %, $(INCDIRS))
```

**核心解析**：给每一个头文件目录加上GCC要求的`-I`编译选项。

**运作过程**：
- `patsubst`会把`INCDIRS`里的每一个项（用`%`代表），替换为`-I 目录名`。
- **展开结果**：`INCLUDE`最终变为：
  ```
  -I imx6ul -I bsp/clk -I bsp/led -I bsp/delay
  ```

### 3.3 第三部分：自动扫描源文件（重点难度）

```makefile
SFILES       := $(foreach dir, $(SRCDIRS), $(wildcard $(dir)/*.S))
CFILES       := $(foreach dir, $(SRCDIRS), $(wildcard $(dir)/*.c))
```

**核心解析**：自动去`SRCDIRS`指定的每一个目录里，把所有的`.S`汇编文件和`.c`源文件全部扫描出来。

**动作拆解**（以`CFILES`为例）：

| 步骤 | `dir`的值 | `wildcard`展开 | 结果 |
|------|-----------|----------------|------|
| 1 | `project` | `$(wildcard project/*.c)` | `project/main.c` |
| 2 | `bsp/clk` | `$(wildcard bsp/clk/*.c)` | `bsp/clk/bsp_clk.c` |
| 3 | `bsp/led` | `$(wildcard bsp/led/*.c)` | `bsp/led/bsp_led.c` |
| 4 | `bsp/delay` | `$(wildcard bsp/delay/*.c)` | `bsp/delay/bsp_delay.c` |

**展开结果**：
- `SFILES` → `project/start.S`
- `CFILES` → `project/main.c bsp/clk/bsp_clk.c bsp/led/bsp_led.c bsp/delay/bsp_delay.c`

### 3.4 第四部分：去除目录路径，生成目标.o文件列表

```makefile
SFILENDIR    := $(notdir $(SFILES))
CFILENDIR    := $(notdir $(CFILES))
```

**核心解析**：使用`notdir`把前面文件列表里的**路径剥离掉**，只保留单纯的文件名。

**展开结果**：
- `SFILENDIR` → `start.S`
- `CFILENDIR` → `main.c bsp_clk.c bsp_led.c bsp_delay.c`

```makefile
SOBJS        := $(patsubst %, obj/%, $(SFILENDIR:.S=.o))
COBJS        := $(patsubst %, obj/%, $(CFILENDIR:.c=.o))
```

**核心解析**：这一步包含两个操作：

1. **语法`$(SFILENDIR:.S=.o)`**：把文件名后缀中的`.S`替换为`.o`（如`start.S` → `start.o`）。
2. **`patsubst`**：把所有的`.o`文件路径前面统统加上`obj/`前缀，强行让编译生成的中间`.o`文件统一存放进`obj`目录下。

**展开结果**：
- `SOBJS` → `obj/start.o`
- `COBJS` → `obj/main.o obj/bsp_clk.o obj/bsp_led.o obj/bsp_delay.o`

```makefile
OBJS         := $(SOBJS) $(COBJS)
```

**解析**：把汇编编译出来的`.o`和C语言编译出来的`.o`归并到一个总列表`OBJS`中。

### 3.5 第五部分：VPATH路径检索设置

```makefile
VPATH        := $(SRCDIRS)
```

**核心解析**：设置`make`的搜索路径。

**为什么需要它？**

因为前面我们把所有的目标`.o`文件都改写成了`obj/main.o`这种形式，去掉了解析原源文件的目录。当`make`执行编译规则需要寻找`main.c`时，当前目录下是没有`main.c`的，`VPATH`会告诉`make`："去`project`、`bsp/clk`这些目录里找，肯定能找到`main.c`"。

**VPATH工作原理**：

```
make需要编译 obj/main.o
    ↓
查找依赖文件 main.c
    ↓
当前目录没有 main.c
    ↓
VPATH: project bsp/clk bsp/led bsp/delay
    ↓
去 project 目录找 → 找到 project/main.c
    ↓
使用 project/main.c 进行编译
```

### 3.6 第六部分：最终构建规则

```makefile
.PHONY:clean
```

**解析**：声明`clean`为伪目标，避免当前目录下如果恰好有一个叫`clean`的文件时导致命令失效。

```makefile
$(TARGET).bin : $(OBJS)
	$(LD) -Timx6ul.lds -o $(TARGET).elf $^
	$(OBJCOPY) -O binary -S $(TARGET).elf $@
	$(OBJDUMP) -D -m arm $(TARGET).elf > $(TARGET).dis
```

**解析**：
- **最终目标**：生成`ledc.bin`。
- **第一行**：用链接器（`ld`）按照`imx6ul.lds`链接脚本，把所有`obj/*.o`（即`$^`）链接成`ledc.elf`。
- **第二行**：用`objcopy`把`ledc.elf`转换剥离为纯二进制烧写文件`ledc.bin`（即`$@`）。
- **第三行**：用`objdump`生成ARM反汇编文件`ledc.dis`，方便调试。

```makefile
$(SOBJS) : obj/%.o : %.S
	$(CC) -Wall -nostdlib -c -O2 $(INCLUDE) -o $@ $^

$(COBJS) : obj/%.o : %.c
	$(CC) -Wall -nostdlib -c -O2 $(INCLUDE) -o $@ $^
```

**核心解析**：这两段叫**"静态模式规则（Static Pattern Rules）"**，用来把`.S`和`.c`批量编译成`obj/*.o`。

**以`$(COBJS)`规则为例**：
- **`$(COBJS)`**：目标列表（即`obj/main.o obj/bsp_led.o ...`）。
- **`obj/%.o : %.c`**：表示对于`obj/`里的某个`x.o`，它的依赖文件是`x.c`（通过`VPATH`找到）。

**参数解析**：

| 参数 | 含义 | 说明 |
|------|------|------|
| `-Wall` | 开启所有编译警告 | 帮助发现潜在问题 |
| `-nostdlib` | 不链接C语言标准库 | 裸机开发必备 |
| `-c` | 只编译不链接 | 生成.o文件 |
| `-O2` | 开启二级代码优化 | 提高运行效率 |
| `$(INCLUDE)` | 带上前面拼好的头文件路径 | `-I imx6ul -I bsp/clk ...` |
| `-o $@` | 输出到目标文件 | 如`obj/main.o` |
| `$^` | 源文件为依赖 | 如`project/main.c` |

```makefile
clean:
	rm -rf $(TARGET).elf $(TARGET).bin $(TARGET).dis $(OBJS)
```

**解析**：清理编译出来的临时文件和目标文件。

```makefile
print:
	@echo INCLUDE = $(INCLUDE)
	@echo SFILES = $(SFILES)
	@echo CFILES = $(CFILES)
	@echo SOBJS = $(SOBJS)
	@echo COBJS = $(COBJS)
	@echo OBJS = $(OBJS)
```

**解析**：这是一个**调试规则**。如果你发现Makefile报找不到文件，直接终端运行`make print`，就能打印出各个变量展开后的真实模样，非常利于排查路径错误。

---

## 四、完整Makefile代码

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
CC      := $(CROSS_COMPILE)gcc        # C编译器
LD      := $(CROSS_COMPILE)ld         # 链接器
OBJCOPY := $(CROSS_COMPILE)objcopy    # 二进制转换工具
OBJDUMP := $(CROSS_COMPILE)objdump    # 反汇编工具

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

.PHONY: clean print

# 链接生成elf → 转换为bin → 反汇编
$(TARGET).bin : $(OBJS)
	$(LD) -Timx6ul.lds -o $(TARGET).elf $^
	$(OBJCOPY) -O binary -S $(TARGET).elf $@
	$(OBJDUMP) -D -m arm $(TARGET).elf > $(TARGET).dis

# 编译.S文件
$(SOBJS) : obj/%.o : %.S
	$(CC) -Wall -nostdlib -c -O2 $(INCLUDE) -o $@ $^

# 编译.c文件
$(COBJS) : obj/%.o : %.c
	$(CC) -Wall -nostdlib -c -O2 $(INCLUDE) -o $@ $^

# 清理编译产物
clean:
	rm -rf $(TARGET).elf $(TARGET).bin $(TARGET).dis $(COBJS) $(SOBJS)

# 调试：打印变量值
print:
	@echo INCLUDE = $(INCLUDE)
	@echo SFILES = $(SFILES)
	@echo CFILES = $(CFILES)
	@echo SOBJS = $(SOBJS)
	@echo COBJS = $(COBJS)
	@echo OBJS = $(OBJS)
```

---

## 五、变量展开过程演示

为了帮助理解，我们完整演示一次变量展开过程：

### 5.1 初始状态

```makefile
INCDIRS := imx6ul bsp/clk bsp/led bsp/delay
SRCDIRS := project bsp/clk bsp/led bsp/delay
```

### 5.2 INCLUDE变量展开

```makefile
INCLUDE := $(patsubst %, -I %, $(INCDIRS))
```

**展开过程**：
1. `$(INCDIRS)` → `imx6ul bsp/clk bsp/led bsp/delay`
2. `patsubst`逐项处理：
   - `imx6ul` → `-I imx6ul`
   - `bsp/clk` → `-I bsp/clk`
   - `bsp/led` → `-I bsp/led`
   - `bsp/delay` → `-I bsp/delay`
3. **最终结果**：`-I imx6ul -I bsp/clk -I bsp/led -I bsp/delay`

### 5.3 CFILES变量展开

```makefile
CFILES := $(foreach dir, $(SRCDIRS), $(wildcard $(dir)/*.c))
```

**展开过程**：
1. `$(SRCDIRS)` → `project bsp/clk bsp/led bsp/delay`
2. `foreach`逐项处理：
   - `dir=project` → `$(wildcard project/*.c)` → `project/main.c`
   - `dir=bsp/clk` → `$(wildcard bsp/clk/*.c)` → `bsp/clk/bsp_clk.c`
   - `dir=bsp/led` → `$(wildcard bsp/led/*.c)` → `bsp/led/bsp_led.c`
   - `dir=bsp/delay` → `$(wildcard bsp/delay/*.c)` → `bsp/delay/bsp_delay.c`
3. **最终结果**：`project/main.c bsp/clk/bsp_clk.c bsp/led/bsp_led.c bsp/delay/bsp_delay.c`

### 5.4 CFILENDIR变量展开

```makefile
CFILENDIR := $(notdir $(CFILES))
```

**展开过程**：
1. `$(CFILES)` → `project/main.c bsp/clk/bsp_clk.c bsp/led/bsp_led.c bsp/delay/bsp_delay.c`
2. `notdir`去除路径：
   - `project/main.c` → `main.c`
   - `bsp/clk/bsp_clk.c` → `bsp_clk.c`
   - `bsp/led/bsp_led.c` → `bsp_led.c`
   - `bsp/delay/bsp_delay.c` → `bsp_delay.c`
3. **最终结果**：`main.c bsp_clk.c bsp_led.c bsp_delay.c`

### 5.5 COBJS变量展开

```makefile
COBJS := $(patsubst %, obj/%, $(CFILENDIR:.c=.o))
```

**展开过程**：
1. `$(CFILENDIR:.c=.o)` → `main.o bsp_clk.o bsp_led.o bsp_delay.o`
2. `patsubst`添加`obj/`前缀：
   - `main.o` → `obj/main.o`
   - `bsp_clk.o` → `obj/bsp_clk.o`
   - `bsp_led.o` → `obj/bsp_led.o`
   - `bsp_delay.o` → `obj/bsp_delay.o`
3. **最终结果**：`obj/main.o obj/bsp_clk.o obj/bsp_led.o obj/bsp_delay.o`

### 5.6 VPATH变量展开

```makefile
VPATH := $(SRCDIRS)
```

**展开过程**：
1. `$(SRCDIRS)` → `project bsp/clk bsp/led bsp/delay`
2. **最终结果**：`project bsp/clk bsp/led bsp/delay`

---

## 六、如何添加新的驱动模块？

### 6.1 添加步骤

假设要添加**蜂鸣器驱动**：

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
    

### 6.2 Makefile修改模板

| 修改位置 | 变量 | 添加内容 | 说明 |
|----------|------|----------|------|
| 头文件目录 | `INCDIRS` | `bsp/新模块名 \` | 新增驱动的头文件目录 |
| 源文件目录 | `SRCDIRS` | `bsp/新模块名 \` | 新增驱动的源文件目录 |

> [!tip] 通用Makefile的优势
> - 只需修改两个变量，无需修改编译规则
> - 自动查找目录下的所有 `.c` 和 `.S` 文件
> - 编译产物统一放到 `obj/` 目录，便于清理
> - 新驱动模块可以独立开发，不影响其他代码

---

## 七、常见问题与调试技巧

### 7.1 编译错误：找不到头文件

**原因**：Makefile中的`INCDIRS`没有包含所有头文件目录

**解决**：检查所有`.h`文件所在的目录，添加到`INCDIRS`中

```bash
# 查找所有.h文件
find . -name "*.h"
```

### 7.2 链接错误：undefined reference

**原因**：Makefile中的`SRCDIRS`没有包含所有源文件目录

**解决**：检查所有`.c`和`.S`文件所在的目录，添加到`SRCDIRS`中

```bash
# 查找所有.c和.S文件
find . -name "*.c" -o -name "*.S"
```

### 7.3 调试技巧：使用print规则

```bash
# 打印所有变量的值
make print
```

**输出示例**：

```
INCLUDE = -I imx6ul -I bsp/clk -I bsp/led -I bsp/delay
SFILES = project/start.S
CFILES = project/main.c bsp/clk/bsp_clk.c bsp/led/bsp_led.c bsp/delay/bsp_delay.c
SOBJS = obj/start.o
COBJS = obj/main.o obj/bsp_clk.o obj/bsp_led.o obj/bsp_delay.o
OBJS = obj/start.o obj/main.o obj/bsp_clk.o obj/bsp_led.o obj/bsp_delay.o
```

**排查思路**：
1. 如果`CFILES`为空，说明`SRCDIRS`中的目录不存在或没有`.c`文件
2. 如果`INCLUDE`缺少某个目录，说明`INCDIRS`配置不完整
3. 如果`OBJS`中的路径不正确，检查`patsubst`和后缀替换

### 7.4 VPATH相关问题

**问题**：make报错`No rule to make target 'main.c', needed by 'obj/main.o'`

**原因**：`VPATH`没有包含`main.c`所在的目录

**解决**：确保`SRCDIRS`包含了所有源文件目录，因为`VPATH := $(SRCDIRS)`

---

## 八、Makefile工作流程图解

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
         ├──────────────────────┐
         ▼                      ▼
    ┌─────────────┐      ┌─────────────┐
    │  objcopy    │      │  objdump    │
    │  生成.bin   │      │  生成.dis   │
    │  (烧录用)   │      │  (调试用)   │
    └─────────────┘      └─────────────┘
```

**各步骤详解**：

| 步骤 | 命令 | 输入 | 输出 | 用途 |
|------|------|------|------|------|
| 编译 | `gcc -c` | `.c`/`.S` | `.o` | 生成目标文件 |
| 链接 | `ld` | 所有`.o` | `.elf` | 生成可执行文件 |
| 格式转换 | `objcopy` | `.elf` | `.bin` | 生成烧录文件 |
| 反汇编 | `objdump` | `.elf` | `.dis` | 生成调试文件 |

---

## 九、本章小结

### 重点回顾

1. **通用Makefile的核心思想**：修改变量 → 自动扫描 → 自动编译
2. **自动化函数**：`patsubst`、`wildcard`、`foreach`、`notdir`
3. **VPATH的作用**：告诉make去哪些目录找源文件
4. **静态模式规则**：批量编译`.o`文件
5. **调试技巧**：使用`make print`打印变量值

### 知识图谱

```
通用Makefile
├── 基础变量
│   ├── CROSS_COMPILE    ← 编译器前缀
│   └── TARGET           ← 目标文件名
├── 目录配置
│   ├── INCDIRS          ← 头文件目录
│   └── SRCDIRS          ← 源文件目录
├── 自动化函数
│   ├── patsubst         ← 模式替换
│   ├── wildcard         ← 通配符扩展
│   ├── foreach          ← 循环遍历
│   └── notdir           ← 去除路径
├── 编译参数
│   ├── INCLUDE          ← -I 头文件路径
│   └── OBJS             ← 所有.o文件
└── 构建规则
    ├── 链接生成.elf
    ├── 转换生成.bin
    └── 反汇编生成.dis
```

### 实际应用建议

| 场景 | 建议 |
|------|------|
| 新项目 | 直接复用本章的Makefile模板 |
| 添加新驱动 | 只需修改`INCDIRS`和`SRCDIRS` |
| 调试问题 | 使用`make print`查看变量展开 |
| 团队协作 | 统一使用相同的Makefile模板 |

---

## 相关笔记

- [[08_2 Makefile与工具链笔记]] — Makefile基础知识
- [[10_2BSP工程管理]] — BSP工程管理实践
- [[07C语言下LED]] — C语言LED驱动实现
- [[08_1 GCC链接脚本与内存布局]] — 链接脚本语法

---

## 参考资料

- GNU Make官方手册：https://www.gnu.org/software/make/manual/
- 《I.MX6U嵌入式Linux驱动开发指南》第13章