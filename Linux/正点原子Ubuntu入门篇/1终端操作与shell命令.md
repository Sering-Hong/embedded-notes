---
tags:
  - Linux
  - Shell
  - Ubuntu
status: 已完成
---

# 终端操作与Shell命令

## 文件系统导航

### pwd - 显示当前路径

**作用**：显示当前工作目录的完整路径。

**常用场景**：
- 不确定当前在哪个目录时使用
- 编写脚本时记录当前路径

```bash
# 基础用法
pwd
# 输出：/home/username

# 脚本中使用
current_dir=$(pwd)
echo "当前在：$current_dir"
```

---

### ls - 列出目录内容

**作用**：显示目录下的文件和文件夹列表。

**常用参数详解**：

| 参数 | 说明 | 示例效果 |
|------|------|---------|
| 无参数 | 显示非隐藏文件 | `file1.txt file2.txt` |
| `-a` | 显示所有文件（含隐藏文件，以.开头的） | `.bashrc .profile file.txt` |
| `-l` | 长格式显示（权限、所有者、大小、时间） | 详细的文件属性 |
| `-la` 或 `-al` | 组合使用：显示所有文件的详细信息 | 最常用组合 |
| `-h` | 人性化显示文件大小（KB/MB/GB） | `4.0K 1.2M 2.3G` |
| `-R` | 递归显示子目录内容 | 多层目录结构 |
| `-t` | 按修改时间排序（最新的在前） | 时间线排列 |
| `-r` | 反向排序 | 配合-t使用，最旧的在前 |
| `-S` | 按文件大小排序 | 大文件在前 |
| `-1` | 每行只显示一个文件 | 便于脚本处理 |

**实际使用场景**：

```bash
# 场景1：查看当前目录所有文件（包括隐藏文件）
ls -a
# 输出：. .. .bashrc .cache file1.txt

# 场景2：查看文件详细信息（最常用）
ls -al
# 输出示例：
# drwxr-xr-x 5 user group 4096 Jan 15 10:30 .
# -rw-r--r-- 1 user group  220 Jan 15 09:00 .bashrc
# -rw-r--r-- 1 user group 1024 Jan 15 10:30 file1.txt

# 场景3：查看文件大小（人性化显示）
ls -lah
# 输出示例：
# drwxr-xr-x 5 user group 4.0K Jan 15 10:30 .
# -rw-r--r-- 1 user group  220 Jan 15 09:00 .bashrc
# -rw-r--r-- 1 user group 1.2M Jan 15 10:30 large_file.zip

# 场景4：按修改时间排序（最新文件在前）
ls -lt
# 用途：快速找到最近修改的文件

# 场景5：查看子目录及其内容（递归）
ls -R /var/log
# 输出示例：
# /var/log:
# apt  dpkg.log  syslog
#
# /var/log/apt:
# history.log  term.log

# 场景6：只查看目录（不查看文件内容）
ls -d */
# 输出：Documents/  Downloads/  Music/

# 场景7：查找大文件（结合grep过滤）
ls -lhS | head -n 10
# 显示当前目录最大的10个文件

# 场景8：查看特定类型的文件
ls *.txt
ls *.log

# 场景9：查看inode信息（文件系统索引号）
ls -i
# 输出：123456 file1.txt  123457 file2.txt
```

**输出格式解读**（`-l` 参数）：
```
-rw-r--r-- 1 user group 1024 Jan 15 10:30 file1.txt
│          │ │     │      │    │            │
│          │ │     │      │    │            └── 文件名
│          │ │     │      │    └── 修改时间
│          │ │     │      └── 文件大小（字节）
│          │ │     └── 所属组
│          │ └── 所有者
│          └── 硬链接数
└── 文件类型和权限（-:文件 d:目录 l:链接）
```

---

### cd - 切换目录

**作用**：切换当前工作目录。

**常用用法详解**：

```bash
# 基础切换
cd /path/to/directory    # 切换到绝对路径
cd relative/path        # 切换到相对路径

# 特殊路径
cd /                    # 进入根目录
cd ~                    # 进入用户主目录（等同于 cd $HOME）
cd                      # 不加参数，默认进入用户主目录
cd ..                   # 返回上级目录
cd ../..                # 返回上两级目录
cd -                    # 返回上一次所在的目录（非常实用）

# 相对路径
cd ./subdir             # 进入当前目录下的子目录
cd ../other             # 进入上级目录的other文件夹

# 进入用户主目录下的特定目录
cd ~/Documents          # 进入文档目录
cd ~/Downloads          # 进入下载目录
cd ~/Projects           # 进入项目目录

# 使用环境变量
cd $HOME                # 使用HOME变量
cd $PWD                 # 使用当前目录变量

# 在脚本中使用
cd "$(dirname "$0")"    # 切换到脚本所在目录
```

**实用技巧**：
- `cd -` 非常常用，可以在两个目录之间快速切换
- 使用 `pushd` 和 `popd` 可以管理目录栈

---

## 文件与目录操作

### touch - 创建文件

**作用**：创建空文件，或更新已有文件的时间戳。

**使用场景**：

```bash
# 场景1：创建新文件
touch newfile.txt
touch /tmp/temp_file.log

# 场景2：批量创建多个文件
touch file1.txt file2.txt file3.txt
touch {a,b,c,d}.txt         # 使用大括号展开创建 a.txt b.txt c.txt d.txt
touch file_{1..10}.txt      # 创建 file_1.txt 到 file_10.txt

# 场景3：更新文件时间戳（文件不存在则创建）
touch existing_file.txt     # 将文件的访问和修改时间更新为当前时间

# 场景4：只更新访问时间或修改时间
touch -a file.txt           # 只更新访问时间（access time）
touch -m file.txt           # 只更新修改时间（modify time）

# 场景5：指定时间
touch -t 202401151200 file.txt    # 设置为2024年1月15日12:00
touch -d "2024-01-15 12:00:00" file.txt  # 另一种时间格式

# 场景6：创建特定权限的文件
touch -m --reference=ref_file.txt new_file.txt  # 使用ref_file的时间戳
```

---

### mkdir - 创建目录

**作用**：创建新目录。

**常用参数**：

| 参数 | 说明 | 使用场景 |
|------|------|---------|
| 无参数 | 创建单个目录 | `mkdir newdir` |
| `-p` | 递归创建（父目录不存在时自动创建） | 创建多级目录 |
| `-m` | 创建时指定权限 | 创建特定权限的目录 |
| `-v` | 显示创建过程 | 调试或确认 |

**使用场景详解**：

```bash
# 场景1：创建单个目录
mkdir project

# 场景2：创建多级目录（最常用 -p 参数）
mkdir -p project/src/main/java/com/example
# 一次性创建所有父目录，如果父目录已存在不会报错

# 场景3：创建多个同级目录
mkdir dir1 dir2 dir3
mkdir -p {src,test,docs}    # 使用大括号展开

# 场景4：创建带权限的目录
mkdir -m 755 public_dir      # rwxr-xr-x（所有者完全控制，其他人只读和执行）
mkdir -m 700 private_dir     # rwx------（只有所有者可访问）

# 场景5：显示创建过程
mkdir -pv /tmp/test/{a,b,c}
# 输出：
# mkdir: created directory '/tmp/test'
# mkdir: created directory '/tmp/test/a'
# mkdir: created directory '/tmp/test/b'
# mkdir: created directory '/tmp/test/c'

# 场景6：批量创建目录（使用循环）
for i in {1..10}; do mkdir -p "dir_$i"; done
```

---

### rmdir - 删除空目录

**作用**：删除空目录（目录内不能有任何文件或子目录）。

