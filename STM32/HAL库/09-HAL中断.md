---
tags: [STM32, HAL库, 中断, NVIC]
status: active
---

## 零、CubeMX 配置步骤

### Step 1：SYS → Serial Wire

打开 CubeMX，先在左侧 **System Core → SYS** 中将 **Debug** 选项设为 **Serial Wire**。

> ⚠️ 务必首先开启 Serial Wire，否则后续下载/调试时芯片可能被锁死，无法再通过 SWD 连接。

### Step 2：GPIO 引脚配置（以 PA0 外部中断为例）

1. 在芯片引脚视图中**左键单击 PA0**，将其功能选为 **GPIO_EXTI0**（外部中断线 0）
2. 左侧出现 **GPIO** 配置页，点击进入：
   - **GPIO Mode** → **External Interrupt Mode with Pull-up**（上拉输入，按下接地触发）
   - **GPIO Pull-up/Pull-down** → **Pull-up**
   - **Trigger** → **Falling Edge**（下降沿触发，即按键按下时触发）

> 💡 选择 **Interrupt** 而非 Event 模式的区别：Interrupt 模式会经过 NVIC 进入中断服务函数处理；Event 模式不经过 NVIC，仅产生硬件事件信号，适用于 DMA 等场景。

| 参数 | 设置值 | 说明 |
|------|--------|------|
| GPIO mode | External Interrupt Mode with Pull-up | 上拉中断输入 |
| Pull-up/Pull-down | Pull-up | 未按下时为高电平 |
| Trigger | Falling Edge | 按键按下（高→低）时触发 |
| User Label | KEY | 可选，便于代码中使用 `KEY_Pin` 等宏 |

### Step 3：NVIC 配置（重点！）

点击 **System Core → NVIC**，打开 NVIC 配置页面。

#### 3.1 NVIC Settings：使能中断通道

在右侧 **NVIC Settings** 标签页中，找到 **EXTI line0 interruption** 这一行：

- ☑️ **勾选 Enabled** —— 使能 EXTI0 中断通道
- **Preemption Priority**（抢占优先级）→ 设为 **1**
- **Sub Priority**（子优先级）→ 设为 **0**

> ⚠️ 如果不勾选 Enabled，中断虽然能触发标志位，但 NVIC 不会响应，ISR 永远不会被调用——这是初学者最常见的 bug。

#### 3.2 NVIC System Handler：选择优先级分组

在页面上方的 **NVIC System Handler** 区域（或 System Core → NVIC 顶部），找到 **Preemption Priority Grouping** 下拉框：

- 选择 **Group 2**（2 位抢占 + 2 位子优先级）

> 💡 **Group 2 是最常用的分组**——抢占和子优先级各 4 级，兼顾嵌套能力和排队控制。

#### 3.3 各分组分配方案对比

NVIC 共 4 位优先级，Group 决定高/低位如何切割：

| 分组 | 抢占位数 | 子优先级位数 | 抢占级别数 | 子级别数 | 典型应用场景 |
|:---:|:---:|:---:|:---:|:---:|------|
| Group 0 | 0 位 | 4 位 | 1 级（无抢占） | 16 级 | 无嵌套需求，仅靠排队区分 |
| Group 1 | 1 位 | 3 位 | 2 级 | 8 级 | 简单两级嵌套（如紧急/普通） |
| **Group 2** | **2 位** | **2 位** | **4 级** | **4 级** | **通用首选，嵌套+排队均衡** |
| Group 3 | 3 位 | 1 位 | 8 级 | 2 级 | 多级嵌套、子优先级仅需区分先后 |
| Group 4 | 4 位 | 0 位 | 16 级 | 1 级（无子优先级） | 全抢占，无同级排队区分 |

> ⚠️ 同一工程中所有中断共用一个 Group，不能为不同中断设置不同的 Group。Group 在系统初始化时设定一次即可。

### Step 4：Project Manager → MDK-ARM

