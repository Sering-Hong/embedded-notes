---
tags:
  - Linux
  - ARM
  - 裸机开发
  - SPI
  - ECSPI
  - ICM-20608
  - 传感器
status: 已完成
---

# SPI实验

## 实验目标

学习I.MX6U的**SPI接口**，驱动ICM-20608六轴传感器读取数据。

> [!tip] 前置知识
> 本篇基于 [[26_I2C实验]] 的内容，假设你已经掌握：
> - I2C通信原理
> - 传感器驱动编写

---

## 一、SPI协议简介

### 1.1 SPI vs I2C

| 特性 | I2C | SPI |
|------|-----|-----|
| 信号线 | 2根（SCL、SDA） | 4根（SCK、MOSI、MISO、CS） |
| 通信方式 | 半双工 | **全双工** |
| 速度 | 最高400KHz | **最高几十MHz** |
| 设备选择 | 发送地址 | **片选信号** |
| 多设备 | 地址寻址 | 每个设备一个CS |

### 1.2 SPI信号线

| 信号 | 全称 | 功能 |
|------|------|------|
| **SCK** | Serial Clock | 时钟信号 |
| **MOSI** | Master Out Slave In | 主机发送，从机接收 |
| **MISO** | Master In Slave Out | 主机接收，从机发送 |
| **CS/SS** | Chip Select | 片选信号（低电平有效） |

### 1.3 SPI连接方式

```
                ┌─────────┐
    CS0 ────────┤ 从设备1 │
                ├─────────┤
    CS1 ────────┤ 从设备2 │
                ├─────────┤
    CS2 ────────┤ 从设备3 │
                └────┬────┘
                     │
    SCK ─────────────┼────────────
                     │
    MOSI ────────────┼────────────
                     │
    MISO ────────────┼────────────
                     │
                ┌────┴────┐
                │  主设备  │
                │  (CPU)   │
                └─────────┘
```

### 1.4 SPI工作模式

通过**CPOL**（时钟极性）和**CPHA**（时钟相位）组合4种模式：

| 模式 | CPOL | CPHA | 时钟空闲 | 数据采样 |
|------|------|------|----------|----------|
| Mode 0 | 0 | 0 | 低电平 | 第一个边沿 |
| Mode 1 | 0 | 1 | 低电平 | 第二个边沿 |
| Mode 2 | 1 | 0 | 高电平 | 第一个边沿 |
| Mode 3 | 1 | 1 | 高电平 | 第二个边沿 |

### 1.5 SPI时序（Mode 0）

```
CS   ──┐                                    ┌──
       │                                    │
       └────────────────────────────────────┘

SCK  ────┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐  ┌──
         │  │  │  │  │  │  │  │  │  │  │  │
         └──┘  └──┘  └──┘  └──┘  └──┘  └──┘

MOSI ────╳────╳────╳────╳────╳────╳────╳────╳──
         D7   D6   D5   D4   D3   D2   D1   D0

MISO ────╳────╳────╳────╳────╳────╳────╳────╳──
         D7   D6   D5   D4   D3   D2   D1   D0
```

---

## 二、I.MX6U ECSPI

### 2.1 ECSPI特性

| 特性 | 说明 |
|------|------|
| 名称 | Enhanced Configurable SPI |
| 数量 | 4个（ECSPI1~ECSPI4） |
| 模式 | 主/从模式可配置 |
| 片选 | 4个硬件片选 |
| FIFO | 发送32×64，接收32×64 |
| 速度 | 最高几十MHz |

### 2.2 关键寄存器

**ECSPIx_CONREG（控制寄存器）：**

| 位域 | 名称 | 功能 | 设置 |
|------|------|------|------|
| bit31:24 | BURST_LENGTH | 突发长度 | 7（8bit） |
| bit19:18 | CHANNEL_SELECT | 通道选择 | 0~3 |
| bit15:12 | PRE_DIVIDER | 预分频 | 0~15 |
| bit11:8 | POST_DIVIDER | 后分频 | 0~15 |
| bit3 | MASTER | 主从模式 | 1（主） |
| bit0 | EN | 使能 | 1 |

**ECSPIx_CONREG（控制寄存器）：**

| 位域 | 名称 | 功能 |
|------|------|------|
| bit31:24 | BURST_LENGTH | 突发长度（0~4095bit） |
| bit19:18 | CHANNEL_SELECT | 通道选择（0~3） |
| bit15:12 | PRE_DIVIDER | 预分频 |
| bit11:8 | POST_DIVIDER | 后分频 |
| bit4 | SCLK_CTL | 时钟空闲电平 |
| bit3 | MASTER | 主从模式（1=主） |
| bit0 | EN | 使能 |

