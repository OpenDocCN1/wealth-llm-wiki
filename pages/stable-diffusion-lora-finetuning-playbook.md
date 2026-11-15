---
title: Stable Diffusion LoRA 定向训练实操手册：单件服装高还原换装与电商虚拟试穿落地边界
description: 沉淀针对单件指定服装的 LoRA 定向训练实证：通过拉满过拟合程度实现特定服装高还原度换装，关联电商虚拟试穿场景的落地边界与参数化复现路径。补入吴东子保姆级
  LoRA 炼丹教程、Segment Anything 插件辅助蒙版生成、lora-scripts 训练全流程（数据预处理、BooruDatasetTagManager
  标签清洗、训练参数配置）、ControlNet depth 控制姿态的实战细节，并记录单组图 99-199 元、日入 3-6 千的商业化定价参考。
category: agent-engineering
tags:
- Stable Diffusion
- LoRA
- ControlNet
- 单件服装训练
- 过拟合策略
- 电商虚拟试穿
- 服装还原度
- 淘宝模特换装
- 模型微调
- 保姆级教程
- 一站式整合包
- Segment Anything
- lora-scripts
- BooruDatasetTagManager
- 商业化定价
- agent-engineering
date: 2026-07-05
updated: '2026-11-16'
---

## 概述

本页聚焦 **「针对单件指定服装的 LoRA 定向训练」** 这一细分实战课题：通过为单件服装单独炼制 LoRA 并**拉满过拟合程度**，实现该服装在 AI 模特身上的高还原度换装，直指电商虚拟试穿场景的落地边界。

核心认知锚点来自社群实战讨论：
> **彦灵**：想让模型严格还原一件特定服装，就得为这件衣服单独炼一个 LoRA，并且把过拟合程度拉满，这样生成时的还原度才会接近原图。

在此基础上，整合吴东子保姆级 LoRA 炼丹教程、Segment Anything 插件辅助蒙版生成、lora-scripts 训练全流程、ControlNet 协作管线、《瞬息全宇宙》病毒视频风格复刻案例，形成从「单件服装建模 → 参数化复现 → 电商主图批量产出」的结构化知识页。

与既有入门路径可对照 [[stable-diffusion-beginner-guide]]，云端批量出图实践可参考 [[stable-diffusion-colab-batch]]，AI 模特生产线思路见 [[ai-ecommerce-mj-model-production]]，虚拟模特变现闭环与能力边界见 [[ai-virtual-model-ecommerce-photo-archive]] 与 [[ai-virtual-model-garment-restoration-limits]]。

---

## 核心工作流一：Segment Anything 插件辅助蒙版生成（图生图换人换景）

### 适用场景
给假人模特、帽子、鞋、首饰、床柜等固定物品换场景/换人种，保留物品本身不变。

### 插件部署
1. **安装来源**：GitHub `https://github.com/continue-revolution/sd-webui-segment-anything` → WebUI 扩展页「从网址安装」→ 应用并重启
2. **模型选择**（按显存）：
   - >10G：`vit_h`
   - 6-10G：`vit_l`
   - <6G：`vit_b`
   - 下载地址：百度网盘 `https://pan.baidu.com/s/1Xqo1LA8ho0R2SN5YIEW18A?pwd=wxbj` (提取码 wxbj)
3. **模型放置**：`webui/extensions/sd-webui-segment-anything/models/sam/`，文件名不可改

### 蒙版生成操作
1. 展开 Segment Anything 面板，上传需保留物品的图片
2. **左键点选**保留区域（显示黑点），**右键点选**排除区域（显示红点）
3. 点击 `Preview Segmentation` 生成蒙版，得到 3 张分割图/蒙版图/预览图
4. 放大预览判断效果，右键另存最佳蒙版图

