---
tags:
  - Linux
  - ARM
  - 驱动开发
  - 阻塞IO
  - 非阻塞IO
  - 等待队列
  - poll
  - select
status: 已完成
---

# Linux阻塞和非阻塞IO实验

## 实验目标

学习Linux**阻塞和非阻塞IO**机制，掌握等待队列、poll/select实现，解决轮询方式CPU占用率高的问题。

> [!tip] 前置知识
> 本篇基于 [[51_Linux中断实验]] 的内容，假设你已经掌握：
> - Linux中断驱动
> - 内核定时器
> - 字符设备驱动框架

---

## 一、阻塞与非阻塞IO概念

### 1.1 阻塞IO

```
应用程序                    驱动程序
    │                         │
    ├─ read() ──────────────→ │
    │                         ├─ 设备未就绪
    │                         │
    │  ┌──────────────────────┘
    │  │  进入休眠状态
    │  │  (CPU资源让出)
    │  └──────────────────────┐
    │                         │
    │                         ├─ 设备就绪，唤醒进程
    │ ←──── 返回数据 ─────────┤
    │                         │
```

**特点：**
- 设备未就绪时进程**休眠等待**
- CPU资源让给其他任务
- 数据就绪后**被唤醒**并返回

### 1.2 非阻塞IO

```
应用程序                    驱动程序
    │                         │
    ├─ read() ──────────────→ │
    │                         ├─ 设备未就绪
    │ ←── 返回 -EAGAIN ──────┤
    │                         │
    ├─ 继续轮询...            │
    ├─ read() ──────────────→ │
    │                         ├─ 设备未就绪
    │ ←── 返回 -EAGAIN ──────┤
    │                         │
    ├─ read() ──────────────→ │
    │                         ├─ 设备就绪
    │ ←──── 返回数据 ─────────┤
```

**特点：**
- 设备未就绪时**立即返回**
- 应用程序不断**轮询**
- CPU占用率高

### 1.3 对比

| 特性 | 阻塞IO | 非阻塞IO |
|------|--------|----------|
| 设备未就绪 | 进程休眠 | 立即返回 |
| CPU占用 | **低** | 高 |
| 实现方式 | 等待队列 | 轮询 |
| 应用场景 | 大多数情况 | select/poll/epoll |

---

## 二、等待队列

### 2.1 等待队列头

```c
#include <linux/wait.h>

// 定义并初始化等待队列头
wait_queue_head_t r_wait;
init_waitqueue_head(&r_wait);

// 或者使用宏一次性完成
DECLARE_WAIT_QUEUE_HEAD(r_wait);
```

### 2.2 等待队列项

```c
// 定义等待队列项（属于当前进程）
DECLARE_WAITQUEUE(wait, current);
```

### 2.3 添加/移除等待队列

```c
// 将等待队列项添加到等待队列头
add_wait_queue(&r_wait, &wait);

// 从等待队列中移除
remove_wait_queue(&r_wait, &wait);
```

### 2.4 唤醒等待队列

```c
// 唤醒所有等待的进程
wake_up(&r_wait);

// 只唤醒TASK_INTERRUPTIBLE状态的进程
wake_up_interruptible(&r_wait);
```

### 2.5 等待事件（推荐）

```c
// 等待条件满足，不可被信号打断
wait_event(r_wait, condition);

// 等待条件满足，可被信号打断（推荐）
wait_event_interruptible(r_wait, condition);

// 带超时的等待
wait_event_interruptible_timeout(r_wait, condition, timeout);
```

| 函数 | 可被信号打断 | 超时 |
|------|-------------|------|
| `wait_event()` | 否 | 无 |
| `wait_event_interruptible()` | **是** | 无 |
| `wait_event_timeout()` | 否 | 有 |
| `wait_event_interruptible_timeout()` | **是** | 有 |

---

## 三、阻塞IO实现

### 3.1 设备结构体

```c
struct imx6uirq_dev {
    // ... 其他成员
    wait_queue_head_t r_wait;    // 读等待队列头
};
```

### 3.2 初始化等待队列

```c
static int keyio_init(void)
{
    // ... 其他初始化

    // 初始化等待队列头
    init_waitqueue_head(&imx6uirq.r_wait);

    return 0;
}
```

### 3.3 在中断中唤醒

```c
void timer_function(unsigned long arg)
{
    struct imx6uirq_dev *dev = (struct imx6uirq_dev *)arg;

    // 读取按键值
    value = gpio_get_value(keydesc->gpio);

    if (value == 0) {
        atomic_set(&dev->keyvalue, keydesc->value);
    } else {
        atomic_set(&dev->keyvalue, 0x80 | keydesc->value);
        atomic_set(&dev->releasekey, 1);

        // 唤醒等待队列
        wake_up_interruptible(&dev->r_wait);
    }
}
```