**ECSPIx_CONFIGREG（配置寄存器）：**

| 位域 | 名称 | 功能 |
|------|------|------|
| bit7:4 | SCLK_POL | 时钟极性（CPOL） |
| bit3:0 | SCLK_PHA | 时钟相位（CPHA） |

**ECSPIx_STATREG（状态寄存器）：**

| 位 | 名称 | 功能 |
|----|------|------|
| bit3 | TC | 传输完成 |
| bit0 | RDR | 接收数据就绪 |

**ECSPIx_TXDATA / ECSPIx_RXDATA：**

| 寄存器 | 功能 |
|--------|------|
| TXDATA | 发送数据 |
| RXDATA | 接收数据 |

---

## 三、ICM-20608传感器

### 3.1 简介

ICM-20608是一款**六轴传感器**，包含3轴加速度计和3轴陀螺仪。

| 功能 | 说明 |
|------|------|
| 加速度计 | 3轴（X、Y、Z） |
| 陀螺仪 | 3轴（X、Y、Z） |
| 接口 | SPI / I2C |
| SPI速度 | 最高10MHz |

### 3.2 关键寄存器

| 地址 | 名称 | 功能 |
|------|------|------|
| 0x75 | WHO_AM_I | 设备ID（返回0x12） |
| 0x6B | PWR_MGMT_1 | 电源管理1 |
| 0x1B | GYRO_CONFIG | 陀螺仪配置 |
| 0x1C | ACCEL_CONFIG | 加速度计配置 |
| 0x3B | ACCEL_XOUT_H | 加速度X高字节 |
| 0x43 | GYRO_XOUT_H | 陀螺仪X高字节 |

### 3.3 初始化流程

```
1. 读取WHO_AM_I（0x75），验证返回0x12
2. 复位设备（PWR_MGMT_1 bit7=1）
3. 等待复位完成
4. 设置时钟源（PWR_MGMT_1）
5. 配置陀螺仪量程（GYRO_CONFIG）
6. 配置加速度计量程（ACCEL_CONFIG）
```

---

## 四、代码实现

### 4.1 SPI驱动

```c
/*
 * @description : SPI初始化
 */
void spi_init(ECSPI_Type *base)
{
    // 1. 软复位
    base->CONREG = (1 << 31);
    while(base->CONREG & (1 << 31));  // 等待复位完成

    // 2. 配置CONREG
    //   BURST_LENGTH = 7 (8bit)
    //   CHANNEL_SELECT = 0
    //   PRE_DIVIDER = 9 (10分频)
    //   POST_DIVIDER = 0 (1分频)
    //   MASTER = 1 (主模式)
    //   EN = 1 (使能)
    base->CONREG = (7 << 24) |    // 突发长度8bit
                   (0 << 18) |    // 通道0
                   (9 << 12) |    // 预分频10
                   (0 << 8) |     // 后分频1
                   (1 << 3) |     // 主模式
                   (1 << 0);      // 使能

    // 3. 配置CONFIGREG (Mode 0)
    base->CONFIGREG = 0;  // CPOL=0, CPHA=0
}

/*
 * @description : SPI发送接收一个字节
 */
unsigned char spi_transfer(ECSPI_Type *base, unsigned char txdata)
{
    // 等待TXFIFO有空间
    while((base->STATREG & (1 << 3)) == 0);

    // 发送数据
    base->TXDATA = txdata;

    // 等待传输完成
    while((base->STATREG & (1 << 3)) == 0);

    // 接收数据
    return (unsigned char)base->RXDATA;
}
```

### 4.2 ICM-20608驱动

