---
tags: [STM32, HAL库, GPIO]
status: active
---

## 零、CubeMX 配置步骤

> 本节以 GPIO 输入模式为例，演示从 CubeMX 到 Keil 的完整配置流程。输入模式的**核心配置项**在 Step 3。

### Step 1：SYS → Serial Wire

打开 CubeMX，点击 **SYS**，将 Debug 选择为 **Serial Wire**。

> [!warning]
> 每次新建工程都应先配置 Serial Wire，否则下载一次程序后芯片可能锁死（SWD 被关闭）。

### Step 2：GPIO 引脚选择

在 **Pinout** 视图中，点击目标引脚（如 PA9），在弹出菜单中选择 **GPIO_Input**。

> 可以一次选择多个引脚，批量配置为 GPIO_Input。

### Step 3：GPIO 参数配置（重点）

在左侧 **System Core → GPIO** 中，选中已配置为 Input 的引脚，配置以下参数：

| 参数 | 说明 |
|------|------|
| **GPIO mode** | Input 模式下无需额外设置模式，上拉/下拉/浮空由 Pull-up/Pull-down 决定 |
| **GPIO Pull-up/Pull-down** | 决定引脚的默认电平状态，是本节的核心配置 |
| **GPIO Maximum output speed** | 输入模式下无需关注（该项用于输出模式） |
| **User Label** | 给引脚取别名，如 `KEY`，生成代码后会自动宏定义 `KEY_Pin`、`KEY_GPIO_Port` |

**四种输入模式在 CubeMX 中的对应配置：**

| 输入模式 | GPIO Pull-up/Pull-down 选择 | 场景 |
|---------|---------------------------|------|
| **输入上拉** | **Pull-up** | 按键接 GND，悬空时默认高电平 |
| **输入下拉** | **Pull-down** | 按键接 Vdd，悬空时默认低电平 |
| **输入浮空** | **No Pull（浮空）** | 外部电路已提供确定电平，无需内部电阻 |
| **模拟模式** | **Analog** | ADC 采集、DAC 输出等模拟信号场景 |

> [!warning]
> 模拟模式需要在 GPIO mode 中选择 **Analog**，仅将 Pull-up/Pull-down 设为 No Pull 是不够的。

> [!tip]
> 实际开发中**上拉输入最为常用**。按键接 GND 时配置为 Pull-up，未按下时读 1、按下时读 0，逻辑清晰且抗干扰能力强。

### Step 4：Project Manager → MDK-ARM

进入 **Project Manager** 页面：

1. **Project Location**：选择工程存放路径
2. **Project Name**：填写工程名称
3. **Toolchain / IDE**：选择 **MDK-ARM**（即 Keil）
4. **Code Generator** 中勾选 **Generate peripheral initialization as a pair of .c/.h files**（每个外设独立文件，便于管理）

### Step 5：Keil 打开编译

1. 点击右上角 **GENERATE CODE** 生成工程
2. 在工程目录下找到 `.uvprojx` 文件，双击用 Keil 打开
3. 点击 **Build**（或 F7）编译，确认无报错

> [!tip]
> 生成的代码中，GPIO 初始化函数位于 `gpio.c`。可以在 `USER CODE BEGIN` 和 `USER CODE END` 之间添加自己的读取逻辑，这样 CubeMX 重新生成代码时不会覆盖你写的内容。

---

## 四种输入模式

![](../Assets/Pasted%20image%2020251222152847.png)

| 模式       | 说明                            | 记忆锚点    |
| -------- | ----------------------------- | ------- |
| **输入上拉** | 使能上拉电阻（接 Vdd），引脚悬空时默认**高电平**  | 上 → 高   |
| **输入下拉** | 使能下拉电阻（接 GND），引脚悬空时默认**低电平**  | 下 → 低   |
| **输入浮空** | 上拉和下拉电阻都**不使能**，引脚电平完全由外部电路决定 | 外界说了算   |
| **模拟模式** | 不经过数字输入通道，用于 ADC 采集等模拟信号场景    | 给 ADC 用 |

四种模式的本质区别：**内部上拉/下拉电阻的开关状态**。

---

## 上拉与下拉电阻的作用

上拉/下拉电阻的核心作用：**保证引脚在浮空（未接外部信号）时，也能输出稳定的电平**，避免因环境电磁干扰导致电平随机跳变（"悬空不确定态"）。

以按键电路为例：
- **上拉输入** + 按键接 GND → 未按下时读 1，按下时读 0
- **下拉输入** + 按键接 Vdd → 未按下时读 0，按下时读 1

> 上拉/下拉更常用，因为它们比浮空模式更"安全"——始终提供一个确定的默认电平。

---

## HAL 库读取函数

![](../Assets/Pasted%20image%2020251222154715.png)

```c
GPIO_PinState HAL_GPIO_ReadPin(GPIOx, GPIO_Pin)
```

| 参数 / 返回 | 含义 |
|-------------|------|
| `GPIOx` | GPIO 组编号，如 `GPIOA` ~ `GPIOD` |
| `GPIO_Pin` | 引脚编号，`GPIO_PIN_0` ~ `GPIO_PIN_15` |
| 返回值 `GPIO_PIN_RESET` | 低电平，对应值 **0** |
| 返回值 `GPIO_PIN_SET` | 高电平，对应值 **1** |

返回值使用枚举 `GPIO_PinState`，将 0/1 语义化为 `RESET`/`SET`。

---

## 按键输入实例（PA9 上拉输入）

![](../Assets/Pasted%20image%2020251222153432.png)
![](../Assets/Pasted%20image%2020251222153530.png)

1. 将 PA9 配置为**输入上拉模式**
2. 按键一端接 PA9，另一端接 GND
3. **未按下** → 引脚浮空 → 上拉电阻拉到 Vdd → `HAL_GPIO_ReadPin` 返回 `SET`（1）
4. **按下** → 引脚接通 GND → 电平被拉低 → `HAL_GPIO_ReadPin` 返回 `RESET`（0）

---

> **相关笔记**：[[03-GPIO输出模式-概览]]