### 3.4 read函数实现

```c
static ssize_t imx6uirq_read(struct file *filp, char __user *buf,
                              size_t cnt, loff_t *offt)
{
    int ret = 0;
    unsigned char keyvalue = 0;
    unsigned char releasekey = 0;
    struct imx6uirq_dev *dev = (struct imx6uirq_dev *)filp->private_data;

    // 方式1：使用wait_event_interruptible（推荐）
    ret = wait_event_interruptible(dev->r_wait, atomic_read(&dev->releasekey));
    if (ret) {
        goto wait_error;
    }

    // 方式2：手动管理等待队列
    /*
    DECLARE_WAITQUEUE(wait, current);
    if (atomic_read(&dev->releasekey) == 0) {  // 没有按键按下
        add_wait_queue(&dev->r_wait, &wait);
        __set_current_state(TASK_INTERRUPTIBLE);  // 设置休眠状态
        schedule();                                 // 调度，进入休眠

        if (signal_pending(current)) {  // 被信号唤醒
            ret = -ERESTARTSYS;
            goto wait_error;
        }

        __set_current_state(TASK_RUNNING);  // 设置为运行状态
        remove_wait_queue(&dev->r_wait, &wait);  // 从等待队列移除
    }
    */

    // 读取按键值
    keyvalue = atomic_read(&dev->keyvalue);
    releasekey = atomic_read(&dev->releasekey);

    if (releasekey) {
        if (keyvalue & 0x80) {
            keyvalue &= ~0x80;
            ret = copy_to_user(buf, &keyvalue, sizeof(keyvalue));
        }
        atomic_set(&dev->releasekey, 0);
    }

    return 0;

wait_error:
    return ret;
}
```

---

## 四、非阻塞IO实现

### 4.1 驱动poll函数

```c
#include <linux/poll.h>

unsigned int imx6uirq_poll(struct file *filp, struct poll_table_struct *wait)
{
    unsigned int mask = 0;
    struct imx6uirq_dev *dev = (struct imx6uirq_dev *)filp->private_data;

    // 将等待队列添加到poll_table
    poll_wait(filp, &dev->r_wait, wait);

    // 判断是否可读
    if (atomic_read(&dev->releasekey)) {
        mask = POLLIN | POLLRDNORM;  // 有数据可读
    }

    return mask;
}

// file_operations
static struct file_operations imx6uirq_fops = {
    .owner = THIS_MODULE,
    .open = imx6uirq_open,
    .read = imx6uirq_read,
    .poll = imx6uirq_poll,  // 添加poll函数
};
```

### 4.2 read函数同时支持阻塞和非阻塞

```c
static ssize_t imx6uirq_read(struct file *filp, char __user *buf,
                              size_t cnt, loff_t *offt)
{
    int ret = 0;
    unsigned char keyvalue = 0;
    unsigned char releasekey = 0;
    struct imx6uirq_dev *dev = (struct imx6uirq_dev *)filp->private_data;

    if (filp->f_flags & O_NONBLOCK) {
        // 非阻塞访问
        if (atomic_read(&dev->releasekey) == 0)
            return -EAGAIN;  // 立即返回
    } else {
        // 阻塞访问
        ret = wait_event_interruptible(dev->r_wait, atomic_read(&dev->releasekey));
        if (ret)
            goto wait_error;
    }

    // 读取按键值
    keyvalue = atomic_read(&dev->keyvalue);
    releasekey = atomic_read(&dev->releasekey);

    if (releasekey) {
        if (keyvalue & 0x80) {
            keyvalue &= ~0x80;
            ret = copy_to_user(buf, &keyvalue, sizeof(keyvalue));
        }
        atomic_set(&dev->releasekey, 0);
    }

    return 0;

wait_error:
    return ret;
}
```

---

## 五、应用程序实现

### 5.1 阻塞方式

```c
// 阻塞方式打开（默认）
fd = open("/dev/blockio", O_RDWR);

// 读取数据（如果没有数据会休眠）
ret = read(fd, &data, sizeof(data));
```

### 5.2 非阻塞方式

```c
// 非阻塞方式打开
fd = open("/dev/noblockio", O_RDWR | O_NONBLOCK);

// 读取数据（没有数据立即返回-EAGAIN）
ret = read(fd, &data, sizeof(data));
if (ret < 0 && errno == EAGAIN) {
    // 没有数据，稍后重试
}
```

