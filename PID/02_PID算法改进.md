---
tags:
  - PID
  - 控制算法
  - 算法改进
status: 已完成
---

# PID 算法改进

标准 PID 在实际工程中存在积分饱和、目标突变冲击、传感器噪声等问题。本文介绍六种常用的 PID 改进方法，用于提升控制系统的稳定性和鲁棒性。

---

## 一、积分限幅（Integral Clamping）

**问题**：积分项会不断累加。当执行器故障或持续存在大误差时，积分项可能累积到非常大的值，导致输出饱和——系统在一段时间内满速运行，PID 失去调控能力。

**解决方法**：为积分项设定上下限，超出范围时钳位。

$$I_{out} = \text{clamp}\left(K_i \sum e(j),\ I_{min},\ I_{max}\right)$$

```c
// 积分限幅实现
pid->error_sum += pid->error;

// 限幅处理
if (pid->error_sum > pid->integral_max)
    pid->error_sum = pid->integral_max;
else if (pid->error_sum < -pid->integral_max)
    pid->error_sum = -pid->integral_max;
```

> **提示：** 积分限幅值可通过开环测试确定：调节到目标速度，观察稳定时的积分累加值，限幅值设为略大于该值即可。

---

## 二、积分分离（Integral Separation）

**问题**：系统刚启动或目标值大幅变化时，误差很大，积分项快速累积导致严重超调。

**解决方法**：设定误差阈值，只有当误差小于阈值时才启用积分项，误差较大时只使用 P 和 D 控制。

$$I_{out} = \begin{cases} K_i \sum e(j), & |e(k)| < \text{阈值} \\ 0, & |e(k)| \geq \text{阈值} \end{cases}$$

```c
// 积分分离实现
pid->error_sum += pid->error;

// 当误差大于阈值时，清零积分项
if (fabs(pid->error) > pid->integral_threshold)
{
    pid->error_sum = 0;
}
```

---

## 三、变速积分（Variable-Speed Integral）

**问题**：积分分离在阈值处有"硬切换"，可能导致控制量突变。

**解决方法**：用一个关于误差的函数来线性调节积分系数，使积分项的变化更平滑。

$$I_{out} = K_i \cdot f(e(k)) \cdot \sum e(j)$$

其中 $f(e)$ 是误差的函数，误差越大，积分作用越弱；误差越小，积分作用越强。

```c
// 变速积分实现
float factor = 0;
if (fabs(pid->error) < pid->integral_threshold)
{
    factor = 1.0f;  // 误差小，积分全额参与
}
else if (fabs(pid->error) < pid->integral_threshold * 2)
{
    // 线性衰减
    factor = 1.0f - (fabs(pid->error) - pid->integral_threshold)
                   / pid->integral_threshold;
}
else
{
    factor = 0.0f;  // 误差大，积分不参与
}

pid->error_sum += pid->error * factor;
```

---

## 四、微分先行（Derivative on Measurement）

**问题**：标准 PID 对"误差"做微分。当目标值突变时（如从 10 跳到 100），误差瞬间剧变，微分项输出一个巨大的冲击量，导致系统不稳定。

**解决方法**：将"对误差的微分"改为"对实际值的微分"。实际值是系统的真实状态，不会像目标值那样突变，因此微分输出更平稳。

$$D_{\text{standard}} = K_d \cdot (e(k) - e(k-1))$$

$$D_{\text{derivative\_on\_measurement}} = -K_d \cdot (y(k) - y(k-1))$$

> **提示：** 公式中的负号是因为：实际值变大时误差变小，负号用于抵消这个逻辑关系，使微分的调节方向与原来一致。

```c
// 微分先行实现
float d_term = -(actual - actual_last);  // 对实际值求差分
pid->output = pid->Kp * pid->error
            + pid->Ki * pid->error_sum
            + pid->Kd * d_term;
```

---

## 五、不完全微分（Filtered Derivative）

**问题**：传感器容易受噪声影响，微分项对高频噪声最为敏感（噪声的高频变化率很大），导致微分输出剧烈抖动。

**解决方法**：在微分项后加入**一阶低通滤波器**（一阶惯性环节），滤除高频噪声。

$$D_{\text{filtered}} = \alpha \cdot D_{\text{raw}} + (1-\alpha) \cdot D_{\text{filtered\_last}}$$

其中 $\alpha = \frac{T}{T + RC}$，T 为采样周期，RC 为滤波器时间常数。

- $\alpha$ 越小，滤波越强，但时延越大
- $\alpha$ 越大，响应越快，但滤波效果越弱

```c
// 不完全微分实现
float d_raw = pid->error - pid->error_last;  // 原始微分
float alpha = 0.3f;  // 滤波系数（0~1），越小滤波越强

// 一阶低通滤波
pid->d_filtered = alpha * d_raw + (1.0f - alpha) * pid->d_filtered_last;
pid->d_filtered_last = pid->d_filtered;

pid->output = pid->Kp * pid->error
            + pid->Ki * pid->error_sum
            + pid->Kd * pid->d_filtered;
```

---

## 六、输出偏移（Output Dead Zone）

**问题**：当 PID 输出值较小时，无法克服电机的静摩擦力，电机不转，但 PID 仍在持续积分，导致系统抖动。

**解决方法**：设定死区（Dead Zone），当输出绝对值小于阈值时，直接输出 0。

$$u_{out} = \begin{cases} u_{raw}, & |u_{raw}| > \text{死区阈值} \\ 0, & |u_{raw}| \leq \text{死区阈值} \end{cases}$$

```c
// 输出偏移实现
if (fabs(pid->output) < pid->dead_zone)
{
    pid->output = 0;
}
```

---

## 改进方法总结对比

| 改进方法 | 解决的问题 | 核心思路 | 代价 |
|---------|-----------|---------|------|
| **积分限幅** | 积分饱和 | 限制积分项最大值 | 可能牺牲消除稳态误差的能力 |
| **积分分离** | 大误差时积分导致超调 | 大误差时关闭积分 | 阈值选取需要经验 |
| **变速积分** | 积分分离的硬切换 | 误差越大积分越弱 | 实现稍复杂 |
| **微分先行** | 目标值突变冲击 | 对实际值微分而非误差 | 公式有负号，注意方向 |
| **不完全微分** | 传感器噪声被放大 | 微分项加低通滤波 | 引入一定时延 |
| **输出偏移** | 小输出时电机抖动 | 设置死区 | 死区内无控制作用 |

---

> [!note] 参考资料
> - 正点原子 STM32 教程 — PID 改进部分
> - 《自动控制原理》— PID 工程改进方法

---

> **相关笔记**：[[PID/01_PID基础理论|PID基础]] · [[PID/03_程序优化|程序优化]] · [[PID/04_双环PID的基本理论|双环PID]]