**使用场景**：

```bash
# 场景1：删除空目录
rmdir empty_dir

# 场景2：删除多个空目录
rmdir dir1 dir2 dir3

# 场景3：递归删除空目录（父目录也是空的）
rmdir -p a/b/c
# 如果 a/b/c 是空的，会依次删除 c → b → a

# 注意：如果目录不为空，会报错
rmdir non_empty_dir
# 输出：rmdir: failed to remove 'non_empty_dir': Directory not empty
# 此时需要用 rm -r
```

---

### rm - 删除文件和目录

**作用**：删除文件或目录（**危险命令，删除后无法恢复**）。

**常用参数**：

| 参数    | 说明              | 使用场景    |
| ----- | --------------- | ------- |
| 无参数   | 删除文件（会提示确认）     | 删除单个文件  |
| `-f`  | 强制删除，不提示确认      | 脚本中使用   |
| `-r`  | 递归删除（删除目录及其内容）  | 删除整个目录  |
| `-rf` | 递归强制删除（**最危险**） | 删除整个目录树 |
| `-i`  | 删除前逐一询问确认       | 安全删除    |
| `-v`  | 显示删除过程          | 调试确认    |

**使用场景详解**：

```bash
# 场景1：删除单个文件（会提示确认）
rm file.txt
# 输出：rm: remove regular file 'file.txt'?

# 场景2：强制删除文件（不提示）
rm -f file.txt
rm -f *.log                   # 删除所有日志文件

# 场景3：删除目录及其所有内容
rm -r directory/
rm -r project/                # 删除整个项目目录

# 场景4：强制递归删除（**最危险，慎用**）
rm -rf /tmp/cache/*           # 删除缓存目录下所有内容
rm -rf build/                 # 删除构建目录

# ⚠️ 危险操作（绝对不要执行）：
# rm -rf /                    # 删除整个系统
# rm -rf ~                    # 删除用户主目录
# rm -rf *                    # 删除当前目录所有内容

# 场景5：交互式删除（逐一确认）
rm -ri old_files/*
# 会逐个询问是否删除

# 场景6：显示删除过程
rm -rv temp/
# 输出：
# removed 'temp/file1.txt'
# removed 'temp/file2.txt'
# removed directory 'temp'

# 场景7：删除特定类型的文件
rm *.tmp                      # 删除所有临时文件
rm -f *.bak *.swp             # 删除备份文件和交换文件

# 场景8：删除以 - 开头的文件（需要特殊处理）
rm ./-filename.txt             # 使用 ./ 前缀
rm -- -filename.txt            # 使用 -- 选项终止符

# 安全建议：
# 1. 重要文件删除前先备份
# 2. 使用 rm 时先用 ls 确认要删除的文件
# 3. 避免使用 rm -rf，特别是配合通配符
```

---

### cp - 复制文件和目录

**作用**：复制文件或目录。

**常用参数**：

| 参数 | 说明 | 使用场景 |
|------|------|---------|
| 无参数 | 复制文件 | `cp file1 file2` |
| `-r` | 递归复制（复制目录） | 复制整个目录 |
| `-f` | 强制覆盖（不提示） | 脚本中使用 |
| `-i` | 覆盖前询问确认 | 安全复制 |
| `-v` | 显示复制过程 | 调试确认 |
| `-p` | 保留文件属性（时间、权限等） | 备份时使用 |
| `-a` | 归档模式（等同于 `-rPp`） | 完整备份 |
| `-u` | 只在源文件比目标新时才复制 | 增量备份 |
| `-n` | 不覆盖已有文件 | 批量复制 |

**使用场景详解**：

```bash
# 场景1：复制文件
cp source.txt dest.txt
cp source.txt /home/user/backup.txt    # 指定目标路径

# 场景2：复制文件到目录
cp file.txt /tmp/                      # 文件复制到目录下
cp file.txt /tmp/new_name.txt          # 复制并重命名

# 场景3：复制目录（必须使用 -r 参数）
cp -r source_dir/ dest_dir/
cp -r project/ /backup/project_$(date +%Y%m%d)   # 带日期的备份

# 场景4：复制多个文件到目录
cp file1.txt file2.txt file3.txt /backup/
cp *.txt /backup/                      # 使用通配符

# 场景5：复制时保留所有属性（备份常用）
cp -a source/ dest/
# -a 参数等同于 -dR --preserve=all
# 保留：链接、文件属性、时间戳、权限、所有者等

# 场景6：增量复制（只复制更新的文件）
cp -ru /source/ /dest/
# 只有当源文件比目标文件新时才复制

# 场景7：交互式复制（覆盖前询问）
cp -i important.txt /backup/
# 如果目标已存在，会询问是否覆盖

# 场景8：显示复制过程
cp -v *.jpg /photos/
# 输出：
# 'photo1.jpg' -> '/photos/photo1.jpg'
# 'photo2.jpg' -> '/photos/photo2.jpg'

# 场景9：复制并创建符号链接（不复制实际内容）
cp -s source.txt link_name.txt

# 场景10：复制符号链接本身（不跟随链接）
cp -P original_link.txt new_link.txt

# 场景11：复制隐藏文件
cp -a .* /backup/                   # 复制所有隐藏文件

# 实际工作示例：
# 备份配置文件
cp -a /etc/nginx/nginx.conf /backup/nginx.conf.bak

# 批量复制文件类型
cp /path/to/source/*.jpg /destination/

# 保留目录结构复制
cp -r --parents src/main/java /backup/
```

---

### mv - 移动和重命名

**作用**：移动文件/目录，或重命名。

**常用参数**：

| 参数 | 说明 | 使用场景 |
|------|------|---------|
| 无参数 | 移动文件 | `mv file1 dir/` |
| `-f` | 强制覆盖（不提示） | 脚本中使用 |
| `-i` | 覆盖前询问确认 | 安全移动 |
| `-v` | 显示移动过程 | 调试确认 |
| `-n` | 不覆盖已有文件 | 批量移动 |
| `-u` | 只在源比目标新时移动 | 增量移动 |

**使用场景详解**：

```bash
# 场景1：移动文件
mv file.txt /home/user/
mv file.txt /home/user/new_name.txt    # 移动并重命名

# 场景2：重命名文件（最常用）
mv old_name.txt new_name.txt
mv photo_001.jpg vacation_photo.jpg

# 场景3：移动目录
mv source_dir/ /home/user/
mv dir1/ dir2/                         # 移动到目标目录（如果dir2不存在则重命名）

# 场景4：批量移动
mv *.txt /text_files/
mv file1.txt file2.txt file3.txt /backup/

# 场景5：移动并重命名（保持原名）
mv /path/to/file.txt /path/to/dest/    # 文件移到dest目录下，文件名不变

# 场景6：交互式移动（覆盖前询问）
mv -i important.txt /backup/
# 如果目标已存在，会询问

# 场景7：不覆盖已有文件
mv -n new_file.txt /existing/path/
# 如果目标已存在，不会移动（静默跳过）

# 场景8：显示移动过程
mv -v large_file.zip /archive/
# 输出：'large_file.zip' -> '/archive/large_file.zip'

# 场景9：移动隐藏文件
mv .* /dest/                           # 移动所有隐藏文件

# 实际工作示例：
# 重命名多个文件（添加前缀）
for file in *.txt; do mv "$file" "prefix_$file"; done

# 按日期整理文件
mv file.txt /archive/$(date +%Y%m)/

# 移动并替换（强制）
mv -f new_config.txt /etc/app/config.txt
```

---

## 文件查看与编辑

### cat - 查看文件内容

**作用**：显示文件全部内容。

