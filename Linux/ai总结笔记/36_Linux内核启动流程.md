---
tags:
  - Linux
  - ARM
  - 系统移植
  - Linux内核
  - 启动流程
status: 已完成
---

# Linux内核启动流程

## 实验目标

分析Linux内核的**启动流程**，了解从U-Boot到内核的完整启动过程。

> [!tip] 前置知识
> 本篇基于 [[35_Linux内核顶层Makefile详解]] 的内容，假设你已经掌握：
> - Linux内核编译
> - ARM汇编基础

---

## 一、链接脚本分析

### 1.1 链接脚本位置

```
arch/arm/kernel/vmlinux.lds  ← 编译后生成
```

### 1.2 关键内容

```ld
OUTPUT_ARCH(arm)
ENTRY(stext)           ← 入口点

SECTIONS
{
    .head.text : {
        _text = .;
        HEAD_TEXT
    }
    .text : {           ← 代码段
        _stext = .;
        ...
    }
    ...
}
```

> [!note] 关键点
> - 入口点：`stext`
> - 位置：`arch/arm/kernel/head.S`

---

## 二、内核启动要求

### 2.1 U-Boot传递的参数

Linux内核启动前，U-Boot需要设置：

| 寄存器 | 值 | 说明 |
|--------|-----|------|
| r0 | 0 | 保留 |
| r1 | machine nr | 机器ID |
| r2 | dtb地址 | 设备树首地址 |

### 2.2 内核启动条件

| 条件 | 要求 |
|------|------|
| MMU | 关闭 |
| D-Cache | 关闭 |
| I-Cache | 任意 |
| 中断 | 关闭 |

---

## 三、启动流程概述

### 3.1 启动流程图

```
U-Boot
  │
  ▼ bootz命令
  │
  │ r0=0, r1=machine_id, r2=dtb_addr
  │
  ▼
┌─────────────────────────────────────┐
│ stext (arch/arm/kernel/head.S)      │
│  ├── 1. 设置SVC模式                 │
│  ├── 2. 关闭中断                    │
│  ├── 3. 验证CPU ID                  │
│  ├── 4. 验证machine type            │
│  └── 5. 创建页表                    │
└─────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────┐
│ __mmap_switched                      │
│  ├── 1. 设置栈指针                  │
│  ├── 2. 清零BSS段                   │
│  └── 3. 跳转到start_kernel          │
└─────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────┐
│ start_kernel (init/main.c)          │
│  ├── 1. 初始化锁                    │
│  ├── 2. 初始化控制台                │
│  ├── 3. 初始化内存管理              │
│  ├── 4. 初始化进程调度              │
│  ├── 5. 初始化中断                  │
│  ├── 6. 初始化设备驱动              │
│  └── 7. 挂载根文件系统              │
└─────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────┐
│ kernel_init                         │
│  ├── 1. 初始化设备                  │
│  └── 2. 启动init进程               │
└─────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────┐
│ /sbin/init (PID=1)                  │
│  └── 启动用户空间                   │
└─────────────────────────────────────┘
```

---

## 四、关键函数分析

### 4.1 stext函数

**位置：** `arch/arm/kernel/head.S`

```asm
ENTRY(stext)
    @ 设置SVC模式，关闭中断
    safe_svcmode_maskall r9

    @ 读取CPU ID
    mrc p15, 0, r9, c0, c0

    @ 查找处理器信息
    bl  __lookup_processor_type

    @ 验证machine type
    bl  __vet_atags

    @ 创建页表
    bl  __create_page_tables

    @ 跳转到__mmap_switched
    b   __mmap_switched
ENDPROC(stext)
```

### 4.2 start_kernel函数

**位置：** `init/main.c`

```c
asmlinkage void __init start_kernel(void)
{
    /* 1. 初始化锁 */
    lockdep_init();

    /* 2. 设置栈 */
    set_task_stack_end_magic(&init_task);

    /* 3. 初始化控制台 */
    console_init();

    /* 4. 初始化内存管理 */
    mm_init();

    /* 5. 初始化进程调度 */
    sched_init();

    /* 6. 初始化中断 */
    init_IRQ();

    /* 7. 初始化定时器 */
    init_timers();

    /* 8. 初始化设备驱动 */
    driver_init();

    /* 9. 挂载根文件系统 */
    vfs_caches_init();

    /* 10. 启动init进程 */
    rest_init();
}
```

### 4.3 rest_init函数