### 5.3 使用select函数

```c
#include <sys/select.h>

int main(void)
{
    int fd, ret;
    fd_set readfds;
    struct timeval timeout;
    unsigned char data;

    fd = open("/dev/noblockio", O_RDWR | O_NONBLOCK);

    while (1) {
        FD_ZERO(&readfds);
        FD_SET(fd, &readfds);

        timeout.tv_sec = 0;
        timeout.tv_usec = 500000;  // 500ms超时

        ret = select(fd + 1, &readfds, NULL, NULL, &timeout);
        switch (ret) {
            case 0:  // 超时
                printf("timeout!\r\n");
                break;
            case -1:  // 错误
                printf("error!\r\n");
                break;
            default:  // 有数据可读
                if (FD_ISSET(fd, &readfds)) {
                    ret = read(fd, &data, sizeof(data));
                    if (ret >= 0 && data)
                        printf("key value = %d\r\n", data);
                }
                break;
        }
    }

    close(fd);
    return 0;
}
```

### 5.4 使用poll函数

```c
#include <poll.h>

int main(void)
{
    int fd, ret;
    struct pollfd fds;
    unsigned char data;

    fd = open("/dev/noblockio", O_RDWR | O_NONBLOCK);

    fds.fd = fd;
    fds.events = POLLIN;  // 监视可读事件

    while (1) {
        ret = poll(&fds, 1, 500);  // 超时500ms
        if (ret) {
            // 有数据可读
            ret = read(fd, &data, sizeof(data));
            if (ret >= 0 && data)
                printf("key value = %d\r\n", data);
        } else if (ret == 0) {
            // 超时
            printf("timeout!\r\n");
        } else {
            // 错误
            printf("error!\r\n");
        }
    }

    close(fd);
    return 0;
}
```

---

## 六、select/poll/epoll对比

| 特性 | select | poll | epoll |
|------|--------|------|-------|
| 最大fd数 | 1024 | **无限制** | **无限制** |
| fd传递 | 每次拷贝 | 每次拷贝 | **注册一次** |
| 就绪检测 | 遍历 | 遍历 | **回调通知** |
| 效率 | O(n) | O(n) | **O(1)** |
| 适用场景 | 少量fd | 少量fd | **大量fd** |

---

## 七、编译与测试

### 7.1 阻塞IO测试

```bash
# 编译
make

# 加载驱动
depmod
modprobe blockio.ko

# 后台运行测试APP
./blockioApp /dev/blockio &

# 查看CPU使用率（应该接近0%）
top

# 按下按键会打印按键值
```

### 7.2 非阻塞IO测试

```bash
# 加载驱动
depmod
modprobe noblockio.ko

# 后台运行测试APP
./noblockioApp /dev/noblockio &

# 查看CPU使用率（应该接近0%）
top
```

---

## 八、CPU使用率对比

| 访问方式 | CPU使用率 | 原因 |
|----------|----------|------|
| 轮询read() | **99.6%** | 不断循环读取 |
| 阻塞IO | **0.0%** | 没数据时休眠 |
| 非阻塞IO+select | **0.0%** | 没数据时休眠（由select管理） |

---

## 九、关键API总结

| API | 功能 | 使用场景 |
|-----|------|----------|
| `init_waitqueue_head()` | 初始化等待队列头 | 驱动初始化 |
| `wait_event_interruptible()` | 等待条件满足 | read函数 |
| `wake_up_interruptible()` | 唤醒等待进程 | 中断处理函数 |
| `poll_wait()` | 添加到poll_table | poll函数 |
| `select()` | 多路复用 | 应用程序 |
| `poll()` | 多路复用 | 应用程序 |

---

## 十、常见问题

### 10.1 阻塞IO不唤醒

**检查项：**
1. 是否在中断中调用`wake_up_interruptible()`
2. 等待条件是否正确
3. 是否设置了正确的进程状态

### 10.2 select/poll返回0

**原因：** 超时，没有事件发生

**解决：** 增加超时时间或检查驱动poll函数

### 10.3 CPU使用率仍然高

**检查项：**
1. 是否正确使用了阻塞IO
2. 是否正确使用了select/poll
3. 是否打开了O_NONBLOCK标志

---

## 相关笔记

- [[51_Linux中断实验]] — 中断驱动
- [[53_异步通知实验]] — 异步通知
- [[50_Linux_内核定时器实验]] — 内核定时器

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第52章
- Linux内核文档：Documentation/filesystems/
