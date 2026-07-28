---
tags:
  - Linux
  - YOLO
  - AI
  - 目标检测
  - 边缘计算
  - OpenCV
status: 已完成
---

# YOLO 配置与部署指南

> [!tip] 前置知识
> 本篇假设你已具备以下基础：
> - 已安装 Linux 系统（物理机或虚拟机），推荐 Ubuntu 20.04/22.04 LTS
> - 了解基本的 Linux 命令操作（参考 [[Linux 终端常用快捷键与命令速查]]）
> - 了解 Python 基本语法和 pip 包管理
>
> 如果需要搭建 Linux 虚拟机环境，本文末尾有详细的虚拟机配置建议。

YOLO（You Only Look Once）是目前最流行的实时目标检测算法之一。本文记录了从 PC 端训练环境搭建、模型格式转换、到边缘开发板（RDK X5）部署的完整流程，以及在 Linux 环境下的配置踩坑经验。

---

## 一、 模型格式对比

YOLO 模型在训练、转换、部署的不同阶段会用到不同的文件格式。理解它们之间的关系是部署的第一步。

| 格式 | 全称 | 特点 | 适用场景 |
|------|------|------|----------|
| `.pt` | PyTorch | 原始训练格式，通用性强，文件较大 | 训练、研究、通用推理 |
| `.onnx` | Open Neural Network Exchange | 跨框架标准格式，兼容性好 | 跨平台部署、模型转换中间格式 |
| `.bin` | 二进制模型 | 针对特定硬件优化，体积小 | 边缘设备部署（如 RDK X5） |
| `.tflite` | TensorFlow Lite | 移动端/嵌入式优化 | Android、树莓派 |
| `.engine` | TensorRT | NVIDIA GPU 加速推理格式 | NVIDIA GPU 高速推理 |

**格式转换关系：**

```
PyTorch (.pt) → ONNX (.onnx) → 特定硬件格式 (.bin / .tflite)
     ↑                                ↑
  训练导出                         硬件厂商工具链转换

转换工具链示例：
  YOLOv8 (.pt)
      │
      ├─→ yolo export format=onnx    →  ONNX (.onnx)
      │
      ├─→ 地平线工具链               →  BIN (.bin)  [用于 RDK X5]
      │
      ├─→ tflite_convert             →  TFLite (.tflite)  [用于移动端]
      │
      └─→ trtexec                    →  TensorRT (.engine)  [用于 NVIDIA GPU]
```

> [!note] 为什么不能直接用 `.pt` 部署？
> `.pt` 文件包含完整的 PyTorch 运行时信息（模型结构、权重、优化器状态等），需要 PyTorch 环境才能运行。嵌入式设备通常没有足够资源运行完整的 PyTorch，所以需要转换为硬件厂商专用的轻量格式。

---

## 二、 PC 端训练环境搭建

### 2.1 Python 虚拟环境（推荐）

> [!warning] 强烈建议使用虚拟环境
> 直接在系统 Python 中安装 YOLO 依赖容易污染系统环境。使用虚拟环境可以隔离不同项目的依赖，避免版本冲突。

```bash
# 步骤 1：创建虚拟环境
$ python3 -m venv yolo_env
# 会在当前目录下创建 yolo_env/ 文件夹，包含独立的 Python 解释器

# 步骤 2：激活虚拟环境
$ source yolo_env/bin/activate        # Linux / macOS
# 激活后终端提示符前会显示 (yolo_env)，表示当前使用的是虚拟环境中的 Python
# Windows: yolo_env\Scripts\activate

# 步骤 3：升级 pip（可选但推荐）
(yolo_env) $ pip install --upgrade pip

# 步骤 4：安装核心依赖
(yolo_env) $ pip install torch torchvision        # PyTorch 深度学习框架
(yolo_env) $ pip install ultralytics              # YOLOv8 官方库
(yolo_env) $ pip install opencv-python            # OpenCV 图像处理

# 步骤 5：验证安装
(yolo_env) $ python3 -c "import torch; print(torch.cuda.is_available())"
# 输出 True 表示 GPU 可用，False 表示只能用 CPU 训练（会很慢）
```

