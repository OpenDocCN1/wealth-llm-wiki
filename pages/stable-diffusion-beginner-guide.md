---
title: Stable Diffusion 零基础全流程指南：从安装到商用级出图的终极入门知识页
description: 合并吴东子 2 万字 400 图教程六大模块（入门、关键词、LoRA、图生图、ControlNet、知识补充）与现有建筑渲染实战，打造覆盖从环境部署、提示词工程、模型微调、ControlNet
  全模式、商业变现闭环的终极入门知识页
category: agent-engineering
tags:
- Stable Diffusion
- AI绘画
- 零基础入门
- 提示词工程
- LoRA训练
- ControlNet
- 图生图
- 商业变现
- 模型管理
- 吴东子
date: 2026-03-05
updated: '2026-11-23'
---

## 概述

本页融合 **吴东子 2023-10-07 发布的 2 万字、400 图 Stable Diffusion 全流程教程**（六大模块：入门、关键词、LoRA、图生图、ControlNet、知识补充）与既有 **建筑线稿渲染专项实战**，沉淀为一份 **「从安装部署到商用级出图」的终极入门知识页**。

**核心定位**：面向零基础新手、设计师、AI 绘画变现入门者，提供 **标准化 SOP + 参数固化模板 + 模型包打包下载 + 变现路径地图** 的最小可行闭环。

**适用人群**：
- 完全零基础想上手 SD 的小白
- 建筑/室内/平面/插画设计师：意向图快速产出、方案对比、商单交付
- AI 绘画变现新手：接单做图、图片售卖、知识付费带徒、账号矩阵起号
- 需要系统性认知而非碎片教程的学习者

**前置建议**：建议先阅读 [[stable-diffusion-architecture-overview]] 建立「六脉神剑」全景认知（环境、参数、模组、脚本、插件/扩展、提示词六维），再按本页「模块化学习路径」逐步落地。

---

## 学习路径导航：六大模块 + 一个专项实战

```mermaid
graph TD
    A[模块 0：环境与基础认知] --> B[模块 1：SD 入门<br/>安装、界面、基础参数、首张图]
    B --> C[模块 2：关键词工程<br/>提示词结构、权重语法、正反向词库、风格迁移]
    C --> D[模块 3：LoRA 微调<br/>单件服装/人脸/风格训练、过拟合策略、商用定价]
    D --> E[模块 4：图生图<br/>重绘幅度、局部重绘、高清修复、草图转渲染]
    E --> F[模块 5：ControlNet 全模式<br/>14+ 预处理器、多单元组合、参数速查表]
    F --> G[模块 6：知识补充<br/>模型管理、VAE、采样器、扩展脚本、避坑指南]
    G --> H[专项实战：建筑线稿渲染<br/>15 套模板 × 5 大风格、三步闭环、商单交付]
    H --> I[变现闭环：从首单到规模化<br/>接单/卖图/教学/工具/矩阵]
```

> **最小行动闭环**：完成 **模块 0→1→2→5** 即可跑通「文生图 + 线稿控制」核心工作流，能接第一单商单；再补 **模块 3/4** 解决「指定主体一致性」与「局部精修」痛点；**模块 6** 为长期稳产进阶；**专项实战** 为垂类变现加速器。

---

## 模块 0：环境与基础认知（必读，建立全景地图）

### 硬件与部署方案对比

| 方案 | 显存需求 | 适用人群 | 成本 | 优缺点 | 推荐指数 |
|------|----------|----------|------|--------|----------|
| **本地部署（N 卡）** | ≥ 8GB VRAM（4GB 可跑 SD1.5 低配） | 有台式机、追求隐私/离线/长期用 | 硬件一次性 | ✅ 完全可控、无限制、生态最全<br>❌ 需懂基础环境配置、显存焦虑 | ⭐⭐⭐⭐⭐ |
| **秋叶整合包 / QiuYe** | 同本地 | Windows 新手、不想折腾 Python/依赖 | 免费 | ✅ 一键启动、自带常用模型/插件、中文界面<br>❌ 体积大、更新稍滞后 | ⭐⭐⭐⭐⭐ |
| **稍微难一点整合包** | 同本地 | 想要更精简、更新更快 | 免费 | ✅ 模块化、按需安装、社区活跃<br>❌ 需一点动手能力 | ⭐⭐⭐⭐ |
| **Colab 免费版** | 云端 T4 16GB | 无显卡/仅 Mac/偶尔跑跑 | 免费（有用量限制） | ✅ 无需本地硬件、随时随地<br>❌ 断点续跑麻烦、文件易丢、免费版时常断连 | ⭐⭐⭐ |
| **AutoDL / Featurize / 青椒云** | 3090/4090/A100 按需租 | 想体验高显存、批量跑图、训练 LoRA | ¥0.5~3/小时 | ✅ 秒级启动、高显存、支持持久化磁盘<br>❌ 需基础 Linux/SSH、长期算钱 | ⭐⭐⭐⭐ |
| **Mac 本地（M 系芯片）** | 统一内存 16GB+ | Mac 用户、不想折腾云端 | 硬件一次性 | ✅ 原生支持、Metal 加速、续航好<br>❌ 生态兼容性稍弱、部分扩展跑不了 | ⭐⭐⭐⭐ |

> **新手推荐路径**：
> - **Win + N 卡 ≥ 8GB** → 下载 **秋叶整合包 v4.x** 一键跑通
> - **无显卡 / Mac / 想先体验** → 先跑 [[stable-diffusion-colab-batch]] 云端零门槛工作流，跑通逻辑再决定是否买算力
> - **决定长期玩/变现** → 租 AutoDL 3090/4090 持久化磁盘，装好环境挂载模型目录，回家当「私有云」用

### 核心目录结构（装好后必须认清）

```
stable-diffusion-webui/          # 根目录
├── models/
│   ├── Stable-diffusion/        # 大模型：.safetensors / .ckpt
│   ├── VAE/                     # VAE 模型
│   ├── Lora/                    # LoRA 模型
│   ├── ControlNet/              # ControlNet 模型（或 extensions/sd-webui-controlnet/models/）
│   └── Embeddings/              # Textual Inversion / 负面嵌入
├── extensions/                  # 扩展脚本（ControlNet、ADetailer、Regional Prompter 等）
├── outputs/                     # 出图默认保存目录（按日期分文件夹）
├── webui-user.bat / .sh         # 启动参数配置（加 --api --listen --xformers 等）
└── venv/                        # Python 虚拟环境（别动）
```

**黄金法则**：**模型文件只按类别放对文件夹，重启 WebUI 刷新列表即可识别**，别随意改名/移动/嵌套子文件夹（除非你懂 `extra_model_paths.yaml`）。

### 「六脉神剑」全景认知（关联 [[stable-diffusion-architecture-overview]]）

| 维度 | 核心问题 | 新手必须知道的结论 |
|------|----------|-------------------|
| **环境** | Python/CUDA/cuDNN/xformers 怎么配？ | 用整合包/云端镜像，**环境屏蔽**，只关注模型与参数 |
| **参数** | 采样器/步数/CFG/分辨率/种子怎么选？ | 有 **固定套路**（见模块 1），不必每张图都重新调 |
| **模组** | 大模型/VAE/LoRA/Embedding/ControlNet 怎么组合？ | **大模型定风格，VAE 修色彩，LoRA 加细节/指定主体，ControlNet 锁结构** |
| **脚本** | X/Y/Z Plot、Prompt Matrix、Script 怎么批量？ | **批量验证参数、对比模型、出素材库**的核心工具 |
| **插件/扩展** | 哪些必须装？ | **ControlNet（必装）、ADetailer（人脸/手部修复）、Regional Prompter（分区提示词）、Tag Complete（补全提示词）、Inpaint Anything（分割遮罩）** |
| **提示词** | 怎么写才稳？ | **结构化模板 + 权重语法 + 负面词库 + 风格迁移**，见模块 2 |

---

## 模块 1：SD 入门 —— 安装、界面、基础参数、首张图

### 秋叶整合包一键安装（Windows 推荐）

1. 去 [秋叶 aaaki 的 bilibili/群文件/网盘] 下载最新 **SD-WebUI 整合包 v4.x**（含 Python 3.10.6、Git、基础模型、常用扩展）
2. 解压到 **非中文、非空格、非系统盘根目录** 路径，如 `D:\SD\stable-diffusion-webui`
3. 双击 `A启动器.exe` 或 `webui-user.bat`，首次会自动下载依赖（需科学上网或配置镜像源）
4. 看到 `Running on local URL:  http://127.0.0.1:7860` 即成功，**浏览器打开即用**

> **常见卡点**：
> - 下载卡住 → 编辑 `webui-user.bat`，在 `set COMMANDLINE_ARGS=` 后加 `--index-url https://pypi.tuna.tsinghua.edu.cn/simple`（清华镜像源）
> - 报错 `No module named xformers` → 启动器勾选「安装 xformers」或手动 `pip install xformers -i https://pypi.tuna.tsinghua.edu.cn/simple`
> - 显存不足 → 加 `--medvram` 或 `--lowvram` 启动参数

### WebUI 核心界面速览（只看这 5 个标签页）

