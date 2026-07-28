---
tags: [STM32, HAL库, GPIO]
status: active
---

## 零、CubeMX 配置步骤

### Step 1：SYS → Serial Wire

打开 CubeMX，点击芯片引脚图中的 **SYS** 外设，将 **Serial Wire** 使能。这会占用 SWDIO 和 SWCLK 两个引脚，用于 ST-Link 调试下载。如果不开启，后续无法通过 ST-Link 烧录和调试程序。

### Step 2：GPIO 引脚选择

在芯片引脚图上找到板载 LED 对应的引脚（如 **PC13**），点击该引脚并选择 **GPIO_Output**。

### Step 3：GPIO 参数配置

在左侧 **System Core → GPIO** 中，点击已配置的引脚，设置以下参数：

| 参数 | 选择 | 说明 |
|------|------|------|
| GPIO Output Level | **High** | 初始输出高电平。假设低电平点亮 LED，开机时 High 初始为灭 |
| GPIO Mode | **Output Push Pull** | 推挽输出，驱动能力强，逻辑直观 |
| GPIO Pull-up/Pull-down | **No Pull** | 推挽模式下内部上下拉不起作用，无需配置 |
| Maximum Output Speed | **Low** | LED 频率很低，Low（2 MHz）足够，省功耗减干扰 |
| User Label | **LED** | 给引脚起别名，代码中可用 `LED_Pin`、`LED_GPIO_Port` 识别 |

### Step 4：Project Manager 配置

进入 **Project Manager** 页面：

- **Toolchain/IDE** 选择 **MDK-ARM**（即 Keil）
- 勾选 **Generate peripheral initialization as .c/.h files per peripheral** —— 将外设初始化代码生成独立的 `.c` 和 `.h` 文件，方便管理
- 勾选 **Keep User Code when re-generating** —— 重新生成代码时保留 `USER CODE BEGIN/END` 之间的自定义代码

配置完成后点击 **GENERATE CODE** 生成工程。

### Step 5：Keil 打开并编译

在生成的工程目录中找到 `.uvprojx` 文件，双击用 Keil 打开。首次编译前建议修改优化等级（详见后文「Keil 调试器配置」）：**魔术棒 → C/C++ → Optimization → Level 0 (-O0)**。然后点击 **Build**（或按 F7）编译工程，确认无报错后即可开始编写代码。

---

## LED 硬件接法：推挽 vs 开漏

![](../Assets/Pasted%20image%2020251222131149.png)

一般有这两种接法，根据前面的知识现在对这部分有更好的理解。注意是要接正极还是负极。

| 模式 | 写 0 | 写 1 |
|------|------|------|
| **推挽输出** | IO 输出低电平，LED 熄灭 | IO 输出高电平，LED 点亮 |
| **开漏输出** | IO 拉低到地，LED 点亮 | P-MOS 截止 = 高阻态，LED **熄灭** |

> ⚠️ **关键区别**：开漏的接 1 是高阻态（相当于断开），是熄灭！逻辑和推挽**相反**。板载 LED 一般用**推挽输出**，因为逻辑直观、驱动能力强。

## CubeMX 中 GPIO 配置参数

> 以下是各参数的详细解释。配置步骤详见笔记开头「零、CubeMX 配置步骤」中的 Step 3。

![](../Assets/Pasted%20image%2020251222132021.png)

- **GPIO output level**：初始电平。`High` = 初始值 1（高电压），`Low` = 初始值 0（低电压）。初始状态一般想让它不亮，根据接法去配置即可。
- **GPIO mode**：Output Push Pull（推挽）/ Output Open Drain（开漏），LED 驱动一般选**推挽**。
- **GPIO Pull-up/Pull-down**：见下方说明。
- **Maximum output speed**：见下方说明。
- **User Label**：给引脚起别名（如 LED），方便代码中识别。

### 上拉/下拉电阻的说明

> 上拉/下拉不是输入模式专属，**所有模式都能配置**，但主要在**输入模式**下才有意义。

- **推挽输出**：P-MOS 和 N-MOS 已经在主动驱动高低电平，内部上下拉电阻**不起作用**（被覆盖了），所以输出模式下一般选 **No pull**。
- **开漏输出**：写 1 时是高阻态，若没有外接上拉电阻，芯片内部的上拉可以辅助把电平拉高。但 LED 场景通常不需要。
- **输入模式**：这才是上下拉的主战场。悬空输入时电平不确定，容易跳变；配上拉/下拉可以让引脚有确定的默认电平（如按键检测）。

### 最大输出速度

![](../Assets/Pasted%20image%2020251222132200.png)

| 速度等级 | 翻转速率 | 适用场景 |
|---------|---------|---------|
| Low | 2 MHz | LED 闪烁等低频场景 ✓ |
| Medium | 10 MHz | UART、SPI 等中速通信 |
| High | 50 MHz | 高速 SPI、外部存储器接口 |

> LED 频率很低，用 Low 即可。选高速只会增加功耗和 EMI 干扰，够用就行。

## HAL 库 GPIO 操作函数

![](../Assets/Pasted%20image%2020251222132750.png)

### HAL_GPIO_WritePin — 向 IO 口写 0 或 1

```c
void HAL_GPIO_WritePin(GPIOx, GPIO_Pin, PinState)
```

- **GPIOx**：端口号，如 `GPIOA` ~ `GPIOG`（板载灯是 **GPIOC**）
- **GPIO_Pin**：引脚号，`GPIO_PIN_0` ~ `GPIO_PIN_15`
- **PinState**：`GPIO_PIN_SET` = 写 1，`GPIO_PIN_RESET` = 写 0

```c
// 示例：点亮 LED（假设推挽 + 低电平点亮）
HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);    // 写 1，亮
HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);  // 写 0，灭
```

![](../Assets/Pasted%20image%2020251222132851.png)

### HAL_Delay — 阻塞式延时

```c
void HAL_Delay(uint32_t Delay)  // 参数单位：毫秒
```

例如 `HAL_Delay(500)` 即延时 0.5 秒。

> ⚠️ `HAL_Delay` 是**阻塞式延时**，执行期间 CPU 空等不做任何事。后续学习定时器和 FreeRTOS 后会有非阻塞替代方案。

## 最终代码

![](../../Assets/Pasted%20image%2020260219200625.png)

```c
/* USER CODE BEGIN WHILE */
while (1)
{
    HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);    // 亮
    HAL_Delay(500);
    HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);  // 灭
    HAL_Delay(500);
    /* USER CODE END WHILE */
}
```

> ⚠️ 代码**必须写在 BEGIN 和 END 之间**，写在外面的代码下次用 CubeMX 重新生成时**会被删除**。

## Keil 调试器配置

![](../../Assets/Pasted%20image%2020260219201503.png)

使用 ST-Link 调试前，需要修改优化等级：

1. 打开**魔术棒**（Options for Target）
2. 选择 **C/C++** 页签
3. 将 Optimization 从 Level 3 改为 **Level 0 (-O0)**

> 高等级优化会重排甚至删除代码，导致断点失效、变量被优化掉。**Level 0 关闭优化**，调试时所见即所得。

---

> **相关笔记**：[[01-STM32 HAL库开发]] · [[03-GPIO输出模式-概览]]