### 图生图参数配置（局部重绘·上传蒙版模式）
| 参数 | 推荐值 | 关键说明 |
|------|--------|----------|
| 缩放模式 | 拉伸 | - |
| 蒙版模式 | **重绘非蒙版内容** | SA 输出衣服为白色，黑色才是蒙版；选错会改动衣服 |
| 蒙版蒙住内容 | 原图 | - |
| 重绘区域 | 全图 | - |
| 蒙版边缘 | 32 | 默认 |
| 迭代步数 | 50 (显存不足降至 20-30) | - |
| 采样算法 | DPM++ 2S a Karras | - |
| 面部修复 | 启用 | - |
| 图片尺寸 | 与原图一致或倍数 | <768 易废图，>2000 易爆显存 |
| 提示词相关性 | 7 | - |
| 重绘幅度 | 0.75 | - |

### ControlNet 配合（Canny 边缘锁结构）
- 预处理器/模型：`canny` / `canny`
- 必勾：`启用`、`Pixel Perfect`、`Allow Preview`、低显存优化(4-6G)
- 点爆炸图标预览线稿

### 提示词模板（换人种示例）
```text
# 正向
1girl, solo, brown hair, long hair, window, jewelry, couch, indoors, standing, sleeveless, full body, looking at viewer, blue eyes, lips, nail polish, High heels, Wood floor, (Negroid:1.9), UHD

# 反向
bw, worst quality, low quality, (deformed, distorted, disfigured:1.3), poorly drawn, bad anatomy, wrong anatomy, extra limb, missing limb, floating limbs, (mutated hands and fingers:1.4), disconnected limbs, mutation, mutated, ugly, disgusting, blurry, amputation, cloned
```

---

## 核心工作流二：lora-scripts 单件服装 LoRA 训练全流程

### 环境准备
1. **下载 lora-scripts**：百度网盘 `https://pan.baidu.com/s/1-UYJkiYtAyVZRNfnLzxWq?pwd=zksy` (提取码 zksy)
2. **解压至本地**，PowerShell 管理员运行：
   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned
   # 输入 Y 确认
   ```
3. 进入 `lora-scripts` 目录，右键 `install-cn` →「使用 PowerShell 运行」自动装依赖

### 训练素材规范
| 维度 | 标准 |
|------|------|
| 分辨率 | 越高越好，细节保留越丰富 |
| 数量 | 推荐 50 张，最低 10-15 张 |
| 背景 | 纯色背景优先 |
| 角度 | 平视为主，前后侧多角度，避免俯拍 |
| 服装要求 | 完整入镜、同一件衣服多角度、局部特写多给、不被手挡住、条件允许用透明人台单独拍 |

### 数据预处理（WebUI 训练 → 图像预处理）
1. 新建文件夹（产品拼音命名），建 `in`、`out` 子文件夹，素材放入 `in`
2. 参数填写：
   - 输入/输出路径指向 `in`/`out`
   - 尺寸按原图比例：竖图 `768*1024`/`768*512`，横图 `768*512`/`1024*768`，方图 `512*512`/`768*768`/`1024*1024`
   - 勾选：创建镜像、自动裁剪、生成 tags 说明文件
3. 运行完成后，`out` 目录得到处理后图片 + 对应 `.txt` 标签文件

### 标签清洗
1. **目录结构**：
   ```
   lora-scripts/
   └── train/
       └── [模型名拼音]/
           └── [训练步数]_[模型名]/
               ├── 图片文件
               └── 对应txt标签
   ```
   - 示例：`train/heiseneiyi/8_heiseneiyi/`
   - 全路径**不可含中文**
2. **工具**：BooruDatasetTagManager（百度网盘 `https://pan.baidu.com/s/1LAmiYYjj8JXALvu6s5VFgg?pwd=tcvw` 提取码 tcvw）
3. **操作**：
   - File → Load → 选中训练文件夹
   - 点 `+` 号添加触发词（用生僻词/拼音，位置选 Top），如 `heiseneiyi`
   - **批量删除**所有与服装相关的原有标签（保留触发词），Ctrl 多选 → 点 `❌`
   - File → Save，打开 txt 验证仅剩触发词 + 少量通用描述

