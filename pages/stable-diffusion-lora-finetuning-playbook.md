---
title: Stable Diffusion LoRA 定向训练实操手册：单件服装/人脸高还原换装与电商虚拟试穿落地边界
description: 并入星九快速搭建个人人脸 LoRA 的实操路径、过拟合策略与人脸还原度参数化复现经验，补强单人像定向训练的工程化细节。覆盖模型管理、云端炼丹、素材标准、Tag
  打标、Segment Anything 蒙版、lora-scripts 训练全流程、ControlNet 姿态控制、推理管线、批量化 SOP、商业化边界与资产沉淀体系。
category: agent-engineering
tags:
- Stable Diffusion
- LoRA
- ControlNet
- 单件服装训练
- 人脸 LoRA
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
- Mac云端炼丹
- 青椒云
- AutoDL
- 人脸换装
- 模型管理
- 双路径复用
- 星九实战
- 人像可控生成
- agent-engineering
date: 2026-07-05
updated: '2026-11-23'
---

## 概述

本页聚焦 **「针对单件指定服装/人脸的 LoRA 定向训练」** 这一细分实战课题：通过为单件服装/人脸单独炼制 LoRA 并**拉满过拟合程度**，实现该服装/人脸在 AI 模特身上的高还原度换装/换脸，直指电商虚拟试穿、证件照制作、写真自由等场景的落地边界。

核心认知锚点来自社群实战讨论：
> **彦灵**：想让模型严格还原一件特定服装/人脸，就得为这件衣服/人脸单独炼一个 LoRA，并且把过拟合程度拉满，这样生成时的还原度才会接近原图。

**星九三个月人像赛道实战总结** 进一步强化了人脸维度的可控性方法论：
- 人脸高保真还原底层逻辑：单人像 LoRA + 过拟合 + ControlNet 多控制
- 真人转漫画高相似度路径：风格 LoRA + 人脸 LoRA 双注入 + 线稿控制
- 模板照片换脸操作细节：Roop/ReActor + 分辨率对齐 + 光影融合
- 个人 LoRA 极速训练与 SDXL 创意写真生产：云端炼丹 + 参数化复现

在此基础上，整合吴东子保姆级 LoRA 炼丹教程、Segment Anything 插件辅助蒙版生成、lora-scripts 训练全流程、ControlNet 协作管线、《瞬息全宇宙》病毒视频风格复刻案例，以及 **Mac 免本地环境云端炼丹全链路（AutoDL/青椒云现成镜像部署）**、**素材准备标准（20-30 张多角度照片）**、**Tag 打标模板与「核心特征不标注」原则**，形成从「单件服装/人脸建模 → 参数化复现 → 电商主图批量产出」的结构化知识页。

**本次更新新增**：模型管理实操技巧——中文文件夹分类、同名预览图缩略图、**LoRA 模型双路径统一复用技巧（通过 Additional Networks 设置指向原生 Lora 目录，避免重复占用磁盘空间）**、ControlNet 模型简化放置路径与 SDXL 模型下载指引。

与既有入门路径可对照 [[stable-diffusion-beginner-guide]]，云端批量出图实践可参考 [[stable-diffusion-colab-batch]]，AI 模特生产线思路见 [[ai-ecommerce-mj-model-production]]，虚拟模特变现闭环与能力边界见 [[ai-virtual-model-ecommerce-photo-archive]] 与 [[ai-virtual-model-garment-restoration-limits]]。

---

## 核心工作流零：模型管理实操技巧（新增）

### 一、模型目录中文分类与可视化管理

**1. 文件夹用中文命名**  
在 `models` 模型文件夹里，可按习惯建中文子文件夹（如「真人大模型」「动漫大模型」「LoRA-服装」「LoRA-人脸」）。查看和调用都会方便很多：
- 想看分类模型时，只需在界面里勾选「显示文件夹」，所有归类一目了然
- 切换大模型时，也可以凭这些中文文件夹的名字快速锁定目标

**2. 给模型配同名的预览图**  
如果准备一张与模型文件同名的图片（如 `chilloutmix.safetensors` 对应 `chilloutmix.png`），放进对应目录，界面中就会自动调用这张图作为缩略图。视觉化管理模型，找起来更直观。

### 二、LoRA 模型：双路径统一复用，避免重复占用磁盘空间

**问题背景**  
LoRA 模型通常有两个存放位置：
- 原生 LoRA 放在：`安装目录\models\Lora`
- 插件 LoRA（Additional Networks）放在：`安装目录\extensions\sd-webui-additional-networks\models\lora`

同一个模型往往要复制两份，硬盘空间被白白占用。

**解决方案**  
进入「设置」里的 **Additional Networks**，把路径改成原生 LoRA 路径（`安装目录\models\Lora`）。这样插件和原生就共用同一个模型库，磁盘空间立刻省下一大块。

> **操作路径**：Settings → Additional Networks → "Extra networks directory" 填入原生 LoRA 目录绝对路径 → Apply settings → Reload UI

### 三、ControlNet 模型：简化放置路径与 SDXL 模型下载指引

**技巧 1：不用放在深层目录**  
很多教程让用户把 ControlNet 模型放到 `安装目录\extensions\sd-webui-controlnet\models`，路径很长。其实只要放到 `安装目录\models\ControlNet` 目录中，ControlNet 就能自动识别。

**技巧 2：SDXL 模型用起来**  
现在 ControlNet 对 SDXL 支持已相当成熟。需将 Stable Diffusion WebUI 升级到 1.6，ControlNet 升级到 1.1.410，然后下载专为 SDXL 设计的 ControlNet 模型，放入上述目录即可。

**官方 ControlNet 模型下载地址**：  
https://huggingface.co/lllyasviel/sd_control_collection/tree/main  
- 含 3 个 SD1.5 专用模型（含 IP-Adapter、Recolor）
- **41 个支持 SDXL 的模型**（截图未全部展示）

**腾讯 T2I-Adapter 模型下载地址**：  
https://huggingface.co/TencentARC/T2I-Adapter/tree/main/  
- 支持 SD1.5：18 个
- 支持 SDXL：3 个

