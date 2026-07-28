---
tags:
  - Linux
  - Shell
status: 已完成
---

# Shell 脚本条件判断、函数与循环

Shell 脚本除了变量和简单命令外，还提供了 **条件判断**、**函数** 和 **循环** 三大编程结构，使脚本能处理复杂的逻辑流程。本篇是对 [[12shell脚本入门]] 中 `test` 命令和条件判断的扩展与深入。

---

## 一、条件判断

Shell 脚本支持多种条件判断方式。简单的逻辑可以用 `&&` 和 `||` 实现（参见 [[12shell脚本入门]]），但更复杂的场景需要使用 `if` 语句或 `case` 语句。

### 1.1 if 语句

```bash
if 条件判断 ; then
    # 条件成立时执行的代码
fi
```

> [!tip] `if` 和 `[` 之间必须有空格
> 写成 `if["$value" == "Y"]` 会报语法错误，正确写法是 `if [ "$value" == "Y" ]`。

### 1.2 if-else 语句

```bash
if 条件判断 ; then
    # 条件成立时执行的代码
else
    # 条件不成立时执行的代码
fi
```

**示例：**

```bash
#!/bin/bash
read -p "please input:" value

if [ "$value" == "Y" ] || [ "$value" == "y" ]; then
    echo "your input is Y"
    exit 0
else
    echo "your input is $value"
    exit 0
fi
```

### 1.3 if-elif-else 语句

当有多个判断条件时，使用 `elif`：

```bash
if 条件判断1 ; then
    # 条件1成立时执行
elif [ 条件判断2 ]; then
    # 条件2成立时执行
else
    # 所有条件都不成立时执行
fi
```

**示例：**

```bash
#!/bin/bash
read -p "please input:" value

if [ "$value" == "Y" ] || [ "$value" == "y" ]; then
    echo "your input is Y"
    exit 0
elif [ "$value" == "N" ] || [ "$value" == "n" ]; then
    echo "your input is N"
    exit 0
else
    echo "error"
fi
```

### 1.4 case 语句

`case` 语句适合对**单个变量**进行多值匹配，类似于 C 语言的 `switch-case`：

```bash
case $变量 in
    "值1")
        程序段
        ;;          # 每个分支必须以 ;; 结尾
    "值2")
        程序段
        ;;
    *)              # * 表示默认匹配（类似 default）
        程序段
        ;;
esac
```

**示例：**

```bash
#!/bin/bash

case $1 in
    "a")
        echo "param is a"
        ;;
    "b")
        echo "param is b"
        ;;
    *)
        echo "error"
        ;;
esac
```

> [!warning] `case` 的注意事项
> 1. 每个分支必须以 `;;` 结尾，表示该分支结束
> 2. `esac` 是 `case` 的反写，作为整个语句的结束
> 3. `*` 作为通配符放在最后，匹配所有未列出的值

### 1.5 条件判断方式对比

| 方式 | 适用场景 | 示例 |
|------|----------|------|
| `&&` / `\|\|` | 简单的二选一逻辑 | `test -f file && echo "存在"` |
| `if` | 需要执行多条命令的分支逻辑 | `if [ -f file ]; then ... fi` |
| `case` | 单变量的多值匹配 | `case $1 in "a") ... ;;` |

---

## 二、函数

Shell 脚本支持函数定义，用于将重复的代码封装为可复用的模块。

### 2.1 函数定义与调用

```bash
function 函数名() {
    # 函数代码段
}
```

> [!note] `function` 关键字和 `()` 可以省略
> 以下写法都是合法的：
> - `function fname { ... }`
> - `fname() { ... }`
> - `function fname() { ... }`

### 2.2 函数参数

函数内部通过 `$1`、`$2`……来访问参数，与脚本参数用法相同：

```bash
#!/bin/bash

printf(){
    echo "param 1:$1"
    echo "param 2:$2"
}

printf a b
# 输出：
# param 1:a
# param 2:b
```

### 2.3 完整示例：结合 case 调用函数

```bash
#!/bin/bash

function help(){
    echo "help"
}

function close(){
    echo "close"
}

case $1 in
    "-h")
        help
        ;;
    "-c")
        close
        ;;
    *)
        echo "unknown option"
        ;;
esac
```

执行效果：

```bash
$ ./script.sh -h
help
$ ./script.sh -c
close
$ ./script.sh -x
unknown option
```

---

## 三、循环

Shell 脚本提供三种循环结构：`while`、`until` 和 `for`。

### 3.1 while 循环

当**条件成立**时持续循环，条件不成立后退出：

```bash
while [ 条件 ]
do
    # 循环代码段
done
```

**示例：持续输入直到输入 "close"**

```bash
#!/bin/bash

while [ "$value" != "close" ]
do
    read -p "please input str:" value
done

echo "stop"
```

### 3.2 until 循环

与 `while` 相反——当**条件不成立**时循环，条件成立后退出：

```bash
until [ 条件 ]
do
    # 循环代码段
done
```

### 3.3 for 循环（列表形式）

遍历给定的值列表：

```bash
for 变量 in 值1 值2 值3 ...
do
    # 循环代码段
done
```

**示例：**

```bash
#!/bin/bash

for name in zzk1 zzk2 zzk3
do
    echo "your name:$name"
done
# 输出：
# your name:zzk1
# your name:zzk2
# your name:zzk3
```

### 3.4 for 循环（数值形式）

适用于已知循环次数的场景，语法类似 C 语言：

```bash
for((初始值; 限制值; 执行步长))
do
    # 循环代码段
done
```

**示例：求 1 到 N 的累加和**

```bash
#!/bin/bash

read -p "please input count:" count

total=0
for((i=0; i<=count; i=i+1))
do
    total=$(($total+$i))
done

echo "1+2+3+.....+$count=$total"
```

### 3.5 循环方式对比

| 循环方式 | 适用场景 | 特点 |
|----------|----------|------|
| `while [ 条件 ]` | 条件满足时循环 | 先判断条件，再执行 |
| `until [ 条件 ]` | 条件不满足时循环 | 与 `while` 相反 |
| `for var in 列表` | 遍历已知的值集合 | 逐个取出列表中的值 |
| `for((初始; 条件; 步长))` | 已知循环次数的数值处理 | 类似 C 语言的 for 循环 |

---

## 四、综合示例

以下脚本综合运用了条件判断、函数和循环：

```bash
#!/bin/bash

# 定义函数
function add(){
    local total=0
    for((i=1; i<=$1; i=i+1))
    do
        total=$(($total+$i))
    done
    echo "1+2+3+.....+$1=$total"
}

# 根据参数选择操作
case $1 in
    "-h")
        echo "Usage: $0 <number>"
        echo "Calculate sum from 1 to <number>"
        ;;
    "")
        read -p "please input count:" count
        add $count
        ;;
    *)
        add $1
        ;;
esac
```

运行效果：

```bash
$ ./calc.sh -h
Usage: ./calc.sh <number>
Calculate sum from 1 to <number>

$ ./calc.sh 5
1+2+3+.....+5=15
```

---

> [!note] 参考资源
> - 正点原子 Linux 教程
> - [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/)
