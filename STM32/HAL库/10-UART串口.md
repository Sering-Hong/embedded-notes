---
tags: [STM32, HAL库, UART, 串口, 通信]
status: active
---

## 零、CubeMX 配置步骤

### Step 1：SYS → Serial Wire

在 **System Core → SYS** 中，将 **Debug** 设为 **Serial Wire**。

> ⚠️ 这一步**必须在配置其他外设之前完成**，否则 CubeMX 可能会锁定引脚（PA13/PA14），导致后续无法正确分配 GPIO。

### Step 2：Connectivity → USART1

在 **Connectivity** 中选择 **USART1**（或 USART2），将 **Mode** 设为 **Asynchronous**（异步模式）。

**Parameter Settings** 参数如下：

| 参数 | 设置值 | 说明 |
|------|--------|------|
| Baud Rate | **115200** | 最常用的调试波特率 |
| Word Length | **8 Bits** | 标准数据位 |
| Stop Bits | **1** | 标准停止位 |
| Parity | **None** | 无校验 |
| Mode | **TX and RX** | 同时启用发送和接收 |
| Hardware Flow Control | **None** | 不使用硬件流控（RTS/CTS） |

> 💡 如果你使用的是 USART2，引脚对应关系为 **PA2（TX）** 和 **PA3（RX）**，配置参数与 USART1 相同。

### Step 3：GPIO Settings

在 **Pinout View** 中确认引脚分配：

| 引脚 | 功能 | GPIO 模式 | 速度 |
|------|------|-----------|------|
| **PA9** | USART1_TX | Alternate Function Push-Pull | High |
| **PA10** | USART1_RX | Input Floating（或 No Pull） | — |

> ⚠️ RX 引脚必须配置为**输入模式**（Floating 或 No Pull），不要误设为 Alternate Function Push-Pull。

### Step 4：NVIC Settings（如需中断接收）

如果项目需要**中断方式接收数据**，在 **NVIC Settings** 中勾选：

| 中断源 | 勾选 | 说明 |
|--------|------|------|
| USART1 global interrupt | ✅ | 使能 UART1 全局中断 |

> 💡 如果只使用**阻塞收发**（`HAL_UART_Transmit` / `HAL_UART_Receive`），可以跳过此步骤。只有使用中断或 DMA 方式时才需要开启。

### Step 5：Project Manager

1. **Project Name**：填写项目名称
2. **Project Location**：选择保存路径
3. **Toolchain / IDE**：选择 **MDK-ARM**（Keil）
4. 点击 **Generate Code**

### Step 6：Keil 打开编译

1. 进入项目目录，打开 `.uvprojx` 文件
2. 编译整个工程，确认**零错误零警告**
3. 在 `main.c` 的 `USER CODE` 区域编写应用代码

> 💡 CubeMX 生成的代码中，所有自定义代码必须写在 `/* USER CODE BEGIN */` 和 `/* USER CODE END */` 之间，否则下次重新生成代码时会被覆盖。

---

## （一）UART 基础概念

### 1、UART 是什么

UART（Universal Asynchronous Receiver/Transmitter，通用异步收发器）是一种**异步串行通信协议**，用于两个设备之间的点对点数据传输。

> 与 SPI、I2C 不同，UART **不需要时钟线**，通信双方通过**预先约定好的波特率**来同步时序。

### 2、UART 与 USART 的区别

| 特性   | UART     | USART          |
| ---- | -------- | -------------- |
| 全称   | 通用异步收发器  | 通用**同步/异步**收发器 |
| 同步模式 | ❌ 不支持    | ✅ 支持（有时钟线）     |
| 实际使用 | 几乎只用异步模式 | 异步模式（极少用同步）    |

> **结论**：在 STM32 日常开发中，UART 和 USART 的异步模式用法**完全相同**，可以视为一回事。详见 [[raw/STM32/HAL库/USART|USART 笔记]]。

### 3、通信方式：全双工

UART 支持**全双工**通信，即可以**同时收发**数据。它有两根数据线：

