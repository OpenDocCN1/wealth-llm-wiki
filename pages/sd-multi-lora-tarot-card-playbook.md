---
title: Stable Diffusion多LoRA融合制作塔罗牌美女抽卡实操手册
description: 沉淀Stable Diffusion多LoRA融合制作塔罗牌美女抽卡的完整实操路径：基础模型选型、LoRA叠加策略、提示词工程与出图筛选闭环。基于林书30小时实战复盘，覆盖从零上手到批量出图的可复用SOP。
category: agent-engineering
tags:
- Stable Diffusion
- 多LoRA融合
- 塔罗牌风格
- AI绘画变现
- 提示词工程
- ControlNet
- 模型选型
- 出图筛选闭环
date: 2024-01-15
updated: '2026-11-20'
---

## 概览

本页面沉淀 **Stable Diffusion 多 LoRA 融合制作塔罗牌美女抽卡** 的完整实操路径。核心来源为林书（AR 应用产品经理）在龙哥盟分享的《新手30小时上手Stable Diffusion：从零到塔罗牌美女抽卡的实战复盘》及其配套飞书文档。作者以 **30 小时（约一周业余时间）** 从零基础跑通「基础模型选型 → 多 LoRA 叠加 → 提示词工程 → 批量出图筛选」最小闭环，形成可复用的新手入门与变现微项目路径。

> **情报源**：林书《新手30小时上手Stable Diffusion》飞书文档 — `https://hiuinilx1w.feishu.cn/docx/TcQHdSlv4oacbUxNi9WcBHr5nmb`（待补读，含更细步骤与案例）

---

## 核心实操链路

### 基础模型选型：锚定「塔罗牌美女」风格基座

| 维度 | 选型策略 | 实操要点 |
|------|----------|----------|
| **底模选择** | 优先选用 **写实/半写实大模型**（如 ChilloutMix、Realistic Vision、MeinaMix） | 塔罗牌需「真人质感+神秘氛围」，纯二次元模型易失真，纯写实模型缺乏插画感 |
| **VAE 搭配** | 强制绑定 `vae-ft-mse-840000` 或模型自带 VAE | 修正色彩偏灰、高光溢出，保证肤色通透、金箔/星光特效层次 |
| **分辨率基准** | 512×768（竖版塔罗牌比例）→ 高清修复至 1024×1536 | 先小图跑逻辑，再 Hires. Fix 放大，显存与速度平衡 |
| **采样器/步数** | DPM++ 2M Karras / 20–30 步 / CFG 7 | 收敛快、细节稳，避免 Euler a 过度平滑导致纹理丢失 |

> **交叉引用**：[[stable-diffusion-beginner-guide]]「六脉神剑」模型维度、`[[stable-diffusion-architecture-overview]]` 环境与参数全景。

---

### 多 LoRA 叠加策略：风格解耦与权重编排

塔罗牌美女 = **人像底模 + 塔罗牌风格 LoRA + 细节增强 LoRA**（2–3 个 LoRA 叠加）

| LoRA 角色 | 推荐类型/来源 | 权重区间 | 作用 |
|-----------|---------------|----------|------|
| **风格主导** | `Tarot Style`、`Mystic Tarot`、`Arcana Art`（Civitai 搜「tarot」「arcana」） | 0.6–0.8 | 注入边框装饰、星象符文、复古纹理、色调偏移（暖金/深蓝/紫罗兰） |
| **人像保真** | `Realistic Face`、`Skin Texture`、`Detail Enhancer` | 0.3–0.5 | 守住五官结构、肤质毛孔、眼神光，防风格 LoRA 过强导致人像崩坏 |
| **可选增强** | `Gold Foil`、`Particle Glow`、`Ornamental Border` | 0.2–0.4 | 单点强化金箔、光粒、华丽边框等标志性元素 |

