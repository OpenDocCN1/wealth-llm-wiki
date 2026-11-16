---
title: 小说推文动漫视频全自动生产实战手册
description: 系统梳理基于 GPT 与 Stable Diffusion 的小说推文动漫视频全自动生产流程，覆盖文生图、视频合成、批量分发的低门槛变现闭环
category: agent-engineering
tags:
- 小说推文
- 动漫视频
- GPT
- Stable Diffusion
- 全自动流程
- 低门槛变现
- 内容工厂
- AI绘画
date: 2025-01-15
updated: '2026-11-16'
---

## 核心价值主张

这套方案的核心优势在于 **「全自动 + 低门槛 + 双轨复用」**：
- **全自动**：从文本到成片无需人工逐帧干预，适合批量化生产
- **低门槛**：仅需 GPT 账号、稳定网络环境、Stable Diffusion 本地/云端部署、作者开源程序
- **双轨复用**：同一套管线既能产出小说推文动漫视频，也能生成美女图片等泛素材，资产复用率高

> ⚠️ **环境限制**：作者仅在 Windows 上实测跑通；macOS 理论可行但无实测保障，遇到环境差异导致的报错需自行排查。

## 全链路技术架构

```mermaid
flowchart LR
    A[小说文本] --> B[GPT 结构化拆解\n分镜/提示词/旁白]
    B --> C[Stable Diffusion 批量生图\nControlNet 锁定角色一致性]
    C --> D[视频合成层\nRemotion / 剪映API / FFmpeg]
    D --> E[成片输出]
    E --> F[多平台分发\n抖音/视频号/小红书/快手]
    
    style A fill:#e8f5e9
    style F fill:#fff3e0
```

### 文本预处理与分镜拆解（GPT 层）
- **输入**：原始小说章节或推文文案
- **Prompt 策略**：
  - 角色画像固化（外貌、服装、神态关键词）
  - 分镜表输出：镜头序号、画面描述、台词/旁白、时长、SD 提示词、负面提示词
  - 结构化输出为 JSON/CSV，直接喂给下游自动化脚本
- **关键控制点**：
  - 同一角色跨镜头一致性 → 在系统提示词中植入「角色标签库」，强制 GPT 复用
  - 节奏把控：每镜 3–5 秒，单集 30–60 镜头，总时长 2–3 分钟

### 批量生图（Stable Diffusion 层）
| 环节 | 关键配置 | 复用页 |
|------|----------|--------|
| 基础模型 | 动漫风底模 | [[stable-diffusion-beginner-guide]] |
| 姿态/构图控制 | ControlNet (OpenPose + Canny + Depth) | [[stable-diffusion-advanced-practical-guide]] |
| 角色一致性 | LoRA 微调 / IP-Adapter / Reference Only | [[ai-virtual-model-garment-restoration-limits]] |
| 提示词工程 | 结构化标签 + 质量词 + 风格词 | [[midjourney-commercial-product-prompting]]、[[ai-art-prompt-reverse-engineering]] |
| 批量参数 | `--n_iter` / `x/y/z plot` / Headless CLI | [[stable-diffusion-colab-batch]] |

> 💡 **低成本替代**：无本地显存可用 Google Colab / AutoDL / RunPod 云端跑批，参考 [[stable-diffusion-colab-batch]] 零门槛云端工作流。

### 视频合成与后处理
- **方案 A（代码化）**：Remotion + Node.js → 可版本控制、参数化、CI/CD 集成，参考 [[codex-remotion-video-pipeline]]
- **方案 B（低代码）**：剪映专业版 / CapCut API + 模板 → 适合非技术团队快速上手
- **通用增强**：
  - 关键帧缩放/平移（Ken Burns 效果）增加动感
  - 字幕自动对齐旁白时间轴
  - 背景音乐 / 音效 / 旁白（可接入 TTS，参考 [[ai-voice-tts-tool-project-playbook]]）
  - 去水印、画质增强（Real-ESRGAN / Topaz）

### 分发与变现闭环
| 渠道 | 玩法 | 关联页 |
|------|------|--------|
| 抖音/快手 | 小程序推文授权（小说推文平台 CPS） | [[douyin-monetization-models-map]] |
| 视频号 | 视频号推文挂载 / 私域引流 | [[video-account-custom-product-7day-case]] |
| 小红书 | 图文+视频双轨种草，评论区/私信导流 | [[xiaohongshu-novel-promotion-playbook]] |
| 矩阵号 | 多账号轮播、素材复用、去重 | [[cps-video-production-rules]]、[[matrix-content-platform-seeding-selection]] |

