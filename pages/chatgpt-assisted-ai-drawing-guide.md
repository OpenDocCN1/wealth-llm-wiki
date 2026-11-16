---
title: ChatGPT 辅助 AI 绘图提示词生成实战指南
description: 清风 5 天实测复盘：如何用 ChatGPT 生成提示词辅助 Midjourney/Stable Diffusion 等 AI 绘图工具出图，含避坑经验与可复用工作流
category: agent-engineering
tags:
- ChatGPT
- AI绘画
- Midjourney
- Stable Diffusion
- 提示词工程
- 实测复盘
- 工作流沉淀
- 避坑指南
date: 2023-07-28
updated: '2026-11-16'
---

## 概览

本页面沉淀自清风（@清风）2023-07-28 发布的《ChatGPT 如何辅助做图》5 天实测复盘。核心主线是**用 ChatGPT 作为「提示词工程师」**，为 Midjourney、Stable Diffusion 等生成式绘图工具产出高质量、可复用的提示词，从而把「随机出图」转向「可控商单级出图」。

> 原文链接：[腾讯文档完整版](https://docs.qq.com/doc/DRU1DRWZSY3dEaWdL)

## 核心定位与适用场景

| 维度 | 说明 |
|------|------|
| **角色定位** | ChatGPT = 提示词生成器 + 参数结构化助手 + 迭代优化教练 |
| **下游工具** | Midjourney (Discord/Web)、Stable Diffusion (WebUI/Colab/本地部署)、Niji、DALL·E 3 等 |
| **适用人群** | 想把 AI 绘图从「盲盒」变成「可复现生产力」的内容创作者、电商运营、插画外包、自媒体配图需求方 |
| **核心收益** | 降低提示词编写门槛、缩短试错周期、沉淀可复用提示词模板库、实现「人指挥、机器跑参数」的分工闭环 |

## 天实测路径复盘

### Day 1：建立认知基线 —— ChatGPT 能做什么、不能做什么
- **能做**：按结构拆解画面要素（主体、环境、光影、风格、镜头、参数），输出符合 MJ/SD 语法的提示词；按「角色+任务+约束」模板生成可直接复制的 Prompt；对已有图做反向拆解（配合 `/describe` 或多模态输入）。
- **不能做**：直接出图（ChatGPT 无生图能力）、替代审美判断、保证首次出图完美、处理极长上下文中的一致性角色/场景（需外挂 ControlNet/LoRA/IP-Adapter 等）。
- **关键心法**：**把 ChatGPT 当「外包提示词工程师」，自己当「创意总监+质检」**。参见 [[chatgpt-as-commander-not-oracle]] 的命令式使用范式。

### Day 2：搭建提示词生成标准化模板
清风沉淀出一套 **「六段式提示词模板」**，可直接喂给 ChatGPT 复用：

```
角色：资深提示词工程师，精通 Midjourney/Stable Diffusion 参数语法
任务：根据我的创意简述，生成 3 组风格迥异、可直接在 MJ/SD 中跑通的完整提示词
约束：
1. 必须包含：主体描述、环境氛围、光影材质、艺术风格/流派、镜头语言、技术参数（--ar --stylize --q 等/对应 SD 参数）
2. 每组给出中文释义 + 英文 Prompt + 关键参数表
3. 避免违禁词、敏感词；若涉及真人肖像需标注合规风险
输出格式：Markdown 表格，字段：编号 | 中文释义 | 英文 Prompt | 关键参数 | 预期效果备注
```

> 该模板已内化为可直接在 [[ai-workbench-encapsulation-standard]]「拎包入住」工作台中作为 Skill 调用。

### Day 3：实战验证 —— 从「模糊需求」到「可交付成图」
选取 3 个实战场景跑通全链路：
| 场景 | 输入简述 | ChatGPT 产出 | 下游工具 | 成图评价 | 关键调优动作 |
|------|----------|--------------|----------|----------|--------------|
| 电商主图（女装） | 「极简白背景、自然光、高级感、细节清晰」 | 含材质词、光位、相机参数的 3 组 Prompt | Midjourney v6 | 第 2 组接近商用级，细节仍需 PS 修补 | 增加 `--style raw`、指定 `--iw` 权重、引入 [[midjourney-commercial-product-prompting]] 的摄影写法公式 |
| 赛博朋克概念图 | 「霓虹雨夜、机械义肢少女、电影感构图」 | 带流派引用、色调控制、镜头语言的 3 组 | Stable Diffusion XL + ControlNet Canny | 第 1 组构图稳、色调准，手部崩坏 | 接入 ControlNet OpenPose + Depth，参考 [[stable-diffusion-advanced-practical-guide]] 的 5 大商业落地玩法 |
| 儿童绘本插画 | 「水彩手绘风、温馨治愈、主角小狐狸、连续 3 幅分镜」 | 含风格锚点、角色一致性描述、分镜拆解的 Prompt 组 | Midjourney + `--cref`/`--cw` | 角色一致性达 70%，需后期微调 | 引入 [[stable-diffusion-lora-finetuning-playbook]] 单件 LoRA 训练思路，或改用 [[ai-ecommerce-mj-model-production]] 的 Image Prompt 换装流程 |

**核心结论**：ChatGPT 能把「模糊创意」结构化为「高完成度 Prompt」，但**最终 20% 的商用级质量仍需人工微调 + PS/ControlNet/LoRA 兜底**。

### Day 4：避坑清单与迭代优化套路
| 坑点 | 表现 | 根因 | 规避动作 |
|------|------|------|----------|
| 提示词过长导致 MJ 截断/权重失焦 | 超 60 token 后关键词被忽略 | MJ token 限制 + 注意力稀释 | 用 `--no` 负向词替代冗长描述；核心词前置；拆分主体/环境/风格三轮生成再合成 |
| 风格关键词「撞车」产生混种 | 同时写 "Makoto Shinkai, Greg Rutkowski, Studio Ghibli" | 风格向量冲突 | 单组仅锚定 1~2 个核心风格引用；用 `--stylize` 控制风格强度；参考 [[baiyi-mj-style-atlas-feishu-archive]] 风格图鉴做单变量测试 |
| 参数语法幻觉 | ChatGPT 编造不存在的 `--xyz` 参数 | 训练数据滞后/混淆 | 维护一份**当前版本参数白名单**喂给 ChatGPT 作为约束；参见 [[midjourney-operation-manual]] 参数命令体系 |
| 角色/场景跨图一致性失控 | 同一角色多张图五官、服装漂移 | 无全局一致性机制 | 引入 `--cref`/`--cw` (MJ) 或 ControlNet + LoRA (SD)；建立角色设定卡（参考 [[ai-avatar-customization-monetization-playbook]] 的照片转化流程） |
| 敏感词触发封号/出图失败 | 涉及真人、血腥、版权 IP | 平台风控 | 预跑敏感词表（可用 [[chatgpt-fengshui-desensitization-feishu-archive]] 脱敏方法论）；真人肖像改用「风格化描述+非真实名」 |

**迭代优化套路**（可封装为 Skill）：
1. **首轮** —— 用六段式模板跑 3 组，人工挑 1 组种子图
2. **二轮** —— 针对种子图的不满意点，用「单变量修改指令」让 ChatGPT 仅改该维度（如「仅把光影改成边缘光，其余不动」）
3. **三轮** —— 引入参考图（Image Prompt / `--cref` / ControlNet），锁定构图/角色
4. **定稿** —— PS/创成式填充微修细节，输出交付件

### Day 5：沉淀可复用工作流与资产库
清风将上述经验固化为 **「ChatGPT→MJ/SD 标准化作业链路」**，已接入个人 [[ai-workbench-business-pipeline]]：

```mermaid
flowchart LR
    A[创意简述/参考图] --> B(ChatGPT 六段式模板\n生成 3 组结构化 Prompt)
    B --> C{人工筛选种子组}
    C --> D[单变量迭代指令\n微调光影/风格/构图]
    D --> E[引入参考图/ControlNet/LoRA\n锁定一致性]
    E --> F[下游工具出图\nMJ / SD WebUI / Colab]
    F --> G{质检达标?}
    G -- 否 --> D
    G -- 是 --> H[PS/创成式填充\n精修交付]
    H --> I[归档 Prompt+参数+种子图\n沉淀进提示词库]
```

**配套资产库**（建议在 Notion/飞书/语雀维护）：
- **Prompt 模板库**：按场景（电商、插画、概念设计、头像、建筑等）分类的六段式模板变体
- **风格锚点表**：高成功率的风格关键词+参考图+适用参数（对标 [[midjourney-commercial-product-prompting]] 的 5 大摄影师/设计师/渲染软件/材质/流派精选表）
- **参数白名单**：当前版本 MJ/SD 支持的参数速查卡
- **避坑案例库**：每条记录「现象-根因-规避动作-复盘日期」
- **迭代指令卡片**：「仅改光影」「仅换色调」「仅调构图比例」等可直接复制的单变量指令

## 与现有知识体系的交叉引用

| 主题 | 关联页面 | 关联说明 |
|------|----------|----------|
| 提示词反查与风格复现 | [[ai-art-prompt-reverse-engineering]] | 从成品图反推完整参数，补全本页「反向拆解」环节 |
| 灵感检索与工具清单 | [[ai-art-inspiration-tool-directory]] | 提供风格参考库、组装器、华语友好工具三条分轨资源 |
| MJ 商业级提示词公式 | [[midjourney-commercial-product-prompting]] | 摄影写法/工艺品写法双公式、关键词挖掘工作流、精选表可直接复用 |
| MJ 基础操作与参数体系 | [[midjourney-operation-manual]] | 参数命令体系、商业定制进阶路径 |
| SD 进阶商业化能力 | [[stable-diffusion-advanced-practical-guide]] | ControlNet 15 模型实测、5 大商业落地玩法、整合包入口 |
| SD LoRA 定向训练 | [[stable-diffusion-lora-finetuning-playbook]] | 单件服装/角色高还原度训练、过拟合策略、商业化定价参考 |
| AI 电商模特全流程 | [[ai-ecommerce-mj-model-production]] | ChatGPT→MJ→Image Prompt 换装→PS 创成式填充闭环 |
| 关键词写作与定制商单 | [[ai-painting-keyword-control-archive]] | 饼公子「从随机出图到随心定制」主线与商单案例 |
| 艺术二维码工作流 | [[artistic-qr-code-sd-controlnet-workflow]] | SD+ControlNet 双模型参数调优、零基础可复现 SOP |
| 提示词工程商业化 | [[ai-instruction-engineering-commercialization]] | 提示词分类体系、工程师角色定位、模板产品化路径 |
| AI 绘画变现全景 | [[ai-commercial-applications-practical-assessment]] | 七条主流变现路径+四大延伸方向的真实门槛与天花板 |
| 白翼撒旦 MJ 风格图鉴 | [[baiyi-mj-style-atlas-feishu-archive]] | 可视化风格对照资源，辅助本页「风格锚点表」建设 |

## 可直接落地的行动清单

1. **建立六段式模板**：在 ChatGPT 中置顶保存，或封装为 [[ai-workbench-encapsulation-standard]] 的 Skill
2. **维护参数白名单**：每月同步一次 MJ/SD 官方更新日志，剔除废弃参数
3. **跑 3 个实战场景**：电商主图、概念插画、连续分镜，按 Day 3 表格记录「输入-Prompt-成图-调优」全链路
4. **沉淀避坑案例库**：每次踩坑即记录「现象-根因-规避动作」，形成团队/个人资产
5. **接入控制网/LoRA**：对一致性要求高的项目，按 [[stable-diffusion-advanced-practical-guide]] 或 [[stable-diffusion-lora-finetuning-playbook]] 接入 ControlNet/LoRA
6. **建立提示词版本管理**：用 Git/Notion 数据库记录每版 Prompt、参数、种子、生成工具版本，便于复现与审计
7. **定期复盘与模板迭代**：每两周按「成功率、平均迭代轮次、人工修补时长」三指标评估模板有效性，更新模板库

## 边界与局限提示

- **ChatGPT 仅解决「文本→结构化 Prompt」**，不替代审美决策、不解决生图工具底层能力边界（手部、文字、复杂空间关系等）
- **版本强依赖**：MJ v6 / SDXL / DALL·E 3 的语法差异大，模板需按目标工具维护分支
- **合规红线**：真人肖像、版权 IP、敏感题材需在 Prompt 层面预置规避，或改用风格化描述+非实名路径
- **成本核算**：ChatGPT API 调用成本 + 下游工具订阅/算力成本 + 人工审核修补时长，需纳入单单 ROI 模型（参考 [[paid-acquisition-unit-economics]] 单位经济模型）

## 后续演进方向

1. **多模态输入增强**：接入 GPT-4o/4V 直接喂参考图/草图，让 ChatGPT 「看图写 Prompt」，缩短文字描述损耗
2. **自动化评测闭环**：引入 CLIP Score / Aesthetic Score / 人工偏好模型，自动打分筛选高质量 Prompt，减少人工筛选轮次
3. **提示词库产品化**：将沉淀的模板库、风格锚点、避坑案例打包为「提示词工程师助手」SaaS/插件/知识付费产品，参考 [[ai-instruction-engineering-commercialization]] 的商业化路径
4. **跨工具统一中间语言**：探索「通用提示词中间表述（JSON Schema）」→ 适配器自动转 MJ/SD/DALL·E 语法，实现一次编写、多端部署

---

> 本页面基于清风 2023-07-28 实测复盘整理，原始完整记录见腾讯文档链接。后续如有新工具版本迭代或实战数据更新，将在保持版本追溯的前提下增补。

## 来源

- [20230718_024_derep](../sources/20230718_024_derep.md)