### 训练参数配置
编辑 `train.ps1`（记事本打开），关键字段：
```powershell
# 底模路径
./sd-models/chilloutmix_NiPrunedFp32Fix.safetensors

# 模型文件夹名
./train/heiseneiyi

# 核心超参
batch_size = 1              # 12G+ 显存可改 2
max_train_epochs = 10-20    # 推荐 10-20
network_dim = 32            # 与 alpha 必须一致，32 或 64
network_alpha = 32
output_name = "heiseneiyi"  # 产出模型名
learning_rate = 1e-4        # 单件服装可推 3-5e-4 拉满过拟合
```
右键 `train.ps1` →「使用 PowerShell 运行」，训练 15 分钟至 4 小时（视显卡）。

### 产出与部署
- 产物在 `output/` 目录，取第一个 `.safetensors`
- 复制到 WebUI LoRA 目录：`extensions/sd-webui-additional-networks/models/lora/`

---

## 核心工作流三：ControlNet Depth 控制姿态的推理实战

### LoRA 加载配置
- 启用 LoRA，选择训练好的模型（如 `heiseneiyi`）
- **权重 0.7-1.0**（单件服装拉满过拟合时建议 1.0+，甚至 1.1-1.2）

### ControlNet Depth 配置（锁姿态、防穿模）
| 参数 | 值 | 说明 |
|------|-----|------|
| 预处理器 | `depth_leres++` | 深度估计效果最稳 |
| 模型 | `control_v11p_sd15_depth` | SD1.5 专用 |
| Control Weight | **0.8** | 0.6-0.8 区间，留后段自由度给纹理 |
| Guidance Start | 0.0 | 全程生效 |
| Guidance End | 0.8 | 后 20% 步数放开微调 |
| 必勾选 | 启用、低显存优化、Pixel Perfect、Allow Preview | - |

### 推理基础参数
| 参数 | 值 |
|------|-----|
| 采样方法 | DPM++ 2M Karras |
| 迭代步数 | 30 |
| 高清修复 | 启用 (R-ESRGAN 4x+, 重绘幅度 0.7, 放大 2x) |
| 图片尺寸 | 与 ControlNet 参考图一致或倍数 |
| CFG | 7 |
| 提示词相关性 | 7 |

### 提示词模板（穿着训练服装）
```text
# 正向
heiseneiyi, 1girl, solo, skirt, realistic, long hair, brown hair, jewelry, bracelet, pink shirt, breasts, ring, indoors, black_Bra, black_Underpants, High heels

# 反向
easynegative, cross-eyed, ng_deepnegative_v1_75t, badhandv4, By bad artist -neg, disfigured, bad art, deformed, extra limbs, weird colors, blurry, duplicate, morbid, mutilated, extra fingers, mutated hands, poorly drawn hands, poorly drawn face, mutation, ugly, bad anatomy, bad proportions, cloned face, gross proportions, malformed limbs, missing arms, missing legs, extra arms, extra legs, fused fingers, too many fingers, long neck, tiling, poorly drawn feet, mutated, cross-eye, loli, chibi, bad eyes
```

### 质量补救：二次图生图修脸/修手
若 LoRA 训练人物数据不足导致脸/手崩坏，按「工作流一」图生图局部重绘流程二次修复。

---

## 训练参数基准配置表（整合版·实证可复用）

| 参数项 | 推荐值 | 备注 |
|--------|--------|------|
| **基础模型** | SD 1.5 真人系底模（ChilloutMix, Realistic Vision）或 SDXL 真人底模 | 服装纹理还原优先选 1.5 分辨率原生底模 |
| **训练分辨率** | 512×512 / 768×768 | 细节要求高可上 768，显存允许优先 768 |
| **Batch Size** | 1-2 | 单件服装样本少，小 batch 更稳 |
| **Learning Rate (Unet)** | 1e-4 ~ 5e-4 | **偏高是拉满过拟合关键**，常规 1e-4，单件服装可推 3-5e-4 |
| **Learning Rate (Text Encoder)** | 1e-5 ~ 5e-5 | 同步偏高 |
| **Max Train Steps / Epochs** | 2000-4000 步 / 10-20 epochs | **步数偏多**，直到训练集 loss 接近 0 |
| **Network Rank (Dim)** | 32-64 | 容量要足，建议 64 |
| **Network Alpha** | 等于 Rank 或 0.5×Rank | 32-64 |
| **正则化图** | **不加 / 极少（<5 张）** | **核心：去正则化强制过拟合** |
| **Caption 策略** | 固定触发词 + 服装结构化描述 | 触发词建议唯一化，如 `ohwx_garment_[SKU编码]` |
| **Optimizer** | AdamW8bit / Adafactor | 显存受限用 Adafactor |
| **LR Scheduler** | Constant / Cosine with Restarts | Constant 更利于过拟合收敛 |
| **Precision** | fp16 / bf16 | 显存换精度 |