#### 叠加纪律（避坑核心）
1. **总权重 ≤ 1.2**：超过易出现伪像、色块、结构崩塌。
2. **先风格后人像**：在 WebUI「Additional Networks」面板按上表顺序添加，风格 LoRA 在上、人像 LoRA 在下，权重从高到低。
3. **单变量测试**：固定提示词、种子，逐个调节单个 LoRA 权重，记录「人像相似度 / 风格浓度 / 瑕疵度」三维打分，选取帕累托最优组合。
4. **触发词注入**：每个 LoRA 的 `trigger words` 必写入正向提示词（如 `<lora:TarotStyle_v1:0.7> tarot style, ornate border, celestial symbols`）。

> **交叉引用**：[[stable-diffusion-lora-finetuning-playbook]] 单件服装训练与过拟合策略、LoRA 训练全流程参数化复现路径。

---

### 提示词工程：塔罗牌美女的「结构化配方」

#### 正向提示词模板（可直接复用）

```text
(masterpiece, best quality, ultra-detailed:1.2),
1girl, solo, tarot card art, (beautiful detailed face:1.3), (mesmerizing eyes:1.2),
<lora:TarotStyle_v1:0.7> tarot style, ornate golden border, celestial symbols, zodiac signs, major arcana composition,
<lora:RealisticSkin_v2:0.4> photorealistic skin, subsurface scattering, pore detail, catchlight,
(wearing:1.1) mystical robe, intricate embroidery, jewelry, crown or headpiece,
background: starry night sky, cosmic dust, nebula, golden particles, floating runes,
lighting: volumetric, rim light, god rays, cinematic, mysterious atmosphere,
color palette: deep blue, gold, amethyst, crimson, metallic accents,
composition: vertical tarot card format, centered, rule of thirds, decorative frame
```

#### 负向提示词（固定池）

```text
(worst quality:2), (low quality:2), (normal quality:2), lowres, bad anatomy, bad hands, missing fingers, extra digit, fewer digits, cropped, worst face, mutation, deformed, ugly, blurry, text, watermark, signature, username, error, jpeg artifacts, cartoon, illustration, 3d, render, sketch, drawing, anime, manga, oversaturated, underexposed, overexposed, flat lighting, simple background, white background, modern clothing, casual wear
```

#### 关键控制点
- **权重语法**：`(keyword:weight)` 权重 1.0–1.3 微调核心特征（脸、眼睛、边框、材质）。
- **风格触发词必须全写**：漏写直接导致 LoRA 不生效。
- **分辨率标签**：`vertical tarot card format` 强制竖版构图，减少裁切废片。
- **光影/色彩锚定**：`volumetric lighting`、`golden particles`、`color palette` 锁定「神秘高级感」。

> **交叉引用**：[[chatgpt-brtr-prompt-framework]] BRTR 四步法生成结构化提示词、`[[ai-art-prompt-reverse-engineering]]` 从成品图反推参数、`[[midjourney-commercial-product-prompting]]` 商业出图关键词挖掘工作流。

---

### 生成参数与工作流标准化

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| **Sampling Method** | DPM++ 2M Karras | 收敛稳、细节锐 |
| **Sampling Steps** | 25 (首轮) → 30 (高清修复) | 步数过低细节糊，过高收益递减 |
| **CFG Scale** | 7 | 7–9 区间平衡提示词遵循与自由度 |
| **Denoising Strength (Hires. Fix)** | 0.35–0.45 | 保留小图构图，仅补细节与纹理 |
| **Hires. Fix Upscaler** | 4x-UltraSharp / ESRGAN_4x | 实测 UltraSharp 线条最锐、噪点最少 |
| **Batch Size / Count** | 4 / 4 (单次 16 张) | 显存允许下最大化并行，便于筛选 |
| **Seed** | -1 (随机) → 锁定优质种子复现 | 筛选出满意种子后固定，微调提示词/LoRA 权重做微变体 |

#### 最小可执行流程（SOP）
1. **加载底模 + VAE** → 2. **加载 2–3 个 LoRA 并设权重/触发词** → 3. **粘贴正/负向提示词模板** → 4. **设置上述参数** → 5. **Generate 16 张** → 6. **人工筛选 1–2 张优质种子** → 7. **固定种子，微调权重/提示词再跑 8 张** → 8. **最终挑选 3–5 张成品入库**。

