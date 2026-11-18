---
title: 生成式AI与决策式AI双轨工作流框架
description: 区分生成式AI（对外创意）与决策式AI（对内综合）的双轨工作流，实现顾问效率翻倍的方法论沉淀
category: agent-engineering
tags:
- 生成式AI
- 决策式AI
- 双轨工作流
- 顾问效率
- AI分工
- GenAI
- SynthAI
- 工作流框架
date: 2025-01-15
updated: '2026-11-18'
---

## 核心判断：AI 分两类，方向相反

做商业咨询、做内容、做产品，只要还在把所有 AI 任务塞进同一个聊天框里「全能大模型」模式，效率就被锁死在单轨上。真正的杠杆在于 **先把 AI 分成两类，再把任务分两轨**：

| 维度 | 生成式 AI（GenAI） | 决策式 AI（SynthAI） |
|------|-------------------|---------------------|
| **别名** | 对外创意引擎 | 对内综合管家 |
| **核心动作** | 发散：从无到有产出新内容 | 汇聚：从有到简提炼核心结论 |
| **服务对象** | 外部世界（客户、用户、受众） | 内部自己（决策者、团队） |
| **典型产出** | 提案初稿、营销文案、灵感草图、代码原型 | 研报摘要、财务分析要点、竞品对比表、决策备忘录 |
| **评价标准** | 新颖度、吸引力、转化率 | 准确度、完备性、决策时效 |
| **典型工具** | ChatGPT/Claude 创作模式、Midjourney、Suno、Runway | ChatGPT/Claude 分析模式、Notion AI、Perplexity、专用 RAG 系统 |

> **一句话口诀**：对外要「花」，用 GenAI；对内要「实」，用 SynthAI。

---

## 双轨工作流标准动作

### 轨道一：GenAI —— 面向交付的「创意生产线」

1. **输入标准化**：把客户背景、品牌调性、渠道规范、参考案例做成 **Brand Kit / Style Guide**，存入提示词库或 RAG 知识库。
2. **任务拆解**：将交付物拆为「大纲→初稿→润色→多版本」四阶段，每阶段配专用 Prompt 模板。
3. **人机分工**：
   - AI 负责：海量草稿、风格迁移、多语言适配、A/B 版本生成
   - 人负责：战略定调、关键论点把关、合规审查、最终拍板
4. **质量闸口**：建立「人审关口」清单——品牌一致性、事实准确性、法律红线、交付格式。
5. **沉淀复用**：把高分作品反向拆解为新模板，形成 **GenAI 资产库**（参考 [[ai-writing-preference-loop]] 的偏好沉淀机制）。

> 关联实操：[[chatgpt-as-commander-not-oracle]]（指令式用法）、[[ai-workbench-encapsulation-standard]]（封装交付标准）、[[tietu-human-machine-collaboration-sop]]（人机协作 SOP）。

---

### 轨道二：SynthAI —— 面向判断的「情报中台」

1. **源头接入**：
   - 结构化源：CRM、财务系统、埋点数据、广告后台 → 定时 ETL 入向量库
   - 非结构化源：行研报告、通话录音、会议纪要、竞品公众号 → 语音转文本→切片→入库
2. **检索策略**：
   - 事实查询：精确检索 + 引用溯源
   - 趋势研判：语义检索 + 多文档交叉验证
   - 场景模拟：少样本 + 思维链推理
3. **输出规格**：统一为 **「结论先行 + 关键证据 + 置信度 + 行动建议」** 四段式备忘录。
4. **人审关口**：
   - 数据鲜度确认
   - 关键假设显性化
   - 反例/边界条件核对
5. **闭环复盘**：决策执行后，将实测结果写回知识库，形成 **SynthAI 飞轮**（参考 [[judgment-memo-review_loop]] 的判定记录卡机制）。

> 关联实操：[[ai-long-running-case-file-handoff]]（长周期案件材料分层）、[[content-workbench-pipeline]]（素材沉淀与选题挖掘）、[[private-llm-enterprise-kb-feishu-archive]]（私有化知识库部署）。

---

## 易混淆场景对照表

| 场景 | ❌ 错误用法 | ✅ 正确分轨 |
|------|------------|------------|
| 写给客户看的提案 PPT | 让 SynthAI 直接出成稿 | SynthAI 先产出「客户痛点+核心论据+数据支撑」备忘录 → GenAI 按品牌模版扩写成 PPT |
| 内部复盘会议纪要 | 让 GenAI 自由发挥总结 | SynthAI 按「决策事项+责任人+截止期+风险点」结构化输出 |
| 竞品分析报告 | 让 GenAI 编造细节 | SynthAI 抓取公开资料做交叉验证 → GenAI 只负责排版美化 |
| 代码原型开发 | 让 SynthAI 写业务逻辑 | GenAI 负责脚手架/样板代码 → SynthAI 负责静态分析/安全扫描/依赖梳理 |
| 直播带货话术 | 让 SynthAI 背诵产品参数 | SynthAI 提炼「卖点-痛点-证据-异议处理」四维表 → GenAI 按主播人设扩写成口语化话术 |

---

## 最小可行落地清单（MVP）