**常用参数**：

| 参数 | 说明 | 使用场景 |
|------|------|---------|
| 无参数 | 显示文件全部内容 | 查看小文件 |
| `-n` | 显示行号 | 代码审查、调试 |
| `-b` | 只对非空行编号 | 精确行号 |
| `-s` | 压缩连续空行 | 格式化输出 |
| `-E` | 显示行尾的 `$` 符号 | 检查空格 |
| `-A` | 显示所有特殊字符 | 调试隐藏字符 |

**使用场景详解**：

```bash
# 场景1：查看文件全部内容
cat file.txt

# 场景2：显示行号（非常有用）
cat -n file.txt
# 输出：
#      1  第一行内容
#      2  第二行内容
#      3  第三行内容

# 场景3：只对非空行编号
cat -b file.txt

# 场景4：合并多个文件
cat file1.txt file2.txt > combined.txt
cat *.txt > all_text.txt

# 场景5：追加内容到文件
cat >> file.txt << EOF
新添加的内容
第二行内容
EOF

# 场景6：创建文件并写入内容
cat > new_file.txt << EOF
这是第一行
这是第二行
EOF

# 场景7：显示隐藏字符（调试用）
cat -A file.txt
# 输出可能显示：^I 表示Tab，$ 表示行尾

# 场景8：压缩空行
cat -s file.txt

# 场景9：配合管道使用
cat file.txt | grep "error"
cat log.txt | tail -n 20          # 查看最后20行
cat file.txt | wc -l              # 统计行数

# 注意：cat 适合查看小文件，大文件建议用 less 或 more
```

---

### less - 分页查看文件

**作用**：分页显示文件内容（支持向前向后翻页）。

**常用操作键**：

| 按键 | 作用 |
|------|------|
| `空格` / `f` | 向下翻一页 |
| `b` | 向上翻一页 |
| `Enter` / `j` | 向下翻一行 |
| `k` | 向上翻一行 |
| `/pattern` | 向下搜索 pattern |
| `?pattern` | 向上搜索 pattern |
| `n` | 跳到下一个匹配项 |
| `N` | 跳到上一个匹配项 |
| `g` | 跳到文件开头 |
| `G` | 跳到文件末尾 |
| `q` | 退出 |
| `h` | 帮助 |
| `:n` | 下一个文件 |
| `:p` | 上一个文件 |

**使用场景详解**：

```bash
# 场景1：查看大文件（最常用）
less large_file.log
# 可以自由翻页，比 cat 更适合大文件

# 场景2：查看命令输出
dmesg | less
ps aux | less
ls -la | less

# 场景3：在文件中搜索
less file.txt
# 然后输入 /error 回车，查找 "error"
# 按 n 跳到下一个，N 跳到上一个

# 场景4：查看实时日志
tail -f /var/log/syslog | less

# 场景5：显示行号
less -N file.txt

# 场景6：只显示匹配行
less -g file.txt

# 实用技巧：
# 1. less 比 more 更强大，推荐使用 less
# 2. 可以用鼠标滚轮翻页（终端支持时）
# 3. 搜索支持正则表达式
```

---

### head - 显示文件开头

**作用**：显示文件的前几行。

**常用参数**：

| 参数 | 说明 | 示例 |
|------|------|------|
| `-n N` | 显示前N行 | `head -n 10 file.txt` |
| `-c N` | 显示前N个字节 | `head -c 100 file.txt` |
| `-q` | 不显示文件名头 | `head -q *.txt` |
| `-v` | 显示文件名头 | `head -v file.txt` |

**使用场景详解**：

```bash
# 场景1：显示前10行（默认）
head file.txt

# 场景2：显示前20行
head -n 20 file.txt
head -20 file.txt              # 简写形式

# 场景3：显示前100个字节
head -c 100 file.txt

# 场景4：查看文件格式（如CSV）
head -n 1 data.csv             # 查看表头

# 场景5：查看配置文件开头的注释
head -n 20 /etc/nginx/nginx.conf

# 场景6：配合管道使用
ls -la | head -n 10            # 只显示前10条
ps aux | head -n 20            # 查看前20个进程

# 场景7：查看日志文件的开头
head -n 50 application.log     # 查看日志前50行

# 场景8：显示多个文件的开头
head -n 5 file1.txt file2.txt
# 输出：
# ==> file1.txt <==
# 第1-5行...
#
# ==> file2.txt <==
# 第1-5行...
```

---

### tail - 显示文件末尾

**作用**：显示文件的最后几行（**特别适合查看日志**）。

**常用参数**：

| 参数 | 说明 | 示例 |
|------|------|------|
| `-n N` | 显示最后N行 | `tail -n 20 file.txt` |
| `-c N` | 显示最后N个字节 | `tail -c 100 file.txt` |
| `-f` | **实时跟踪文件更新** | `tail -f log.txt` |
| `-F` | 同 `-f`，但文件重建时重新打开 | `tail -F app.log` |
| `-q` | 不显示文件名头 | `tail -q *.txt` |
| `--pid=PID` | 进程结束时也退出 | 监控进程日志 |

**使用场景详解**：

```bash
# 场景1：显示最后10行（默认）
tail file.txt

# 场景2：显示最后20行
tail -n 20 file.txt
tail -20 file.txt              # 简写

# 场景3：实时查看日志（**最常用**）
tail -f /var/log/syslog
# 按 Ctrl+C 退出

# 场景4：实时查看多个日志文件
tail -f /var/log/*.log

# 场景5：从指定行开始显示
tail -n +100 file.txt          # 从第100行开始显示到末尾

# 场景6：显示最后100个字节
tail -c 100 file.txt

# 场景7：监控进程日志（进程结束时自动退出）
tail -f --pid=1234 application.log

# 场景8：配合管道使用
tail -n 50 application.log | grep "ERROR"    # 查看最后50行中的错误

# 场景9：实时监控并过滤
tail -f /var/log/syslog | grep --line-buffered "error"

# 场景10：使用 -F（更健壮的跟踪）
tail -F app.log
# 如果文件被删除重建，-F 会重新打开新文件
# 而 -f 会丢失跟踪

# 实际工作示例：
# 监控Web服务器日志
tail -f /var/log/nginx/access.log

# 查看程序启动后的日志
./my_app &
tail -f /var/log/my_app.log

# 实时查看系统日志并过滤
dmesg -w | grep -i "usb"       # 实时查看USB设备插拔
```

---

## 系统信息查看

### uname - 显示系统信息

**作用**：显示操作系统和内核信息。

**常用参数**：

| 参数 | 说明 | 输出内容 |
|------|------|---------|
| 无参数 | 显示内核名称 | `Linux` |
| `-a` | 显示所有信息 | 完整系统信息 |
| `-s` | 显示内核名称 | `Linux` |
| `-r` | 显示内核版本 | `5.4.0-42-generic` |
| `-n` | 显示主机名 | `ubuntu-server` |
| `-m` | 显示机器架构 | `x86_64` |
| `-p` | 显示处理器类型 | `x86_64` |
| `-o` | 显示操作系统 | `GNU/Linux` |

**使用场景详解**：

```bash
# 场景1：查看系统信息（最常用）
uname -a
# 输出示例：Linux ubuntu 5.4.0-42-generic #46-Ubuntu SMP x86_64 GNU/Linux

# 场景2：只查看内核版本
uname -r
# 输出：5.4.0-42-generic
# 用途：检查是否需要更新内核

# 场景3：查看主机名
uname -n
# 输出：ubuntu-server

# 场景4：查看系统架构
uname -m
# 输出：x86_64 或 i686（32位）

# 场景5：查看操作系统
cat /etc/os-release           # 更详细的发行版信息
cat /etc/issue                # 简单的发行版信息

# 场景6：脚本中使用
kernel_version=$(uname -r)
echo "当前内核版本：$kernel_version"
```