- **TX**（Transmit）：发送端
- **RX**（Receive）：接收端

> 设备 A 的 TX 接设备 B 的 RX，设备 A 的 RX 接设备 B 的 TX，共**两根数据线** + **一根共地线（GND）**。

---

## （二）UART 数据帧格式

![](../Assets/Pasted%20image%2020260210113436.png)

### 1、空闲状态与起始位

- 线路空闲时保持**高电平**（逻辑 1）
- 发送数据前，先拉低电平产生一个**起始位**（逻辑 0），通知接收方准备接收

### 2、数据帧结构

一帧完整的 UART 数据由以下部分组成：

```
空闲(高) | 起始位(低) | D0 D1 D2 D3 D4 D5 D6 D7 | [校验位] | 停止位(高) | 空闲(高)
```

| 部分 | 位数 | 说明 |
|------|:---:|------|
| 起始位 | 1 bit | 固定为低电平，标志一帧数据开始 |
| 数据位 | 5~9 bit | 通常为 **8 bit**，**低位（LSB）先行** |
| 校验位 | 0~1 bit | 可选，用于简单的错误检测 |
| 停止位 | 1/1.5/2 bit | 固定为高电平，标志一帧数据结束 |

### 3、低位先行（LSB First）

UART 发送数据时**先发最低位**。例如发送 `0x01`（二进制 `00000001`）：

```
发送顺序：1 → 0 → 0 → 0 → 0 → 0 → 0 → 0
          D0   D1   D2   D3   D4   D5   D6   D7
```

### 4、波特率（Baud Rate）

波特率表示**每秒传输的比特数**，通信双方必须设置**相同的波特率**才能正确解码。

| 波特率 | 含义 | 常见用途 |
|:---:|------|------|
| 9600 | 每秒 9600 bit | 低速传感器、GPS 模块 |
| **115200** | 每秒 115200 bit | **最常用**，调试串口、蓝牙模块 |
| 460800 | 每秒 460800 bit | 高速数据传输 |
| 921600 | 每秒 921600 bit | 超高速通信 |

> **注意**：STM32 的串口时钟来自 APB 总线，标准波特率如 9600、115200 等可被精确分频，而某些非标准波特率可能产生**累积误差**，导致通信异常。

### 5、校验位

| 校验类型 | 说明 |
|---------|------|
| None | 无校验（最常用） |
| Even（偶校验） | 数据位 + 校验位中 `1` 的个数为**偶数** |
| Odd（奇校验） | 数据位 + 校验位中 `1` 的个数为**奇数** |

---

## （三）STM32 HAL 库 UART 配置

### 1、CubeMX 配置步骤

> 详见笔记开头「零、CubeMX 配置步骤」。

### 2、常用初始化参数

```c
UART_HandleTypeDef huart1;

huart1.Instance          = USART1;
huart1.Init.BaudRate     = 115200;                    // 波特率
huart1.Init.WordLength   = UART_WORDLENGTH_8B;        // 8 位数据
huart1.Init.StopBits     = UART_STOPBITS_1;           // 1 位停止位
huart1.Init.Parity       = UART_PARITY_NONE;          // 无校验
huart1.Init.Mode         = UART_MODE_TX_RX;           // 收发模式
huart1.Init.HwFlowCtl    = UART_HWCONTROL_NONE;      // 无硬件流控
huart1.Init.OverSampling = UART_OVERSAMPLING_16;      // 16 倍过采样
HAL_UART_Init(&huart1);
```

### 3、HAL_UART_GetState 状态机

| 状态 | 含义 |
|------|------|
| `HAL_UART_STATE_READY` | 空闲，可以发送/接收 |
| `HAL_UART_STATE_BUSY_TX` | 正在发送中 |
| `HAL_UART_STATE_BUSY_RX` | 正在接收中 |
| `HAL_UART_STATE_BUSY_TX_RX` | 正在同时收发 |
| `HAL_UART_STATE_ERROR` | 发生错误 |

> ⚠️ 调用 `HAL_UART_Transmit` / `HAL_UART_Receive` 前，应确认状态为 `READY`，否则会被拒绝或覆盖未完成的数据。