| 标签页 | 核心功能 | 新手高频操作 |
|--------|----------|--------------|
| **txt2img** | 文生图：纯提示词出图 | 写提示词、调参数、出首图、批量出图 |
| **img2img** | 图生图：以图生图/局部重绘/草图重绘/高清修复 | 重绘幅度、局部重绘、Hires. Fix、草图上色 |
| **Extras** | 后处理：超分/人脸修复/去水印 | 4x-UltraSharp 放大、CodeFormer 修脸 |
| **Models** | 模型管理：切换大模型/VAE/LoRA（需装 Model Manager 扩展） | 快速切模型、查看模型信息、预览图 |
| **Settings** | 全局设置：保存图片格式、默认参数、UI 布局、扩展更新 | 设置「保存图片带参数」、「自动读取最后参数」、「启用快捷键」 |

### 黄金基础参数模板（收藏即用，覆盖 90% 场景）

| 参数 | 通用推荐值 | 说明 |
|------|------------|------|
| **采样器** | DPM++ 2M Karras / Euler a | 前者收敛稳、后者随机性强适合探索 |
| **采样步数** | 20~30 | 20 步够用，30 步精细，>40 步边际收益递减 |
| **CFG Scale** | 6~7 | 5 太自由，8 以上易炸色块/伪影 |
| **分辨率** | 512×512 (SD1.5) / 768×768 / 1024×1024 (SDXL) | 训练分辨率为基，非倍数易崩构图；长图/宽图用 512×768 等 |
| **Hires. Fix** | **必开** Upscaler: 4x-UltraSharp / ESRGAN_4x<br>重绘幅度: 0.3~0.4<br>步数: 15~20 | **商业交付标配**，直接出 2K/4K 高清 |
| **面部修复** | 开启（CodeFormer） | 有人脸必开，无人脸可关省算力 |
| **种子** | -1 (随机) / 固定种子复现 | 复现/微调用固定种子，探索用 -1 |
| **批次数量** | 1~4 | 显存允许多开，一次出多张筛选 |
| **批次大小** | 1 | 别改，除非你懂并行批处理 |

### 出第一张图：3 分钟实操

1. 切到 **txt2img**
2. 大模型选 `revAnimated_v11` 或 `DreamShaper 8`（整合包自带）
3. 正向提示词粘贴：
   ```
   masterpiece, best quality, ultra high res, 1girl, solo, long hair, white dress, standing in flower garden, sunlight, soft smile, detailed face, detailed eyes, 8k uhd, high quality, masterpiece
   ```
4. 负面提示词粘贴（整合包自带 EasyNegative 或粘贴下方通用负面词）：
   ```
   (worst quality:2), (low quality:2), (normal quality:2), lowres, bad anatomy, bad hands, normal quality, ((monochrome)), ((grayscale)), skin spots, acnes, skin blemishes, age spot, glans, extra fingers, fewer fingers, strange fingers, bad feet, text, error, missing fingers, extra digit, fewer digits, cropped, jpeg artifacts, signature, watermark, username, blurry, bad feet signature, watermark, username, blurry, bad body structure, bad composition, mutation, deformed, ugly, bad proportions, gross proportions, malformed limbs, missing arms, missing legs, extra arms, extra legs, fused fingers, too many fingers, long neck, username, watermark, signature
   ```
5. 参数用上表「黄金基础参数」，点 **Generate**
6. 等 10~30 秒，右侧出图 → 右键保存 → **你跑通了第一张图！**

---

## 模块 2：关键词工程 —— 提示词结构、权重语法、正反向词库、风格迁移

### 提示词结构化模板（万能公式）

```
[质量词] + [主体描述] + [环境/场景] + [光影/氛围] + [风格/流派/艺术家] + [参数/技术词] + [画质增强词]
```

**各段落实操示例**：

| 段落 | 核心作用 | 常用词示例 | 权重技巧 |
|------|----------|------------|----------|
| **质量词** | 奠定画质基线 | `masterpiece, best quality, ultra high res, 8k uhd, photorealistic` | 权重 1.1~1.2：`(masterpiece:1.2)` |
| **主体描述** | 定核心对象 | `1girl, solo, long silver hair, blue eyes, white lace dress, mechanical arms` | 主体词前置，细节词用逗号分隔 |
| **环境/场景** | 定空间上下文 | `cyberpunk city street, neon lights, rain, puddles reflection, night` | 环境词决定构图留白与背景复杂度 |
| **光影/氛围** | 定调性质感 | `volumetric lighting, cinematic light, rim light, subsurface scattering, fog, mist` | 光影词极大影响立体感与情绪 |
| **风格/流派/艺术家** | 定视觉语言 | `makoto shinkai style, greg rutkowski, alphonse mucha, studio ghibli, watercolor, oil painting` | **风格词最强迁移力**，单词可定调整张图 |
| **参数/技术词** | 定渲染细节 | `octane render, unreal engine 5, ray tracing, global illumination, f/1.8, 85mm lens` | 模拟相机/渲染器参数，增真实感 |
| **画质增强词** | 兜底增强 | `highly detailed, sharp focus, depth of field, professional photography, raw photo` | 通用增强，防止细节模糊 |

### 权重语法速查（SD WebUI 原生支持）

| 语法 | 效果 | 实操示例 |
|------|------|----------|
| `(word)` | 权重 ×1.1 | `(masterpiece)` |
| `(word:1.3)` | 权重 ×1.3 | `(detailed eyes:1.3)` |
| `[word]` | 权重 ×0.9 | `[background]` 降低背景干扰 |
| `{word}` | 权重 ×1.05（部分版本） | `{cinematic light}` |
| `word1|word2` | 交替采样（步数轮流） | `red hair|blue hair` 奇偶步数交替 |
| `[word1:word2:0.5]` | 前 50% 步用 word1，后 50% 用 word2 | `[sketch:photo:0.3]` 前 30% 步草图引导，后转写实 |
| `(word:1.2)` 叠加 | 权重相乘 | `((masterpiece))` ≈ 1.1×1.1=1.21 |

> **实操口诀**：**主体/质量/风格词加权 (1.1~1.3)；背景/次要元素减权 [0.8~0.9]；想融合两风格用交替采样 `|` 或逐步替换 `:`。**

### 通用负面词库（直接复制到 Negative Prompt，终身受用）

**通用版（SD1.5/SDXL 通用）：**
```
(worst quality:2), (low quality:2), (normal quality:2), lowres, bad anatomy, bad hands, normal quality, ((monochrome)), ((grayscale)), skin spots, acnes, skin blemishes, age spot, glans, extra fingers, fewer fingers, strange fingers, bad feet, text, error, missing fingers, extra digit, fewer digits, cropped, jpeg artifacts, signature, watermark, username, blurry, bad feet signature, watermark, username, blurry, bad body structure, bad composition, mutation, deformed, ugly, bad proportions, gross proportions, malformed limbs, missing arms, missing legs, extra arms, extra legs, fused fingers, too many fingers, long neck, username, watermark, signature, bad_prompt_version2, negative_hand-neg, easynegative
```

**真实感/摄影专用（加在通用版后）：**
```
grain, noise, oversharpen, oversaturated, underexposed, overexposed, blur, motion blur, lens flare, chromatic aberration, vignetting, jpeg artifacts, compression artifacts, 3d render, cgi, fake, plastic, doll, mannequin, wax figure
```

**动漫/插画专用（加在通用版后）：**
```
3d, 3d render, cgi, photorealistic, photo, realistic, hyperrealistic, depth of field, bokeh, lens flare, film grain, noise, texture, sketch, lineart, draft, rough, unfinished, cropped, out of frame, watermark, text, title, logo, signature, username
```

> **负面词嵌入**：强烈建议下载 **EasyNegative / negative_hand-neg / bad_prompt_version2** 等 Embedding，放入 `models/Embeddings/`，在负面词里直接写 `easynegative, negative_hand-neg` 即可，效果远超手写堆砌。

### 风格迁移实战：一张图，十种风格

**基础提示词**：`1girl, solo, white dress, standing in garden, sunlight, detailed face`

| 目标风格 | 仅替换/追加的风格词段 | 关键词示例 | 适用大模型推荐 |
|----------|----------------------|------------|----------------|
| **新海诚动画** | `makoto shinkai style, anime screenshot, lens flare, blue sky, clouds, vivid color, detailed background` | `revAnimated`, `Anything V5` |
| **吉卜力** | `studio ghibli style, hayao miyazaki, watercolor, soft lighting, whimsical, detailed nature` | `Anything V5`, `Counterfeit` |
| **赛博朋克** | `cyberpunk, neon lights, rain, neon color, futuristic city, blade runner, volumetric lighting` | `DreamShaper 8`, `CyberRealistic` |
| **油画/古典** | `oil painting, rembrandt, caravaggio, chiaroscuro, thick brushstrokes, canvas texture, masterpiece` | `ChilloutMix`, `Realistic Vision` |
| **水彩/手绘** | `watercolor, wet on wet, loose brushwork, color bleeding, artistic, sketch, illustration` | `Anything V5`, `Niji` |
| **3D/C4D/OC 渲染** | `octane render, cinema 4d, 3d, unreal engine 5, global illumination, subsurface scattering, clay render` | `DreamShaper 8`, `3D Animation Style` |
| **像素风** | `pixel art, 16bit, retro game, crisp pixels, limited palette, sprite sheet` | `Pixel Art Diffusion` |
| **极简/平面设计** | `flat design, vector art, minimal, clean lines, solid colors, adobe illustrator, logo design` | `DreamShaper 8`, `Vector Style` |
| **暗黑/哥特** | `dark gothic, tim burton style, dark atmosphere, volumetric fog, dramatic lighting, intricate details` | `Dark Sushi`, `Gothic Style` |
| **赛博格/机械** | `cyborg, mechanical parts, exposed machinery, wires, tubes, biomechanical, h.r. giger, detailed texture` | `CyberRealistic`, `Mechanical Style` |