1. 点击顶部 **Project Manager** 标签
2. **Project Name**：填写工程名（如 `HAL EXTI Demo`）
3. **Project Location**：选择工程存放路径
4. **Toolchain/IDE**：选择 **MDK-ARM**（Keil）
5. **Code Generator** 栏中建议勾选：
   - ☑️ **Generate peripheral initialization as a pair of .c/.h files**（每个外设单独生成文件，便于管理）
6. 点击右上角 **GENERATE CODE** 生成工程

> 💡 生成完毕后，CubeMX 会在 `Core/Src/stm32f1xx_it.c` 中自动生成 `EXTI0_IRQHandler` 中断服务函数框架，无需手动编写入口。

### Step 5：Keil 打开编译

1. 在生成输出目录中找到 `.uvprojx` 文件，双击用 Keil 打开
2. 点击 **Build**（或按 F7）编译工程，确认 **0 Error, 0 Warning**
3. 连接开发板，点击 **Download**（或按 F8）烧录
4. 按下 PA0 对应的按键，观察 LED 翻转——说明中断配置成功

> ⚠️ 如果编译报错找不到头文件，检查 **Options for Target → C/C++ → Include Paths** 是否包含 `Core/Inc` 和对应外设的头文件路径。

---

## （一）NVIC 中断管理系统

### 1、NVIC 架构总览

NVIC（Nested Vectored Interrupt Controller，嵌套向量中断控制器）是 STM32 内核中的**中断调度中心**，负责管理所有外设的中断请求。

![](../../Assets/Pasted%20image%2020260417115258.png)

**工作流程：**

1. **左侧外设模块**（GPIO、UART、Timer、ADC 等）产生中断请求，通过各自的通道连接到 NVIC
2. NVIC 内部的**仲裁电路**根据优先级决定哪个中断先执行
3. 仲裁完成后，NVIC 根据结果到 **Flash 中的中断向量表**查找对应的**中断响应函数（ISR）**并跳转执行

> 类比理解：NVIC 就像医院的分诊台——多个病人（中断源）同时来挂号，分诊台（仲裁电路）根据病情紧急程度（优先级）决定谁先就诊，然后引导到对应的诊室（中断函数）。

### 2、中断排队规则

![](../../Assets/Pasted%20image%2020260417115325.png)

当多个中断同时到来时，NVIC 按以下规则排队：

- **优先级数字越小 → 优先级越高 → 排队越靠前**
- **优先级相同时 → 遵循先来后到原则**（图中两个 3 号中断，先到的排前面）

> **注意**：数字 0 是最高优先级，数字越大优先级越低——这与直觉相反，务必牢记！

---

## （二）中断优先级的位结构

### 1、4 位优先级寄存器

STM32 使用优先级寄存器中的 **4 个位（bit3 ~ bit0）** 来表示中断优先级，取值范围为 0 ~ 15 共 **16 级**。

![](../../Assets/Pasted%20image%2020260417115209.png)

| 二进制 | 十进级 | 含义 |
|:---:|:---:|------|
| `0000b` | 0 | **最高优先级**（最紧急） |
| `0001b` | 1 | 次高优先级 |
| ... | ... | ... |
| `1110b` | 14 | 次低优先级 |
| `1111b` | 15 | **最低优先级**（最不紧急） |

### 2、抢占优先级与子优先级的分组

这 4 个位被**切分为两组**：高位部分分配给**抢占优先级**，低位部分分配给**子优先级**。具体如何切分，由 **NVIC 优先级分组**（Priority Group）决定。

![](../../Assets/Pasted%20image%2020260417115943.png)

**各分组配置对照表：**

| 分组方案 | 抢占优先级位数 | 子优先级位数 | 抢占级别数 | 子级别数 |
|:---:|:---:|:---:|:---:|:---:|
| Group 0 | 0 位 | 4 位 | 1 级（无抢占） | 16 级 |
| Group 1 | 1 位 | 3 位 | 2 级 | 8 级 |
| **Group 2** | **2 位** | **2 位** | **4 级** | **4 级** |
| Group 3 | 3 位 | 1 位 | 8 级 | 2 级 |
| Group 4 | 4 位 | 0 位 | 16 级 | 1 级（无子优先级） |