---

### df - 查看磁盘空间

**作用**：显示磁盘空间使用情况。

**常用参数**：

| 参数 | 说明 | 使用场景 |
|------|------|---------|
| 无参数 | 显示所有挂载的文件系统 | 查看整体磁盘情况 |
| `-h` | 人性化显示（KB/MB/GB） | **最常用** |
| `-T` | 显示文件系统类型 | 知道用的什么文件系统 |
| `-i` | 显示inode使用情况 | inode用完也会无法创建文件 |
| `-a` | 显示所有文件系统（包括0KB） | 查看特殊文件系统 |
| `--total` | 显示总计 | 查看总使用量 |

**使用场景详解**：

```bash
# 场景1：查看磁盘使用情况（人性化显示）
df -h
# 输出示例：
# Filesystem      Size  Used Avail Use% Mounted on
# /dev/sda1        50G   35G   13G  73% /
# tmpfs           1.9G     0  1.9G   0% /dev/shm

# 场景2：查看特定挂载点
df -h /home
df -h /var/log

# 场景3：查看文件系统类型
df -hT
# 输出增加 Type 列：ext4, xfs, nfs 等

# 场景4：查看inode使用情况
df -i
# 有时候inode用完也无法创建文件，即使磁盘空间充足

# 场景5：查看特定类型的文件系统
df -hT -t ext4                  # 只显示ext4文件系统
df -hT -x tmpfs                 # 排除tmpfs

# 场景6：显示总计
df -h --total
# 在最后添加 Total 行

# 场景7：检查磁盘空间告警脚本
usage=$(df -h / | tail -1 | awk '{print $5}' | cut -d'%' -f1)
if [ $usage -gt 80 ]; then
    echo "警告：磁盘使用率超过80%！"
fi
```

---

### du - 查看目录/文件大小

**作用**：估算文件和目录的磁盘使用空间。

**常用参数**：

| 参数 | 说明 | 使用场景 |
|------|------|---------|
| 无参数 | 显示当前目录下子目录的大小 | 初步查看 |
| `-h` | 人性化显示 | **最常用** |
| `-s` | 只显示总计 | 查看单个目录总大小 |
| `-a` | 显示所有文件和目录 | 查看详细情况 |
| `-c` | 显示总计 | 多个目录的总大小 |
| `-d N` | 显示深度为N的目录 | 控制显示层级 |
| `--max-depth=N` | 同上 | 更明确的写法 |

**使用场景详解**：

```bash
# 场景1：查看当前目录下各子目录大小
du -h
# 输出示例：
# 4.0K    ./dir1
# 12M     ./dir2
# 256K    ./dir3

# 场景2：查看单个目录总大小（最常用）
du -sh /var/log
# 输出：1.2G    /var/log

# 场景3：查看当前目录总大小
du -sh .
du -sh *                       # 查看当前目录下所有文件和目录

# 场景4：显示所有文件（包括文件）
du -ah /var/log
# 会显示目录下每个文件的大小

# 场景5：限制显示深度
du -h --max-depth=1 /          # 只显示根目录下一级的大小
du -h -d 2 /home               # 显示两级深度

# 场景6：按大小排序（找出大目录）
du -h /var/log | sort -rh
# sort -rh: r=反向，h=人性化比较

# 场景7：找出最大的N个目录
du -h --max-depth=1 / 2>/dev/null | sort -rh | head -n 10

# 场景8：查看特定类型的文件大小
find . -name "*.log" -exec du -sh {} + | sort -rh

# 场景9：显示总计
du -sh --total /var/* 
# 输出：
# 1.2G    /var/log
# 500M    /var/cache
# 1.7G    total

# 实际工作示例：
# 查找占用空间最大的目录
du -h --max-depth=1 /home/user | sort -rh | head -10

# 清理前查看空间
du -sh ~/Downloads/*
du -sh ~/.cache/*

# 批量查看多个目录
du -sh /var/log /tmp /home/user/.cache
```

---

### free - 查看内存使用

**作用**：显示系统内存使用情况。

**常用参数**：

| 参数 | 说明 | 使用场景 |
|------|------|---------|
| 无参数 | 显示内存使用情况 | 基本查看 |
| `-h` | 人性化显示 | **最常用** |
| `-m` | 以MB为单位 | 精确计算 |
| `-g` | 以GB为单位 | 大内存系统 |
| `-s N` | 每N秒刷新一次 | 实时监控 |
| `-c N` | 刷新N次后退出 | 配合-s使用 |

**使用场景详解**：

```bash
# 场景1：查看内存使用
free -h
# 输出示例：
#               total        used        free      shared  buff/cache   available
# Mem:           15Gi       8.2Gi       3.1Gi       512Mi       4.1Gi       6.3Gi
# Swap:         2.0Gi       0.5Gi       1.5Gi

# 场景2：以MB显示
free -m

# 场景3：实时监控内存
free -h -s 2                    # 每2秒刷新一次
free -h -s 2 -c 10             # 每2秒刷新，共10次

# 场景4：理解输出含义
# - total: 总物理内存
# - used: 已使用（包括缓存）
# - free: 完全空闲
# - shared: 多进程共享
# - buff/cache: 缓冲区/缓存（可回收）
# - available: 可用内存（free + 可回收的缓存）

# 场景5：判断内存是否足够
# 看 available 列，而不是 free 列
# available = free + 可回收的缓存

# 实际工作示例：
# 检查服务器内存压力
free -h | awk '/Mem/{print "使用率: "$3/$2*100"%"}'
```

---

## 用户与权限管理

### sudo - 以管理员身份执行

**作用**：以超级用户（root）权限执行命令。

**常用参数**：

| 参数 | 说明 | 使用场景 |
|------|------|---------|
| 无参数 | 以root身份执行命令 | `sudo command` |
| `-u user` | 以指定用户身份执行 | 切换到其他用户 |
| `-i` | 启动root的登录shell | 完全切换到root |
| `-s` | 启动shell | 获得root的shell |
| `-l` | 列出当前用户可执行的sudo命令 | 查看权限 |
| `-k` | 删除sudo缓存的密码 | 下次需要重新输密码 |

**使用场景详解**：

```bash
# 场景1：执行需要root权限的命令
sudo apt update
sudo apt install vim
sudo systemctl restart nginx
sudo chmod 644 /etc/config.txt

# 场景2：切换到root用户
sudo su                         # 切换到root（保持当前shell）
sudo su -                       # 切换到root（切换到root的登录shell）
sudo su username                # 切换到指定用户

# 场景3：以root身份启动shell
sudo -i                         # 等同于 sudo su -（更推荐）
sudo -s                         # 启动root的shell，但不切换环境

# 场景4：以其他用户身份执行
sudo -u www-data whoami          # 以www-data用户执行
sudo -u postgres psql            # 以postgres用户运行psql

# 场景5：查看当前用户的sudo权限
sudo -l

# 场景6：编辑配置文件
sudo visudo                     # 安全编辑sudoers文件
sudo -E vim /etc/nginx.conf      # 保持当前环境变量编辑文件

# 场景7：在脚本中使用
sudo -S command << EOF
password
EOF
# -S 从stdin读取密码（脚本中使用）

# 安全建议：
# 1. 不要频繁使用 sudo su -，容易误操作
# 2. 用 sudo 执行单个命令更安全
# 3. 配置 sudoers 文件使用 sudo visudo
```

---

### chmod - 修改文件权限