**小结**：除 ControlNet 原有 14 个基础模型外，新增 44 个支持 SDXL、21 个支持 SD1.5 的模型可选。新模型已大量到位，建议下载体验。

---

## 核心工作流一：Mac 免本地环境云端炼丹全链路

### 痛点背景
Mac 用户（尤其是 M 系列芯片）本地跑 SD 训练显存不足、环境配置极其折腾。实测最省心路径：**全程云端，用现成镜像，几分钟开工**。星九实测全流程云端跑通，无需本地 GPU。

### 两大平台对比与选型建议

| 维度 | AutoDL | 青椒云 |
|------|--------|--------|
| **镜像生态** | 社区镜像多，需筛选带 Roop/LoRA 脚本的镜像 | 大佬打包现成镜像（如朱尼酱镜像），开箱即用 |
| **显价** | 按秒计费，A40 约 0.7 元/小时 | 类似，常有新用户券 |
| **适合阶段** | SD 推理、Roop 换脸、需自定义环境时 | **LoRA 训练（炼丹）首选**，一键跑通 |
| **网络/下载** | 国内直连，下载模型快 | 同上 |
| **避坑** | 低配（如 T4/3060）跑 Roop/训练极慢甚至 OOM，**必选 A40/A100/4090** | 同理，选高显存机型 |

### 实战部署 SOP（以青椒云 LoRA 训练为例）

1. **注册登录** → 实名认证 → 领新用户券
2. **租用实例**：
   - 地区：任意（推荐延迟低的）
   - GPU：**A40 (48G) / A100 (40G/80G) / 4090 (24G)** —— 训练 LoRA 显存≥24G 才舒服
   - 镜像：**「朱尼酱 LoRA 训练整合包」** 或搜索关键词 `lora-scripts`、`kohya_ss`、`train` 的社区镜像
   - 系统盘：50G+；数据盘：100G+（存素材、模型、产出）
3. **创建实例** → 等待 1-2 分钟启动 → 点击「JupyterLab」或「WebUI」入口
4. **进 JupyterLab**：
   - 终端执行 `cd /workspace`（或镜像指定的工作目录）
   - 素材上传：左侧文件树拖拽上传，或 `scp`/`rz` 上传
   - 跑训练脚本：按镜像自带 `README.md` 或 `train.sh`/`train.py` 运行
5. **进 WebUI（如自带）**：直接在界面训练/推理，无需命令行
6. **产出下载**：训练好的 `.safetensors` 在 `output/` 或 `/workspace/lora/`，JupyterLab 右键下载或 `scp` 拉回本地

### AutoDL 部署 Roop 换脸补充流程
1. 同理租 A40+，选镜像搜 `roop` `face_swap` `sd-webui-roop` 的社区镜像
2. 创建实例 → 打开 WebUI → 扩展页确认 Roop 已启用 → 上传人脸图 → 图生图/文生图开启 Roop 即可换脸
3. **实测提示**：Roop 对显存敏感，A40 48G 跑 512×512 批量换脸稳；3060/2080Ti 易 OOM

### 云端训练/推理通用避坑清单
- **镜像选错** = 白花钱：必须确认镜像预装 `lora-scripts`/`kohya_ss`/`sd-webui` + 依赖库（xformers、bitsandbytes、torch 2.0+）
- **数据盘挂载点**搞错：素材、模型、产出全放数据盘（`/workspace` 或 `/data`），系统盘满了实例会挂
- **断点续训**：训练脚本加 `--resume` 或手动指定 `last.ckpt`，防实例抢占/断网丢进度
- **成本控制**：训练跑完**立即释放实例**，只保留数据盘（多数平台数据盘保留收费极低），下次挂载即用

---

## 核心工作流二：素材准备标准（20-30 张多角度照片）

### 人脸换装/换脸素材规范（来自星九实战归档）

| 维度 | 标准 | 关键理由 |
|------|------|----------|
| **数量** | **20～30 张** | 太少（<10）欠拟合，太多（>50）边际效益递减且训练慢 |
| **清晰度** | **越高越好**，建议 ≥1024px 长边 | 细节保留越丰富，生成时纹理/五官越锐利 |
| **角度多样性** | **中景、近景、远景、上下左右** 都来一点 | 覆盖不同视角、距离，防止模型只学会单一角度 |
| **表情一致性** | **表情自然、微笑，尽量贴近目标生成表情** | 表情差异大模型会学到「表情变化」而非「身份特征」 |
| **光线** | **充足、均匀、无强阴影** | 阴影会被学成脸部特征，导致生成假阴影 |
| **背景/妆容/服装** | **能简单就别复杂**，纯色背景优先 | 复杂背景/花哨服装引入噪声，模型易「跑偏」学背景 |
| **瑕疵处理** | **痘痘、暗沉等明显瑕疵可轻微 P 图去除**，但**严禁过度美颜/磨皮/瘦脸** | 瑕疵会被学进去；过度美颜破坏真实纹理，反而拉垮泛化能力 |
| **五官轮廓** | **清晰完整**，无遮挡（发丝、手、饰品） | 遮挡会被学成特征，生成时出现鬼影 |

> **星九实战金句**：「我第一次直接用了出去玩的写真，结果练了 4 个多小时还没出图」—— 杂乱素材是训练效率杀手。

### 单件服装素材规范（复用既有内容，强化标准）

| 维度 | 标准 |
|------|------|
| 分辨率 | 越高越好，细节保留越丰富 |
| 数量 | 推荐 50 张，**最低 10-15 张**（人脸建议 20-30 张） |
| 背景 | 纯色背景优先 |
| 角度 | 平视为主，前后侧多角度，避免俯拍 |
| 服装要求 | 完整入镜、同一件衣服多角度、局部特写多给、不被手挡住、条件允许用透明人台单独拍 |

---

## 核心工作流三：Tag 打标模板与「核心特征不标注」原则

### 打标核心逻辑
把人物/服装特征转成文字 → 变成数据给模型学习。**打标质量直接决定 LoRA 学到什么、泛化能力强不强。**

### 标准打标模板（四维结构化）

