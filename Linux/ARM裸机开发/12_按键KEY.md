---
tags:
  - Linux
  - ARM
  - 裸机开发
status: 已完成
---

# 按键输入实验

## 实验目标

学习如何将I.MX6U的GPIO配置为**输入模式**，通过读取按键状态来控制蜂鸣器的开关。掌握GPIO输入配置、按键消抖等关键技术。

> [!tip] 前置知识
> 本篇基于 [[11蜂鸣器实验]] 的内容，假设你已经掌握：
> - GPIO输出控制（LED、蜂鸣器）
> - BSP工程管理方法
> - 基本的C语言结构体和枚举

---

## 一、GPIO输入 vs 输出

### 1.1 方向配置

|模式|GDIR寄存器|用途|
|---|---|---|
|**输入**|bit = 0|读取外部电平（如按键）|
|**输出**|bit = 1|控制外部设备（如LED）|

### 1.2 GPIO方向寄存器（GDIR）

```
GPIOx_GDIR 寄存器（32位，每位对应一个IO）
┌────┬────┬────┬────┬────┬────┬────┬────┐
│ 31 │ 30 │ 29 │... │  3 │  2 │  1 │  0 │
├────┼────┼────┼────┼────┼────┼────┼────┤
│ 0  │ 0  │ 0  │... │ 1  │ 0  │ 0  │ 0  │
└────┴────┴────┴────┴────┴────┴────┴────┘
                              ↑
                        GPIO1_IO03 = 1（输出）

配置为输入：GDIR &= ~(1 << pin)
配置为输出：GDIR |= (1 << pin)
```

---

## 二、硬件原理分析

### 2.1 按键电路

```
按键KEY0电路：

        VCC (3.3V)
          │
          ├──── 10K上拉电阻
          │
          ├──── UART1_CTS (GPIO1_IO18)
          │
         KEY0
          │
         GND
```

### 2.2 按键状态

|按键状态|GPIO1_IO18电平|原因|
|---|---|---|
|**未按下**|**高电平 (1)**|上拉电阻拉高|
|**按下**|**低电平 (0)**|接地，被拉低|

### 2.3 按键引脚信息

|属性|值|
|---|---|
|引脚名|UART1_CTS|
|GPIO复用|GPIO1_IO18|
|GPIO组|GPIO1|
|IO编号|bit[18]|
|上拉电阻|10K（硬件）|

---

## 三、GPIO驱动层设计

### 3.1 为什么需要GPIO驱动层？

> [!tip] 设计思想
> 将GPIO操作封装成通用函数，避免在每个驱动中重复编写寄存器操作代码。

```
应用层（main.c）
    ↓ 调用
按键驱动（bsp_key.c）
    ↓ 调用
GPIO驱动（bsp_gpio.c）
    ↓ 操作
硬件寄存器（GDIR、DR）
```

### 3.2 GPIO配置结构体

```c
/* GPIO方向枚举 */
typedef enum _gpio_pin_direction
{
    kGPIO_DigitalInput = 0U,    // 输入模式
    kGPIO_DigitalOutput = 1U,   // 输出模式
} gpio_pin_direction_t;

/* GPIO配置结构体 */
typedef struct _gpio_pin_config
{
    gpio_pin_direction_t direction;  // 方向：输入/输出
    uint8_t outputLogic;             // 输出电平（仅输出模式有效）
} gpio_pin_config_t;
```

### 3.3 GPIO通用函数

**头文件 — bsp_gpio.h：**

```c
#ifndef _BSP_GPIO_H
#define _BSP_GPIO_H

#include "imx6ul.h"

/* 函数声明 */
void gpio_init(GPIO_Type *base, int pin, gpio_pin_config_t *config);
int gpio_pinread(GPIO_Type *base, int pin);
void gpio_pinwrite(GPIO_Type *base, int pin, int value);

#endif
```

**源文件 — bsp_gpio.c：**

