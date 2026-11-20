---
title: Llama2 本地大模型部署实操：基于 AutoDL 云算力与 Text Generation Web UI
description: 手把手教程：在 AutoDL 云容器上部署 Llama2-70B/13B/7B 模型，使用 Text Generation Web UI
  实现私有化大模型推理服务，含环境配置、模型下载、多模型管理、角色定制全流程。
category: agent-engineering
tags:
- Llama2
- 本地大模型
- 私有化部署
- AutoDL
- Text Generation Web UI
- GPTQ 量化
- 开源大模型
- AI 工程化
date: 2023-09-04
updated: '2026-11-21'
---

## 概述

Meta 发布 **Llama 2** 开源商用版本（7B、13B、70B 三种规格），标志着开源大模型生态进入可商用、可私有化部署的新阶段。本文基于 **AutoDL 云算力** 与 **Text Generation Web UI** 项目，演示从租用 GPU 实例到加载模型、切换聊天模式、自定义人设、多模型共存的完整落地路径。

> 核心价值：**数据不出内网、模型完全私有、支持 LoRA 微调、像玩 Stable Diffusion 一样把大模型跑在自己手里**。适合垂直行业定制、合规场景、离线推理等需求。

---

## 一、为什么现在值得自己部署

| 维度 | 说明 |
|------|------|
| **开源商用** | Meta 携手微软发布 Llama 2，官方许可商用，Azure 上架背书 |
| **生态繁荣** | Vicuna、LongChat、Alpaca 等热门模型均基于 LLaMA 微调，社区活跃 |
| **数据主权** | 模型文件落本地/私有云，敏感数据不出内网，满足合规与隐私要求 |
| **成本可控** | 按小时租用云 GPU（A40 约 2.8 元/时），无长期绑定，适合探索期 |
| **迭代极快** | 从一代到二代仅数月，量化版本（GPTQ/AWQ）持续涌现，推理门槛快速降低 |

> 横向对比：Llama 2 与 GPT-4 仍有代际差距，但**开源可控、可微调、可私有**三大特性构成差异化护城河。

---

## 二、硬件选型与成本估算

| 模型规格 | 模型大小 | 推荐显存 | 推荐实例 | 小时单价 | 备注 |
|----------|----------|----------|----------|----------|------|
| **7B** | ~7 GB | ≥12 GB | RTX A5000 (24G) | ~1.2 元 | 入门首选，体验流畅 |
| **13B** | ~13 GB | ≥24 GB | RTX A5000 / A40 | ~2.8 元 | 平衡性能与成本 |
| **70B** | ~35 GB | ≥40 GB | **A40 (48G)** | **~2.8 元** | 本文实测主力，推理流畅 |

> **实测环境**：A40 48G 显存，加载 TheBloke 转换的 `Llama-2-70B-GPTQ`，单轮推理延迟 <2 s，满足交互式对话需求。

---

## 三、AutoDL 云容器实例创建

1. **进入算力市场** → 筛选 **A40 (48G)** 或更高显存实例
2. **镜像选择**：**PyTorch 基础版**（避免最新版兼容性问题）
3. **创建实例** → 等待 ~1 分钟容器启动
4. **打开 JupyterLab** → 点击 **Terminal** 进入终端操作界面