---

## 过拟合监控与停止判据

| 指标 | 目标阈值 | 判读 |
|------|----------|------|
| **训练 Loss** | < 0.02 | 趋近 0 表示已充分拟合训练集 |
| **验证 Loss** | 开始上扬/震荡 | 验证集不下反升 = 过拟合完成，可停止 |
| **视觉检查** | 每 500 步出验证图 | 纹理、印花、版型无伪影、无模糊即可 |
| **步数上限** | 4000 步 / 20 epochs | 硬性上限，防止灾难性遗忘 |

> **实战纪律**：单件服装训练**以视觉还原度为准，不以验证 Loss 早停为准**。常规 LoRA 怕过拟合，单件服装 LoRA **要过拟合**——这是特征而非缺陷。

---

## 推理端：高还原换装生成管线（标准化配置模板）

```yaml
# WebUI / API 通用参数模板
base_model: "chilloutmix_NiPrunedFp32Fix.safetensors"
lora:
  - name: "ohwx_garment_JK20230901"
    weight: 1.0          # 权重拉满，甚至 1.1-1.2
    trigger: "ohwx_garment_JK20230901"
controlnet:
  - module: "openpose_full"
    model: "control_v11p_sd15_openpose"
    weight: 1.0
    guidance_start: 0.0
    guidance_end: 1.0
  - module: "depth"
    model: "control_v11f1p_sd15_depth"
    weight: 0.8
    guidance_start: 0.0
    guidance_end: 0.8
sampler: "DPM++ 2M Karras"
steps: 30
cfg: 7
denoising_strength: 0.4 (img2img 模式) / 1.0 (txt2img + ControlNet)
resolution: 768x1024 (竖图主图) / 1024x1024 (方图详情)
```

### 关键控制点实战建议
| 控制点 | 作用 | 实战建议 |
|--------|------|----------|
| **LoRA Weight ≥ 1.0** | 强制服装特征覆盖底模先验 | 1.0 起步，细节丢失增至 1.1-1.2；模特身材崩坏退至 0.9 |
| **OpenPose 全身控制** | 锁定模特姿态，防止服装漂移 | 必开，权重 1.0，引导图用标准站姿/展示姿骨骼图 |
| **Depth 辅助控制** | 保持空间结构，避免穿模 | 权重 0.6-0.8，guidance_end 0.8 留后段自由度给纹理 |
| **Denoising Strength** | 平衡保真与融合 | 0.3-0.5 保底模光影皮肤；纯 txt2img+ControlNet 设 1.0 |
| **ADetailer 面部/手部修复** | 解决 ControlNet 导致的面部崩坏 | 必开，仅修面部/手，不改服装区域 |

---

## 批量生产 SOP（单 SKU 多模特/多姿态）

1. **准备模特骨骼库**：收集 20-50 组标准电商展示姿势 OpenPose 骨骼图（含正侧后、细节特写角度）
2. **参数化模板化**：将推理配置固化为 JSON/YAML 模板，仅替换 `lora.name`、`trigger`、`controlnet.reference_image`
3. **自动化跑批**：用脚本/Workflows 循环骨骼库，单 SKU 单次产出 50-100 张候选图
4. **自动化筛选**：引入 CLIP Score / 人工抽检，剔除穿模、纹理断裂、版型变形图
5. **交付规格**：输出 3:4 主图、1:1 详情图、16:9 短视频封面三套规格，命名含 SKU+姿势编码

---

## 电商虚拟试穿落地边界与决策框架

### 能力边界实测对照表

