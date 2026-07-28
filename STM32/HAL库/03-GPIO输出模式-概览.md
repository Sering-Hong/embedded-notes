---
tags: [STM32, HAL库, GPIO]
status: active
---

## 零、CubeMX 配置步骤

### Step 1：SYS → Serial Wire（调试接口）

> ⚠️ **必须最先配置调试接口！** 如果不配置 Serial Wire，下载一次程序后芯片可能锁死，只能通过 ST-Link 重新烧录才能恢复。

在 **Pinout View** 中点击 `SYS`：

| 参数 | 设置 |
|------|------|
| Debug | Serial Wire |

---

### Step 2：GPIO 引脚选择

在 **Pinout View** 中点击目标引脚（例如 PA5），根据用途选择：

| 用途 | 选择模式 | 说明 |
|------|---------|------|
| 控制 LED / 蜂鸣器 / 继电器 | **GPIO_Output** | 通用输出，软件直接控制电平 |
| UART TX / SPI SCK / TIM PWM | **GPIO_AF_PP** | 复用输出，由片上外设自动接管 |

---

### Step 3：GPIO 参数配置（核心）

在左侧 **System Core → GPIO** 中配置参数，也可在 Pinout View 中右键引脚直接设置。

#### GPIO Output Type（输出类型）

| 选项 | 含义 | 适用场景 |
|------|------|---------|
| **Output Push Pull** | 推挽输出（P-MOS + N-MOS 交替工作） | LED 驱动、GPIO 翻转等大多数场景 |
| **Output Open Drain** | 开漏输出（只有 N-MOS 工作） | I²C 总线、电平转换、线与逻辑 |

> 💡 **推挽是最常用的输出类型**，默认选它就行。只有 I²C 等需要"线与"的场景才选开漏。

#### GPIO Pull-up/Pull-down（上下拉）

| 选项 | 适用场景 |
|------|---------|
| **No Pull** | 推挽输出一般不需要上下拉（推挽自身能主动输出高低电平） |
| Pull-up | 开漏输出 + 外部无上拉时，可用内部上拉（但驱动能力弱，远不如外部上拉电阻） |
| Pull-down | 较少用于输出模式 |

> ⚠️ 推挽输出选 **No Pull** 即可。开漏输出如果外部没有上拉电阻，可以临时用内部 Pull-up，但建议**加外部上拉电阻**以获得更强的驱动能力。

#### Maximum Output Speed（最大输出速度）

| 选项 | 翻转速率 | 典型场景 |
|------|---------|---------|
| **Low** | 较慢 | LED 亮灭、继电器控制（**功耗最低**） |
| **Medium** | 中等 | 一般 GPIO 翻转 |
| **High** | 最快 | 高频信号输出（如 SPI SCK、PWM） |

> 💡 **速度越快，功耗越高**。不是所有场景都需要高速，LED 控制选 Low 就够了。速度不够会导致波形失真（上升/下降沿变缓）。

#### User Label（用户标签）

给引脚起一个有意义的别名，CubeMX 会自动生成对应的宏定义：

| 设置 | 生成的宏 | 代码中使用 |
|------|---------|-----------|
| `LED_GREEN` | `LED_GREEN_Pin` + `LED_GREEN_GPIO_Port` | `HAL_GPIO_WritePin(LED_GREEN_GPIO_Port, LED_GREEN_Pin, GPIO_PIN_SET)` |

> 💡 起好标签后就不用再记引脚号了，代码可读性大大提升。

---

### Step 4：Project Manager 设置

| 参数 | 设置 |
|------|------|
| Toolchain/IDE | **MDK-ARM** |
| Generate peripheral initialization as a pair of .c/.h files | **勾选** |

> ⚠️ 记得勾选"生成 .c/.h 文件"，否则所有初始化代码都会堆在 `main.c` 里，不利于维护。

---

### Step 5：Generate Code → Keil 打开编译

1. 点击 **Generate Code**
2. 打开生成的 `.uvprojx` 工程文件
3. 点击 **Build**（F7）编译，确认 0 Error / 0 Warning

---

## 概述

STM32 的 GPIO 输出一共有 **四种模式**（2×2 组合）：

| | 推挽输出 | 开漏输出 |
|---|---------|---------|
| **通用** | 通用推挽输出 | 通用开漏输出 |
| **复用** | 复用推挽输出 | 复用开漏输出 |

"推挽/开漏"决定的是 **硬件驱动方式**（MOS 管怎么工作），"通用/复用"决定的是 **谁来控制引脚**（软件还是外设）。下面分别讲解这两组区别。

---

## 一、推挽输出 vs 开漏输出