```c
#include "bsp_gpio.h"

/*
 * @description    : GPIO初始化
 * @param - base   : GPIO组（如GPIO1、GPIO2等）
 * @param - pin    : 组内编号（0~31）
 * @param - config : 配置结构体
 * @return         : 无
 */
void gpio_init(GPIO_Type *base, int pin, gpio_pin_config_t *config)
{
    if(config->direction == kGPIO_DigitalInput)  // 输入模式
    {
        // GDIR对应位清零 = 输入
        base->GDIR &= ~(1 << pin);
    }
    else  // 输出模式
    {
        // GDIR对应位置1 = 输出
        base->GDIR |= (1 << pin);
        // 设置默认输出电平
        gpio_pinwrite(base, pin, config->outputLogic);
    }
}

/*
 * @description    : 读取GPIO电平值
 * @param - base   : GPIO组
 * @param - pin    : 组内编号
 * @return         : 0-低电平，1-高电平
 */
int gpio_pinread(GPIO_Type *base, int pin)
{
    // 读取DR寄存器，右移pin位，取最低位
    return (((base->DR) >> pin) & 0x1);
}

/*
 * @description    : 设置GPIO输出电平
 * @param - base   : GPIO组
 * @param - pin    : 组内编号
 * @param - value  : 0-低电平，1-高电平
 * @return         : 无
 */
void gpio_pinwrite(GPIO_Type *base, int pin, int value)
{
    if (value == 0U)
    {
        base->DR &= ~(1U << pin);  // 输出低电平
    }
    else
    {
        base->DR |= (1U << pin);   // 输出高电平
    }
}
```

> [!note] 函数参数说明
> - `base`：GPIO组基地址，如 `GPIO1`、`GPIO2` 等
> - `pin`：组内IO编号，如 `GPIO1_IO18` 的 pin = 18
> - 使用统一的GPIO函数，避免重复代码

---

## 四、按键驱动实现

### 4.1 按键值定义

```c
/* 按键值枚举 */
enum keyvalue {
    KEY_NONE = 0,      // 无按键按下
    KEY0_VALUE,        // KEY0按下
};
```

### 4.2 按键初始化 — key_init()

```c
void key_init(void)
{
    gpio_pin_config_t key_config;

    /* 1、初始化IO复用，复用为GPIO1_IO18 */
    IOMUXC_SetPinMux(IOMUXC_UART1_CTS_B_GPIO1_IO18, 0);

    /* 2、配置UART1_CTS_B的IO属性（bit[16:0]） */
    IOMUXC_SetPinConfig(IOMUXC_UART1_CTS_B_GPIO1_IO18, 0xF080);

    /* 3、初始化GPIO，GPIO1_IO18设置为输入 */
    key_config.direction = kGPIO_DigitalInput;
    gpio_init(GPIO1, 18, &key_config);
}
```

> [!note] 电气属性 0xF080 位域解析
>
> | bit 范围 | 值 | 含义 |
> |---|---|---|
> | [16] | 0 | HYS 迟滞关闭 |
> | [15:14] | 11 | 22K 上拉 |
> | [13] | 1 | Pull 使能 |
> | [12] | 1 | Pull/Keeper 使能 |
> | [11] | 0 | 开路输出关闭 |
> | [7:6] | 10 | 速度 100MHz |
> | [5:3] | 000 | 关闭驱动（输入模式） |
> | [0] | 0 | 低转换率 |
>
> 按键需要**上拉电阻**保证默认高电平，与LED/蜂鸣器的 `0x10B0` 不同。

### 4.3 按键消抖原理

#### 理想按键 vs 实际按键

**理想按键波形：**

```
高电平 ─────────────┐
                    │
低电平              └────────────────
                    ↑
                  按下瞬间，电平立即变化
```

**实际按键波形（有抖动）：**

```
高电平 ─────────────┐
                    │ ┌┐ ┌┐
低电平              └─┘└─┘└─────────
                    ↑  ↑
                  t1  t2
                  │←─→│
                  抖动期（约10ms）
```

> [!warning] 按键抖动的危害
> - 机械按键按下瞬间会产生**多次电平跳变**
> - 如果不处理，软件会误判为多次按键
> - 解决方案：**延时10ms后再次确认**

### 4.4 按键读取 — key_getvalue()

