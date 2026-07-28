---
tags:
  - Linux
  - ARM
  - 驱动开发
  - 中断
  - GPIO中断
  - tasklet
  - 工作队列
  - 按键消抖
status: 已完成
---

# Linux中断实验

## 实验目标

学习Linux**中断驱动**框架，实现按键中断+定时器消抖，掌握中断上半部和下半部机制。

> [!tip] 前置知识
> 本篇基于 [[50_Linux_内核定时器实验]] 的内容，假设你已经掌握：
> - 内核定时器
> - 设备树配置
> - 字符设备驱动框架

---

## 一、Linux中断API函数

### 1.1 申请中断

```c
#include <linux/interrupt.h>

int request_irq(unsigned int irq,           // 中断号
                irq_handler_t handler,      // 中断处理函数
                unsigned long flags,        // 中断标志
                const char *name,           // 中断名称
                void *dev);                 // 设备数据
```

**参数说明：**

| 参数 | 说明 |
|------|------|
| irq | 中断号 |
| handler | 中断处理函数 |
| flags | 中断标志（触发方式等） |
| name | 中断名称（可在/proc/interrupts中查看） |
| dev | 设备数据（共享中断时用于区分设备） |

**返回值：** 0成功，负值失败（-EBUSY表示已被占用）

### 1.2 中断标志

| 标志 | 说明 |
|------|------|
| `IRQF_SHARED` | 共享中断 |
| `IRQF_ONESHOT` | 单次中断 |
| `IRQF_TRIGGER_NONE` | 无触发 |
| `IRQF_TRIGGER_RISING` | 上升沿触发 |
| `IRQF_TRIGGER_FALLING` | 下降沿触发 |
| `IRQF_TRIGGER_HIGH` | 高电平触发 |
| `IRQF_TRIGGER_LOW` | 低电平触发 |

**组合使用：**
```c
// 下降沿触发
request_irq(irq, handler, IRQF_TRIGGER_FALLING, "mykey", &dev);

// 上升沿和下降沿都触发
request_irq(irq, handler, IRQF_TRIGGER_FALLING | IRQF_TRIGGER_RISING, "mykey", &dev);
```

### 1.3 释放中断

```c
void free_irq(unsigned int irq, void *dev);
```

### 1.4 中断处理函数

```c
irqreturn_t (*irq_handler_t)(int irq, void *dev_id);

// 返回值
enum irqreturn {
    IRQ_NONE      = (0 << 0),  // 不是本设备的中断
    IRQ_HANDLED   = (1 << 0),  // 中断处理完成
    IRQ_WAKE_THREAD = (1 << 1), // 唤醒线程
};

// 一般返回
return IRQ_RETVAL(IRQ_HANDLED);
```

### 1.5 中断使能与禁止

| 函数 | 功能 | 说明 |
|------|------|------|
| `enable_irq(irq)` | 使能指定中断 | - |
| `disable_irq(irq)` | 禁止指定中断 | 等待当前处理完成 |
| `disable_irq_nosync(irq)` | 禁止指定中断 | 不等待，立即返回 |
| `local_irq_enable()` | 使能本地CPU中断 | - |
| `local_irq_disable()` | 禁止本地CPU中断 | - |
| `local_irq_save(flags)` | 禁止��保存状态 | **推荐使用** |
| `local_irq_restore(flags)` | 恢复中断状态 | **推荐使用** |

> [!warning] 使用local_irq_save/restore
> ```c
> unsigned long flags;
> local_irq_save(flags);     // 禁止中断，保存状态
> /* 临界区代码 */
> local_irq_restore(flags);  // 恢复中断状态
> ```
> 使用`local_irq_enable()`可能导致其他任务的中断状态被破坏！

---

## 二、上半部与下半部

### 2.1 为什么需要下半部？

```
中断触发
    │
    ▼
┌─────────────────────────────────────────┐
│ 上半部（中断处理函数）                    │
│  - 快进快出                             │
│  - 处理时间敏感的任务                    │
│  - 清除中断标志                         │
└─────────────────────────────────────────┘
    │
    ▼ 调度下半部
┌─────────────────────────────────────────┐
│ 下半部                                  │
│  - 处理耗时任务                         │
│  - 可以被其他中断打断                   │
└─────────────────────────────────────────┘
```

### 2.2 上半部/下半部划分原则

| 放在上半部 | 放在下半部 |
|-----------|-----------|
| 时间敏感 | 耗时操作 |
| 不希望被打断 | 数据处理 |
| 与硬件相关 | 其他任务 |

### 2.3 下半部实现方式

