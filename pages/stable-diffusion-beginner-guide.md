---
title: Stable Diffusion + ControlNet 建筑线稿渲染实战教程：15 套万能模板覆盖五大风格，三步闭环零门槛跑通
description: 吴东子实战沉淀的 Stable Diffusion + ControlNet 建筑线稿渲染完整教程，覆盖中式庭院、未来科幻、城市鸟瞰、手绘线稿、平面设计五大风格
  15 套万能模板。三步闭环（安装模型、SD 基础设置、ControlNet 设置）零门槛跑通，附全量模型包下载。适合建筑设计师、室内设计师、AI 绘画变现入门者快速落地商单交付。
category: agent-engineering
tags:
- Stable Diffusion
- ControlNet
- 建筑渲染
- 线稿转效果图
- AI建筑设计
- 中式庭院
- 未来科幻
- 城市鸟瞰
- 手绘线稿
- 平面设计
- 模型包下载
- 商单变现
- 吴东子
date: 2026-03-05
updated: '2026-11-21'
---

## 概述

本页沉淀自 吴东子 2023-09-05 分享的《流量密码！AI 幻术终极教程，3 步做出百万爆款视频！》配套建筑线稿渲染专项实战教程（飞书文档：[点击查看完整教程](https://ry5hwpuf7b.feishu.cn/docx/AVTDdb96Iog7gaxU05PcFrvGnBe?from=from_copylink)）。

**核心定位**：面向建筑/室内/景观设计师、AI 绘画变现入门者，提供**从线稿到商业级效果图的标准化 SOP**。不同于通用 SD 入门教程，本页聚焦 **ControlNet 线稿控制（Canny/Lineart/Depth/Multi-ControlNet）** 在建筑垂类的参数固化与复用，沉淀 **15 套万能模板覆盖 5 大主流风格**，实现「一张线稿，十五种风格，三步出图」的最小可行闭环。

**适用人群**：
- 建筑/室内/景观设计师：意向图快速产出、方案对比、客户汇报
- AI 绘画变现新手：接单做图、图片售卖、知识付费带徒的标准化交付模板
- 设计院校学生：作业/竞赛/毕设效果图加速制作

**前置依赖**：建议先阅读 [[stable-diffusion-beginner-guide]] 建立「六脉神剑」全景认知，再按本页「三步闭环」落地。

---

## 核心工作流：三步闭环跑通全流程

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

### Step 1：安装模型（一次配置，长期复用）

| 模型类型 | 必装模型 | 下载来源 | 存放路径 |
|----------|----------|----------|----------|
| **大模型** | `revAnimated_v11`（通用插画/建筑）、`ChilloutMix`（真实感/室内）、`DreamShaper 8`（科幻/未来）、`Anything_V5`（手绘/二次元） | Civitai / HuggingFace | `models/Stable-diffusion/` |
| **ControlNet 模型** | `control_v11p_sd15_canny`<br>`control_v11p_sd15_lineart`<br>`control_v11f1p_sd15_depth`<br>`control_v11p_sd15_mlsd`<br>`control_v1p_sd15_brightness`（兼容二维码/隐形文字/幻术） | 官方发布页 / 秋叶整合包自带 | `extensions/sd-webui-controlnet/models/` |
| **VAE** | `vae-ft-mse-840000`（通用）、`anything-v4.0-vae`（二次元/手绘） | Civitai | `models/VAE/` |
| **LoRA（按需）** | `Architecture_Detail`（建筑细节增强）、`Sketch_Style`（手绘风格化）、`Cyberpunk_City`（科幻都市）、`Chinese_Garden`（中式园林） | 飞书文档打包 / Civitai | `models/Lora/` |

> **模型包一键获取**：飞书文档末尾网盘链接含全量模型（大模型 4 个 + ControlNet 5 个 + VAE 2 个 + LoRA 8 个 + 15 套预设参数 JSON），下载解压即用，无需逐个搜索。

### Step 2：SD 基础设置（固定参数，极少微调）

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| **采样器** | DPM++ 2M Karras | 兼顾速度质量，建筑线条收敛稳 |
| **采样步数** | 25~30 | 线稿控制下 25 步通常足够 |
| **CFG Scale** | 6~7 | 建筑类不宜过高，避免色块溢出 |
| **重绘幅度** | 0.55~0.75（按风格微调，见下表） | **核心变量**：越低越贴线稿，越高越有 AI 创作自由度 |
| **分辨率** | 768×768 / 768×1024（竖版）/ 1024×768（横版） | 线稿建议长边 768~1024，后接 Hires. Fix 放大至 2K/4K |
| **Hires. Fix** | 开启，Upscaler: `4x-UltraSharp` / `ESRGAN_4x`<br>重绘幅度: 0.3~0.4<br>步数: 20 | **必开**，商业交付需高分辨率细节 |
| **面部修复** | 关闭 | 建筑图无人脸，开启反而产生伪影 |

### Step 3：ControlNet 设置（风格差异化核心）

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

---

## 套万能模板 × 5 大风格参数表（直接复用）

每套模板 = **大模型 + ControlNet 单元组合 + 重绘幅度 + 提示词模板**。飞书文档提供 JSON 预设文件，SD WebUI「Script → ControlNet → Load Preset」一键加载。

### 风格一：中式庭院（3 套模板）

| 模板编号 | 适用场景 | 大模型 | ControlNet 组合 | 重绘幅度 | 核心提示词片段 |
|----------|----------|--------|-----------------|----------|----------------|
| **CN-01** | 院落总平/鸟瞰 | `revAnimated_v11` | Canny(0.9) + Depth(0.6) | 0.6 | `chinese classical courtyard, siheyuan, grey tile roof, white walls, wooden structure, bonsai, rockery, koi pond, morning mist, soft sunlight, architectural photography, 8k` |
| **CN-02** | 单体建筑/细部 | `ChilloutMix` | Lineart_realistic(0.95) + Depth(0.5) | 0.55 | `traditional chinese pavilion, dougong bracket, flying eaves, red columns, lattice window, paper lantern, mossy stone steps, zen garden, hyperrealistic, octane render` |
| **CN-03** | 夜景/灯光氛围 | `DreamShaper 8` | Canny(0.85) + Brightness(0.5) | 0.65 | `chinese courtyard at night, warm lantern light, glowing windows, reflections in water, mist, atmospheric, cinematic lighting, volumetric fog, 8k` |

### 风格二：未来科幻（4 套模板）

| 模板编号 | 适用场景 | 大模型 | ControlNet 组合 | 重绘幅度 | 核心提示词片段 |
|----------|----------|--------|-----------------|----------|----------------|
| **SC-01** | 赛博朋克街区 | `DreamShaper 8` | Canny(0.9) + Brightness(0.6) + Depth(0.5) | 0.7 | `cyberpunk city district, neon signs, holographic ads, flying vehicles, rain-slick streets, towering megastructures, blade runner atmosphere, volumetric lighting, 8k` |
| **SC-02** | 未来摩天大楼 | `revAnimated_v11` | Canny(0.85) + Depth(0.6) | 0.65 | `futuristic skyscraper, parametric facade, glass curtain wall, vertical gardens, sky bridges, helium-3 reactors, aerial highways, utopian, sunlight, architectural visualization` |
| **SC-03** | 火星/太空基地 | `DreamShaper 8` | MLSD(0.8) + Depth(0.7) | 0.6 | `mars base, geodesic domes, inflatable habitats, regolith shielding, solar arrays, rover garage, earthrise, sterile white interior, NASA aesthetic, photorealistic` |
| **SC-04** | 赛博朋克室内 | `ChilloutMix` | Lineart_realistic(0.9) + Brightness(0.55) | 0.65 | `cyberpunk interior, neon tube lighting, transparent screens, cable management, mechanical arms, biomechanical implants, rain on window, moody, cinematic` |

### 风格三：城市鸟瞰（3 套模板）

| 模板编号 | 适用场景 | 大模型 | ControlNet 组合 | 重绘幅度 | 核心提示词片段 |
|----------|----------|--------|-----------------|----------|----------------|
| **BV-01** | 现代城市总图 | `revAnimated_v11` | MLSD(0.9) + Canny(0.7) + Depth(0.5) | 0.6 | `aerial view of modern city, grid streets, central park, river, CBD clusters, residential blocks, highway interchanges, realistic, google earth style, 8k` |
| **BV-02** | 历史城区更新 | `revAnimated_v11` | Canny(0.85) + Depth(0.6) | 0.55 | `historic district renovation, mixed old and new, preserved heritage buildings, contemporary infill, pedestrian streets, green corridors, sunrise, architectural masterplan` |
| **BV-03** | 生态海绵城市 | `DreamShaper 8` | MLSD(0.85) + Depth(0.65) | 0.6 | `sponge city masterplan, permeable pavements, rain gardens, bioswales, urban wetlands, green roofs, blue-green infrastructure, bird's eye, sustainable, 8k` |

### 风格四：手绘线稿（3 套模板）

| 模板编号 | 适用场景 | 大模型 | ControlNet 组合 | 重绘幅度 | 核心提示词片段 |
|----------|----------|--------|-----------------|----------|----------------|
| **HS-01** | 铅笔/墨线手绘 | `Anything_V5` | Lineart_realistic(1.0) | 0.5 | `architectural hand sketch, pencil and ink, loose strokes, hatching, cross-hatching, annotation, scale figure, trees, shadows, conceptual design, white background` |
| **HS-02** | 水彩/马克笔快速表现 | `revAnimated_v11` | Canny(0.7) + Lineart_realistic(0.6) | 0.65 | `architectural watercolor marker rendering, wet on wet, color bleeding, loose brushwork, vibrant colors, site plan, landscape, expressive, artistic` |
| **HS-03** | 数字线稿/矢量风 | `DreamShaper 8` | MLSD(0.95) | 0.45 | `clean vector line art, flat colors, isometric, architectural diagram, exploded axonometric, technical illustration, minimal, crisp lines, adobe illustrator style` |

### 风格五：平面设计（2 套模板）

| 模板编号 | 适用场景 | 大模型 | ControlNet 组合 | 重绘幅度 | 核心提示词片段 |
|----------|----------|--------|-----------------|----------|----------------|
| **FD-01** | 总平面/规划图着色 | `revAnimated_v11` | MLSD(0.9) + Canny(0.6) | 0.55 | `master plan rendering, color coded zones, residential commercial green, legend, north arrow, scale bar, clean lines, professional urban planning graphic, 8k` |
| **FD-02** | 剖面/立面图示 | `DreamShaper 8` | Lineart_realistic(0.9) + MLSD(0.7) | 0.5 | `section perspective, exploded axonometric, cutaway, spatial relationships, circulation, structure, materials, annotation, architectural diagram, monochrome with accent color` |

---

## 实战案例复盘：同一线稿，五大风格一键切换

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

---

## 模型包下载与使用说明

### 网盘内容清单（飞书文档末尾链接）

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

### 一键加载预设操作

1. 解压到任意目录，按上表路径复制到 SD WebUI 对应 `models/` 子目录
2. 重启 WebUI，刷新模型列表
3. 进入 **Script → ControlNet**，点击 **Load Preset**，选择对应 `.json` 文件
4. 上传线稿图到 ControlNet 单元图片框，**Enable** 勾选
5. 点击 **Generate** → 得到效果图 → **Hires. Fix** 放大 → 交付

> **Colab/云端用户**：模型包上传至 Google Drive / 云服务器，挂载后软链接到 `models/` 目录，或使用 [[stable-diffusion-colab-batch]] 中的多实例并行方案批量跑模板。

---

## 常见卡点 FAQ（源自评论区与实战复盘）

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

## 变现路径参考：从模板到商单的最短链路

| 阶段 | 动作 | 产出 | 耗时 | 单价参考 |
|------|------|------|------|----------|
| **1. 样本库建设** | 挑 20~30 张经典建筑线稿（公开图库/自制），跑全 15 套模板，筛选精修 | **150~300 张分风格样本库** + 参数卡片 | 2~3 天 | — |
| **2. 引流验证** | 发小红书/抖音/视频号/闲鱼：标题「AI 建筑渲染/线稿转效果图/3 分钟出图」，配前后对比图/视频 | **首批咨询/测试单** | 3~7 天 | 测试单 9.9~29.9 元 |
| **3. 标准化交付** | 沉淀「沟通需求→确认风格编号→收线稿→跑模板→精修→高清放大→交付」SOP，建立价格表 | **可规模化的标准化服务** | 1 周 | 单图 50~200 元<br>套餐 500~2000 元/组 |
| **4. 放大路径** | - 接商单（设计院/地产/装修公司意向图）<br>- 卖模板包（参数卡+模型+线稿素材）<br>- 收徒教学（299~999 元/期）<br>- 做成小程序/网页工具（会员制） | **多元变现组合** | 持续 | 月入 5k~50k+ 可复用 |

> **实操建议**：先用 **CN-01/SC-01/BV-01/HS-01/FD-01** 五套「通用首选模板」跑通闭环，再按客户需求微调。建筑垂类客户最看重 **透视准、材质真、出图快**，参数卡片即信任锚点。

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

> **「建筑设计不缺创意，缺的是『快速把创意变成客户能看懂的图』的工具。这 15 套模板，就是那个工具。」**

本页给你一套 **「拿来即用、参数固化、风格全覆盖、模型打包」** 的建筑线稿渲染最小地图：
1. **下载模型包** → 按目录放好 → 重启 WebUI
2. **加载预设** → 上传线稿 → 点 Generate
3. **筛选精修** → Hires. Fix 放大 → 交付/引流/变现

把这页存下来，按「三步闭环」跑通第一张图，**第一笔钱到手前，别看别的教程**。

飞书完整教程（含模型包网盘、15 套 JSON 预设、5 张示例线稿、详细截图步骤）：  
👉 [https://ry5hwpuf7b.feishu.cn/docx/AVTDdb96Iog7gaxU05PcFrvGnBe?from=from_copylink](https://ry5hwpuf7b.feishu.cn/docx/AVTDdb96Iog7gaxU05PcFrvGnBe?from=from_copylink)

---

## 来源

- 吴东子《流量密码！AI 幻术终极教程，3 步做出百万爆款视频！》配套建筑线稿渲染专项教程（飞书文档）
- 评论区实测反馈与实战复盘补充
- [20230920_04_derep](../sources/20230920_04_derep.md)
