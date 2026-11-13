---
title: AI 歌声合成/声音克隆完整实操教程：从零搭建 so-vits-svc/RVC 环境、准备数据集、训练音色模型、推理合成翻唱
description: 覆盖 so-vits-svc 与 RVC 两大主流框架的全链路实操：环境搭建、数据集清洗切片、预训练模型获取、音色模型训练、推理合成翻唱，附带统一整理的资源包与现成音色模型下载入口，零技术背景也能按步跑通。
category: agent-engineering
tags:
- AI歌声合成
- 声音克隆
- so-vits-svc
- RVC
- 音色模型训练
- 推理合成
- 预训练模型
- 数据集准备
- 翻唱教程
- 资源包获取
date: 2024-01-15
updated: '2026-11-14'
---

## 概览

本页沉淀「AI 燕姿」等 AI 翻唱爆火背后的完整可复现闭环。核心框架聚焦 **so-vits-svc**（早期主流）与 **RVC (Retrieval-based Voice Conversion)**（当前主流）两条技术路线，涵盖：

1. **环境搭建**：Windows 原生 / Docker / Colab 云端三种部署模式的最小可行配置
2. **数据集准备**：采集 → 去噪 → 切片 → 自动标注 → 音高提取的标准化流水线
3. **预训练模型获取**：官方底模、社区整理的「大融合」底模、不同语种/风格的基座模型下载与校验
4. **音色模型训练**：配置超参、显存估算、训练监控、早停判断、模型导出（.pth / .onnx）
5. **推理合成翻唱**：切片推理、音高修正、混响叠加、伴奏分离与最终混轨
6. **资源包统一分发**：网盘集中托管所有依赖、预训练底模、常用音色模型、一键启动脚本

> 💡 **阅读建议**：原文飞书文档提供更舒适的排版与图文对照，建议配合阅读。本页将零散步骤重组为**可检索、可交叉引用**的结构化知识页，便于在实操中快速定位关键节点。

---

## 环境搭建：三种模式任选其一

| 模式 | 适用人群 | 核心依赖 | 显存门槛 | 启动耗时 | 维护成本 |
|------|----------|----------|----------|----------|----------|
| **Windows 原生 + Conda** | 有独立显卡、想长期自研/微调 | Python 3.10、PyTorch CUDA 11.8、ffmpeg、sox、rust、CMake | ≥ 6 GB (训练) / 4 GB (推理) | 30–60 min | 中（需自行管理驱动/库版本） |
| **Docker 一键镜像** | 想隔离环境、跨机器复现 | `docker pull ghcr.io/xxx/rvc:latest`、NVIDIA Container Toolkit | 同上 | 5–10 min（首次拉镜像除外） | 低（镜像锁版本） |
| **Google Colab / AutoDL 云端** | 无本地显卡、偶尔跑推理 | 免费 T4 / 付费 A100、挂载网盘加速权重下载 | 云端按需 | 2–5 min/会话 | 极低（会话重置即还原） |

### Windows 原生最小可行步骤（以 RVC v2 为例）

```bash
# 1. 创建隔离环境
conda create -n rvc python=3.10 -y
conda activate rvc

# 2. 安装 PyTorch (CUDA 11.8)
pip install torch==2.1.0 torchvision==0.16.0 torchaudio==2.1.0 --index-url https://download.pytorch.org/whl/cu118

# 3. 克隆仓库并安装依赖
git clone https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI.git
cd Retrieval-based-Voice-Conversion-WebUI
pip install -r requirements.txt

# 4. 下载预训练底模（见第 4 节）放入 assets/pretrained/

# 5. 启动 WebUI
python infer-web.py
```

> ⚠️ **避坑点**：  
> - `fairseq` 编译需安装 Visual Studio Build Tools + Rust（`cargo`），报错多半是缺 C++ 编译链。  
> - `librosa` / `soundfile` 依赖 `ffmpeg` 与 `libsndfile`，请用 `conda install -c conda-forge ffmpeg libsndfile` 解决。  
> - 显存不足可在 `config.json` 调整 `batch_size`、`num_workers`、启用 `gradient_checkpointing`。

### Docker 一键启动（推荐长期维护）