| 方式 | 执行上下文 | 可否睡眠 | 说明 |
|------|-----------|----------|------|
| **软中断** | 中断上下文 | 否 | 编译时静态注册 |
| **tasklet** | 中断上下文 | 否 | 基于软中断，推荐使用 |
| **工作队列** | 进程上下文 | **是** | 可睡眠 |

---

## 三、tasklet

### 3.1 tasklet结构体

```c
struct tasklet_struct {
    struct tasklet_struct *next;
    unsigned long state;
    atomic_t count;
    void (*func)(unsigned long);  // 处理函数
    unsigned long data;            // 参数
};
```

### 3.2 tasklet API

```c
// 定义并初始化
DECLARE_TASKLET(my_tasklet, tasklet_func, data);

// 或者分开定义和初始化
struct tasklet_struct my_tasklet;
tasklet_init(&my_tasklet, tasklet_func, data);

// 调度tasklet（在中断处理函数中调用）
tasklet_schedule(&my_tasklet);

// 销毁tasklet
tasklet_kill(&my_tasklet);
```

### 3.3 tasklet使用示例

```c
/* 定义tasklet */
struct tasklet_struct my_tasklet;

/* tasklet处理函数 */
void tasklet_func(unsigned long data)
{
    struct my_device *dev = (struct my_device *)data;
    // 处理耗时任务
    // ...
}

/* 中断处理函数（上半部） */
irqreturn_t irq_handler(int irq, void *dev_id)
{
    struct my_device *dev = (struct my_device *)dev_id;

    // 调度tasklet（下半部）
    tasklet_schedule(&dev->my_tasklet);

    return IRQ_RETVAL(IRQ_HANDLED);
}

/* 驱动入口 */
static int __init my_init(void)
{
    // 初始化tasklet
    tasklet_init(&my_tasklet, tasklet_func, (unsigned long)&dev);

    // 申请中断
    request_irq(irq, irq_handler, IRQF_TRIGGER_FALLING, "mykey", &dev);
}

/* 驱动出口 */
static void __exit my_exit(void)
{
    tasklet_kill(&my_tasklet);
    free_irq(irq, &dev);
}
```

---

## 四、工作队列

### 4.1 work_struct结构体

```c
struct work_struct {
    atomic_long_t data;
    struct list_head entry;
    work_func_t func;  // 工作处理函数
};
```

### 4.2 工作队列API

```c
// 定义并初始化
DECLARE_WORK(my_work, work_func);

// 或者分开定义和初始化
struct work_struct my_work;
INIT_WORK(&my_work, work_func);

// 调度工作
schedule_work(&my_work);

// 取消工作
cancel_work_sync(&my_work);
```

### 4.3 工作队列使用示例

```c
/* 定义工作 */
struct work_struct my_work;

/* 工作处理函数 */
void work_func(struct work_struct *work)
{
    // 可以睡眠
    // 处理耗时任务
    // ...
}

/* 中断处理函数 */
irqreturn_t irq_handler(int irq, void *dev_id)
{
    // 调度工作
    schedule_work(&my_work);
    return IRQ_RETVAL(IRQ_HANDLED);
}
```

---

## 五、tasklet vs 工作队列

| 特性 | tasklet | 工作队列 |
|------|---------|----------|
| 执行上下文 | 中断上下文 | 进程上下文 |
| 可否睡眠 | **否** | **是** |
| 延迟 | 低 | 稍高 |
| 适用场景 | 快速处理 | 耗时操作 |

---

## 六、设备树中断配置

### 6.1 中断控制器节点

```dts
intc: interrupt-controller@00a01000 {
    compatible = "arm,cortex-a7-gic";
    #interrupt-cells = <3>;        // 3个cell
    interrupt-controller;
    reg = <0x00a01000 0x1000>,
          <0x00a02000 0x100>;
};
```

**#interrupt-cells = 3含义：**
1. 中断类型（0=SPI, 1=PPI）
2. 中断号
3. 触发方式（1=上升沿, 2=下降沿, 4=高电平, 8=低电平）

### 6.2 GPIO中断控制器

```dts
gpio5: gpio@020ac000 {
    compatible = "fsl,imx6ul-gpio", "fsl,imx35-gpio";
    reg = <0x020ac000 0x4000>;
    interrupts = <GIC_SPI 74 IRQ_TYPE_LEVEL_HIGH>,
                 <GIC_SPI 75 IRQ_TYPE_LEVEL_HIGH>;
    gpio-controller;
    #gpio-cells = <2>;
    interrupt-controller;
    #interrupt-cells = <2>;  // GPIO中断用2个cell
};
```