> **风格迁移核心心法**：**大模型定基调，风格词定调性，Lighting/Rendering 词定质感**。同一套主体+环境词，换大模型+风格词段，即可得 N 张完全不同风格但构图一致的图（种子固定时）。

---

## 模块 3：LoRA 微调 —— 单件服装/人脸/风格训练、过拟合策略、商用定价

### LoRA 是什么？（一句话认知）

**LoRA (Low-Rank Adaptation) = 给大模型打「补丁」**。用 10~50 张图 + 标签，训练出几 MB~几百 MB 的小模型，**冻结大模型权重，只训练低秩矩阵**，即可让大模型学会特定**人脸、服装、风格、动作、构图**。推理时挂载 LoRA（权重 0.6~1.0），大模型即刻拥有新能力。

### 训练前必备：数据集准备 SOP（决定成败的 80%）

| 步骤 | 动作 | 标准 | 工具/技巧 |
|------|------|------|-----------|
| **1. 收图** | 凑 20~50 张目标主体图 | 同一主体、多角度、多光照、多表情/姿态、分辨率 ≥ 512、无水印/遮挡 | 爬虫/手动存/截图 |
| **2. 裁剪对齐** | 全部裁成正方形 512×512/768×768 | 主体居中、背景干净、人脸/服装完整可见 | `scripts/crop.py` / Photoshop 批处理 / 在线裁剪工具 |
| **3. 打标** | 每张图生成同名 `.txt` 标签文件 | **触发词**在首位（如 `ohwx woman`/`skirt_style`），其余按 `Booru` 格式：特征、颜色、动作、环境、质量词 | **自动打标**：WD1.4 Tagger 扩展 / `BooruDatasetTagManager` / `Kohya_ss` 内置<br>**人工核对**：删错标、补漏标、统一触发词 |
| **4. 正则化图** | 准备 100~200 张同类别无关图 | 防止过拟合、保持大模型原有能力、泛化更好 | 从大模型训练集抽取 / 网上下载同风格无关图 |
| **5. 分训练/验证集** | 9:1 或 8:2 随机分 | 验证集监控过拟合、选最佳步数 | `Kohya_ss` 自动分 |

> **打标黄金法则**：**触发词必须唯一、固定、在每张训练图标签首位**。如训练「红裙子」，触发词设 `red_dress_style`，每张图标签开头必有 `red_dress_style`，其余标签描述这张图具体细节（`red dress, long sleeve, floral pattern, standing, outdoor`...）。

### 训练参数速查表（Kohya_ss / sd-scripts / 秋叶整合包训练页通用）

| 参数 | 人脸/角色 LoRA | 单件服装/物品 LoRA | 风格/画风 LoRA | 说明 |
|------|----------------|-------------------|----------------|------|
| **基础模型** | SD1.5 基础模型（如 `v1-5-pruned.ckpt`）或同风味大模型 | 同 | 同 | **别用已融合 LoRA 的大模型当基础模型**，会污染 |
| **Network Rank (Dim)** | 32~64 | 16~32 | 8~16 | Rank 越大容量越大、文件越大、越易过拟合。人脸需高细节→高 Rank |
| **Network Alpha** | = Rank / 2 (如 32→16) | = Rank | = Rank | Alpha 通常设为 Rank 或 Rank/2，影响学习率缩放 |
| **学习率** | 1e-4 ~ 5e-4 | 5e-4 ~ 1e-3 | 1e-3 ~ 5e-3 | 服装/风格可大 LR，人脸小 LR 稳定 |
| **优化器** | AdamW8bit / Adafactor | AdamW8bit | AdamW8bit | 显存省、稳定 |
| **调度器** | cosine_with_restarts / constant | cosine_with_restarts | constant | 人脸/角色用余弦重启防震荡 |
| **批次大小** | 1~2 (按显存) | 1~2 | 1~4 | 小批次梯度噪声大、泛化好 |
| **训练步数** | 1500~3000 (约 10~20 epoch) | 800~1500 | 500~1000 | **步数 = 图数 × epoch / 批次大小** |
| **保存间隔** | 每 200~500 步存一版 | 每 200 步 | 每 100 步 | 方便回溯选最佳版本 |
| **精度** | fp16 / bf16 | fp16 | fp16 | 省显存、加速 |
| **梯度累积** | 1~4 | 1~2 | 1 | 模拟大批次 |
| **噪声偏移** | 0.0357 | 0.0357 | 0.0357 | 提高暗部细节 |
| **Clip Skip** | 1~2 | 1~2 | 1~2 | 1 最标准，2 更强风格迁移 |

### 过拟合判断与规避（核心实操心法）

| 现象 | 判断依据 | 规避动作 |
|------|----------|----------|
| **训练 loss 持续降，验证 loss 升/不降** | TensorBoard 看验证曲线拐点 | **早停**：选验证 loss 最低那步的模型 |
| **出图僵硬、失真、只会背诵训练图** | 固定种子+触发词出图，姿态/光照/构图几乎不变 | 1) 加正则化图 2) 降 Rank/LR/步数 3) 加数据增强（翻转/裁剪/颜色抖动） |
| **触发词不加也出目标主体** | 不写触发词也能出 | **过拟合严重**，大模型被「洗脑」，须降参数重训 |
| **换大模型/换提示词主体崩坏** | 挂载 LoRA 换 `ChilloutMix` 出人脸变鬼 | 训练时用多基础模型混合 / 或训练 **通用 LoRA**（不绑定特定大模型） |

> **实操口诀**：**宁欠勿过、多存检查点、验证集选模型、正则化图必加**。人脸 LoRA 最难、最易过拟合，建议 **Rank 32、Alpha 16、LR 2e-4、步数 2000、正则化图 200 张**、每 200 步存一版，最后挑验证 loss 最低那版。

### LoRA 商用定价参考（基于吴东子实战与社区行情）

| LoRA 类型 | 训练难度 | 交付形态 | 单单价格区间 | 月入潜力 |
|-----------|----------|----------|--------------|----------|
| **单人人脸/角色** | ⭐⭐⭐⭐⭐ | .safetensors + 触发词卡 + 演示图 20 张 | 99~299 元/个 | 单人接单 10~30 单/月 → 1k~9k |
| **单件服装/配饰** | ⭐⭐⭐ | .safetensors + 穿搭演示图 + 换装工作流 | 59~199 元/个 | 电商换装需求大，可批量接 |
| **特定画风/流派** | ⭐⭐ | .safetensors + 风格演示图 50 张 + 提示词模板 | 29~99 元/个 | 卖模板包/订阅制更划算 |
| **动作/构图/镜头** | ⭐⭐ | .safetensors + 对比演示图 | 19~59 元/个 | 附加值产品，打包卖 |
| **教学/带徒** | ⭐⭐⭐ | 课程/陪跑/社群 | 299~1999 元/期 | 规模化收益上限高 |