```c
/*
 * @description : 获取按键值（带消抖和防连发）
 * @param       : 无
 * @return      : 0-没有按键按下，其他值-对应的按键值
 *
 * 状态机：
 *   release=1（空闲） → 检测到低电平 → 消抖10ms → 二次确认 → 返回按键值
 *   release=0（已按下） → 等待高电平（释放） → 回到空闲
 */
int key_getvalue(void)
{
    int ret = 0;
    static unsigned char release = 1;  // 1=空闲可检测，0=已按下等待释放

    /* === 空闲状态：首次检测到按下 === */
    if((release == 1) && (gpio_pinread(GPIO1, 18) == 0))
    {
        delay(10);       // 消抖：等待10ms让机械抖动结束
        release = 0;     // 进入"已按下"状态，锁定防连发

        if(gpio_pinread(GPIO1, 18) == 0)    // 二次确认：仍为低电平才是真按下
            ret = KEY0_VALUE;
    }
    /* === 已按下状态：等待释放 === */
    else if(gpio_pinread(GPIO1, 18) == 1)
    {
        release = 1;     // 检测到高电平，解锁，允许下次检测
    }

    return ret;
}
```

> [!tip] 消抖逻辑解析
> 1. **第一次检测**：检测到低电平（可能是抖动噪声）
> 2. **延时10ms**：等待机械触点稳定
> 3. **第二次确认**：再次读取，仍为低电平才是有效按键
> 4. **release标志**：状态锁，防止按住不放时连续触发——必须松开后才能再次触发

---

## 五、主程序实现

```c
#include "bsp_clk.h"      // 时钟驱动
#include "bsp_delay.h"    // 延时驱动
#include "bsp_led.h"      // LED驱动
#include "bsp_beep.h"     // 蜂鸣器驱动
#include "bsp_key.h"      // 按键驱动

/*
 * @description : main函数
 * @param       : 无
 * @return      : 无
 */
int main(void)
{
    int i = 0;
    int keyvalue = 0;
    unsigned char led_state = OFF;
    unsigned char beep_state = OFF;

    clk_enable();           // 使能所有的时钟
    led_init();             // 初始化LED
    beep_init();            // 初始化蜂鸣器
    key_init();             // 初始化按键

    while(1)
    {
        keyvalue = key_getvalue();  // 获取按键值

        if(keyvalue)
        {
            switch(keyvalue)
            {
                case KEY0_VALUE:        // KEY0按下
                    beep_state = !beep_state;
                    beep_switch(beep_state);  // 切换蜂鸣器状态
                    break;
            }
        }

        i++;
        if(i == 50)  // 每500ms切换一次LED状态
        {
            i = 0;
            led_state = !led_state;
            led_switch(LED0, led_state);
        }

        delay(10);  // 延时10ms（消抖时间基准）
    }

    return 0;
}
```

**程序流程图：**

```
程序启动
    │
    ▼
┌─────────────┐
│ 时钟使能    │
├─────────────┤
│ LED初始化   │
├─────────────┤
│ 蜂鸣器初始化 │
├─────────────┤
│ 按键初始化   │
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────────┐
│           while(1) 主循环            │
├─────────────────────────────────────┤
│ 读取按键值                          │
│     │                               │
│     ▼                               │
│ KEY0按下？──是──→ 切换蜂鸣器状态     │
│     │                               │
│     否                              │
│     ▼                               │
│ i++                                 │
│     │                               │
│     ▼                               │
│ i==50？──是──→ 切换LED状态，i清零   │
│     │                               │
│     否                              │
│     ▼                               │
│ delay(10ms)                         │
└─────────────────────────────────────┘
```

---

## 六、Makefile修改

### 6.1 修改内容

```makefile
# 1. 修改目标名称
TARGET ?= key

# 2. 添加头文件目录
INCDIRS := imx6ul \
           bsp/clk \
           bsp/led \
           bsp/delay \
           bsp/beep \
           bsp/gpio \    # ← 新增
           bsp/key       # ← 新增

# 3. 添加源文件目录
SRCDIRS := project \
           bsp/clk \
           bsp/led \
           bsp/delay \
           bsp/beep \
           bsp/gpio \    # ← 新增
           bsp/key       # ← 新增
```

### 6.2 本工程目录结构

```
7_key/
├── bsp/
│   ├── clk/          ← 时钟驱动
│   ├── delay/        ← 延时驱动
│   ├── led/          ← LED驱动
│   ├── beep/         ← 蜂鸣器驱动
│   ├── gpio/         ← GPIO通用驱动（新增）
│   └── key/          ← 按键驱动（新增）
├── imx6ul/           ← 芯片SDK
├── obj/              ← 编译输出
├── project/          ← 用户代码
├── Makefile
└── imx6ul.lds
```