### 3、抢占优先级 vs 子优先级——核心区别

| | 抢占优先级（Preemption Priority） | 子优先级（Sub Priority） |
|---|---|---|
| **核心作用** | 决定**能否打断**正在执行的低优先级中断（嵌套） | 抢占优先级相同时，决定**谁先排队** |
| **能否嵌套** | ✅ 高抢占可以打断低抢占 | ❌ 不能打断，只能排队等待 |
| **位分配** | 从高位（bit3）开始占用 | 从低位（bit0）开始占用 |

> **记忆口诀**：
> - **抢占决定"能不能插队"**（嵌套能力）
> - **子优先级决定"同级谁先排"**（仅影响排队顺序）

### 4、中断嵌套实例分析

![](../../Assets/Pasted%20image%2020260417115614.png)

上图展示了一个 Group 2 配置（抢占 2 位 + 子优先级 2 位）下的嵌套场景，每个中断标注为 **(抢占优先级, 子优先级)**：

- 中断 `(3,3)` 正在执行 → 中断 `(3,2)` 到来：抢占优先级相同（都是 3），**不能打断**，排队等待
- 中断 `(3,3)` 正在执行 → 中断 `(2,0)` 到来：抢占优先级更高（2 < 3），**可以打断**，形成嵌套
- 两个 `14` 号中断（优先级编号相同）：按**先来后到**顺序排队

> 图中 `1011B`（二进制）= 十进制 11，高 2 位 `10` = 抢占优先级 2，低 2 位 `11` = 子优先级 3，即组合 `(2,3)`。

---

## （三）HAL 库中断配置函数

### 1、优先级分组配置

```c
// 在系统初始化时调用，通常放在 main() 开头
// 参数：NVIC_PRIORITYGROUP_0 ~ NVIC_PRIORITYGROUP_4
HAL_NVIC_SetPriorityGrouping(NVIC_PRIORITYGROUP_2);
```

| 宏定义 | 对应分组 | 抢占位数 | 子优先级位数 |
|--------|---------|:---:|:---:|
| `NVIC_PRIORITYGROUP_0` | Group 0 | 0 | 4 |
| `NVIC_PRIORITYGROUP_1` | Group 1 | 1 | 3 |
| `NVIC_PRIORITYGROUP_2` | Group 2 | 2 | 2 |
| `NVIC_PRIORITYGROUP_3` | Group 3 | 3 | 1 |
| `NVIC_PRIORITYGROUP_4` | Group 4 | 4 | 0 |

> **注意**：此函数影响的是**整个系统**的优先级分组，通常在程序开始时配置一次即可，所有中断共用同一分组。

### 2、单个中断优先级配置

```c
// 参数1：中断通道名（如 EXTI0_IRQn、TIM2_IRQn 等）
// 参数2：抢占优先级（0 ~ 根据分组确定的最大值）
// 参数3：子优先级（0 ~ 根据分组确定的最大值）
HAL_NVIC_SetPriority(EXTI0_IRQn, 1, 0);

// 使能该中断通道
HAL_NVIC_EnableIRQ(EXTI0_IRQn);
```

### 3、典型初始化模板

```c
void HAL_NVIC_Init(void)
{
    // 1. 设置优先级分组（全局，只需调用一次）
    HAL_NVIC_SetPriorityGrouping(NVIC_PRIORITYGROUP_2);

    // 2. 配置具体中断的优先级并使能
    HAL_NVIC_SetPriority(EXTI0_IRQn, 1, 0);    // 外部中断0：抢占1，子0
    HAL_NVIC_EnableIRQ(EXTI0_IRQn);             // 使能该中断通道（打开中断开关）

    HAL_NVIC_SetPriority(TIM2_IRQn, 2, 1);     // 定时器2：抢占2，子1
    HAL_NVIC_EnableIRQ(TIM2_IRQn);              // 使能该中断通道
}
```