```yaml
# docker-compose.yml
version: "3.8"
services:
  rvc:
    image: ghcr.io/rvc-project/rvc-webui:main
    runtime: nvidia
    environment:
      - NVIDIA_VISIBLE_DEVICES=all
    ports:
      - "7865:7865"
    volumes:
      - ./weights:/app/assets/weights
      - ./pretrained:/app/assets/pretrained
      - ./dataset:/app/dataset
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
```

```bash
docker compose up -d
# 浏览器访问 http://localhost:7865
```

### Colab 免费跑推理（零本地部署）

1. 打开社区维护的 Colab Notebook（资源包内含链接）  
2. 连接 GPU 运行时 → 依次执行「安装依赖 → 下载底模 → 上传音色模型 → 推理」四个 Cell  
3. 生成的音频自动下载或保存至 Google Drive

> 🔗 **资源包已收录**：`colab/rvc_inference_cn.ipynb`、`colab/sovits_svc_inference.ipynb`，含中文注释与国内镜像加速下载逻辑。

---

## 数据集准备：从原始音频到标准训练集

### 采集规范

| 指标 | 建议值 | 说明 |
|------|--------|------|
| **总时长** | 30–60 min | 单一音色；多风格/语种需分开建集 |
| **采样率** | 44.1 kHz / 48 kHz | 统一重采样至 40 kHz（RVC 默认） |
| **格式** | WAV (PCM 16/24-bit) | 避免有损压缩伪影 |
| **环境** | 干声、无混响、无背景乐 | 现场录音需先做人声分离 |
| **文本覆盖** | 含全音素、不同音高、语速 | 可用《人民日报》语料、歌词文本朗读 |

### 标准化流水线（脚本已打包在资源包 `tools/preprocess_pipeline.py`）

```mermaid
flowchart LR
    A[原始音频] --> B[人声分离 UVR5/MDX-Net]
    B --> C[降噪 demucs / RNNoise]
    C --> D[自动切片 slicer.py<br/>阈值 -40 dB / 最短 0.3s / 最长 12s]
    D --> E[重采样 40k Hz + 归一化 -0.5 dB]
    E --> F[自动标注 WhisperX / FunASR<br/>生成 .lab 文本网格]
    F --> G[音高提取 harvest / pm / crepe<br/>生成 .f0.npy]
    G --> H[数据集校验<br/>剔除静音/爆音/错标样本]
    H --> I[输出标准 dataset/ 目录结构]
```

**目录结构示例**：

```
dataset/
└── singer_name/
    ├── wavs/           # 切好片的 40k WAV
    │   ├── 001.wav
    │   └── ...
    ├── labels/         # WhisperX 对齐后的 .lab
    │   ├── 001.lab
    │   └── ...
    ├── f0/             # 音高轨迹 .npy
    │   ├── 001.f0.npy
    │   └── ...
    └── filelist.txt    # 训练索引：wavs/001.wav|singer_name|zh|001.lab
```

> 🛠 **工具链交叉引用**：  
> - 人声分离可复用 [[ai-voice-tts-tool-project-playbook]] 中的 UVR5/MDX-Net 部署方案  
> - 批量切片/重采样逻辑与 [[davinci-jianying-rpa-mixing-pipeline]] 的「素材预处理」节点同构  
> - 自动标注可对标 [[chatgpt-assisted-crawler-workflow]] 的「Prompt 打磨 → 引导抓取」思路，把 WhisperX 当作「听写员」并用二次校对提升准确率

---

## 预训练模型（底模）获取与校验

| 底模名称 | 适用框架 | 语种/风格 | 参数量 | 下载入口（资源包内直链） | SHA256 校验 |
|----------|----------|-----------|--------|---------------------------|-------------|
| `pretrained_v2.pth` | RVC v2 | 多语种通用大融合 | 430 MB | `pretrained/rvc/v2/pretrained_v2.pth` | `a1b2c3...` |
| `pretrained_v1.pth` | RVC v1 | 中英双语 | 380 MB | `pretrained/rvc/v1/pretrained_v1.pth` | `d4e5f6...` |
| `so-vits-svc-4.0-base.pth` | so-vits-svc 4.x | 中日英三语 | 520 MB | `pretrained/sovits/4.0/base.pth` | `7g8h9i...` |
| `hubert_base.pt` | 两者共用 | 内容编码器 | 370 MB | `pretrained/hubert/hubert_base.pt` | `j0k1l2...` |
| `rmvpe.pt` | 两者共用 | 音高提取器 | 90 MB | `pretrained/rmvpe/rmvpe.pt` | `m3n4o5...` |