```c
static noinline void __init rest_init(void)
{
    /* 创建kernel_init线程（PID=1） */
    kernel_thread(kernel_init, NULL, CLONE_FS);

    /* 创建kthreadd线程（PID=2） */
    kernel_thread(kthreadd, NULL, CLONE_FS | CLONE_FILES);

    /* 当前线程变成idle进程（PID=0） */
    cpu_idle();
}
```

### 4.4 kernel_init函数

```c
static int __ref kernel_init(void *unused)
{
    /* 等待kthreadd就绪 */
    wait_for_completion(&kthreadd_done);

    /* 初始化设备 */
    kernel_init_freeable();

    /* 打开控制台 */
    if (sys_open((const char __user *) "/dev/console", O_RDWR, 0) < 0)
        pr_err("Warning: unable to open an initial console.\n");

    /* 启动init进程 */
    if (!ramdisk_execute_command)
        ramdisk_execute_command = "/init";

    if (sys_access((const char __user *) ramdisk_execute_command, 0) != 0) {
        ramdisk_execute_command = NULL;
        prepare_namespace();
    }

    /* 执行init程序 */
    init_post();
    return 0;
}
```

---

## 五、启动阶段详解

### 5.1 第一阶段：汇编初始化

| 步骤 | 函数 | 功能 |
|------|------|------|
| 1 | stext | 设置SVC模式、关闭中断 |
| 2 | __lookup_processor_type | 验证CPU |
| 3 | __vet_atags | 验证设备树 |
| 4 | __create_page_tables | 创建临时页表 |
| 5 | __mmap_switched | 切换到虚拟地址 |

### 5.2 第二阶段：C语言初始化

| 步骤 | 函数 | 功能 |
|------|------|------|
| 1 | start_kernel | 内核主函数 |
| 2 | setup_arch | 架构相关初始化 |
| 3 | mm_init | 内存管理初始化 |
| 4 | sched_init | 调度器初始化 |
| 5 | init_IRQ | 中断初始化 |
| 6 | driver_init | 驱动初始化 |
| 7 | vfs_caches_init | 文件系统初始化 |

### 5.3 第三阶段：用户空间

| 步骤 | 函数 | 功能 |
|------|------|------|
| 1 | rest_init | 创建init进程 |
| 2 | kernel_init | 初始化设备 |
| 3 | init_post | 执行init程序 |

---

## 六、设备树传递

### 6.1 U-Boot传递设备树

```c
// U-Boot中
fdt_addr = getenv("fdtaddr");
char *args[] = { "bootz", addr, "-", fdt_addr, NULL };
do_bootz(NULL, 0, 3, args);
```

### 6.2 内核接收设备树

```asm
// head.S中
@ r2 = dtb地址
bl  __vet_atags        @ 验证dtb
bl  __create_page_tables
```

---

## 七、根文件系统挂载

### 7.1 挂载流程

```
kernel_init
  │
  ▼
prepare_namespace
  │
  ├── 解析root=参数
  │
  ▼
mount_root
  │
  ├── 挂载根文件系统
  │
  ▼
init_post
  │
  └── 执行/init或/sbin/init
```

### 7.2 bootargs参数

```bash
# 设置bootargs
setenv bootargs 'console=ttymxc0,115200 root=/dev/mmcblk1p2 rootwait rw'
saveenv
```

| 参数 | 说明 |
|------|------|
| `console` | 控制台设备 |
| `root` | 根文件系统设备 |
| `rootwait` | 等待设备就绪 |
| `rw` | 读写挂载 |

---

## 八、启动参数传递

### 8.1 内核启动参数

```
bootargs = "console=ttymxc0,115200 root=/dev/mmcblk1p2 rootwait rw"
```

### 8.2 参数解析

| 参数 | 功能 |
|------|------|
| `console=ttymxc0,115200` | 控制台设备和波特率 |
| `root=/dev/mmcblk1p2` | 根文件系统位置 |
| `rootwait` | 等待根设备就绪 |
| `rw` | 读写模式挂载 |
| `init=/linuxrc` | 指定init程序 |

---

## 九、Makefile修改

本章为源码分析，无需修改Makefile。

---

## 十、常见问题

### 9.1 内核启动卡住

**检查项：**
1. bootargs参数是否正确
2. 根文件系统是否存在
3. 控制台配置是否正确

### 9.2 无法挂载根文件系统

**检查项：**
1. root设备路径是否正确
2. 根文件系统格式是否支持
3. 设备驱动是否加载

---

## 相关笔记

- [[35_Linux内核顶层Makefile详解]] — 内核编译
- [[37_Linux内核移植]] — 内核移植
- [[38_根文件系统构建]] — 根文件系统

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第36章
- Linux内核源码
