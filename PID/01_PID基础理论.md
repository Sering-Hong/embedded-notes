---
tags:
  - PID
  - 控制算法
  - 基础理论
status: 已完成
---

# PID 基础理论

**PID** 是**比例**（Proportional）、**积分**（Integral）、**微分**（Derivative）的缩写，是一种经典的闭环控制算法。它通过动态调整输出值（Output），使被控对象某一物理量的实际值（Actual）快速、准确、稳定地跟踪目标值（Target）。

**核心思想**：PID 基于误差调控，规定 `误差 = 目标值 - 实际值`，PID 的任务是使误差趋近于 0。PID 对被控对象模型要求低，无需精确建模。

---

## 一、PID 三个分量

### 1.1 比例项（P）

**作用**：对当前误差进行线性放大，是控制的"主力"。

- **优点**：反应速度快，误差越大输出越大
- **缺点**：存在稳态误差（当误差产生的输出刚好被阻力抵消时，系统无法继续消除剩余误差）
- **Kp 太大**：系统超调、振荡
- **Kp 太小**：响应迟缓

$$P = K_p \cdot e(k)$$

---

### 1.2 积分项（I）

**作用**：对历史误差进行累加，用于消除稳态误差（如摩擦力、重力等持续性扰动）。

- **优点**：能消除比例项无法消除的稳态误差
- **缺点**：容易导致**积分饱和（Integral Windup）**，长时间累积的误差会造成超调和振荡

$$I = K_i \cdot \sum_{j=0}^{k} e(j)$$

---

### 1.3 微分项（D）

**作用**：根据误差的**变化率**（导数）提供阻尼，抑制误差的快速变化，减小超调。

- **优点**：具有"预测"特性，能提前抑制振荡
- **缺点**：Kd 太大时系统响应变得迟钝，且容易放大高频噪声

$$D = K_d \cdot \frac{de(t)}{dt}$$

---

## 二、PID 完整公式

### 2.1 连续形式

$$u(t) = K_p \cdot e(t) + K_i \cdot \int_{0}^{t} e(\tau) d\tau + K_d \cdot \frac{de(t)}{dt}$$

### 2.2 离散形式（位置式 PID）

在单片机中按采样周期 T 进行离散化：

$$u(k) = K_p \cdot e(k) + K_i \cdot T \cdot \sum_{j=0}^{k} e(j) + \frac{K_d}{T} \cdot (e(k) - e(k-1))$$

> **提示：** 离散化后，积分用**累加**近似，微分用**差分**（本次误差 - 上次误差）近似。采样周期 T 越小，差分越接近真实导数。

### 2.3 位置式 vs 增量式

| 对比项 | 位置式 PID | 增量式 PID |
|--------|-----------|-----------|
| **输出含义** | 控制量全量（如 PWM = 200） | 控制量变化量（如 PWM += -10） |
| **公式** | $u(k) = K_p e(k) + K_i \sum e(j) + K_d (e(k)-e(k-1))$ | $\Delta u(k) = K_p(e(k)-e(k-1)) + K_i e(k) + K_d(e(k)-2e(k-1)+e(k-2))$ |
| **历史误差** | 需要累加所有历史误差 | 只需最近三次误差 |
| **停止控制后** | 输出归零，执行器停转 | 输出保持，执行器维持当前状态 |
| **积分饱和** | 需要手动限幅防饱和 | 天然抗饱和 |
| **抗干扰** | 单次干扰会持续累积影响 | 单次干扰影响有限 |
| **适用场景** | 通用场景，结构简单 | 电机控制、需要无扰切换的场景 |

---

## 三、采样周期的实现

采样周期应**远小于系统的时间常数**（一般取 1/10 ~ 1/20）。太大会导致控制不稳，太小则增加 CPU 负担并放大传感器噪声（尤其影响 Kd 项）。