> **变现建议**：**先免费送 3~5 个熟人/社群跑通案例 → 收集反馈图/好评 → 做成「触发词+参数卡+演示图」标准化交付包 → 闲鱼/小红书/私域发售**。单件服装 LoRA + [[stable-diffusion-lora-finetuning-playbook#电商虚拟试穿场景]] 是最快变现路径。

---

## 模块 4：图生图 —— 重绘幅度、局部重绘、高清修复、草图转渲染

### 核心参数：重绘幅度 —— 控制「改多少」的总开关

| 重绘幅度 | 效果 | 典型场景 |
|----------|------|----------|
| **0.05~0.25** | 微调：只修细节、色调、光影，构图/结构几乎不动 | 修脸、调色、去瑕疵、微调材质 |
| **0.3~0.5** | 中度：保留大体构图/轮廓，重绘纹理/材质/局部结构 | 草图转线稿、线稿上色、风格迁移、换材质 |
| **0.55~0.75** | 大度：保留粗略布局/大块色块，大幅重绘细节/结构 | **线稿转渲染图、白模转实景、大幅换风格** |
| **0.8~0.95** | 深度：几乎重画，只留极粗略的色块/轮廓参考 | 极简草图生成、灵感探索、以图生图大变样 |
| **1.0** | 完全忽略原图，等同 txt2img | 仅借用构图参考，实际全新生成 |

> **黄金法则**：**线稿/草图转渲染 → 0.55~0.7**；**风格迁移/换材质 → 0.3~0.5**；**微调/修脸 → 0.1~0.25**。**先定重绘幅度，再调提示词/ControlNet**。

### 四大 img2img 子模式实操对比

| 子模式 | 入口 | 核心用法 | 关键参数 | 典型场景 |
|--------|------|----------|----------|----------|
| **图生图** | img2img 标签页 | 上传底图 + 提示词 + 重绘幅度 | 重绘幅度、Resize mode: Just resize / Crop and resize | 风格迁移、线稿上色、换天空、换材质 |
| **局部重绘** | img2img → Inpaint | 画笔涂抹遮罩 + 提示词（只描述重绘区域） | **Mask mode: Inpaint masked**、**Inpaint area: Only masked**、**Only masked padding: 32~64** | **修手/脸/物体、换衣服、加物体、去瑕疵、改构图局部** |
| **草图重绘** | img2img → Sketch | 在画布上手绘草图 + 提示词 | 重绘幅度 0.6~0.8、草图线条清晰 | **手绘草图快速出渲染、构图探索** |
| **高清修复** | txt2img/img2img → Hires. Fix / Extras | 低分辨率出图 → 2x/4x 超分 + 低重绘幅度二次细化 | **Upscaler: 4x-UltraSharp/ESRGAN_4x、重绘幅度 0.3~0.4、步数 15~20** | **商业交付必做、印刷级分辨率、修复细节崩坏** |

### 局部重绘实战 SOP（修手/换装/加物体/改背景）

1. 进 **img2img → Inpaint**
2. 上传底图，**用画笔涂抹要改的区域**（稍大于目标区域 10~20 像素）
3. **Mask mode 选 `Inpaint masked`**（只重绘涂抹区）、**Inpaint area 选 `Only masked`**（只在遮罩区生成）、**Only masked padding 设 32~64**（给模型上下文）
4. **提示词只写重绘区域的描述**（如 `perfect hands, five fingers, detailed fingers`），**别写全图提示词**
5. 重绘幅度：**修手/脸 0.2~0.35、换装 0.5~0.7、加物体 0.6~0.8**
6. 批次数量 4~8，点 Generate，挑最自然那张
7. 不满意 → 撤销 → 调遮罩/重绘幅度/提示词 → 再跑

> **进阶技巧**：配合 **ControlNet Inpaint**（预处理器 `inpaint_only` / `inpaint_global_harmonious`）锁住非遮罩区结构，防止边缘崩坏。见 [[stable-diffusion-lora-finetuning-playbook#ControlNet-depth-控制姿态]]。

### 高清修复：商业交付的「最后一公里」

| 方案 | 优点 | 缺点 | 推荐场景 |
|------|------|------|----------|
| **Hires. Fix (txt2img/img2img 自带)** | 一体化、参数继承、批量方便 | 显存占用大（需 2 倍显存） | 单张/少量出图、显存够用 |
| **Extras → 超分** | 显存友好、可批量、支持多种 Upscaler | 需两步操作、参数不继承 | 批量放大、显存不足、需对比 Upscaler |
| **Ultimate SD Upscale (脚本/扩展)** | 分块超分、无显存上限、可二次重绘修细节 | 配置稍复杂、耗时长 | **超大图（4K+）、印刷级、极限细节** |
| **外部工具** | 算法最强、不占本地算力 | 需上传下载、付费/限额 | 终极交付、客户极度挑剔 |

**Upscaler 选择速查**：
- **通用/插画/建筑**：`4x-UltraSharp`（最稳）、`ESRGAN_4x`（纹理锐利）
- **真实感/人像**：`4x-NMKD-Siax_200k`、`RealESRGAN_x4plus`
- **动漫/线稿**：`4x-AnimeSharp`、`Anime6B`
- **压缩伪影/老照片**：`SwinIR`、`CodeFormer`（人脸专用）

---

## 模块 5：ControlNet 全模式 —— 14+ 预处理器、多单元组合、参数速查表

### ControlNet 核心认知：给 SD 加「骨架」与「引导」

| 角色 | 对应模型/预处理器 | 锁定什么 | 不锁定什么 | 权重区间 | 引导区间 |
|------|-------------------|----------|------------|----------|----------|
| **主控** | Canny / Lineart / MLSD / Depth / Normal Map / Seg / OpenPose | **几何结构/边缘/线条/深度/法线/语义分割/人体骨架** | 材质、色彩、光影、风格、细节纹理 | **0.8~1.0** | **0.0~0.7~0.85** |
| **辅控** | Depth / Normal Map / Seg / Tile / Brightness / QR Code | 空间关系/材质感/语义区域/纹理细节/明暗分布/二维码结构 | 主体轮廓（主控已锁） | **0.4~0.7** | **0.0~0.6~0.75** |
| **风格控** | Brightness / Tile / Reference / Shuffle / Color | 明暗分布/纹理风格/参考图风格/色彩分布 | 结构（主控/辅控已锁） | **0.3~0.6** | **0.2~0.7** |

> **多单元组合铁律**：**主控必有、辅控视需求加、风格控锦上添花**。单元间**不冲突、互补**、权重引导错峰设置。

### 14 大预处理器 × 典型场景 × 参数速查（收藏即用）

| 预处理器 | 对应模型 | 核心功能 | 典型场景 | 推荐权重 | 引导开始 | 引导结束 | 模式 |
|----------|----------|----------|----------|----------|----------|----------|------|
| **Canny** | `control_v11p_sd15_canny` | 边缘轮廓提取 | **通用主控、建筑线稿、素描上色、构图锁定** | 0.9~1.0 | 0.0 | 0.7~0.85 | Balanced |
| **Lineart / Lineart_realistic** | `control_v11p_sd15_lineart` | 线稿提取（细线/写实线） | **手绘线稿上色、漫画上色、细节丰富线稿控制** | 0.85~1.0 | 0.0 | 0.75~0.9 | Balanced |
| **MLSD** | `control_v11p_sd15_mlsd` | 直线/几何结构提取 | **城市鸟瞰、平面图、正交投影、室内透视、几何感强** | 0.85~1.0 | 0.0 | 0.7~0.85 | Balanced |
| **Depth** | `control_v11f1p_sd15_depth` | 深度图/空间关系 | **室内透视、鸟瞰高低差、人体空间、多层建筑、辅控锁空间** | 0.5~0.7 | 0.0 | 0.6~0.75 | Balanced |
| **Normal Map** | `control_v11p_sd15_normalbae` | 法线贴图/材质朝向 | **材质感增强、金属/布料/皮肤质感、3D 渲染感、辅控** | 0.4~0.6 | 0.0 | 0.5~0.7 | Balanced |
| **Seg / Seg_OF_ADE20K** | `control_v11p_sd15_seg` | 语义分割（颜色=类别） | **区域控制、换天空/地面/建筑材质、配合 Regional Prompter** | 0.6~0.8 | 0.0 | 0.6~0.8 | Balanced |
| **OpenPose / OpenPose_Full** | `control_v11p_sd15_openpose` | 人体/手/脸骨架关键点 | **姿态控制、动作指定、多人场景、手部修复配合 ADetailer** | 0.8~1.0 | 0.0 | 0.7~0.85 | Balanced |
| **Tile / Tile_Colorfix** | `control_v11f1e_sd15_tile` | 高频细节/纹理/色彩复用 | **高清修复放大、局部细节增强、风格纹理迁移、辅控** | 0.4~0.6 | 0.2~0.4 | 0.7~0.9 | Balanced |
| **Brightness** | `control_v1p_sd15_brightness` | 明暗/光影分布 | **艺术二维码、隐形文字、幻术、强光影氛围、夜景霓虹、辅控** | 0.4~0.6 | 0.2 | 0.7 | Balanced |
| **QR Code / QRCode_Monster** | `control_v1p_sd15_qrcode` / 专用 | 二维码结构保持 | **艺术二维码、可扫码二维码生成** | 0.8~1.2 | 0.0 | 0.8~0.9 | My prompt is more important |
| **Reference / Reference_Only** | `control_v11p_sd15_reference` | 参考图风格/构图/色彩迁移 | **风格迁移、角色一致性、色彩氛围参考、无需训练 LoRA** | 0.5~0.8 | 0.0 | 0.6~0.8 | Balanced |
| **Shuffle** | `control_v11e_sd15_shuffle` | 打乱重组参考图语义 | **创意发散、概念探索、以图生图大变样** | 0.3~0.5 | 0.2 | 0.7 | Balanced |
| **Color / T2I-Adapter_Color** | `t2iadapter_color` | 色彩分布引导 | **调色板控制、指定配色方案、配合线稿上色** | 0.4~0.6 | 0.0 | 0.6~0.8 | Balanced |
| **Inpaint / Inpaint_Only** | `control_v11p_sd15_inpaint` | 局部重绘结构保持 | **配合 Inpaint 遮罩、锁住非遮罩区结构、防边缘崩** | 0.8~1.0 | 0.0 | 0.8~1.0 | Balanced |

### 经典多单元组合配方（直接复用）

| 场景 | 单元 1 (主控) | 单元 2 (辅控) | 单元 3 (风格/辅) | 核心逻辑 |
|------|---------------|---------------|------------------|----------|
| **建筑线稿渲染** | Canny (0.9, 0.0-0.8) | Depth (0.6, 0.0-0.7) | — | 见 [[stable-diffusion-beginner-guide#专项实战：建筑线稿渲染]] |
| **手绘线稿上色** | Lineart_realistic (0.95, 0.0-0.85) | Depth (0.5, 0.0-0.6) | Color (0.4, 0.0-0.7) | 线稿锁结构、深度锁空间、色彩引导 |
| **室内设计草图转渲染** | MLSD (0.9, 0.0-0.8) | Depth (0.6, 0.0-0.7) | Normal Map (0.5, 0.0-0.6) | 正交线锁透视、深度锁空间、法线锁材质 |
| **人像姿态/服装指定** | OpenPose (0.9, 0.0-0.8) | Canny (0.6, 0.0-0.6) | Reference (0.6, 0.0-0.7) | 骨架锁姿态、边缘锁轮廓、参考图锁服装/风格 |
| **艺术二维码/隐形文字** | QRCode_Monster (1.0, 0.0-0.9) | Brightness (0.5, 0.2-0.7) | Canny (0.4, 0.0-0.5) | 二维码结构最强、明暗辅助融合、边缘微调 |
| **AI 幻术/错位视觉** | Brightness (0.6, 0.2-0.8) | Canny (0.5, 0.0-0.6) | Tile (0.4, 0.3-0.8) | 明暗主导视觉欺骗、边缘辅助、纹理融合 |
| **角色一致性 (免 LoRA)** | Reference_Only (0.7, 0.0-0.7) | OpenPose (0.8, 0.0-0.8) | Canny (0.5, 0.0-0.6) | 参考图传递身份特征、骨架控姿态、边缘锁轮廓 |
| **局部重绘防崩** | Inpaint (1.0, 0.0-1.0) | Canny (0.5, 0.0-0.5) | — | 遮罩区重绘、非遮罩区结构锁死 |

### ControlNet 进阶技巧

| 技巧 | 操作 | 适用场景 |
|------|------|----------|
| **预处理器预览** | 点 ControlNet 单元下方 👁️ 图标，看预处理结果再跑 | 确认线稿/深度/姿态识别是否干净，垃圾进垃圾出 |
| **Control Mode 选 `My prompt is more important`** | 提示词主导，ControlNet 仅作软约束 | 风格迁移、创意探索、不想被线稿死死锁死 |
| **Control Mode 选 `ControlNet is more important`** | 结构绝对服从 ControlNet | 建筑/二维码/姿态等**结构零容忍**场景 |
| **Resize Mode: `Just Resize` vs `Crop and Resize` vs `Resize and Fill`** | 线稿/构图图用 `Just Resize` 保持比例；参考图用 `Crop and Resize` 填满 | 防止线稿变形、参考图拉伸 |
| **多单元权重叠加逻辑** | 最终控制力 = Σ(权重 × 模型输出) | 别让单元打架：主控权重高、引导早结束；辅控权重低、引导晚结束 |
| **ControlNet + Regional Prompter 分区提示词** | Seg 分割区域 + Regional Prompter 给每区域写不同提示词 | **复杂场景分区控制：天空写云、地面写草、建筑写材质** |
| **ControlNet + ADetailer 修脸/手** | txt2img/img2img 开启 ADetailer，ControlNet 上 OpenPose/Depth | 批量出图自动修脸手、姿态一致 |

---

## 模块 6：知识补充 —— 模型管理、VAE、采样器、扩展脚本、避坑指南

### 模型管理最佳实践（防止几百个模型找不到、重名、版本乱）

| 策略 | 具体做法 | 工具/脚本 |
|------|----------|-----------|
| **中文文件夹分类** | `models/Stable-diffusion/写实系/` `二次元系/` `建筑专用/` `SDXL/` | 手动整理 / `Model Manager` 扩展支持文件夹显示 |
| **同名预览图** | 每个 `.safetensors` 同目录放同名 `.png/.jpg` 预览图 | `Civitai` 下载自带 / 手动截首图重命名 |
| **LoRA 双路径统一** | `models/Lora/` 放实体，**`extensions/sd-webui-additional-networks/models/lora/` 只建软链接** | `mklink /J` (Win) / `ln -s` (Linux) |
| **ControlNet 模型简化放置** | 全部扔 `extensions/sd-webui-controlnet/models/`，别管子文件夹 | WebUI 自动递归扫描 |
| **SDXL 模型单独目录** | `models/Stable-diffusion/SDXL/` 并标注 `SDXL` 后缀 | 防止误用 SD1.5 参数跑 SDXL |
| **模型信息表** | 维护一个 Excel/Notion：模型名、类型、触发词、推荐参数、适用场景、版本、来源链接 | 团队协作/长期积累必备 |

> **工具推荐**：安装 **Civitai Helper / Model Manager / Model Browser** 扩展，WebUI 内直接搜、下、评、看预览图、一键切换，**彻底告别文件夹翻找**。

### VAE 选择速查（色彩/饱和度/灰雾的终极修正）

| VAE | 适用大模型类型 | 效果特征 | 下载名 |
|-----|----------------|----------|--------|
| **vae-ft-mse-840000** | 通用 SD1.5、写实系、通用插画 | 色彩正、不灰、不过曝、**万金油首选** | `vae-ft-mse-840000.safetensors` |
| **anything-v4.0-vae** | 二次元、动漫、Anything/NAI 系 | 线条锐利、色彩鲜艳、防止水彩感发灰 | `anything-v4.0-vae.pt` |
| **kl-f8-anime2** | 动漫/插画专用 | 更锐利、对比度高 | `kl-f8-anime2.ckpt` |
| **sdxl_vae.safetensors** | **SDXL 必用** | SDXL 官方 VAE，防止绿灰/色偏 | `sdxl_vae.safetensors` |
| **自带 VAE** | 部分大模型已烘焙 VAE (如 `ChilloutMix`、`revAnimated`) | 模型卡会标注 `Baked VAE` | 选 `Automatic` 或 `None` |

**设置位置**：Settings → User Interface → Quicksettings list 加入 `sd_vae` → 顶部下拉框即时切换，**出图前先看一眼 VAE 对不上**。

### 采样器选择指南（别再纠结，按这表选）

| 采样器 | 收敛速度 | 随机性 | 适用场景 | 推荐步数 |
|--------|----------|--------|----------|----------|
| **DPM++ 2M Karras** | 快 | 低 | **通用首选、建筑/产品/写实、结构收敛稳** | 20~30 |
| **Euler a** | 中 | 高 | **探索、创意、动漫、想要多样性** | 20~30 |
| **DPM++ SDE Karras** | 慢 | 中 | 高细节、写实人像、最终精修 | 30~50 |
| **DDIM** | 快 | 确定性 | **固定种子复现、ControlNet 配合、视频帧一致性** | 20~50 |
| **UniPC** | 极快 | 低 | **加速出图、步数可减半 (10~15 步)** | 10~20 |
| **Restart / DDIM (eta>0)** | 特殊 | 可控 | **视频生成、逐帧一致性** | 视频专用 |

> **实操口诀**：**日常跑图 DPM++ 2M Karras 25 步；探索灵感 Euler a 20 步；最终精修/人像 DPM++ SDE 40 步；ControlNet/视频/复现 DDIM 30 步。**

### 必装扩展脚本清单（装完这 8 个，战力 +200%）

| 扩展名 | 核心功能 | 安装方式 | 必装指数 |
|--------|----------|----------|----------|
| **ControlNet** | 结构控制之王 | 扩展商店搜 `sd-webui-controlnet` / 秋叶自带 | ⭐⭐⭐⭐⭐ |
| **ADetailer** | 自动检测并修复人脸/手/人体 | 扩展商店搜 `adetailer` | ⭐⭐⭐⭐⭐ |
| **Regional Prompter** | 分区提示词：左半边写山、右半边写海 | 扩展商店搜 `regional-prompter` | ⭐⭐⭐⭐ |
| **Ultimate SD Upscale** | 分块超分、无显存上限、可二次重绘 | 扩展商店搜 `ultimate-sd-upscale` | ⭐⭐⭐⭐ |
| **Tag Complete / Booru Tag Autocomplete** | 提示词输入自动补全、翻译、权重提示 | 扩展商店搜 `tag-complete` | ⭐⭐⭐⭐ |
| **Civitai Helper / Model Manager** | 站内浏览/下载/管理 Civitai 模型 | 扩展商店搜 `civitai-helper` | ⭐⭐⭐⭐ |
| **X/Y/Z Plot (内置 Script)** | 批量对比：参数/模型/提示词/ControlNet 矩阵出图 | 无需装，Script 列表里直接选 | ⭐⭐⭐⭐ |
| **Inpaint Anything / Segment Anything** | 点一下自动分割遮罩、配合 Inpaint/ControlNet | 扩展商店搜 `inpaint-anything` | ⭐⭐⭐ |

### 避坑指南：新手最易踩的 20 个坑（血泪总结）

| # | 坑 | 症状 | 根因 | 解决/预防 |
|---|----|------|------|-----------|
| 1 | **模型/VAE 不匹配** | 图发绿/发灰/色彩怪/对比度低 | SDXL 用 SD1.5 VAE、或写实模型用动漫 VAE | **出图前查 VAE**，建立「模型-VAE 对照表」 |
| 2 | **提示词太长/太短** | 结构崩/细节缺失/风格不稳 | 超过 75 token 被截断 / 关键词缺失 | **结构化模板控长度**，关键词前置，用权重代替堆砌 |
| 3 | **负面词不加/乱加** | 手脚崩/水印/低质量/伪影 | 无负面词约束 / 负面词冲突正面 | **用 EasyNegative 等 Embedding**，通用版+专用版叠加 |
| 4 | **CFG 太高/太低** | 烧焦色块/伪影 或 图像模糊/不听提示词 | CFG>10 炸图，CFG<5 不听话 | **锁 6~7**，特殊风格微调 |
| 5 | **分辨率不匹配训练分辨率** | 双头/畸形/重复纹理/构图崩 | SD1.5 训练 512，跑 1024 直接炸 | **基础分辨率 ≤ 768，大图靠 Hires. Fix/Ultimate Upscale** |
| 6 | **重绘幅度瞎调** | 线稿没锁住 / 改不动原图 | 线稿渲染用 0.3 / 换装用 0.8 | **按场景查重绘幅度速查表**，先定幅度再调别的 |
| 7 | **ControlNet 预处理器选错** | 线稿用 Depth / 姿态用 Canny | 不懂预处理器功能 | **背熟 5.2 表**，预处理器预览确认再跑 |
| 8 | **ControlNet 权重/引导区间瞎设** | 结构锁不住 / 提示词完全失效 | 权重太低/引导结束太早 | **主控 0.9/0.8，辅控 0.6/0.7，风格 0.5/0.7** |
| 9 | **LoRA 权重开太高** | 画面崩坏/风格过强/污染其他元素 | >1.0 易炸，>0.9 需谨慎 | **0.6~0.8 起步，人脸 0.7~0.9，风格 0.5~0.7** |
| 10 | **训练 LoRA 无正则化图/步数太多** | 严重过拟合、泛化极差 | 无正则化约束、过度训练 | **正则化图必加、验证集选模型、早停** |
| 11 | **种子固定但出图不一致** | 同种子同参数出图不同 | 批次数量>1 / 并行采样 / xformers 非确定性 | **批次数量=1、关并行、或用 DDIM 采样器** |
| 12 | **Hires. Fix 重绘幅度太高** | 高清修复把原图改崩/结构变了 | >0.5 会重画细节 | **Hires 重绘幅度 0.3~0.4，步数 15~20** |
| 13 | **局部重绘遮罩太小/太硬** | 边缘明显/融合不自然/内容溢出 | 遮罩边缘无羽化/范围不足 | **遮罩稍大 10-20px、羽化 4-8px、padding 32-64** |
| 14 | **ADetailer 检测不到脸/手** | 明明有脸不修 / 误检背景 | 置信度阈值太高 / 模型版本旧 | **调低置信度到 0.3、更新 YOLOv8n/yolov8s 模型** |
| 15 | **Regional Prompter 分区失效** | 左右提示词互串/边界模糊 | 分割模式不对 / 基础提示词干扰 | **用 `Matrix` 模式、基础提示词留公共词、分区词只写差异** |
| 16 | **显存炸了 (OOM)** | 报错 `CUDA out of memory` | 分辨率太高/批次太大/模型太大/未开 xformers | **开 `--xformers --medvram`、降分辨率、批次=1、用 Ultimate Upscale 分块** |
| 17 | **更新 WebUI/扩展后跑不起来** | 报错/界面空白/功能消失 | 依赖冲突/Python 版本/扩展不兼容 | **更新前备份整个文件夹、用虚拟环境、秋叶整合包勤更新** |
| 18 | **文件名中文/空格/特殊符号** | 模型加载失败/路径报错/扩展读不了 | Windows 路径编码问题 | **全英文、无空格、无特殊符号、路径短** |
| 19 | **不保存参数/不记种子** | 出神图复现不了 / 复盘无据 | 未开「保存图片带参数」/ 未记种子 | **Settings 开启 `Save images with parameters`、`Add metadata to png`** |
| 20 | **只看教程不动手** | 看懂了不会 / 遇到问题卡死 | 知行分离 | **每学一个知识点，跑 3 张图验证，建立「参数-效果」肌肉记忆** |

---

## 专项实战：建筑线稿渲染 —— 15 套模板 × 5 大风格，三步闭环零门槛跑通

> **本节融合既有 [[stable-diffusion-beginner-guide]] 核心内容，作为垂类变现加速器。**

### 核心工作流：三步闭环跑通全流程

所有 15 套模板共用同一套核心管线，仅 **ControlNet 预处理器组合、大模型、提示词、重绘幅度** 四项差异化。

```mermaid
graph LR
    A[线稿输入] --> B[Step 1: 安装模型]
    B --> C[Step 2: SD 基础设置]
    C --> D[Step 3: ControlNet 设置]
    D --> E[出图]
    E --> F[高清修复/后处理]
    F --> G[交付/变现]
```

#### Step 1：安装模型（一次配置，长期复用）

| 模型类型 | 必装模型 | 下载来源 | 存放路径 |
|----------|----------|----------|----------|
| **大模型** | `revAnimated_v11`（通用插画/建筑）、`ChilloutMix`（真实感/室内）、`DreamShaper 8`（科幻/未来）、`Anything_V5`（手绘/二次元） | Civitai / HuggingFace | `models/Stable-diffusion/` |
| **ControlNet 模型** | `control_v11p_sd15_canny`<br>`control_v11p_sd15_lineart`<br>`control_v11f1p_sd15_depth`<br>`control_v11p_sd15_mlsd`<br>`control_v1p_sd15_brightness`（兼容二维码/隐形文字/幻术） | 官方发布页 / 秋叶整合包自带 | `extensions/sd-webui-controlnet/models/` |
| **VAE** | `vae-ft-mse-840000`（通用）、`anything-v4.0-vae`（二次元/手绘） | Civitai | `models/VAE/` |
| **LoRA（按需）** | `Architecture_Detail`（建筑细节增强）、`Sketch_Style`（手绘风格化）、`Cyberpunk_City`（科幻都市）、`Chinese_Garden`（中式园林） | 飞书文档打包 / Civitai | `models/Lora/` |

> **模型包一键获取**：飞书文档末尾网盘链接含全量模型（大模型 4 个 + ControlNet 5 个 + VAE 2 个 + LoRA 8 个 + 15 套预设参数 JSON），下载解压即用，无需逐个搜索。

#### Step 2：SD 基础设置（固定参数，极少微调）

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| **采样器** | DPM++ 2M Karras | 兼顾速度质量，建筑线条收敛稳 |
| **采样步数** | 25~30 | 线稿控制下 25 步通常足够 |
| **CFG Scale** | 6~7 | 建筑类不宜过高，避免色块溢出 |
| **重绘幅度** | 0.55~0.75（按风格微调，见下表） | **核心变量**：越低越贴线稿，越高越有 AI 创作自由度 |
| **分辨率** | 768×768 / 768×1024（竖版）/ 1024×768（横版） | 线稿建议长边 768~1024，后接 Hires. Fix 放大至 2K/4K |
| **Hires. Fix** | 开启，Upscaler: `4x-UltraSharp` / `ESRGAN_4x`<br>重绘幅度: 0.3~0.4<br>步数: 20 | **必开**，商业交付需高分辨率细节 |
| **面部修复** | 关闭 | 建筑图无人脸，开启反而产生伪影 |

#### Step 3：ControlNet 设置（风格差异化核心）

**通用原则**：
- **ControlNet 单元 1（主控）**：锁定线稿几何结构 → `Canny` / `Lineart` / `MLSD` 三选一或双单元组合
- **ControlNet 单元 2（辅控）**：锁定空间深度/材质感 → `Depth` / `Normal Map`（可选）
- **ControlNet 单元 3（风格控）**：亮度/色块引导 → `Brightness`（仅科幻/夜景/强光影风格需要）

| 预处理器 | 对应模型 | 保留结构 | 典型适用风格 |
|----------|----------|----------|--------------|
| `canny` | `control_v11p_sd15_canny` | 边缘轮廓 | **全风格通用主控**，建筑外轮廓、结构线最稳 |
| `lineart_realistic` | `control_v11p_sd15_lineart` | 细线稿 | 手绘线稿风格、细节丰富的室内图、中式庭院细节 |
| `mlsd` | `control_v11p_sd15_mlsd` | 直线/几何 | 城市鸟瞰、平面设计、正交投影、几何感强的现代建筑 |
| `depth` | `control_v11f1p_sd15_depth` | 空间深度 | 室内透视、鸟瞰高低差、科幻多层空间（辅控单元） |
| `brightness` | `control_v1p_sd15_brightness` | 明暗分布 | 未来科幻夜景、赛博朋克霓虹、强光影氛围图（辅控单元） |

**权重与引导区间速查**：
| 单元角色 | 权重 | 引导开始 | 引导结束 | 模式 |
|----------|------|----------|----------|------|
| 主控（Canny/Lineart/MLSD） | 0.8~1.0 | 0.0 | 0.7~0.85 | Balanced / My prompt is more important |
| 辅控 | 0.5~0.7 | 0.0 | 0.6~0.75 | Balanced |
| 风格控 | 0.4~0.6 | 0.2 | 0.7 | Balanced |

> **实操口诀**：主控权重 0.9 起步、引导结束 0.8；线稿干净可降到 0.75，线稿草率拉到 0.9。辅控只加不减，风格控视氛围感酌情加。

### 套万能模板 × 5 大风格参数表（直接复用）

每套模板 = **大模型 + ControlNet 单元组合 + 重绘幅度 + 提示词模板**。飞书文档提供 JSON 预设文件，SD WebUI「Script → ControlNet → Load Preset」一键加载。

#### 风格一：中式庭院（3 套模板）

| 模板编号 | 适用场景 | 大模型 | ControlNet 组合 | 重绘幅度 | 核心提示词片段 |
|----------|----------|--------|-----------------|----------|----------------|
| **CN-01** | 院落总平/鸟瞰 | `revAnimated_v11` | Canny(0.9) + Depth(0.6) | 0.6 | `chinese classical courtyard, siheyuan, grey tile roof, white walls, wooden structure, bonsai, rockery, koi pond, morning mist, soft sunlight, architectural photography, 8k` |
| **CN-02** | 单体建筑/细部 | `ChilloutMix` | Lineart_realistic(0.95) + Depth(0.5) | 0.55 | `traditional chinese pavilion, dougong bracket, flying eaves, red columns, lattice window, paper lantern, mossy stone steps, zen garden, hyperrealistic, octane render` |
| **CN-03** | 夜景/灯光氛围 | `DreamShaper 8` | Canny(0.85) + Brightness(0.5) | 0.65 | `chinese courtyard at night, warm lantern light, glowing windows, reflections in water, mist, atmospheric, cinematic lighting, volumetric fog, 8k` |

#### 风格二：未来科幻（4 套模板）

| 模板编号 | 适用场景 | 大模型 | ControlNet 组合 | 重绘幅度 | 核心提示词片段 |
|----------|----------|--------|-----------------|----------|----------------|
| **SC-01** | 赛博朋克街区 | `DreamShaper 8` | Canny(0.9) + Brightness(0.6) + Depth(0.5) | 0.7 | `cyberpunk city district, neon signs, holographic ads, flying vehicles, rain-slick streets, towering megastructures, blade runner atmosphere, volumetric lighting, 8k` |
| **SC-02** | 未来摩天大楼 | `revAnimated_v11` | Canny(0.85) + Depth(0.6) | 0.65 | `futuristic skyscraper, parametric facade, glass curtain wall, vertical gardens, sky bridges, helium-3 reactors, aerial highways, utopian, sunlight, architectural visualization` |
| **SC-03** | 火星/太空基地 | `DreamShaper 8` | MLSD(0.8) + Depth(0.7) | 0.6 | `mars base, geodesic domes, inflatable habitats, regolith shielding, solar arrays, rover garage, earthrise, sterile white interior, NASA aesthetic, photorealistic` |
| **SC-04** | 赛博朋克室内 | `ChilloutMix` | Lineart_realistic(0.9) + Brightness(0.55) | 0.65 | `cyberpunk interior, neon tube lighting, transparent screens, cable management, mechanical arms, biomechanical implants, rain on window, moody, cinematic` |

#### 风格三：城市鸟瞰（3 套模板）

| 模板编号 | 适用场景 | 大模型 | ControlNet 组合 | 重绘幅度 | 核心提示词片段 |
|----------|----------|--------|-----------------|----------|----------------|
| **BV-01** | 现代城市总图 | `revAnimated_v11` | MLSD(0.9) + Canny(0.7) + Depth(0.5) | 0.6 | `aerial view of modern city, grid streets, central park, river, CBD clusters, residential blocks, highway interchanges, realistic, google earth style, 8k` |
| **BV-02** | 历史城区更新 | `revAnimated_v11` | Canny(0.85) + Depth(0.6) | 0.55 | `historic district renovation, mixed old and new, preserved heritage buildings, contemporary infill, pedestrian streets, green corridors, sunrise, architectural masterplan` |
| **BV-03** | 生态海绵城市 | `DreamShaper 8` | MLSD(0.85) + Depth(0.65) | 0.6 | `sponge city masterplan, permeable pavements, rain gardens, bioswales, urban wetlands, green roofs, blue-green infrastructure, bird's eye, sustainable, 8k` |

#### 风格四：手绘线稿（3 套模板）

| 模板编号 | 适用场景 | 大模型 | ControlNet 组合 | 重绘幅度 | 核心提示词片段 |
|----------|----------|--------|-----------------|----------|----------------|
| **HS-01** | 铅笔/墨线手绘 | `Anything_V5` | Lineart_realistic(1.0) | 0.5 | `architectural hand sketch, pencil and ink, loose strokes, hatching, cross-hatching, annotation, scale figure, trees, shadows, conceptual design, white background` |
| **HS-02** | 水彩/马克笔快速表现 | `revAnimated_v11` | Canny(0.7) + Lineart_realistic(0.6) | 0.65 | `architectural watercolor marker rendering, wet on wet, color bleeding, loose brushwork, vibrant colors, site plan, landscape, expressive, artistic` |
| **HS-03** | 数字线稿/矢量风 | `DreamShaper 8` | MLSD(0.95) | 0.45 | `clean vector line art, flat colors, isometric, architectural diagram, exploded axonometric, technical illustration, minimal, crisp lines, adobe illustrator style` |

#### 风格五：平面设计（2 套模板）

| 模板编号 | 适用场景 | 大模型 | ControlNet 组合 | 重绘幅度 | 核心提示词片段 |
|----------|----------|--------|-----------------|----------|----------------|
| **FD-01** | 总平面/规划图着色 | `revAnimated_v11` | MLSD(0.9) + Canny(0.6) | 0.55 | `master plan rendering, color coded zones, residential commercial green, legend, north arrow, scale bar, clean lines, professional urban planning graphic, 8k` |
| **FD-02** | 剖面/立面图示 | `DreamShaper 8` | Lineart_realistic(0.9) + MLSD(0.7) | 0.5 | `section perspective, exploded axonometric, cutaway, spatial relationships, circulation, structure, materials, annotation, architectural diagram, monochrome with accent color` |

### 实战案例复盘：同一线稿，五大风格一键切换

> **「一张线稿，十五种风格，三步出图」的核心演示：**

输入线稿：某现代商业综合体首层平面+立面草图（白底黑线，300dpi，2000×2000px）

| 输出风格 | 使用模板 | 耗时 | 关键调整点 | 交付形态 |
|----------|----------|------|------------|----------|
| 中式庭院改造方案 | CN-01 | 45 秒 | 提示词加 `siheyuan, grey tile, white wall`，重绘幅度 0.6 | 方案汇报图、客户选项 |
| 赛博朋克商业街区 | SC-01 | 50 秒 | 加 Brightness 单元、重绘幅度 0.7、提示词 `neon, rain, hologram` | 概念设计、营销海报 |
| 城市鸟瞰总图 | BV-01 | 40 秒 | 主控 MLSD、重绘幅度 0.6、提示词 `aerial, grid, green` | 规划汇报、展板 |
| 手绘概念草图 | HS-01 | 35 秒 | 单 Lineart_realistic、重绘幅度 0.5、提示词 `pencil sketch, hatching` | 早期沟通、竞赛图 |
| 平面功能分区图 | FD-01 | 30 秒 | MLSD 主控、重绘幅度 0.55、提示词 `color coded, legend` | 报批图、宣传册 |

**实测数据**：单张线稿跑完 15 套模板约 **6~8 分钟**（RTX 3090 / 24GB 显存），人工筛选精修 3~5 张/风格，全套交付素材 **30 分钟内产出**。

### 模型包下载与使用说明

#### 网盘内容清单（飞书文档末尾链接）

```
SD_Architecture_Templates/
├── Checkpoints/              # 4 个大模型
│   ├── revAnimated_v11.safetensors
│   ├── ChilloutMix.safetensors
│   ├── DreamShaper_8.safetensors
│   └── Anything_V5.safetensors
├── ControlNet/               # 5 个 ControlNet 模型
│   ├── control_v11p_sd15_canny.pth
│   ├── control_v11p_sd15_lineart.pth
│   ├── control_v11f1p_sd15_depth.pth
│   ├── control_v11p_sd15_mlsd.pth
│   └── control_v1p_sd15_brightness.pth
├── VAE/                      # 2 个 VAE
│   ├── vae-ft-mse-840000.safetensors
│   └── anything-v4.0-vae.pt
├── LoRA/                     # 8 个专用 LoRA
│   ├── Architecture_Detail.safetensors
│   ├── Sketch_Style.safetensors
│   ├── Cyberpunk_City.safetensors
│   ├── Chinese_Garden.safetensors
│   ├── Modernist_Arch.safetensors
│   ├── Landscape_Elements.safetensors
│   ├── Night_Lighting.safetensors
│   └── Vector_Flat.safetensors
├── Presets/                  # 15 套 JSON 预设
│   ├── CN-01.json ~ CN-03.json
│   ├── SC-01.json ~ SC-04.json
│   ├── BV-01.json ~ BV-03.json
│   ├── HS-01.json ~ HS-03.json
│   └── FD-01.json ~ FD-02.json
├── Sample_Linearts/          # 5 张示例线稿（平面/立面/剖面/鸟瞰/透视）
└── README.md                 # 安装与使用说明
```

#### 一键加载预设操作

1. 解压到任意目录，按上表路径复制到 SD WebUI 对应 `models/` 子目录
2. 重启 WebUI，刷新模型列表
3. 进入 **Script → ControlNet**，点击 **Load Preset**，选择对应 `.json` 文件
4. 上传线稿图到 ControlNet 单元图片框，**Enable** 勾选
5. 点击 **Generate** → 得到效果图 → **Hires. Fix** 放大 → 交付

> **Colab/云端用户**：模型包上传至 Google Drive / 云服务器，挂载后软链接到 `models/` 目录，或使用 [[stable-diffusion-colab-batch]] 中的多实例并行方案批量跑模板。

### 常见卡点 FAQ（源自评论区与实战复盘）

| 问题 | 成因 | 解决方案 |
|------|------|----------|
| **线稿识不干净，出图线条断裂/重影** | 线稿底色非纯白/线条非纯黑/有噪点/分辨率过低 | 1) PS/美图秀秀把底色拉纯白（阈值 250+），线条纯黑<br>2) 线稿分辨率 ≥ 1000px 长边<br>3) 预处理器换 `lineart_realistic` 配合 `canny` 双单元 |
| **建筑透视关系崩坏（歪墙、错层）** | 重绘幅度过高 / Depth 单元缺失 / MLSD 未用于正交图 | 1) 重绘幅度降 0.55~0.6<br>2) 必加 Depth 单元（权重 0.6）锁空间<br>3) 正交/鸟瞰图主控用 MLSD |
| **材质质感塑料感强/假** | 大模型选型偏插画 / 缺乏材质提示词 / VAE 不匹配 | 1) 换 `ChilloutMix` 或 `Realistic Vision`<br>2) 提示词加 `PBR, octane render, unreal engine 5, material ID`<br>3) 换对应 VAE（真实感用 `vae-ft-mse`） |
| **夜景/科幻风发灰、霓虹不亮** | Brightness 单元缺失 / 重绘幅度过低 / CFG 过高 | 1) 加 Brightness 单元（权重 0.5~0.6）<br>2) 重绘幅度拉 0.65~0.75<br>3) CFG 降 5.5~6 |
| **手绘风格出图像照片非线稿** | 大模型选错 / Lineart 权重不够 / 提示词缺 `sketch` 类词 | 1) 用 `Anything_V5` / `Counterfeit`<br>2) Lineart_realistic 权重 1.0，引导结束 0.85<br>3) 提示词首位加 `architectural hand sketch, pencil, ink` |
| **平面图颜色跑偏/区域渗色** | MLSD 识别直线不全 / 重绘幅度过高 / 无分区遮罩 | 1) 线稿加粗分区边界线<br>2) 重绘幅度 0.5~0.55<br>3) 进阶：用 Regional Prompter / Inpaint 分区生成 |
| **批量跑 15 套模板太慢** | 单张逐个跑 / 未用脚本自动化 | 1) 用 **X/Y/Z Plot** 脚本：X 轴填 15 个预设名，一键出联系图<br>2) 或写简单 Python 循环调用 `sd-webui-controlnet` API<br>3) 云端多实例并行见 [[stable-diffusion-colab-batch]] |
| **出图分辨率不够印刷/展板用** | 未开 Hires. Fix / 放大倍数不够 | 必开 Hires. Fix，Upscaler `4x-UltraSharp`，目标长边 ≥ 3000px（A3 300dpi 需 3500px+） |
| **Mac/无显卡跑不动** | 本地算力不足 | 用 Colab（见 [[stable-diffusion-colab-batch]]）、AutoDL/Featurize/青椒云租 GPU（0.5~1 元/小时）、或网吧突击（见 [[artistic-qr-code-sd-controlnet-workflow#零基础网吧突击实证]]） |

---

## 变现闭环：从首单到规模化的完整路径图

### 阶段对照表

| 阶段 | 核心动作 | 关键产出 | 耗时 | 收入目标 | 关键能力 |
|------|----------|----------|------|----------|----------|
| **0. 环境就绪** | 装整合包/租云端、下模型包、跑通首张图 | 可稳定出图的环境 | 0.5~2 天 | — | 基础部署 |
| **1. 样本库建设** | 挑 20~30 张经典线稿，跑全 15 套模板，筛选精修 | **150~300 张分风格样本库** + 参数卡片 | 2~3 天 | — | 模板熟练度、审美筛选 |
| **2. 引流验证** | 发小红书/抖音/视频号/闲鱼：标题「AI 建筑渲染/线稿转效果图/3 分钟出图」，配前后对比图/视频 | **首批咨询/测试单** | 3~7 天 | 测试单 9.9~29.9 元 | 内容产出、平台规则、钩子设计 |
| **3. 标准化交付** | 沉淀「沟通需求→确认风格编号→收线稿→跑模板→精修→高清放大→交付」SOP，建立价格表 | **可规模化的标准化服务** | 1 周 | 单图 50~200 元<br>套餐 500~2000 元/组 | 客户沟通、交付流程、质量控制 |
| **4. 多元放大** | - 接商单（设计院/地产/装修公司意向图）<br>- 卖模板包（参数卡+模型+线稿素材）<br>- 收徒教学（299~1999 元/期）<br>- 做成小程序/网页工具（会员制）<br>- 矩阵号批量引流 | **多元变现组合** | 持续 | 月入 5k~50k+ 可复用 | 产品化、运营、团队化 |

### 五大变现模型对比

| 模式 | 启动成本 | 交付复杂度 | 规模上限 | 现金流特征 | 适合人群 |
|------|----------|------------|----------|------------|----------|
| **接单做图** | 低 | 中（需沟通/改稿） | 受限于个人时间/精力 | 项目制、波动大 | 设计师、自由职业者、副业党 |
| **卖图/卖素材包** | 低（前期攒库） | 低（一次制作多次售） | 理论无上限 | 被动收入、长尾 | 擅长审美筛选、不想沟通客户 |
| **卖模板/参数包** | 中（需整理文档/打包） | 低 | 无上限 | 一次制作长期售 | 乐于整理、有系统化思维 |
| **教学/带徒/社群** | 中高（需课程体系/服务） | 高（陪跑/答疑/更新） | 受限于精力/品牌 | 高客单、高复购、品牌资产 | 表达欲强、愿服务、想建个人 IP |
| **工具/小程序/SaaS** | 高（需开发/运维/推广） | 高 | 极高 | 订阅制、复利 | 懂技术/懂产品、有资源推广 |

> **实操建议**：**新手必走「接单→卖图→卖模板→教学」渐进路径**。先用 **CN-01/SC-01/BV-01/HS-01/FD-01** 五套「通用首选模板」跑通闭环，接单中沉淀高频需求→做成模板包卖→攒够案例/学员开教学。建筑垂类客户最看重 **透视准、材质真、出图快**，参数卡片即信任锚点。

---

## 与既有知识库的交叉引用速查

| 需求 | 目标页面 | 核心价值 |
|------|----------|----------|
| SD 全景架构认知（六脉神剑） | [[stable-diffusion-architecture-overview]] | 环境/参数/模组/脚本/插件/提示词六维全景地图 |
| 入门到商单完整进阶地图 | [[stable-diffusion-advanced-practical-guide]] | ControlNet 15 模型测评、LoRA 训练、工作流沉淀 |
| LoRA 炼丹/真人模特/单件服装 | [[stable-diffusion-lora-finetuning-playbook]] | 让 SD 从玩具变工具的核心技能 |
| ControlNet brightness 核心应用（二维码/隐形文字/幻术） | [[artistic-qr-code-sd-controlnet-workflow]]、[[stable-diffusion-beginner-guide#四大-controlnet-实战微项目对比]] | brightness 模型的通用控制逻辑与参数复用 |
| Colab/云端零门槛部署/批量并行 | [[stable-diffusion-colab-batch]] | 无显卡/低配也能跑通的云端工作流 |
| AI 幻术视频/错位视觉/短视频爆款 | [[ai-visual-dislocation-viral-video-playbook]]、[[stable-diffusion-beginner-guide#ai-错位视觉幻术三步复刻破百万级短视频实证]] | 从静态图到动态视频的商业化跨越 |
| 提示词反推/风格复现标准化 | [[ai-art-prompt-reverse-engineering]] | 从成品图反推可复现参数的方法论 |
| 账号隔离/矩阵运营/风控纪律 | [[wechat-account-farm-isolation]]、[[fingerprint-browser-multi-account-isolation]] | 批量接单/矩阵引流的基建纪律 |
| 首单成交/最小成交闭环 | [[ai-service-first-deal-loop]] | 先跑通「接单-交付-收款」再考虑放大 |
| 内容工作台/素材沉淀/多平台分发 | [[content-workbench-pipeline]] | 从出图到分发的完整生产链路 |

---

## 结语

> **「Stable Diffusion 不缺教程，缺的是『把碎片知识串成可执行闭环』的地图。这页地图，给你从安装到变现的最短路径。」**

本页给你一套 **「模块化学习 + 参数固化模板 + 模型包打包 + 变现路径图」** 的完整组合拳：

1. **模块 0~2** 打底：环境跑通 + 提示词会写 + 基础参数会调 → **能出好看的图**
2. **模块 3~5** 进阶：LoRA 训指定主体 + img2img 精修 + ControlNet 锁结构 → **能接商单、做定制**
3. **模块 6** 进阶：模型管理、VAE、采样器、扩展、避坑 → **能稳产、少踩坑、高效出图**
4. **专项实战** 加速：建筑线稿 15 套模板三步闭环 → **垂类变现最快路径**
5. **变现闭环** 放大：接单→卖图→卖模板→教学→工具 → **从技能到生意的完整跃迁**

**最小行动建议**：
- **今天**：装好秋叶整合包/开通 AutoDL，跑通模块 1 的「首张图」
- **明天**：背熟模块 2 的「提示词结构化模板 + 通用负面词」，跑 10 张不同风格图
- **后天**：下载建筑模板包，跑通专项实战「三步闭环」，发第一条小红书/视频号引流
- **本周内**：接第一单 9.9 元测试单，跑通「沟通-出图-交付-收款」最小闭环

**把这页存下来，按顺序动手，第一笔钱到手前，别看别的教程。**

---

## 飞书完整教程 & 资源包入口

吴东子原版 2 万字 400 图飞书知识库（含六大模块完整图文、模型包网盘、15 套 JSON 预设、5 张示例线稿、详细截图步骤、避坑指南、变现案例）：  
👉 **https://ry5hwpuf7b.feishu.cn/wiki/space/7272418982156566532?ccm_open_type=lark_wiki_spaceLink**

建筑线稿渲染专项教程（含模型包、预设、线稿素材）：  
👉 **https://ry5hwpuf7b.feishu.cn/docx/AVTDdb96Iog7gaxU05PcFrvGnBe?from=from_copylink**

---

## 来源

- 吴东子《从零开始学 AI 绘画，万字 Stable Diffusion 终极教程！全新升级版》（飞书知识库，2023-10-07）
- 吴东子《流量密码！AI 幻术终极教程，3 步做出百万爆款视频！》配套建筑线稿渲染专项教程（飞书文档）
- 评论区实测反馈与实战复盘补充
- 既有知识库页面交叉融合
- [20230920_04_derep](../sources/20230920_04_derep.md)
- [20231017_025_derep](../sources/20231017_025_derep.md)