**作用**：修改文件或目录的访问权限。

**权限说明**：

| 权限 | 数字 | 符号 | 含义 |
|------|------|------|------|
| 读 | 4 | r | 读取文件内容/列出目录 |
| 写 | 2 | w | 修改文件/在目录中创建删除 |
| 执行 | 1 | x | 执行文件/进入目录 |
| 无 | 0 | - | 无权限 |

**权限组合**：

| 数字 | 权限 | 常用场景 |
|------|------|---------|
| 755 | rwxr-xr-x | 可执行文件、脚本 |
| 644 | rw-r--r-- | 普通文件 |
| 700 | rwx------ | 私有目录 |
| 600 | rw------- | 私有文件 |
| 777 | rwxrwxrwx | 所有人可读写执行（**不推荐**） |

**使用场景详解**：

```bash
# 场景1：使用数字设置权限
chmod 755 script.sh             # 所有者rwx，组和其他人r-x
chmod 644 config.txt            # 所有者rw-，组和其他人r--
chmod 700 private/              # 只有所有者可访问

# 场景2：使用符号设置权限
chmod u+x script.sh             # 给所有者添加执行权限
chmod g+w file.txt              # 给组添加写权限
chmod o-r file.txt              # 移除其他人的读权限

# 场景3：递归修改目录权限
chmod -R 755 directory/
chmod -R u+rwx,g+rx,o+rx directory/

# 场景4：批量修改文件权限
chmod 644 *.txt                 # 所有txt文件设置为644
chmod 755 *.sh                  # 所有sh文件设置为755

# 场景5：只修改目录权限（不影响文件）
find . -type d -exec chmod 755 {} \;
find . -type d -print0 | xargs -0 chmod 755

# 场景6：只修改文件权限（不影响目录）
find . -type f -exec chmod 644 {} \;

# 场景7：查看修改过程
chmod -v 755 script.sh
# 输出：mode of 'script.sh' changed from 0644 (rw-r--r--) to 0755 (rwxr-xr-x)

# 场景8：使用参考文件
chmod --reference=ref_file.txt target_file.txt

# 常用权限设置：
# Web服务器文件：chmod 644（文件）/ 755（目录）
# SSH密钥：chmod 600（私钥）/ 644（公钥）
# 配置文件：chmod 600（敏感）/ 644（普通）
```

---

### chown - 修改文件所有者

**作用**：修改文件或目录的所有者和所属组。

**常用格式**：

```bash
chown user:group file           # 同时修改所有者和组
chown user file                 # 只修改所有者
chown :group file               # 只修改组
chown -R user:group directory/  # 递归修改
```

**使用场景详解**：

```bash
# 场景1：修改文件所有者
sudo chown username file.txt
sudo chown www-data:www-data /var/www/    # Web服务器常用

# 场景2：递归修改目录
sudo chown -R user:group /var/www/

# 场景3：只修改所有者
sudo chown newuser file.txt

# 场景4：只修改组
sudo chown :newgroup file.txt
sudo chown root:webadmin /var/www/        # 修改组为webadmin

# 场景5：使用数字形式（不常用）
sudo chown 1000:1000 file.txt

# 场景6：查看修改过程
sudo chown -v user:group file.txt

# 实际工作示例：
# 部署Web应用时
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html

# 修改用户主目录
sudo chown -R username:username /home/username
```

---

## 网络配置

### ifconfig - 网络接口配置

**作用**：查看和配置网络接口（已被 `ip` 命令取代）。

**常用参数**：

| 命令 | 说明 | 使用场景 |
|------|------|---------|
| `ifconfig` | 显示所有活动的网络接口 | 查看网络配置 |
| `ifconfig -a` | 显示所有网络接口（包括不活动的） | 完整查看 |
| `ifconfig eth0` | 显示特定接口 | 查看某个网卡 |
| `ifconfig eth0 up` | 启用网卡 | 激活网络接口 |
| `ifconfig eth0 down` | 禁用网卡 | 停用网络接口 |
| `ifconfig eth0 192.168.1.100` | 设置IP地址 | 静态IP配置 |
| `ifconfig eth0 netmask 255.255.255.0` | 设置子网掩码 | 网络配置 |
| `ifconfig eth0 hw ether XX:XX:XX:XX:XX:XX` | 修改MAC地址 | 特殊需求 |

**使用场景详解**：

```bash
# 场景1：查看网络配置
ifconfig
# 输出示例：
# eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
#         inet 192.168.1.100  netmask 255.255.255.0  broadcast 192.168.1.255
#         inet6 fe80::20c:29ff:fe5a:7c8a  prefixlen 64  scopeid 0x20<link>

# 场景2：查看特定接口
ifconfig eth0
ifconfig enp0s3                 # 有些系统使用这种命名

# 场景3：启用/禁用网卡
sudo ifconfig eth0 up
sudo ifconfig eth0 down

# 场景4：临时设置IP地址
sudo ifconfig eth0 192.168.1.100 netmask 255.255.255.0
sudo ifconfig eth0 192.168.1.100/24    # CIDR格式

# 场景5：查看网卡详细信息
ifconfig -a                     # 显示所有接口
ifconfig -s                     # 显示统计信息

# 场景6：修改MAC地址
sudo ifconfig eth0 hw ether 00:11:22:33:44:55

# 注意：ifconfig 在新系统中可能没有，推荐使用 ip 命令
# 安装：sudo apt install net-tools
```

---

### ip - 新版网络配置工具（推荐）

**作用**：更强大的网络配置工具（取代 ifconfig、route、arp 等）。

**常用命令**：

```bash
# 查看网络接口
ip addr show                    # 显示所有接口的IP地址
ip addr show eth0               # 显示特定接口
ip link show                    # 显示链路层信息
ip route show                   # 显示路由表

# 启用/禁用接口
ip link set eth0 up             # 启用
ip link set eth0 down           # 禁用

# 配置IP地址
sudo ip addr add 192.168.1.100/24 dev eth0
sudo ip addr del 192.168.1.100/24 dev eth0

# 配置路由
sudo ip route add default via 192.168.1.1
sudo ip route del default

# 查看邻居（ARP表）
ip neigh show
```

---

### ping - 测试网络连通性

**作用**：测试与目标主机的网络连通性。

**常用参数**：

| 参数 | 说明 | 使用场景 |
|------|------|---------|
| 无参数 | 发送4个包 | 基本测试 |
| `-c N` | 发送N个包 | 指定数量 |
| `-i N` | 每N秒发送一次 | 控制频率 |
| `-s N` | 指定数据包大小 | 测试MTU |
| `-t N` | 设置TTL | 控制跳数 |
| `-W N` | 超时时间（秒） | 网络不稳定时 |
| `-f` | 快速ping（需要root） | 压力测试 |

**使用场景详解**：

```bash
# 场景1：基本测试
ping google.com
# 按 Ctrl+C 停止

# 场景2：只发送指定数量的包
ping -c 10 google.com           # 发送10个包
ping -c 3 192.168.1.1          # 测试网关

# 场景3：持续ping（脚本中使用）
ping -c 100 google.com > ping_result.txt

# 场景4：指定数据包大小
ping -s 1024 google.com         # 1KB数据包
ping -s 1472 -M do google.com   # 测试MTU（1472+28=1500）

# 场景5：设置超时
ping -c 10 -W 2 google.com      # 每个包超时2秒

# 场景6：指定发送间隔
ping -i 0.2 google.com          # 每0.2秒发送一个（需要root）

# 场景7：测试本地网络
ping 127.0.0.1                  # 测试本机网络栈
ping 192.168.1.1               # 测试网关
ping 8.8.8.8                   # 测试外网
ping google.com                # 测试DNS解析

# 场景8：批量ping
for ip in 192.168.1.{1..10}; do ping -c 1 $ip | grep "bytes from"; done

# 网络故障排查顺序：
# 1. ping 127.0.0.1（本机网络栈）
# 2. ping 网关IP（本地网络）
# 3. ping 外网IP（如8.8.8.8，互联网连接）
# 4. ping 域名（DNS解析）
```