> 同类云厂商（如青椒云、[[ai-face-swap-integrated-tutorial#云端部署|AutoDL 部署 SD+Roop]]）流程大同小异，核心在于**显存够、镜像稳、终端通**。

---

## 四、Text Generation Web UI 部署全流程

### 克隆项目与环境准备

```bash
# 1. 克隆官方仓库
git clone https://github.com/AYLIEN/text-generation-webui
cd text-generation-webui

# 2. 安装 Miniconda（Linux/WSL 一键）
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh -b -p $HOME/miniconda
eval "$($HOME/miniconda/bin/conda shell.bash hook)"
conda init

# 3. 新建独立环境
conda create -n llama2 python=3.10 -y
conda activate llama2

# 4. 安装依赖（按官方 requirements.txt）
pip install -r requirements.txt
# 若报错可单独装核心包：torch、transformers、accelerate、auto-gptq、gradio 等
```

> 环境隔离最佳实践：同一台机器跑多项目时，用 **conda 环境 + 端口隔离** 避免依赖冲突，参考 [[stable-diffusion-architecture-overview#环境隔离]] 与 [[ai-face-swap-integrated-tutorial#AutoDL 部署]]。

### 模型获取：直用 TheBloke GPTQ 量化版

| 模型 | Hugging Face 地址 | 适用场景 |
|------|-------------------|----------|
| Llama-2-70B-chat-GPTQ | `TheBloke/Llama-2-70B-chat-GPTQ` | 对话微调版，推荐 |
| Llama-2-70B-GPTQ | `TheBloke/Llama-2-70B-GPTQ` | 基础版，需自行构建提示词 |
| Llama-2-13B-chat-GPTQ | `TheBloke/Llama-2-13B-chat-GPTQ` | 中等显存首选 |
| Llama-2-7b-Chat-GPTQ | `TheBloke/Llama-2-7b-Chat-GPTQ` | 低显存/快速验证 |

> **为什么不用官方原版**：Meta 官方需申请审核，且格式为原生 `torch` 权重，**Text Generation Web UI 默认仅支持 Hugging Face `safetensors` + GPTQ/AWQ 量化格式**。TheBloke 已完成转换并上传，开箱即用。

#### 下载方式（推荐 Hugging Face Hub CLI）

```bash
# 安装下载工具
pip install huggingface_hub hf_transfer
export HF_HUB_ENABLE_HF_TRANSFER=1  # 加速下载

# 下载到项目 models 目录
huggingface-cli download TheBloke/Llama-2-70B-chat-GPTQ --local-dir ./models/TheBloke_Llama-2-70B-chat-GPTQ --local-dir-use-symlinks False
```

> 下载完成后，`models/` 目录结构示例：
> ```
> models/
> └── TheBloke_Llama-2-70B-chat-GPTQ/
>     ├── config.json
>     ├── tokenizer.json
>     ├── tokenizer.model
>     ├── model.safetensors.index.json
>     ├── model-00001-of-00003.safetensors
>     ├── model-00002-of-00003.safetensors
>     └── model-00003-of-00003.safetensors
> ```

---

## 五、启动 Web UI 与模型加载

### 启动命令（映射模型名 + 指定端口）

```bash
python server.py \
  --model TheBloke_Llama-2-70B-chat-GPTQ \
  --model_dir ./models \
  --port 6006 \
  --listen \
  --auto-devices
```

- `--model`：`models/` 下的文件夹名（自动识别）
- `--port 6006`：AutoDL 自定义服务默认端口，**需在实例面板「自定义服务」添加 6006 端口映射**
- `--listen`：监听 0.0.0.0，允许外部访问
- `--auto-devices`：自动分配多 GPU（单卡也可用）

### 浏览器访问与模型加载

1. 点击 AutoDL 实例面板的 **「自定义服务」6006 链接** 打开 Web UI
2. 顶部菜单 → **Model** 页 → 下拉框选择 `TheBloke_Llama-2-70B-chat-GPTQ` → **Load**
3. 出现 **"Successfully loaded model"** 即加载成功

> 首次加载 70B 需 ~30-60 秒读取权重进显存，后续推理无需重载。

---

## 六、核心功能实测与可复用技巧

### 切换聊天模式（Chat Mode）

默认 `default` 模式为补全式交互，体验一般。  
**Settings → Interface → Mode → 选 `chat` → Apply** → 刷新页面即可获得类 ChatGPT 的多轮对话界面。

### 自定义角色

**Character 页** 支持设定：
- **Name**：角色名称
- **Personality**：人设描述（如“资深法务，语气专业严谨”）
- **Scenario**：场景预设
- **First message**：开场白
- **Example conversations**：少样本示例

> 保存后在 **Chat 页** 顶部下拉框切换角色，实现**同一模型、多套人设**复用。类似 [[chatgpt-role-instruction-framework#双智能体架构|角色指令工程]] 的落地实践。

### 多模型共存与一键切换

将不同规格/风格模型放入 `models/` 目录，UI 自动扫描：

```
models/
├── TheBloke_Llama-2-70B-chat-GPTQ/
├── TheBloke_Llama-2-13B-chat-GPTQ/
└── TheBloke_vicuna-13B-GPTQ/
```

Model 页下拉框即可**秒级切换**，适合：
- **按任务分模型**：写代码用 CodeLlama、聊天用 Llama-2-chat、分类用 BERT
- **A/B 测试**：同提示词对比不同模型效果
- **成本控制**：简单任务跑 7B，复杂任务切 70B

> 与 [[stable-diffusion-colab-batch#多模型管理|SD 多模型切换]]、[[auto-novel-promotion-anime-video-playbook#多模型流水线]] 同理：**模型即插件、目录即仓库、UI 即调度器**。

---

## 七、常见坑点与避坑清单

| 现象 | 原因 | 解决方案 |
|------|------|----------|
| `CUDA out of memory` | 显存不足 / 量化参数过大 | 换小模型（7B/13B）、加 `--load-in-4bit`、减小 `--max-seq-len` |
| 模型加载卡住 / 报错 `safetensors` | 文件不全 / 版本不匹配 | 重新 `huggingface-cli download`、检查 `models/` 目录完整性 |
| Web UI 打不开 | 端口未映射 / 防火墙 | AutoDL 面板「自定义服务」添加 6006，确保实例网络通 |
| 推理极慢（>30 s/token） | 权重落在 CPU / 未启用 GPU | 确认 `--auto-devices`、查看 `nvidia-smi` 显存占用 |
| 终端断开进程死掉 | 无守护进程 | 用 `nohup python server.py ... &` 或 `tmux`/`screen` 后台运行 |

---

## 八、进阶扩展方向

| 方向 | 关键动作 | 参考页面 |
|------|----------|----------|
| **LoRA 微调** | 准备 JSONL 数据 → `peft` + `trl` 训练 → 合并导出 GPTQ | [[sd-lora-finetuning-playbook#Mac 云端炼丹|LoRA 训练流水线]]、[[open-source-llm-private-deployment-case#LIMA 微调]] |
| **RAG 知识库接入** | 向量化文档 → `langchain`/`llama-index` 检索 → 注入上下文 | [[chatgpt-plugin-personal-knowledge-base]]、[[ai-private-deployment-enterprise-case#报业公司知识库]] |
| **API 服务化** | 启动 `--api` 模式 → FastAPI 封装 → 认证/限流/日志 | [[industry-ai-workbench-productization#可配置扩展]]、[[custom-software-fde-delivery#非标需求]] |
| **多机分布式推理** | `accelerate` + `deepspeed` 多卡/多节点 | [[vertical-ecommerce-store-cluster-three-stage-playbook#概率思维]]（架构思维迁移） |
| **生产级部署** | Docker 镜像化 → K8s 编排 → GPU 资源池调度 | [[ai-private-deployment-enterprise-case#方法论框架]]、[[custom-software-fde-delivery#首版自用]] |

---

## 九、最小可行实操清单（Checklist）

- [ ] 确认模型规格与显存匹配（7B≥12G、13B≥24G、70B≥40G）
- [ ] AutoDL 租用实例、选 PyTorch 基础镜像、开 6006 端口
- [ ] Terminal 克隆 `text-generation-webui`、建 conda 环境、装依赖
- [ ] `huggingface-cli download` 拉取 TheBloke GPTQ 模型到 `models/`
- [ ] `python server.py --model <dir> --port 6006 --listen --auto-devices`
- [ ] 浏览器打开 UI → Model 页 Load 模型 → 切 Chat 模式 → 保存角色预设
- [ ] 记录启动命令、模型路径、端口映射，形成**可复制部署 SOP**

---

## 十、关联知识页速查

| 页面 | 关联点 |
|------|--------|
| [[open-source-llm-private-deployment-case]] | LLaMA/Vicuna 私有化部署企业级案例、LIMA 微调与 ShareGPT 清洗 |
| [[ai-private-deployment-enterprise-case]] | 决策机器人/智能客服落地、飞书实操指南、低成本复现方法论 |
| [[ai-face-swap-integrated-tutorial]] | AutoDL 部署 SD+Roop、青椒云一键跑 LoRA 同云算力复用经验 |
| [[stable-diffusion-architecture-overview]] | 本地推理架构拆解、ControlNet/LoRA 插件机制迁移理解 |
| [[sd-lora-finetuning-playbook]] | 单件服装 LoRA 训练实证、AutoDL/青椒云云端炼丹全链路 |
| [[chatgpt-role-instruction-framework]] | Router Assistant 双智能体调度、角色指令工程化落地 |
| [[custom-software-fde-delivery]] | FDE 交付纪律、首版自用、演示≠可交付、稳定性责任 |
| [[industry-ai-workbench-productization]] | 行业工作台产品化、可配置扩展、场景落地为王 |

---

## 结语

**Llama 2 + AutoDL + Text Generation Web UI** 三件套，把「私有大模型」的门槛降到了**几十元算力费 + 半小时配置**。  
接下来的关键不在「跑通」，而在：

1. **数据飞轮**：收集业务高质量对话 → 定期 LoRA 微调 → 模型越用越懂业务
2. **工程化**：API 封装、认证鉴权、日志审计、灰度发布、回滚机制
3. **成本治理**：按调用量路由 7B/13B/70B、冷启动缓存、量化再压缩（AWQ/EXL2）

> 「模型是底座，数据是资产，工程是护城河。」把这套流程跑通、文档化、脚本化，即拥有了**可复用、可交付、可放大**的私有大模型交付能力。

---

> **飞书完整教程**（含截图、参数表、常见报错对照表）：  
> https://j0oqwdylc47.feishu.cn/docx/G2uvdNJIloP8D8xIXBccKZDunYg

## 来源

- [20230912_27_derep](../sources/20230912_27_derep.md)
