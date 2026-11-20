---
title: 李书生为赚钱航海👸号定制的AI标题与摘要生成指令实战案例
description: 记录李书生在赚钱航海社群中，为微信公众号（👸号）运营定制的AI标题生成与文章摘要提示词迭代全过程。从非结构化提示词起步，历经5天持续迭代，沉淀出「文章摘要大师」与「标题自动生成机器人」两个结构化版本，并整理为飞书文档供直接复用。案例展示了提示词工程在内容运营垂类场景的落地路径，以及社群协作下的快速验证闭环。
category: agent-engineering
tags:
- 提示词工程
- 微信公众号运营
- AI辅助创作
- 标题生成
- 文章摘要
- 结构化提示词
- 迭代优化
- 赚钱航海
- 李书生
- 飞书文档
date: 2023-08-01
updated: '2026-11-20'
---

## 案例背景与动机

赚钱航海社群成员 **鱼丸** 在运营微信公众号（👸号）时，面临「起标题」与「写引导语/摘要」耗时费力的痛点。社群内获得「赚钱精华」认证的创作者 **李书生** 响应求助，承接定制任务：**从文章内容中自动提炼合适标题，并生成前言、摘要等阅读引导语**。

该需求属于典型的 **内容运营高频动作**，具备明确的输入（正文）、输出（标题+摘要）与质量判据（点击率、完读率），极适合用结构化提示词封装为可复用技能。

## 迭代全过程复盘

### 第1天：跑通非结构化流程
- 编写首版 **非结构化提示词**，直接描述任务目标与大致要求
- 在对话中实测多篇文章，验证模型能否稳定产出「标题+摘要」双输出
- 确认基础流程可跑通，但输出质量波动大、格式不固定、难以直接套用发布

### 第2-5天：结构化重构与持续打磨
| 迭代重点 | 关键动作 | 产出物演进 |
|----------|----------|------------|
| **输出格式固化** | 定义 JSON/Markdown 双模板，约束字段：`titles[3-5]、lead_paragraph、summary、tags` | 消除格式抖动，便于下游 RPA/人工直接取用 |
| **角色与任务拆解** | 引入 `Role: 资深新媒体编辑`、`Task: 爆款标题生成`、`Constraint: 字数/情绪词/数字感` | 从「模型猜意图」转为「指令驱动模型」 |
| **少样本注入** | 收集社群过往 20+ 篇高点击文章的「标题-正文」对，构建 Few-shot 示例库 | 显著提升标题风格贴合度与摘要信息密度 |
| **负面约束补充** | 显性禁止：标题党、点击诱饵、与正文不符、敏感词触发 | 降低合规风险与返工率 |
| **参数化控制** | 暴露 `style: 情感/干货/故事/悬疑`、`length: 短/中/长` 等可调参数 | 同一指令适配不同赛道与排版需求 |

最终沉淀为两个 **独立可复用的结构化提示词包**：

1. **「文章摘要大师」** —— 专注生成 `lead_paragraph（前言引导）` + `summary（核心摘要）` + `tags（分发标签）`，强调信息增益与阅读钩子。
2. **「标题自动生成机器人」** —— 专注产出 3-5 个备选标题，覆盖 `数字感`、`情绪挑衅`、`反差反转`、`利益前置` 四大爆款公式，并自带 `盲测评分` 字段供人工快速决策。

## 核心提示词模式抽象

两个指令共享的底层结构可概括为 **「BRTR+Few-shot+参数化输出」** 范式，与 [[chatgpt-brtr-prompt-framework]] 的 BRTR 框架高度对应：