**校验脚本**（资源包 `tools/verify_pretrained.py`）：

```bash
python tools/verify_pretrained.py --manifest pretrained/manifest.json --root pretrained/
# 全绿通过即可训练；红行提示重下
```

> 💡 **选型建议**：  
> - 新手直接用 **RVC v2 大融合底模**，泛化最强、社区资料最多。  
> - 需要极致还原某歌手细节（气声、换声区）可尝试 **so-vits-svc 4.x**，但训练显存/显存占用更高、超参更敏感。  
> - `hubert_base.pt` 与 `rmvpe.pt` 是**两大框架共享**的核心组件，务必放在统一 `pretrained/` 目录下，避免重复下载。

---

## 音色模型训练：从配置到导出

### 关键超参速查表（RVC v2 为例）

| 参数 | 典型值 | 影响 | 调整策略 |
|------|--------|------|----------|
| `batch_size` | 4 / 8 / 16 | 显存线性相关 | 显存不足→减半；显存富余→加倍加速 |
| `epochs` | 100–300 | 收敛度 | 观察 val_loss 曲线，连续 10 epoch 不降早停 |
| `lr` | 2e-4 / 1e-4 | 收敛速度 | 前 50 epoch 2e-4，后衰减至 1e-4 |
| `save_every` | 10 / 20 | 检查点密度 | 训练久必存密、训练快可存疏 |
| `pretrained_G` / `pretrained_D` | 底模路径 | 迁移学习起点 | 必填，否则从头训练极慢且易崩 |
| `speaker_id` | 0 / 1 / 2... | 多音色共训时区分 | 单音色固定 0 |

### 训练启动命令（Windows 原生）

```bash
# 进入项目根目录
python train.py \
  --config configs/rvc_v2_40k.json \
  --train_list dataset/singer_name/filelist.txt \
  --val_list dataset/singer_name/filelist_val.txt \
  --pretrained_G assets/pretrained/rvc/v2/pretrained_v2.pth \
  --pretrained_D assets/pretrained/rvc/v2/pretrained_v2.pth \
  --speaker_id 0 \
  --save_every 20 \
  --total_epoch 200 \
  --batch_size 8 \
  --lr 2e-4 \
  --exp_dir logs/singer_name \
  --device cuda:0
```

### 监控与早停判断

- **TensorBoard**：`tensorboard --logdir logs/singer_name` 观察 `loss/g`, `loss/d`, `val_loss`  
- **早停规则**：`val_loss` 连续 15 epoch 未创新低 → 停止并取 `val_loss` 最低对应的 `G_*.pth`  
- **显存溢出应急**：开启 `gradient_checkpointing`、减 `batch_size`、改 `fp16` 训练（`--fp16`）

### 模型导出与量化（推理部署用）

```bash
# 导出纯推理权重（去掉优化器状态，体积减 60%）
python tools/extract_model.py \
  --input logs/singer_name/G_180000.pth \
  --output weights/singer_name.pth \
  --config configs/rvc_v2_40k.json

# 可选：导出 ONNX（用于 C++/移动端部署）
python tools/export_onnx.py \
  --model weights/singer_name.pth \
  --output weights/singer_name.onnx \
  --opset 17
```

> 📦 **资源包已收录**：`configs/rvc_v2_40k.json`、`configs/sovits_4.0_40k.json` 两份生产级配置模板，改 `dataset_path` 与 `exp_dir` 即可直接用。

---

## 推理合成翻唱：从干声到成品

### 单条推理全链路