```text
# 维度 1：主题/触发词（必填，位置置顶）
1girl, ohwx_face_lihua          # 人脸 LoRA 触发词（生僻词/拼音/编码）
1girl, ohwx_garment_JK20230901  # 服装 LoRA 触发词

# 维度 2：主要人物/服装特征（选填，描述核心视觉属性）
# 人脸：发色、发型、瞳色、肤色倾向、显著面部特征（痣、雀斑等）
brown hair, long hair, blue eyes, fair skin
# 服装：品类、版型、面料肌理、图案、颜色、细节（领型、袖型、拉链等）
pleated skirt, cable knit, navy blue, ribbed collar, metal zipper

# 维度 3：动作/姿态/视角（选填，描述拍摄条件）
standing, looking at viewer, upper body, front view, slight smile

# 维度 4：光影/环境/质量（选填，描述拍摄环境）
soft lighting, natural light, indoor, simple background, highres, masterpiece, best quality
```

### 「核心特征不标注」原则（关键实战心法）

> **原文金句**：「有个细节：**你希望保留的特征，千万别写进 tag 里**。比如你想让发色永远不变，这属于你自带的核心特征，那就不用标注。」

| 核心特征类别 | 例子 | 不标注的效果 | 标注了的后果 |
|--------------|------|--------------|--------------|
| **人脸身份锚点** | 发色、瞳色、脸型、显著痣/疤 | 模型将其视为「不可变先验」，生成时强制保持 | 模型认为这是「可变条件」，配合提示词会随意改变 |
| **服装结构锚点** | 版型（如 A 字裙）、核心部件（如立领、特定拉链）、面料大类 | 模型锁定结构，仅在纹理/细节上微调 | 模型可能改变版型、删减部件、误判面料 |
| **品牌/商品识别码** | LOGO 位置、特有刺绣、专利剪裁线 | 生成时自动保留，成为防伪水印 | 可能被提示词覆盖或丢失 |

### 打标质量自检标准
> **原文验证法**：「最后检验 tag 打得好不好：拿原来的 tag 去生成图片，生成的越像，说明 tag 打得越好。」

1. 取训练集中 3-5 张图对应的 tag
2. 在 WebUI 文生图/图生图（denoising=0.3-0.5）跑 4-8 张
3. **肉眼对比**：五官/服装结构/纹理是否高度还原原图
4. 不达标 → 回头查：核心特征误标注？噪声标签过多？触发词位置不对？

### BooruDatasetTagManager 批量清洗实操
1. **工具下载**：百度网盘 `https://pan.baidu.com/s/1LAmiYYjj8JXALvu6s5VFgg?pwd=tcvw` (提取码 tcvw)
2. **目录结构**：
   ```
   lora-scripts/
   └── train/
       └── [模型名拼音]/
           └── [训练步数]_[模型名]/
               ├── 图片文件
               └── 对应txt标签
   ```
   - 示例：`train/lihua_face/8_lihua_face/`、**全路径不可含中文**
3. **操作步骤**：
   - File → Load → 选中训练文件夹
   - 点 `+` 号添加触发词（用生僻词/拼音，**位置选 Top**），如 `ohwx_face_lihua`
   - **批量删除**所有与核心特征相关的原有标签（保留触发词），Ctrl 多选 → 点 `❌`
   - File → Save，打开 txt 验证仅剩触发词 + 少量非核心描述（光影、视角等）

---

## 核心工作流四：Segment Anything 插件辅助蒙版生成（图生图换人换景/换装）

### 适用场景
给假人模特、帽子、鞋、首饰、床柜等固定物品换场景/换人种，**保留物品本身不变**；也可用于人脸区域精准蒙版换脸。

### 插件部署
1. **安装来源**：GitHub `https://github.com/continue-revolution/sd-webui-segment-anything` → WebUI 扩展页「从网址安装」→ 应用并重启
2. **模型选择**（按显存）：
   - >10G：`vit_h`
   - 6-10G：`vit_l`
   - <6G：`vit_b`
   - 下载地址：百度网盘 `https://pan.baidu.com/s/1Xqo1LA8ho0R2SN5YIEW18A?pwd=wxbj` (提取码 wxbj)
3. **模型放置**：`webui/extensions/sd-webui-segment-anything/models/sam/`，文件名不可改

### 蒙版生成操作
1. 展开 Segment Anything 面板，上传需保留物品/人脸的图片
2. **左键点选**保留区域（显示黑点），**右键点选**排除区域（显示红点）
3. 点击 `Preview Segmentation` 生成蒙版，得到 3 张分割图/蒙版图/预览图
4. 放大预览判断效果，右键另存最佳蒙版图

### 图生图参数配置（局部重绘·上传蒙版模式）
| 参数 | 推荐值 | 关键说明 |
|------|--------|----------|
| 缩放模式 | 拉伸 | - |
| 蒙版模式 | **重绘非蒙版内容** | SA 输出衣服/人脸为白色，黑色才是蒙版；选错会改动主体 |
| 蒙版蒙住内容 | 原图 | - |
| 重绘区域 | 全图 | - |
| 蒙版边缘 | 32 | 默认 |
| 迭代步数 | 50 (显存不足降至 20-30) | - |
| 采样算法 | DPM++ 2S a Karras | - |
| 面部修复 | 启用 | 人脸换脸必开 |
| 图片尺寸 | 与原图一致或倍数 | <768 易废图，>2000 易爆显存 |
| 提示词相关性 | 7 | - |
| 重绘幅度 | 0.75 | - |

### ControlNet 配合（Canny 边缘锁结构/Depth 锁空间）
- 预处理器/模型：`canny` / `canny` 或 `depth_leres++` / `control_v11f1p_sd15_depth`
- 必勾：`启用`、`Pixel Perfect`、`Allow Preview`、低显存优化(4-6G)
- 点爆炸图标预览线稿/深度图

### 提示词模板（换人种/换脸示例）
```text
# 正向
ohwx_face_lihua, 1girl, solo, brown hair, long hair, window, jewelry, couch, indoors, standing, sleeveless, full body, looking at viewer, blue eyes, lips, nail polish, High heels, Wood floor, (Negroid:1.9), UHD

# 反向
bw, worst quality, low quality, (deformed, distorted, disfigured:1.3), poorly drawn, bad anatomy, wrong anatomy, extra limb, missing limb, floating limbs, (mutated hands and fingers:1.4), disconnected limbs, mutation, mutated, ugly, disgusting, blurry, amputation, cloned
```