---

## 七、编译与验证

### 7.1 编译命令

```bash
make clean
make
```

### 7.2 烧写命令

```bash
./imxdownload key.bin /dev/sdd
```

### 7.3 实验现象

- LED每500ms闪烁一次
- 按下KEY0，蜂鸣器状态切换（响/不响）
- 每次按键只触发一次（消抖有效）

---

## 八、GPIO输入 vs 输出对比

### 8.1 配置对比

|配置项|输出模式|输入模式|
|---|---|---|
|GDIR|bit = 1|bit = 0|
|电气属性|0x10B0|0xF080|
|上拉|默认下拉|22K上拉|
|读取|DR寄存器|DR寄存器|

### 8.2 代码对比

```c
// 输出模式配置
gpio_config.direction = kGPIO_DigitalOutput;
gpio_config.outputLogic = 1;  // 默认高电平
gpio_init(GPIO1, 3, &gpio_config);

// 输入模式配置
gpio_config.direction = kGPIO_DigitalInput;
// outputLogic 无意义
gpio_init(GPIO1, 18, &gpio_config);
```

---

## 九、常见问题

### 9.1 按键无反应

**检查项：**

1. **IO复用是否正确**

    ```c
    IOMUXC_SetPinMux(IOMUXC_UART1_CTS_B_GPIO1_IO18, 0);
    ```

2. **电气属性是否正确**

    - 按键需要上拉：`0xF080`
    - 不是 `0x10B0`

3. **GPIO方向是否为输入**

    ```c
    key_config.direction = kGPIO_DigitalInput;
    ```

### 9.2 按键连续触发

**原因：** 没有消抖或消抖逻辑错误

**解决：** 使用 `release` 标志，按键必须松开后才能再次触发

### 9.3 读取值不稳定

**可能原因：**

1. 没有上拉电阻（硬件或软件）
2. 消抖时间太短
3. 读取频率太高

---

## 十、本章小结

### 重点回顾

1. **GPIO输入配置**：GDIR对应位清零
2. **按键消抖**：延时10ms后再次确认
3. **GPIO驱动层**：封装通用GPIO操作函数
4. **release标志**：防止按键连续触发

### 知识图谱

```
GPIO操作
├── 输出控制
│   ├── LED（GPIO1_IO03）
│   └── 蜂鸣器（GPIO5_IO01）
├── 输入控制
│   └── 按键（GPIO1_IO18）
│       ├── 上拉配置
│       └── 消抖处理
└── GPIO驱动层
    ├── gpio_init()
    ├── gpio_pinread()
    └── gpio_pinwrite()
```

### GPIO配置流程对比

|步骤|输出模式|输入模式|
|---|---|---|
|1. IO复用|相同|相同|
|2. 电气属性|0x10B0|0xF080|
|3. GDIR|置1|清零|
|4. 初始电平|设置|无需设置|

---

## 附：BSS段4字节对齐问题

> [!warning] 加上清除BSS段后代码不运行？
> 这是一个链接脚本中常见的对齐陷阱。

`__bss_start = 0x87800289`，对于32位SOC，CPU以**4字节**为单位访问内存（地址必须是 `0x0, 0x4, 0x8, 0xC` 结尾）。因此清除BSS段时，CPU会从 `0x87800288` 开始清除——但这个地址**不属于BSS段**，会导致越界清除，破坏其他数据，程序无法运行。

**解决方法**：在链接脚本中将 `__bss_start` 强制4字节对齐：

```
/* 对齐前：0x87800289（不对齐，危险！） */
/* 对齐后：0x8780028C（4字节对齐，安全） */
```

> [!note] 对齐原理
> 4字节对齐要求地址的低2位为0，即地址必须是4的倍数。向上对齐公式：
> `aligned = (addr + 3) & ~0x3`

---

## 相关笔记

- [[11蜂鸣器实验]] — GPIO输出控制
- [[10BSP工程管理实验]] — BSP工程管理方法
- [[07C语言下LED]] — GPIO输出基础
- [[09使用官方的库进行闪灯实验]] — NXP官方SDK

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第15章
- I.MX6ULL Reference Manual - GPIO章节