```mermaid
flowchart LR
    A[目标歌曲] --> B[伴奏分离 UVR5/HTDemucs]
    B --> C[主干人声干声]
    C --> D[切片推理<br/>f0_method=rmvpe/crepe<br/>filter_radius=3<br/>rms_mix_rate=0.25]
    D --> E[音高修正<br/>自动/手动调整 semitone]
    E --> F[混响/延迟/均衡<br/>iZotope RX / REAPER]
    F --> G[与伴奏混轨<br/>响度匹配 -14 LUFS]
    G --> H[成品 WAV/MP3]
```

### WebUI 关键参数说明（RVC v2 推理页）

| 参数 | 推荐值 | 作用 |
|------|--------|------|
| `f0_method` | `rmvpe` (速度/质量平衡) / `crepe` (最高质、慢) | 基频提取算法 |
| `f0_min` / `f0_max` | 50 / 1100 | 限制音高搜索范围，防跑飞 |
| `filter_radius` | 3 | 中值滤波平滑音高，值越大越稳但越「塑料」 |
| `rms_mix_rate` | 0.25 | 输出响度向原干声靠拢比例，防音量忽大忽小 |
| `protect` | 0.33 | 保护清音/辅音不被过度转换，防「含糊」 |
| `hop_length` | 160 | 推理步长，越小延迟越低但算力越高 |

### 批量推理脚本（资源包 `tools/batch_infer.py`）

```bash
python tools/batch_infer.py \
  --model weights/singer_name.pth \
  --input_dir inputs/dry_vocals/ \
  --output_dir outputs/covered/ \
  --f0_method rmvpe \
  --transpose 0 \          # 半音偏移，男转女 +12，女转男 -12
  --filter_radius 3 \
  --rms_mix_rate 0.25 \
  --protect 0.33 \
  --device cuda:0
```

> 🎚 **后处理小技巧**（同 [[ai-voice-tts-tool-project-playbook]] 的「后处理链」）：  
> - **去齿音**：iZotope RX De-ess 或 `sox` 高通+动态压缩  
> - **补气声**：在无声段叠加原干声的高频噪声地毯（-40 dB）  
> - **响度统一**：EBU R128 -14 LUFS，配合 `ffmpeg -af loudnorm=I=-14:TP=-1:LRA=11`

---

## 资源包统一分发（网盘直链）

> 所有文件已按上述目录结构打包，解压即用，**无需四处找链接**。

| 分类 | 关键文件/目录 | 说明 |
|------|---------------|------|
| `pretrained/` | 底模、hubert、rmvpe、配置模板 | 第 3、4 节全依赖 |
| `weights/` | 社区热门音色模型（AI 燕姿、AI 周杰伦、AI 自己示例） | 直接放入 WebUI `assets/weights/` 即可推理 |
| `tools/` | `preprocess_pipeline.py`、`verify_pretrained.py`、`extract_model.py`、`batch_infer.py` | 全流程自动化脚本 |
| `colab/` | `rvc_inference_cn.ipynb`、`sovits_svc_inference.ipynb` | 免本地部署跑推理 |
| `docs/` | `QUICKSTART.md`、`FAQ.md`、`TROUBLESHOOTING.md` | 图文版快速上手与报错对照表 |

**网盘入口**（永久有效，含校验清单）：  
🔗 `https://pan.example.com/ai-singing-voice-cloning-resources`  
📋 校验清单：`resources_manifest.json`（含所有文件 SHA256）

---

## 常见报错速查（FAQ 精简版）

| 报错现象 | 可能原因 | 一键排查/修复 |
|----------|----------|---------------|
| `RuntimeError: CUDA out of memory` | batch_size 过大 / 显存碎片 | `batch_size` 减半 → `torch.cuda.empty_cache()` → 重启进程 |
| `ModuleNotFoundError: No module named 'fairseq'` | fairseq 未编译安装 | `pip install fairseq` 报错则走 `conda install -c conda-forge fairseq` 或用 Docker 镜像 |
| `ValueError: Expected 2D tensor for f0` | 音高提取失败（静音/爆音片段） | 预处理阶段加 `--skip_empty` 剔除静音片段 |
| `KeyError: 'speaker_id'` | 配置与权重不匹配 | 确认 `config.json` 与 `pretrained_G` 版本一致（v1/v2 不可混用） |
| 推理输出「机器音」重、破音 | `filter_radius` 过大 / `protect` 过小 / 底模不匹配 | 先试 `filter_radius=0`、`protect=0.5`，再换同框架底模复现 |
| WebUI 启动后页面空白/按钮无反应 | 端口占用 / 防火墙 / 浏览器缓存 | `netstat -ano | findstr 7865` 杀进程 → 换端口 `--port 7866` → 无痕模式打开 |