---

## 进程管理

### ps - 查看进程

**作用**：显示当前系统的进程快照。

**常用参数组合**：

| 命令 | 说明 | 使用场景 |
|------|------|---------|
| `ps` | 当前终端的进程 | 查看自己的进程 |
| `ps -e` | 显示所有进程 | 查看系统所有进程 |
| `ps -f` | 显示完整格式 | 查看详细信息 |
| `ps -ef` | 所有进程的完整格式 | **常用** |
| `ps aux` | BSD风格，所有进程 | **最常用** |
| `ps -aux` | 同上 | 兼容写法 |
| `ps -u username` | 查看特定用户的进程 | 按用户筛选 |
| `ps -p PID` | 查看特定进程 | 按PID查找 |
| `ps -C command` | 按命令名查找 | 按进程名查找 |
| `ps -ef --forest` | 显示进程树 | 查看父子进程关系 |

**输出字段说明**：

| 字段 | 含义 |
|------|------|
| USER | 进程所有者 |
| PID | 进程ID |
| %CPU | CPU使用率 |
| %MEM | 内存使用率 |
| VSZ | 虚拟内存大小（KB） |
| RSS | 常驻内存大小（KB） |
| TTY | 终端（?表示非终端进程） |
| STAT | 进程状态（R:运行 S:睡眠 Z:僵尸） |
| START | 启动时间 |
| TIME | CPU使用时间 |
| COMMAND | 命令名 |

**使用场景详解**：

```bash
# 场景1：查看当前用户的进程
ps

# 场景2：查看所有进程（常用）
ps -ef
ps aux

# 场景3：查看特定用户的进程
ps -u www-data
ps -ef | grep -E "^www-data"

# 场景4：查找特定进程
ps -ef | grep nginx
ps aux | grep python
# 注意：grep 本身也会显示，可以用以下方法排除：
ps aux | grep [n]ginx          # 使用正则排除grep本身
ps -C nginx                   # 直接按进程名查找

# 场景5：查看特定PID的进程
ps -p 1234
ps -ef | grep 1234

# 场景6：显示进程树
ps -ef --forest
ps auxf

# 场景7：按内存排序
ps aux --sort=-%mem | head -n 10
# 显示内存占用最高的10个进程

# 场景8：按CPU排序
ps aux --sort=-%cpu | head -n 10

# 场景9：显示进程启动时间
ps -eo pid,lstart,cmd | grep nginx

# 场景10：统计进程数
ps -e | wc -l
ps aux | wc -l

# 实际工作示例：
# 查找僵尸进程
ps aux | awk '$8 ~ /Z/ {print $0}'

# 查找占用CPU超过50%的进程
ps aux | awk '$3 > 50 {print $0}'

# 查看某个进程的线程
ps -Lp 1234
ps -eLf | grep 1234
```

---

### top - 实时进程监控

**作用**：动态显示系统进程信息（类似任务管理器）。

**界面说明**：

```
top - 14:30:00 up 10 days,  2:30,  1 user,  load average: 0.15, 0.10, 0.05
Tasks: 234 total,   1 running, 233 sleeping,   0 stopped,   0 zombie
%Cpu(s):  5.3 us,  2.1 sy,  0.0 ni, 92.0 id,  0.5 wa,  0.0 hi,  0.1 si,  0.0 st
MiB Mem :  16384.0 total,   3072.0 free,   8192.0 used,   5120.0 buff/cache
MiB Swap:   2048.0 total,   1548.0 free,    500.0 used.   7680.0 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
   1234 root      20   0 1234567 123456  12345 S  15.0   0.7   10:30.00 nginx
```

**常用交互键**：

| 按键 | 作用 |
|------|------|
| `q` | 退出top |
| `1` | 显示每个CPU核心 |
| `M` | 按内存排序 |
| `P` | 按CPU排序 |
| `k` | 终止进程（输入PID） |
| `r` | 重新设置进程优先级 |
| `f` | 选择显示的字段 |
| `H` | 显示线程 |
| `c` | 显示完整命令 |
| `u` | 按用户筛选 |
| `n` | 设置刷新次数 |

**常用参数**：

```bash
# 基础使用
top

# 只显示特定用户的进程
top -u www-data

# 指定刷新间隔
top -d 2                        # 每2秒刷新

# 批处理模式（脚本中使用）
top -bn1 > top_output.txt      # 只运行一次，输出到文件

# 只显示特定PID
top -p 1234,5678

# 按内存排序启动
top -o %MEM

# 显示线程
top -H
```

**使用场景详解**：

```bash
# 场景1：实时查看系统资源
top
# 按 M 按内存排序，按 P 按CPU排序

# 场景2：查找占用资源最多的进程
top -bn1 | head -n 20          # 只运行一次，查看前20行

# 场景3：监控特定进程
top -p $(pgrep nginx)          # 监控nginx进程

# 场景4：查看系统负载
top -bn1 | head -n 5
# load average: 0.15, 0.10, 0.05 表示1/5/15分钟平均负载

# 场景5：结束进程
# 在top界面按 k，然后输入PID

# 场景6：在脚本中捕获top输出
top -bn1 > /tmp/top_$(date +%Y%m%d_%H%M%S).txt

# 实际工作示例：
# 找出内存使用最高的10个进程
top -bn1 | head -n 17 | tail -n 10

# 监控系统资源10次
top -bn10 -d 2 > top_monitor.txt
```

---

## 文件查找与搜索

### find - 查找文件

**作用**：在目录树中查找文件。

**常用参数**：

| 参数 | 说明 | 示例 |
|------|------|------|
| `-name` | 按名称查找 | `find / -name "*.log"` |
| `-iname` | 按名称查找（忽略大小写） | `find . -iname "*.txt"` |
| `-type` | 按类型查找（f:文件 d:目录 l:链接） | `find . -type f` |
| `-size` | 按大小查找 | `find . -size +100M` |
| `-mtime` | 按修改时间查找（天） | `find . -mtime -7` |
| `-atime` | 按访问时间查找 | `find . -atime -1` |
| `-ctime` | 按状态变更时间查找 | `find . -ctime -30` |
| `-user` | 按所有者查找 | `find / -user username` |
| `-group` | 按所属组查找 | `find . -group groupname` |
| `-perm` | 按权限查找 | `find . -perm 755` |
| `-newer` | 查找比指定文件新的文件 | `find . -newer ref.txt` |
| `-maxdepth` | 限制查找深度 | `find . -maxdepth 2` |
| `-exec` | 对找到的文件执行命令 | `find . -exec rm {} \;` |
| `-delete` | 删除找到的文件 | `find . -delete` |

**使用场景详解**：