> [!tip] CUDA 加速
> 如果你有 NVIDIA 显卡，安装 PyTorch 时应选择 CUDA 版本：
> ```bash
> # 去 PyTorch 官网 (pytorch.org) 获取对应你 CUDA 版本的安装命令
> # 例如 CUDA 11.8：
> pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118
> ```
> 没有 NVIDIA 显卡也没关系，CPU 可以训练，只是速度慢很多。

### 2.2 YOLOv5 使用

```bash
# 克隆仓库
(yolo_env) $ git clone https://github.com/ultralytics/yolov5.git
(yolo_env) $ cd yolov5

# 安装依赖
(yolo_env) $ pip install -r requirements.txt

# 训练模型
# --data: 数据集配置文件（YAML 格式，定义类别和路径）
# --weights: 预训练权重（迁移学习，比从零训练快得多）
# --epochs: 训练轮数
(yolo_env) $ python train.py --data your_data.yaml --weights yolov5s.pt --epochs 100

# 推理测试
# --source: 可以是图片、视频、摄像头（0）、RTSP 流等
(yolo_env) $ python detect.py --weights best.pt --source image.jpg

# 导出 ONNX 格式
(yolo_env) $ python export.py --weights best.pt --include onnx
```

### 2.3 YOLOv8 使用

```bash
# 安装（ultralytics 包已集成 YOLOv8）
(yolo_env) $ pip install ultralytics

# 训练
(yolo_env) $ yolo detect train data=coco128.yaml model=yolov8n.pt epochs=100 imgsz=640
# data: 数据集配置
# model: 基础模型（n=最小最快, s=小, m=中, l=大, x=最大最精确）
# imgsz: 输入图片尺寸

# 推理
(yolo_env) $ yolo detect predict model=best.pt source=image.jpg

# 导出 ONNX
(yolo_env) $ yolo export model=best.pt format=onnx
```

> [!tip] YOLOv5 vs YOLOv8 选择建议
> | 维度 | YOLOv5 | YOLOv8 |
> |------|--------|--------|
> | 社区资源 | 更多教程和预训练模型 | 资源增长中 |
> | API 风格 | Python 脚本调用 | 命令行 + Python 均支持 |
> | 部署兼容 | ONNX/TFLite/TensorRT 导出成熟 | 同样支持，正在完善 |
> | 推荐场景 | 需要大量社区参考时 | 新项目推荐 |

---

## 三、 RDK X5 开发板部署

### 3.1 硬件参数

**RDK X5** 是地平线（Horizon Robotics）推出的边缘 AI 开发板，基于 BPU（Brain Processing Unit）架构，适合部署轻量级 AI 模型。

| 参数 | 说明 |
|------|------|
| AI 算力 | 10 TOPS（INT8） |
| CPU | 4 核 ARM Cortex-A55 |
| NPU | 地平线 BPU |
| 操作系统 | Linux（基于 Debian） |
| 摄像头接口 | MIPI CSI / USB |
| 网络接口 | 以太网 / Wi-Fi |

### 3.2 部署流程

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ 1. 训练模型  │────→│ 2. 导出 ONNX │────→│ 3. 转换 BIN  │────→│ 4. 部署到 RDK│
│   (PC 端)    │     │   (PC 端)    │     │  (地平线工具) │     │   (开发板)   │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
  使用 YOLOv5/v8        python export.py      ONNX → BIN           SCP 传输模型
  训练 .pt 模型         --include onnx       需要校准数据集         运行推理程序
```

**步骤详解：**

```bash
# 步骤 1：PC 端训练（同上，略）

# 步骤 2：导出 ONNX
(yolo_env) $ yolo export model=best.pt format=onnx

