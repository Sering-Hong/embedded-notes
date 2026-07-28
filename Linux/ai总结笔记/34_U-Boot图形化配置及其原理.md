---
tags:
  - Linux
  - ARM
  - 系统移植
  - U-Boot
  - menuconfig
  - Kconfig
status: 已完成
---

# U-Boot图形化配置及其原理

## 实验目标

学习U-Boot的**图形化配置**（menuconfig）及其背后的Kconfig原理。

> [!tip] 前置知识
> 本篇基于 [[33_U-Boot移植]] 的内容，假设你已经掌握：
> - U-Boot移植流程
> - Makefile基础

---

## 一、图形化配置体验

### 1.1 使用方法

```bash
# 1. 先进行默认配置
make mx6ull_alientek_emmc_defconfig

# 2. 打开图形化配置界面
make menuconfig
```

### 1.2 界面操作

| 按键 | 功能 |
|------|------|
| ↑↓ | 选择菜单 |
| Enter | 进入子菜单 |
| Y | 使能选项（编译进uboot） |
| N | 禁用选项 |
| M | 编译为模块（uboot不用） |
| Esc Esc | 返回上一级 |
| ? 或 H | 查看帮助 |
| / | 搜索 |

### 1.3 底部按钮

| 按钮 | 功能 |
|------|------|
| `<Select>` | 选中（同Enter） |
| `<Exit>` | 退出（同Esc Esc） |
| `<Help>` | 帮助 |
| `<Save>` | 保存配置 |
| `<Load>` | 加载配置 |

### 1.4 配置选项状态

| 显示 | 含义 |
|------|------|
| `[ ]` | 未选中（不编译） |
| `[*]` | 已选中（编译进uboot） |
| `<M>` | 编译为模块 |

---

## 二、Kconfig语法

### 2.1 Kconfig文件位置

每个目录下都可以有Kconfig文件，描述该目录的配置选项。

### 2.2 关键字

| 关键字 | 功能 | 示例 |
|--------|------|------|
| `config` | 定义配置项 | `config CMD_PING` |
| `bool` | 布尔类型 | `bool "Ping command"` |
| `tristate` | 三态（Y/N/M） | `tristate "Module"` |
| `int` | 整数 | `int "Value"` |
| `string` | 字符串 | `string "Name"` |
| `default` | 默认值 | `default y` |
| `depends on` | 依赖 | `depends on NET` |
| `select` | 自动选择 | `select DM` |
| `help` | 帮助文本 | 见下文 |
| `menu` | 菜单 | `menu "Network"` |
| `endmenu` | 菜单结束 | |
| `choice` | 选择组 | |
| `source` | 引入其他Kconfig | `source "board/Kconfig"` |

### 2.3 Kconfig示例

```kconfig
# 布尔配置项
config CMD_PING
    bool "ping command"
    default y
    help
      This is the ping command.
      Use it to test network connectivity.

# 依赖关系
config CMD_DNS
    bool "dns command"
    depends on CMD_NET
    default y
    help
      DNS lookup command.

# 菜单
menu "Network commands"
    config CMD_DHCP
        bool "dhcp command"
        
    config CMD_TFTPBOOT
        bool "tftpboot command"
endmenu
```

---

## 三、配置文件

### 3.1 .config文件

**位置：** U-Boot根目录

**功能：** 保存当前配置选项

**示例：**
```
CONFIG_CMD_PING=y
CONFIG_CMD_DHCP=y
CONFIG_CMD_DNS=y
# CONFIG_CMD_SNTP is not set
```

### 3.2 defconfig文件

**位置：** `configs/xxx_defconfig`

**功能：** 板子默认配置

### 3.3 配置文件关系

```
xxx_defconfig
      │
      ▼ make xxx_defconfig
    .config
      │
      ▼ make menuconfig
    .config（更新）
      │
      ▼ make
   编译uboot
```

---

## 四、Kconfig原理

### 4.1 配置系统架构

```
┌─────────────────────────────────────────────┐
│              Kconfig文件                     │
│  (描述配置选项、依赖关系、默认值)            │
└─────────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────┐
│           menuconfig工具                     │
│  (读取Kconfig，生成图形界面)                 │
└─────────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────┐
│             .config文件                      │
│  (保存用户配置选择)                          │
└─────────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────┐
│         include/generated/autoconf.h        │
│  (生成C头文件，定义CONFIG_XXX宏)            │
└─────────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────┐
│           源代码                             │
│  (通过#ifdef CONFIG_XXX条件编译)            │
└─────────────────────────────────────────────┘
```

### 4.2 配置流程

```
Kconfig ──→ menuconfig ──→ .config ──→ autoconf.h ──→ 源码编译
```

### 4.3 配置宏使用

**在C代码中：**
```c
#ifdef CONFIG_CMD_PING
    /* ping命令相关代码 */
#endif
```

**在Makefile中：**
```makefile
obj-$(CONFIG_CMD_PING) += cmd_ping.o
```

---

## 五、添加自定义配置

### 5.1 添加步骤

1. 在对应目录的Kconfig中添加配置项
2. 在源代码中使用配置宏
3. 在Makefile中条件编译

### 5.2 示例：添加自定义命令

**步骤1：修改Kconfig**
```kconfig
# cmd/Kconfig
config CMD_MYCOMMAND
    bool "mycommand"
    default y
    help
      My custom command.
```

**步骤2：编写源码**
```c
// cmd/mycommand.c
#include <common.h>

#ifdef CONFIG_CMD_MYCOMMAND
int do_mycommand(cmd_tbl_t *cmdtp, int flag, int argc, char * const argv[])
{
    printf("My command executed!\n");
    return 0;
}

U_BOOT_CMD(
    mycommand, 1, 0, do_mycommand,
    "My custom command",
    "Usage: mycommand"
);
#endif
```

**步骤3：修改Makefile**
```makefile
# cmd/Makefile
obj-$(CONFIG_CMD_MYCOMMAND) += mycommand.o
```

---

## 六、Makefile修改

本章无需修改Makefile。

---

## 七、编译与验证

```bash
# 配置
make mx6ull_alientek_emmc_defconfig

# 图形化配置
make menuconfig

# 编译
make -j16

# 烧写测试
./imxdownload u-boot.bin /dev/sdd
```

---

## 八、常见问题

### 8.1 menuconfig打不开

**解决：** 安装ncurses库
```bash
sudo apt-get install libncurses5-dev
```

### 8.2 修改配置后不生效

**原因：** .config被覆盖

**解决：** 保存配置文件
```bash
make savedefconfig
cp defconfig configs/xxx_defconfig
```

### 8.3 配置项冲突

**原因：** defconfig和.h文件中都定义了宏

**解决：** 统一使用一种方式配置

---

## 相关笔记

- [[33_U-Boot移植]] — U-Boot移植
- [[35_Linux内核顶层Makefile详解]] — Linux内核配置

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第34章
- Linux内核Kconfig文档
