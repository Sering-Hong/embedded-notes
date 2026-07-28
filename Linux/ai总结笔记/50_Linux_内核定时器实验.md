---
tags:
  - Linux
  - ARM
  - 驱动开发
  - 内核定时器
  - timer_list
  - jiffies
  - ioctl
status: 已完成
---

# Linux内核定时器实验

## 实验目标

学习Linux内核**定时器API**，实现LED灯周期性闪烁，并通过应用程序控制定时周期。

> [!tip] 前置知识
> 本篇基于 [[49_Linux按键输入实验]] 的内容，假设你已经掌握：
> - 字符设备驱动框架
> - pinctrl和gpio子系统
> - 设备树配置

---

## 一、Linux时间管理

### 1.1 系统节拍率（HZ）

Linux内核使用**节拍率（tick rate）**来计时，节拍率可以在内核配置中设置：

```
make menuconfig
-> Kernel Features
   -> Timer frequency
```

| 节拍率 | 时间精度 | 说明 |
|--------|----------|------|
| 100Hz | 10ms | 默认，负载低 |
| 250Hz | 4ms | 折中 |
| 300Hz | 3.3ms | 折中 |
| 1000Hz | 1ms | 精度高，负载高 |

**配置文件中的定义：**
```c
// .config
CONFIG_HZ=100

// include/asm-generic/param.h
#define HZ      CONFIG_HZ      // HZ = 100
#define USER_HZ 100
#define CLOCKS_PER_SEC (USER_HZ)
```

### 1.2 jiffies变量

**jiffies**是内核全局变量，记录系统启动以来的节拍数。

```c
// include/linux/jiffies.h
extern u64 __jiffy_data jiffies_64;      // 64位
extern unsigned long volatile __jiffy_data jiffies;  // 32位
```

**jiffies结构：**
```
jiffies_64 (64位)
┌────────────────────────────────────┐
│        高32位        │   低32位    │
└────────────────────────────────────┘
                       ↑
                    jiffies (32位系统访问)
```

**运行时间计算：**
```c
// 系统运行时间 = jiffies / HZ (秒)
unsigned long runtime = jiffies / HZ;
```

### 1.3 jiffies溢出处理

32位jiffies在HZ=1000时，约49.7天就会溢出（绕回）。

**处理绕回的API：**

| 函数 | 功能 |
|------|------|
| `time_after(unknown, known)` | unknown超过known返回真 |
| `time_before(unknown, known)` | unknown未超过known返回真 |
| `time_after_eq(unknown, known)` | 大于等于 |
| `time_before_eq(unknown, known)` | 小于等于 |

**超时判断示例：**
```c
unsigned long timeout;
timeout = jiffies + (2 * HZ);  // 2秒后超时

/* 执行某些操作... */

if (time_before(jiffies, timeout)) {
    /* 未超时 */
} else {
    /* 已超时 */
}
```

### 1.4 jiffies与时间单位转换

| 函数 | 功能 |
|------|------|
| `jiffies_to_msecs(j)` | jiffies → 毫秒 |
| `jiffies_to_usecs(j)` | jiffies → 微秒 |
| `jiffies_to_nsecs(j)` | jiffies → 纳秒 |
| `msecs_to_jiffies(ms)` | 毫秒 → jiffies |
| `usecs_to_jiffies(us)` | 微秒 → jiffies |
| `nsecs_to_jiffies(ns)` | 纳秒 → jiffies |

---

## 二、内核定时器

### 2.1 timer_list结构体

```c
// include/linux/timer.h
struct timer_list {
    struct list_head entry;
    unsigned long expires;           // 超时时间（节拍数）
    struct tvec_base *base;
    void (*function)(unsigned long); // 定时处理函数
    unsigned long data;              // 传递给function的参数
    int slack;
};
```

> [!warning] 重要特性
> - 内核定时器是**一次性的**，超时后自动关闭
> - 要实现周期性定时，需要在回调函数中**重新启动**

### 2.2 定时器API函数

| 函数 | 功能 | 说明 |
|------|------|------|
| `init_timer(timer)` | 初始化定时器 | 必须先调用 |
| `add_timer(timer)` | 注册并启动定时器 | 开始计时 |
| `del_timer(timer)` | 删除定时器 | 不等待回调完成 |
| `del_timer_sync(timer)` | 同步删除定时器 | 等待回调完成 |
| `mod_timer(timer, expires)` | 修改超时时间 | 未激活会激活 |