| 层级 | 说明 | 实例锚点 |
|------|------|----------|
| **Background** | 明确「微信公众号分发机制、读者心理、平台风控红线」 | 吸收 [[wechat-content-compliance-and-niche-selection]] 中的合规边界 |
| **Role** | 资深新媒体编辑 / 爆款标题策划 / 摘要提炼专家 | 参照 [[chatgpt-wechat-emotional-viral-writing-six-steps]] 的双角色协作设定 |
| **Task** | 结构化拆解：标题生成/摘要撰写/标签推荐 三子任务 | 对标 [[chatgpt-six-step-writing-workflow]] 的分轮改稿思路 |
| **Requirement** | 格式模板、字数上下限、风格参数、负面清单、评分维度 | 迁移自 [[ai-workbench-encapsulation-standard]] 的「三步操作+效果显性化」封装标准 |

此外，指令内部显性引入 **「人审关口」** 设计：每轮输出附带 `confidence_score` 与 `risk_flags`，提醒运营者在「入池验证」前完成最后把关，呼应 [[chatgpt-wechat-emotional-viral-writing-six-steps]] 中的「入池验证」与「人味边界」判据。

## 社群验证与替代路径

案例发布后，社群形成两类典型反馈：

1. **直接复用派**：下载飞书文档，导入自有 AI 工作台（如 [[content-workbench-pipeline]]、[[ai-workbench-business-pipeline]]），按参数微调即上线。
2. **懒人逆向派**：以 **黄小刀** 为代表，主张「把爆款模板直接丢给 Code Interpreter 分析，让 AI 反向给出改进建议」。该路径本质是 **「样本→归纳→指令」** 的自下而上建模，与本案例的「指令→验证→迭代」自上而下形成互补，详见 [[gpt-reverse-training-playbook]] 的反向训练方法论。

## 飞书文档入口与复用指引

完整提示词文本、参数说明、Few-shot 示例库、迭代版本对照表已整理至飞书文档：
> 🔗 [https://c9udwbvfqq.feishu.cn/docx/NFu9dzxPwojhOMxUzULcziFTnDc?from=from_copylink](https://c9udwbvfqq.feishu.cn/docx/NFu9dzxPwojhOMxUzULcziFTnDc?from=from_copylink)

**建议复用步骤**：
1. 复制文档中的两个结构化提示词至你的 AI 对话/工作台（支持系统提示词注入的工具优先）
2. 替换 `Few-shot示例库` 为自有账号过往高绩效文章（建议 10-20 篇）
3. 按赛道调整 `style/length` 参数，跑 5-10 篇实测，收集 `confidence_score` 与人工评分
4. 若通过率 > 80%，即可封装为 Skill 接入 [[ai-workbench-encapsulation-standard]] 流程；否则回到第 2 步补样本或加约束

## 交叉引用与延伸阅读

- **提示词工程方法论**：[[chatgpt-brtr-prompt-framework]]、[[ai-instruction-engineering-commercialization]]、[[lishusheng-prompt-engineering-classification-feishu-archive]]
- **微信公众号 AI 写作实战**：[[chatgpt-wechat-emotional-viral-writing-six-steps]]、[[wechat-official-account-voyage-playbook]]、[[wechat-article-title-traffic-and-lead-magnet]]
- **AI 工作台封装与交付**：[[ai-workbench-encapsulation-standard]]、[[content-workbench-pipeline]]、[[focused-single-point-ai-workbench]]
- **反向训练与懒人建模**：[[gpt-reverse-training-playbook]]、[[chatgpt-role-instruction-framework]]
- **内容合规与风控边界**：[[wechat-content-compliance-and-niche-selection]]、[[chatgpt-fengshui-desensitization-feishu-archive]]

## 结语

本案例展示了 **「垂类高频动作 + 结构化提示词 + 社群快速验证」** 的最小闭环：从求助到交付仅 5 天，产出即可上线的两个结构化指令，并沉淀为可迁移的提示词工程范式。对于同类「标题/摘要/标签」生成需求，建议直接复用飞书文档模板，按上述四步完成自有样本注入与参数校准，即可在半天内落地。

## 来源

- [20230905_20_derep](../sources/20230905_20_derep.md)
