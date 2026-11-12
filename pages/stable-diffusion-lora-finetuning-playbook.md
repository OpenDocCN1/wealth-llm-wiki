---
title: Stable Diffusion LoRA 炼丹保姆级教程与一站式整合包
description: 沉淀吴东子保姆级 LoRA 炼丹教程与一站式整合包，梳理 LoRA 功能简介、炼丹方法、实操案例及真人模特/商业产品模型定制流程，补充《瞬息全宇宙》病毒视频风格作为实战应用案例，关联
  ControlNet 视频生成、预设文件复用与百万点赞复刻路径
category: agent-engineering
tags:
- Stable Diffusion
- LoRA
- ControlNet
- 真人模特定制
- 模型微调
- 保姆级教程
- 一站式整合包
- 瞬息全宇宙
- 病毒视频
- 预设文件复用
- agent-engineering
date: 2026-07-05
updated: '2026-11-13'
---

## 概述

吴东子从 Stable Diffusion 的实用功能中提炼出两大核心：LoRA 和 ControlNet。LoRA 用于将生活中遇到的人、物件炼成专属模型；ControlNet 用于更精准操控模型。两者配合可让 SD 从玩具变为工具，实现真人模特和商业产品模型的定制。

作者已全流程自测验证，并整理成保姆级教学。本篇聚焦 LoRA 炼丹，ControlNet 讲解后续推出。

与既有入门路径可对照 [[stable-diffusion-beginner-guide]]，云端批量出图实践可参考 [[stable-diffusion-colab-batch]]。

## 功能简介

LoRA 的核心价值在于把特定主体固化为可调用的专属模型。文章指出，学会 SD 之后的关键是从尝鲜走向为我所用，而 LoRA 正是实现个体化定制的入口。

相关 AI 模特生产线思路可参见 [[ai-ecommerce-mj-model-production]]，虚拟模特变现闭环与能力边界见 [[ai-virtual-model-ecommerce-photo-archive]] 与 [[ai-virtual-model-garment-restoration-limits]]。

## 炼丹方法

教程包含 LoRA 的功能简介与具体炼丹方法。作者强调步骤可照做，基本可学会。具体操作本体存放于飞书整合包文档中。

## 实操案例

文章配套实操案例，示范如何用 LoRA 将真人或物件炼成模型。整合包内提供相关模型与工具。

## 真人模特与商业产品模型定制流程

结合 LoRA 与 ControlNet 的配合思路，可实现：
- 真人模特定制：把特定人物炼成专属 LoRA，实现可控人像生成
- 商业产品模型化：将产品物件炼成模型用于电商主图、宣传物料

该路径与电商影像 AI 虚拟模特的服饰还原与命中率边界形成互补。

## 《瞬息全宇宙》病毒视频风格实战案例

### 背景与传播数据

2023 年 5 月抖音上「瞬息全宇宙」风格疯狂刷屏，单条视频即可破百万点赞，各路创作者纷纷挂上同款标签。吴东子耗时数天将完整流程整理为可直接上手的操作指南，包含两大分支玩法与配套模型包、预设文件。

### 两大分支玩法

#### 穿越之旅

- 核心效果：人物/物体在不同时空、不同风格场景间无缝穿梭，保持主体一致性
- 技术要点：LoRA 固化主体外貌 + ControlNet (OpenPose/Depth/Canny) 控制姿态与构图 + AnimateDiff/Deforum 类视频生成管线实现帧间连贯
- 适用场景：个人 IP 形象多风格展示、角色多宇宙设定可视化、短视频强钩子开头

#### 平行宇宙

- 核心效果：同一主体在平行世界呈现截然不同的人生轨迹/风格（如赛博朋克版、蒸汽朋克版、水墨版、像素版并列）
- 技术要点：同一 LoRA 权重下，通过切换 Prompt 风格关键词 + ControlNet 引导图批量生成多风格关键帧，再经视频插帧工具合成分屏/快切
- 适用场景：概念设计多方案对比、角色设定集可视化、账号人设多面性展示

两份完整图文教程分别对应飞书文档：
- 穿越之旅：`https://ry5hwpuf7b.feishu.cn/docx/WbFVdvGkAoo38ZxDumwclWEynRg`
- 平行宇宙：`https://ry5hwpuf7b.feishu.cn/docx/Lfjedtd4QoCkBhxkgTfcBsG1np0`

### 预设文件与模型包复用机制

作者将全流程所需资源打包提供，实现「下载即用、零配置复刻」：