![](../Assets/Pasted%20image%2020251222125436.png)

两者的区别在于内部 **MOS 管的工作方式**不同：

### 推挽输出（Push-Pull）— 交替导通

![](../Assets/Pasted%20image%2020251222125709.png)

可以看成是两个开关，**上面（P-MOS）和下面（N-MOS）交替导通**：

- **输入 0** → P-MOS 关断，N-MOS 导通 → 引脚接 Vss → **输出低电平**
- **输入 1** → P-MOS 导通，N-MOS 关断 → 引脚接 Vdd → **输出高电平**

> **特点**：既可以主动输出高电平，也可以主动输出低电平，**驱动能力强**。

### 开漏输出（Open-Drain）— 上管恒断

![](../Assets/Pasted%20image%2020251222130021.png)

上面的 P-MOS **恒断**，不参与工作，只有下面的 N-MOS 在工作：

- **输入 0** → N-MOS 导通 → 引脚接 Vss → **输出低电平**
- **输入 1** → N-MOS 关断 → 上下管都不通 → 电流 I = 0 → 电阻 R = U/0 = ∞ → **高阻抗状态（Hi-Z）**

> **特点**：只能主动拉低，**不能主动拉高**。输出高电平时引脚实际处于**高阻抗（悬空）状态**，必须靠**外部上拉电阻**将电平拉高。

### 推挽 vs 开漏 对比

| | 推挽输出 | 开漏输出 |
|---|---------|---------|
| **P-MOS** | 参与工作（交替导通） | 恒断（不工作） |
| **N-MOS** | 参与工作（交替导通） | 参与工作 |
| **输出高电平** | 主动推高（P-MOS 导通） | 靠外部上拉电阻（引脚高阻抗） |
| **输出低电平** | 主动拉低（N-MOS 导通） | 主动拉低（N-MOS 导通） |
| **驱动能力** | 强（可推可拉） | 较弱（只能拉低） |
| **典型应用** | LED 驱动、GPIO 翻转 | I²C 总线、电平转换、线与逻辑 |

### 为什么 I²C 用开漏？

开漏输出 + 外部上拉可以实现**线与逻辑**：多个设备挂在同一根总线上，任何设备都可以拉低总线，但没有设备会主动推高。这样多个设备同时通信时**不会产生短路冲突**。

---

## 二、通用输出 vs 复用输出

![](../Assets/Pasted%20image%2020251222130243.png)

| | 通用输出 | 复用输出 |
|---|---------|---------|
| **控制方** | 软件直接控制（通过 ODR 寄存器） | 由片上外设自动控制 |
| **类比** | **手动挡** — 你手动翻转电平 | **自动挡** — 硬件自动翻转电平 |
| **典型应用** | 点亮 LED、驱动蜂鸣器、控制继电器 | UART 的 TX、SPI 的 SCK/MOSI、PWM 输出 |
| **HAL 函数** | `HAL_GPIO_WritePin()` 手动拉高/拉低 | 配置为复用功能后，外设自动接管引脚 |

简单理解：
- **通用** = 直接输出高低电压去控制 LED 等外设
- **复用** = 由串口、SPI、定时器等外设托管引脚的输出时序，不需要 CPU 干预

---

## 三、实际应用选型

| 应用场景 | 推荐模式 | 原因 |
|---------|---------|------|
| 点亮 LED / 蜂鸣器 | **通用推挽** | 驱动能力强，高低电平都能主动输出 |
| I²C 通信（SDA/SCL） | **通用开漏** + 外部上拉 | 需要线与逻辑，避免总线冲突 |
| UART TX / SPI MOSI | **复用推挽** | 由串口/SPI 外设自动控制输出时序 |
| 3.3V→5V 电平转换 | **开漏** + 5V 上拉电阻 | 开漏只负责拉低，高电平由上拉电阻决定 |
| 驱动继电器（需大电流） | **通用推挽** + 外部三极管/MOS 管 | GPIO 驱动能力有限，需外部电路放大 |

---

## 四、配置代码示例

```c
// 通用推挽输出 — 点亮 LED
GPIO_InitTypeDef GPIO_InitStruct = {0};
GPIO_InitStruct.Pin   = GPIO_PIN_5;
GPIO_InitStruct.Mode  = GPIO_MODE_OUTPUT_PP;   // 推挽输出
GPIO_InitStruct.Pull  = GPIO_NOPULL;
GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);

// 输出高电平
HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);
// 输出低电平
HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET);
// 翻转电平
HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
```

---

> **相关笔记**：[[01-STM32 HAL库开发]] · [[06-GPIO输入模式]]