# 步骤 3：使用地平线工具链转换 ONNX → BIN
# 需要安装地平线的模型转换工具（参考地平线官方文档）
# 转换时需要提供校准数据集（用于 INT8 量化）
$ hb_mapper makertbin --config model_config.yaml

# 步骤 4：通过 SCP 传输模型到 RDK X5
$ scp best.bin user@rdk_x5_ip:/home/user/models/

# 步骤 5：在 RDK X5 上运行推理
$ python infer_rdk.py --model /home/user/models/best.bin --camera 0
```

> [!note] 校准数据集是什么？
> INT8 量化需要知道模型输入数据的分布范围，校准数据集就是一组**代表性的样本图片**（通常 100~500 张），用来统计每一层的激活值范围。校准数据集的质量直接影响量化后的模型精度。

---

## 四、 虚拟机与 Linux 环境配置

### 4.1 虚拟机推荐配置

```text
虚拟机方案：
  软件：VMware Workstation（推荐）或 VirtualBox
  系统：Ubuntu 20.04 / 22.04 LTS
  内存：4GB 起步（推荐 8GB，训练大模型需要更多）
  磁盘：50GB+（模型文件和数据集可能很大）
  CPU：2 核以上（越多编译越快）
  GPU 直通：如有 NVIDIA 显卡，可开启 GPU 直通（Passthrough）
```

> [!warning] 虚拟机中使用 GPU 的限制
> VMware 和 VirtualBox 对 NVIDIA GPU 直通的支持有限。如果需要 GPU 训练，建议：
> - **方案 A**：在 Windows 主机上直接训练，只在虚拟机中做 Linux 部署相关工作
> - **方案 B**：使用 WSL2（Windows Subsystem for Linux），GPU 支持更好
> - **方案 C**：直接安装 Ubuntu 双系统

### 4.2 VSCode 远程开发

VSCode 的 Remote-SSH 插件让你可以在本地 Windows 上编辑代码，在远程 Linux 虚拟机或开发板上执行。

```
远程开发架构：

┌─────────────────┐         SSH          ┌─────────────────────┐
│  本地 Windows    │ ◄──────────────────► │  Linux 虚拟机/开发板  │
│                 │                      │                     │
│  VSCode 界面    │                      │  代码执行环境        │
│  （只负责编辑）  │                      │  Python / 编译器     │
└─────────────────┘                      └─────────────────────┘
```

**配置步骤：**

```text
1. 安装 VSCode 插件：Remote - SSH（微软官方）
2. 配置 SSH 连接：
   - Ctrl+Shift+P → "Remote-SSH: Open SSH Configuration File"
   - 添加主机信息：
     Host my-vm
       HostName 192.168.x.x
       User your_username
       IdentityFile ~/.ssh/id_rsa
3. 连接到远程主机，打开项目文件夹
4. 在远程终端中执行命令（编译、训练、推理等）
```

> [!tip] 优势
> - **本地编辑**：VSCode 在 Windows 上运行，UI 流畅
> - **远程执行**：代码和运行环境在 Linux 上，避免交叉编译等问题
> - **多设备管理**：一套 VSCode 可以同时连接虚拟机、开发板、云服务器

---

## 五、 OpenCV 视觉处理基础

OpenCV 是计算机视觉领域的标准库，YOLO 的输入输出经常需要通过 OpenCV 处理。

### 5.1 基础操作

```python
import cv2

# 读取图像
# cv2.imread 返回一个 NumPy 数组，形状为 (高度, 宽度, 3)
# 第三个维度 3 表示 BGR 三个通道（注意：OpenCV 用的是 BGR，不是 RGB）
img = cv2.imread('image.jpg')

# 显示图像
cv2.imshow('Image', img)
cv2.waitKey(0)           # 等待任意键按下
cv2.destroyAllWindows()  # 关闭所有 OpenCV 窗口

# 保存图像
cv2.imwrite('output.jpg', img)
```

### 5.2 与 YOLO 配合使用

```python
from ultralytics import YOLO
import cv2