---

## （四）HAL 库 UART 收发函数

### 1、阻塞发送（Transmit）

```c
// 阻塞方式发送数据，直到发送完成或超时
HAL_StatusTypeDef HAL_UART_Transmit(UART_HandleTypeDef *huart,
                                     uint8_t *pData,
                                     uint16_t Size,
                                     uint32_t Timeout);

// 示例：发送字符串
char msg[] = "Hello UART\r\n";
HAL_UART_Transmit(&huart1, (uint8_t *)msg, sizeof(msg) - 1, HAL_MAX_DELAY);
```

- `HAL_MAX_DELAY`：无限等待，直到发送完成
- 优点：简单可靠
- 缺点：**阻塞主循环**，发送期间 CPU 空等

### 2、阻塞接收（Receive）

```c
// 阻塞方式接收指定字节数，直到接收完成或超时
HAL_StatusTypeDef HAL_UART_Receive(UART_HandleTypeDef *huart,
                                    uint8_t *pData,
                                    uint16_t Size,
                                    uint32_t Timeout);

// 示例：接收 5 个字节
uint8_t rx_buf[5];
HAL_UART_Receive(&huart1, rx_buf, 5, 1000);  // 超时 1 秒
```

> ⚠️ 阻塞接收要求数据**在超时时间内全部到达**，否则返回 `HAL_TIMEOUT`。不适合接收不确定长度的数据。

### 3、中断发送（Transmit_IT）

```c
// 中断方式发送，发送启动后立即返回，发送完成后触发回调
HAL_StatusTypeDef HAL_UART_Transmit_IT(UART_HandleTypeDef *huart,
                                         uint8_t *pData,
                                         uint16_t Size);

// 发送完成回调
void HAL_UART_TxCpltCallback(UART_HandleTypeDef *huart);
```

### 4、中断接收（Receive_IT）

```c
// 中断方式接收指定字节数，接收完成后触发回调
HAL_StatusTypeDef HAL_UART_Receive_IT(UART_HandleTypeDef *huart,
                                        uint8_t *pData,
                                        uint16_t Size);

// 接收完成回调
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart);
```

**中断接收示例——持续接收 1 字节：**

```c
uint8_t rx_byte;

int main(void)
{
    HAL_Init();
    SystemClock_Config();
    MX_USART1_UART_Init();

    // 启动中断接收：每次接收 1 个字节
    HAL_UART_Receive_IT(&huart1, &rx_byte, 1);

    while (1)
    {
        // 主循环处理其他任务
    }
}

// 接收完成回调——每收到 1 字节触发一次
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
    if (huart->Instance == USART1)
    {
        // 回显：将收到的字节发回去
        HAL_UART_Transmit_IT(&huart1, &rx_byte, 1);

        // ⚠️ 重新启动中断接收（HAL 在回调后会自动关闭接收中断）
        HAL_UART_Receive_IT(&huart1, &rx_byte, 1);
    }
}
```

> **关键**：`HAL_UART_RxCpltCallback` 执行完毕后，HAL 会自动关闭接收中断。若需持续接收，必须在回调中**重新调用** `HAL_UART_Receive_IT`。

### 5、DMA 发送（Transmit_DMA）

```c
// DMA 方式发送，CPU 完全不参与数据搬运
HAL_StatusTypeDef HAL_UART_Transmit_DMA(UART_HandleTypeDef *huart,
                                          uint8_t *pData,
                                          uint16_t Size);

// DMA 发送完成回调
void HAL_UART_TxCpltCallback(UART_HandleTypeDef *huart);

// DMA 半传输回调（发送一半时触发）
void HAL_UART_TxHalfCpltCallback(UART_HandleTypeDef *huart);
```

### 6、DMA 接收（Receive_DMA）

```c
HAL_StatusTypeDef HAL_UART_Receive_DMA(UART_HandleTypeDef *huart,
                                         uint8_t *pData,
                                         uint16_t Size);

// DMA 接收回调
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart);

// DMA 半接收回调（接收一半时触发）
void HAL_UART_RxHalfCpltCallback(UART_HandleTypeDef *huart);
```

