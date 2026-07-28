---
tags: [STM32, HAL库, GPIO]
status: active
---

## 零、CubeMX 配置步骤

> 📌 以下步骤是使用 HAL 库开发 STM32 时的标准配置流程，每个项目都应先完成此基础配置。

### Step 1：SYS → 调试接口配置

1. 左侧点击 **SYS**
2. **Debug** 下拉框选择 **Serial Wire**（SWD 接口）
3. 保持默认的 SYSCLK Source 为 `HSE`（外部高速晶振）

| 参数 | 设置 | 说明 |
|------|------|------|
| Debug | **Serial Wire** | SWD 调试接口，只需 2 根线（SWDIO + SWCLK） |
| SYSCLK Source | **HSE** | 使用外部高速晶振作为系统时钟源 |
| Timebase Source | **SysTick** | HAL 延时函数使用的定时器，默认即可 |

> ⚠️ **必须最先配置此项**，否则烧录几次后芯片会被锁死（SWD 引脚被占用）。选择 Serial Wire 后，`PA13`(SWDIO) 和 `PA14`(SWCLK) 会被自动占用。

### Step 2：RCC → 时钟源配置

1. 左侧点击 **System Core** → **RCC**
2. 配置时钟源：

| 参数 | 设置 | 说明 |
|------|------|------|
| High Speed Clock (HSE) | **Crystal/Ceramic Resonator** | 使用外部晶振（开发板上 8MHz 晶振） |
| Low Speed Clock (LSE) | **Disable** | 本阶段不需要低速晶振（RTC 等才需要） |

3. 点击顶部 **Clock Configuration** 标签页，确认时钟树：
   - 输入频率填入晶振实际值（通常 **8 MHz**）
   - PLL 配置会自动计算，目标 SYSCLK 一般为 **72 MHz**（F103）或 **168 MHz**（F407）
   - 确认 **HCLK** 输出频率正确

> 💡 HSE 外部晶振比内部 HSI RC 振荡器精度高得多，**所有正式项目都应使用 HSE**。如果开发板没有外部晶振，才选 HSI。

> ⚠️ CubeMX 修改 HSE 后，Clock Configuration 页面可能短暂报红，**手动点击一下输入频率框再回车**即可重新计算。

### Step 3：GPIO → 引脚分配认知

1. 左侧点击 **System Core** → **GPIO**
2. 在右侧芯片引脚图上可以直观看到所有引脚的状态：

| 引脚颜色/状态 | 含义 |
|-------------|------|
| **绿色** | 已被分配功能（如 SYS 的 SWDIO/SWCLK） |
| **灰色** | 未使用的普通 GPIO |
| **黄色** | 有冲突或需注意的引脚 |
| **紫色** | 电源/地引脚（VDD、VSS、VBAT 等） |

3. **分配引脚的方法**：直接在右侧引脚图上**左键点击**某个引脚，弹出下拉菜单选择功能（如 `GPIO_Output`、`GPIO_Input` 等）
4. 已分配引脚可在 **GPIO** 列表中进一步配置：

| 参数 | 说明 |
|------|------|
| GPIO Output Level | 初始输出电平：High / Low |
| GPIO Mode | 推挽输出 / 开漏输出 / 上拉输入 等 |
| GPIO Pull-up/Pull-down | 内部上拉 / 下拉 / 无 |
| Maximum Output Speed | Low / Medium / High / Very High |
| User Label | 自定义标签（生成代码中用此名称代替引脚号） |

> 💡 常用引脚缩写：**PA0~PA15** = GPIOA 的 0~15 号引脚，同理 PB、PC、PD。`PA13`/`PA14` 默认被 SWD 占用，普通项目中不要分配给其他功能。

### Step 4：Project Manager → 工程输出

1. 左侧点击 **Project Manager**
2. **Project** 标签页：

| 参数 | 设置 | 说明 |
|------|------|------|
| Project Name | 自行命名 | 如 `LED_Blink` |
| Location | 选择保存路径 | 建议路径中**不要有中文和空格** |
| Toolchain/IDE | **MDK-ARM** | 因为使用 Keil 编译 |
| Minimum required version | 选择安装的 Keil 版本 | 如 `V5.38` |

3. **Code Generator** 标签页：
   - ✅ 勾选 **Generate peripheral initialization as a pair of .c/.h files**（每个外设独立文件，方便管理）
   - ✅ 勾选 **Keep User Code when re-generating**（保留手写代码不被覆盖）
4. 点击右上角 **GENERATE CODE** 生成工程

> ⚠️ 生成路径**必须全英文且无空格**，否则 Keil 可能无法正常打开工程。

### Step 5：Keil 中打开工程并编译

1. 打开工程目录下 `MDK-ARM/xxx.uvprojx` 文件（双击即可用 Keil 打开）
2. 点击 **Build**（或按 **F7**）编译一次，确认无错误
3. 查看 **Build Output** 窗口：
   - `0 Error(s), 0 Warning(s)` → 编译通过
   - 有错误 → 根据错误信息排查（通常是路径或配置问题）
4. 编译通过后，连接开发板，点击 **Download**（或按 **F8**）烧录

> 💡 如果 Keil 报找不到头文件，检查 CubeMX 生成的 `Inc` 目录是否正确；如果报找不到 `.s` 启动文件，确认 Keil 的 Device 选择与芯片型号一致。

---

**![](../Assets/Pasted%20image%2020251222124237.png)
彩色引脚是特殊引脚，灰色的是普通IO引脚

正极 vcc  vdd               负极   gnd    vss
vbat备用电池                复位键   Nrst         启动模式选择      boot0

GPIOA B C D

---

> **相关笔记**：[[03-GPIO输出模式-概览]] · [[07-LED闪灯]] · [[08-按钮实验]]
 