> **优先级数值越小越紧急**：上述配置中，EXTI0（抢占 1）可以打断 TIM2（抢占 2）的中断服务函数。

---

## （四）完整代码示例

### 示例 1：外部中断（EXTI）——按键中断控制 LED

以 PA0 按键触发 EXTI0 中断为例，按下按键翻转 LED 状态。

**main.c：**

```c
#include "main.h"

int main(void)
{
    HAL_Init();
    SystemClock_Config();   // 配置系统时钟（CubeMX 自动生成）

    // 1. 设置优先级分组（全局，只调用一次）
    HAL_NVIC_SetPriorityGrouping(NVIC_PRIORITYGROUP_2);

    // 2. 使能 EXTI0 中断通道并配置优先级
    HAL_NVIC_SetPriority(EXTI0_IRQn, 1, 0);
    HAL_NVIC_EnableIRQ(EXTI0_IRQn);

    MX_GPIO_Init();         // GPIO 初始化（CubeMX 自动生成）

    while (1)
    {
        // 主循环 —— 中断在后台响应，不阻塞主程序
    }
}

// 外部中断回调函数（HAL 统一入口）
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    if (GPIO_Pin == GPIO_PIN_0)     // 确认是 PA0 触发
    {
        HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);   // 翻转 PC13 LED
        HAL_Delay(50);                              // 简易消抖
    }
}
```

> **说明**：HAL 库不会直接调用你的 `HAL_GPIO_EXTI_Callback`，而是由中断向量表 → `EXTI0_IRQHandler` → `HAL_GPIO_EXTI_IRQHandler` → `HAL_GPIO_EXTI_Callback` 逐层调用。你只需重写回调函数即可。

**中断服务函数（stm32f1xx_it.c）：**

```c
void EXTI0_IRQHandler(void)
{
    HAL_GPIO_EXTI_IRQHandler(GPIO_PIN_0);   // HAL 内部会清除中断标志并调用回调
}
```

### 示例 2：定时器中断（TIM）——周期性任务

以 TIM2 为例，配置 1 秒周期中断，每次触发翻转 LED。

**main.c 中配置：**

```c
TIM_HandleTypeDef htim2;

void TIM2_Init(void)
{
    __HAL_RCC_TIM2_CLK_ENABLE();

    htim2.Instance               = TIM2;
    htim2.Init.Prescaler         = 7200 - 1;    // 72MHz / 7200 = 10kHz
    htim2.Init.CounterMode       = TIM_COUNTERMODE_UP;
    htim2.Init.Period            = 10000 - 1;   // 10kHz / 10000 = 1Hz（1秒）
    htim2.Init.ClockDivision     = TIM_CLOCKDIVISION_DIV1;
    HAL_TIM_Base_Init(&htim2);

    // 配置 NVIC 优先级并使能
    HAL_NVIC_SetPriority(TIM2_IRQn, 2, 1);
    HAL_NVIC_EnableIRQ(TIM2_IRQn);
}

int main(void)
{
    HAL_Init();
    SystemClock_Config();
    HAL_NVIC_SetPriorityGrouping(NVIC_PRIORITYGROUP_2);

    MX_GPIO_Init();
    TIM2_Init();

    HAL_TIM_Base_Start_IT(&htim2);   // 启动定时器 + 中断

    while (1)
    {
        // 主循环
    }
}
```

**定时器中断回调与服务函数：**

```c
// 定时器周期回调（HAL 统一入口）
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
    if (htim->Instance == TIM2)     // 确认是 TIM2 触发
    {
        HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);
    }
}

// 中断服务函数
void TIM2_IRQHandler(void)
{
    HAL_TIM_IRQHandler(&htim2);    // HAL 内部会清除标志并调用 PeriodElapsedCallback
}
```

### 示例 3：中断嵌套演示——抢占与排队

使用 Group 2 配置（抢占 2 位 + 子优先级 2 位），演示高抢占优先级中断打断低抢占优先级中断。