```c
#define ICM20608_CS_GPIO  GPIO1
#define ICM20608_CS_PIN   20

/*
 * @description : 片选控制
 */
void icm20608_cs_low(void) {
    gpio_pinwrite(ICM20608_CS_GPIO, ICM20608_CS_PIN, 0);
}

void icm20608_cs_high(void) {
    gpio_pinwrite(ICM20608_CS_GPIO, ICM20608_CS_PIN, 1);
}

/*
 * @description : 写ICM-20608寄存器
 */
void icm20608_write_reg(unsigned char reg, unsigned char data)
{
    icm20608_cs_low();
    spi_transfer(ECSPI3, reg & 0x7F);  // bit7=0表示写
    spi_transfer(ECSPI3, data);
    icm20608_cs_high();
}

/*
 * @description : 读ICM-20608寄存器
 */
unsigned char icm20608_read_reg(unsigned char reg)
{
    unsigned char data;
    icm20608_cs_low();
    spi_transfer(ECSPI3, reg | 0x80);  // bit7=1表示读
    data = spi_transfer(ECSPI3, 0xFF);  // 发送dummy数据
    icm20608_cs_high();
    return data;
}

/*
 * @description : ICM-20608初始化
 */
unsigned char icm20608_init(void)
{
    unsigned char id;

    spi_init(ECSPI3);
    // 初始化CS引脚...

    // 读取设备ID
    id = icm20608_read_reg(0x75);  // WHO_AM_I
    if(id != 0x12) return 1;  // ID错误

    // 复位
    icm20608_write_reg(0x6B, 0x80);  // PWR_MGMT_1 bit7=1
    delayms(50);

    // 设置时钟源
    icm20608_write_reg(0x6B, 0x01);  // 时钟源=陀螺仪X轴

    // 配置陀螺仪（±2000dps）
    icm20608_write_reg(0x1B, 0x18);

    // 配置加速度计（±2g）
    icm20608_write_reg(0x1C, 0x00);

    return 0;
}

/*
 * @description : 读取六轴数据
 */
void icm20608_read_data(short *accel, short *gyro)
{
    unsigned char buf[14];

    // 读取14字节（加速度6+温度2+陀螺仪6）
    icm20608_read_regs(0x3B, buf, 14);

    accel[0] = (buf[0] << 8) | buf[1];   // ACCEL_X
    accel[1] = (buf[2] << 8) | buf[3];   // ACCEL_Y
    accel[2] = (buf[4] << 8) | buf[5];   // ACCEL_Z

    gyro[0] = (buf[8] << 8) | buf[9];    // GYRO_X
    gyro[1] = (buf[10] << 8) | buf[11];  // GYRO_Y
    gyro[2] = (buf[12] << 8) | buf[13];  // GYRO_Z
}
```

### 4.3 主程序

```c
#include "bsp_clk.h"
#include "bsp_delay.h"
#include "bsp_led.h"
#include "bsp_icm20608.h"
#include "stdio.h"

int main(void)
{
    short accel[3], gyro[3];

    int_init();
    imx6u_clkinit();
    delay_init();
    clk_enable();
    led_init();
    icm20608_init();  // 初始化ICM-20608

    printf("ICM-20608 ID: 0x%02X\r\n", icm20608_read_reg(0x75));

    while(1) {
        icm20608_read_data(accel, gyro);
        printf("ACCEL: X=%d, Y=%d, Z=%d\r\n", accel[0], accel[1], accel[2]);
        printf("GYRO:  X=%d, Y=%d, Z=%d\r\n", gyro[0], gyro[1], gyro[2]);

        led_switch(LED0, !gpio_pinread(GPIO1, 3));
        delayms(500);
    }

    return 0;
}
```

---

## 五、SPI读写流程

### 5.1 写寄存器

```
CS拉低 → 发送寄存器地址(bit7=0) → 发送数据 → CS拉高
```

### 5.2 读寄存器

```
CS拉低 → 发送寄存器地址(bit7=1) → 发送dummy数据 → 接收数据 → CS拉高
```

---

## 六、Makefile修改

```makefile
TARGET ?= spi

INCDIRS := imx6ul \
           bsp/clk \
           # ... 其他目录
           bsp/spi         # ← 新增

SRCDIRS := project \
           bsp/clk \
           # ... 其他目录
           bsp/spi         # ← 新增
```

---

## 七、编译与验证

```bash
make clean
make
./imxdownload spi.bin /dev/sdd
```

**实验现象：**
- 串口打印六轴数据
- 移动开发板数据会变化

---

## 八、关键寄存器汇总

| 寄存器 | 偏移 | 功能 |
|--------|------|------|
| CONREG | 0x00 | 控制寄存器 |
| CONFIGREG | 0x0C | 配置寄存器 |
| INTREG | 0x10 | 中断寄存器 |
| DMAREG | 0x14 | DMA寄存器 |
| STATREG | 0x18 | 状态寄存器 |
| TXDATA | 0x20 | 发送数据 |
| RXDATA | 0x30 | 接收数据 |

---

## 相关笔记

- [[26_I2C实验]] — I2C通信
- [[62_Linux SPI驱动实验]] — Linux SPI驱动

---

## 参考资料

- 《I.MX6U嵌入式Linux驱动开发指南》第27章
- 《I.MX6ULL参考手册》第23章 ECSPI
- ICM-20608数据手册
