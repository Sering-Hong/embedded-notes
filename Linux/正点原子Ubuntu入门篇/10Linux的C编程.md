---
tags:
  - Linux
  - C语言
  - gcc
  - Makefile
status: 已完成
---

# Linux 下的 C 编程

Linux 环境下进行 C 编程的核心流程：**编写 → 编译 → 运行**。主要涉及两个工具：**gcc 编译器**和 **make 构建工具**。

---

## 一、编写 C 程序

使用 Vim（或 VS Code）编写 C 源文件。建议先配置 Vim 的基本设置：

```bash
sudo vi /etc/vim/vimrc
```

在配置文件中添加以下常用设置：

```vim
set tabstop=4          " 一个 Tab 等于 4 个空格
set shiftwidth=4       " 自动缩进宽度为 4
set nu                 " 显示行号
set autoindent         " 自动缩进
set cindent            " C 语言缩进风格
```

> **提示：** 修改全局 vimrc 需要 `sudo` 权限。也可以在用户主目录下创建 `~/.vimrc` 进行个人配置，不需要 root 权限。

---

## 二、gcc 编译器

### 2.1 gcc 简介

`gcc`（GNU Compiler Collection）是 Linux 下最常用的 C 编译器。一个完整的 C 程序编译过程分为四个阶段：

```
源文件(.c) → 预处理 → 编译 → 汇编 → 链接 → 可执行文件
```

| 阶段 | 说明 | gcc 选项 |
|------|------|----------|
| **预处理** | 展开宏定义、处理 `#include`、删除注释 | `-E` |
| **编译** | 将预处理后的代码翻译为汇编语言 | `-S` |
| **汇编** | 将汇编代码转换为目标文件（机器码） | `-c` |
| **链接** | 将目标文件链接为可执行文件 | 无特殊选项（默认） |

### 2.2 常用编译方式

```bash
# 最简单：一步编译（源文件 → 可执行文件）
gcc main.c
# 输出默认为 a.out

# 指定输出文件名（最常用）
gcc main.c -o main

# 只编译不链接（生成目标文件 .o）
gcc -c main.c
# 输出 main.o

# 多个源文件编译
gcc main.c input.c calcu.c -o main

# 分步编译再链接（大型项目推荐）
gcc -c main.c        # 生成 main.o
gcc -c input.c       # 生成 input.o
gcc -c calcu.c       # 生成 calcu.o
gcc main.o input.o calcu.o -o main   # 链接所有目标文件
```

### 2.3 常用编译选项

| 选项 | 说明 | 示例 |
|------|------|------|
| `-o <file>` | 指定输出文件名 | `gcc -o main main.c` |
| `-c` | 只编译不链接，生成 `.o` 目标文件 | `gcc -c main.c` |
| `-g` | 生成调试信息（用于 gdb 调试） | `gcc -g main.c -o main` |
| `-O0` | 不优化（调试时推荐，编译最快） | `gcc -O0 main.c -o main` |
| `-O2` | 优化等级 2（发布版本常用） | `gcc -O2 main.c -o main` |
| `-Wall` | 开启所有警告信息（**强烈推荐**） | `gcc -Wall main.c -o main` |
| `-Werror` | 将所有警告视为错误 | `gcc -Wall -Werror main.c -o main` |
| `-I <dir>` | 添加头文件搜索路径 | `gcc -I./include main.c` |
| `-L <dir>` | 添加库文件搜索路径 | `gcc -L./lib main.c` |
| `-l<lib>` | 链接指定库 | `gcc main.c -lm`（链接数学库） |
| `-E` | 只进行预处理，输出到标准输出 | `gcc -E main.c` |
| `-S` | 编译到汇编阶段，生成 `.s` 文件 | `gcc -S main.c` |
| `-v` | 显示编译过程的详细信息 | `gcc -v main.c` |
| `-std=c99` | 指定 C 语言标准 | `gcc -std=c99 main.c` |

> **推荐的开发编译命令：**
> ```bash
> gcc -Wall -g main.c input.c calcu.c -o main
> ```
> 开启所有警告 + 生成调试信息，方便开发阶段排查问题。

### 2.4 查看编译过程

```bash
# 显示详细编译步骤（查看 gcc 实际执行了什么）
gcc -v main.c -o main

# 只预处理（查看宏展开和头文件包含的结果）
gcc -E main.c -o main.i

# 查看生成的汇编代码
gcc -S main.c -o main.s

# 查看目标文件信息
file main.o           # 查看文件类型
objdump -d main.o     # 反汇编查看机器码
```

---

## 三、make 工具与 Makefile

### 3.1 为什么需要 Makefile

当项目包含**多个源文件**时，每次都手动输入完整的 gcc 命令非常繁琐：

