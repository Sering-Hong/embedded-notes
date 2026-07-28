---
tags:
  - Linux
  - ARM
  - 驱动开发
  - 音频
  - ALSA
  - I2S
  - codec
status: 已完成
---

# Linux音频驱动实验

## 实验目标

学习Linux **ALSA音频驱动**框架，掌握音频驱动编写方法。

> [!tip] 前置知识
> 本篇基于 [[64_Linux_多点电容触摸屏实验]] 的内容，假设你已经掌握：
> - I2C/SPI驱动
> - platform驱动框架
> - 设备树配置

---

## 一、ALSA音频架构

### 1.1 架构图

```
┌─────────────────────────────────────────────────────────┐
│                      应用层                              │
│  aplay / arecord / ALSA-lib                             │
└──────────────────────────────┬──────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────┐
│              ALSA核心层 (snd-core)                      │
│  PCM设备 / Control设备 / Mixer设备                      │
└──────────┬──────────────────────────────┬───────────────┘
           │                              │
           ▼                              ▼
┌─────────────────────┐      ┌─────────────────────┐
│   Platform驱动       │      │    Codec驱动         │
│  (CPU DAI)          │      │   (Codec DAI)       │
│  I2S/SAI控制器       │      │   WM8960/ES8388     │
└─────────────────────┘      └─────────────────────┘
```

---

## 二、音频驱动三要素

| 组件 | 说明 | 示例 |
|------|------|------|
| Platform | CPU端DAI驱动 | SAI/I2S控制器 |
| Codec | 音频编解码芯片 | WM8960 |
| Machine | 连接Platform和Codec | 声卡配置 |

---

## 三、设备树配置

```dts
/ {
    sound {
        compatible = "simple-audio-card";
        simple-audio-card,name = "imx6ul-wm8960";
        simple-audio-card,format = "i2s";
        simple-audio-card,bitclock-master = <&dailink_master>;
        simple-audio-card,frame-master = <&dailink_master>;

        dailink_master: simple-audio-card,cpu {
            sound-dai = <&sai2>;
        };

        simple-audio-card,codec {
            sound-dai = <&codec>;
        };
    };
};

&sai2 {
    status = "okay";
};

&i2c1 {
    codec: wm8960@1a {
        compatible = "wlf,wm8960";
        reg = <0x1a>;
    };
};
```

---

## 四、音频测试命令

```bash
# 查看声卡
arecord -l
aplay -l

# 播放音频
aplay test.wav

# 录音
arecord -d 5 -f cd test.wav

# 调节音量
amixer sset Headphone 80%
```

---

## 相关笔记

- [[64_Linux_多点电容触摸屏实验]] - 触摸屏驱动
- [[66_Linux CAN驱动实验]] - CAN驱动
