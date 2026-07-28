---
tags:
  - Linux
  - ARM
  - 调试
  - VSCode
  - gdbserver
  - 图形化调试
status: 已完成
---

# VSCode+gdbserver图形化调试

## 实验目标

学习使用**VSCode + gdbserver**进行嵌入式Linux图形化调试，提升开发效率。

> [!tip] 前置知识
> 本篇基于 [[B3_嵌入式GDB调试搭建与使用]] 的内容，假设你已经掌握：
> - GDB远程调试
> - VSCode基本使用

---

## 一、VSCode调试配置

### 1.1 安装扩展

```bash
# 在VSCode中安装C/C++扩展
code --install-extension ms-vscode.cpptools
```

### 1.2 创建launch.json

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "ARM Remote Debug",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/build/test_app",
            "args": [],
            "stopAtEntry": true,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "miDebuggerPath": "/usr/bin/arm-linux-gnueabihf-gdb",
            "miDebuggerServerAddress": "192.168.1.100:1234",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ]
        }
    ]
}
```

---

## 二、调试步骤

### 2.1 开发板端

```bash
# 启动gdbserver
gdbserver :1234 ./test_app
```

### 2.2 VSCode端

1. 打开源代码文件
2. 设置断点（点击行号左侧）
3. 按F5启动调试
4. 使用调试工具栏控制执行

---

## 三、调试技巧

| 功能 | 操作 |
|------|------|
| 设置断点 | F9 |
| 继续 | F5 |
| 单步跳过 | F10 |
| 单步进入 | F11 |
| 单步跳出 | Shift+F11 |
| 查看变量 | 鼠标悬停 |
| 查看调用栈 | 调试侧边栏 |

---

## 相关笔记

- [[B3_嵌入式GDB调试搭建与使用]] - GDB调试
- [[C1_ADC实验]] - ADC实验
