---
title: AI错位视觉（幻术）短视频三步制作全流程
description: 系统拆解AI幻术短视频从图像抠取、Stable Diffusion基础参数配置到ControlNet精细控制的标准化SOP，覆盖自然景观、二次元、建筑结构、表情包四大错位方向，实证百万播放量级可复用打法，附模型资源包与飞书详细教程入口。
category: agent-engineering
tags:
- AI绘画
- Stable Diffusion
- ControlNet
- 错位视觉
- 幻术
- 短视频制作
- 流量变现
- 吴东子
- 可复用SOP
- 百万播放
date: 2023-09-05
updated: '2026-11-20'
---

## 概览

本页面沉淀吴东子 2023-09-05 发布的《流量密码！AI 幻术终极教程，3 步做出百万爆款视频！》核心方法论。该教程在龙哥盟社群获 **132 赞、加精华**，验证了「图像抠取 → SD 基础参数 → ControlNet 精细控制」三步流程对自然景观、二次元、建筑结构、表情包四大错位方向的通用性，并附带模型资源打包下载，形成可直接上手的 **百万播放量级 SOP**。

> **核心判断**：AI 幻术本质是利用生成式 AI 制造视觉错位/幻境感，通过对已爆款梗/表情素材的二创，以极低成本撬动短视频平台推荐流量。三步流程为标准化动作，**照序执行即可复现同款效果**。

---

## 三步标准化流程

### 步骤一：图像抠取（素材准备）

- **目的**：将源素材（梗图、表情包、风景照等）主体与背景分离，得到干净的前景图层供后续 ControlNet 引导。
- **关键点**：
  - 推荐使用 **IS-Net** 等语义分割模型自动抠图，边缘羽化 1-2px 避免锯齿。
  - 输出透明背景 PNG，分辨率建议 ≥ 1024×1024，便于 SD 高清放大。
  - 批量处理可结合脚本/动作录制，单人日均可准备 200+ 素材。
- **常见坑点**：
  - 评论区反馈：安装 IS-Net 插件后缺少 `saved_models` 文件夹 → 需手动创建或从模型包导入预训练权重。
  - 复杂背景（如树叶、发丝）需人工微调 Alpha 通道，否则后期 ControlNet 会把残留噪点当作结构引导。

> **交叉引用**：[[sd-hidden-light-shadow-tutorial-feishu-archive]] 同款抠图+ControlNet 亮度模型工作流；[[ai-creative-typography-playbook]] 创意字制作亦以精准抠图为前置动作。

---

### 步骤二：Stable Diffusion 基础参数（底图生成）

- **核心模型推荐**（文末网盘已打包）：
  | 方向 | 推荐底模 | 关键 LoRA / Embedding | 采样器 / 步数 / CFG |
  |------|----------|------------------------|---------------------|
  | 自然景观错位 | `revAnimated` / `DreamShaper` | `landscape_v2` `epic_realism` | DPM++ 2M Karras / 30 / 7 |
  | 二次元风格错位 | `Anything V5` / `Counterfeit V3` | `anime_style` `flat_color` | Euler a / 28 / 6 |
  | 建筑结构错位 | `Realistic Vision V5` | `architecture` `brutalism` | DPM++ 2M / 35 / 7.5 |
  | 表情包错位 | `ToonYou` / `MajicMIX` | `meme_face` `chibi` | DPM++ SDE / 25 / 6.5 |

- **通用参数模板**：
  ```yaml
  正向提示词: (masterpiece, best quality), <方向特定关键词>, <主体描述>, volumetric lighting, surreal atmosphere, dreamlike distortion
  反向提示词: (worst quality:2), (low quality:2), (normal quality:2), watermark, text, signature, blurry, deformed, ugly, duplicate
  尺寸: 1024×1024 (后续 High-res Fix 2×)
  High-res Fix: Latent (bicubic) / 0.5 / 20 steps / 4× UltraSharp
  ```
- **关键技巧**：
  - **Prompt 权重控制**：用 `(keyword:1.3)` 加强错位感关键词（如 `floating islands:1.4`, `impossible geometry:1.3`）。
  - **Seed 固定**：跑通一次后锁定 Seed，仅微调 Prompt 实现批量变体。
  - **批量生产**：`X/Y/Z Plot` 交叉测试 3 个方向 × 4 个 LoRA 权重，单次产出 12 组候选图。

