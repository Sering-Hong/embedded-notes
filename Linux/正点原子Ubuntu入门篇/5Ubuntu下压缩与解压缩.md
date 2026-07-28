---
tags:
  - Linux
  - Ubuntu
  - 压缩解压
status: 已完成
---

# Ubuntu 下压缩与解压缩

## 常见压缩格式

| 格式      | 扩展名        | 特点                         |
| ------- | ---------- | -------------------------- |
| gzip    | `.gz`      | 压缩速度快，压缩率一般，最常用            |
| bzip2   | `.bz2`     | 压缩率高于 gzip，但速度较慢           |
| tar     | `.tar`     | 仅打包不压缩（归档）                 |
| tar.gz  | `.tar.gz`  | 打包 + gzip 压缩，最常见           |
| tar.bz2 | `.tar.bz2` | 打包 + bzip2 压缩，压缩率更高        |
| zip     | `.zip`     | 跨平台兼容性最好（Windows/Linux 通用） |
| rar     | `.rar`     | 需安装 rar 工具                 |

---

## 一、gzip 压缩工具

> gzip 只能压缩单个文件，**不提供打包功能**。

```bash
# 压缩
gzip a.c              # 生成 a.c.gz，原文件被删除
gzip -k a.c           # 保留原文件
gzip -9 a.c           # 最高压缩级别（1-9，默认6）

# 解压缩
gzip -d a.c.gz        # 解压，原 .gz 文件被删除
gunzip a.c.gz          # 等效解压命令

# 递归压缩目录下的所有文件（不打包）
gzip -r gztest/

# 查看压缩文件内容（不解压）
zcat a.c.gz
```

---

## 二、bzip2 压缩工具

> 与 gzip 类似，只压缩单个文件，压缩率更高但速度更慢。

```bash
# 压缩
bzip2 a.c             # 生成 a.c.bz2，原文件被删除
bzip2 -k a.c          # 保留原文件

# 解压缩
bzip2 -d a.c.bz2      # 解压
bunzip2 a.c.bz2        # 等效解压命令
```

---

## 三、tar 打包工具

tar 是 Linux 下最常用的**打包 + 压缩**工具，支持多种压缩格式组合。

### 常用参数

| 参数 | 含义 |
|------|------|
| `-c` | 创建（create）压缩包 |
| `-x` | 解压（extract）压缩包 |
| `-v` | 显示过程（verbose） |
| `-f` | 指定文件名（file），**必须放在最后** |
| `-z` | 使用 gzip 压缩/解压（对应 `.tar.gz`） |
| `-j` | 使用 bzip2 压缩/解压（对应 `.tar.bz2`） |
| `-t` | 仅查看压缩包内容，不解压 |

### 常用命令

```bash
# ---- tar.gz 格式 ----
# 打包并 gzip 压缩
tar -czvf test.tar.gz /path/to/test/

# 解压 .tar.gz
tar -xzvf test.tar.gz

# ---- tar.bz2 格式 ----
# 打包并 bzip2 压缩
tar -cjvf test.tar.bz2 /path/to/test/

# 解压 .tar.bz2
tar -xjvf test.tar.bz2

# ---- 仅打包不压缩 ----
tar -cvf test.tar /path/to/test/

# 查看压缩包内容（不解压）
tar -tzvf test.tar.gz
```

> **参数顺序提醒**：`-f` 必须紧跟在文件名前面，建议始终放在参数末尾，如 `-czvf` 而非 `-cvfz`。

---

## 四、zip / unzip

zip 格式跨平台兼容性最好，Windows 和 Linux 通用。

```bash
# 安装（一般已预装）
sudo apt-get install zip unzip

# 压缩
zip -r test.zip /path/to/test/        # -r 递归压缩目录

# 解压
unzip test.zip -d /path/to/output/    # -d 指定解压目录
```

---

## 五、rar / unrar

需要额外安装。

```bash
# 安装
sudo apt-get install rar unrar

# 压缩
rar a test.rar /path/to/test/         # a = 添加到压缩包

# 解压
unrar x test.rar /path/to/output/     # x = 带路径解压
```

---

## 六、7zip（7z 格式）

适用于 `.7z` 等更多格式的支持。

```bash
# 安装
sudo apt-get install p7zip-full

# 压缩
7z a test.7z /path/to/test/

# 解压
7z x test.7z
```
