---
tags:
  - Linux
  - Shell
status: 已完成
---

# Shell 脚本入门

Shell 脚本就是将多条命令写入一个文件，然后一次性执行——类似 Windows 的批处理文件（`.bat`）。在终端中逐条输入命令虽然可行，但面对重复性操作时效率极低，Shell 脚本正是解决这一问题的工具。

Shell 脚本还提供数组、循环、条件判断等编程能力。对于嵌入式开发人员来说，掌握最基础的部分即可满足日常需求。

---

## 一、脚本的基本写法

### 1.1 文件规范

- Shell 脚本是纯文本文件，扩展名为 `.sh`
- 命令从上到下、逐行执行
- **第一行**必须指定解释器：

```bash
#!/bin/bash
```

> [!tip] 为什么用 `#!/bin/bash`
> `#!` 叫作 **shebang**（或 hashbang），告诉系统用哪个解释器来执行此脚本。`/bin/bash` 是大多数 Linux 发行版默认的 shell。

### 1.2 编写与执行

```bash
# 1. 创建脚本文件
vim hello.sh

# 2. 编写内容后，添加执行权限
chmod +x hello.sh

# 3. 执行脚本（三种方式）
./hello.sh          # 方式一：直接运行（需要执行权限）bash hello.sh       # 方式二：用 bash 解释器执行（不需要执行权限）
source hello.sh     # 方式三：在当前 shell 中执行（环境变量会保留）
```

> [!warning] `./hello.sh` 和 `bash hello.sh` 的区别
> `./hello.sh` 会启动一个**子 shell** 来执行脚本，脚本中修改的环境变量不会影响当前终端。`source hello.sh` 则在**当前 shell** 中执行，环境变量会保留。

---

## 二、echo 与 read

### 2.1 echo —— 输出文本

`echo` 用于在终端输出文本或变量值：

```bash
echo "Hello, World!"       # 输出字符串
echo $PATH                 # 输出环境变量
echo -e "Line1\nLine2"    # 启用转义字符（\n 换行）
```

### 2.2 read —— 从键盘读取输入

`read` 用于从标准输入读取一行数据并赋值给变量：

```bash
read -p "请输入姓名: " name
echo "你好, $name"
```

**`read` 常用选项：**

| 选项 | 说明 |
|------|------|
| `-p "提示"` | 显示提示信息 |
| `-s` | 静默输入（不显示内容，适合密码） |
| `-n 数字` | 限制输入的最大字符数 |
| `-t 秒数` | 设置超时时间 |

---

## 三、变量

### 3.1 定义与使用

```bash
# 定义变量（等号两边不能有空格！）
name="Alice"
age=25

# 使用变量（加 $ 符号）
echo "Name: $name, Age: $age"
echo "Name: ${name}, Age: ${age}"   # 用花括号更明确
```

> [!warning] 定义变量时等号两边不能有空格
> `name = "Alice"` 是**错误**的写法，shell 会把 `name` 当作命令名。正确写法：`name="Alice"`。

### 3.2 特殊变量

| 变量 | 说明 | 示例 |
|------|------|------|
| `$0` | 脚本文件名本身 | `./hello.sh` |
| `$1` ~ `$n` | 第 1 到第 n 个参数 | `./hello.sh arg1 arg2` 中 `$1=arg1` |
| `$#` | 传入参数的**个数** | 传入 3 个参数则 `$#=3` |
| `$@` | 所有参数（作为独立字符串） | `"arg1" "arg2" "arg3"` |
| `$*` | 所有参数（作为单个字符串） | `"arg1 arg2 arg3"` |
| `$?` | 上一条命令的**返回值**（0 表示成功） | 判断命令是否执行成功 |

**示例：**

```bash
#!/bin/bash
echo "脚本名称: $0"
echo "第一个参数: $1"
echo "第二个参数: $2"
echo "参数个数: $#"
echo "所有参数: $@"
```

执行结果：

```bash
$ ./hello.sh foo bar
脚本名称: ./hello.sh
第一个参数: foo
第二个参数: bar
参数个数: 2
所有参数: foo bar
```

---

## 四、数值运算

Shell **仅支持整数运算**，使用 `$((表达式))` 进行计算：