| 步骤 | 动作 | 产出物 | 参考页面 |
|------|------|--------|----------|
| 1 | 梳理高频任务清单，打标「对外/对内」 | 任务分类表 | — |
| 2 | 挑 1 个对外任务，建 GenAI Prompt 模板 + 人审清单 | 可复用模板包 | [[chatgpt-brtr-prompt-framework]] |
| 3 | 挑 1 个对内决策，接入 1-2 个核心数据源，跑通「问→证→建」 | SynthAI 备忘录样板 | [[ai-assisted-self-help-legal-claim]]（实证案例） |
| 4 | 两周复盘：对比「分轨前/后」的人工耗时、返工率、决策准确率 | 效率对比报告 | — |
| 5 | 推广至团队：建立双轨 SOP、共享模板库、权限分级 | 团队级工作流 | [[agent-permission-release-tiers]]、[[agent-peer-bridge-shared-workbench]] |

---

## 进阶演进路线图

```mermaid
graph LR
  A[个人双轨跑通] --> B[模板库共享化]
  B --> C[RAG 知识库上线]
  C --> D[技能包/Assistant 封装]
  D --> E[多智能体编排 Router+Worker]
  E --> F[业务链路端到端自动化]
  style A fill:#e8f5e9
  style F fill:#fff3e0
```

- **阶段 1-2**（个人/小团队）：靠 Prompt 库 + 手工 RAG 即可见效，参考 [[focused-single-point-ai-workbench]] 单点工作台思路。
- **阶段 3-4**（规模化）：将高频 Prompt 封装为 Skill/Assistant，引入 [[multi-agent-mental-model-router]] 路由调度，实现「分析型助手+执行型助手」双智能体协作。
- **阶段 5**（产品化）：把双轨工作流沉淀为可交付的 **AI 工作台产品**，面向同行或客户输出，参考 [[industry-ai-workbench-productization]]、[[custom-software-fde-delivery]]。

---

## 常见误区与避坑指南

| 误区 | 症状 | 纠正动作 |
|------|------|----------|
| **「全能模型」迷信** | 同一会话既写文案又分数据，上下文污染严重 | 物理隔离会话：GenAI 用创作号，SynthAI 用分析号，或用 [[chatgpt-message-editing-batch-workflow]] 的消息编辑技巧隔离上下文 |
| **「RAG 即真理」幻觉** | 盲信检索结果，未做交叉验证 | 强制「多源交叉+置信度标注+人工抽检」，参考 [[outline-instruction-rule-distillation]] 的归因分层 |
| **「模板即银弹」懒惰** | 套用通用模板不改参数，导致千篇一律 | 建立「模板+参数表+风格包」三层体系，参考 [[ai-workbench-encapsulation-standard]] 的风格反推机制 |
| **「自动化=免维护」幻想** | 上线后不迭代 Prompt、不清洗知识库、不复盘 Bad Case | 设立「双周复盘+版本化发布+灰度验证」运营节奏，参考 [[ai-coding-session-discipline]] 的存档点与五环节定位纪律 |

---

## 关键度量指标

| 指标 | GenAI 轨道 | SynthAI 轨道 | 综合看板 |
|------|------------|--------------|----------|
| **效率增益** | 单件产出耗时 ↓ | 决策准备耗时 ↓ | 人均产出价值 ↑ |
| **质量指标** | 客户修改轮次 ↓、满意度 ↑ | 关键遗漏率 ↓、决策翻车率 ↓ | 返工成本占比 ↓ |
| **资产积累** | 高分模板数、风格包数 | 知识库文档数、问答对数 | 复用率、沉淀率 |
| **人机分工** | AI 产出占比、人审通过率 | AI 摘要采纳率、人工补全率 | 关口拦截率、放行速度 |

> 建议在 [[measurement-prerequisite-growth]] 的度量体系中接入上述指标，建立基准线后再优化。

---

## 交叉引用速查

- **提示词工程体系**：[[chatgpt-brtr-prompt-framework]]、[[ai-instruction-engineering-commercialization]]、[[chatgpt-role-instruction-framework]]
- **工作台封装与交付**：[[ai-workbench-business-pipeline]]、[[ai-workbench-encapsulation-standard]]、[[focused-single-point-ai-workbench]]
- **长周期案件管理**：[[ai-long-running-case-file-handoff]]、[[judgment-memo-review-loop]]
- **团队协作与权限**：[[agent-peer-bridge-shared-workbench]]、[[agent-permission-release-tiers]]、[[multi-agent-cross-device-orchestration]]
- **自动化流水线**：[[chatgpt-api-no-code-automation-pipeline]]、[[content-factory-rpa-ai-playbook]]、[[codex-remotion-video-pipeline]]
- **实战复盘样本**：[[ai-assisted-self-help-legal-claim]]、[[b2b-ai-project-team-and-advisor-sales]]、[[enterprise-ai-adoption-six-stages]]

---

## 结语

**GenAI 赚「外快」，SynthAI 省「内功」。**  
把这两条轨铺直、把道岔钉稳，顾问、运营、产品、投资——任何以「判断+表达」为生的角色，都能在同等工时里跑出双倍里程。下一步，不妨从今天的待办清单开始，给每项任务贴上「对外/对内」标签，再分派给对应的 AI 伙伴。

## 来源

- [20230808_75_derep](../sources/20230808_75_derep.md)
