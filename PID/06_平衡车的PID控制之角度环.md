---
tags:
  - PID
  - 控制算法
  - 角度环
  - 平衡车
status: 已完成
---

# 平衡车的 PID 控制之角度环

平衡车的核心是通过 PID 控制车身俯仰角为 0 来维持直立。角度环是三环控制中的**内环**，直接驱动电机。

---

## 一、平衡车三环控制架构

平衡车通常使用三个 PID 环路协同工作：

| 环路 | 目标 | 作用 | 周期 | 优先级 |
|------|------|------|------|--------|
| **角度环** | 俯仰角 = 0° | 维持车身直立 | 10ms | 最高（内环） |
| **速度环** | 达到目标速度 | 控制前进/后退 | 50ms | 中（外环） |
| **转向环** | 左右转弯 | 控制方向 | 50ms | 独立 |

```
速度目标 ──→ [速度环PID] ──→ 角度目标偏移量
                                 │
角度目标 ──→ [角度环PID] ──→ 左/右电机 PWM
                                 │
转向目标 ──→ [转向环PID] ──→ 差速补偿
```

> **提示：** 角度环的输出直接作用于两个电机，是整个系统的"执行层"。速度环和转向环的输出最终都会转化为角度环的目标偏移量。

---

## 二、差速转弯原理

平衡车转弯依靠**左右轮差速**实现：

- **左轮速度** = 平均速度 + 差分值
- **右轮速度** = 平均速度 - 差分值

$$V_{left} = V_{avg} + \Delta V$$

$$V_{right} = V_{avg} - \Delta V$$

### 2.1 差速控制逻辑

| 差分值 | 效果 |
|--------|------|
| $\Delta V = 0$ | 直行（左右轮等速） |
| $\Delta V > 0$ | 左转（右轮快于左轮） |
| $\Delta V < 0$ | 右转（左轮快于右轮） |

### 2.2 PWM 输出合并

```c
// 合并三环输出
float angle_output = PID_Position_Calculate(&pid_angle,
                                             angle_target,
                                             current_angle);

float turn_output = PID_Position_Calculate(&pid_turn,
                                            turn_target,
                                            current_gyro_z);

// 左右电机最终 PWM
int pwm_left  = (int)(angle_output + turn_output);
int pwm_right = (int)(angle_output - turn_output);

// 限幅
pwm_left  = CLAMP(pwm_left, -PWM_MAX, PWM_MAX);
pwm_right = CLAMP(pwm_right, -PWM_MAX, PWM_MAX);

Set_Motor(PWM_LEFT, pwm_left);
Set_Motor(PWM_RIGHT, pwm_right);
```

---

## 三、角度环 PID 实现

角度环作为内环，需要**快速响应**和**高频率**控制：

```c
PID_TypeDef pid_angle;

void Angle_PID_Init(void)
{
    // 内环参数：响应要快，Kp 和 Kd 相对较大
    PID_Init(&pid_angle, 8.0f, 0.2f, 1.5f);

    // 输出范围（PWM）
    pid_angle.output_max = 1000.0f;
    pid_angle.output_min = -1000.0f;
}

// 角度环定时器中断（10ms）
void TIM2_IRQHandler(void)
{
    if (TIM_GetITStatus(TIM2, TIM_IT_Update) != RESET)
    {
        TIM_ClearITPendingBit(TIM2, TIM_IT_Update);

        // 读取互补滤波后的俯仰角
        float angle = Get_Complementary_Angle();

        // 计算角度环 PID
        float pwm = PID_Position_Calculate(&pid_angle,
                                            angle_target,  // 通常为 0
                                            angle);

        // 输出到电机
        Set_PWM((int)pwm);
    }
}
```

---

## 四、角度环调参要点

| 参数 | 调整方向 | 现象 |
|------|---------|------|
| Kp ↑ | 响应变快 | 过大会振荡，过小车身会慢慢倒 |
| Ki ↑ | 消除稳态误差 | 过大会低频振荡 |
| Kd ↑ | 抑制振荡 | 过大会响应迟钝，且放大噪声 |

**推荐调参步骤**：
1. Ki = 0, Kd = 0，逐渐增大 Kp 直到车身能勉强站立但振荡
2. 加入 Kd，增大直到振荡明显减小
3. 加入 Ki，小幅增大以消除微小的稳态误差
4. 反复微调三个参数，直到车身稳定站立

---

> [!note] 参考资料
> - 正点原子 STM32 教程 — 平衡车角度环控制

---

> **相关笔记**：[[PID/04_双环PID的基本理论|双环PID]] · [[PID/05_平衡车基于MPU6050的俯仰角和互补滤波|MPU6050]] · [[PID/07_PID的速度环|速度环]]