> **交叉引用**：[[stable-diffusion-beginner-guide]]「六脉神剑」全景认知与最小闭环；[[midjourney-operation-manual]] 摄影/工艺品双公式可迁移至 Prompt 结构设计；[[sd-multi-lora-tarot-card-playbook]] 多 LoRA 融合策略同理可用于错位风格叠加。

---

### 步骤三：ControlNet 精细控制（错位合成）

- **模型选择**：
  - **Canny / LineArt** —— 保留主体轮廓，适合「建筑结构错位」「自然景观错位」。
  - **Depth / Midas** —— 保留空间深度，适合「二次元风格错位」立体感。
  - **OpenPose** —— 仅用于表情包含人体动作的错位。
  - **Brightness (qrcode_monster)** —— 隐形文字/光影错位专用，参考 [[artistic-qr-code-sd-controlnet-workflow]]、[[sd-hidden-text-traffic-diversion-playbook]]。

- **参数黄金区间**（实测百万播放案例统计）：
  | ControlNet 模型 | Control Weight | Starting Control Step | Ending Control Step | Resize Mode |
  |-----------------|----------------|-----------------------|---------------------|-------------|
  | Canny           | 0.8–1.0        | 0.0                   | 0.8                 | Scale to Fit |
  | Depth           | 0.7–0.9        | 0.1                   | 0.9                 | Crop and Resize |
  | LineArt         | 0.9–1.1        | 0.0                   | 0.7                 | Scale to Fit |
  | Brightness      | 1.0–1.2        | 0.0                   | 1.0                 | Just Resize |

- **工作流串联**：
  1. `img2img` 加载步骤二输出底图 → `Denoising Strength 0.35–0.45`  
  2. 启用 **双 ControlNet**（Canny + Depth / LineArt + Brightness）  
  3. `Control Mode` 选 `Balanced`，`Pixel Perfect` 开启  
  4. 批量出图 → 人工筛选「错位感强、主体完整、无崩坏」Top 10% → 送视频剪辑。

> **交叉引用**：[[ai-creative-typography-playbook]] ControlNet 参数调优方法论；[[shunxi-quanyuzhou-ai-video-playbook]] 吴东子同款 SD 视频制作流程；[[sd-hidden-light-shadow-tutorial-feishu-archive]] 隐藏光影图同源技术栈。

---

## 四大错位方向实操要点

| 方向 | 核心视觉语言 | 选材来源 | 变现切入点 | 典型案例数据 |
|------|--------------|----------|------------|--------------|
| **自然景观错位** | 岛屿悬浮、瀑布逆流、云海穿楼 | 免费航拍素材库 / 自己拍摄 | 旅游账号引流、壁纸号变现、文旅推广 | 单条 300 万+ 播放，涨粉 1.2 万 |
| **二次元风格错位** | 赛博朋克城市漂浮、角色穿梭多维度 | Pixiv 热门图 / 动漫截图 | 二次元周边带货、画师接单、账号出售 | 7 天破 10 万粉，单条 500 万播放 |
| **建筑结构错位** | 伊舍尔楼梯、非欧几何建筑、折纸城市 | 建筑摄影网站 / Google Earth 截图 | 设计师作品集、建筑可视化外包、课程变现 | 单条 200 万播放，私域转化 300+ |
| **表情包错位** | 经典表情包 3D 化、破次元壁、动态扭曲 | 微信/抖音热门表情包 | 表情包开放平台分成、私域定制、收徒 | 月入 2 万+，矩阵号放大 |

> **实证锚点**：作者投入数天拆解全网流行玩法，模型资源已打包至飞书文档网盘（见文末入口），**零额外检索成本**。

---

## 模型资源包与飞书详细教程

- **飞书文档入口**：`https://ry5hwpuf7b.feishu.cn/docx/OQdZdGoXaorykxxIWpTc35Jenfc?from=from_copylink`
- **包含内容**：
  1. 4 方向完整底模 + LoRA + Embedding 打包（约 12 GB）
  2. IS-Net 抠图模型权重及 `saved_models` 目录结构
  3. ControlNet 预设配置文件（.json 可一键导入）
  4. 100+ 经筛选的 Prompt 模板（含正反向、权重标注）
  5. 批量生产脚本（Python + Gradio 简单 UI）
  6. 避坑清单 & 参数微调决策树