```bash
# 场景1：按名称查找
find /var -name "*.log"
find . -name "config*"
find / -name nginx.conf

# 场景2：忽略大小写
find . -iname "readme*"

# 场景3：按类型查找
find . -type f                   # 只找文件
find . -type d                   # 只找目录
find . -type l                   # 只找符号链接

# 场景4：按大小查找
find . -size +100M               # 大于100MB
find . -size -10k                # 小于10KB
find . -size +1G                 # 大于1GB

# 场景5：按时间查找
find . -mtime -7                 # 7天内修改的文件
find . -mtime +30                # 30天前修改的文件
find . -mtime 1                  # 今天修改的文件
find . -mmin -60                 # 60分钟内修改的文件

# 场景6：按所有者查找
find /home -user john
find . -user $(whoami)

# 场景7：按权限查找
find . -perm 777                 # 权限为777的文件
find . -perm /u+x                # 所有者有执行权限的文件
find . -perm -o+w                # 其他人有写权限的文件

# 场景8：组合条件
find . -name "*.log" -size +10M  # 名为.log且大于10MB
find . -type f -mtime -1 -user root  # 今天的、root用户的文件

# 场景9：排除目录
find / -path /proc -prune -o -name "*.conf" -print
find . -not -path "./vendor/*" -name "*.php"

# 场景10：执行命令
find . -name "*.tmp" -exec rm {} \;       # 删除所有tmp文件
find . -name "*.log" -exec gzip {} \;     # 压缩所有log文件
find . -type f -exec chmod 644 {} \;      # 修改所有文件权限
find . -type f -name "*.txt" -exec wc -l {} \;  # 统计行数

# 场景11：使用xargs（更高效）
find . -name "*.log" | xargs rm
find . -name "*.log" | xargs gzip
find . -type f -print0 | xargs -0 rm      # 处理特殊字符文件名

# 场景12：限制搜索深度
find . -maxdepth 1 -type d       # 只在当前目录查找
find . -maxdepth 3 -name "*.txt"

# 场景13：查找并排序
find . -name "*.log" -exec ls -lh {} \; | sort -k5 -h

# 实际工作示例：
# 查找大于100MB的文件
find / -type f -size +100M -exec ls -lh {} \; 2>/dev/null

# 查找最近修改的Python文件
find . -name "*.py" -mtime -1 -exec ls -la {} \;

# 清理缓存文件
find /var/cache -type f -mtime +30 -delete

# 查找空文件和空目录
find . -empty -type f
find . -empty -type d

# 查找重复文件（基于大小）
find . -type f -exec stat -c '%s %n' {} \; | sort -n | uniq -D -w 10
```

---

### grep - 文本搜索

**作用**：在文件中搜索包含特定模式的行。

**常用参数**：

| 参数 | 说明 | 使用场景 |
|------|------|---------|
| 无参数 | 基本搜索 | `grep "error" file.txt` |
| `-i` | 忽略大小写 | `grep -i "error" file.txt` |
| `-r` | 递归搜索目录 | `grep -r "TODO" .` |
| `-R` | 递归搜索（跟随符号链接） | 搜索链接的目录 |
| `-n` | 显示行号 | `grep -n "error" file.txt` |
| `-c` | 只显示匹配的行数 | `grep -c "error" file.txt` |
| `-l` | 只显示文件名 | `grep -rl "TODO" .` |
| `-L` | 显示不匹配的文件名 | `grep -rL "TODO" .` |
| `-v` | 显示不匹配的行 | `grep -v "debug" file.txt` |
| `-w` | 按单词匹配 | `grep -w "error" file.txt` |
| `-x` | 按整行匹配 | `grep -x "error" file.txt` |
| `-A N` | 显示匹配行后的N行 | `grep -A 3 "error" file.txt` |
| `-B N` | 显示匹配行前的N行 | `grep -B 3 "error" file.txt` |
| `-C N` | 显示匹配行前后各N行 | `grep -C 3 "error" file.txt` |
| `-E` | 使用扩展正则表达式 | `grep -E "error|warn" file.txt` |
| `-P` | 使用Perl正则表达式 | `grep -P "\d+" file.txt` |
| `--include` | 包含特定文件类型 | `grep -r "TODO" --include="*.py" .` |
| `--exclude` | 排除特定文件类型 | `grep -r "TODO" --exclude="*.log" .` |
| `--exclude-dir` | 排除目录 | `grep -r "TODO" --exclude-dir=vendor .` |

**使用场景详解**：

```bash
# 场景1：基本搜索
grep "error" logfile.txt

# 场景2：忽略大小写
grep -i "error" logfile.txt
grep -i "warning" logfile.txt

# 场景3：递归搜索目录
grep -r "TODO" .
grep -rn "function" /var/www/
# -n 显示行号，非常有用

# 场景4：显示行号
grep -n "error" file.txt
# 输出：15: This is an error line

# 场景5：统计匹配行数
grep -c "error" file.txt
grep -rc "error" /var/log/

# 场景6：只显示文件名
grep -rl "error" /var/log/
# 列出所有包含 "error" 的文件

# 场景7：显示不匹配的行（反向搜索）
grep -v "debug" file.txt        # 显示不含debug的行
grep -v "^#" config.txt         # 显示非注释行

# 场景8：显示上下文
grep -A 5 "error" file.txt      # 显示匹配行及后5行
grep -B 5 "error" file.txt      # 显示匹配行及前5行
grep -C 3 "error" file.txt      # 显示匹配行前后各3行

# 场景9：正则表达式
grep -E "error|warn|fatal" file.txt    # 搜索多个关键词
grep -E "[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}" file.txt  # 搜索IP地址
grep -E "^[0-9]{4}-[0-9]{2}-[0-9]{2}" file.txt  # 搜索日期格式

# 场景10：按单词匹配
grep -w "error" file.txt        # 只匹配完整的 "error" 单词
                                # 不会匹配 "errors" 或 "debug_error"

# 场景11：文件类型过滤
grep -r "TODO" --include="*.py" .
grep -r "TODO" --include="*.{js,ts}" .
grep -r "TODO" --exclude="*.log" .
grep -r "TODO" --exclude-dir={node_modules,.git,vendor} .

# 场景12：配合管道使用
ps aux | grep nginx
cat file.txt | grep "error" | head -n 20
find . -name "*.log" | xargs grep "error"
dmesg | grep -i "usb"

# 场景13：多模式搜索
grep -E "error|warn|fail" file.txt
grep -e "pattern1" -e "pattern2" file.txt

# 场景14：显示匹配的字节数
grep -b "error" file.txt

# 场景15：忽略二进制文件
grep -I "text" *

# 实际工作示例：
# 搜索所有Python文件中的TODO
grep -rn "TODO" --include="*.py" .

# 查找代码中的函数定义
grep -rn "def " --include="*.py" .

# 搜索日志中的错误（显示上下文）
grep -C 5 "ERROR" /var/log/app/error.log | head -n 100

# 统计代码行数（排除空行和注释）
grep -c "^[^#].*" script.sh

# 搜索并显示进程
pgrep -l nginx                  # 类似 grep 但专门用于进程
ps aux | grep -E "[n]ginx"      # 排除grep自身

# Ctrl + C 可以中断长时间运行的grep搜索
```

---

## 系统操作

### reboot - 重启系统

**作用**：立即重启系统。

```bash
# 基本使用（需要root权限）
sudo reboot

# 指定重启时间
sudo shutdown -r now            # 立即重启
sudo shutdown -r +10            # 10分钟后重启
sudo shutdown -r 22:00          # 今天22:00重启

# 取消重启
sudo shutdown -c

# 强制重启（不推荐）
sudo reboot -f
```

---

### poweroff / shutdown - 关机

**作用**：关闭系统电源。

```bash
# 立即关机
sudo poweroff
sudo shutdown -h now

# 定时关机
sudo shutdown -h +10            # 10分钟后关机
sudo shutdown -h 22:00          # 今天22:00关机
sudo shutdown -h 22:00 "系统维护"  # 关机时发送消息

# 取消关机
sudo shutdown -c

# 重启
sudo shutdown -r now

# 常用关机命令对比：
# poweroff - 立即关机
# shutdown -h now - 立即关机（h=halt）
# shutdown -P now - 立即关机（P=poweroff）
# init 0 - 切换到关机模式（SysVinit）
# systemctl poweroff - systemd方式
```

