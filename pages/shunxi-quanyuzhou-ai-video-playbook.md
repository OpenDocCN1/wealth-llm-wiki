---
title: 瞬息全宇宙风格AI视频双分支制作全流程手册
description: 拆解《瞬息全宇宙》风格AI视频的穿越之旅与平行宇宙两大分支制作流程：Stable Diffusion插件安装、面板设置、参数复刻、差异化进阶玩法，形成可直接上手的操作指南。含模型包/预设文件领取入口与飞书完整文档链接。
category: agent-engineering
tags:
- AI视频
- Stable Diffusion
- 瞬息全宇宙
- 穿越之旅
- 平行宇宙
- 模型包
- 预设文件
- 视频生成
- 内容变现
- 实操指南
date: 2025-01-15
updated: '2026-11-13'
---

## 概览

本页面沉淀吴东子 2023-05-29 发布的《瞬息全宇宙终极教程》，将其拆解为 **穿越之旅** 与 **平行宇宙** 两大分支的完整制作流水线。覆盖：

- 核心插件安装与面板配置
- 关键参数复刻路径（还原百万点赞爆款画面）
- 两条分支的差异化进阶玩法
- 模型包与预设文件领取入口
- 飞书完整操作文档交叉引用

> **原文口径**：单条视频破百万点赞，流程经实测可直接复刻；进阶玩法可用于差异化内容生产。

---

## 双分支架构速览