| 方法 | 精度 | 特点 | 推荐程度 |
|------|------|------|---------|
| **延时函数** | 低 | 实现简单，但时间不准 | 不推荐 |
| **定时器中断** | 高 | 时间精确，最常用 | **推荐** |
| **定时器 + 独立读取** | 高 | 避免传感器重复读取 | 最佳实践 |

```c
// 定时器中断方式（推荐）
// 采样周期：10ms（100Hz）
void TIM2_IRQHandler(void)
{
    if (TIM_GetITStatus(TIM2, TIM_IT_Update) != RESET)
    {
        TIM_ClearITPendingBit(TIM2, TIM_IT_Update);

        // 读取传感器（仅在中断中读一次）
        float actual = Read_Encoder();

        // 计算 PID
        float output = PID_Calculate(&pid_speed, target, actual);

        // 输出到执行器
        Set_PWM(output);
    }
}
```

---

## 四、程序实现框架

```c
// PID 结构体定义
typedef struct {
    float Kp, Ki, Kd;       // 三个增益系数
    float error;             // 当前误差
    float error_last;        // 上次误差
    float error_sum;         // 误差累积（积分项）
    float output;            // PID 输出
} PID_TypeDef;

// PID 计算函数（位置式）
float PID_Calculate(PID_TypeDef *pid, float target, float actual)
{
    pid->error = target - actual;                    // 计算当前误差
    pid->error_sum += pid->error;                     // 误差累加（积分）
    float error_diff = pid->error - pid->error_last;  // 误差差分（微分）

    // PID 输出
    pid->output = pid->Kp * pid->error
                + pid->Ki * pid->error_sum
                + pid->Kd * error_diff;

    pid->error_last = pid->error;  // 保存本次误差
    return pid->output;
}
```

> **提示：** 注意编码器测速方向和 PWM 驱动方向要一致，确保构成**负反馈**调节。若方向相反，系统会正反馈导致失控。

---

## 五、PID 参数数量级的确定

通过**开环测试**估算 Kp 的初始值：

```c
// 开环测试步骤：
// 1. 给一个固定 PWM 输出（如 PWM = 100）
// 2. 测量系统实际响应（如实际速度 = 180）
// 3. 计算 Kp 初始值

float Kp_init = target_value / actual_value;
// 例如：目标速度 500，实际响应 180 → Kp ≈ 2.78
```

> **提示：** 这只是粗略的经验起点，后续仍需根据实际表现进行调参。

---

## 六、PID 调参方法

### 6.1 经验调参法（先 P 后 I 再 D）

| 步骤 | 操作 | 观察指标 |
|------|------|---------|
| ① 只调 Kp | 从小到大增加 Kp | 系统能快速响应但存在稳态误差 |
| ② 加入 Ki | 从小到大增加 Ki | 稳态误差逐渐消除，但可能出现超调 |
| ③ 加入 Kd | 从小到大增加 Kd | 超调减小，振荡被抑制 |

### 6.2 Ziegler-Nichols 临界振荡法

1. 令 Ki = 0，Kd = 0，逐渐增大 Kp
2. 系统出现**等幅振荡**时，记录此时的 Kp 值为**临界增益 Ku**
3. 记录振荡周期为**临界周期 Tu**
4. 按下表计算参数：

| 控制器类型 | Kp | Ki | Kd |
|-----------|----|----|-----|
| **P** | $0.5 K_u$ | 0 | 0 |
| **PI** | $0.45 K_u$ | $\frac{1.2 K_p}{T_u}$ | 0 |
| **PID** | $0.6 K_u$ | $\frac{2 K_p}{T_u}$ | $\frac{K_p T_u}{8}$ |

---

> [!note] 参考资料
> - 正点原子 STM32 教程 — PID 控制部分
> - 《自动控制原理》— 经典控制理论
> - [PID Control - Wikipedia](https://en.wikipedia.org/wiki/PID_controller)

---

> **相关笔记**：[[PID/02_PID算法改进|算法改进]] · [[PID/04_双环PID的基本理论|双环PID]] · [[PID/03_程序优化|程序优化]]