> DMA 适合**大数据量**传输，CPU 利用率高。注意 DMA 缓冲区需要足够的大小，防止溢出。

---

## （五）收发方式对比

| 方式  | 函数后缀   | CPU 参与  | 适用场景        | 缺点      |
| --- | ------ | :-----: | ----------- | ------- |
| 阻塞  | 无      | ✅ 全程等待  | 简单调试、短数据    | 阻塞主循环   |
| 中断  | `_IT`  | ⚡ 中断触发时 | 中小数据量、不定长接收 | 频繁中断有开销 |
| DMA | `_DMA` | 🚀 仅配置时 | 大数据量、高速传输   | 配置较复杂   |

---

## （六）UART 中断服务函数

### 1、ISR 调用链

```
USART1_IRQHandler()                          ← 启动文件中定义
  → HAL_UART_IRQHandler(&huart1)            ← HAL 库处理
    → HAL_UART_RxCpltCallback(&huart1)      ← 用户重写的回调
```

### 2、中断服务函数（stm32f1xx_it.c）

```c
void USART1_IRQHandler(void)
{
    HAL_UART_IRQHandler(&huart1);   // HAL 内部自动处理中断标志清除和回调分发
}
```

> **与 [[raw/STM32/HAL库/09-HAL中断|09-HAL中断]] 的联系**：UART 中断也受 NVIC 管理，可通过 `HAL_NVIC_SetPriority()` 设置抢占优先级和子优先级。

---

## （七）printf 重定向到串口

### 1、方法一：重写 fputc（HAL 库 + MicroLIB）

```c
#include <stdio.h>

// 重定向 fputc，使 printf 输出到 USART1
int fputc(int ch, FILE *f)
{
    HAL_UART_Transmit(&huart1, (uint8_t *)&ch, 1, HAL_MAX_DELAY);
    return ch;
}

// 使用示例
printf("Hello, UART! Temperature = %.2f C\r\n", temp);
```

> 在 Keil 中需勾选 **Use MicroLIB**，否则 `printf` 可能无法正常工作。

### 2、方法二：使用 HAL_UART_Printf（HAL 库 1.25+）

部分 HAL 库版本提供了专用的格式化输出函数，但重定向 `fputc` 是最通用的做法。

---

## （八）常见错误处理

### 1、错误标志位

| 标志               | 含义   | 常见原因             |
| ---------------- | ---- | ---------------- |
| `UART_ERROR_PE`  | 校验错误 | 波特率不匹配、线路干扰      |
| `UART_ERROR_NE`  | 噪声错误 | 信号质量差、线缆过长       |
| `UART_ERROR_FE`  | 帧错误  | 波特率不匹配、起始位检测失败   |
| `UART_ERROR_ORE` | 溢出错误 | 接收数据未及时读取，被新数据覆盖 |

### 2、溢出错误（ORE）处理

```c
void HAL_UART_ErrorCallback(UART_HandleTypeDef *huart)
{
    if (huart->Instance == USART1)
    {
        if (__HAL_UART_GET_FLAG(huart, UART_FLAG_ORE))
        {
            // 清除溢出标志并重新启动接收
            __HAL_UART_CLEAR_OREFLAG(huart);
            HAL_UART_Receive_IT(&huart1, &rx_byte, 1);
        }
    }
}
```

---

## （九）调试建议

1. **先用阻塞方式验证硬件**：确认 TX/RX 接线正确、波特率匹配
2. **用逻辑分析仪/串口助手**抓取实际波形，对比理论帧格式
3. **printf 重定向**是最快的调试手段，比 LED 闪烁高效得多
4. **检查时钟配置**：波特率由外设时钟分频得到，时钟配置错误会导致波特率偏差

---

> **相关笔记**：[[raw/STM32/HAL库/USART|USART]] · [[raw/STM32/HAL库/09-HAL中断|09-HAL中断]]