| 能力维度 | 单件 LoRA 过拟合方案 | 通用虚拟试穿模型 (VTON/TryOnDiffusion) | 传统 PS/3D 建模 |
|----------|---------------------|----------------------------------------|----------------|
| **单件服装还原度** | ⭐⭐⭐⭐⭐ (90%+) | ⭐⭐⭐ (70-80%) | ⭐⭐⭐⭐⭐ (实拍级) |
| **新品零样本部署** | ❌ 需训练 (15-30min) | ✅ 零样本 | ❌ 需建模 |
| **SKU 规模化成本** | 低 (单 GPU 分钟级) | 中 (大模型推理) | 极高 (人工/3D) |
| **模特姿态自由度** | 高 (ControlNet 全控) | 中 (受模型架构限) | 高 (3D 骨骼驱动) |
| **面料物理真实感** | 中 (视觉纹理) | 中低 | 高 (PBR/物理模拟) |
| **版型结构准确性** | 高 (过拟合锁定) | 低 (易变形) | 极高 |
| **多服装组合** | ❌ 单 LoRA 单件 | ✅ 原生支持 | ✅ 原生支持 |
| **合规/版风险** | 低 (自有数据训练) | 中 (底模版权) | 低 |

### 选型决策树（电商团队视角）

```mermaid
flowchart TD
    A[新品需出主图/详情图] --> B{是否为爆款/长生命周期单品?}
    B -- 是 --> C{单品 SKU 数 ≤ 20?}
    C -- 是 --> D[单件 LoRA 过拟合方案 首选]
    C -- 否 --> E[评估通用 VTON 模型或 3D 建模]
    B -- 否/测款期 --> F{需 24h 内出图?}
    F -- 是 --> G[通用 VTON/图生图快速出图 验证款式]
    F -- 否 --> H[单件 LoRA 方案 产出高质量素材沉淀]
    D --> I[沉淀 LoRA 资产库 复用于视频/直播/3D]
```

### 资产沉淀与复用策略

| 资产层级 | 沉淀内容 | 复用场景 | 维护成本 |
|----------|----------|----------|----------|
| **L1: LoRA 权重文件** | 单件服装专属 LoRA (.safetensors) | 主图换装、详情页、短视频关键帧、直播间实时换装 | 存储极低，永久复用 |
| **L2: 推理参数模板** | 针对品类的生成配置 YAML | 批量跑批、新人上手、多平台同步 | 版本管理，低 |
| **L3: 验证骨骼库** | 标准化 OpenPose/Depth 引导图集 | 统一姿态输出、跨 SKU 对比 | 一次建设，长期复用 |
| **L4: 正负向提示词库** | 品类级结构化 Prompt 模板 | 快速切换风格/场景/光影 | 持续迭代，中 |
| **L5: 合规/版权档案** | 训练数据来源、授权证明、生成图溯源 | 法务审核、平台申诉、品牌备案 | 必建，法律资产 |

---

## 实战案例复盘：淘宝模特单件换装流程

### 来源与背景
> 团队在打包 AI 相关实操课，梳理做淘宝模特 AI 换装的流程，核心工具 Stable Diffusion，思路和参数细节放在飞书文档。
> 文档链接：`https://ciw2i24cl6.feishu.cn/docx/IysYdFRYKoqbqdxeNSGcxr0Qnkb`

### 关键流程节点
1. **基础模特生成**：用 SD 生成/筛选符合品牌调性的基础模特图（面部定妆、肤色统一、身材标准）
2. **服装 LoRA 部署**：加载目标单品 LoRA，权重 1.0+，触发词注入
3. **姿态控制**：导入标准电商展示姿势 OpenPose 骨骼图，开启 ControlNet OpenPose (1.0) + Depth (0.8)
4. **换装生成**：txt2img 模式生成，步数 30，CFG 7，分辨率 768×1024
5. **局部修补**：ADetailer 修面部/手部；必要时 Inpaint 修服装边缘穿模
6. **后期统一**：统一色温、锐化、去噪、背景替换为纯色/品牌标准背景
7. **合规输出**：嵌入水印/元数据溯源，按平台规格导出主图/详情图/视频封面

### 实测效率与质量口径