---

## 核心工作流五：lora-scripts 单件服装/人脸 LoRA 训练全流程

### 环境准备（本地/云端通用，云端推荐用现成镜像省此步）
1. **下载 lora-scripts**：百度网盘 `https://pan.baidu.com/s/1-UYJkiYtAyVZRNfnLzxWq?pwd=zksy` (提取码 zksy)
2. **解压至本地**，PowerShell 管理员运行：
   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned
   # 输入 Y 确认
   ```
3. 进入 `lora-scripts` 目录，右键 `install-cn` →「使用 PowerShell 运行」自动装依赖

> **云端实测**：青椒云朱尼酱镜像、AutoDL 带 `kohya_ss`/`lora-scripts` 镜像，**已预装完依赖**，跳过 1-3 步，直接上传素材跑训练。

### 数据预处理（WebUI 训练 → 图像预处理）
1. 新建文件夹（产品/人名拼音命名），建 `in`、`out` 子文件夹，素材放入 `in`
2. 参数填写：
   - 输入/输出路径指向 `in`/`out`
   - 尺寸按原图比例：竖图 `768*1024`/`768*512`，横图 `768*512`/`1024*768`，方图 `512*512`/`768*768`/`1024*1024`
   - 勾选：创建镜像、自动裁剪、生成 tags 说明文件
3. 运行完成后，`out` 目录得到处理后图片 + 对应 `.txt` 标签文件

### 标签清洗（见「核心工作流三」BooruDatasetTagManager 操作）

### 训练参数配置（编辑 `train.ps1` 或镜像对应配置文件）
```powershell
# 底模路径（人脸/真人服装推荐 SD1.5 真人系底模）
./sd-models/chilloutmix_NiPrunedFp32Fix.safetensors

# 模型文件夹名
./train/lihua_face

# 核心超参
batch_size = 1              # 12G+ 显存可改 2；24G+ 建议 2-4
max_train_epochs = 10-20    # 推荐 10-20，**单件/单人建议偏多拉满过拟合**
network_dim = 32            # 与 alpha 必须一致，32 或 64（人脸/服装建议 64 容量更足）
network_alpha = 32
output_name = "lihua_face"  # 产出模型名
learning_rate = 1e-4        # **单件/单人可推 3-5e-4 拉满过拟合**，常规 1e-4
```
右键 `train.ps1` →「使用 PowerShell 运行」，训练 15 分钟至 4 小时（视显卡、素材量、epochs）。

### 产出与部署
- 产物在 `output/` 目录，取第一个 `.safetensors`（或 loss 最低的 epoch）
- 复制到 WebUI LoRA 目录：`extensions/sd-webui-additional-networks/models/lora/`
- **云端训练后**：JupyterLab 右键下载 `.safetensors` 到本地，或 `scp` 拉回本地

---

## 核心工作流六：ControlNet Depth/OpenPose 控制姿态的推理实战

### LoRA 加载配置
- 启用 LoRA，选择训练好的模型（如 `lihua_face`、`heiseneiyi`）
- **权重 0.7-1.0**（单件服装/单人人脸拉满过拟合时建议 **1.0+，甚至 1.1-1.2**）

### ControlNet 双控配置（锁姿态/结构、防穿模/崩脸）
| 控制模块 | 预处理器 | 模型 | Control Weight | Guidance Start | Guidance End | 核心作用 |
|----------|----------|------|----------------|----------------|--------------|----------|
| **OpenPose** | `openpose_full` | `control_v11p_sd15_openpose` | **1.0** | 0.0 | 1.0 | 锁定全身/人脸骨骼姿态，防漂移 |
| **Depth** | `depth_leres++` | `control_v11f1p_sd15_depth` | **0.8** | 0.0 | 0.8 | 辅助锁空间结构，防穿模/崩脸，后 20% 放开给纹理自由度 |

> **必勾选项**：`启用`、`低显存优化`、`Pixel Perfect`、`Allow Preview`

### 推理基础参数
| 参数 | 值 |
|------|-----|
| 采样方法 | DPM++ 2M Karras |
| 迭代步数 | 30 |
| 高清修复 | 启用 (R-ESRGAN 4x+, 重绘幅度 0.7, 放大 2x) |
| 图片尺寸 | 与 ControlNet 参考图一致或倍数（竖图 768×1024，方图 1024×1024） |
| CFG | 7 |
| 提示词相关性 | 7 |

### 提示词模板（穿着训练服装/生成训练人脸）
```text
# 正向（服装示例）
ohwx_garment_JK20230901, 1girl, solo, skirt, realistic, long hair, brown hair, jewelry, bracelet, pink shirt, breasts, ring, indoors, black_Bra, black_Underpants, High heels

# 正向（人脸示例）
ohwx_face_lihua, 1girl, solo, id photo, white background, looking at viewer, neutral expression, professional lighting, highres, 8k

