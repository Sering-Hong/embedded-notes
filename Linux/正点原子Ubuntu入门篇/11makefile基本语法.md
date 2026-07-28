---
tags:
  - Linux
  - Makefile
status: 已完成
---

# Makefile 基本语法

本篇是 Makefile 的详细语法参考，涵盖规则、变量、模式规则、自动化变量、伪目标、条件判断和函数等核心内容。

> [!tip] 前置知识
> Makefile 的基础概念（为什么需要 Makefile、基本结构、使用方法）已在 [[10Linux的C编程#三、make 工具与 Makefile|Linux 的 C 编程]] 中介绍，本篇不再重复。

---

## 一、规则的详细格式

Makefile 由一系列**规则**组成，每条规则的格式如下：

```makefile
目标文件集合：依赖文件集合
	命令1
	命令2
```

> [!warning] 缩进要求
> 命令列表中的每条命令都**必须以 Tab 键开始**，不能使用空格。这是 Makefile 最常见的错误来源——如果误用了空格缩进，会报错 `*** missing separator. Stop.`。

**示例：**

比如下面这条规则：

```makefile
main： main.o input.o calcu.o
       gcc -o main main.o input.o calcu.o
```

这条规则的目标是 `main`，依赖是 `main.o`、`input.o`、`calcu.o` 三个目标文件，命令是 `gcc -o main main.o input.o calcu.o`，作用是将三个 `.o` 文件链接为最终的可执行文件 `main`。

### 1.1 规则中各部分的含义

**目标（Target）：**

- 目标就是规则要生成的某个文件名，比如上面的规则中目标就是 `main`
- 为了成为一个"目标"，目标文件必须比它所依赖的文件都"新"。如果依赖文件中任何一个比目标文件新（即最后修改时间比目标文件晚），就执行后面的命令来更新目标

**依赖（Prerequisites）：**

- 一个目标可以有多个依赖，也可以没有依赖
- 规则中如果不需要依赖，那么目标后面就加上冒号即可

**命令（Commands）：**

- 用于从依赖生成目标的 shell 命令
- 可以有多条命令，每条命令占一行，且每行都必须以 Tab 开头

### 1.2 规则的工作流程

以一个包含多条规则的 Makefile 为例（示例代码3.3.2.1）：

```makefile
main: main.o input.o calcu.o
	gcc -o main main.o input.o calcu.o

main.o: main.c
	gcc -c main.c

input.o: input.c input.h
	gcc -c input.c

calcu.o: calcu.c calcu.h
	gcc -c calcu.c

clean:
	rm *.o
	rm main
```

上述代码中一共有 5 条规则：1-2 行为第一条规则，3-4 行为第二条规则，5-6 行为第三条规则，7-8 行为第四条规则，10-12 行为第五条规则。

make 执行这个 Makefile 时的详细步骤：

1. **确定终极目标**：首先找到**第一条规则**中的目标 `main`，将其作为终极目标。make 认为 `main` 就是最终要完成的任务，后面所有的操作都是为了完成这个目标。在第一次编译的时候，由于 `main` 这个文件不存在，所以必须去更新这个目标。`main` 的依赖是 `main.o`、`input.o`、`calcu.o`，这三个文件目前也都不存在，因此需要依次更新这三条规则
2. **逐层查找依赖**：make 会找到第二条规则（`main.o: main.c`），第二条规则里的命令是 `gcc -c main.c`，这个命令执行后就生成了 `main.o`。同理，make 依次执行第三条、第四条规则，生成 `input.o` 和 `calcu.o`
3. **回溯构建终极目标**：三个 `.o` 文件全部生成后，所有依赖都已满足，回到第一条规则执行 `gcc -o main main.o input.o calcu.o`，生成最终的可执行文件 `main`
4. **清理规则不会自动执行**：第五条规则的目标是 `clean`，它不是终极目标 `main` 的依赖，因此不会被自动执行。只有手动输入 `make clean` 时才会执行删除操作——删除当前目录下所有的 `.o` 文件及 `main`。`clean` 的功能就是完成工程清理

> [!note] Makefile 的好处
> Makefile 的好处就是**自动化编译**。一旦写好了 Makefile 文件，以后只需要一个 `make` 命令即可完成整个工程的编译，极大地提高了开发效率。把 `make` 和 `Makefile` 做菜类比，目标是呈现出一桌盛宴：

> | Make 概念 | 类比 | 说明 |
> |-----------|------|------|
> | make 工具 | 厨师 | 负责将材料加工成"美味" |
> | gcc 编译器 | 厨具 | 加工"美味"的工具 |
> | Makefile | 食材 | 加工美味所需的原材料 |
> | 最终可执行文件 | 最终的菜肴 | 最终目的，呈现盛宴 |

### 1.3 make 的执行过程总结

1. `make` 会在当前目录下查找名为 `Makefile`（或 `makefile`）的文件
2. 当找到 Makefile 文件后，会按照 Makefile 中定义的规则来编译生成最终的目标文件
3. 当发现目标文件不存在，或者目标所依赖的文件比目标文件新（即最后修改时间比目标文件晚）的话，就会执行后面的命令来更新目标

这就是 `make` 的执行过程。`make` 工具就是在 Makefile 中一层一层地查找依赖关系，并执行相应的命令，编译出最终的可执行文件。

---

## 二、Makefile 变量

和 C 语言一样，Makefile 也支持变量。先看一个简单的例子：

```makefile
main: main.o input.o calcu.o
	gcc -o main main.o input.o calcu.o
```

上面的 Makefile 中，`main.o`、`input.o` 和 `calcu.o` 这三个目标文件我们输入了两遍。如果这个 Makefile 中需要更新的文件特别多的话，会非常麻烦且容易出错。为了解决这个问题，Makefile 加入了**变量支持**。

Makefile 中的变量和 C 语言类似，都是有类型的，常见的有 int、char 等。可以使用变量对 Makefile 进行修改。

### 2.1 基本变量赋值与引用

```makefile
objects = main.o input.o calcu.o
main: $(objects)
	gcc -o main $(objects)
```

**定义变量**：`变量名 = 值`（使用 `=` 号进行赋值）

**引用变量**：使用 `$(变量名)` 或 `${变量名}`，效果相同。比如第3行和第4行中用到了变量 `objects`。

### 2.2 四种赋值符

Makefile 中的变量赋值有四种方式，它们的行为各不相同：

| 赋值符 | 名称 | 说明 |
|--------|------|------|
| `=` | 递归赋值（Recursively Expanded） | **延迟展开**——引用时才去取值，取的是引用时刻变量的最新值 |
| `:=` | 简单赋值（Simply Expanded） | **立即展开**——定义时就取当前值，后续修改不影响已赋值的变量 |
| `?=` | 条件赋值（Conditionally Expanded） | 仅当变量**之前未被定义**时才赋值，已定义则保持原值 |
| `+=` | 追加赋值（Append） | 在已有值后面**追加**新的内容，中间用空格隔开 |

#### `=` 递归赋值（延迟展开）

使用 `=` 给变量赋值的时候，不一定需要使用已经定义好的值，也可以使用后面定义的值：

```makefile
name = zzk
curname = $(name)        # 此时引用了变量 name
name = zuozhongkai

print:
	@echo curname: $(curname)
```

分析一下上述代码：

- 第1行定义了一个变量 `name`，值为 `zzk`
- 第2行定义了一个变量 `curname`，值引用了变量 `name`
- 第3行将变量 `name` 的值改为 `zuozhongkai`
- 第5、6行是变量 `curname` 的使用。第6行中 `echo` 用于输出字符串，`@` 符号表示命令不回显（即不打印命令本身，只打印输出结果）

**执行结果**：`make print` 输出 `curname: zuozhongkai`

因为 `=` 是延迟展开——`curname` 引用 `$(name)` 时并不立即取值，等到真正使用 `curname` 时才去查找 `name` 的最新值。此时 `name` 已经被第3行改为 `zuozhongkai`，所以最终输出的是 `zuozhongkai`。

#### `:=` 简单赋值（立即展开）

在上面的代码上来测试赋值符 `:=`，将第2行中的 `=` 改为 `:=`：

```makefile
name = zzk
curname := $(name)       # 此时立即展开，取到当前值 zzk
name = zuozhongkai

print:
	@echo curname: $(curname)
```

**执行结果**：`make print` 输出 `curname: zzk`

因为 `:=` 是立即展开——定义 `curname` 时就将 `$(name)` 替换为当前值 `zzk`。之后 `name` 再怎么修改都不影响 `curname` 了。这就是 `=` 和 `:=` 两个赋值符的区别。

#### `?=` 条件赋值

`?=` 是一个很有用的赋值符，比如有下面这行代码：

```makefile
curname ?= zuozhongkai
```

这句话的意思就是：如果变量 `curname` 前面没有被赋值过，那么此变量就是 `zuozhongkai`；如果前面已经被赋值过了，那就使用前面赋的值。

#### `+=` 追加赋值

Makefile 中的变量都是字符串，有时候我们需要给前面已经定义好的变量添加一些字符串进去，这时候就要使用符号 `+=`，比如：

```makefile
objects = main.o input.o calcu.o
objects += calcu.o
```

一开始 `objects` 的值为 `main.o input.o calcu.o`，然后我们给它追加了一个 `calcu.o`，因此 `objects` 变成了 `main.o input.o calcu.o calcu.o`。这就是变量的追加赋值。

---

## 三、模式规则

在前面的 Makefile 示例中，3-8 行分别将 3 个 `.c` 源文件编译为 `.o` 文件。每个 C 文件都写了一条对应的规则，如果工程中 C 文件非常非常多的话，就需要为每个 C 文件都写一条规则，显然这很繁琐。

为此，我们可以使用 Makefile 的**模式规则**来简化。模式规则可以对一组文件进行类似的规则定义，**减少重复定义的次数**。

### 3.1 什么是模式规则

在 GNU make 中，通配符包括 `*`、`?` 和 `[...]`，这和 shell 的通配符一样。模式规则就是用 `%` 通配符来定义一类文件的编译规则。

模式规则中 `%` 的含义：**匹配任意长度的非空字符串**。比如 `%.c` 就是匹配所有以 `.c` 结尾的文件，`a.%.c` 就是匹配以 `a.` 开头、以 `.c` 结尾的所有文件。

当 `%` 出现在目标中的时候，目标中 `%` 所代表的值决定了依赖中 `%` 的值。

### 3.2 基本语法

```makefile
%.o: %.c
	命令
```

含义：对于任意一个 `.c` 文件，都有一条对应的规则将其编译为同名的 `.o` 文件。

### 3.3 使用模式规则改写 Makefile

将前面的 Makefile 用模式规则改写后（示例代码3.4.3.2）：

```makefile
objects = main.o input.o calcu.o
main: $(objects)
	gcc -o main $(objects)

# 模式规则：所有 .c 文件自动编译为对应的 .o 文件
%.o: %.c
	gcc -c $<

clean:
	rm *.o
	rm main
```

`%.o: %.c` 会匹配所有 `.c` → `.o` 的编译关系，make 会自动推导：`main.o` 依赖 `main.c`，所以执行 `gcc -c main.c`；`input.o` 依赖 `input.c`，所以执行 `gcc -c input.c`……以此类推。无需为每个源文件单独写编译规则。

---

## 四、自动化变量

在模式规则中，目标和依赖都是一系列的文件，但命令只有一条。如何让这一条命令针对不同的目标文件产生不同的操作？这就需要用到**自动化变量**。

自动化变量就是这种变量，会把模式中所定义的一系列的文件自动放入各个对应的项中，直到所有符号匹配的文件都轮完了为止。**自动化变量只应该出现在规则的命令中。**

### 4.1 常用自动化变量一览

| 自动化变量 | 含义                                                                     |
| ----- | ---------------------------------------------------------------------- |
| `$@`  | 规则中的**目标集合**。在模式规则中，如果有多个目标的话，`$@` 表示匹配目标中所定义的一系列的目标                   |
| `$%`  | 当目标是函数库文件的时候，表示规则中的目标成员名。如果目标不是函数库文件，那么其值为空                            |
| `$<`  | 依赖文件集合中的**第一个文件**。如果依赖文件是以模式（即 `%`）定义的，那么 `$<` 就是符合模式的一系列的文件的集合        |
| `$?`  | 所有比目标**新的**依赖文件集合，用空格分开                                                |
| `$^`  | 所有依赖文件的集合，使用空格分开。如果在依赖文件中有多个重复的文件，`$^` 会去除重复的依赖文件，只保留一份                |
| `$+`  | 和 `$^` 类似，但是当依赖文件中有多个重复的文件时**不去重**，保持原有顺序                              |
| `$*`  | 这个变量表示目标模式中 `%` 及其之前的部分。如果目标是 `test.a.c`，模式为 `%.a.c`，那么 `$*` 就是 `test` |

> [!tip] 最常用的三个
> 上述 7 个自动化变量中，最常用的三种是：**`$@`、`$<` 和 `$^`**，建议重点掌握。

### 4.2 使用示例

使用自动化变量来完成前面的 Makefile，最终的完整代码如下（示例代码3.4.4.1）：

```makefile
objects = main.o input.o calcu.o
main: $(objects)
	gcc -o $@ $^       # $@ = main, $^ = main.o input.o calcu.o

%.o: %.c
	gcc -c $< -o $@    # $< = 对应的 .c 文件, $@ = 对应的 .o 文件

clean:
	rm -f *.o main
```

**逐行解析：**

- 第3行：`$@` 代表目标 `main`，`$^` 代表所有依赖 `main.o input.o calcu.o`
- 第6行：`$<` 代表第一个依赖（即对应的 `.c` 文件），`$@` 代表目标（即对应的 `.o` 文件）
  - 当匹配 `main.o: main.c` 时，`$<` = `main.c`，`$@` = `main.o`，执行 `gcc -c main.c -o main.o`
  - 当匹配 `input.o: input.c` 时，`$<` = `input.c`，`$@` = `input.o`，执行 `gcc -c input.c -o input.o`

---

## 五、伪目标

Makefile 有一种特殊的目标——**伪目标**（Phony Target）。一般的，目标名都是要生成的文件，而伪目标不代表真正的目标文件，只是用来执行 `make` 命令时通过指定这个伪目标来执行其所在位置所定义的命令。

### 5.1 为什么需要伪目标

使用伪目标主要是为了避免 Makefile 中定义的**只执行命令的工作和工作目录下的实际文件出现名字冲突**。

有时候我们需要编写一个命令，但这个命令并不是用来创建文件的。比如前面的 `clean` 功能——删除编译过程中生成的中间文件和可执行文件：

```makefile
clean:
	rm *.o
	rm main
```

上述规则中并没有创建名为 `clean` 的文件的命令，因此工作目录下永远都不会有文件 `clean`。当我们输入 `make clean` 以后，后面的 `rm *.o` 和 `rm main` 总是会执行。

**但问题来了**：如果我们在工作目录下手动创建了一个名为 `clean` 的文件，那会怎样？当执行 `make clean` 的时候，因为这个文件已经存在，而且 `clean` 没有任何依赖文件，所以被认为已经是最新的，后面的 `rm` 命令也就不会被执行。这样一来，我们的清理功能就无法完成了。

### 5.2 声明伪目标

为了避免上述问题，我们可以将 `clean` 声明为伪目标。声明方式如下：

```makefile
.PHONY: clean
```

在 Makefile 中使用 `.PHONY` 关键字声明伪目标后，make 就不会检查是否存在同名的文件，每次执行该目标时都会无条件地执行其对应的命令。

我们使用伪目标来改写前面的 Makefile（示例代码3.4.5.1）：

```makefile
objects = main.o input.o calcu.o
main: $(objects)
	gcc -o main $(objects)

.PHONY: clean

%.o: %.c
	gcc -c $<

clean:
	rm *.o
	rm main
```

这样即使当前目录下存在名为 `clean` 的文件，`make clean` 也能正常执行清理操作。

---

## 六、条件判断

在 C 语言中通过条件判断语句来根据不同情况执行不同分支，Makefile 也支持条件判断。语法有两种：

### 6.1 语法格式

**格式一：ifeq / ifneq（判断两个参数是否相等/不等）**

```makefile
<条件关键字>
	<条件为真时执行的语句>
else
	<条件为假时执行的语句>
endif
```

**格式二：ifdef / ifndef（判断变量是否已定义）**

```makefile
ifdef <变量名>
	<条件为真时执行的语句>
else
	<条件为假时执行的语句>
endif
```

### 6.2 四种条件判断关键字

条件关键字有 4 个：`ifeq`、`ifneq`、`ifdef` 和 `ifndef`。这四个关键字其实分为两对：

| 关键字对 | 功能 | 说明 |
|---------|------|------|
| `ifeq` / `ifneq` | 判断两个参数是否相等/不等 | `ifeq` 用来判断是否相等，`ifneq` 用来判断是否不相等。如果不相等就为真 |
| `ifdef` / `ifndef` | 判断变量是否已定义 | `ifdef` 用来判断变量是否已经定义，`ifndef` 是 `ifdef` 的反义 |

#### ifeq 和 ifneq

用来比较两个参数是否相同：

```makefile
ifeq (<参数 1>, <参数 2>)
	参数 1 和参数 2 相同时执行的语句
else
	参数 1 和参数 2 不同时执行的语句
endif
```

**示例：**

```makefile
ifeq ($(CC), gcc)
	# 如果使用的是 gcc 编译器
	LIBS = -lm
else
	# 使用其他编译器
	LIBS = -lpthread
endif
```

#### ifdef 和 ifndef

`ifdef` 判断变量的值的非空，如果变量的值非空则表达式为真，否则为假。"变量名"同样可以是一个函数的返回值。`ifndef` 和 `ifdef` 的用法刚好相反。

```makefile
ifdef <变量名>
	变量有值时执行的语句
else
	变量为空时执行的语句
endif
```

**示例：**

```makefile
DEBUG = y

ifdef DEBUG
	CFLAGS = -Wall -g -DDEBUG
else
	CFLAGS = -Wall -O2
endif

main: main.o
	gcc $(CFLAGS) -o main main.o
```

当 `DEBUG` 被定义时，使用调试编译选项；未定义时使用优化编译选项。也可以通过命令行传入：`make DEBUG=y`。

---

## 七、Makefile 函数

Makefile 支持函数，类似 C 语言一样，Makefile 中的函数是**已经定义好的**，我们直接使用。make 支持的函数不算多，但是绝对够日常使用了。

### 7.1 函数调用格式

```makefile
$(函数名 参数集合)
```

或者

```makefile
${函数名 参数集合}
```

调用函数和使用变量一样，使用符号 `$` 来标识。参数之间使用逗号 `,` 隔开；函数名和参数之间以**空格**隔开。函数的调用以 `$` 开头。

### 7.2 常用函数

#### subst —— 字符串替换

```makefile
$(subst <被替换的字符串>,<替换为的字符串>,<目标字符串>)
```

**示例：**

```makefile
$(subst zzk,ZZK,I am zzk)    # 结果：I am ZZK
```

将字符串 `I am zzk` 中的所有 `zzk` 替换为 `ZZK`。

#### patsubst —— 模式替换（带通配符的替换）

```makefile
$(patsubst <匹配模式>,<替换模式>,<目标字符串>)
```

**示例：**

```makefile
$(patsubst %.c,%.o,a.c b.c c.c)    # 结果：a.o b.o c.o
```

将 `a.c b.c c.c` 中所有 `.c` 结尾的文件名替换为 `.o` 结尾。

#### strip —— 去除首尾空格

```makefile
$(strip <字符串>)
```

**示例：**

```makefile
$(strip a b  c )    # 结果：a b c
```

去除字符串首尾的空格，中间多个空格合并为一个。

#### findstring —— 查找子串

```makefile
$(findstring <查找的字符串>,<被查找的字符串>)
```

**示例：**

```makefile
$(findstring zzk,I am zzk)    # 结果：zzk（找到了）
$(findstring hello,I am zzk)  # 结果：空字符串（未找到）
```

#### filter / filter-out —— 过滤

```makefile
$(filter <模式>,<目标字符串>)        # 保留匹配模式的
$(filter-out <模式>,<目标字符串>)    # 排除匹配模式的
```

**示例：**

```makefile
$(filter %.c %.o,a.c b.h c.o d.s)    # 结果：a.c c.o（保留 .c 和 .o）
$(filter-out %.h %.s,a.c b.h c.o d.s)    # 结果：a.c c.o（排除 .h 和 .s）
```

#### sort —— 排序并去重

```makefile
$(sort <字符串列表>)
```

**示例：**

```makefile
$(sort banana apple cherry)    # 结果：apple cherry banana（按字母升序排列）
```

#### dir / notdir —— 取目录名 / 取文件名

```makefile
$(dir <文件路径>)        # 提取目录部分
$(notdir <文件路径>)     # 提取文件名部分
```

**示例：**

```makefile
$(dir src/main.c)        # 结果：src/
$(notdir src/main.c)     # 结果：main.c
```

#### wildcard —— 通配符展开

```makefile
$(wildcard <通配符模式>)
```

**示例：**

```makefile
$(wildcard *.c)    # 结果：当前目录下所有 .c 文件的列表
```

#### shell —— 执行 shell 命令

```makefile
$(shell <shell命令>)
```

**示例：**

```makefile
$(shell ls *.c)    # 执行 ls *.c，将返回结果作为字符串
```

> [!note] 更多函数
> 以上只列出了最常用的函数。其他函数（如 `realpath`、`abspath`、`foreach`、`call`、`origin` 等）可参考 [《跟我一起写 Makefile》](https://seisman.github.io/how-to-write-makefile/) 和 [GNU Make 手册](https://www.gnu.org/software/make/manual/)。

---

> [!note] 参考资源
> - 正点原子 Linux 教程
> - [GNU Make 手册](https://www.gnu.org/software/make/manual/)
> - [《跟我一起写 Makefile》](https://seisman.github.io/how-to-write-makefile/)