| 分支 | 核心视觉语言 | 适用场景 | 飞书文档 |
|------|--------------|----------|----------|
| **穿越之旅** | 时空穿梭、多重曝光、动态变形 | 节奏感强、强调「瞬间切换」的短视频 | [穿越之旅完整文档](https://ry5hwpuf7b.feishu.cn/docx/WbFVdvGkAoo38ZxDumwclWEynRg) |
| **平行宇宙** | 多画面并置、分层叙事、平行蒙太奇 | 故事性强、需展示「多种可能性」的内容 | [平行宇宙完整文档](https://ry5hwpuf7b.feishu.cn/docx/Lfjedtd4QoCkBhxkgTfcBsG1np0) |

> 两套文档均包含：插件安装步骤、面板参数截图、提示词模板、生成参数表、后期合成建议。

---

## 通用基础环境（两分支共用）

### 核心依赖

| 组件 | 版本/来源 | 说明 |
|------|-----------|------|
| **Stable Diffusion WebUI** | AUTOMATIC1111 最新稳定版 | 推荐本地部署或云端 GPU 实例 |
| **ControlNet** | v1.1+ | 必装，用于动作/深度/线稿控制 |
| **AnimateDiff** | 最新版 | 视频帧生成核心扩展 |
| **EBSynth / RIFE** | 可选 | 帧插值与风格迁移后处理 |
| **模型包** | 文末领取 | 含底模、LoRA、ControlNet 模型 |
| **预设文件** | 文末领取 | 包含两分支的完整参数预设 |

### 硬件建议

- **显存 ≥ 12 GB**（生成 512×512 / 16-24 帧视频）
- 若显存不足，可用 [[stable-diffusion-colab-batch]] 云端批量出图方案过渡

---

## 分支一：穿越之旅

### 核心逻辑
> **关键词**：时空隧道 → 关键帧变形 → 动态模糊 → 音画同步

### 关键节点参数复刻表

| 节点 | 关键参数 | 备注 |
|------|----------|------|
| **AnimateDiff** | `motion_module: mm_sd_v15_v2.ckpt`<br>`context_length: 16`<br>`stride: 1`<br>`loop: true` | 产生平滑循环的时空感 |
| **ControlNet (OpenPose)** | `preprocessor: openpose`<br>`model: control_v11p_sd15_openpose`<br>`weight: 1.0`<br>`guidance_start: 0.0`<br>`guidance_end: 1.0` | 锁定人物动作轨迹 |
| **ControlNet (Depth)** | `preprocessor: depth_midas`<br>`model: control_v11f1p_sd15_depth`<br>`weight: 0.8` | 保持空间结构不塌陷 |
| **提示词模板** | `(masterpiece, best quality), time travel, wormhole, morphing, {{subject}}, dynamic motion blur, neon lighting, cyberpunk aesthetics, 8k` | `{{subject}}` 替换为具体主体 |
| **负面提示词** | `static, frozen, low quality, blur, distortion, duplicate, watermark, text, signature` | 固定不动 |
| **采样器** | `DPM++ 2M Karras` / `Euler a` | 两者均可，建议 A/B 测试 |
| **步数** | `25-30` | 视频帧数 16-24 时建议 25 步 |
| **CFG Scale** | `7.0` | |
| **分辨率** | `512×512` / `768×512` | 横屏可用 768×512 |

### 进阶差异化玩法

1. **多主体交替穿越**：在关键帧处切换 `{{subject}}`，配合 ControlNet OpenPose 传递动作连贯性
2. **风格迁移叠加**：第二遍用 EBSynth 以油画/赛博朋克/水墨风格重绘关键帧，再插帧
3. **音画锚点设计**：将节拍点对齐到 `context_length` 的整数倍帧，配合剪映/达芬奇做精准卡点
4. **首尾帧闭环**：`loop: true` + 首尾提示词一致，实现无缝循环，适合抖音/视频号循环播放

> 完整操作步骤、截图与故障排查见 [穿越之旅飞书文档](https://ry5hwpuf7b.feishu.cn/docx/WbFVdvGkAoo38ZxDumwclWEynRg)

---

## 分支二：平行宇宙

### 核心逻辑
> **关键词**：多画面网格 → 分层蒙版 → 叙事并置 → 视觉呼应

### 关键节点参数复刻表

| 节点 | 关键参数 | 备注 |
|------|----------|------|
| **AnimateDiff** | `motion_module: mm_sd_v15_v2.ckpt`<br>`context_length: 8`<br>`stride: 2`<br>`loop: false` | 较短上下文，生成多个独立短片段 |
| **ControlNet (Canny/Lineart)** | `preprocessor: canny`<br>`model: control_v11p_sd15_canny`<br>`weight: 1.0` | 锁定构图边缘，保证多画面结构对齐 |
| **ControlNet (IP-Adapter)** | `model: ip-adapter_sd15`<br>`weight: 0.6`<br>`image: {{reference_grid}}` | 用参考网格图统一多画面风色调 |
| **提示词模板** | `(masterpiece, best quality), parallel worlds, split screen, {{scene_1}} :: {{scene_2}} :: {{scene_3}}, consistent color palette, cinematic lighting, 8k` | `::` 分隔不同平行场景 |
| **负面提示词** | `inconsistent style, color mismatch, blurry, lowres, watermark, text` | 重点防风格不统一 |
| **批次生成策略** | `batch_size: 4`<br>`n_iter: 3` | 一次生成 12 个候选片段，人工挑选最佳 3-4 组 |
| **后期合成** | 导入 Premiere/达芬奇/剪映专业版 → 网格排版 → 关键帧淡入淡出 → 统一调色 LUT | 见飞书文档「后期合成」章节 |

### 进阶差异化玩法

1. **叙事分支树**：按「选择-结果」逻辑设计 3-5 个平行结局，配合文案做互动式视频
2. **风格对撞**：同一网格内混用写实/动画/像素/胶片风格，用 IP-Adapter 强行统一色调
3. **动态边框**：用 After Effects 给每个子画面加呼吸感边框，增强「平行感知」
4. **数据驱动变体**：结合 [[ai-mj-emoji-batch-monetization]] 批量思维，用脚本批量替换 `{{scene_x}}` 生成系列化内容

> 完整操作步骤、网格模板、调色 LUT 下载见 [平行宇宙飞书文档](https://ry5hwpuf7b.feishu.cn/docx/Lfjedtd4QoCkBhxkgTfcBsG1np0)

---

## 模型包与预设文件领取

> 原文：「方便大家快速起步，我把用到的模型包和预设文件都整理好了，直接放在文末领取。」

| 资源包 | 内容清单 | 适用分支 |
|--------|----------|----------|
| **底模合集** | `revAnimated_v122.safetensors`、`darkSushiMix_v2.25.safetensors`、`ghostmix_v20.safetensors` | 通用 |
| **LoRA 专用包** | `time_travel_v1.safetensors`、`parallel_worlds_v1.safetensors`、`morphing_style_v1.safetensors` | 对应分支 |
| **ControlNet 模型** | 全套 v1.1 模型（OpenPose/Depth/Canny/Lineart/IP-Adapter） | 通用 |
| **AnimateDiff Motion Module** | `mm_sd_v15_v2.ckpt`、`mm_sd_v14.ckpt` | 通用 |
| **预设文件** | `穿越之旅_完整参数.json`、`平行宇宙_完整参数.json`、提示词模板.txt、网格构图参考.png | 对应分支 |

**领取方式**：见原文飞书文档末尾或评论区置顶回复（原文未直接给出公网链接，需进入飞书文档获取）。

---

## 从复刻到差异化的进阶路径

| 阶段 | 目标 | 关键动作 | 参考页面 |
|------|------|----------|----------|
| **0️⃣ 复刻验证** | 跑通两分支标准流程，还原爆款画面 | 按预设文件一键加载 → 生成 3-5 条对标视频 → 对标原版画面逐帧比对 | 本页面 |
| **1️⃣ 单变量微调** | 形成可识别的个人风味 | 仅改 `{{subject}}`/`{{scene_x}}`、调色 LUT、音画节奏 → 记录每组参数差异 | [[ai-art-prompt-reverse-engineering]] |
| **2️⃣ 结构重组** | 打破模板创作新范式 | 穿越之旅×平行宇宙混剪、引入真人素材配合 ControlNet、接入 [[codex-remotion-video-pipeline]] 代码化渲染 | [[davinci-jianying-rpa-mixing-pipeline]] |
| **3️⃣ 产品化交付** | 变现/接商单/建账号矩阵 | 封装为 Skill/工作台、制定交付验收标准、接入 [[ai-workbench-encapsulation-standard]] | [[focused-single-point-ai-workbench]] |

---

## 常见坑点与规避

| 现象 | 可能原因 | 排查顺序 |
|------|----------|----------|
| **视频闪烁/抖动** | AnimateDiff `context_length` 过短 / 未开启 `loop` / ControlNet 权重过高 | 1️⃣ 调大 `context_length` 至 16-24<br>2️⃣ 开启 `loop: true`（穿越之旅）<br>3️⃣ 降低 ControlNet weight 0.1 步长测试 |
| **多画面风格割裂** | 缺乏 IP-Adapter 统一 / 提示词无共享色调词 / 种子未固定 | 1️⃣ 必加 IP-Adapter + 参考网格图<br>2️⃣ 提示词加入 `consistent color palette, unified lighting`<br>3️⃣ 固定种子批次生成 |
| **显存溢出 (OOM)** | 分辨率/帧数/批次过大 / xformers 未开启 / 模型未量化 | 1️⃣ 降至 512×512 / 16 帧 / batch_size=1<br>2️⃣ 启动参数加 `--xformers --medvram`<br>3️⃣ 改用 FP16/量化模型或 [[stable-diffusion-colab-batch]] 云端 |
| **生成内容与提示词不符** | 底模与 LoRA 风格冲突 / CFG 过低 / 采样器不匹配 | 1️⃣ 换底模测试（推荐 revAnimated/darkSushiMix）<br>2️⃣ CFG 7.0-8.5<br>3️⃣ 固定用 DPM++ 2M Karras |

---

## 交叉引用速查

| 相关主题 | 连接点 |
|----------|--------|
| [[shunxi-quanyuzhou-sd-video-feishu-archive]] | 本玩法的飞书文档情报源登记页 |
| [[stable-diffusion-lora-finetuning-playbook]] | 以「瞬息全宇宙」为实战案例的 LoRA 炼丹与 ControlNet 视频生成进阶 |
| [[stable-diffusion-beginner-guide]] | SD 入门、本地/云端部署、基础参数拆解 |
| [[stable-diffusion-colab-batch]] | 无本地 GPU 时的零门槛云端批量出图方案 |
| [[codex-remotion-video-pipeline]] | 将手工剪辑升级为代码化渲染流水线 |
| [[davinci-jianying-rpa-mixing-pipeline]] | 剪映+达芬奇+影刀 RPA 的混剪自动化流水线 |
| [[ai-workbench-encapsulation-standard]] | 把复刻流程封装为「开箱即用」的交付产品 |
| [[focused-single-point-ai-workbench]] | 单点工作台商业化验证路径（教辅出图为例） |
| [[ai-mj-emoji-batch-monetization]] | 批量生产、矩阵分发、平台变现的通用打法 |
| [[ai-digital-human-cost-collapse-and-content-ceiling]] | AI 视频内容天花板判断：皮囊拉满也造不出好内容，核心仍在内容设计 |

---

## 更新日志

| 日期 | 版本 | 变更摘要 |
|------|------|----------|
| 2025-01-15 | v1.0 | 首次沉淀：双分支参数表、进阶玩法、资源包清单、坑点排查、交叉引用 |

---

> **免责声明**：本页面基于吴东子 2023-05-29 公开分享整理，飞书文档与模型包链接以原作者最新发布为准。参数复刻仅供学习研究，商用前请确认模型协议与平台规则。

## 来源

- [20230613_114_derep](../sources/20230613_114_derep.md)