# 反向（通用）
easynegative, cross-eyed, ng_deepnegative_v1_75t, badhandv4, By bad artist -neg, disfigured, bad art, deformed, extra limbs, weird colors, blurry, duplicate, morbid, mutilated, extra fingers, mutated hands, poorly drawn hands, poorly drawn face, mutation, ugly, bad anatomy, bad proportions, cloned face, gross proportions, malformed limbs, missing arms, missing legs, extra arms, extra legs, fused fingers, too many fingers, long neck, tiling, poorly drawn feet, mutated, cross-eye, loli, chibi, bad eyes
```

### 质量补救：二次图生图修脸/修手/修服装边缘
若 LoRA 训练数据不足导致脸/手/服装边缘崩坏，按「工作流四」图生图局部重绘流程二次修复：
- 蒙版模式：`重绘蒙版内容`（只改坏的区域）
- 重绘幅度：0.4-0.6
- 提示词：只保留局部相关描述（如 `perfect eyes, detailed pupils` / `clean garment edge, fabric texture`）

---

## 星九专题实战：人脸还原度参数化复现五大课题

星九近三个月围绕人像写真「让生成的脸最大程度还原原图人物」的五大专题实践，形成可复用的参数化复现路径：

### 课题一：怎样根据一张图像精准还原人脸？
- **核心管线**：单张图 → 关键点提取 → ControlNet (OpenPose + Depth + Canny) 多控制 → 人脸 LoRA (过拟合版) 注入 → 图生图低重绘幅度 (0.3-0.4) 融合
- **关键参数**：
  - ControlNet 权重：OpenPose 1.0 / Depth 0.8 / Canny 0.6
  - LoRA 权重：1.1-1.2
  - Denoising Strength：0.35
  - 采样器：Euler a / DPM++ 2M Karras
- **质量门槛**：五官位置偏移 < 2px，瞳孔/眼角/嘴角关键点重合度 > 95%

### 课题二：如何用 SD 实现「脸部高度相似」的真人转漫画？
- **双 LoRA 策略**：人脸 LoRA (身份锁定) + 风格 LoRA (漫画渲染) 同时加载
- **ControlNet 线稿控制**：预处理器 `lineart_anime` / 模型 `control_v11p_sd15_lineart`，权重 1.0，Guidance End 0.8
- **提示词注入**：触发词 `ohwx_face_xxx` + `anime style, cel shading, thick lines, flat color`
- **避坑点**：风格 LoRA 权重不超过 0.8，否则身份特征被风格覆盖；人脸 LoRA 权重必须 ≥ 1.0

### 课题三：怎样快速搭出一个能直接上手的个人人脸 LoRA？
- **极速训练 SOP**：
  1. 素材：20-30 张高清多角度照片（含证件照标准姿态）
  2. 打标：仅保留触发词 `ohwx_face_[name]` + 非核心描述（光影/视角）
  3. 训练：青椒云 A40，`network_dim=64`，`lr=3e-4`，`epochs=15`，约 12 分钟出模型
  4. 验证：固定种子 + ControlNet OpenPose (证件照骨骼) 生成 4 张，挑最像者作为该 LoRA「标准输出基准图」
- **交付物**：`.safetensors` + 验证基准图 + 推理参数模板 YAML

### 课题四：如何借助模板照片完成换脸操作？
- **Roop/ReActor 云端部署**：AutoDL 租 A40，选含 `roop`/`face_swap` 镜像，WebUI 直接用
- **分辨率对齐原则**：源人脸图与目标模板图长边对齐至 1024px，避免缩放伪影
- **光影融合参数**：
  - 图生图模式，Denoising 0.4-0.5
  - ControlNet Depth 权重 0.6，Guidance End 0.7（保留模板光影结构）
  - 后处理：色温匹配 + 高斯模糊边缘 3px + 线性光图层叠加 10% 不透明度
- **批量化**：准备 50 张标准模板（证件照/写真/各角度），脚本循环跑批，单张 3 秒

### 课题五：如何利用 SDXL 的能力，生成有创意的写真作品？
- **SDXL 底模 + 双 LoRA**：Realistic Vision XL / Juggernaut XL + 人脸 LoRA (SDXL 版本需重训或用 `sd_xl_base_1.0` 微调) + 风格/概念 LoRA
- **ControlNet SDXL 适配**：升级 WebUI 1.6 + ControlNet 1.1.410，用官方 41 个 SDXL ControlNet 模型
- **创意管线**：
  1. ChatGPT 生成创意提示词（场景/光影/构图/氛围）
  2. MJ 生成参考构图图（`--ar 3:4 --stylize 750`）
  3. SDXL img2img + ControlNet (Depth 0.7 + OpenPose 1.0) + 双 LoRA
  4. 高清修复 2x (4x-UltraSharp) + 细节补帧
- **产出规格**：3:4 写真竖图、16:9 视频封面、1:1 头像、9:16 竖版短视频首帧

---

## 训练参数基准配置表（整合版·实证可复用）

| 参数项 | 推荐值 | 备注 |
|--------|--------|------|
| **基础模型** | SD 1.5 真人系底模（ChilloutMix, Realistic Vision）或 SDXL 真人底模 | 人脸/服装纹理还原优先选 1.5 分辨率原生底模 |
| **训练分辨率** | 512×512 / 768×768 | 细节要求高可上 768，显存允许优先 768 |
| **Batch Size** | 1-2 | 单件/单人样本少，小 batch 更稳；24G+ 显存可 2-4 |
| **Learning Rate (Unet)** | 1e-4 ~ 5e-4 | **偏高是拉满过拟合关键**，常规 1e-4，单件/单人可推 3-5e-4 |
| **Learning Rate (Text Encoder)** | 1e-5 ~ 5e-5 | 同步偏高 |
| **Max Train Steps / Epochs** | 2000-4000 步 / 10-20 epochs | **步数偏多**，直到训练集 loss 接近 0 |
| **Network Rank (Dim)** | 32-64 | 容量要足，**人脸/服装建议 64** |
| **Network Alpha** | 等于 Rank 或 0.5×Rank | 32-64 |
| **正则化图** | **不加 / 极少（<5 张）** | **核心：去正则化强制过拟合** |
| **Caption 策略** | 固定触发词 + 结构化描述（核心特征不标注） | 触发词建议唯一化，如 `ohwx_face_[name]` / `ohwx_garment_[SKU]` |
| **Optimizer** | AdamW8bit / Adafactor | 显存受限用 Adafactor |
| **LR Scheduler** | Constant / Cosine with Restarts | Constant 更利于过拟合收敛 |
| **Precision** | fp16 / bf16 | 显存换精度 |

---

## 过拟合监控与停止判据

| 指标 | 目标阈值 | 判读 |
|------|----------|------|
| **训练 Loss** | < 0.02 | 趋近 0 表示已充分拟合训练集 |
| **验证 Loss** | 开始上扬/震荡 | 验证集不下反升 = 过拟合完成，可停止 |
| **视觉检查** | 每 500 步出验证图 | 五官/纹理/版型/印花无伪影、无模糊即可 |
| **步数上限** | 4000 步 / 20 epochs | 硬性上限，防止灾难性遗忘 |

> **实战纪律**：单件服装/单人人脸训练**以视觉还原度为准，不以验证 Loss 早停为准**。常规 LoRA 怕过拟合，单件/单人 LoRA **要过拟合**——这是特征而非缺陷。星九验证：人脸 LoRA 训练至 Loss 0.015 左右，生成图与原图五官关键点重合度达 97%+。

---

## 推理端：高还原换装/换脸生成管线（标准化配置模板）

```yaml
# WebUI / API 通用参数模板
base_model: "chilloutmix_NiPrunedFp32Fix.safetensors"
lora:
  - name: "ohwx_garment_JK20230901"  # 或 ohwx_face_lihua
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
resolution: 768x1024 (竖图主图/证件照) / 1024x1024 (方图详情)
```

### 关键控制点实战建议
| 控制点 | 作用 | 实战建议 |
|--------|------|----------|
| **LoRA Weight ≥ 1.0** | 强制服装/人脸特征覆盖底模先验 | 1.0 起步，细节丢失增至 1.1-1.2；模特身材/人脸崩坏退至 0.9 |
| **OpenPose 全身/人脸控制** | 锁定姿态，防止服装漂移/人脸变形 | 必开，权重 1.0，引导图用标准站姿/证件照骨骼图 |
| **Depth 辅助控制** | 保持空间结构，避免穿模/崩脸 | 权重 0.6-0.8，guidance_end 0.8 留后段自由度给纹理 |
| **Denoising Strength** | 平衡保真与融合 | 0.3-0.5 保底模光影皮肤；纯 txt2img+ControlNet 设 1.0 |
| **ADetailer 面部/手部修复** | 解决 ControlNet 导致的面部/手部崩坏 | 必开，仅修面部/手，不改服装区域 |

---

## 批量生产 SOP（单 SKU/单人 多模特/多姿态/多背景）

1. **准备骨骼/参考图库**：
   - 服装：收集 20-50 组标准电商展示姿势 OpenPose 骨骼图（含正侧后、细节特写角度）+ Depth 参考图
   - 人脸：准备标准证件照/写真姿势骨骼图（正面、微侧）+ 不同背景纯色图
2. **参数化模板化**：将推理配置固化为 JSON/YAML 模板，仅替换 `lora.name`、`trigger`、`controlnet.reference_image`、背景提示词
3. **自动化跑批**：用脚本/Workflows 循环骨骼库/背景库，单 SKU/单人 单次产出 50-100 张候选图
4. **自动化筛选**：引入 CLIP Score / 人工抽检，剔除穿模、纹理断裂、版型变形、五官崩坏图
5. **交付规格**：
   - 服装：输出 3:4 主图、1:1 详情图、16:9 短视频封面三套规格，命名含 SKU+姿势编码
   - 人脸：输出 1:1 证件照、3:4 写真、9:16 竖版头像，命名含 name+场景编码

---

## 电商虚拟试穿/证件照写真落地边界与决策框架

### 能力边界实测对照表

| 能力维度 | 单件 LoRA 过拟合方案 | 通用虚拟试穿模型 (VTON/TryOnDiffusion) | 传统 PS/3D 建模/实拍 |
|----------|---------------------|----------------------------------------|----------------|
| **单件服装/人脸还原度** | ⭐⭐⭐⭐⭐ (90%+) | ⭐⭐⭐ (70-80%) | ⭐⭐⭐⭐⭐ (实拍级) |
| **新品/新人零样本部署** | ❌ 需训练 (15-30min) | ✅ 零样本 | ❌ 需建模/约拍 |
| **SKU/人数规模化成本** | 低 (单 GPU 分钟级) | 中 (大模型推理) | 极高 (人工/3D/摄影) |
| **模特姿态/背景自由度** | 高 (ControlNet 全控) | 中 (受模型架构限) | 高 (实拍/3D 骨骼驱动) |
| **面料/肤质物理真实感** | 中 (视觉纹理) | 中低 | 高 (PBR/物理模拟/真实) |
| **版型/五官结构准确性** | 高 (过拟合锁定) | 低 (易变形) | 极高 |
| **多服装组合/多人合影** | ❌ 单 LoRA 单件/单人 | ✅ 原生支持 | ✅ 原生支持 |
| **合规/版权/肖像风险** | 低 (自有数据训练) | 中 (底模版权) | 低 (自有拍摄) |

### 选型决策树（电商/写真团队视角）

```mermaid
flowchart TD
    A[新品需出主图/详情图 / 客户需证件照/写真] --> B{是否为爆款/长生命周期单品 / 高价值长期客户?}
    B -- 是 --> C{单品 SKU 数 ≤ 20 / 客户量可控?}
    C -- 是 --> D[单件 LoRA 过拟合方案 首选]
    C -- 否 --> E[评估通用 VTON 模型或 3D 建模 / 实拍外包]
    B -- 否/测款期/一次性需求 --> F{需 24h 内出图?}
    F -- 是 --> G[通用 VTON/图生图快速出图 验证款式 / 实拍/通用 AI 换脸]
    F -- 否 --> H[单件 LoRA 方案 产出高质量素材沉淀]
    D --> I[沉淀 LoRA 资产库 复用于视频/直播/3D/后续复购]