### 2.3 定时器使用流程

```
┌─────────────────────────────────────────────┐
│ 1. 定义timer_list变量                        │
├─────────────────────────────────────────────┤
│ 2. init_timer() 初始化                       │
├─────────────────────────────────────────────┤
│ 3. 设置function回调函数                      │
├─────────────────────────────────────────────┤
│ 4. 设置expires超时时间                       │
├─────────────────────────────────────────────┤
│ 5. add_timer() 启动定时器                    │
├─────────────────────────────────────────────┤
│ 6. 回调函数中mod_timer()实现周期性           │
├─────────────────────────────────────────────┤
│ 7. del_timer_sync() 删除定时器               │
└─────────────────────────────────────────────┘
```

**示例代码：**
```c
struct timer_list timer;

/* 定时器回调函数 */
void timer_callback(unsigned long arg)
{
    struct my_device *dev = (struct my_device *)arg;

    // 处理定时任务
    // ...

    // 重启定时器（实现周期性）
    mod_timer(&dev->timer, jiffies + msecs_to_jiffies(2000));
}

/* 初始化 */
void timer_init(void)
{
    init_timer(&timer);                    // 初始化
    timer.function = timer_callback;       // 设置回调
    timer.data = (unsigned long)&dev;      // 设置参数
    timer.expires = jiffies + msecs_to_jiffies(2000);  // 2秒
    add_timer(&timer);                     // 启动
}

/* 退出 */
void timer_exit(void)
{
    del_timer_sync(&timer);  // 同步删除
}
```

---

## 三、内核短延时函数

| 函数 | 延时精度 |
|------|----------|
| `ndelay(n)` | 纳秒级 |
| `udelay(n)` | 微秒级 |
| `mdelay(n)` | 毫秒级 |

> [!note] 注意
> - 这些延时函数是**忙等待**，会占用CPU
> - 长延时应使用`msleep()`或`schedule_timeout()`

---

## 四、ioctl接口

### 4.1 ioctl简介

ioctl用于应用程序向驱动发送**控制命令**。

```c
// 应用程序
ioctl(fd, cmd, arg);

// 驱动
static long xxx_ioctl(struct file *filp, unsigned int cmd, unsigned long arg)
{
    switch (cmd) {
        case CMD1:
            // 处理命令1
            break;
        case CMD2:
            // 处理命令2
            break;
    }
    return 0;
}
```

### 4.2 命令定义

```c
// 使用_IO宏定义命令
#define CLOSE_CMD       (_IO(0xEF, 0x1))  // 关闭定时器
#define OPEN_CMD        (_IO(0xEF, 0x2))  // 打开定时器
#define SETPERIOD_CMD   (_IO(0xEF, 0x3))  // 设置周期
```

---

## 五、完整驱动实现

### 5.1 设备结构体

```c
struct timer_dev {
    dev_t devid;              // 设备号
    struct cdev cdev;         // cdev
    struct class *class;      // 类
    struct device *device;    // 设备
    int major;                // 主设备号
    int minor;                // 次设备号
    struct device_node *nd;   // 设备节点
    int led_gpio;             // LED GPIO编号
    int timeperiod;           // 定时周期(ms)
    struct timer_list timer;  // 内核定时器
    spinlock_t lock;          // 自旋锁
};
```

### 5.2 定时器回调函数

```c
void timer_function(unsigned long arg)
{
    struct timer_dev *dev = (struct timer_dev *)arg;
    static int sta = 1;
    int timerperiod;
    unsigned long flags;

    sta = !sta;  // 状态取反
    gpio_set_value(dev->led_gpio, sta);  // 翻转LED

    // 重启定时器（周期性）
    spin_lock_irqsave(&dev->lock, flags);
    timerperiod = dev->timeperiod;
    spin_unlock_irqrestore(&dev->lock, flags);

    mod_timer(&dev->timer, jiffies + msecs_to_jiffies(timerperiod));
}
```

### 5.3 ioctl函数