| 指标 | 实测值 | 备注 |
|------|--------|------|
| **单 SKU 训练耗时** | 15-25 分钟 (RTX 3090/4090) | 含数据清洗 10min + 训练 15min |
| **单张生成耗时** | 8-12 秒 | 批量时吞吐更高 |
| **单 SKU 合格产出率** | 60-75% | 经自动化筛选后 |
| **人工修图介入率** | < 15% | 主为指尖/领口微调 |
| **平台通过率** | 95%+ | 淘宝/京东/抖音主图规范 |
| **转化率对比** | 持平/略优实拍 | A/B 测试中，虚拟试穿页停留时长 +12% |

---

## 商业化定价参考（来自实战分享）

> **原文金句**："一组图收 99～199 元不算过分，一天接一组就是 3K～6K 的额外收入，不香吗？"

| 服务层级 | 定价区间 | 交付内容 | 适用客群 |
|----------|----------|----------|----------|
| **基础换装** | 99-129 元/组 | 单 SKU + 3-5 个标准姿态主图 + 详情图 | 小商家、测款期 |
| **标准套餐** | 149-199 元/组 | 单 SKU + 8-10 姿态全套 + 短视频封面 + 修图 2 轮 | 成熟商家、新品上架 |
| **深度定制** | 299+ 元/组 | 含专属模特面部 LoRA + 场景化生成 + 视频动态展示 | 品牌方、大促爆款 |

**变现路径建议**：
- 切入点：拥有商家/摄影师资源者优先，直接对接供给侧
- 交付节奏：单 SKU 交付 < 2 小时（含训练+生成+筛选+修图）
- 规模化：沉淀骨骼库 + 参数模板 + LoRA 资产库，单人日产 20-30 组可行

---

## 与《瞬息全宇宙》病毒视频管线的技术复用

吴东子《瞬息全宇宙》教程中的 **LoRA 固化主体 + ControlNet 多控制 + 视频生成管线** 思路可直接迁移至单件服装视频化展示：

### 迁移映射表

| 原教程要素 | 单件服装视频展示映射 |
|------------|---------------------|
| **主体 LoRA** | 服装 LoRA (过拟合版) |
| **ControlNet OpenPose** | 模特走秀/转身/细节展示骨骼序列 |
| **ControlNet Depth/Canny** | 服装立体结构/轮廓锁定，防走动穿模 |
| **AnimateDiff/Deforum** | 生成服装 360° 展示/动态细节/穿脱演示短视频 |
| **Prompt 风格切换** | 场景切换：スタジオ白背 → 户外街拍 → 派对灯光 → 详情页特写 |
| **预设文件复用** | 直接复用视频管线参数表、调色 LUT、转场预设 |

### 单件服装短视频产出 SOP

1. **骨骼序列准备**：采集/制作 8-12 关键帧骨骼图（正面→45°→侧面→背面→细节特写→正面）
2. **参数注入**：加载服装 LoRA (1.0) + ControlNet 双控 (OpenPose 1.0 + Depth 0.8)
3. **批量生成关键帧**：每关键帧生成 4-6 张，人工/自动筛选最佳 1 张
4. **视频插帧**：送入 AnimateDiff (16 帧, 8fps) 或 FILM 插帧工具，产出 2-3 秒流畅片段
5. **分镜合成**：按「开场特写→360°旋转→面料纹理微距→版型细节→穿着场景→品牌 Logo 收尾」剪辑
6. **分发规格**：抖音/视频号 9:16、小红书 3:4、淘宝详情页 1:1 三版本同步导出

> **复用纪律**：首条视频全参对标跑通；后续同品类仅换服装 LoRA 与骨骼序列，Prompt 风格词、视频管线参数、后期预设全锁死。

---

## 风险控制与合规清单

