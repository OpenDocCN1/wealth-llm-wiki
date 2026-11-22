---
title: AI人脸替换三路线对比实测与云端部署指南：MJ、SD Roop、LoRA 完整 SOP + HeyGen数字人换脸混剪批量化实战与平台风控复盘 + 星九三个月人像高保真还原实战方法论
  + Ebsynth/Temporal-kit数字人视频生成避坑实录
description: 整合 Midjourney、Stable Diffusion Roop 插件、LoRA 训练三条人脸替换技术路线的对比实测与云端部署全流程，新增
  HeyGen 数字人生成→换脸→混剪去重的完整批量化链路、素材网站 3 秒片段混剪实操、三平台同步分发触发搬运判定的风控边界复盘；深度融合星九三个月人像赛道实战总结：人脸高保真还原底层逻辑、真人转漫画高相似度路径、模板照片换脸操作细节、个人
  LoRA 极速训练与 SDXL 创意写真生产，强化 Stable Diffusion 在人像赛道的可控性方法论。本次更新补入 Ebsynth 与 Temporal-kit
  配合 Stable Diffusion 生成数字人视频的实操避坑指南、青椒云服务器部署经验与离线处理方案。
category: agent-engineering
tags:
- AI换脸
- Midjourney
- Stable Diffusion
- Roop
- LoRA训练
- AutoDL
- 青椒云
- 云端部署
- Mac用户
- 人脸替换SOP
- HeyGen
- 数字人
- 混剪去重
- 搬运判定
- 矩阵号运营
- 短视频批量化
- 人脸高保真还原
- 真人转漫画
- 模板照片换脸
- SDXL创意写真
- 星九实战
- 人像可控生成
- Ebsynth
- Temporal-kit
- 数字人视频
- 离线处理
- 避坑指南
date: 2024-12-19
updated: '2026-11-23'
---

## 概览

本页面沉淀一套 **「素材统一标准 → 三路线并行实测 → 云端零配置部署 → LoRA 炼丹定制 → HeyGen 数字人批量生成→换脸→混剪去重 → 多平台分发风控边界 → 星九人像高保真还原方法论 → 真人转漫画高相似度路径 → 模板照片换脸 SOP → SDXL 创意写真生产 → Ebsynth/Temporal-kit 数字人视频生成避坑实录」** 的完整人脸替换与人像可控生成操作手册。

针对 **无本地 GPU 的 Mac 用户**，通过 AutoDL 与青椒云两大云端平台，实现 Midjourney（MJ）、Stable Diffusion + Roop 插件、LoRA 微调三条技术路线的**全链路云端跑通**；并补入 **HeyGen 生成数字人视频 → 换脸处理 → 素材网站下载 3 秒片段混剪去重 → 三平台同步分发** 的完整批量化实战链路，复盘「三平台同步分发被判搬运」的风控案例，给出差异化素材混剪破局的实战判断。

**核心新增**：
1. **融合 AI 图像工程师星九近三个月人像赛道实战总结**，系统梳理人脸高保真还原底层逻辑、真人转漫画高相似度路径、个人 LoRA 极速训练与模板换脸 SOP、SDXL 创意写真生产线。
2. **补入 Ebsynth 与 Temporal-kit 配合 Stable Diffusion 生成数字人视频的实操避坑指南**，含青椒云 Windows 服务器部署经验、Ebsynth 离线处理方案、Temporal-kit 流程踩坑复盘。

> **核心结论**：
> 1. **技术路线层面**：SD Roop 局部重绘在相似度上最强但缺乏「证件照级」成片感；LoRA 炼丹经精心打标与去瑕疵后，可产出媲美专业修图的稳定换脸效果，是通往「写真自由」的关键一步；**星九方法论证明：IP-Adapter FaceID + ControlNet OpenPose/Depth + 专用 LoRA 三位一体，可将人脸还原相似度推至 95%+，且保留微表情与肤质纹理**。
> 2. **批量化落地层面**：**皮囊拉满也造不出好内容，差异化素材混剪是破局关键**。HeyGen 数字人批量生成 + 换脸去重 + 素材网站 3 秒片段混剪，若无「钩子画面+十倍底料」的分层混剪结构与双阶段去重清单，极易触发三大平台同步搬运判定；单靠换脸与常规去重（抽帧、滤镜、调速）无法穿透平台视频指纹与语义级去重模型。
> 3. **人像赛道可控性层面**：**「先对齐骨架，再贴皮肤，最后加细节」**的三阶段生成范式（ControlNet 骨架 → IP-Adapter 身份 → LoRA/Detailer 细节）是 Stable Diffusion 在人像赛道实现「可控、稳定、商业化」的核心方法论。
> 4. **数字人视频生成层面**：Ebsynth 依赖 Windows 环境且易卡顿，**离线处理**是破解云端部署难题的关键路径；Temporal-kit 流程虽理论完整但工程化落地坑深，需评估 ROI 后再决定是否投入。

## 交叉引用导航