| 资源类型 | 内容 | 复用价值 |
|----------|------|----------|
| **底模** | 针对该风格调教的 SD 1.5 / SDXL 底模 | 免去自行筛选底模的试错成本 |
| **LoRA** | 主体固化 LoRA（含训练参数记录） | 直接加载即得一致性主体，可微调权重做风格插值 |
| **ControlNet 预设** | OpenPose/Depth/Canny/LineArt 等预处理器参数模板 | 一键复用姿态控制、线稿控制、深度控制配置 |
| **Prompt 预设** | 两大分支对应的正/负向提示词模板、风格关键词库 | 复制粘贴即出同款画面，微改关键词即做差异化 |
| **视频生成管线参数** | AnimateDiff/Deforum/Stable Video Diffusion 关键参数表 | 帧率、插帧强度、运动幅度等直接沿用爆款参数 |
| **后期合成预设** | 剪映/达芬奇/After Effects 调色 LUT、转场预设、音效卡点标记 | 从生图到成片全链路参数化，便于批量化产出 |

> **复用纪律**：首次复刻建议全参数对标跑通「基准版」；第二轮起仅在 Prompt 风格词、ControlNet 引导图、LoRA 权重三个变量中单变量调整，形成可追溯的迭代日志。

### 百万点赞复刻路径

1. **环境就绪**：本地部署 SD WebUI（含 ControlNet、AnimateDiff 扩展）或使用 Colab 零门槛云端环境（参考 [[stable-diffusion-colab-batch]]）
2. **资源导入**：下载飞书文档末尾网盘链接中的模型包，按目录结构放入 `models/Stable-diffusion`、`models/Lora`、`extensions/sd-webui-controlnet/models` 对应目录
3. **基准版跑通**：
   - 加载指定底模 + 主体 LoRA（权重 0.7~0.9）
   - 打开 ControlNet，载入预设配置（OpenPose 全身/Depth 全景）
   - 粘贴预设 Prompt，生成 16~24 张关键帧
   - 送入 AnimateDiff/Deforum 生成 2~4 秒视频片段
   - 用预设剪映/达芬奇模板完成调色、转场、音效卡点
4. **差异化迭代**：
   - 变量 A：替换主体 LoRA（炼制新角色/物件，参考本页「炼丹方法」）
   - 变量 B：改写风格关键词（赛博朋克→水墨→像素→黏土）
   - 变量 C：换 ControlNet 引导图（同动作不同构图/不同动作同构图）
   - 变量 D：调整视频管线运动幅度/插帧强度
5. **分发与复盘**：
   - 多平台同步发布（抖音/视频号/小红书/TikTok），记录完播率、点赞率、转发率
   - 复盘模板见 [[cps-video-production-rules]]「控制变量约束文案改动」思路迁移至此

### 与 ControlNet 视频生成的关联

- ControlNet 在视频管线中承担「帧间一致性守门人」角色：OpenPose 锁定骨骼、Depth 锁定空间结构、Canny/LineArt 锁定轮廓线稿
- 本案例实战验证：**单 ControlNet 模式下 OpenPose+Depth 双控最稳**；多 ControlNet 叠加需降低各自权重（建议 0.6~0.8）防止过拟合导致画面僵硬
- 进阶可接入 [[codex-remotion-video-pipeline]] 代码化渲染管线，将参数表转为 TypeScript 配置，实现批量化、可版本控制的视频产出

## 一站式整合包

作者将教程所需整合包和相关模型打包存放于网盘，链接见原文飞书文档。整理工作被描述为耗费心血。

《瞬息全宇宙》两大分支的模型包、预设文件、视频管线参数表均包含在内，实现从炼丹到成片的全链路「拎包入住」。

## 社群反馈与后续计划

评论区反馈积极，有“大佬出品必属精品”“插眼等换显卡”“膜拜大佬”等留言。赚钱的龙哥将该篇加为精华，并建议制作视频版。

作者吴东子回应可做视频，并考虑后续把视频放进飞书链接。龙哥建议视频先发给鱼丸，合适的话由鱼丸或他发布。

## 交叉引用

- 入门与底模 LoRA 提示词资源可参考 [[stable-diffusion-beginner-guide]]
- 云端零门槛批量出图实践见 [[stable-diffusion-colab-batch]]
- AI 作画工具分轨与灵感检索见 [[ai-art-inspiration-tool-directory]]
- 提示词反向工程与风格复现方法见 [[ai-art-prompt-reverse-engineering]]
- CPS 视频规则化生产与控制变量思路见 [[cps-video-production-rules]]
- 代码化视频渲染管线参考 [[codex-remotion-video-pipeline]]
- 贴图号内容 SOP 与人机协作边界见 [[tietu-human-machine-collaboration-sop]]

## 来源

- [20230613_026_derep](../sources/20230613_026_derep.md)
- 吴东子《瞬息全宇宙终极教程，手把手教你做出百万点赞视频》（2023-05-29）
- [20230613_114_derep](../sources/20230613_114_derep.md)