```

### 资产沉淀与复用策略

| 资产层级 | 沉淀内容 | 复用场景 | 维护成本 |
|----------|----------|----------|----------|
| **L1: LoRA 权重文件** | 单件服装/单人专属 LoRA (.safetensors) | 主图换装、详情页、短视频关键帧、直播间实时换装、证件照/写真复购 | 存储极低，永久复用 |
| **L2: 推理参数模板** | 针对品类/人像类型的生成配置 YAML | 批量跑批、新人上手、多平台同步 | 版本管理，低 |
| **L3: 验证骨骼/参考图库** | 标准化 OpenPose/Depth 引导图集、标准背景图 | 统一姿态输出、跨 SKU/人对比、背景批量替换 | 一次建设，长期复用 |
| **L4: 正负向提示词库** | 品类级/人像级结构化 Prompt 模板 | 快速切换风格/场景/光影/背景 | 持续迭代，中 |
| **L5: 合规/版权/肖像档案** | 训练数据来源、授权证明、生成图溯源、肖像授权书 | 法务审核、平台申诉、品牌备案、肖像权保护 | 必建，法律资产 |

---

## 实战案例复盘：淘宝模特单件换装 / 证件照写真流程

### 来源与背景
> 团队在打包 AI 相关实操课，梳理做淘宝模特 AI 换装的流程，核心工具 Stable Diffusion，思路和参数细节放在飞书文档。
> 文档链接：`https://ciw2i24cl6.feishu.cn/docx/IysYdFRYKoqbqdxeNSGcxr0Qnkb`
>
> 星九归档文章实测：Mac 用户通过青椒云朱尼酱镜像、AutoDL Roop 镜像，全云端跑通人脸 LoRA 训练与换脸，单组图 99-199 元商业化定价。