# 加载训练好的模型
model = YOLO('best.pt')

# 打开摄像头（0 = 默认摄像头）
cap = cv2.VideoCapture(0)

while cap.isOpened():
    # 读取一帧
    ret, frame = cap.read()    # ret: 是否成功, frame: 图像数据
    if not ret:
        break

    # YOLO 检测
    results = model(frame)     # 返回检测结果列表

    # 可视化：在图像上绘制检测框和标签
    annotated = results[0].plot()

    # 显示
    cv2.imshow('YOLO Detection', annotated)

    # 按 'q' 退出
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

# 释放资源
cap.release()
cv2.destroyAllWindows()
```

> [!note] OpenCV 摄像头编号
> - `0`：默认摄像头（通常是笔记本内置摄像头）
> - `1`、`2`：外接 USB 摄像头
> - RTSP 流地址：`"rtsp://192.168.x.x:8554/stream"`
> - 视频文件：`"video.mp4"`

---

## 六、 常见问题排查

| 问题 | 可能原因 | 解决方案 |
|------|----------|----------|
| `CUDA out of memory` | GPU 显存不足 | 降低 `batch size`（如 `--batch 8`），或使用更小的模型（`yolov8n` 代替 `yolov8x`） |
| `No module named 'torch'` | 虚拟环境未激活 | `source yolo_env/bin/activate` 后再运行 |
| 检测不到 GPU | CUDA 版本不匹配 | 检查 `nvidia-smi` 显示的 CUDA 版本，安装对应版本的 PyTorch |
| 模型转换失败 | 校准数据格式不对 | 检查输入尺寸是否与训练时一致（默认 640×640） |
| 推理速度慢 | 未使用硬件加速 | 启用 GPU/NPU 加速；边缘设备使用量化后的 INT8 模型 |
| 摄像头无法打开 | 驱动/权限问题 | 检查 `/dev/video*` 权限：`sudo chmod 666 /dev/video0` |
| `pip install` 超时 | 网络问题 | 使用国内镜像源：`pip install xxx -i https://pypi.tuna.tsinghua.edu.cn/simple` |

---

## 七、 学生认证与资源

### GitHub 学生开发者包

```text
申请地址：https://education.github.com/pack

包含资源：
  → GitHub Pro（免费）
  → GitHub Copilot（AI 代码助手，免费）
  → 各类云服务额度（AWS、Azure、DigitalOcean 等）
  → 开发工具许可证（JetBrains 全家桶等）

申请条件：
  → .edu 邮箱或学生证明
  → 年龄 13 岁以上
```

### pip 镜像源配置

国内访问 PyPI 较慢，建议配置清华镜像源：

```bash
# 临时使用
$ pip install torch -i https://pypi.tuna.tsinghua.edu.cn/simple

# 永久配置（写入 pip 配置文件）
$ pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

### Git 代理配置

如果需要通过代理访问 GitHub：

```bash
$ git config --global http.proxy http://127.0.0.1:7890
$ git config --global https.proxy http://127.0.0.1:7890

# 取消代理
$ git config --global --unset http.proxy
$ git config --global --unset https.proxy
```

---

> [!tip] 推荐学习路径
> 1. 先在 PC 上用 YOLOv8 训练一个小模型（用官方 `coco128` 数据集）
> 2. 导出 ONNX 格式，理解模型转换流程
> 3. 在 PC 上用 OpenCV + 摄像头跑实时检测
> 4. 如果有边缘设备（RDK X5 / 树莓派），尝试部署量化模型
> 5. 逐步优化模型大小和推理速度

---

## 相关笔记

- [[Linux 终端常用快捷键与命令速查]] - Linux 终端操作速查
- [[IMX6ULL SD卡烧录踩坑笔记]] - IMX6ULL 裸机开发的 SD 卡烧录实战经验
- [[嵌入式学习资源大全]] - 嵌入式学习网站、GitHub 项目、书籍推荐汇总