## 环境准备清单（最小可行版）

| 项 | 规格/来源 | 备注 |
|----|-----------|------|
| GPT 账号 | GPT-4 / GPT-3.5 / 兼容 API | 需支持长上下文与结构化输出 |
| 网络 | 稳定「魔法」 | 全链路均需访问外部 API/模型下载 |
| Stable Diffusion | 本地（RTX 3060 12G+ 推荐）或云端 | 已配置 ControlNet、LoRA、IP-Adapter |
| 作者程序 | 飞书文档内开源脚本 | 见 [[auto-novel-promotion-anime-video-feishu-archive]] |
| 存储 | 50 GB+ 空余 | 素材、中间帧、成片占用大 |

## 常见坑点与规避

| 症状 | 根因 | 规避动作 |
|------|------|----------|
| 角色跨镜头崩坏 | 提示词未固化 / 无一致性控制 | 强制角色标签库 + ControlNet OpenPose + LoRA |
| 生图速度成瓶颈 | 单张 10s+、批量跑不动 | 降采样→高清修复、云端多实例并行、SDXL Turbo / LCM 加速 |
| 视频判重/限流 | 素材高度同质化 | 镜头顺序打乱、肯氏特效参数化、随机字体/配色/音效 |
| 平台风控封号 | 同 IP/设备批量发布 | 指纹浏览器 + 住宅 IP + 一机一卡一号，参考 [[wechat-account-farm-isolation]] |
| 链接失效/权限变更 | 飞书/网盘链接被和谐 | 及时归档核心脚本至私有仓库，建立本地知识库 |

## 进阶演进路线图

1. **MVP（Week 1-2）**：跑通单条视频全流程，验证 CPS 转化
2. **标准化（Week 3-4）**：Prompt 模板库、参数配置表、SOP 文档化
3. **工具化（Month 2）**：将核心节点封装为 Skill/WorkBuddy 插件，接入 [[ai-workbench-business-pipeline]]
4. **矩阵化（Month 3+）**：多账号调度、素材池复用、数据复盘闭环，参考 [[content-factory-rpa-ai-playbook]]
5. **产品化（Month 6）**：对外输出「推文视频代做/陪跑/软件授权」三条变现线，参考 [[ai-ppt-order-sop]]、[[fde-first-order-and-client-screening]]

## 交叉引用速查

- 情报源登记：[[auto-novel-promotion-anime-video-feishu-archive]]
- SD 进阶商业落地：[[stable-diffusion-advanced-practical-guide]]
- AI 内容工厂四模块架构：[[content-factory-rpa-ai-playbook]]
- 视频流水线代码化：[[codex-remotion-video-pipeline]]
- 矩阵号分发纪律：[[matrix-content-platform-seeding-selection]]
- 虚拟模特/角色一致性：[[ai-virtual-model-garment-restoration-limits]]
- TTS 旁白工具站：[[ai-voice-tts-tool-project-playbook]]
- 账号环境隔离：[[wechat-account-farm-isolation]]、[[fingerprint-browser-multi-account-isolation]]
- 小说推文平台侧视角：[[wen-teacher-novel-promotion-platform-perspective-feishu-archive]]
- 小红书小说推文实操：[[xiaohongshu-novel-promotion-playbook]]

## 待补读与验证清单

- [ ] 飞书文档完整脚本与参数配置表
- [ ] 作者实测的单条视频产出耗时、显存占用、通过率数据
- [ ] 不同小说题材（言情/玄幻/悬疑）的 Prompt 模板差异化
- [ ] 云端部署成本测算（AutoDL/RunPod 单条视频成本）
- [ ] 多平台分发的去重参数矩阵（缩放/裁剪/滤镜/音频指纹）

> 📌 **提醒**：飞书链接历史曾出现权限关闭、网盘和谐情况，建议**首次访问即全量下载/归档**核心资产至本地或私有仓库，避免单点失效。

## 来源

- [20230711_126_derep](../sources/20230711_126_derep.md)