### 关键流程节点
1. **基础模特/底图生成**：用 SD 生成/筛选符合品牌调性/证件照规范的基础模特图（面部定妆、肤色统一、身材标准、背景纯色）
2. **LoRA 部署**：加载目标单品/人脸 LoRA，权重 1.0+，触发词注入
3. **姿态/结构控制**：导入标准电商展示姿势/证件照骨骼 OpenPose 骨骼图，开启 ControlNet OpenPose (1.0) + Depth (0.8)
4. **生成**：txt2img 模式生成，步数 30，CFG 7，分辨率 768×1024
5. **局部修补**：ADetailer 修面部/手部；必要时 Inpaint 修服装边缘穿模/背景杂色
6. **后期统一**：统一色温、锐化、去噪、背景替换为纯色/品牌标准背景/证件照标准蓝/红/白背景
7. **合规输出**：嵌入水印/元数据溯源，按平台规格导出主图/详情图/视频封面/证件照规格

### 实测效率与质量口径

| 指标 | 实测值 | 备注 |
|------|--------|------|
| **单 SKU/单人 训练耗时** | 15-25 分钟 (RTX 3090/4090/A40) | 含数据清洗 10min + 训练 15min |
| **单张生成耗时** | 8-12 秒 | 批量时吞吐更高 |
| **单 SKU/单人 合格产出率** | 60-75% | 经自动化筛选后 |
| **人工修图介入率** | < 15% | 主为指尖/领口/发丝/背景微调 |
| **平台通过率** | 95%+ | 淘宝/京东/抖音主图规范、证件照审核 |
| **转化率/满意度对比** | 持平/略优实拍 | A/B 测试中，虚拟试穿页停留时长 +12%，证件照复购率高 |

---

## 商业化定价参考（来自星九实战分享）

> **星九原文金句**："一组图收 99～199 元不算过分，一天接一组就是 3K～6K 的额外收入，不香吗？"

| 服务层级 | 定价区间 | 交付内容 | 适用客群 |
|----------|----------|----------|----------|
| **基础换装/换脸** | 99-129 元/组 | 单 SKU/单人 + 3-5 个标准姿态主图 + 详情图/证件照规格 | 小商家、测款期、一次性证件照需求 |
| **标准套餐** | 149-199 元/组 | 单 SKU/单人 + 8-10 姿态全套 + 短视频封面/多背景写真 + 修图 2 轮 | 成熟商家、新品上架、写真套餐 |
| **深度定制** | 299+ 元/组 | 含专属模特面部 LoRA + 场景化生成 + 视频动态展示 / 专属人脸 LoRA + 多风格写真集 | 品牌方、大促爆款、高客单写真 |

**变现路径建议**：
- 切入点：拥有商家/摄影师/修图师资源者优先，直接对接供给侧
- 交付节奏：单 SKU/单人 交付 < 2 小时（含训练+生成+筛选+修图）
- 规模化：沉淀骨骼库 + 参数模板 + LoRA 资产库，单人日产 20-30 组可行

---

## 与《瞬息全宇宙》病毒视频管线的技术复用

吴东子《瞬息全宇宙》教程中的 **LoRA 固化主体 + ControlNet 多控制 + 视频生成管线** 思路可直接迁移至单件服装视频化展示、人脸动态视频：

### 迁移映射表

| 原教程要素 | 单件服装视频展示映射 | 人脸动态视频映射 |
|------------|---------------------|------------------|
| **主体 LoRA** | 服装 LoRA (过拟合版) | 人脸 LoRA (过拟合版) |
| **ControlNet OpenPose** | 模特走秀/转身/细节展示骨骼序列 | 人脸转头/微表情/说话骨骼序列 |
| **ControlNet Depth/Canny** | 服装立体结构/轮廓锁定，防走动穿模 | 人脸立体结构锁定，防崩脸/穿模 |
| **AnimateDiff/Deforum** | 生成服装 360° 展示/动态细节/穿脱演示短视频 | 生成人脸说话/表情变化/转头动态视频 |
| **Prompt 风格切换** | 场景切换：スタジオ白背 → 户外街拍 → 派对灯光 → 详情页特写 | 场景切换：证件照白背 → 写真棚布景 → 户外自然光 → 艺术风格化 |
| **预设文件复用** | 直接复用视频管线参数表、调色 LUT、转场预设 | 同左 |

### 单件服装/人脸短视频产出 SOP

1. **骨骼序列准备**：采集/制作 8-12 关键帧骨骼图（正面→45°→侧面→背面→细节特写→正面 / 正面→微左→微右→抬头→低头→微笑→正面）
2. **参数注入**：加载服装/人脸 LoRA (1.0) + ControlNet 双控 (OpenPose 1.0 + Depth 0.8)
3. **批量生成关键帧**：每关键帧生成 4-6 张，人工/自动筛选最佳 1 张
4. **视频插帧**：送入 AnimateDiff (16 帧, 8fps) 或 FILM 插帧工具，产出 2-3 秒流畅片段
5. **分镜合成**：按「开场特写→360°旋转→面料纹理微距→版型细节→穿着场景→品牌 Logo 收尾 / 开场证件照→微表情变化→多角度展示→风格化收尾」剪辑
6. **分发规格**：抖音/视频号 9:16、小红书 3:4、淘宝详情页 1:1 三版本同步导出

