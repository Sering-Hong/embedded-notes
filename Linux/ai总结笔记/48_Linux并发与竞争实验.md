---
tags:
  - Linux
  - ARM
  - 驱动开发
  - 并发
  - 原子操作
  - 自旋锁
  - 互斥体
status: 已完成
---

# Linux并发与竞争实验

## 实验目标

通过LED驱动实验，验证**原子操作、自旋锁、互斥体**的使用。

> [!tip] 前置知识
> 本篇基于 [[47_Linux并发与竞争]] 的内容，假设你已经掌握：
> - 并发与竞争概念
> - 原子操作、自旋锁、互斥体

---

## 一、原子操作实验

### 1.1 使用原子变量实现一次打开

```c
static atomic_t led_available = ATOMIC_INIT(1);

static int led_open(struct inode *inode, struct file *filp)
{
    if (!atomic_dec_and_test(&led_available)) {
        atomic_inc(&led_available);
        return -EBUSY;  // 已经被打开
    }
    return 0;
}

static int led_release(struct inode *inode, struct file *filp)
{
    atomic_inc(&led_available);  // 释放
    return 0;
}
```

---

## 二、自旋锁实验

### 2.1 使用自旋锁保护LED操作

```c
static spinlock_t led_lock;
static int led_count = 0;

static int led_open(struct inode *inode, struct file *filp)
{
    unsigned long flags;

    spin_lock_irqsave(&led_lock, flags);
    if (led_count) {
        spin_unlock_irqrestore(&led_lock, flags);
        return -EBUSY;
    }
    led_count++;
    spin_unlock_irqrestore(&led_lock, flags);

    return 0;
}
```

---

## 三、互斥体实验

### 3.1 使用互斥体保护LED操作

```c
static struct mutex led_mutex;
static int led_count = 0;

static int led_open(struct inode *inode, struct file *filp)
{
    mutex_lock(&led_mutex);
    if (led_count) {
        mutex_unlock(&led_mutex);
        return -EBUSY;
    }
    led_count++;
    mutex_unlock(&led_mutex);

    return 0;
}
```

---

## 四、三种方式对比

| 方式 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| 原子操作 | 简单、高效 | 只能保护简单变量 | 计数器、标志位 |
| 自旋锁 | 不会睡眠 | 忙等待浪费CPU | 中断上下文、短临界区 |
| 互斥体 | 不浪费CPU | 可能睡眠 | 进程上下文、长临界区 |

---

## 五、编译与测试

```bash
# 加载驱动
insmod led.ko

# 第一个终端打开设备
./test_app /dev/led

# 第二个终端尝试打开（会失败）
./test_app /dev/led
# 输出: open failed!
```

---

## 相关笔记

- [[47_Linux并发与竞争]] — 并发理论
- [[49_Linux按键输入实验]] — 按键驱动

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第48章
