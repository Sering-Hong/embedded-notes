---
tags:
  - Linux
  - ARM
  - 调试
  - GDB
  - gdbserver
  - 远程调试
status: 已完成
---

# 嵌入式GDB调试搭建与使用

## 实验目标

学习使用**GDB + gdbserver**进行嵌入式Linux远程调试。

> [!tip] 前置知识
> 本篇基于 [[B2_开发板OpenSSH移植与使用]] 的内容，假设你已经掌握：
> - Linux程序编译
> - GDB基本使用

---

## 一、GDB远程调试架构

### 1.1 架构图

```
┌─────────────────────────────────────────────────┐
│                  PC主机                          │
│  arm-linux-gnueabihf-gdb                        │
│  ├── 连接到开发板IP:端口                         │
│  ├── 加载符号表                                  │
│  └── 控制调试流程                                │
└──────────────────────┬──────────────────────────┘
                       │ TCP/IP
                       ▼
┌─────────────────────────────────────────────────┐
│                  开发板                          │
│  gdbserver :1234 ./test_app                     │
│  ├── 等待GDB连接                                │
│  ├── 执行程序                                   │
│  └── 接收调试命令                                │
└─────────────────────────────────────────────────┘
```

---

## 二、交叉编译gdbserver

```bash
# 下载GDB源码
wget https://ftp.gnu.org/gnu/gdb/gdb-13.2.tar.gz
tar -xzf gdb-13.2.tar.gz
cd gdb-13.2

# 编译gdbserver
cd gdbserver
./configure --host=arm-linux-gnueabihf
make

# 复制到开发板
scp gdbserver root@192.168.1.100:/usr/bin/
```

---

## 三、远程调试步骤

### 3.1 开发板端

```bash
# 启动gdbserver
gdbserver :1234 ./test_app

# 等待连接...
```

### 3.2 PC端

```bash
# 启动GDB
arm-linux-gnueabihf-gdb ./test_app

# 连接到开发板
(gdb) target remote 192.168.1.100:1234

# 设置断点
(gdb) break main

# 运行
(gdb) continue

# 单步执行
(gdb) next

# 查看变量
(gdb) print my_var
```

---

## 四、GDB常用命令

| 命令 | 简写 | 说明 |
|------|------|------|
| break | b | 设置断点 |
| continue | c | 继续运行 |
| next | n | 单步执行（不进入函数） |
| step | s | 单步执行（进入函数） |
| print | p | 打印变量值 |
| backtrace | bt | 查看调用栈 |
| info locals | - | 查看局部变量 |
| watch | - | 设置观察点 |

---

## 相关笔记

- [[B2_开发板OpenSSH移植与使用]] - SSH服务
- [[B4_VSCode+gdbserver图形化调试]] - 图形化调试