```c
/*
 * Group 2 下：
 *   TIM2  → 抢占 3, 子 0   （低优先级，可被抢占）
 *   EXTI0 → 抢占 1, 子 0   （高优先级，可打断 TIM2）
 *
 * 执行流程：
 *   TIM2 中断触发 → 开始处理
 *   处理期间按下按键 → EXTI0 触发
 *   EXTI0 抢占 TIM2，先执行 EXTI0 回调
 *   EXTI0 执行完毕 → 自动返回继续执行 TIM2
 */

int main(void)
{
    HAL_Init();
    SystemClock_Config();
    HAL_NVIC_SetPriorityGrouping(NVIC_PRIORITYGROUP_2);

    MX_GPIO_Init();

    // TIM2：抢占优先级 3（较低），先让它开始运行
    HAL_NVIC_SetPriority(TIM2_IRQn, 3, 0);
    HAL_NVIC_EnableIRQ(TIM2_IRQn);
    HAL_TIM_Base_Start_IT(&htim2);

    // EXTI0：抢占优先级 1（较高），可以打断 TIM2
    HAL_NVIC_SetPriority(EXTI0_IRQn, 1, 0);
    HAL_NVIC_EnableIRQ(EXTI0_IRQn);

    while (1)
    {
    }
}

// TIM2 回调 —— 模拟耗时较长的中断处理
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
    if (htim->Instance == TIM2)
    {
        // 点亮 LED，表示进入 TIM2 中断
        HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);
        // 模拟耗时操作（实际中慎用延时，仅作演示）
        HAL_Delay(500);
        // TIM2 中断处理结束前， EXTI0 可以抢占进来
        HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);
    }
}

// EXTI0 回调 —— 按键中断，抢占 TIM2
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    if (GPIO_Pin == GPIO_PIN_0)
    {
        // 快速翻转 LED，说明 EXTI0 成功抢占了 TIM2
        for (int i = 0; i < 5; i++)
        {
            HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_14);
            HAL_Delay(50);
        }
    }
}
```

> **验证方法**：用逻辑分析仪或示波器观察 PC13 和 PC14 引脚波形。PC13 在 TIM2 中断中亮 500ms，如果在 500ms 内按下按键，PC14 会出现 5 次翻转，说明 EXTI0 成功抢占了 TIM2。

### 示例 4：同一中断源排队——同优先级不嵌套

两个中断抢占优先级相同（均为 2），子优先级也相同，观察排队行为：

```c
// 两个中断同为抢占 2，子优先级 0 —— 不能互相打断
HAL_NVIC_SetPriority(EXTI0_IRQn, 2, 0);    // 按键 A
HAL_NVIC_SetPriority(EXTI1_IRQn, 2, 0);    // 按键 B

// 结果：先按的先执行，后按的排队等待
// 即使中断 A 还在处理中按下 B，B 也不会抢占，必须等 A 结束
```

> **对比**：如果改为 `EXTI0(2, 0)` 和 `EXTI1(2, 1)`，子优先级不同但抢占优先级相同——结果一样，**子优先级不影响抢占**，只在两者同时到来时决定排队先后。

---

## （五）注意事项

1. **全局分组一致性**：`HAL_NVIC_SetPriorityGrouping()` 应在所有 `HAL_NVIC_SetPriority()` 之前调用，且整个项目只调用一次
2. **中断向量表**：每个中断通道对应中断向量表中的一个固定位置，HAL 库通过启动文件（`startup_stm32f103xb.s`）自动定义
3. **中断服务函数命名**：必须与启动文件中的向量表名称完全一致（如 `void EXTI0_IRQHandler(void)`），否则不会被正确链接
4. **CubeMX 生成的代码**：使用 CubeMX 时，优先级分组在 **NVIC 配置页面**设置，HAL 库会自动生成对应初始化代码

---

> **相关笔记**：[[STM32/标准库/中断|中断（标准库）]] · [[STM32/HAL库/01-STM32 HAL库开发|01-STM32 HAL库开发]] · [[STM32/HAL库/10-HAL输入捕获|10-HAL输入捕获]]
