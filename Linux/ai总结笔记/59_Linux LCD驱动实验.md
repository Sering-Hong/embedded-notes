---
tags:
  - Linux
  - ARM
  - 驱动开发
  - LCD
  - Framebuffer
  - 显示驱动
status: 已完成
---

# Linux LCD驱动实验

## 实验目标

学习Linux **LCD驱动**开发，掌握Framebuffer框架，理解LCD显示原理和驱动编写方法。

> [!tip] 前置知识
> 本篇基于 [[58_Linux INPUT子系统实验]] 的内容，假设你已经掌握：
> - platform驱动框架
> - 设备树配置
> - I2C/SPI通信基础

---

## 一、LCD显示原理

### 1.1 LCD工作原理

```
┌─────────────────────────────────────────────────┐
│                   LCD屏幕                        │
│  ┌─────────────────────────────────────────┐   │
│  │              像素矩阵                     │   │
│  │  (0,0) ─────────────────── (width,0)    │   │
│  │    │                           │         │   │
│  │    │     RGB数据 → 像素颜色    │         │   │
│  │    │                           │         │   │
│  │  (0,height) ────────── (width,height)   │   │
│  └─────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────┐
│              Framebuffer (/dev/fb0)              │
│  应用程序直接写入显存，内核自动刷新到屏幕          │
└─────────────────────────────────────────────────┘
```

### 1.2 Framebuffer简介

| 概念 | 说明 |
|------|------|
| Framebuffer | 帧缓冲，LCD的显存区域 |
| /dev/fb0 | LCD设备文件 |
| 分辨率 | 宽×高像素数 |
| 色深 | 每像素位数（16/24/32位） |

---

## 二、LCD设备树配置

### 2.1 LCD节点

```dts
/ {
    lcdif: lcdif@021c8000 {
        compatible = "fsl,imx6ul-lcdif", "fsl,imx28-lcdif";
        reg = <0x021c8000 0x4000>;
        interrupts = <GIC_SPI 5 IRQ_TYPE_LEVEL_HIGH>;
        clocks = <&clks IMX6UL_CLK_LCDIF_PIX>,
                 <&clks IMX6UL_CLK_LCDIF_APB>,
                 <&clks IMX6UL_CLK_DUMMY>;
        clock-names = "pix", "axi", "disp_axi";
        status = "okay";

        /* LCD参数 */
        display = <&display0>;
        display0: display0 {
            bits-per-pixel = <16>;        // 16位色深
            bus-width = <24>;             // 24位数据总线

            display-timings {
                native-mode = <&timing0>;
                timing0: timing0 {
                    clock-frequency = <33000000>;  // 像素时钟33MHz
                    hactive = <1024>;              // 水平有效像素
                    vactive = <600>;               // 垂直有效像素
                    hsync-len = <20>;              // 水平同步长度
                    hfront-porch = <160>;          // 水平前肩
                    hback-porch = <140>;           // 水平后肩
                    vsync-len = <3>;               // 垂直同步长度
                    vfront-porch = <12>;           // 垂直前肩
                    vback-porch = <20>;            // 垂直后肩
                    hsync-active = <0>;            // 低电平有效
                    vsync-active = <0>;            // 低电平有效
                };
            };
        };
    };
};
```

### 2.2 LCD时序参数

```
LCD时序图：
  ◄───────────────── 一行 ──────────────────►
  ┌─────────────────────────────────────────┐
  │ back_porch │ hactive │ front_porch │ sync │
  └─────────────────────────────────────────┘
  │◄───────────►│
  │   显示区域   │

  ┌─────────────────────────────────────────┐
  │ back_porch │ vactive │ front_porch │ sync │  ▲
  └─────────────────────────────────────────┘  │
  │◄───────────►│                              │
  │   显示区域   │                              │
  │              │                              │
  │              ▼                              │
  │         一帧                                │
```

---

## 三、LCD驱动框架

### 3.1 驱动架构

```
┌─────────────────────────────────────────────────┐
│                  应用层                          │
│  open("/dev/fb0") / mmap() / write()            │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│              Framebuffer核心层                    │
│  fb_info结构体 / fb_ops操作集                     │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│              LCD控制器驱动                        │
│  lcdif驱动 / 时序配置 / DMA传输                  │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│              LCD硬件                              │
│  LCD面板 / 背光控制 / 电源管理                    │
└─────────────────────────────────────────────────┘
```

### 3.2 fb_info结构体

```c
struct fb_info {
    struct fb_var_screeninfo var;   // 可变参数（分辨率、色深等）
    struct fb_fix_screeninfo fix;   // 固定参数（显存地址等）
    struct fb_ops *fbops;           // 操作函数集
    char __iomem *screen_base;      // 显存虚拟地址
    unsigned long screen_size;      // 显存大小
    /* ... */
};
```

---

## 四、LCD驱动编写步骤

### 4.1 注册Framebuffer

```c
static int lcd_probe(struct platform_device *pdev)
{
    struct fb_info *fbi;

    /* 1. 分配fb_info */
    fbi = framebuffer_alloc(0, &pdev->dev);

    /* 2. 设置fb_info */
    fbi->var.xres = 1024;
    fbi->var.yres = 600;
    fbi->var.bits_per_pixel = 16;

    /* 3. 设置操作函数 */
    fbi->fbops = &lcd_fb_ops;

    /* 4. 分配显存 */
    fbi->screen_base = dma_alloc_coherent(&pdev->dev,
                                           fbi->screen_size,
                                           &fbi->fix.smem_start,
                                           GFP_KERNEL);

    /* 5. 注册Framebuffer */
    register_framebuffer(fbi);

    return 0;
}
```

---

## 五、测试LCD

### 5.1 查看LCD设备

```bash
ls /dev/fb*
# /dev/fb0
```

### 5.2 测试程序

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <sys/ioctl.h>
#include <sys/mman.h>
#include <linux/fb.h>

int main(int argc, char *argv[])
{
    int fd;
    struct fb_var_screeninfo var;
    struct fb_fix_screeninfo fix;
    char *fbmem;
    int x, y;

    /* 打开LCD设备 */
    fd = open("/dev/fb0", O_RDWR);
    if (fd < 0) {
        printf("open /dev/fb0 failed!\n");
        return -1;
    }

    /* 获取屏幕信息 */
    ioctl(fd, FBIOGET_VSCREENINFO, &var);
    ioctl(fd, FBIOGET_FSCREENINFO, &fix);

    printf("分辨率: %dx%d\n", var.xres, var.yres);
    printf("色深: %d\n", var.bits_per_pixel);

    /* 内存映射 */
    fbmem = mmap(NULL, fix.smem_len, PROT_READ | PROT_WRITE,
                 MAP_SHARED, fd, 0);

    /* 填充红色 */
    for (y = 0; y < var.yres; y++) {
        for (x = 0; x < var.xres; x++) {
            unsigned short *pixel = (unsigned short *)(fbmem +
                (y * var.xres + x) * 2);
            *pixel = 0xF800;  // 红色 RGB565
        }
    }

    munmap(fbmem, fix.smem_len);
    close(fd);
    return 0;
}
```

---

## 相关笔记

- [[58_Linux INPUT子系统实验]] - 输入设备驱动
- [[24_RGBLCD显示实验]] - LCD硬件基础
- [[72_RGB转HDMI实验]] - HDMI输出