---

### 出图筛选闭环：从「随机出图」到「随心定制」

#### 三维打分表（每张图 10 秒完成）
| 维度 | 1 分 | 3 分 | 5 分 | 权重 |
|------|------|------|------|------|
| **人像完整度** | 五官崩坏/断肢 | 轻微不对称/眼神涣散 | 结构精准、眼神有神、肤质真实 | 40% |
| **风格到位度** | 无塔罗感/纯写真 | 有边框/符文但融合生硬 | 边框/符文/光效/色彩浑然一体，一眼「塔罗牌」 | 40% |
| **商业可用度** | 有水印/瑕疵/版权风险元素 | 需简单 PS 修复 | 无需修图可直接交付/上架 | 20% |

#### 筛选纪律
- **单轮必出种子**：每批次至少锁定 1 个「人像完整度≥4、风格到位度≥4」的种子。
- **废片归因记录**：按「结构崩 / 风格弱 / 细节脏 / 构图偏」四类打标，下一轮针对性调参（如结构崩 → 降风格 LoRA 权重 / 加人像 LoRA；风格弱 → 增风格 LoRA 权重 / 补触发词）。
- **成品入库命名规范**：`tarot_{风格标签}_{种子}_{步数}_{主LoRA权重}.png`，便于复盘与复现。

#### 迭代节奏
- **Day 1–2**：跑通底模+单 LoRA，建立基准种子库（20+ 优质种子）。
- **Day 3–4**：双 LoRA 叠加，建立「人像+风格」双维帕累托前沿组合（5–8 套权重配置）。
- **Day 5–7**：三 LoRA 微调、提示词模板固化、批量出图筛选入库（目标：单日产出 30+ 合格成品）。

---

## 变现微项目落地清单

| 环节 | 动作 | 产出 |
|------|------|------|
| **选品定型** | 确定 3–5 套「大阿尔卡纳」人设（愚者、女祭司、皇后、恋人、星币骑士等） | 人设卡：提示词模板 + LoRA 组合 + 种子 |
| **批量生产** | 按人设卡日产 10–15 张成品，建立「塔罗牌美女素材库」 | 100+ 合格成品（分辨率 1024×1536，PNG） |
| **交付形态** | 1️⃣ 单张定制（9.9–29.9 元） 2️⃣ 全套 22 张打包（99–199 元） 3️⃣ 实体卡印刷代发（利润分成） | 标准化交付包：成品图 + 提示词卡 + 版权声明 |
| **获客渠道** | 小红书「塔罗牌/AI绘画」笔记引流 → 私域成交 / 闲鱼挂链接 / 淘宝虚拟商品 | 冷启动 3–5 天首单，单账号月入 1–3k 可复现 |

> **实证锚点**：林书 30 小时跑通全链路，飞书文档含完整参数表、LoRA 下载链接、废片归因案例库、变现话术模板。

---

## 常见坑位与避坑指南

| 症状 | 根因 | 一键修复 |
|------|------|----------|
| **五官崩坏/多指/断肢** | 风格 LoRA 权重过高、或未加人像保真 LoRA | 风格 LoRA 降 0.1–0.2、强制加 `RealisticSkin` 0.4、开启 `ADetailer` 面部/手部修复 |
| **图像偏灰/偏暗/色调不对** | VAE 缺失或不匹配、CFG 过低 | 强制加载 `vae-ft-mse-840000`、CFG 调至 7–8、正向补 `golden lighting, vibrant colors` |
| **塔罗边框/符文不显示** | 触发词漏写、风格 LoRA 权重过低 | 检查每个 LoRA 触发词全写入正向、风格 LoRA 权重升至 0.7+ |
| **高清修复后纹理变糊/出现伪像** | Denoising Strength 过高 / Upscaler 不适 | Denoising 降至 0.35、换 4x-UltraSharp、关闭 `Face Restore`（由 ADetailer 接管） |
| **批量出图重复率高/缺乏变化** | Seed 固定未开变体、提示词缺乏扰动 | 启用 `Variation Seed` / `Variation Strength 0.1–0.2`、在提示词尾部加 `(random seed:1.1)` 或微调 LoRA 权重 ±0.05 |