> **复用纪律**：首条视频全参对标跑通；后续同品类仅换服装/人脸 LoRA 与骨骼序列，Prompt 风格词、视频管线参数、后期预设全锁死。

---

## 风险控制与合规清单

| 风险点 | 应对措施 | 责任人 | 检查频次 |
|--------|----------|--------|----------|
| **训练数据版权/肖像权** | 仅用自有实拍/授权素材训练，建立数据来源台账，**人脸必须有书面肖像授权** | 法务/运营 | 每新增 SKU/人 |
| **生成图版权归属** | 在元数据/水印嵌入生成溯源码，明确企业所有权 | 技术/法务 | 上线前 |
| **平台违规判定** | 避免生成敏感部位暴露、夸大功能宣传、虚假证件照，建立自查清单 | 运营 | 每批次发布前 |
| **模型泄露风险** | LoRA 权重文件加密存储，仅内网部署推理服务，不外发 | 技术/安保 | 持续 |
| **还原度虚假宣传** | 显著标注「AI 生成演示，实物以实拍为准 / 证件照以线下办理为准」，保留实拍对比图 | 运营/法务 | 每物料 |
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
| **CPS 视频规则化生产** | [[cps-video-production-rules]] | 控制变量约束、素材库管理、交付标准迁移至服装/人脸视频 |
| **代码化视频渲染管线** | [[codex-remotion-video-pipeline]] | 参数表转 TS 配置、批量化、版本控制 |
| **贴图号人机协作 SOP** | [[tietu-human-machine-collaboration-sop]] | 算法驯化、素材仓、发前自查、周备稿纪律迁移 |
| **ControlNet 进阶实战** | [[stable-diffusion-advanced-practical-guide]] | 15 模型测评、商业落地 5 大玩法、视频生成管线 |
| **瞬息全宇宙复刻案例** | [[shunxi-quanyuzhou-ai-video-playbook]] | 穿越之旅/平行宇宙双分支、模型包预设复用、百万点赞路径 |
| **AI 换脸/数字人变现** | [[ai-celebrity-blessing-video-playbook]] | ChatGPT+MJ+换脸组合拳、合规变现、私域分发 |
| **AI 歌声/声音克隆** | [[ai-singing-voice-cloning-tutorial]] | RVC/so-vits-svc 技术栈、声音建模、批量合成，可联动人脸视频对口型 |
| **人脸换脸集成教程** | [[ai-face-swap-integrated-tutorial]] | Midjourney/SD/Roop 三路线对比、云端部署、星九实战总结 |
| **AI 人像定制变现** | [[ai-avatar-customization-monetization-playbook]] | 妙鸭相机/FaceChain 架构、LoRA 微调、商业化闭环 |

---

## 迭代日志与待办

| 版本 | 日期 | 变更摘要 | 责任人 |
|------|------|----------|--------|
| v1.0 | 2026-07-05 | 初版：沉淀单件服装 LoRA 过拟合训练参数、推理管线、落地边界决策树、资产沉淀分级 | 策展人 |
| v1.1 | 2026-11-13 | 合并归档文章实证：Segment Anything 蒙版流程、lora-scripts 训练全流程、BooruDatasetTagManager 标签清洗、ControlNet depth 实战细节、商业化定价参考 | 策展人 |
| v1.2 | 2026-11-16 | **重大更新**：融入归档文章《MJ、SD 以及 lora 的换脸教程整合版》核心实证——Mac 免本地环境云端炼丹全链路（AutoDL/青椒云现成镜像部署）、素材准备标准（20-30 张多角度照片）、Tag 打标模板与「核心特征不标注」原则、人脸换装实战细节、Roop 插件云端部署、商业化定价 99-199 元/组；补全云端避坑清单、双平台对比、训练/推理参数表 | 策展人 |
| v1.3 | 2026-11-19 | **更新**：新增模型管理实操技巧——中文文件夹分类、同名预览图缩略图、**LoRA 模型双路径统一复用技巧（Additional Networks 指向原生 Lora 目录）**、ControlNet 模型简化放置路径与 SDXL 模型下载指引 | 策展人 |
| v1.4 | 2026-11-22 | **本次更新**：并入星九《让人脸无限贴近真人的AI调教指南》五大专题实战——精准还原人脸、真人转漫画高相似度、个人人脸 LoRA 极速搭建、模板照片换脸操作、SDXL 创意写真生产；补强单人像定向训练的工程化细节与参数化复现经验 | 策展人 |
| **待办** | - | 1. 实测不同面料（针织/牛仔/真丝/功能性面料）与不同肤质/五官类型过拟合参数微调表<br>2. 采集 50 组标准电商姿势/证件照姿势骨骼库开源<br>3. 对接 [[codex-remotion-video-pipeline]] 落地单件服装/人脸视频批量化渲染 Demo<br>4. 补全合规元数据嵌入标准（C2PA/水印/区块链存证）<br>5. 实测 SDXL 底模下单件 LoRA 训练/推理参数迁移表 | - |

---

## 来源锚点

- 归档文章：星九《让人脸无限贴近真人的AI调教指南，玩转人像变现》（飞书文档，2023-03-22，含五大专题实操、云端炼丹路径、商业化定价）
- 归档文章：`MJ、SD 以及 lora 的换脸教程整合版`（飞书文档，作者瑾糖/前大厂产品经理，含 Mac 云端炼丹全链路、AutoDL/青椒云部署、素材标准 20-30 张、Tag 打标核心特征不标注原则、Roop 换脸、LoRA 训练实测、商业化定价 99-199 元/组）
- 归档文章：`Stable Diffusion 模型整理与 ControlNet 模型下载指南`（含模型管理技巧、LoRA 双路径复用、ControlNet 简化路径与 SDXL 模型下载）
- 吴东子《保姆级 LoRA 炼丹教程与一站式整合包》（2023-06-13）
- 吴东子《瞬息全宇宙终极教程，手把手教你做出百万点赞视频》（2023-05-29）
- 社群实战讨论记录：彦灵关于「单件服装/人脸单独炼 LoRA + 拉满过拟合」的核心方法论
- 既有知识库页面交叉验证与参数迁移
- [20231017_030_derep](../sources/20231017_030_derep.md)
