---
tags: [FreeRTOS, 架构]
status: active
---
## 7.1 FreeRTOS 目录结构

使用 STM32CubeMX 创建的 FreeRTOS 工程中，FreeRTOS 相关的源码如下：

![](http://photos.100ask.net/rtos-docs/FreeRTOS/DShanMCU-F103/chapter-7/image1.png)

主要涉及 2 个目录：
- Core
	- Inc 目录下的 FreeRTOSConfig.h 是配置文件
	- Src 目录下的 freertos.c 是 STM32CubeMX 创建的默认任务
- Middlewares\Third_Party\FreeRTOS\Source
	- 根目录下是核心文件，这些文件是通用的
	- portable 目录下是移植时需要实现的文件
		- 目录名为：[compiler]/[architecture]
		- 比如：RVDS/ARM_CM3，这表示 cortexM3 架构在 RVDS 工具上的移植文件

## 7.2 核心文件

FreeRTOS 的最核心文件只有 2 个：
- FreeRTOS/Source/tasks.c

- FreeRTOS/Source/list.c

  其他文件的作用也一起列表如下：

  ![image2](http://photos.100ask.net/rtos-docs/FreeRTOS/DShanMCU-F103/chapter-7/image2.jpg)

## 7.3 移植时涉及的文件

移植 FreeRTOS 时涉及的文件放在 **FreeRTOS/Source/portable/[compiler]/[architecture]** 目录下，比如：RVDS/ARM_CM3，这表示 cortexM3 架构在 RVDS 或 Keil 工具上的移植文件。
里面有 2 个文件：

- port.c
- portmacro.h



## 7.4 头文件相关

### 7.4.1 头文件目录

FreeRTOS 需要 3 个头文件目录：

- FreeRTOS 本身的头文件：

Middlewares\Third_Party\FreeRTOS\Source\include

- 移植时用到的头文件：

Middlewares\Third_Party\FreeRTOS\Source\portable\[compiler]\[architecture] 

- 含有配置文件 FreeRTOSConfig.h 的目录：Core\Inc

### 7.4.2 头文件

列表如下：

![image3](http://photos.100ask.net/rtos-docs/FreeRTOS/DShanMCU-F103/chapter-7/image3.jpg)


## 7.5 内存管理

文件在 Middlewares\Third_Party\FreeRTOS\Source\portable\MemMang 下，它也是放在 “portable” 目录下，表示你可以提供自己的函数。

源码中默认提供了 5 个文件，对应内存管理的 5 种方法。

后续章节会详细讲解。

![image4](http://photos.100ask.net/rtos-docs/FreeRTOS/DShanMCU-F103/chapter-7/image4.jpg)

## 7.6 入口函数

在 Core\Src\main.c 的 main 函数里，初始化了 FreeRTOS 环境、创建了任务，然后启动调度器。源码如下：

```c
/* Init scheduler */
osKernelInitialize();  /* 初始化 FreeRTOS 运行环境 */
MX_FREERTOS_Init();    /* 创建任务 */

/* Start scheduler */
osKernelStart();       /* 启动调度器 */
```

## 7.7 数据类型和编程规范

### 7.7.1 数据类型

每个移植的版本都含有自己的 portmacro.h 头文件，里面定义了 2 个数据类型：
- **TickType_t**：
  - FreeRTOS 配置了一个周期性的时钟中断：Tick Interrupt
  - 每发生一次中断，中断次数累加，这被称为 tick count
  - tick count 这个变量的类型就是 TickType_t
  - TickType_t 可以是 16 位的，也可以是 32 位的
  - FreeRTOSConfig.h 中定义 configUSE_16_BIT_TICKS 时，TickType_t 就是 uint16_t
  - 否则 TickType_t 就是 uint32_t
  - 对于 32 位架构，建议把 TickType_t 配置为 uint32_t
- **BaseType_t**：
  - 这是该架构最高效的数据类型
  - 32 位架构中，它就是 uint32_t
  - 16 位架构中，它就是 uint16_t
  - 8 位架构中，它就是 uint8_t
  - BaseType_t 通常用作简单的返回值的类型，还有逻辑值，比如 pdTRUE/pdFALSE

### 7.7.2 变量名

变量名有前缀：

![image5](http://photos.100ask.net/rtos-docs/FreeRTOS/DShanMCU-F103/chapter-7/image5.jpg)

### 7.7.3 函数名

函数名的前缀有 2 部分：返回值类型、在哪个文件定义。

![image6](http://photos.100ask.net/rtos-docs/FreeRTOS/DShanMCU-F103/chapter-7/image6.jpg)

### 7.7.4 宏的名

宏的名字是大小，可以添加小写的前缀。前缀是用来表示：宏在哪个文件中定义。

![image7](http://photos.100ask.net/rtos-docs/FreeRTOS/DShanMCU-F103/chapter-7/image7.jpg)

通用的宏定义如下：

![image8](http://photos.100ask.net/rtos-docs/FreeRTOS/DShanMCU-F103/chapter-7/image8.jpg)

---

> **相关笔记**：[[ARM的简单讲解|ARM架构]] · [[FreeRTOS学习笔记总结|学习总结]] · [[内存管理(堆管理)|内存管理]]