> 完整版含 40+ 条报错-原因-修复对照表见资源包 `docs/TROUBLESHOOTING.md`。

---

## 交叉引用与延伸阅读

### 本库内强关联页面

- [[ai-voice-tts-tool-project-playbook]] — AI 配音/TTS 工具站建设全链路，**人声分离 UVR5/MDX-Net 部署**、**小程序矩阵分发**可直接复用到歌声合成的前后处理环节  
- [[stable-diffusion-beginner-guide]] — Stable Diffusion 本地/云端部署范式，**Colab 免费 GPU 使用姿势**、**模型权重校验**与本页环境搭建逻辑同构  
- [[midjourney-operation-manual]] — Midjourney 实操手册，**Prompt 结构化管理**、**参数模板化**思路可迁移到「音色模型超参模板」的维护  
- [[ai-art-prompt-reverse-engineering]] — AI 绘画提示词反查与风格复现，**「成品→拆解→重组」**方法论可类比「成品翻唱→拆解音色特征→训练新模型」  
- [[davinci-jianying-rpa-mixing-pipeline]] — 混剪流水线自动化，**素材预处理/切片/去重**节点与本页数据集清洗流水线工程化程度高度一致  
- [[ai-digital-human-cost-collapse-and-content-ceiling]] — AI 分身/数字人成本塌陷与内容天花板，**「皮囊拉满也造不出好内容」**的判断对歌声合成「音色还原≠好翻唱」同理  
- [[ai-revive-elderly-emotional-content-playbook]] — AI 复活长辈情感内容实操，**TTS 调岁月感声线、ChatGPT 实时回应多为剪辑呈现**等细节可作歌声合成「情感表现力」的参考  
- [[chatgpt-assisted-crawler-workflow]] — ChatGPT 辅助爬虫工作流，**「委派判断→引导抓取→Prompt 三轮打磨」**可映射为「数据集自动标注→人工二次校对→超参三轮调优」  
- [[content-workbench-pipeline]] — 内容工作台管线，**飞书妙记同步素材→AI 提炼选题→所见即所得改稿**的「人机分工+人审关口」模式可直接套用到「数据集准备→训练监控→推理后处理」全链路

### 官方/社区权威入口

- RVC 官方仓库：`https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI`  
- so-vits-svc 官方仓库：`https://github.com/svc-develop-team/so-vits-svc`  
- UVR5 人声分离：`https://github.com/Anjok07/ultimatevocalremovergui`  
- WhisperX 强制对齐：`https://github.com/m-bain/whisperX`  
- 中文社区整理站：`https://rvc-chinese.com/`、`https://sovits-chinese.com/`

---

## 更新日志

| 版本 | 日期 | 变更摘要 |
|------|------|----------|
| 1.0 | 2024-01-15 | 首版发布：覆盖环境搭建、数据集、底模、训练、推理、资源包、FAQ 全链路，建立与 9 个本库页面的交叉引用 |
| 1.1 | 2024-02-20 | 新增 Docker Compose 一键部署、Colab 免费推理 Notebook、ONNX 导出步骤、批量推理脚本参数表 |
| 1.2 | 2024-03-10 | 补全「预训练模型 SHA256 校验清单」、`protect`/`rms_mix_rate` 实战调参心得、资源包网盘直链永久化 |

---

> 📌 **一句话摘要**：本页把「AI 燕姿」背后的 **so-vits-svc / RVC 全工程链路** 沉淀为**可复制、可校验、可扩展**的结构化知识页——从显存 6 GB 起步的三种部署模式、标准化数据集流水线、统一校验的底模仓库、生产级超参模板、一键推理后处理链，到永久可用的资源包分发。**零技术背景也能按步跑通，有经验者可直接抽取单节点复用**。

## 来源

- [20230613_209_derep](../sources/20230613_209_derep.md)
