---
tags:
  - Linux
  - ARM
  - 驱动开发
  - UART
  - RS232
  - RS485
  - GPS
  - tty设备
status: 已完成
---

# Linux RS232/485/GPS驱动实验

## 实验目标

学习Linux **串口驱动**开发，掌握UART框架、tty设备驱动，以及RS232/RS485/GPS等串口设备的使用。

> [!tip] 前置知识
> 本篇基于 [[62_Linux SPI驱动实验]] 的内容，假设你已经掌握：
> - UART串口通信基础
> - platform驱动框架
> - 设备树配置

---

## 一、Linux串口子系统

### 1.1 架构图

```
┌─────────────────────────────────────────────────────────┐
│                      应用层                              │
│  open("/dev/ttymxc0") / read() / write()                │
└──────────────────────────────┬──────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────┐
│              TTY核心层 (tty_io.c / n_tty.c)             │
│  线路规程 / 缓冲区管理 / 回显处理                        │
└──────────────────────────────┬──────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────┐
│              UART驱动层 (serial_core.c)                 │
│  uart_driver / uart_port / uart_ops                    │
└──────────────────────────────┬──────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────┐
│              串口硬件 (I.MX6U UART)                     │
└─────────────────────────────────────────────────────────┘
```

### 1.2 设备文件

```bash
ls /dev/tty*
# /dev/tty0    /dev/tty1    ...    (虚拟终端)
# /dev/ttymxc0 /dev/ttymxc1 ...    (串口)
# /dev/ttyUSB0 /dev/ttyACM0 ...    (USB转串口)
```

---

## 二、UART设备树配置

### 2.1 UART节点

```dts
&uart1 {
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_uart1>;
    status = "okay";
};

&iomuxc {
    pinctrl_uart1: uart1grp {
        fsl,pins = <
            MX6UL_PAD_UART1_TX_DATA__UART1_DCE_TX 0x1b0b1
            MX6UL_PAD_UART1_RX_DATA__UART1_DCE_RX 0x1b0b1
        >;
    };
};
```

---

## 三、RS232/RS485/GPS对比

### 3.1 三种串口对比

| 特性 | RS232 | RS485 | GPS |
|------|-------|-------|-----|
| 传输方式 | 全双工 | 半双工 | 单向接收 |
| 传输距离 | 15米 | 1200米 | - |
| 接口电平 | ±12V | 差分 | TTL |
| 接线 | TX/RX/GND | A/B | TX/RX/VCC/GND |
| 应用场景 | 调试串口 | 工业总线 | 定位 |

### 3.2 RS485方向控制

```
RS485半双工通信：
  ┌─────────────────────────────────────────────────┐
  │              RS485芯片 (MAX485)                  │
  │  DE/RE引脚控制方向：                              │
  │    高电平 → 发送模式                             │
  │    低电平 → 接收模式                             │
  └─────────────────────────────────────────────────┘
```

---

## 四、GPS数据解析

### 4.1 NMEA协议格式

```
$GPGGA,092725.00,3113.3155,N,12121.2688,E,1,09,1.02,36.5,M,-3.2,M,,*6E

字段说明：
  $GPGGA    - 消息ID
  092725.00 - UTC时间 (09:27:25.00)
  3113.3155 - 纬度 (31°13.3155')
  N         - 北纬
  12121.2688- 经度 (121°21.2688')
  E         - 东经
  1         - 定位状态 (1=有效)
  09        - 使用卫星数
  1.02      - 水平精度因子
  36.5,M    - 海拔高度
  -3.2,M    - 大地水准面高度
  *6E       - 校验和
```

### 4.2 GPS解析代码

```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

/* GPS数据结构 */
typedef struct {
    double latitude;    // 纬度
    double longitude;   // 经度
    double altitude;    // 海拔
    int satellites;     // 卫星数
    char ns;            // N/S
    char ew;            // E/W
} gps_data_t;

/* 解析$GPGGA语句 */
int parse_gpgga(const char *nmea, gps_data_t *gps)
{
    char *token;
    char buf[256];
    int field = 0;

    strncpy(buf, nmea, sizeof(buf));

    token = strtok(buf, ",");
    while (token != NULL) {
        switch (field) {
        case 2:  // 纬度
            gps->latitude = atof(token);
            break;
        case 3:  // N/S
            gps->ns = token[0];
            break;
        case 4:  // 经度
            gps->longitude = atof(token);
            break;
        case 5:  // E/W
            gps->ew = token[0];
            break;
        case 7:  // 卫星数
            gps->satellites = atoi(token);
            break;
        case 9:  // 海拔
            gps->altitude = atof(token);
            break;
        }
        token = strtok(NULL, ",");
        field++;
    }

    return 0;
}
```

---

## 五、串口编程示例

### 5.1 串口初始化

```c
#include <termios.h>

int uart_init(int fd, int baudrate)
{
    struct termios options;

    /* 获取当前配置 */
    tcgetattr(fd, &options);

    /* 设置波特率 */
    cfsetispeed(&options, baudrate);
    cfsetospeed(&options, baudrate);

    /* 设置数据格式：8N1 */
    options.c_cflag &= ~PARENB;    // 无校验
    options.c_cflag &= ~CSTOPB;    // 1位停止位
    options.c_cflag &= ~CSIZE;
    options.c_cflag |= CS8;        // 8位数据位

    /* 设置为原始模式 */
    options.c_lflag &= ~(ICANON | ECHO | ECHOE | ISIG);
    options.c_oflag &= ~OPOST;

    /* 应用配置 */
    tcsetattr(fd, TCSANOW, &options);

    return 0;
}
```

### 5.2 GPS读取程序

```c
int main(int argc, char *argv[])
{
    int fd;
    char buf[256];
    gps_data_t gps;

    /* 打开串口 */
    fd = open("/dev/ttymxc1", O_RDWR | O_NOCTTY);
    if (fd < 0) {
        perror("open failed");
        return -1;
    }

    /* 初始化串口：9600波特率 */
    uart_init(fd, B9600);

    while (1) {
        /* 读取一行NMEA数据 */
        memset(buf, 0, sizeof(buf));
        read(fd, buf, sizeof(buf));

        /* 解析$GPGGA */
        if (strstr(buf, "$GPGGA")) {
            parse_gpgga(buf, &gps);
            printf("纬度: %f %c, 经度: %f %c, 海拔: %.1f米, 卫星: %d\n",
                   gps.latitude, gps.ns,
                   gps.longitude, gps.ew,
                   gps.altitude,
                   gps.satellites);
        }
    }

    close(fd);
    return 0;
}
```

---

## 相关笔记

- [[62_Linux SPI驱动实验]] - SPI驱动
- [[21_UART串口通信实验]] - UART硬件
- [[64_Linux_多点电容触摸屏实验]] - 触摸屏驱动