```c
static long timer_unlocked_ioctl(struct file *filp,
                                  unsigned int cmd, unsigned long arg)
{
    struct timer_dev *dev = (struct timer_dev *)filp->private_data;
    int timerperiod;
    unsigned long flags;

    switch (cmd) {
        case CLOSE_CMD:     // 关闭定时器
            del_timer_sync(&dev->timer);
            break;

        case OPEN_CMD:      // 打开定时器
            spin_lock_irqsave(&dev->lock, flags);
            timerperiod = dev->timeperiod;
            spin_unlock_irqrestore(&dev->lock, flags);
            mod_timer(&dev->timer, jiffies + msecs_to_jiffies(timerperiod));
            break;

        case SETPERIOD_CMD: // 设置定时周期
            spin_lock_irqsave(&dev->lock, flags);
            dev->timeperiod = arg;
            spin_unlock_irqrestore(&dev->lock, flags);
            mod_timer(&dev->timer, jiffies + msecs_to_jiffies(arg));
            break;
    }
    return 0;
}
```

### 5.4 驱动入口函数

```c
static int __init timer_init(void)
{
    /* 1. 初始化自旋锁 */
    spin_lock_init(&timerdev.lock);

    /* 2. 注册字符设备 */
    alloc_chrdev_region(&timerdev.devid, 0, 1, "timer");
    timerdev.major = MAJOR(timerdev.devid);
    timerdev.minor = MINOR(timerdev.devid);

    cdev_init(&timerdev.cdev, &timer_fops);
    cdev_add(&timerdev.cdev, timerdev.devid, 1);

    timerdev.class = class_create(THIS_MODULE, "timer");
    timerdev.device = device_create(timerdev.class, NULL,
                                     timerdev.devid, NULL, "timer");

    /* 3. 初始化定时器（不启动） */
    init_timer(&timerdev.timer);
    timerdev.timer.function = timer_function;
    timerdev.timer.data = (unsigned long)&timerdev;

    return 0;
}
```

---

## 六、测试应用程序

```c
#include <stdio.h>
#include <unistd.h>
#include <fcntl.h>
#include <linux/ioctl.h>

#define CLOSE_CMD       (_IO(0xEF, 0x1))
#define OPEN_CMD        (_IO(0xEF, 0x2))
#define SETPERIOD_CMD   (_IO(0xEF, 0x3))

int main(int argc, char *argv[])
{
    int fd, ret;
    unsigned int cmd, arg;

    if (argc != 2) {
        printf("Usage: %s <device>\n", argv[0]);
        return -1;
    }

    fd = open(argv[1], O_RDWR);
    if (fd < 0) {
        printf("Open failed!\n");
        return -1;
    }

    while (1) {
        printf("Input CMD (1=close, 2=open, 3=set period): ");
        ret = scanf("%d", &cmd);

        if (cmd == 1)
            cmd = CLOSE_CMD;
        else if (cmd == 2)
            cmd = OPEN_CMD;
        else if (cmd == 3) {
            cmd = SETPERIOD_CMD;
            printf("Input period (ms): ");
            scanf("%d", &arg);
        }

        ioctl(fd, cmd, arg);
    }

    close(fd);
    return 0;
}
```

---

## 七、编译与测试

### 7.1 编译

```bash
# 编译驱动
make

# 编译测试APP
arm-linux-gnueabihf-gcc timerApp.c -o timerApp
```

### 7.2 测试命令

```bash
# 加载驱动
depmod
modprobe timer.ko

# 运行测试
./timerApp /dev/timer

# 测试流程
# 输入2 → 打开定时器（LED以1秒闪烁）
# 输入3 → 输入500 → 设置周期为500ms
# 输入1 → 关闭定时器

# 卸载驱动
rmmod timer.ko
```

---

## 八、关键API总结

| API | 功能 | 使用场景 |
|-----|------|----------|
| `jiffies` | 当前节拍数 | 计时、超时判断 |
| `HZ` | 每秒节拍数 | 时间换算 |
| `msecs_to_jiffies()` | 毫秒转节拍 | 设置定时时间 |
| `init_timer()` | 初始化定时器 | 驱动初始化 |
| `add_timer()` | 启动定时器 | 开始定时 |
| `mod_timer()` | 修改定时器 | 周期性重启 |
| `del_timer_sync()` | 删除定时器 | 驱动卸载 |

---

## 九、常见问题

### 9.1 定时器不触发

**检查项：**
1. 是否调用`add_timer()`或`mod_timer()`启动
2. `expires`是否设置正确
3. 回调函数是否正确注册

### 9.2 定时器只触发一次

**原因：** 内核定时器是一次性的

**解决：** 在回调函数中调用`mod_timer()`重启

---

## 相关笔记

- [[49_Linux按键输入实验]] — 按键驱动
- [[51_Linux中断实验]] — 中断驱动
- [[47_Linux并发与竞争]] — 自旋锁

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第50章
- Linux内核文档：Documentation/timers/