```bash
# 没有 make 时，每次编译都要输入：
gcc main.c input.c calcu.c -o main

# 或者分步编译：
gcc -c main.c
gcc -c input.c
gcc -c calcu.c
gcc main.o input.o calcu.o -o main
```

**make** 工具可以读取 Makefile 中的编译规则，**自动完成编译**，并且只会重新编译被修改的文件。

| 概念 | 说明 |
|------|------|
| **make** | 一个构建工具，根据 Makefile 中的规则自动执行编译 |
| **Makefile** | make 使用的配置文件，定义了编译规则（哪些文件怎么编译、怎么链接） |

### 3.2 Makefile 基本语法

```makefile
# 目标：依赖
#	命令（必须以 Tab 开头，不能用空格）

目标: 依赖1 依赖2 ...
	命令
```

> **核心规则：** 目标文件比依赖文件旧（或依赖不存在）时，就执行命令来重建目标。

### 3.3 完整示例

假设项目结构：

```
project/
├── main.c        # 主程序
├── input.c       # 输入模块
├── input.h       # 输入模块头文件
├── calcu.c       # 计算模块
└── calcu.h       # 计算模块头文件
```

**Makefile 内容：**

```makefile
# 最终目标：生成 main 可执行文件
main: main.o input.o calcu.o
	gcc main.o input.o calcu.o -o main

# 各源文件的编译规则
main.o: main.c
	gcc -c main.c

input.o: input.c input.h
	gcc -c input.c

calcu.o: calcu.c calcu.h
	gcc -c calcu.c

# 清理中间文件和可执行程序
clean:
	rm *.o
	rm main
```

**使用方法：**

```bash
# 编译项目
make

# 清理编译产物
make clean

# 推荐的开发流程
make clean    # 1. 清理旧的编译缓存（修改头文件后尤其重要）
make          # 2. 一键编译，检查是否有 warning 或 error
./main        # 3. 运行程序，验证功能
```

### 3.4 进阶 Makefile

```makefile
# 定义变量（避免重复书写）
CC = gcc
CFLAGS = -Wall -g
OBJS = main.o input.o calcu.o

# 最终目标
main: $(OBJS)
	$(CC) $(OBJS) -o main

# 模式规则：任意 .c 编译为 .o
%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

# 清理
clean:
	rm -f *.o main
```

**变量说明：**

| 变量 | 含义 |
|------|------|
| `CC` | 编译器名称 |
| `CFLAGS` | 编译选项（如警告、调试信息、优化等级） |
| `OBJS` | 所有目标文件列表 |
| `$@` | 当前规则的目标文件 |
| `$<` | 第一个依赖文件 |
| `$^` | 所有依赖文件 |

### 3.5 自动推导规则

make 内置了**隐含规则**，可以自动将 `.c` 编译为 `.o`，因此上面的 Makefile 可以简化为：

```makefile
CC = gcc
CFLAGS = -Wall -g
OBJS = main.o input.o calcu.o

main: $(OBJS)
	$(CC) $(OBJS) -o main

clean:
	rm -f *.o main
```

> make 会自动推导：`main.o` 依赖 `main.c`，所以执行 `gcc -c main.c`。无需手动写每条编译规则。

---

## 四、Vim 编写 Makefile 的注意事项

在 Vim 中编辑 Makefile 时，必须注意缩进：

| 缩进方式 | 是否正确 | 说明 |
|----------|----------|------|
| **Tab 缩进** | ✅ 正确 | Makefile 的命令行**必须以 Tab 开头** |
| **空格缩进** | ❌ 错误 | 会报错：`*** missing separator. Stop.` |

**Vim 中的正确操作：**

1. 用 `vi Makefile` 打开文件
2. 在命令行模式下输入 `:set noexpandtab`，确保 Tab 不会被自动转换为空格
3. 写命令行时，回车后**直接按 Tab 键**再输入命令，不要按退格键删除 Vim 自动缩进的空白

> **提示：** 如果遇到 `missing separator` 错误，99% 是因为空格代替了 Tab。可以用 `:set list` 显示隐藏字符，Tab 显示为 `^I`，空格显示为空格。

---

## 五、gcc 与 Makefile 对比

| 对比项 | 直接使用 gcc | 使用 Makefile |
|--------|-------------|---------------|
| 适用场景 | 单文件、快速测试 | 多文件、长期项目 |
| 编译效率 | 每次全部重新编译 | **只编译修改过的文件** |
| 命令复杂度 | 文件多时命令很长 | `make` 一键完成 |
| 可维护性 | 差（需记住完整命令） | 好（规则写在文件中） |
| 自动化 | 无法自动化 | 支持清理、安装等自动化操作 |

---

> [!note] 参考资源
> - 正点原子Linux教程
> - [GNU Make 手册](https://www.gnu.org/software/make/manual/)
> - [GCC 官方文档](https://gcc.gnu.org/onlinedocs/)