---

### sync - 同步数据到磁盘

**作用**：将内存中的数据写入磁盘（防止数据丢失）。

```bash
# 基本使用
sync

# 常见使用场景
# 1. 关机前同步（shutdown会自动调用）
# 2. 写入大量数据后
# 3. 卸载U盘/硬盘前
# 4. 备份操作后

# 示例
sync                          # 立即同步所有缓存
sudo umount /dev/sdb1         # 同步后卸载

# 批量同步
for i in {1..3}; do sync; done
```

---

## 查找命令位置

### which - 查找命令位置

**作用**：查找可执行文件的路径。

```bash
which python
# 输出：/usr/bin/python

which ls
# 输出：/bin/ls

# 查找多个命令
which python python3 pip
```

---

### whereis - 查找命令及文档

**作用**：查找命令的二进制文件、源码和手册位置。

```bash
whereis python
# 输出：python: /usr/bin/python3 /usr/bin/python3-config /usr/lib/python3.8 ...

whereis gcc
# 输出：gcc: /usr/bin/gcc /usr/lib/gcc /usr/share/man/man1/gcc.1.gz

# 只找二进制文件
whereis -b nginx

# 只找手册
whereis -m nginx
```

---

## 实用技巧

### 1. 快捷键

| 快捷键 | 作用 |
|--------|------|
| `Ctrl + C` | 中断当前命令 |
| `Ctrl + Z` | 暂停当前命令（用 `fg` 恢复） |
| `Ctrl + D` | 退出当前shell |
| `Ctrl + L` | 清屏（等同于 `clear`） |
| `Ctrl + R` | 搜索历史命令 |
| `Ctrl + A` | 光标移到行首 |
| `Ctrl + E` | 光标移到行尾 |
| `Ctrl + W` | 删除光标前一个单词 |
| `Ctrl + U` | 删除光标前的所有内容 |
| `Ctrl + K` | 删除光标后的所有内容 |
| `Ctrl + Y` | 粘贴（配合 Ctrl+U/W/K） |
| `!!` | 重复上一条命令 |
| `!$` | 引用上一条命令的最后一个参数 |
| `!n` | 执行历史命令的第n条 |

---

### 2. 命令组合与管道

```bash
# 逻辑与（&&）- 前一个成功才执行后一个
cd /tmp && rm -rf cache/*

# 逻辑或（||）- 前一个失败才执行后一个
mkdir -p dir || echo "创建失败"

# 管道（|）- 将前一个命令的输出作为后一个的输入
ps aux | grep nginx
cat file.txt | grep "error" | wc -l
ls -la | less

# 命令替换（$() 或 ``）- 将命令输出作为参数
echo "今天是 $(date +%Y-%m-%d)"
backup_dir="/backup/$(date +%Y%m%d)"
mkdir -p $backup_dir

# 输出重定向
command > file.txt              # 覆盖写入
command >> file.txt             # 追加写入
command 2> error.log            # 错误输出重定向
command &> all.log              # 所有输出重定向

# 分号（;）- 顺序执行（不管成功失败）
command1 ; command2
```

---

### 3. 通配符

| 通配符 | 说明 | 示例 |
|--------|------|------|
| `*` | 匹配任意字符（任意次） | `*.txt` 匹配所有txt文件 |
| `?` | 匹配单个字符 | `file?.txt` 匹配 file1.txt |
| `[abc]` | 匹配方括号内的任一字符 | `[abc].txt` 匹配 a.txt, b.txt, c.txt |
| `[0-9]` | 匹配方括号范围内的字符 | `file[0-9].txt` 匹配 file0-9.txt |
| `[!abc]` | 不匹配方括号内的字符 | `[!0-9].txt` 匹配非数字的 |

```bash
# 示例
ls *.txt                       # 所有txt文件
ls file?.txt                   # file1.txt, file2.txt, fileA.txt
ls [abc]*.txt                  # 以a、b、c开头的txt文件
ls file[0-9][0-9].txt          # file00.txt 到 file99.txt
```

---

### 4. 大括号展开

```bash
# 创建多个文件
touch {a,b,c}.txt              # a.txt b.txt c.txt
touch file_{1..5}.txt          # file_1.txt 到 file_5.txt
touch file_{a..z}.txt          # file_a.txt 到 file_z.txt

# 批量创建目录
mkdir -p project/{src,test,docs}

# 同时操作
cp file.txt{,.bak}             # 等同于 cp file.txt file.txt.bak
mv file.{txt,md}               # 重命名为md

# 生成序列
echo {1..10}                   # 1 2 3 4 5 6 7 8 9 10
echo {a..z}                    # a b c d ... z
```

---

### 5. 环境变量

```bash
# 查看所有环境变量
env
printenv

# 查看特定变量
echo $HOME
echo $PATH
echo $USER

# 设置临时变量
export MY_VAR="hello"
echo $MY_VAR

# 设置永久变量（添加到配置文件）
echo 'export MY_VAR="hello"' >> ~/.bashrc
source ~/.bashrc               # 重新加载配置

# 常用环境变量
# $HOME    - 用户主目录
# $PATH    - 可执行文件搜索路径
# $USER    - 当前用户名
# $PWD     - 当前工作目录
# $SHELL   - 当前shell
```

---

## 实用命令组合

```bash
# 1. 查找大文件并排序
find / -type f -size +100M -exec ls -lh {} \; 2>/dev/null | sort -k5 -h

# 2. 统计代码行数（排除空行）
find . -name "*.py" -exec grep -c "^[^#].*" {} \; | awk '{sum+=$1} END {print sum}'

# 3. 监控日志并告警
tail -f /var/log/syslog | grep --line-buffered "error" | while read line; do
    echo "发现错误: $line"
done

# 4. 批量重命名
for file in *.txt; do mv "$file" "${file%.txt}.md"; done

# 5. 查找并替换（在文件中）
grep -rl "old_text" . | xargs sed -i 's/old_text/new_text/g'

# 6. 统计文件大小
du -sh * | sort -rh | head -n 10

# 7. 查找最近修改的文件
find . -mmin -60 -type f | head -n 20

# 8. 清理旧文件（保留最近7天）
find /var/log -name "*.log" -mtime +7 -delete

# 9. 监控系统资源
while true; do
    echo "=== $(date) ==="
    free -h | head -2
    df -h / | tail -1
    sleep 60
done

# 10. 批量执行命令
for server in server1 server2 server3; do
    echo "=== $server ==="
    ssh $server "uptime"
done
```

---

## 常见错误处理

```bash
# 1. 权限不足
Permission denied
# 解决：使用 sudo，或修改权限 chmod/chown

# 2. 找不到命令
command not found
# 解决：检查命令是否安装，或使用完整路径

# 3. 文件不存在
No such file or directory
# 解决：检查路径是否正确，使用 ls 确认

# 4. 参数错误
invalid option
# 解决：查看 man 手册或 --help

# 5. 避免常见错误
# - 使用 rm -rf 要特别小心
# - 删除前先 ls 确认
# - 重要操作前先备份
# - 脚本中使用 set -e 遇错停止
```

---

> [!note] 参考资源
> - 正点原子Linux教程
> - [Linux命令大全](https://www.runoob.com/linux/linux-command-manual.html)
> - [Linux man pages](https://man7.org/linux/man-pages/)
> - [ExplainShell](https://explainshell.com/) - 解释Linux命令