### 6.3 设备节点使用中断

```dts
key {
    compatible = "atkalpha-key";
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_key>;
    key-gpio = <&gpio1 18 GPIO_ACTIVE_LOW>;
    interrupt-parent = <&gpio1>;          // 中断控制器
    interrupts = <18 IRQ_TYPE_EDGE_BOTH>; // 双边沿触发
    status = "okay";
};
```

---

## 七、获取中断号

### 7.1 从设备树获取

```c
// 方法1：irq_of_parse_and_map
int irq = irq_of_parse_and_map(nd, 0);

// 方法2：gpio_to_irq
int irq = gpio_to_irq(gpio);
```

### 7.2 中断类型定义

```c
enum {
    IRQ_TYPE_NONE           = 0x00000000,
    IRQ_TYPE_EDGE_RISING    = 0x00000001,
    IRQ_TYPE_EDGE_FALLING   = 0x00000002,
    IRQ_TYPE_EDGE_BOTH      = (IRQ_TYPE_EDGE_FALLING | IRQ_TYPE_EDGE_RISING),
    IRQ_TYPE_LEVEL_HIGH     = 0x00000004,
    IRQ_TYPE_LEVEL_LOW      = 0x00000008,
};
```

---

## 八、完整驱动实现

### 8.1 设备结构体

```c
struct irq_keydesc {
    int gpio;                              // GPIO编号
    int irqnum;                            // 中断号
    unsigned char value;                   // 按键值
    char name[10];                         // 名字
    irqreturn_t (*handler)(int, void *);   // 中断处理函数
};

struct imx6uirq_dev {
    dev_t devid;
    struct cdev cdev;
    struct class *class;
    struct device *device;
    int major;
    int minor;
    struct device_node *nd;
    atomic_t keyvalue;           // 按键值
    atomic_t releasekey;         // 释放标志
    struct timer_list timer;     // 消抖定时器
    struct irq_keydesc irqkeydesc[KEY_NUM];  // 按键描述
    unsigned char curkeynum;     // 当前按键号
};
```

### 8.2 中断处理函数（上半部）

```c
static irqreturn_t key0_handler(int irq, void *dev_id)
{
    struct imx6uirq_dev *dev = (struct imx6uirq_dev *)dev_id;

    dev->curkeynum = 0;
    dev->timer.data = (volatile long)dev_id;
    mod_timer(&dev->timer, jiffies + msecs_to_jiffies(10));  // 10ms消抖

    return IRQ_RETVAL(IRQ_HANDLED);
}
```

> [!note] 上半部设计要点
> - 只启动定时器，不处理按键
> - 快进快出
> - 消抖交给定时器（下半部）

### 8.3 定时器处理函数（下半部）

```c
void timer_function(unsigned long arg)
{
    unsigned char value;
    unsigned char num;
    struct irq_keydesc *keydesc;
    struct imx6uirq_dev *dev = (struct imx6uirq_dev *)arg;

    num = dev->curkeynum;
    keydesc = &dev->irqkeydesc[num];

    value = gpio_get_value(keydesc->gpio);  // 读取GPIO值

    if (value == 0) {
        // 按键按下
        atomic_set(&dev->keyvalue, keydesc->value);
    } else {
        // 按键释放
        atomic_set(&dev->keyvalue, 0x80 | keydesc->value);
        atomic_set(&dev->releasekey, 1);  // 标记一次完整按键
    }
}
```

### 8.4 按键IO初始化

```c
static int keyio_init(void)
{
    unsigned char i = 0;
    int ret = 0;

    /* 1. 查找设备节点 */
    imx6uirq.nd = of_find_node_by_path("/key");
    if (imx6uirq.nd == NULL) {
        printk("key node not find!\r\n");
        return -EINVAL;
    }

    /* 2. 提取GPIO */
    for (i = 0; i < KEY_NUM; i++) {
        imx6uirq.irqkeydesc[i].gpio = of_get_named_gpio(imx6uirq.nd, "key-gpio", i);
    }

    /* 3. 初始化GPIO并获取中断号 */
    for (i = 0; i < KEY_NUM; i++) {
        memset(imx6uirq.irqkeydesc[i].name, 0, sizeof(imx6uirq.irqkeydesc[i].name));
        sprintf(imx6uirq.irqkeydesc[i].name, "KEY%d", i);

        gpio_request(imx6uirq.irqkeydesc[i].gpio, imx6uirq.irqkeydesc[i].name);
        gpio_direction_input(imx6uirq.irqkeydesc[i].gpio);

        // 从设备树获取中断号
        imx6uirq.irqkeydesc[i].irqnum = irq_of_parse_and_map(imx6uirq.nd, i);
    }

    /* 4. 申请中断 */
    imx6uirq.irqkeydesc[0].handler = key0_handler;
    imx6uirq.irqkeydesc[0].value = KEY0VALUE;

    for (i = 0; i < KEY_NUM; i++) {
        ret = request_irq(imx6uirq.irqkeydesc[i].irqnum,
                          imx6uirq.irqkeydesc[i].handler,
                          IRQF_TRIGGER_FALLING | IRQF_TRIGGER_RISING,
                          imx6uirq.irqkeydesc[i].name,
                          &imx6uirq);
    }

    /* 5. 创建定时器 */
    init_timer(&imx6uirq.timer);
    imx6uirq.timer.function = timer_function;

    return 0;
}
```