---

## 进阶延展方向

1. **ControlNet 锁构图**：加载 `canny` / `depth` / `openpose` 三选一，锁定塔罗牌竖版构图与人物姿态，实现「同人设、多牌面、零崩坏」量产。  
   → 交叉 `[[stable-diffusion-lora-finetuning-playbook]]` ControlNet depth 姿态控制实战细节。

2. **动态塔罗牌视频**：成品图 → `AnimateDiff` / `SVD` / `Runway Gen-2` 生成 4 秒微动效（星尘流动、光晕呼吸、符文浮现），做抖音/视频号「每日一牌」系列，引流私域变现。  
   → 交叉 `[[ai-healing-landscape-video-playbook]]` 静转动工作流、`[[short-drama-cps-low-barrier-playbook]]` 素材批量化逻辑。

3. **LoRA 微调自有风格**：用 20–30 张精修成品反向训练专属 `TarotLin_v1` LoRA，降低对公开模型依赖，形成 IP 护城河。  
   → 交叉 `[[stable-diffusion-lora-finetuning-playbook]]` 单件服装训练全流程、过拟合策略与商业化定价参考。

4. **多模态交互产品**：接入 LLM（ChatGPT/本地大模型）做「AI 塔罗解牌」：用户提问 → LLM 抽牌 + 生成解读文案 → SD 实时出对应牌面图 → 合成图文/视频交付。  
   → 交叉 `[[ai-agents-paradigm-shift-software-2]]` Router Assistant 任务编排、`[[chatgpt-role-instruction-framework]]` 双智能体架构落地。

---

## 关联知识页面速查

| 页面 | 关联点 |
|------|--------|
| [[stable-diffusion-beginner-guide]] | 新手六脉神剑、最小闭环、ControlNet 亮度模型三大微项目（含隐藏光影图、隐形文字、塔罗牌美女） |
| [[stable-diffusion-lora-finetuning-playbook]] | LoRA 训练全流程、过拟合策略、ControlNet depth 姿态控制、商业化定价 |
| [[stable-diffusion-architecture-overview]] | 环境、参数、模组、脚本、插件、提示词六大维度全景图 |
| [[ai-art-prompt-reverse-engineering]] | 从成品图反推提示词/参数/LoRA 组合的三类工具链与方法路径 |
| [[chatgpt-brtr-prompt-framework]] | BRTR 四步法生成结构化提示词、指令引导词自检机制 |
| [[sd-hidden-light-shadow-tutorial-feishu-archive]] | ControlNet 亮度模型零门槛教程（Colab 云端跑通） |
| [[sd-hidden-text-traffic-diversion-playbook]] | 隐形文字/藏字图引流私域实操方法论 |
| [[ai-creative-typography-playbook]] | ControlNet 创意字四大形态制作流程与变现思路 |

---

## 待补读情报源登记

| 来源 | 形式 | 核心缺口 | 优先级 |
|------|------|----------|--------|
| 林书飞书文档 `TcQHdSlv4oacbUxNi9WcBHr5nmb` | 飞书文档 | 完整参数表、LoRA 下载链接、废片归因案例库、变现话术模板、30 小时每日复盘细节 | P0 |

> **标注**：上述飞书链接在评论区曾反馈「打不开」，需确认权限或获取导出版本。后续补读后将把细节拆解入各对应小节，形成可直接复制的「参数表 + 提示词模板 + LoRA 清单 + 避坑对照表」四件套。

---

## 更新日志

- **2024-01-15** 创建页面，基于林书 30 小时实战复盘沉淀「基础模型选型 → 多 LoRA 叠加 → 提示词工程 → 出图筛选闭环」完整链路，补入三维打分表、SOP、变现微项目清单、常见坑位对照表，建立与既有 SD/LoRA/提示词工程页面的交叉引用网络。

## 来源

- [20230905_32_derep](../sources/20230905_32_derep.md)
