---
tags:
  - Linux
  - ARM
  - 驱动开发
  - 并发
  - 竞争
  - 原子操作
  - 自旋锁
  - 信号量
status: 已完成
---

# Linux并发与竞争

## 实验目标

学习Linux内核中的**并发与竞争**处理机制。

> [!tip] 前置知识
> 本篇基于 [[46_Linux蜂鸣器实验]] 的内容，假设你已经掌握：
> - Linux驱动基础
> - 多线程概念

---

## 一、并发与竞争的概念

### 1.1 什么是并发？

并发是指**多个执行单元同时访问同一资源**。

```
线程A ──→ 读取共享变量 ←── 线程B
           │
           ▼
        竞争条件！
```

### 1.2 什么是竞争？

多个执行单元对**共享资源**的访问产生**竞态条件**，导致不可预期的结果。

### 1.3 并发产生的原因

| 原因 | 说明 |
|------|------|
| 多线程 | 多个线程访问共享资源 |
| 中断 | 中断处理函数访问共享资源 |
| SMP | 多核CPU同时访问 |

---

## 二、保护机制

### 2.1 原子操作

```c
// 原子变量
atomic_t value = ATOMIC_INIT(1);

// 原子操作函数
atomic_inc(&value);          // 原子加1
atomic_dec(&value);          // 原子减1
atomic_read(&value);         // 原子读取
atomic_set(&value, 10);     // 原子设置

// 原子位操作
set_bit(nr, addr);           // 设置位
clear_bit(nr, addr);         // 清除位
change_bit(nr, addr);        // 翻转位
test_bit(nr, addr);          // 测试位
```

### 2.2 自旋锁

```c
// 定义自旋锁
spinlock_t lock;
spin_lock_init(&lock);

// 获取锁
spin_lock(&lock);
// 临界区代码
spin_unlock(&lock);

// 保存中断状态
spin_lock_irqsave(&lock, flags);
// 临界区代码
spin_unlock_irqrestore(&lock, flags);
```

> [!warning] 自旋锁注意事项
> - 自旋锁会导致忙等待（CPU空转）
> - 持有自旋锁时不能睡眠
> - 适用于短时间持有

### 2.3 信号量

```c
// 定义信号量
struct semaphore sem;
sema_init(&sem, 1);

// 获取信号量（可能会睡眠）
down(&sem);
// 临界区代码
up(&sem);

// 尝试获取（不阻塞）
if (down_trylock(&sem) == 0) {
    // 获取成功
    up(&sem);
}
```

> [!note] 信号量 vs 自旋锁
> | 特性 | 自旋锁 | 信号量 |
> |------|--------|--------|
> | 等待方式 | 忙等待 | 睡眠等待 |
> | CPU占用 | 高 | 低 |
> | 适用场景 | 短临界区 | 长临界区 |
> | 可否睡眠 | 否 | 是 |

### 2.4 互斥体

```c
// 定义互斥体
struct mutex my_mutex;
mutex_init(&my_mutex);

// 获取互斥锁
mutex_lock(&my_mutex);
// 临界区代码
mutex_unlock(&my_mutex);

// 尝试获取
if (mutex_trylock(&my_mutex)) {
    // 获取成功
    mutex_unlock(&my_mutex);
}
```

---

## 三、使用场景

| 场景 | 推荐使用 |
|------|----------|
| 短临界区、中断上下文 | 自旋锁 |
| 长临界区、可能睡眠 | 信号量或互斥体 |
| 原子变量操作 | 原子操作 |
| 多核SMP | 自旋锁 |

---

## 四、LED驱动并发保护示例

```c
static struct mutex led_mutex;

static int __init led_init(void)
{
    mutex_init(&led_mutex);
    ...
}

static ssize_t led_write(struct file *filp, const char __user *buf,
                          size_t count, loff_t *ppos)
{
    mutex_lock(&led_mutex);  // 加锁

    // 操作LED
    copy_from_user(databuf, buf, count);
    led_switch(databuf[0]);

    mutex_unlock(&led_mutex);  // 解锁

    return count;
}
```

---

## 相关笔记

- [[48_Linux并发与竞争实验]] — 并发实验
- [[49_Linux按键输入实验]] — 按键驱动

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第47章
- Linux内核文档：Documentation/kernel-hacking/locking.rst