### 8.5 read函数

```c
static ssize_t imx6uirq_read(struct file *filp, char __user *buf,
                              size_t cnt, loff_t *offt)
{
    int ret = 0;
    unsigned char keyvalue = 0;
    unsigned char releasekey = 0;
    struct imx6uirq_dev *dev = (struct imx6uirq_dev *)filp->private_data;

    keyvalue = atomic_read(&dev->keyvalue);
    releasekey = atomic_read(&dev->releasekey);

    if (releasekey) {  // 有按键按下
        if (keyvalue & 0x80) {  // 按键值有效
            keyvalue &= ~0x80;  // 清除最高位
            ret = copy_to_user(buf, &keyvalue, sizeof(keyvalue));
        } else {
            goto data_error;
        }
        atomic_set(&dev->releasekey, 0);  // 清除标志
    } else {
        goto data_error;
    }
    return 0;

data_error:
    return -EINVAL;
}
```

---

## 九、测试应用程序

```c
#include <stdio.h>
#include <unistd.h>
#include <fcntl.h>

int main(int argc, char *argv[])
{
    int fd, ret;
    unsigned char data;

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
        ret = read(fd, &data, sizeof(data));
        if (ret >= 0 && data) {
            printf("key value = 0x%X\n", data);
        }
    }

    close(fd);
    return 0;
}
```

---

## 十、编译与测试

```bash
# 编译驱动
make

# 编译测试APP
arm-linux-gnueabihf-gcc imx6uirqApp.c -o imx6uirqApp

# 加载驱动
depmod
modprobe imx6uirq.ko

# 查看中断注册情况
cat /proc/interrupts

# 测试
./imx6uirqApp /dev/imx6uirq
# 按下KEY0，输出: key value = 0x1

# 卸载驱动
rmmod imx6uirq.ko
```

---

## 十一、中断处理流程图

```
按键按下（下降沿）
    │
    ▼
GPIO中断触发
    │
    ▼
key0_handler（上半部）
    ├ 记录当前按键号
    ├ 启动10ms定时器
    └ 返回IRQ_HANDLED
    │
    ▼
10ms后定时器触发
    │
    ▼
timer_function（下半部）
    ├ 读取GPIO值
    ├ 按下 → 设置keyvalue
    └ 释放 → 设置keyvalue+releasekey
    │
    ▼
应用程序read()
    ├ 检查releasekey
    └ 返回keyvalue
```

---

## 十二、关键API总结

| API | 功能 | 使用场景 |
|-----|------|----------|
| `request_irq()` | 申请中断 | 驱动初始化 |
| `free_irq()` | 释放中断 | 驱动卸载 |
| `gpio_to_irq()` | GPIO转中断号 | 获取中断号 |
| `irq_of_parse_and_map()` | 从设备树获取中断号 | 获取中断号 |
| `tasklet_init/schedule` | tasklet下半部 | 快速处理 |
| `INIT_WORK/schedule_work` | 工作队列下半部 | 耗时处理 |
| `local_irq_save/restore` | 中断状态保存恢复 | 临界区保护 |

---

## 十三、常见问题

### 13.1 中断申请失败

**可能原因：**
1. 中断号错误
2. 中断已被占用
3. 设备树配置错误

### 13.2 中断不触发

**检查项：**
1. 中断触发方式是否正确
2. GPIO配置是否正确
3. 设备树interrupt-parent是否正确

### 13.3 按键抖动

**解决：** 使用定时器消抖（10ms）

---

## 相关笔记

- [[50_Linux_内核定时器实验]] — 内核定时器
- [[52_Linux阻塞和非阻塞IO实验]] — IO模型
- [[47_Linux并发与竞争]] — 原子操作、自旋锁

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第51章
- Linux内核文档：Documentation/driver-api/