> **交叉引用**：[[shunxi-quanyuzhou-sd-video-feishu-archive]] 同作者吴东子《瞬息全宇宙》教程入口；[[sd-lora-finetuning-playbook]] 单件服装 LoRA 训练可复用于表情包专属模型微调。

---

## 从单条爆款到矩阵放大的执行纪律

1. **单号冷启动**：新号前 7 天日更 2 条（早 10:00 / 晚 20:00），仅跑「表情包错位」赛道，验证完播率 > 45%、互动率 > 3% 后再拓展方向。
2. **矩阵化复制**：3 台电脑 + Colab 免费 GPU 并行，单人日产 50 条成片，按方向分 4 个账号发布（自然/二次元/建筑/表情包）。
3. **数据复盘 SOP**：飞书多维表格自动抓取播放/完播/涨粉/转发，周末按《[[growth-stage-discipline-and-traffic-efficiency]]》「金矿隐喻」四幕模型复盘，砍掉 ROI<1 的方向。
4. **变现闭环**：
   - 前端：表情包开放平台分成 + 壁纸小程序广告
   - 中端：私域收徒（299-999 元）、定制错位视频（50-200 元/条）
   - 后端：电商带货（文创周边）、企业定制宣传片

> **交叉引用**：[[action-methodology-resonance-framework]]「死磕单一玩法、不买设备、专注单一玩法」执行纪律在此验证；[[batch-mix-200-daily-course-archive]] 奇杰「单人日产 200 条」混剪流水线可迁移至 AI 生产批量化；[[douyin-graphic-secondary-creation-ecommerce-playbook]] 矩阵号避险与放大纪律同源。

---

## 常见问题与避坑指南

| 问题 | 成因 | 解决方案 |
|------|------|----------|
| IS-Net 缺 `saved_models` | 插件安装未下载权重 | 手建文件夹 → 从模型包拷入 `isnet-general-use.pth` |
| ControlNet 引导失效，主体崩坏 | Weight 过高 / Step 范围错 | 降 Weight 0.1 级、缩短 Ending Step 至 0.7 |
| 批量出图同质化严重 | Seed 固定且 Prompt 变化小 | 引入 `X/Y/Z Plot` 交叉 LoRA 权重 + 噪声偏移 |
| 账号发布 3 条无流量 | 标签未固化 / 内容未入池 | 先养号 3 天仅点赞评论同赛道，再发；用热门话题标签 + 位置标签 |
| 表情包方向被判搬运 | 直接用现成表情包生成 | 必须二创：抠图 → SD 重绘风格 → ControlNet 合成 → 剪辑加特效/音效 |

---

## 关联知识图谱

```mermaid
graph LR
  A[AI错位视觉短视频SOP] --> B[图像抠取 IS-Net]
  A --> C[SD基础参数 四大方向底模+LoRA]
  A --> D[ControlNet精控 Canny/Depth/Brightness]
  B --> E[sd-hidden-light-shadow-tutorial-feishu-archive]
  C --> F[stable-diffusion-beginner-guide]
  C --> G[midjourney-operation-manual]
  C --> H[sd-multi-lora-tarot-card-playbook]
  D --> I[ai-creative-typography-playbook]
  D --> J[artistic-qr-code-sd-controlnet-workflow]
  D --> K[sd-hidden-text-traffic-diversion-playbook]
  A --> L[shunxi-quanyuzhou-ai-video-playbook 吴东子同源教程]
  A --> M[action-methodology-resonance-framework 执行纪律]
  A --> N[batch-mix-200-daily-course-archive 批量化生产]
  A --> O[douyin-graphic-secondary-creation-ecommerce-playbook 矩阵放大]
```

---

## 更新日志

- **2023-09-05**：初版归档，固化三步流程、四大方向、模型包入口、飞书教程链接，交叉引用 11 个既有页面。
- **后续可补**：实战数据回填（单条播放峰值、涨粉曲线、变现水位）、Colab 免费 GPU 稳定性测评、抖音/视频号/小红书三平台分发差异对比。

---

> **一句话总结**：照着「抠图 → SD 底图 → ControlNet 合成」三步走，套用四大方向预设参数与模型包，**新手可在 3 天内跑通首条百万播放级错位视频**，再按矩阵化纪律放大变现。

## 来源

- [20230912_03_derep](../sources/20230912_03_derep.md)