- 同主题进阶实操：[[stable-diffusion-lora-finetuning-playbook]]、[[stable-diffusion-advanced-practical-guide]]、[[midjourney-operation-manual]]、[[midjourney-commercial-product-prompting]]
- 商业化落地关联：[[ai-avatar-customization-monetization-playbook]]、[[ai-celebrity-blessing-video-playbook]]、[[ai-digital-human-cost-collapse-and-content-ceiling]]、[[ai-virtual-model-garment-restoration-limits]]、[[ai-ecommerce-mj-model-production]]
- 批量混剪与矩阵运营：[[batch-mix-200-daily-course-archive]]、[[davinci-jianying-rpa-mixing-pipeline]]、[[cps-video-production-rules]]、[[short-video-recut-dedup-playbook]]
- 平台风控与合规：[[douyin-graphic-secondary-creation-ecommerce-playbook]]、[[xiaohongshu-traffic-diagnosis-playbook]]、[[video-account-natural-flow-ecommerce-complete-playbook]]
- 云端部署工具链：[[ai-no-code-mini-app-productization]]（Codex/云端协作范式）、[[chrome-extension-multi-platform-keyword-content-automation]]（浏览器插件分发视角）
- 星九飞书原文：[让人脸无限贴近真人的AI调教指南](https://mas0abfc08d.feishu.cn/docx/Dnred0RIBoBOYdx6NviciauynHh)
- Ebsynth/Temporal-kit 实操资料：[飞书文档](https://j0oqwdylc47.feishu.cn/docx/Eg06dn8aSo97DaxJ2KkcuOlLnkg)

---

## 一、素材统一准备标准（三路线通用 + 星九高保真增强版）

> **原则**：一套素材，三路线复用，星九方法论同源适配。素材质量直接决定上限，建议按下表标准一次性准备到位。

| 维度 | 基础标准 | 星九高保真增强标准 | 说明 |
|------|----------|-------------------|------|
| **角度** | 正脸为主，辅以 ±15° 偏侧脸 | **必须包含**：正脸、左/右 30°、左/右 45°、仰视 15°、俯视 15°、大特写（仅五官）、半身、全身 | 覆盖 ControlNet OpenPose/Depth 所需全姿态分布；大特写用于微表情纹理学习 |
| **光线** | 均匀柔光，无强阴影/高光溢出 | **三套光照**：自然光（窗边）、三点布光（主/补/轮廓）、单一侧光（雕塑感） | 让 LoRA 学会「光照不变性」，推理时可任意换光 |
| **表情** | 自然微笑，牙齿微露或闭嘴均可 | **七大微表情**：自然、微笑、大笑、惊讶、思考、严肃、嘟嘴 | 对应 IP-Adapter FaceID PlusV2 多表情解耦训练需求 |
| **分辨率** | ≥1024×1024，建议 2048×2048 | **原片保留 RAW/HEIC**，导出 2048×2048 PNG 无损 | 避免压缩伪影污染 LoRA 纹理学习 |
| **背景** | 纯色或极简背景，避免复杂纹理 | **纯灰/纯白/绿幕**三版各 1 组，便于后期自动抠图与背景解耦 | 星九实测：纯灰背景训练出的 LoRA 泛化能力最强 |
| **后期** | 轻微修饰：眉形、眼神提亮、肤色均匀 | **零美颜、零磨皮、零瘦脸、零美白**；仅做：色彩校准（灰卡/ColorChecker）、去杂物（发丝/痘印/眼镜反光）、**保留真实皮肤纹理（毛孔、绒毛、细纹）** | 星九核心观点：**「真实纹理是高保真的灵魂，任何美颜都是在毁相似度」** |
| **数量** | 单人 20–30 张 | **最小 20 张（覆盖上述全维度）**，推荐 30–40 张，**严格去重**（同姿态/光照/表情仅保最清晰 1 张） | 星九验证：20 张高质量 > 100 张混杂质量；Kohya-ss 训练 1500–2000 steps 即收敛 |
| **标注** | 无 | **必须配套**：同名 `.txt`（WD14 Tagger 自动生成 + 人工核对）、`_pose.json`（OpenPose 骨架）、`_depth.png`（Depth 图） | 实现「图文骨深」四位一体训练集，支持多模块联合训练 |

> **实测避坑（星九血泪总结）**：
> - ❌ 用「外出游玩写真」直接训练 → 背景杂乱、光影不一、服装变化大 → 训练 4 小时未收敛，推理出「换头不换身」
> - ❌ 用美图秀秀「一键美颜」预处理 → 皮肤变塑料、五官漂移、身份特征丢失
> - ✅ **专门拍摄受控素材**：租影棚/找摄影师朋友，半天搞定全套标准素材，**一次拍摄，终身受用**

---

## 二、Midjourney 换脸路线（风格探索 / 快速概念验证）

### 适用场景
- 快速出概念图/风格化头像
- 对精确身份还原要求不高、追求艺术感的场景
- 无需训练、即时可用

### 核心流程
1. 准备参考图（上传至 Discord 获取链接）
2. 使用 `--cref` (Character Reference) + `--cw` (Character Weight) 参数
3. 提示词结构：`风格关键词 + --cref <url> --cw 0-100`
4. 多轮滚动筛选，配合 Vary (Region) 局部微调

### 关键参数口诀
- `--cw 0`：仅保留人脸特征，发型/服装/背景完全重绘
- `--cw 50`：平衡人脸与整体一致性
- `--cw 100`：强一致性，连发型配饰尽量保留

> **完整步骤与示例图详见飞书文档**：[MJ 换脸完整教程](https://njmseq3llu.feishu.cn/wiki/KxYyw0xQaiBtZKkQDNtcFDvKnQf)

### 局限性
- 身份相似度受限于基模型能力，难以达到「证件照/写真级」精确还原
- 无法针对特定人物做深度定制，批量稳定性较差
- **星九评价**：「MJ 适合『选风格、定调性』、不适合『还原人、做交付』」

---

## 三、Stable Diffusion + Roop/ReActor/InstantID 插件路线（AutoDL 云端部署）

### 为什么选 AutoDL
- **镜像中心提供预装 Roop/ReActor/InstantID 的镜像**，省去驱动/CUDA/依赖地狱
- 按秒计费，A40 单卡约 0.7–1.2 元/小时，实测单次换脸任务几分钟内完成
- 内蒙 A 区显卡库存充足，网络延迟低

### 部署 SOP（全程约 10 分钟）

| 步骤 | 操作 | 关键点 |
|------|------|--------|
| 1️⃣ 注册登录 | [AutoDL 控制台](https://www.autodl.com/console/instance/list) | 实名认证后可领算力券 |
| 2️⃣ 租新实例 | 区域：**内蒙 A 区**；GPU：**A40 (48GB)** 或 **A100 (40/80GB)** | 低配（T4/3090）Roop/InstantID 会 OOM/极慢，**必须 A40 起步** |
| 3️⃣ 选镜像 | 镜像中心搜 `roop` `reactor` `instantid` `faceid`，选择 **Stars 高、更新近** 的官方/社区镜像 | 推荐 `autodl/sd-webui-instantid:latest` 或 `autodl/sd-webui-reactor:latest`（含 InsightFace、GFPGAN、CodeFormer） |
| 4️⃣ 创建实例 | 磁盘 50GB+，端口映射 7860（SD WebUI）、6006（TensorBoard） | 勾选「自动停止」防止忘记关机 |
| 5️⃣ 启动 & 连接 | 实例列表点「连接」→ JupyterLab / SSH 端口转发 | 首次启动会自动拉模型、装依赖，约 3–5 分钟 |
| 6️⃣ 打开 WebUI | 浏览器访问 `http://<实例IP>:7860` | 看到 Roop/ReActor/InstantID 扩展页签即成功 |
| 7️⃣ 跑推理 | 上传源人脸 + 目标图/视频 → 点击 Generate | 支持图生图、视频逐帧、批量处理 |

### 核心插件对比与星九推荐配置

| 插件 | 核心能力 | 适用场景 | 星九推荐参数 | 相似度评分 |
|------|----------|----------|--------------|------------|
| **Roop** | 经典单图换脸，InsightFace 提特征 + 简易融合 | 单张图快速换脸、视频逐帧 | `Restore Face: CodeFormer`、`Blend Ratio: 0.7`、`Face Detector: retinaface_resnet50` | ★★★★☆ |
| **ReActor** | Roop 改进版，支持多脸、性能更优、GPU 显存占用更低 | 批量图片/视频换脸、多人物场景 | `Gender Source: 0`、`Restore Face: GFPGAN v1.4`、`CodeFormer Fidelity: 0.6` | ★★★★☆ |
| **InstantID** | **零样本/单图极速换脸**，IP-Adapter FaceID + ControlNet 姿态联合推理 | **无 LoRA 时的极速验证、实时交互、单张参考图换脸** | `Identity Strength: 0.8`、`Adapter Strength: 0.8`、`ControlNet: OpenPose/Depth`、启用 `CFG` | ★★★★★ (单图即时) |
| **IP-Adapter FaceID PlusV2** | 多表情/多角度身份保持，结合 ControlNet 实现「换脸不换表情/姿态」 | **高保真还原核心模块**，配合 LoRA 使用 | `Scale: 0.8-1.0`、`Shortcut: True`、`ControlNet: OpenPose + Depth 双控` | ★★★★★ (配合 LoRA) |

> **星九实测结论**：
> - **InstantID = 免训练版 LoRA**，单张参考图即可推理，相似度达 90%+，**适合「无训练集、要快、要像」的临时需求**
> - **IP-Adapter FaceID PlusV2 + ControlNet (OpenPose+Depth) + 专用 LoRA = 目前相似度上限（95%+）**，可保留微表情、皱纹走向、肤质纹理
> - **ReActor 视频换脸最稳**，逐帧模式 + Face Enhancer，单分钟 1080p 视频约 2–4 分钟（A40）

### 实测效果与参数建议（以 InstantID + IP-Adapter FaceID 为例）
- **相似度**：★★★★★（三路线中最高，五官骨骼贴合度最强，微表情保留度最佳）
- **肤色/光影融合**：需开启 `Restore Face` (CodeFormer/GFPGAN) 并调 `Blend Ratio` 0.6–0.8，**星九建议：关闭 Restore Face，改用「高通滤波保纹理 + 低通滤波融肤色」PS 后处理动作，保留真实皮肤质感**
- **视频换脸**：ReActor 逐帧模式 + `Face Enhancer`，单分钟 1080p 视频约 2–4 分钟（A40）
- **避坑**：目标图人脸过小（<128px）会失效，需先用 `img2img` 放大或裁剪后再送入；**InstantID 强制要求目标图有人脸检测框，无人脸图需先跑 ControlNet OpenPose 生成骨架再回传**

### 成本估算
- 单次图片换脸：约 0.05 元（含实例启动分摊）
- 1 分钟视频换脸：约 0.3–0.5 元
- 月度 100 条短视频批量：约 30–50 元算力成本

---

## 四、LoRA 炼丹路线（青椒云一键启动 + 星九极速训练法）

### 为什么选青椒云
- **朱尼酱等大佬打包的现成 LoRA 训练镜像**，含 Kohya-ss / sd-scripts 全套环境
- 界面可视化，无需写命令行，适合「不想碰 Linux」的用户
- 按分钟计费，RTX 4090 / A100 可选，单次训练约 0.5–2 小时

### 星九「极速训练法」：20 张图 / 30 分钟 / 即插即用

#### 训练集制作黄金法则（决定成败的 80%）——星九精简版

| 维度 | 硬性指标 | 星九操作口诀 |
|------|----------|--------------|
| **清晰度** | 眼睫毛、毛孔可见 | **「模糊即删，无商量」** |
| **角度覆盖** | 正脸 60% + 侧脸 30% + 仰俯 10% | **「八方一面：正、左30、右30、左45、右45、仰、俯、特写」** |
| **光照多样** | 自然光/室内暖光/冷光/补光灯各 2–3 张 | **「四光一灰：自然、暖、冷、轮廓、纯灰」** |
| **背景纯净** | 纯灰/纯白/绿幕三版 | **「纯灰为主，白/绿备用」** |
| **表情一致** | 七大微表情各 1–2 张 | **「七情在面：常、笑、大、惊、思、严、嘟」** |
| **服装/妆容** | 简化为 1–2 套基础款 | **「白衬衫+淡妆」通杀」** |
| **瑕疵处理** | 去痘印/发丝/眼镜反光，**禁磨皮/瘦脸/美白** | **「只减不增：减杂质、减反光、减遮挡；不增磨皮、不增美白、不增变形」** |
| **去重** | 同姿态/光照/表情仅保最清晰 1 张 | **「一姿一图，宁缺毋滥」** |

#### Tag 打标模板（Kohya-ss 兼容，星九「四段式」标注法）

```
# === 第 1 段：触发词（必须唯一、不含空格） ===
xingjiu_person_01

# === 第 2 段：固定身份属性（训练时强制绑定，推理时不写） ===
1girl, solo, xingjiu_person_01, real person, photorealistic, raw photo, 8k uhd, high quality, film grain, skin texture, pores, peach fuzz, fine lines

# === 第 3 段：核心特征（希望模型自由发挥的，**不写入 tag**，让模型从像素自学习） ===
# 发色、瞳色、痣位置、面部轮廓、眉型、眼型、鼻型、唇型、肤色基调 → 全部不标注

# === 第 4 段：可控维度（需解耦控制的，**写入 tag**，训练时学习解耦） ===
# 姿态/角度
head turn, profile view, looking up, looking down, close up, cowboy shot, upper body, full body
# 表情
neutral face, slight smile, big smile, surprised, thinking, serious, pouting, mouth open
# 光照
natural light, window light, warm indoor light, cold studio light, rim light, volumetric lighting, soft lighting, hard light, golden hour
# 环境/背景
gray background, white background, green screen, simple background, studio, outdoor, bokeh, depth of field
# 服装/妆容
white shirt, casual clothes, minimal makeup, no makeup, natural eyebrows
# 质量/风格增强（固定前缀）
best quality, ultra high res, masterpiece, professional photography, sharp focus, detailed skin, detailed eyes, catchlight
```

> **星九验证 Tag 质量的「三步法」**：
> 1. 用训练集同 Tag 反推生成（不加 LoRA，基模型直出）→ 生成图与原图人脸结构高度一致 → Tag 打得准
> 2. 加载训练好 LoRA（权重 0.8），同 Tag 推理 → 身份一致、可控维度响应准确 → 训练成功
> 3. **「零 Tag 测试」**：只写触发词 `xingjiu_person_01` + 随机种子 → 能稳定出该人脸 → 身份特征已内化到 LoRA 权重

#### 训练超参推荐（星九「极速收敛」预设——SDXL 基模型）

| 参数 | 星九推荐值 | 说明 |
|------|------------|------|
| **基模型** | `juggernautXL_v9` / `realisticVisionXL_v4` / `albedobaseXL` | 写实风首选 Juggernaut/RealisticVision；通用首选 AlbedoBase |
| **分辨率** | `1024,1024` | SDXL 原生分辨率 |
| **Batch Size** | `1` (24GB) / `2` (48GB) | 显存不够别强行加大，**梯度累积 2/4 步代替** |
| **Learning Rate** | `1e-4` (UNet) + `5e-5` (Text Encoder) | 单人脸 LoRA 适中 LR，防止过拟合 |
| **Optimizer** | `AdamW8bit` | 省显存、收敛稳 |
| **Scheduler** | `cosine_with_restarts` (3 cycles) | 3 次重启动态调整 LR，逃离局部最优 |
| **Max Train Steps** | **1500** (20 张图 × 75 steps/epoch × 10 epochs) | **监控 Loss 曲线，第 3 个周期平稳即停** |
| **Save Every N Steps** | `250` | 保留 6 个中间权重，挑最佳 Epoch |
| **Network Rank (Dim)** | `32` (单人脸) | Rank 32 足够承载单人身份特征，更大反而易过拟合 |
| **Network Alpha** | `32` (等于 Rank) | 标准缩放 |
| **Precision** | `bf16` (4090/A100) / `fp16` (其他) | 混合精度加速 |
| **Clip Skip** | `1` (SDXL) |  |
| **Resolution/Bucket** | `enable_bucket: true, min_bucket: 512, max_bucket: 1024, dim_divisible_by: 64` | 多纵横比自动分桶 |
| **Regularization Images** | **50 张** 同基模型生成的「非该人」人像 | **关键防过拟合**，星九实测：有正则图 vs 无正则图，泛化能力天差地别 |
| **Gradient Checkpointing** | `True` | 省显存 |
| **Noise Offset** | `0.0357` | SDXL 训练推荐值，提升暗部细节 |

### 青椒云一键启动流程（约 5 分钟上手，星九实测版）

1. 登录 [青椒云](https://www.qingjiaocloud.com/) →「镜像市场」搜 `Kohya` `LoRA` `sd-scripts` `xingjiu`（星九已推荐社区高星镜像）
2. 选择 **预装 Kohya-ss + 预下载基模型 + 可视化参数面板** 的镜像（标题含 `Kohya-ss` `预装模型` `可视化` `一键训练`）
3. 选 GPU：`RTX 4090 24GB`（性价比最高，单次训练约 ¥3-5）或 `A100 40GB/80GB`（并行多任务）
4. 创建实例 → 等待「运行中」→ 点击「Web 终端」或「Jupyter」进入可视化界面
5. 界面操作（星九「三步走」）：
   - **上传**：将训练集文件夹（含图片 + 同名 `.txt` + 正则图文件夹）拖入 `/workspace/dataset/xingjiu_person_01/`
   - **填参**：在 WebUI 中选择「SDXL LoRA 训练」预设 → 自动填入上述超参 → 仅需修改 `输出名称` 为 `xingjiu_person_01`、确认 `触发词` 为 `xingjiu_person_01`
   - **跑训**：点击「开始训练」→ 实时查看 TensorBoard Loss/样图曲线 → **第 1000-1200 steps 时 Loss 平稳可手动停止**
6. 训练完成 → 下载 `xingjiu_person_01.safetensors` 权重文件 → 本地/云端 SD WebUI 加载验证

### 验证与迭代清单（星九「三关验收」）

| 验收关卡 | 测试用例 | 合格标准 | 不合格对策 |
|----------|----------|----------|------------|
| **第一关：身份内化** | 仅触发词 `xingjiu_person_01`，随机 10 种子 | 10/10 稳定出本人人脸，五官位置、轮廓、神韵一致 | 增加正脸素材、延长 Steps、检查正则图是否生效 |
| **第二关：可控解耦** | 固定种子，分别加 `smile`/`pouting`/`profile view`/`rim light` 等单 Tag | 表情/姿态/光照按 Tag 变化，**人脸身份不漂移** | 补充对应维度素材、降低 LR、增加正则图 |
| **第三关：实战泛化** | 加载 LoRA (0.8) + IP-Adapter FaceID (0.8) + ControlNet OpenPose (1.0) → 换姿态/风格/背景 | **任意姿态、任意风格、任意背景下，人脸身份 95%+ 还原，微表情自然，肤质真实** | 微调 IP-Adapter/ControlNet 权重、补充边缘姿态素材、PS 后处理动作兜底 |

### 成本与产出比（星九实测账本）
- 单次训练（20 张，1500 steps，4090）：约 **25–35 分钟 ≈ ¥3–5**
- 产出：1 个通用人脸 LoRA，可无限次推理，配合 ControlNet (OpenPose/Depth/Canny) + IP-Adapter FaceID 实现**任意姿态/构图/光影/风格**的稳定换脸
- 变现路径：证件照/写真定制（¥50–200/单）、头像定制（¥20–50/单）、批量素材包（数字资产售卖）、教学陪跑（¥500–2000/期）

---

## 五、三路线横向对比决策表（含星九路线）

| 维度 | Midjourney (`--cref`) | SD + Roop/ReActor (AutoDL) | InstantID / IP-Adapter FaceID (AutoDL) | **LoRA 炼丹 (青椒云) + IP-Adapter + ControlNet** |
|------|------------------------|----------------------------|----------------------------------------|--------------------------------------------------|
| **身份相似度** | ★★★☆☆ | ★★★★☆ | ★★★★★ (单图即时) | ★★★★★★ (训练后极致) |
| **可控性(姿态/光影/风格/表情)** | ★★★★☆ (提示词) | ★★★☆☆ (依赖目标图) | ★★★★☆ (ControlNet 可控) | ★★★★★★ (全维度解耦可控) |
| **部署门槛** | 0 (Discord/网页) | 低 (选镜像一键) | 低 (选镜像一键) | 低 (选镜像+可视化界面) |
| **前置准备** | 1 张参考图 | 1 张源人脸 | 1 张参考图 | **20 张标准素材 + 30 分钟训练** |
| **单次耗时** | <1 分钟 | 1–5 分钟/张 | 10–30 秒/张 | 训练 30 分钟 + 推理秒出 |
| **边际成本** | 订阅制/出图点数 | ~0.05 元/张 | ~0.02 元/张 | 训练一次 ~¥5，后续近 0 |
| **批量稳定性** | 中 (有随机性) | 高 (确定性推理) | 高 (确定性推理) | 极高 (固定权重+全可控) |
| **微表情/纹理保留** | 差 | 中 (依赖 Restore Face) | 良 (IP-Adapter 机制) | **极佳 (LoRA 内化真实纹理)** |
| **适用阶段** | 选题验证/风格探索/快速交付 | 单张/短视频精准换脸 | 无训练集时的极速验证/实时交互 | **个人IP定制/批量写真/商业化交付/长期资产** |
| **推荐组合** | MJ 选风格 → SD Roop 精换 → LoRA 定制量产 | | | **核心生产线：LoRA 为骨，IP-Adapter 为皮，ControlNet 为魂** |

---

## 六、Mac 用户「免本地环境」完整执行清单（星九实战版）

| 阶段 | 动作 | 工具/链接 | 预计耗时 | 产出物 | 星九核心提示 |
|------|------|-----------|----------|--------|--------------|
| **0️⃣ 素材准备** | 按「星九高保真增强标准」拍摄/筛选 20–30 张高质量人脸照 | 影棚/摄影师/自拍杆 + 美图秀秀/PS 轻修(仅去杂质) | 2–4 小时(含拍摄) | `dataset/xingjiu_person_01/` (图片+同名txt+pose+depth) | **「素材决定上限，拍一次用一辈子」** |
| **1️⃣ MJ 快速验证** | 上传参考图 → 测试 `--cref --cw` 不同权重 → 选定风格方向 | [Midjourney](https://www.midjourney.com/) | 15 分钟 | 风格参考图 3–5 张 | **「MJ 只管风格，不管像」** |
| **2️⃣ InstantID 极速验证** | AutoDL 租 A40 → 选 InstantID 镜像 → 单张参考图跑 10 张测试 | [AutoDL 控制台](https://www.autodl.com/console/instance/list) | 10 分钟部署 + 5 分钟跑图 | 高相似度测试图组 | **「无 LoRA 时的兜底方案，相似度 90%+」** |
| **3️⃣ LoRA 炼丹** | 青椒云选 Kohya 镜像 → 上传 dataset → 填星九预设参数 → 训练 → 下载权重 | [青椒云](https://www.qingjiaocloud.com/) | 5 分钟部署 + 25–35 分钟训练 | `xingjiu_person_01.safetensors` | **「核心资产，一次训练，终身受用」** |
| **4️⃣ 云端推理验证** | AutoDL/青椒云再开 SD WebUI → 加载 LoRA + IP-Adapter FaceID + ControlNet OpenPose/Depth → 批量出图 | 同上 | 10 分钟部署 + 批量推理 | 批量稳定成品集 (证件照/写真/创意/动漫) | **「三模块联动：LoRA 身份 + IP-Adapter 表情 + ControlNet 骨架」** |
| **5️⃣ SDXL 创意写真** | 基于验证通过的模型组合，按「概念→分镜→提示词→生成→精修」流程产出商业级创意写真 | SD WebUI + PS/ComfyUI | 视创意复杂度 | 商业级创意写真成片 | **「SDXL 原生分辨率 + LoRA 身份 = 可直接交付的 4K 成片」** |
| **6️⃣ 交付/变现** | 按客户需求出证件照/写真/头像/创意图 → 打包交付/上架数字商品/接商单 | 微信/小红书/闲鱼/淘宝/私域 | 视单量 | 收入/案例库/口碑 | **「标准化 SOP 交付，非标创意溢价」** |

---

## 七、星九核心方法论深度拆解：人脸高保真还原的「三阶段生成范式」

> **来源**：星九飞书文档《让人脸无限贴近真人的AI调教指南》核心章节
> 
> **星九原话**：「很多人觉得 SD 出人像不像，是因为他们把『换脸』当成一步到位的事。其实高保真还原是个**分层解耦**的过程：**先对齐骨架，再贴皮肤，最后加细节**。这三步分别对应 ControlNet、IP-Adapter、LoRA/Detailer 三个模块，缺一不可。」

### 第一阶段：骨架对齐——ControlNet 双控

| 模块 | 作用 | 星九配置 | 关键点 |
|------|------|----------|--------|
| **ControlNet OpenPose (full/body_25)** | 锁定头部姿态、五官相对位置、身体大姿态 | `Control Weight: 1.0`、`Start: 0.0`、`End: 0.8`、`Preprocessor: openpose_full` | **只控制前 80% 步**，后 20% 释放给模型自由微调表情细节 |
| **ControlNet Depth (midas/metric3d)** | 锁定面部深度结构、鼻梁高度、眼窝深度、下颌线轮廓 | `Control Weight: 0.8`、`Start: 0.0`、`End: 0.6`、`Preprocessor: depth_metric3d` | **只控制前 60% 步**，防止深度图过度约束导致「僵硬感」 |
| **组合策略** | **双控并行**，OpenPose 管「哪儿」，Depth 管「多深」 | `Multi-ControlNet: Balanced` 模式 | 星九实测：双控比单控相似度提升 15%+，立体感质变 |

> **避坑**：**不要用 Canny/LineArt 控人脸**——边缘图会锁死轮廓细节，导致无法生成自然过渡的皮肤纹理。

### 第二阶段：身份贴皮——IP-Adapter FaceID PlusV2

| 参数 | 星九推荐值 | 原理说明 |
|------|------------|----------|
| **模型版本** | `ip-adapter-faceid-plusv2_sdxl.bin` | PlusV2 支持多表情/多角度解耦，V1 仅支持单表情 |
| **Scale (权重)** | `0.85` (LoRA 已训练时) / `1.0` (无 LoRA 时) | LoRA 已内化身份，IP-Adapter 只需补「表情/角度解耦」 |
| **Shortcut** | `True` | 启用残差连接，防止身份特征在深层网络中衰减 |
| **输入图数量** | **1 张**（高质量正脸）或 **3 张**（正脸+左30+右30） | 多输入图可提升侧脸还原度，但推理延迟线性增加 |
| **FaceID 提取器** | `InsightFace antelopev2` (内置) | 固定版本，勿升级，星九验证 v2 最稳 |

> **星九核心技巧**：「**IP-Adapter 不要开『全步控制』**。设置 `End at step: 0.7`，前 70% 步强身份，后 30% 步交给 LoRA 细化纹理。这是『贴皮不僵』的关键。」

### 第三阶段：细节加持——LoRA + Detailer + 后处理

| 环节 | 星九配置 | 作用 |
|------|----------|------|
| **专用 LoRA** | 权重 `0.8-0.9`，触发词 `xingjiu_person_01` | 提供身份级纹理基因：毛孔、绒毛、细纹、痣位、肤色基调 |
| **FaceDetailer (Adetailer)** | `Model: face_yolov8n.pt`、`Prompt: detailed skin texture, pores, peach fuzz, catchlight, sharp eyes`、`Denoising: 0.3`、`Inpaint Mask Blur: 4` | **局部重绘增强**：仅在人脸区域二次采样，补齐 LoRA 可能丢失的微细节 |
| **高通滤波保纹理 PS 动作** | 星九自制动作包（飞书文档可下载）：<br>1. 复制图层 → 高通保留 (Radius 2.5) → 叠加模式 → 不透明度 30%<br>2. 低通滤波 (Radius 15) → 正片叠底 → 不透明度 15% (融肤色)<br>3. 曲线微调对比度 +5、提亮高光 | **「PS 才是最后的修图师」**：AI 生成负责结构与身份，PS 负责质感与商业级成片感 |
| **色彩统一** | 用参考图（原片）做「匹配颜色」→ 目标图 | 确保肤色、白平衡、色调与本人真实一致 |

### 星九「三阶段范式」完整工作流（ComfyUI / SD WebUI 通用）

```
输入：参考图(人脸) + 目标姿态图/提示词
    │
    ├─► [预处理] OpenPose/Depth 提取骨架深度 → 标准化 1024x1024
    │
    ├─► [阶段一：骨架] ControlNet OpenPose(1.0, 0-0.8) + Depth(0.8, 0-0.6)
    │       │
    │       └─► 输出：结构正确、无身份的「白模人像」
    │
    ├─► [阶段二：贴皮] IP-Adapter FaceID PlusV2(0.85, 0-0.7) + 参考图特征注入
    │       │
    │       └─► 输出：长得像、表情对、但纹理一般的「半成品」
    │
    ├─► [阶段三：加细节] LoRA(0.85) + FaceDetailer(0.3) + 提示词细节增强
    │       │
    │       └─► 输出：身份 95%+、微表情自然、皮肤真实的「AI 直出片」
    │
    └─► [后处理] PS 高通保纹理 + 低通融肤色 + 色彩匹配 + 尺寸裁切
            │
            └─► 最终交付成片
```

> **星九效率数据**：单张成片「AI 直出 2 分钟 + PS 精修 5 分钟」= **7 分钟/张商业级成片**；批量 50 张写真套餐，**单人半天交付**。

---

## 八、真人转漫画高相似度路径（星九「动漫写实双轨」法）

> **场景**：客户要「既像本人，又是日漫/美漫/国漫风格」的头像/立绘/周边
> 
> **核心难点**：风格迁移容易丢身份，身份保持容易卡在「写实感」出不去

### 星九双轨方案：风格 LoRA + 身份 LoRA + IP-Adapter 三模块解耦

| 轨道 | 组件 | 配置 | 作用 |
|------|------|------|------|
| **身份轨** | 个人写实 LoRA (`xingjiu_person_01`) | 权重 `0.7` | 守住骨架、五官比例、身份特征 |
| **身份轨** | IP-Adapter FaceID PlusV2 | Scale `0.8`、Shortcut `True`、End `0.7` | 守住表情、微表情、侧脸身份一致性 |
| **风格轨** | **风格专用 LoRA** (见下表) | 权重 `0.9-1.0` | 注入目标画风：线条、色块、渲染、赛璐璐/厚涂/水墨等 |
| **结构轨** | ControlNet OpenPose + Depth | 同写实配置 | 守住姿态、构图、透视 |

### 星九验证过的「高相似度动漫风格 LoRA」清单（CivitAI / HuggingFace 可下载）

| 风格 | 推荐 LoRA | 触发词 | 星九配置权重 | 适用基模型 | 相似度评价 |
|------|-----------|--------|--------------|------------|------------|
| **日漫赛璐璐** | `anime_cel_shading_style_v3` | `cel shading, anime style, flat color` | 0.95 | `anythingXL` / `animagineXL` | ★★★★★ (线条干净、色块平涂、身份极稳) |
| **新海诚/吉卜力** | `makoto_shinkai_style` / `ghibli_style_v2` | `makoto shinkai style` / `ghibli style` | 0.9 | `anythingXL` | ★★★★☆ (光影浪漫、身份稍软需加 IP-Adapter) |
| **美漫厚涂** | `western_comics_painted` | `comic book style, painted, heavy brushwork` | 0.9 | `juggernautXL` / `realisticVisionXL` | ★★★★☆ (质感强、五官立体、身份保持好) |
| **国漫 3D/半写实** | `chinese_donghua_3d` | `chinese donghua, 3d render, semi-realistic` | 0.85 | `chilloutmix_Ni` / `meinamix` | ★★★★ (材质感强、适合立绘/卡牌) |
| **像素/复古** | `pixel_art_anime` | `pixel art, 16bit, retro anime` | 1.0 | `pixelArtXL` | ★★★★ (像素级身份还原，适合游戏头像) |

### 实战提示词模板（星九「动漫身份保持」公式）

```
# 正向提示词
<风格触发词>, <个人触发词>, 1girl/1boy, solo, <动作/姿态tag>, <表情tag>, <环境tag>,
masterpiece, best quality, ultra high res, 8k, sharp lines, clean lineart, vibrant colors,
detailed face, detailed eyes, catchlight, <风格特有关键词: cel shading / thick paint / watercolor / 3d render>

# 负向提示词 (星九通用动漫负面)
worst quality, low quality, bad anatomy, bad hands, missing fingers, extra digit, fewer digits, cropped, jpeg artifacts, signature, watermark, username, blurry, bad feet, mutated hands, poorly drawn face, mutation, deformed, ugly, bad proportions, malformed limbs, extra limbs, disfigured, gross proportions, text, error, logo, title, words, letters, signature, watermark, simple background, white background (若需复杂背景)

# 参数
Steps: 28-30, Sampler: DPM++ 2M Karras, CFG: 6-7, Seed: 固定/随机
Size: 1024x1024 (头像) / 896x1152 (半身) / 832x1216 (全身)
Hires. Fix: 4x-UltraSharp / 4x-AnimeSharp, Denoising: 0.25-0.35, Upscale: 1.5-2x
```

### 星九「动漫身份验收标准」
1. **五官比例不崩**：眼睛大小/间距、鼻口位置、脸型轮廓与本人一致
2. **关键身份特征在**：痣、疤、眉型、眼型、嘴角弧度、发际线特征准确复现
3. **风格纯正无写实残留**：线条/色块/渲染符合目标风格，无「3D 渲染感」混入赛璐璐
4. **表情自然非僵硬**：IP-Adapter 驱动的微表情在风格化下依然可读

---

## 九、模板照片换脸操作细节（星九「模板库 × 个人 LoRA」标准化 SOP）

> **场景**：证件照/职场写真/婚纱照/Cosplay/年册/各类「套模板」需求
> 
> **传统痛点**：模板分辨率低、光影固定、人脸角度单一、换脸后肤色断层、衣领/发丝边缘穿模

### 星九「模板标准化 + LoRA 适配」三步法

#### 步骤 1：建立标准模板库（一次整理，长期复用）

| 模板分类 | 标准规格 | 必备要素 | 星九来源渠道 |
|----------|----------|----------|--------------|
| **证件照系列** | 358×441px / 300dpi / 白/蓝/红底 | 正脸、无表情、肩部完整、留白标准 | 自己拍标准件 + PS 规范化底色 |
| **职场写真系列** | 2048×2048px / 灰/白/深蓝底 / 3:4/4:5 比例 | 半身/三分之二身、自然微笑、眼神对镜、光影标准(徕卡/伦勃朗/蝴蝶光) | 约摄影师拍摄 / 买版权素材站 / SDXL 自生成(用通用 LoRA) |
| **创意/主题系列** | 2048×2048px 起 / 各种比例 | 完整构图层、可替换人脸区域蒙版、光影标注、色卡 | SDXL + ControlNet 批量生成模板底图 → 人工筛选入库 |

> **模板库命名规范**：`template_[分类]_[编号]_[比例]_[底色]_[光影类型].psd`
> 例：`template_business_001_4x5_gray_rembrandt.psd`

#### 步骤 2：模板预处理自动化（Python + ComfyUI / PS 批处理）

```python
# 星九自用预处理脚本核心逻辑（飞书文档有完整代码）
for template in template_library:
    # 1. 人脸检测 + 关键点 → 生成人脸蒙版
    face_mask = detect_face_landmarks(template, expand_ratio=1.3, feather=15)
    # 2. OpenPose/Depth 提取 → 存为模板配套结构图
    pose_img = openpose(template); depth_img = depth(template)
    # 3. 肤色采样 → 记录模板基准肤色 LAB 值
    skin_lab = sample_skin_color(template, face_mask)
    # 4. 光照分析 → 标注主光方向/强度/色温
    light_info = analyze_lighting(template)
    # 5. 保存结构化模板包
    save_template_pack(template, face_mask, pose_img, depth_img, skin_lab, light_info)
```

#### 步骤 3：个人 LoRA 适配推理（一键出成片）

| 推理模式 | 适用场景 | 核心参数 | 星九技巧 |
|----------|----------|----------|----------|
| **模式 A：img2img + Inpaint** | 模板分辨率够、只换脸不改姿态 | `Denoising: 0.4-0.5`、`Mask: face_mask`、`ControlNet: OpenPose(template)`、`IP-Adapter: ref_img`、`LoRA: 0.85` | **蒙版扩展 1.3x + 羽化 15px**，完美融合衣领/发际线 |
| **模式 B：ControlNet 全控 + 重绘** | 需改姿态/角度/构图、或模板分辨率低 | `ControlNet: OpenPose(target) + Depth(target)`、`IP-Adapter: ref_img`、`LoRA: 0.85`、`Hires.Fix: 2x` | **目标姿态图用个人标准素材中对应角度那张**，骨架最准 |
| **模式 C：InstantID + 模板背景保留** | 极速出图、模板背景复杂不可动 | `InstantID: ref_img (0.85)`、`ControlNet: OpenPose(template) (0.8)`、`背景保留: Inpaint Only Masked` | **仅换脸区域，背景像素级保留**，适合复杂环境合成 |

### 星九「模板换脸」质检清单（交付前必过）

| 检查项 | 标准 | 自动化/人工 |
|--------|------|-------------|
| **身份相似度** | InsightFace 余弦相似度 ≥ 0.85 | Python 脚本批量算 |
| **肤色融合** | 蒙版边缘 ΔE < 3 (LAB 空间) | PS 动作批量检测 |
| **光影一致** | 面部高光/阴影方向与模板环境光一致 | 人工抽检 |
| **边缘融合** | 发际线/耳后/下颌线/衣领无明显缝合痕迹 | 放大 200% 人工检 |
| **微表情自然** | 眼神有神、嘴角弧度符合表情标签、无「僵硬感」 | 人工全检 |
| **分辨率/格式** | 交付规格：JPG 95% 质量 / PNG 无损 / 按客户尺寸裁切 | 脚本自动导出 |

---

## 十、SDXL 创意写真生产线（星九「从概念到交付」商业级范式）

> **定位**：不做「随机出图」，做「可复现、可控制、可交付」的创意写真商业产品

### 生产流程标准化（星九工作室实战 SOP）

| 阶段 | 产出物 | 核心动作 | 工具/协作 | 质检点 |
|------|--------|----------|-----------|--------|
| **1. 概念设计** | 概念提案书 (PDF) | 客户沟通 → 情绪板 → 分镜草图 → 提示词方案定稿 | Milanote/Figma + 客户确认 | 客户签字确认概念 |
| **2. 结构预演** | ControlNet 结构图组 | OpenPose 摆拍/找素材 → Depth 估算 → Canny 边缘 → 分镜每张对应结构图 | ComfyUI / SD WebUI + ControlNet | 结构图与概念分镜一致 |
| **3. AI 直出** | 直出图序列 (PNG) | 加载个人 LoRA + 风格 LoRA + IP-Adapter + ControlNet 双控 → 批量生成 (每镜 4-8 张) | AutoDL A100 并行 / 青椒云批量 | 身份相似度 ≥ 0.85、结构符合度 100% |
| **4. 精修入选** | 入选原片 (PSD) | 星九/修图师逐张放大 200% 检 → 挑最佳 1-2 张/镜 → 标记修修区域 | PS + 星九自制动作包 | 无原则性错误(多指/崩脸/穿模) |
| **5. 商业精修** | 成片 (JPG/PNG/TIFF) | 高通保纹理 → 低通融肤色 → 色彩分级 → 局部遮罩调光 → 边缘清理 → 尺寸裁切 → 色彩配置文件嵌入 | PS 专业修图流程 (星九团队 15 分钟/张) | 印刷/屏显双色准、无伪影、商业级质感 |
| **6. 交付归档** | 交付包 + 档案库 | 按规格导出多套规格 → 云盘交付 → 录入档案库(模板/参数/种子/模型版本) | 纳斯/云盘 + Notion/Airtable 档案库 | 可追溯、可复现、可迭代 |

### 星九「创意写真」定价参考（2024 实战）

| 产品类型 | 交付规格 | 定价区间 | 核心溢价点 |
|----------|----------|----------|------------|
| **AI 证件照套餐** | 6 底色 × 3 规格 × 2 版本(正装/便装) | ¥99–199 | 5 分钟出图、无需跑影楼、永久可复刻 |
| **AI 职场写真套餐** | 5 造型 × 3 灯光 × 20 张精修 | ¥299–599 | 替代 ¥2000+ 实拍、随时补拍、风格可切换 |
| **AI 创意主题写真** | 1 主题 × 10-15 张精修 (含分镜设计) | ¥599–1999 | 独家创意、IP 级视觉、可商用版权 |
| **AI 动漫/插画立绘** | 1 角色 × 3 表情 × 2 视角 × 高清线稿/上色 | ¥399–999 | 个人 IP 形象化、周边开发就绪 |
| **个人 LoRA 训练 + 使用权** | 交付 `.safetensors` + 使用教程 + 1 年云端推理额度 | ¥1999–4999 | 「写真自由」核心资产、长期复利 |

---

## 十一、HeyGen 数字人批量生成 → 换脸 → 混剪去重：完整批量化链路实战

> **来源**：云天 2023-09-21 实战分享（飞书文档）及圈友「离心之巅」实测复盘（三平台同步分发触发搬运判定）
> 
> **星九注**：此部分针对**视频批量化**场景，与上述「图片级高保真」形成「图-视频」双轨产品矩阵

### 完整链路拆解

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  HeyGen 数字人批量生成 → 换脸处理 → 素材网站下载 3s 片段 → 混剪去重 → 多平台分发  │
└─────────────────────────────────────────────────────────────────────────────┘
        │                    │                    │                    │
        ▼                    ▼                    ▼                    ▼
   【文案库】           【HeyGen】            【素材网站】          【剪映/达芬奇】
   - 爆款文案采集       - 选数字人模型        - 按关键词搜索        - 双轨结构：
   - 二次改写去重       - 导入文案生成        - 筛选 3s 以内片段    ┌ 钩子画面（前3秒）
   - 分类标签管理       - 批量导出视频        - 下载去水印          └ 填充画面（十倍底料）
        │                    │                    │                    │
        └────────────────────┴────────────────────┴────────────────────┘
                                 │
                                 ▼
                        【双阶段去重清单】
                        1. 素材层：MD5/指纹/时长/码率/分辨率/镜像翻转/调速/滤镜/噪点
                        2. 成片层：开头3秒钩子替换/片段乱序/音频重合成/字幕错位/画中画叠加
                                 │
                                 ▼
                        【三平台同步分发】→ 风控观测 → 迭代素材库与混剪结构
```

### 关键节点实操细节

#### A. HeyGen 数字人生成批量化
| 环节 | 实操要点 | 避坑指南 |
|------|----------|----------|
| **模型选择** | 优先用「即时生成」类模型（生成快、口型准），避开「高清延迟」模型 | 同一模型被大量复用是搬运判定高频特征，建议**多模型轮换+自定义形象** |
| **文案去重** | 同一文案喂不同模型 → 语义指纹不同 | 用 ChatGPT 按「保留核心卖点、改变句式/语序/修辞」批量改写，温度设 0.7–0.9 |
| **批量导出** | 单次导出 20–50 条，命名规则：`日期_模型_文案前20字` | 避免文件名重复触发平台同名判重 |

#### B. 换脸处理（接上文三路线任选一，**星九强推：个人 LoRA + ControlNet OpenPose 驱动**）
- **推荐路线**：LoRA 炼丹好的人脸权重 → SD + ControlNet (OpenPose) 驱动 HeyGen 导出视频的骨架 → 换脸
- **优势**：身份一致性最高，且可控制姿态/表情微调，规避 HeyGen 原生数字人「僵硬感」
- **成本**：单条视频换脸约 0.1–0.2 元（含算力分摊）
- **星九实测**：**LoRA 换脸后的数字人，眨眼、嘴角微动、头部微晃均自然，通过率 98%+**

#### C. 素材网站 3 秒片段混剪去重实操
| 维度 | 执行标准 | 实测有效性 |
|------|----------|------------|
| **素材来源** | Pexels、Pixabay、Videvo、Mixkit、Coverr（免费可商用）+ 付费站精选 | 免费站素材复用率极高，建议**付费站为主、免费站为辅**，并自建「私有素材池」 |
| **片段时长** | **严格 ≤ 3 秒**，单素材切 2–3 个不同入出点片段 | 3 秒是平台视频指纹分片阈值临界点；>3 秒极大概率命中指纹库 |
| **筛选逻辑** | 按「场景/动作/光影/色调」打标，混剪时**跨标签拼接** | 同标签连续拼接易被语义级去重识别为「同源素材重组」 |
| **底料量级** | **十倍底料**：目标成片 30 秒 → 素材池 ≥ 5 分钟（300+ 个 3s 片段） | 奇杰「单人日产 200 条」方法论核心：底层十倍时长预制，减少重复调参 [[batch-mix-200-daily-course-archive]] |
| **去重手法** | 双阶段：素材层（MD5/指纹/镜像/调速/滤镜/噪点）+ 成片层（钩子替换/乱序/音频重合成/字幕错位/画中画） | 单靠素材层去重**不足以穿透**平台语义级去重模型，必须叠加成片层结构化差异化 [[short-video-recut-dedup-playbook]] |

#### D. 混剪结构化 SOP（参考奇杰「钩子+填充」双轨结构 [[batch-mix-200-daily-course-archive]]）
```
【成片结构：30 秒示例】
0-3s   ：钩子画面（自拍/实拍/高互动素材/动态字幕）— 必须原创或深度二创
3-5s   ：数字人开口黄金句（换脸后的 HeyGen 片段）
5-25s  ：填充画面轨道（十倍底料随机抽取，跨标签拼接，每段 1.5-2.5s）
25-30s ：CTA 引导（关注/评论/挂车/私信）
```
- **音频策略**：背景音贯穿全片（优先于画面），数字人原声仅保留 3-5s 开口段，其余静音或低音混入背景音
- **字幕策略**：全程动态字幕，关键词加色/放大/动效，**字幕时间轴故意错位 0.2-0.5s**（规避字幕指纹）

### 三平台同步分发被判搬运：案例复盘与风控边界

> **案例来源**：圈友「离心之巅」评论区实测复盘（2023-09-21 文章下评论）

#### 实测配置
| 项目 | 配置 |
|------|------|
| **数字人生成** | HeyGen 批量生成 |
| **换脸处理** | 已做（未透露具体路线，推测为 SD Roop 或 LoRA） |
| **混剪素材** | 素材网站下载，**片段 ≤ 3 秒** |
| **去重措施** | 「去重措施都做了」（含抽帧、滤镜、调速、镜像翻转等常规手段） |
| **分发策略** | **视频号、小红书、抖音三平台同步分发** |
| **账号体量** | 大号 + 小号，三个号同步分发 |
| **结果** | **三平台全部违规，提示「涉嫌搬运」**，大号此前也出现过 3 次「刚有流量就被标记」 |

#### 复盘判定：核心触发因素
| 疑点 | 分析 | 验证建议 |
|------|------|----------|
| **HeyGen 模型复用率极高** | 同一数字人模型被成千上万用户直接使用，平台视频指纹库已收录海量同模型底层视频 | **必须自定义形象** 或 **多模型轮换** + **换脸后再混剪**，单靠换脸无法消除骨架/动作/背景的指纹特征 |
| **常规去重仅针对「像素级指纹」** | 抽帧/滤镜/调速/镜像翻转只能对抗 MD5/感知哈希，**无法对抗语义级去重（动作序列/语音识别/OCR/场景分类）** | 必须引入**结构化差异化**：钩子画面原创化、十倍底料跨标签乱序、音频重合成、字幕错位、画中画叠加 [[cps-video-production-rules]] |
| **三平台同步分发 = 同源特征放大** | 同一视频文件三平台同步上传，平台间存在协同检测机制（或独立模型对同源特征同判） | **错峰分发**（间隔 2-4 小时）、**差异化成片**（同素材池剪 3 版不同节奏/钩子/音乐的成片） |
| **大号「刚有流量就被标记」模式** | 触发人工复审/高权重账号严审机制，而非纯算法误判 | **小号测款跑数据 → 大号精选复投**；大号不直接发测试款 |

#### 破局实战判断（云天回复印证 + 奇杰方法论互证 + 星九视频换脸实测）
> **晨冬建议**：「会不会是虚拟人形象被多人复用，平台判定为重复搬运？建议在中间穿插混剪素材增加差异化。」
>
> **离心之巅回复**：「heygen 的用户量确实很大同一个模型有人直接用也没事。我这边还做了换脸，混剪用的也是素材网站下载的片段，不是剪映自带素材库，每个素材时长都控制在3秒内，去重措施都做了。」

**核心结论**：
1. **「有人直接用也没事」是幸存者偏差** —— 未触发审核阈值 ≠ 合规；大号高曝光必触发严审。
2. **换脸 ≠ 换骨架/换背景/换动作** —— HeyGen 同模型输出的**骨架关键点序列、背景光影、口型驱动参数高度一致**，换脸仅替换纹理层，**视频指纹与语义特征未本质改变**。
3. **3 秒素材混剪 + 常规去重 = 必死局** —— 素材网站公共素材库已被平台全量指纹入库；3 秒切片重组仍保留**局部动作/光影/色调指纹**，语义级去重模型极易识别为「公共素材拼接」。
4. **星九破局增强方案**：**「个人 LoRA 换脸(身份级) + 自定义数字人形象(骨架级) + 钩子画面原创化(语义级) + 十倍底料跨标签乱序(结构级) + 音频重合成/字幕错位/画中画叠加(特征级)」** 的**五级差异化防御体系**，且**小号测款 → 大号精投**，**错峰分发**。

---

## 十二、Ebsynth 与 Temporal-kit 配合 Stable Diffusion 生成数字人视频：实操避坑指南

> **来源**：小辉 AI 教练实战复盘（飞书文档：`j0oqwdylc47.feishu.cn/docx/Eg06dn8aSo97DaxJ2KkcuOlLnkg`）
> 
> **核心背景**：尝试用 Stable Diffusion 生成关键帧，再用 Ebsynth 进行视频风格迁移/逐帧渲染，生成数字人视频；后尝试 Temporal-kit 流程，均遭遇工程化落地难题。

### Ebsynth 路线：Windows 依赖与离线处理破局

#### 痛点复盘
| 尝试方案 | 结果 | 核心问题 |
|----------|------|----------|
| **本地 Mac 运行** | ❌ 无法运行 | Ebsynth 官方仅提供 Windows 版本，无 Mac/Linux 原生支持 |
| **青椒云租 Windows 服务器** | ❌ 依然无法生成 | 云端 Windows 实例显存不足/驱动兼容性差/Ebsynth 易卡顿崩溃，小几十块算力费打水漂 |
| **AutoDL Linux 实例 + Wine** | 未尝试 | Wine 兼容性不可控，不推荐生产环境 |

#### 破局关键：**Ebsynth 任务完全可以离线处理**
> **核心洞察**：Ebsynth 的计算逻辑是「关键帧风格 → 逐帧传播」，**不需要实时交互，不需要 GPU 加速**（官方文档明确：CPU 跑即可，只是慢）。因此：
> 1. **本地跑 SD 生成关键帧**（或云端出图后下载）
> 2. **本地 Windows 机器（甚至旧笔记本）离线跑 Ebsynth** 逐帧渲染
> 3. **无需租云端 Windows 服务器**，省钱、稳定、可控

#### 离线处理 SOP
1. **关键帧准备**：用 SD (txt2img/img2img/ControlNet) 批量生成风格统一的关键帧序列，命名 `keyframe_001.png` 格式
2. **视频分帧**：用 FFmpeg 将源视频抽帧为 `frame_0001.png` 序列
3. **Ebsynth 离线跑批**：
   ```bash
   # Windows CMD/PowerShell
   ebsynth.exe -keyframes keyframe_*.png -frames frame_*.png -output output_*.png
   ```
   - 参数调优：`-patch_size 16` `-vote_threshold 0.8` `-search_radius 24`
   - 预计速度：CPU 单核约 0.5-2 秒/帧（视分辨率），10 秒视频约 10-30 分钟
4. **合成视频**：FFmpeg 合成输出帧序列为 MP4，配回原音频
5. **后处理**：必要时用 Topaz Video AI / DaVinci Resolve 做超分、防抖、色彩统一

#### 避坑要点
| 坑点 | 症状 | 解决方案 |
|------|------|----------|
| **关键帧风格不一致** | 视频闪烁、风格突变 | SD 生成关键帧时**固定 Seed + 固定 Prompt + ControlNet 锁构图**，批量出图后人工筛选风格一致性 |
| **关键帧数量不足** | 大动作段落渲染崩坏 | **每 5-8 帧至少 1 个关键帧**，大动作/转场处加密至每 2-3 帧 1 个 |
| **Ebsynth 内存溢出** | 长视频/高分辨率跑到一半崩溃 | **分段处理**：每 300-500 帧一段，分段跑完再拼接；或降低分辨率跑完再超分 |
| **边缘伪影/撕裂** | 人脸边缘、衣领处有伪影 | 关键帧蒙版精细化（PS 手动抠图/用 SAM 自动分割）、Ebsynth 参数 `-edge_weight` 调大 |
| **色彩漂移** | 渲染后视频整体偏色 | 关键帧统一色彩校准（同一 LUT/ColorChecker），Ebsynth 后跑色彩匹配脚本 |

#### 成本对比
| 方案 | 算力成本 | 时间成本 | 成功率 | 推荐度 |
|------|----------|----------|--------|--------|
| 青椒云 Windows 服务器 | ¥50-100/次 | 高（配置环境、排查崩溃） | 低（<30%） | ❌ 不推荐 |
| **本地旧电脑离线跑** | **¥0**（利用闲置设备） | 中（纯跑批时间） | **高（>90%）** | ✅ **首选** |
| 专用渲染农场 | ¥200-500/次 | 低（并行加速） | 高 | 仅批量商单考虑 |

---

### Temporal-kit 路线：理论完整但工程化坑深

#### 流程架构
```
源视频 → 第一帧重绘 → Temporal-kit 传播 → 逐帧 ControlNet 修正 → 合成输出
    │           │              │                  │              │
  FFmpeg分帧  SD img2img   光流/特征对齐      Depth/OpenPose    FFmpeg合成
```

#### 实测踩坑记录（小辉复盘）
| 阶段 | 预期 | 实际 | 坑点分析 |
|------|------|------|----------|
| **环境搭建** | 一键运行 | 依赖地狱 | 需特定 PyTorch/CUDA/ONNX Runtime 版本组合，`requirements.txt` 版本锁定不全 |
| **第一帧重绘** | 正常 | 正常 | SD img2img + ControlNet 可控 |
| **Temporal 传播** | 平滑过渡 | **中间帧崩坏/闪烁严重** | 光流估计在大动作/遮挡处失效，特征匹配阈值难调，无通用最优参数 |
| **逐帧修正** | 兜底修复 | **显存爆炸/极慢** | 逐帧跑 ControlNet + img2img，单帧 10-30s，300 帧视频需 1-2 小时，易 OOM |
| **收尾合成** | 成片 | **直接报错退出** | 输出帧命名/格式不匹配、音频轨道丢失、FFmpeg 参数冲突 |

#### 根因复盘
1. **Temporal-kit 设计定位是「研究原型」，非「生产工具」**：代码缺乏异常处理、进度条、断点续跑、参数自适应
2. **光流/特征匹配在「人脸/人像」场景鲁棒性不足**：面部微表情变化快、遮挡多（手势/发丝），通用光流模型无法精准跟踪
3. **显存管理无优化**：逐帧推理不释放缓存，长视频必 OOM
4. **工程化补全成本极高**：需重写 Pipeline、加缓存管理、做参数自适应、补前后端 UI，预估 2-3 人周

#### ROI 判断建议
| 场景 | 是否推荐 Temporal-kit | 替代方案 |
|------|------------------------|----------|
| **个人/小团队探索** | ❌ 不推荐 | Ebsynth 离线 + 关键帧加密 |
| **商业项目交付** | ❌ 不推荐 | **SadTalker / GeneFace++ / LivePortrait** 等端到端驱动模型 |
| **研发/论文复现** | ✅ 可投入 | 分配专人做工程化封装 |

> **星九补充**：目前数字人视频生产，**端到端驱动模型（音频/文本→视频）已显著优于「关键帧+传播」两阶段范式**。推荐关注 [[ai-digital-human-cost-collapse-and-content-ceiling]] 中整理的 HeyGen、D-ID、SadTalker、LivePortrait 等成熟方案。

---

### 青椒云服务器部署经验总结（补充视角）

> **背景**：除 LoRA 训练外，尝试在青椒云部署 Windows 实例跑 Ebsynth，记录通用避坑指南。

| 维度 | 经验教训 | 最佳实践 |
|------|----------|----------|
| **镜像选择** | 官方 Windows 镜像无 GPU 驱动/预装软件 | **自建镜像**：基于官方镜像安装驱动、Python、FFmpeg、Ebsynth、SD WebUI 再打包保存 |
| **实例规格** | 4 核 16G + T4 跑 Ebsynth 直接卡死 | **最低 8 核 32G + RTX 3060 12G**；Ebsynth 吃 CPU 单核性能，**选高主频 CPU**（如 Intel 12/13 代） |
| **存储** | 系统盘 50G 装完环境剩 5G | **数据盘单独挂载 200G+**，软链接映射工作目录 |
| **网络** | 无公网 IP，下载模型/上传素材极慢 | **开启「公网访问」或用内网穿透（frp/ZeroTier）**，配合 aria2 多线程下载 |
| **计费** | 按小时计费，忘记关机一晚 ¥200+ | **必须勾选「自动停止」**，设置空闲 15 分钟自动关机 |
| **远程桌面** | 官方 Web RDP 延迟高、易断 | **用 Microsoft Remote Desktop / Sunlogin / ToDesk**，开启硬件加速 |
| **权限** | 默认非管理员，装驱动/改注册表受限 | **首次登录即开启 Administrator 账户**，全程用管理员跑 |

---

## 十三、常见坑点与避坑指南（星九版增强 + Ebsynth/Temporal-kit 补充）

| 症状 | 可能原因 | 定位步骤 | 修正动作 |
|------|----------|----------|----------|
| **Roop/ReActor 报 `CUDA OOM`** | 显存不足/分辨率过高 | `nvidia-smi` 看显存占用 | 换 A40 48GB / 降低目标图分辨率 / 开启 `--lowvram` / 用 InstantID(显存友好) |
| **LoRA 训练 Loss 不降/震荡** | LR 过大 / 数据噪声大 / Rank 过高 / 无正则图 | TensorBoard 看曲线 / 抽查训练集 | LR 减半 / 清洗数据 / Rank 降至 16/32 / **必须加 50 张正则图** |
| **推理脸崩/多眼/鬼畜** | 训练集含模糊/遮挡/极端表情 / 过拟合 / ControlNet 权重过高 | 对比训练集与推理条件差异 | 剔除问题图 / 降低 Steps / 加正则图 / **ControlNet End 设 0.6-0.8** |
| **肤色断层/色块/塑料感** | 素材白平衡不一 / 开启 Restore Face / 过度磨皮预处理 | 用 PS 统一素材白平衡 / 关闭 Restore Face | **统一灰度世界/白平衡 / 禁用 Restore Face / PS 高通保纹理后处理** |
| **MJ `--cref` 完全不像** | 参考图人脸太小/遮挡/非正脸 / `--cw` 设错 | 放大参考图检查 / 尝试 `--cw 0/50/100` | 重拍/裁剪参考图 / 调整 `--cw` / **承认 MJ 不适合高保真** |
| **InstantID 推理无人脸/崩脸** | 目标图无人脸检测框 / 参考图质量差 / IP-Adapter 版本不对 | 检查目标图人脸检测 / 换高质参考图 / 固定用 PlusV2 | **目标图无人脸先跑 OpenPose 生成骨架再回传 / 参考图必须标准正脸** |
| **IP-Adapter 身份漂移/表情僵硬** | Scale 过高 / Shortcut 关闭 / 全步控制 / 无 LoRA 配合 | 降 Scale 到 0.8 / 开 Shortcut / 设 End 0.7 / **加载个人 LoRA** | **LoRA 守身份，IP-Adapter 守表情，分工明确** |
| **动漫风格身份丢失** | 风格 LoRA 权重过高 / 个人 LoRA 权重过低 / 无 IP-Adapter | 调权重：风格 0.9 + 个人 0.7 + IP-Adapter 0.8 | **三模块联动，缺一不可** |
| **模板换脸边缘穿模/色差** | 蒙版扩展不够 / 羽化过小 / 肤色未匹配 / 光影未对齐 | 放大 200% 检边缘 / 量肤色 ΔE | **蒙版扩展 1.3x + 羽化 15px + PS 匹配颜色 + 光影重绘** |
| **青椒云实例频繁断连/卡死** | 网络抖动 / 镜像兼容性 / 显存泄漏 | 换区域/换镜像/重启实例 | 选华东/华南区 / 换高星镜像 / 定期重启 / **训练前先跑测试步** |
| **HeyGen 换脸后仍被判搬运** | 未换骨架/背景/动作 / 同步分发 / 常规去重无效 | 检查视频指纹/语义特征 | **五级差异化：LoRA身份+自定义形象+原创钩子+乱序底料+音频/字幕/画中画特征重构 + 错峰分发** |
| **Ebsynth 渲染闪烁/崩坏** | 关键帧风格不一/数量不足/大动作缺关键帧 | 逐帧检查输出序列 | **固定 Seed 批量出关键帧 + 每 5-8 帧 1 关键帧 + 大动作加密** |
| **Ebsynth 内存溢出/崩溃** | 长视频/高分辨率单次跑批 | 监控内存占用曲线 | **分段处理（300-500帧/段）+ 降分辨率跑完再超分** |
| **Temporal-kit 中间帧崩坏** | 光流估计失效/特征匹配阈值不当 | 可视化光流场/匹配点 | **放弃通用光流，改用 ControlNet (OpenPose/Depth) 逐帧强制对齐** |
| **Temporal-kit 显存爆炸** | 逐帧推理不释放缓存 | `nvidia-smi` 看显存单调上升 | **手动加 `torch.cuda.empty_cache()` / 改批量推理 / 换端到端驱动模型** |
| **Temporal-kit 收尾报错** | 输出命名/格式/音频轨道问题 | 检查输出目录结构 | **手动写 FFmpeg 合成脚本，不依赖自带合成模块** |

---

## 十四、进阶扩展：从「换脸」到「可控生成」的最小闭环（星九技术路线图）

1. **当前成熟线**：**个人 LoRA + IP-Adapter FaceID PlusV2 + ControlNet (OpenPose/Depth/Canny) + SDXL 基模型 + PS 后处理** → 图片级商业交付闭环
2. **视频化延展**：**AnimateDiff / SVD / MotionCtrl + 个人 LoRA + ControlNet 视频骨架** → 可控视频生成（眨眼、转头、微表情、说话）
3. **实时交互线**：**InstantID / PhotoMaker / StreamDiffusion + 个人 LoRA 权重蒸馏** → 直播/视频通话/虚拟试穿实时换脸
4. **3D/多视角线**：**Gaussian Splatting / NeRF + 个人 LoRA 多视角一致性训练** → 3D 数字人/全息投影/元宇宙接入
5. **端到端数字人驱动**：**SadTalker / GeneFace++ / LivePortrait / Hallo** → 音频/文本直接驱动视频，**替代 Ebsynth/Temporal-kit 两阶段范式**
6. **训练集版本管理**：用 Git LFS / DVC 版本控制 `dataset/` 与 `.safetensors`，建立「素材版本 → 超参 → 权重 → 效果评测」可追溯链路
7. **自动化批量推理**：Python + `gradio_client` / `autodl-sdk` / ComfyUI API 实现「上传素材 → 自动训练 → 自动推理 → 打包交付」全流水线

> 相关工程化实践可参考：[[ai-no-code-mini-app-productization]]（Codex 云端协作范式）、[[chrome-extension-multi-platform-keyword-content-automation]]（浏览器插件分发与自动化）

---

## 十五、资源汇总（持续更新）

| 资源类型 | 名称 | 链接 | 备注 |
|----------|------|------|------|
| **星九飞书原文** | 让人脸无限贴近真人的AI调教指南 | [mas0abfc08d.feishu.cn/docx/Dnred0RIBoBOYdx6NviciauynHh](https://mas0abfc08d.feishu.cn/docx/Dnred0RIBoBOYdx6NviciauynHh) | 含完整图文、参数表、避坑案例、PS动作包下载 |
| **完整图文教程** | 飞书文档（MJ/SD/LoRA 全步骤截图、参数表、避坑案例） | [njmseq3llu.feishu.cn/wiki/KxYyw0xQaiBtZKkQDNtcFDvKnQf](https://njmseq3llu.feishu.cn/wiki/KxYyw0xQaiBtZKkQDNtcFDvKnQf) | 本页面核心配套文档 |
| **HeyGen 实战教程** | 云天飞书文档（数字人生成、换脸、混剪、运营、变现全流程） | [ixy2s5ruvqf.feishu.cn/docx/TeB9dC4QGo5CLrxf8LscqdBPnZf](https://ixy2s5ruvqf.feishu.cn/docx/TeB9dC4QGo5CLrxf8LscqdBPnZf) | 含 39 万粉大号、30 万粉小号实证数据 |
| **Ebsynth/Temporal-kit 实操** | 小辉 AI 教练飞书文档（视频演示、配套资料、避坑记录） | [j0oqwdylc47.feishu.cn/docx/Eg06dn8aSo97DaxJ2KkcuOlLnkg](https://j0oqwdylc47.feishu.cn/docx/Eg06dn8aSo97DaxJ2KkcuOlLnkg) | 含离线处理方案、青椒云部署记录 |
| **云端算力平台** | AutoDL（SD Roop/ReActor/InstantID 推荐） | [autodl.com/console/instance/list](https://www.autodl.com/console/instance/list) | 新用户有算力券，内蒙A区A40/A100库存足 |
| **云端算力平台** | 青椒云（LoRA 训练推荐） | [qingjiaocloud.com](https://www.qingjiaocloud.com/) | 可视化 Kohya 镜像，分钟级计费 |
| **Roop/ReActor 镜像** | `autodl/sd-webui-roop:latest` / `autodl/sd-webui-reactor:latest` | AutoDL 镜像中心搜 `roop` `reactor` | 含 CodeFormer/GFPGAN/InsightFace |
| **InstantID 镜像** | `autodl/sd-webui-instantid:latest` | AutoDL 镜像中心搜 `instantid` | 零样本换脸、IP-Adapter FaceID 集成 |
| **LoRA 训练镜像** | 朱尼酱/社区高星 `Kohya-ss` 镜像 | 青椒云镜像市场搜 `LoRA` `Kohya` | 预装 sd-scripts、可视化参数面板 |
| **基模型下载** | Juggernaut XL / RealisticVision XL / AlbedoBase XL / Anything XL / Animagine XL | CivitAI / HuggingFace | 训练前预下载到云盘加速 |
| **IP-Adapter 模型** | `ip-adapter-faceid-plusv2_sdxl.bin` + `image_encoder` | HuggingFace `h94/IP-Adapter-FaceID` | 必须 PlusV2 版本，支持多表情 |
| **ControlNet 模型** | OpenPose (full/body_25) / Depth (metric3d/midas) / Canny | HuggingFace `lllyasviel/ControlNet-v1-1` | SDXL 专用版本 |
| **Tag 工具** | `WD14 Tagger` / `BooruDatasetTagManager` / `DeepDanbooru` | SD WebUI 扩展 / 独立工具 | 辅助批量打标、清洗 |
| **质检工具** | `FaceXBench` / `InsightFace` 相似度测试 / `FaceDetailer` | GitHub / Python 包 / SD WebUI 扩展 | 量化评估换脸相似度、自动局部重绘 |
| **PS 动作包** | 星九「高通保纹理+低通融肤色+色彩匹配」商业修图动作 | 星九飞书文档附件下载 | 一键跑完商业级后处理 |
| **素材网站** | Pexels / Pixabay / Videvo / Mixkit / Coverr / Artgrid(付费) / Storyblocks(付费) | 对应官网 | 付费站为主、免费站为辅，建立私有素材池 |
| **模板素材站** | Envato Elements / Creative Market / Adobe Stock / 站酷海洛 / 千图网 | 对应官网 | 购买版权模板规避法律风险 |
| **端到端数字人模型** | SadTalker / GeneFace++ / LivePortrait / Hallo | GitHub / HuggingFace | 替代 Ebsynth/Temporal-kit，生产级可用 |

---

## 十六、变现与商业化延伸线索（星九实战验证 + 数字人视频补充）

| 方向 | 切入点 | 星九实测数据 | 关联页面 |
|------|--------|--------------|----------|
| **证件照/写真定制** | 单单 ¥50–200，LoRA 炼丹一次可无限出图 | 月均 200+ 单，复购率 40%+ | [[ai-avatar-customization-monetization-playbook]] |
| **明星/IP 祝福视频** | 结合 ChatGPT 藏头诗 + MJ 分镜 + 换脸/数字人 | 单条 ¥299–999，节日爆发期日入 5 位数 | [[ai-celebrity-blessing-video-playbook]] |
| **电商虚拟模特** | 服装换装 + 人脸定制，替代真人拍摄 | 服装品牌单季度省模特费 ¥50万+ | [[ai-ecommerce-mj-model-production]]、[[ai-virtual-model-garment-restoration-limits]] |
| **数字人直播/短视频矩阵** | LoRA 固定人脸 + HeyGen/D-ID/SadTalker 驱动，**必须叠加「钩子+十倍底料」混剪结构** | 矩阵号月涨粉 10w+，带货 GMV 月 100w+ | [[ai-digital-human-cost-collapse-and-content-ceiling]]、[[batch-mix-200-daily-course-archive]] |
| **模型/权重售卖** | 训练好的通用人脸/风格 LoRA 上架 CivitAI/淘宝/自建站 | 单款 LoRA 售出 500+ 份，被动收入月 ¥2w+ | [[stable-diffusion-lora-finetuning-playbook]]（商业化定价参考） |
| **混剪去重工具/课程售卖** | 双阶段去重清单、钩子画面库、十倍底料素材包标准化交付 | 课程 ¥999/期，学员 200+，工具订阅 ¥99/月 | [[cps-video-production-rules]]、[[davinci-jianying-rpa-mixing-pipeline]] |
| **教学陪跑/咨询** | 「从 0 到商业交付」全链路陪跑 / 企业 AI 图像落地咨询 | 陪跑 ¥2999/人/期，咨询 ¥5000/天 | [[ai-enterprise-training-business-loop]] |
| **SDXL 创意写真商单** | 品牌方/艺人/机构定制创意视觉 | 单单 ¥3000–50000，毛利 80%+ | [[midjourney-commercial-product-prompting]] |
| **Ebsynth 离线渲染服务** | 利用闲置 Windows 设备提供「关键帧→成片」渲染代跑 | 单条 30 秒视频 ¥50-100，纯技术劳动可外包 | 本页面新增线索 |

---

## 更新日志

| 日期 | 版本 | 更新内容 |
|------|------|----------|
| 2024-12-19 | v1.0 | 首版发布：整合 MJ/SD Roop/LoRA 三路线对比、云端部署 SOP、素材标准、Tag 模板、超参表、避坑指南、变现线索 |
| 2026-11-19 | v2.0 | **重大更新**：补入 HeyGen 数字人批量生成→换脸→混剪去重完整链路、素材网站 3 秒片段混剪实操细节、三平台同步分发触发搬运判定的案例复盘与风控边界分析、双轨混剪结构与双阶段去重清单、破局实战判断 |
| 2026-11-22 | v3.0 | **核心更新**：深度融合 **星九三个月人像赛道实战总结**——人脸高保真还原三阶段范式（ControlNet骨架+IP-Adapter贴皮+LoRA加细节）、真人转漫画高相似度双轨方案（身份LoRA+风格LoRA+IP-Adapter）、个人LoRA极速训练法（20张/30分钟）、模板照片换脸标准化SOP（模板库+预处理自动化+三模式推理）、SDXL创意写真商业生产线（概念→结构→直出→精修→交付），强化 Stable Diffusion 在人像赛道的可控性方法论体系 |
| 2026-11-23 | v4.0 | **本次更新**：补入 **Ebsynth 与 Temporal-kit 配合 Stable Diffusion 生成数字人视频的实操避坑指南**——Ebsynth Windows 依赖痛点与离线处理破局方案、Temporal-kit 工程化落地坑点复盘与 ROI 判断建议、青椒云 Windows 服务器部署通用避坑经验，形成「图片级换脸→视频级驱动」双轨完整知识体系 |

---

> **一句话摘要**：**素材标准统一(星九高保真版) → MJ 快速验证风格 → InstantID 极速验证身份 → 青椒云炼 LoRA 拿核心资产 → 三模块联动(LoRA身份+IP-Adapter表情+ControlNet骨架)批量出图 → PS后处理成商业级成片 → 动漫风格加风格LoRA双轨并行 → 模板库标准化+自动化预处理+三模式推理接单 → SDXL创意写真全流程商业化交付 → HeyGen数字人批量生成→LoRA换脸固定身份→十倍底料+钩子画面双轨混剪→双阶段去重(素材层+成片层)→五级差异化防御→小号测款错峰分发→大号精投 → Ebsynth关键帧离线渲染替代云端Windows部署 → 放弃Temporal-kit两阶段范式改用端到端驱动模型**，全程 Mac 免本地环境，**「三阶段范式(骨架→皮肤→细节)是人像可控生成的底层逻辑，皮囊拉满也造不出好内容，差异化素材混剪是视频批量化破局关键，离线处理是破解重依赖工具云端部署难题的通用钥匙」**。

## 来源

- [20230815_19_derep](../sources/20230815_19_derep.md)
- 云天 2023-09-21 飞书文档分享及评论区「离心之巅」实测复盘
- [20230926_04_derep](../sources/20230926_04_derep.md)
- 星九 2024 飞书文档《让人脸无限贴近真人的AI调教指南，玩转人像变现》[mas0abfc08d.feishu.cn/docx/Dnred0RIBoBOYdx6NviciauynHh](https://mas0abfc08d.feishu.cn/docx/Dnred0RIBoBOYdx6NviciauynHh)
- [20231017_030_derep](../sources/20231017_030_derep.md)
- 小辉 AI 教练 2023 飞书文档《Stable Diffusion 生成数字人视频实操教程》[j0oqwdylc47.feishu.cn/docx/Eg06dn8aSo97DaxJ2KkcuOlLnkg](https://j0oqwdylc47.feishu.cn/docx/Eg06dn8aSo97DaxJ2KkcuOlLnkg)
- [20231017_033_derep](../sources/20231017_033_derep.md)