```bash
#!/bin/bash
echo "请输入两个整数:"
read -p "第一个数: " first
read -p "第二个数: " second

total=$(($first + $second))
diff=$(($first - $second))
mul=$(($first * $second))

echo "$first + $second = $total"
echo "$first - $second = $diff"
echo "$first * $second = $mul"
```

> [!note] `$(( ))` 的含义
> `$(( ))` 告诉 Bash："这里要进行数学运算并返回结果"。`$first` 和 `$second` 是取出变量中的值参与运算。

**更多运算写法：**

```bash
a=$((1 + 2))       # 基本运算
a=$((a + 1))       # 自增
a=$((a % 3))       # 取余
```

---

## 五、test 命令与条件判断

### 5.1 test 命令

`test` 命令用于检查文件属性、数值比较和字符串比较：

```bash
# 文件测试
test -e filename     # 文件是否存在
test -f filename     # 是否为普通文件
test -d filename     # 是否为目录
test -r filename     # 是否可读
test -w filename     # 是否可写
test -x filename     # 是否可执行
```

**示例：**

```bash
#!/bin/bash
echo "请输入文件名:"
read -p "文件名: " filename
test -e $filename && echo "$filename 存在" || echo "$filename 不存在"
```

**字符串比较：**

```bash
#!/bin/bash
echo "请输入两个字符串:"
read -p "第一个: " str1
read -p "第二个: " str2
test "$str1" == "$str2" && echo "相同" || echo "不同"
```

### 5.2 && 和 || 组合判断

| 写法 | 说明 |
|------|------|
| `cmd1 && cmd2` | `cmd1` 成功才执行 `cmd2`（逻辑与） |
| `cmd1 \|\| cmd2` | `cmd1` 失败才执行 `cmd2`（逻辑或） |

```bash
# 示例：文件存在则输出提示，不存在则报错
test -e myfile.txt && echo "文件存在" || echo "文件不存在"
```

### 5.3 中括号 [ ] 判断符

`[ ]` 是 `test` 的简写形式，用法相同，但**括号内部两侧必须有空格**：

```bash
#!/bin/bash
read -p "请输入两个字符串:" str1 str2
[ "$str1" == "$str2" ] && echo "相同" || echo "不同"
```

> [!warning] `[ ]` 的空格要求
> `[` 后面和 `]` 前面都**必须有空格**，否则会报语法错误。例如 `[ -f file ]` 是正确的，`[-f file]` 是错误的。

### 5.4 常用判断条件一览

| 类型 | 表达式 | 说明 |
|------|--------|------|
| **文件** | `-e 文件` | 文件是否存在 |
| | `-f 文件` | 是否为普通文件 |
| | `-d 文件` | 是否为目录 |
| | `-s 文件` | 文件是否存在且大小大于 0 |
| **字符串** | `str1 == str2` | 字符串相等 |
| | `str1 != str2` | 字符串不相等 |
| | `-z str` | 字符串为空（长度为 0） |
| | `-n str` | 字符串非空 |
| **数值** | `num1 -eq num2` | 等于（equal） |
| | `num1 -ne num2` | 不等于（not equal） |
| | `num1 -gt num2` | 大于（greater than） |
| | `num1 -lt num2` | 小于（less than） |
| | `num1 -ge num2` | 大于等于（greater or equal） |
| | `num1 -le num2` | 小于等于（less or equal） |

---

## 六、完整示例

### 示例 1：两数相加

```bash
#!/bin/bash
echo "请输入两个整数:"
read -p "第一个数: " first
read -p "第二个数: " second
total=$(($first + $second))
echo "$first + $second = $total"
```

### 示例 2：判断文件是否存在

```bash
#!/bin/bash
echo "请输入文件名:"
read -p "文件名: " filename
test -e $filename && echo "$filename 存在" || echo "$filename 不存在"
```

### 示例 3：比较两个字符串

```bash
#!/bin/bash
echo "请输入两个字符串:"
read -p "第一个: " str1
read -p "第二个: " str2
[ "$str1" == "$str2" ] && echo "相同" || echo "不同"
```

### 示例 4：显示脚本参数信息

```bash
#!/bin/bash
echo "脚本名称: $0"
echo "参数个数: $#"
echo "所有参数: $@"
echo "第一个参数: $1"
echo "第二个参数: $2"
```

---

> [!note] 参考资源
> - 正点原子 Linux 教程
> - [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/)