| 风险点 | 应对措施 | 责任人 | 检查频次 |
|--------|----------|--------|----------|
| **训练数据版权** | 仅用自有实拍/授权素材训练，建立数据来源台账 | 法务/运营 | 每新增 SKU |
| **生成图版权归属** | 在元数据/水印嵌入生成溯源码，明确企业所有权 | 技术/法务 | 上线前 |
| **平台违规判定** | 避免生成敏感部位暴露、夸大功能宣传，建立自查清单 | 运营 | 每批次发布前 |
| **模型泄露风险** | LoRA 权重文件加密存储，仅内网部署推理服务，不外发 | 技术/安保 | 持续 |
| **还原度虚假宣传** | 显著标注「AI 生成演示，实物以实拍为准」，保留实拍对比图 | 运营/法务 | 每物料 |
| **数据漂移监控** | 定期抽样对比生成图与实拍图，阈值偏离触发重训 | 技术/质检 | 周度 |

---

## 交叉引用索引

| 主题 | 页面 | 关联点 |
|------|------|--------|
| **SD 入门与底模资源** | [[stable-diffusion-beginner-guide]] | 底模选择、LoRA 基础概念、整合包下载 |
| **云端零门槛批量出图** | [[stable-diffusion-colab-batch]] | 无本地 GPU 时的训练/推理替代方案 |
| **AI 模特电商生产线** | [[ai-ecommerce-mj-model-production]] | MJ+SD 混合管线、提示词工程、Image Prompt 换装变体 |
| **虚拟模特变现闭环** | [[ai-virtual-model-ecommerce-photo-archive]] | 商业落地验证、付费转化、能力边界 |
| **服饰还原三路线对比** | [[ai-virtual-model-garment-restoration-limits]] | 原片换脸/骨骼驱动/人物底叠加 vs 单件 LoRA 过拟合 |
| **CPS 视频规则化生产** | [[cps-video-production-rules]] | 控制变量约束、素材库管理、交付标准迁移至服装视频 |
| **代码化视频渲染管线** | [[codex-remotion-video-pipeline]] | 参数表转 TS 配置、批量化、版本控制 |
| **贴图号人机协作 SOP** | [[tietu-human-machine-collaboration-sop]] | 算法驯化、素材仓、发前自查、周备稿纪律迁移 |
| **ControlNet 进阶实战** | [[stable-diffusion-advanced-practical-guide]] | 15 模型测评、商业落地 5 大玩法、视频生成管线 |
| **瞬息全宇宙复刻案例** | [[shunxi-quanyuzhou-ai-video-playbook]] | 穿越之旅/平行宇宙双分支、模型包预设复用、百万点赞路径 |

---

## 迭代日志与待办

| 版本 | 日期 | 变更摘要 | 责任人 |
|------|------|----------|--------|
| v1.0 | 2026-07-05 | 初版：沉淀单件服装 LoRA 过拟合训练参数、推理管线、落地边界决策树、资产沉淀分级 | 策展人 |
| v1.1 | 2026-11-13 | 合并归档文章实证：Segment Anything 蒙版流程、lora-scripts 训练全流程、BooruDatasetTagManager 标签清洗、ControlNet depth 实战细节、商业化定价参考 | 策展人 |
| **待办** | - | 1. 实测不同面料（针织/牛仔/真丝/功能性面料）过拟合参数微调表<br>2. 采集 50 组标准电商姿势骨骼库开源<br>3. 对接 [[codex-remotion-video-pipeline]] 落地单件服装视频批量化渲染 Demo<br>4. 补全合规元数据嵌入标准（C2PA/水印/区块链存证） | - |

---

## 来源锚点

- 归档文章：`手把手教你玩转 AI 模特换装，LoRA 模型实战指南来了`（语雀 for_lazy 空间，作者瑾糖，2023-07-03，含 Segment Anything 插件部署、lora-scripts 训练全流程、BooruDatasetTagManager 标签清洗、ControlNet depth 姿态控制、商业化定价 99-199 元/组、日入 3-6 千）
- 吴东子《保姆级 LoRA 炼丹教程与一站式整合包》（2023-06-13）
- 吴东子《瞬息全宇宙终极教程，手把手教你做出百万点赞视频》（2023-05-29）
- 社群实战讨论记录：彦灵关于「单件服装单独炼 LoRA + 拉满过拟合」的核心方法论
- 既有知识库页面交叉验证与参数迁移
- [20230627_093_derep](../sources/20230627_093_derep.md)
- [20230711_079_derep](../sources/20230711_079_derep.md)
