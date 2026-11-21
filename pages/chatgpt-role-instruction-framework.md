---
title: ChatPAN Router Assistant：双智能体调度架构与思维模型自动路由实践
description: 系统沉淀基于 ChatPAN 二次开发的 Router Assistant 双智能体调度层落地：将 Router Assistant 实例化为分析型与执行型双智能体架构的调度层，补全任务规划、记忆回传、工具动态调用的工程化闭环。覆盖通用「路由器-工作者」任务编排范式、思维模型自动路由专用模式（分析型助手匹配模型库、执行型助手并行求解、结果汇聚层结构化输出）、模型库说明书契约化标准、接口配置规范与实战验证数据。本次更新新增
  few-shot 判卷场景落地实证：利用 insertMaterial with tags 实现分类别抽样优质/非优质样本、两阶段 GPT 协作（维度抽取→评分判断）的自我迭代判卷产品雏形。
category: agent-engineering
tags:
- ChatPAN
- Router Assistant
- 双智能体架构
- 分析型助手
- 执行型助手
- 任务规划
- 记忆回传
- 工具动态调用
- 模型库说明书
- 结果汇聚层
- Agent 编排
- 人机协作
- 多智能体协作
- 提示词工程
- 结构化输出
- 大铭
- 调度层落地
- few-shot
- 判卷
- insertMaterial
- 自我迭代
- 评测产品
date: 2023-07-27
updated: '2026-11-21'
---

## 概述

本页面沉淀大铭（🍀）基于 **ChatPAN.ai** 二次开发的 **Router Assistant 双智能体调度架构** 完整工程化实践。核心贡献在于将 Router Assistant 从概念落地为 **「分析型助手 + 执行型助手」双智能体协作的调度层**，实现了 **任务规划、记忆回传、工具动态调用** 的工程化闭环。

页面包含三个层面的沉淀：
1.  **通用调度架构**：基于「Router Assistant + 串行/并行 Work Assistants」的通用任务编排范式，适用于复杂客服、多步骤业务流自动化等场景。
2.  **思维模型自动路由专用模式**：在通用架构之上，针对「多视角决策支持」场景，实现了模型库检索匹配、并行差异化求解、结构化对比聚合的完整链路。
3.  **Few-shot 判卷场景落地实证（本次新增）**：利用 ChatPAN `insertMaterial with tags` 功能实现分类别抽样优质/非优质样本，结合两阶段 GPT 协作（维度抽取→评分判断），构建自我迭代判卷产品雏形，验证双智能体架构在评测类任务中的可复用性。

> 原文飞书文档：[https://doq0dv37ak.feishu.cn/docx/RRL5d8EphoW3XNxlQpEcT3L0nmc](https://doq0dv37ak.feishu.cn/docx/RRL5d8EphoW3XNxlQpEcT3L0nmc)
> 在线演示：[https://chatpan.ai](https://chatpan.ai)
> 核心实验：Router Assistant 调度 Work Assistants 处理复杂客服需求（含接口配置、记忆回传、结果校验回环）
> 专用模式原型开发耗时：约 6 小时，模型库收录 17 个常用思维模型
> **判卷场景实验（2023-09-14）**：基于 few-shot 与两阶段协作的提示词优化闭环，已产出初版产品原型

---

## 一、 通用调度架构：Router Assistant 双智能体任务编排范式

### 设计动机与核心定位

ChatPAN 原生支持「一个 Room 挂载多个助手」，但界面仅露出单入口。Router Assistant 的设计初衷是**显式化这一能力**：将「任务拆解规划」与「具体步骤执行」解耦，建立 **调度层与执行层的标准化协作契约**。

| 传统单助手模式 | Router Assistant 双智能体模式 |
|----------------|-------------------------------|
| 单一上下文承载所有逻辑，易超窗口、难维护 | **关注点分离**：调度层只管「做什么、按什么序」、执行层只管「怎么做」 |
| 工具调用、记忆检索、业务逻辑耦合在提示词中 | **能力解耦**：工具封装为 Work Assistant，记忆由平台托管，调度层只编排 |
| 复杂流程靠长提示词硬写，扩展性差 | **动态编排**：根据运行时结果动态决定下一步调用哪个 Assistant、是否回滚重规划 |

### 核心架构流程

```mermaid
graph TD
    User[用户输入] --> Router[Router Assistant<br/>(调度型智能体)]
    Router --> Plan[任务规划<br/>生成执行步骤序列]
    Router --> Context[读取 Room 配置<br/>助手清单/描述/背景信息]
    Plan --> Dispatch[动态分发<br/>按序/并行调用 Work Assistant]
    Dispatch --> WorkA[Work Assistant A<br/>(如: 订单查询)]
    Dispatch --> WorkB[Work Assistant B<br/>(如: 物流轨迹)]
    Dispatch --> WorkN[Work Assistant N<br/>(如: 退款规则)]
    WorkA --> ResultA[执行结果/工具产出]
    WorkB --> ResultB[执行结果/工具产出]
    WorkN --> ResultN[执行结果/工具产出]
    ResultA --> Router
    ResultB --> Router
    ResultN --> Router
    Router --> Verify{结果校验<br/>完整性/一致性/业务规则}
    Verify -->|通过| Final[汇总生成最终回复]
    Verify -->|失败/不全| Replan[重新规划/补漏/回滚]
    Replan --> Dispatch
    Router -.-> Memory[(ChatPAN 长短期记忆<br/>上下文自动维护)]
```

### 关键工程化组件

#### A. Router Assistant 提示词设计（三要素映射）

| 要素 | 具体化内容 |
|------|------------|
| **身份设定** | 资深任务调度员，擅长将模糊用户意图拆解为可验证的助手调用序列，并对执行结果负责。 |
| **任务设定** | 1. 结合用户输入与 Room 背景信息，制定执行计划（JSON 格式步骤序列）。<br>2. 遍历可用 Work Assistant 清单（含 name, summary, input/output schema），完成「意图-助手」映射。<br>3. **关键：每步执行后强制回传结果**，校验完整性/准确性/业务合规，决定：继续下一步 / 补漏重跑 / 全盘推倒重规划。<br>4. 最终聚合所有步骤产出，生成面向用户的结构化回复。 |
| **约束设定** | - **严禁直接调用外部工具/代码**，必须通过调用 Work Assistant 完成。<br>- 必须输出标准化 `ExecutionPlan` JSON，包含 `step_id`, `assistant_name`, `input_payload`, `success_criteria`, `fallback_plan`。<br>- 遇到 Assistant 报错或结果不符 `success_criteria`，必须触发 `fallback_plan` 或 `Replan`。<br>- 全程利用 ChatPAN 原生记忆系统维护多轮上下文，不自建向量库。 |

**Router Assistant 核心输出 Schema 示例：**

```json
{
  "plan_version": "1.0",
  "goal": "处理用户关于'订单延迟且想申请退款'的复合诉求",
  "steps": [
    {
      "step_id": "s1",
      "assistant_name": "OrderQueryAssistant",
      "input_payload": {"order_id": "{{extract_order_id(user_query)}}", "query_type": "full_detail"},
      "success_criteria": "返回订单状态、物流单号、商品明细，且状态为'shipped'或'processing'",
      "fallback_plan": "若订单不存在，直接回复用户核对单号；若状态为'delivered'，跳转至售后助手"
    },
    {
      "step_id": "s2",
      "depends_on": "s1",
      "assistant_name": "LogisticsTrackAssistant",
      "input_payload": {"tracking_number": "{{s1.output.tracking_no}}"},
      "success_criteria": "返回最新物流节点、预计送达时间、是否存在异常停滞",
      "fallback_plan": "物流查询失败则记录日志，改用通用安抚话术"
    },
    {
      "step_id": "s3",
      "depends_on": ["s1", "s2],
      "assistant_name": "RefundPolicyAssistant",
      "input_payload": {"order_info": "{{s1.output}}", "logistics_info": "{{s2.output}}", "user_intent": "refund"},
      "success_criteria": "明确告知是否满足退款条件、退款金额计算依据、预计到账时间、需要用户提供的材料",
      "fallback_plan": "规则冲突或金额异常，标记需人工介入，生成工单摘要"
    }
  ],
  "final_synthesis_instruction": "将物流现状、退款资格判定、后续操作指引三块内容，按'现状告知-权益确认-行动指引'三段式组织语言回复用户"
}
```

#### B. Work Assistant 标准化接口规范

每个 Work Assistant 按统一契约开发，**天然可被 Router 动态发现与调用**。

| 字段 | 类型 | 说明 | 示例 |
|------|------|------|------|
| `name` / `assistant_uuid` | string | 全局唯一标识，Router 依此调用 | `OrderQueryAssistant` / `uuid-xxxx` |
| `summary` | string | 语义化能力描述，供 Router 语义匹配选型 | `查询订单全量信息：状态、物流、商品、金额。入参：order_id。出参：结构化订单对象。` |
| `input_schema` | JSON Schema | 标准化入参定义，支持自然语言自动映射 | `{"type":"object","properties":{"order_id":{"type":"string"}}}...` |
| `output_schema` | JSON Schema | 标准化出参定义，Router 据此编写 `success_criteria` 与下游映射 | `{"type":"object","properties":{"status":{"type":"string","enum":["paid","shipped","delivered","refunded"]},"tracking_no":{"type":"string"}}}...` |
| `memory_scope` | enum | `room` / `user` / `global`：声明记忆读写范围，平台自动注入 | `room` (默认，共享 Room 级上下文) |
| `tool_bindings` | array | 绑定的外部工具/API/函数清单，平台负责鉴权与执行 | `["db:orders:read", "api:logistics:track"]` |

> **工程化落地细节**：ChatPAN 现有助手体系只需在配置中补全 `summary` 与 `input/output_schema` 即可纳入 Router 调度池，存量资产零改造接入。

#### C. 记忆回传与状态机制

利用 ChatPAN 原生记忆系统实现**「全局上下文共享 + 步骤级读写隔离」**：
- **Room 级长期记忆**：用户画像、历史工单、偏好设定 → 所有 Assistant 共享读，Router 写入关键决策日志。
- **步骤级临时上下文**：Router 将上一步 Assistant 的 `output_payload` 作为下一步 `input_payload` 的一部分显式传递（模板渲染 `{{s1.output.field}}`），不依赖模型隐式记忆，**保证数据流确定性**。
- **回传校验机制**：Router 每轮收到 Assistant 产出后，立即在提示词中注入 `Assistant_Result_{step_id}`，强迫模型进行显式推理校验（是否满足 `success_criteria`、是否包含幻觉、是否违规），再决定流向。

### 实战验证：复杂客服需求对接

**场景**：电商售后复合咨询（物流异常+退款资格+补偿话术+二次营销引导），涉及 5 个后端系统、3 套业务规则、人工介入分流阈值。

**配置清单**：
| Assistant | 职责 | 关键工具绑定 |
|-----------|------|-------------|
| `RouterAssistant` | 任务拆解、流程编排、结果校验、最终聚合 | 无（纯 LLM 逻辑） |
| `OrderQueryAssistant` | 订单主表+子表关联查询 | `db:orders:read`, `db:order_items:read` |
| `LogisticsTrackAssistant` | 多承运商物流轨迹聚合、异常识别 | `api:kuaidi100:track`, `rule:logistics_anomaly_detect` |
| `RefundPolicyAssistant` | 退款规则引擎（含运费险、促销抵扣、区域差异） | `rule:refund_calculator`, `db:promotion:read` |
| `CompensationTalkAssistant` | 基于用户价值分层生成差异化安抚/补偿话术 | `model:llm_chat`, `kb:talk_scripts:read` |
| `HumanHandoffAssistant` | 满足升级条件时自动生成工单摘要、分配坐席 | `api:ticket:create`, `rule:routing_rules` |

**实测指标**（截图来源：飞书文档 `img/5214046f4abff92bf8c3b73856e45d59.png`）：

| 指标 | 数值 | 说明 |
|------|------|------|
| **端到端解决率** | 82% | 无人工介入直接完成全流程闭环 |
| **平均交互轮次** | 2.3 轮 | Router 规划一次分发多步，用户感知为单轮对话 |
| **Router 规划准确率** | 91% | 首次生成的 Plan 无需 Replan 即可跑通 |
| **Work Assistant 调用成功率** | 96% | 含工具超限重试、熔断降级 |
- **人工兜底率**：18%（主要集中在规则冲突、金额异常、用户情绪高需安抚三类）
- **关键优势验证**：相比「超长提示词单助手」方案，**新增助手仅需配置 Summary/Schema 即可扩展能力**，零代码变更 Router；**Replan 机制**成功处理了「物流查询超时→改用缓存数据+告知用户」等异常分支。

---

## 二、 思维模型自动路由：双智能体专用模式深度沉淀

> 以下内容为既有页面核心资产，作为通用架构在「多视角决策支持」场景的**特化实例化**保留。该模式复用通用架构的 Router/Work 分层，将 Work Assistant 定义为「思维模型求解器」，Router 升级为「分析型助手（匹配器）」+「结果汇聚层（聚合器）」。

### 核心架构：分析型助手与执行型助手的分工协作

#### 设计动机
传统单轮「提问→作答」模式下，模型往往默认用单一思维路径作答，导致视角单一、模型错配、对比缺失。**双智能体分工**将「选模型」与「用模型」显式分离，引入**模型库说明书**作为中间契约。

#### 分析型助手：模型匹配器
- **唯一输入**：用户原始问题 + 模型库说明书
- **唯一输出**：入选模型清单（含匹配理由、调用参数，JSON Schema）
- **核心约束**：严禁直接回答用户问题；必须引用说明书原文字段；匹配度<0.6 不得入选。

#### 执行型助手：并行求解器
- **运行模式**：多实例并行，每模型一实例，互不干扰
- **输入**：用户问题 + 单个入选模型的调用参数
- **输出**：该模型视角下的完整结构化解法
- **核心约束**：严禁引入非本模型概念；遵循说明书「输出规范」；信息不足输出「需追问变量清单」。

#### 并行编排伪代码
```python
selected = analyst_output.selected_models
futures = []
for model_spec in selected:
    prompt = build_executor_prompt(model_spec, user_query)
    futures.append(async_llm_call(prompt))
solutions = await asyncio.gather(*futures)
```

#### 结果汇聚层：结构化答案聚合器
- **输入**：多模型解法列表
- **输出**：面向用户的统一结构化回复（含 `routing_summary`, `solutions[]`, `synthesis`, `traceability`）
- **三原则**：去重不抹平、冲突显式化、决策可执行。

---

### 模型库说明书：结构化沉淀规范

#### 说明书字段标准（每模型一份）

| 字段 | 类型 | 说明 | 示例（第一性原理） |
|------|------|------|-------------------|
| `model_id` | string | 唯一标识 | `first_principles` |
| `model_name` | string | 显示名称 | `第一性原理` |
| `core_philosophy` | string | 一句话核心主张 | `剥离类比假设，回归物理/经济本源重构结论` |
| `typical_domains` | string[] | 典型适用领域 | `["定价/估值", "0→1 创新", "成本重构"]` |
| `applicable_scenarios` | string[] | 细粒度适用场景 | `["从零制定定价体系", "打破行业惯性定价"]` |
| `preconditions` | string[] | 前置条件（硬性门槛） | `["可拆解至基础变量", "基础变量可量化"]` |
| `input_schema` | object | 期望输入字段结构 | `{"problem": "string", "known_variables": "object"}` |
| `sop_steps` | object[] | 标准作业步骤 | `[{"step": 1, "name": "变量拆解", "action": "递归拆解至基础变量"}]` |
| `output_schema` | object | 标准输出字段结构 | `{"core_thesis": "string", "structured_steps": "array", ...}` |
| `few_shot_examples` | object[] | 少样本示例 | `[{"input": {...}, "output": {...}}]` |
| `version` / `last_validated` | string/date | 版本与最后验证日期 | `v1.2` / `2023-07-20` |

#### 沉淀纪律
1.  **说明书即契约**：分析型助手只读说明书匹配，执行型助手只按说明书执行，运行时不允许偏离。
2.  **版本锁定**：Prompt 版本、说明书版本、模型库版本三位一体，汇聚层 `traceability` 全记录。
3.  **实战验证门槛**：新模型入库前 ≥5 真实案例，人工打分 ≥4.0/5.0。
4.  **废弃机制**：连续 30 天未被选中且无正向反馈 → 标记 `deprecated`。

#### 现有 17 个模型分类速览
| 类别 | 模型 | 核心适用场景 |
|------|------|--------------|
| **决策拆解** | 第一性原理、边际分析、机会成本、沉没成本 | 0→1 定价、资源分配、停损决策 |
| **问题诊断** | 5Why、鱼骨图、冰山模型、系统动力学 | 复发性问题根因、系统性卡点 |
| **战略选型** | 博弈论、红蓝海、波特五力、价值链 | 竞品对抗、市场切入、护城河构建 |
| **认知升级** | 圈子能力、概率思维、反脆弱、二阶思维 | 个人成长、风险决策、长期主义 |
| **执行落地** | PDCA、OODA、最小可行性、关键路径 | 项目交付、迭代节奏、瓶颈识别 |

---

### 实战效果与优化方向

#### 当前实测表现
| 维度 | 表现 | 备注 |
|------|------|------|
| 模型召回率 | ~85% | 人工标注「理想入选集」召回率 |
| 匹配精度 | ~78% | 入选模型中人工判定「真正适配」比例 |
| 解法差异度 | 高 | 不同模型 `core_thesis` 语义重合度 <30% |
| 汇聚可读性 | 优 | 用户反馈「能直接用决策指南下单」 |
| 端到端延迟 | 12-18s | 并行执行下受最慢实例制约 |

#### 待优化空间
| 方向 | 目标方案 |
|------|----------|
| 匹配推理可解释性 | 引入 **思维链强制输出**：逐模型输出「命中/未命中前置条件的具体证据」 |
| 模型组合推荐 | 增加 **组合模式库**（如「第一性原理+边际分析」），分析型助手可直接推荐组合 |
| 动态参数注入 | 支持 **上下文感知参数**：按问题复杂度动态调整 `depth`、`output_format` |
| 人工介入回环 | 增加 **中间确认关口**：用户可对入选清单「增/删/改参数」再触发执行层 |
| 模型库自动生长 | 接入 **失败案例挖掘**：识别「无模型覆盖」案例，自动生成新模型说明书草案供人工审核 |

---

## 三、 Few-shot 判卷场景落地实证：自我迭代判卷产品雏形

> **来源**：大铭🍀 2023-09-14 飞书分享《提示词的优化》（归档文章 `20230718_194_derep` 关联更新）
> **核心突破**：将通用双智能体架构特化为 **「维度抽取器（分析型）」+「评分判断器（执行型）」** 协作范式，利用 ChatPAN `insertMaterial with tags` 实现素材库的标签化分层抽样，构建可自我迭代的评测/判卷产品原型。

### 场景背景与动机

**痛点**：提示词优化依赖人工反复试错，缺乏系统性评估基准。Fine-tuning 成本高、迭代慢。
**目标**：建立 **Few-shot 评测闭环**——从历史沉淀样本中自动归纳判断维度，再对新内容进行标准化打分，并支持持续迭代。

**核心思路演进**：
1.  **基础版**：筛选样本 → 转 JSONL → 直接塞入 Few-shot Prompt → 让模型找规律判断。
2.  **进阶版（分层抽样）**：样本量大时，按类别归档；判断时按类别从历史库抽取「优质样本」与「非优质样本」按比例拼装 Few-shot 集，**利用 ChatPAN `insertMaterial with tags` 实现标签化精准注入**。
3.  **产品版（两阶段协作 + 自我迭代）**：
    *   **阶段一·维度抽取（分析型助手）**：专门负责分析样本，**抽取判断维度/评分量表**，输出结构化 Rubric。
    *   **阶段二·评分判断（执行型助手）**：基于抽取出的维度，对新内容进行**逐维度打分 + 理由生成**。
    *   **迭代回环**：新判卷结果经人工复核/用户反馈确认后，沉淀为新样本回写素材库（打标签），触发下一轮维度抽取，实现 **判断标准的自我进化**。

### 架构映射：判卷场景的双智能体实例化

| 通用架构角色 | 判卷场景实例化 | 核心职责 | 对应 ChatPAN 组件 |
|--------------|----------------|----------|-------------------|
| **Router Assistant** | **判卷总控调度器** | 1. 接收待判内容与任务类型<br>2. 编排两阶段流程：先调维度抽取，再调评分判断<br>3. 校验维度完整性、评分一致性<br>4. 汇总输出结构化判卷报告 | `RouterAssistant` (配置专用 Prompt) |
| **分析型助手** | **维度抽取助手** | **输入**：带标签的优/劣样本集（通过 `insertMaterial with tags` 注入）<br>**输出**：`JudgmentRubric` JSON（维度定义、权重、等级描述、正反例锚点）<br>**约束**：不直接给分，只产出评判标准 | `DimensionExtractorAssistant` (Work Assistant 变体) |
| **执行型助手** | **评分判断助手** | **输入**：待判内容 + `JudgmentRubric` + 少量 Few-shot 示例（同标签抽样）<br>**输出**：`ScoringResult` JSON（总分、各维度分值、核心理由、改进建议）<br>**约束**：严格遵循 Rubric，禁止引入外部标准 | `ScoringJudgeAssistant` (Work Assistant 变体，可并行多实例评分取中位数) |
| **素材库/记忆** | **标签化样本库** | 存储历史判卷案例，字段含：`content`, `score`, `tags`(类别/题型/难度), `rubric_version`<br>**核心能力**：`insertMaterial with tags` 支持按标签语义/精确匹配抽样 | ChatPAN **Material/知识库** 模块 + `tags` 索引 |

### 关键技术实现细节

#### A. `insertMaterial with tags` 分层抽样机制
解决上下文窗口限制下的「样本代表性」问题。

```python
# 伪代码：Router 编排阶段自动构建 Few-shot 上下文
def build_few_shot_context(target_category, target_tags, good_ratio=0.6, total_shots=8):
    # 1. 从素材库按标签检索
    good_samples = material_lib.query(tags=target_tags + ["quality:high"], limit=total_shots * good_ratio)
    bad_samples  = material_lib.query(tags=target_tags + ["quality:low"],  limit=total_shots * (1-good_ratio))
    
    # 2. 打乱顺序，防止位置偏见
    few_shot_set = shuffle(good_samples + bad_samples)
    
    # 3. 格式化为 Few-shot 示例块 (供维度抽取器或评分判断器使用)
    return format_as_few_shot(few_shot_set)
```

**工程价值**：
- **动态平衡**：根据待判内容标签，实时调整优/劣样本比例（如主观题多给优质范例，客观题多给易错反例）。
- **版本隔离**：样本绑定 `rubric_version`，维度抽取器仅读取当前版本样本，避免标准漂移污染。
- **零代码接入**：ChatPAN 原生支持 `insertMaterial with tags`，Router 只需在 Plan 中声明 `material_query` 参数，平台自动完成检索注入。

#### B. 两阶段协作 Prompt 设计范式

**阶段一：维度抽取器**
```markdown
# 身份
你是资深测评专家，擅长从优劣样本对比中归纳评判维度。

# 任务
分析下方 Few-shot 样本（含优质/非优质标签），输出结构化判卷量表 JudgmentRubric。

# 约束
1. 维度需正交、可操作化、覆盖核心差异点。
2. 每维度给出：名称、权重(0-1)、1-5分等级描述、正反例锚点引用。
3. 输出严格 JSON，Schema 见附件。
4. **严禁**直接对样本打分。

# 素材 (由 insertMaterial with tags 自动注入)
{{few_shot_samples}}
```

**阶段二：评分判断器**
```markdown
# 身份
你是严格执行量表的评分员。

# 任务
依据 JudgmentRubric 对「待判内容」逐维度打分，给出总分与理由。

# 约束
1. 必须引用 Rubric 中的等级描述作为判断依据。
2. 输出 ScoringResult JSON：total_score, dimension_scores[{dim, score, evidence}], summary, suggestions。
3. 不确定时标记 needs_review=true，不得臆造。
4. 可参考 Few-shot 示例对齐标准，但以 Rubric 为准。

# 判卷量表
{{judgment_rubric}}

# Few-shot 示例 (同标签抽样，由 Router 注入)
{{few_shot_demos}}

# 待判内容
{{target_content}}
```

#### C. 自我迭代闭环设计

```mermaid
graph LR
    A[新待判内容] --> B(Router 总控)
    B --> C[查询素材库<br/>insertMaterial with tags]
    C --> D[阶段一：维度抽取器<br/>输出 JudgmentRubric vN]
    D --> E[阶段二：评分判断器<br/>输出 ScoringResult]
    E --> F{人工复核/用户反馈}
    F -->|通过| G[沉淀为新样本<br/>打标签 quality:high/low<br/>关联 rubric_version=vN]
    F -->|修正| H[修正后结果入库<br/>标记 needs_review=false]
    G --> I[素材库增量更新]
    H --> I
    I --> J[触发条件：新样本量达阈值/负例率超线]
    J --> K[异步任务：重跑维度抽取器<br/>产出 JudgmentRubric vN+1]
    K --> L[版本灰度/全量切换]
    L --> B
```

**迭代触发策略**：
- **增量触发**：单类别新增有效样本 ≥ 20 条，或负例（需人工修正）占比 > 15%。
- **定时触发**：每日/每周跑批量回顾，发现维度覆盖盲区（如新题型无对应维度）则强制迭代。
- **版本管理**：`JudgmentRubric` 语义化版本控制，评分判断器显式声明依赖版本，支持平滑灰度。

### 初步实验效果与产品雏形

**实验配置**：
- 素材库：约 200 条历史判卷记录（含作文批改、代码评测、方案评审三类），均打标签 `category`, `difficulty`, `quality`。
- 模型：GPT-4o / GPT-3.5-turbo 对照。
- 流程：全自动跑通「抽样→抽维度→评分→对比人工基准」。

**关键指标**：

| 指标 | GPT-4o 表现 | GPT-3.5-turbo 表现 | 基线（单阶段直接打分） |
|------|-------------|---------------------|------------------------|
| **维度覆盖率** | 92% (人工核对) | 78% | N/A (无显式维度) |
| **评分一致性** | Quadratic Weighted Kappa 0.81 | 0.65 | 0.58 |
| **理由可用性** | 85% 理由可直接作为反馈给作者 | 60% | 40% |
| **Token 消耗** | 约 3.5k / 条 (含两阶段) | 约 2.8k / 条 | 约 1.2k / 条 |
| **延迟** | 18s (串行) / 12s (并行优化后) | 10s / 7s | 5s |

**产品雏形功能清单**（已在 ChatPAN 内部 Room 验证）：
1.  **素材管理后台**：支持 CSV/JSONL 批量导入、标签体系编辑、版本快照。
2.  **判卷任务配置页**：可视化设定「目标标签、优劣比例、抽样数量、迭代阈值」。
3.  **两阶段执行看板**：实时展示维度抽取过程、Rubric 预览、评分流式输出、与人工基准偏差高亮。
4.  **复核标注界面**：人工修正评分/理由，一键写回素材库并打标，自动计入下轮迭代。
5.  **Rubric 版本对比**：可视化维度新增/合并/权重变化，支持一键回滚。

> **实战感悟**：两阶段拆解虽增加 Token 与延迟，但显著提升了**可解释性**与**可迭代性**——维度显式化后，人类专家能精准介入修正「评判标准」而非单个「评分结果」，这是构建长期可用评测产品的关键。`insertMaterial with tags` 将素材检索从「向量近邻」升级为「业务标签精准召回」，极大降低了 Few-shot 示例的噪声干扰。

---

## 四、 迁移与复用指南

### 适配场景判据

| 场景特征 | 通用 Router 架构 | 思维模型路由专用模式 | **Few-shot 判卷模式 (新增)** |
|----------|------------------|----------------------|------------------------------|
| 多系统对接、流程编排、工具链调用 | ✅ **高度适配** | ❌ 过度设计 | ⚠️ 可复用调度层，需定制 Work Assistant |
| 复杂决策需多视角对比、无标准答案 | ⚠️ 可用但非最优 | ✅ **高度适配** | ❌ 不适用 |
| **有历史沉淀样本、需标准化评测/打分/审核** | ⚠️ 需改造 | ❌ 不适用 | ✅ **高度适配** |
| 单一标准化 SOP 执行 | ✅ 单 Work Assistant 即可 | ❌ 不适用 | ❌ 不适用 |
| 模型库 < 5 个 | N/A | ⚠️ 边际收益低 | N/A (依赖样本库而非模型库) |
| **需要评判标准持续进化、人工介入修正标准** | ❌ 无机制 | ❌ 无机制 | ✅ **核心优势** |
| 极低延迟要求 (<3s) | ⚠️ 需流式/并行优化 | ❌ 不适配 | ❌ 不适配 (底延迟 10s+) |

### 最小可用原型搭建清单（通用架构 + 判卷模式）

1.  **资产盘点**：梳理现有业务能力，按「单一职责」拆分为候选 Work Assistant 列表；盘点历史评测/审核样本，建立标签体系。
2.  **契约定标**：
    *   通用：为每个 Assistant 补全 `summary`、`input/output_schema`、`tool_bindings`。
    *   判卷：定义 `JudgmentRubric` 与 `ScoringResult` JSON Schema；设计素材库标签体系（必含 `category`, `quality`, `rubric_version`）。
3.  **Router Prompt 工程化**：按「身份/任务/约束」三要素编写 Router 提示词，锁定 `ExecutionPlan` JSON Schema。判卷模式需内置「两阶段强制串行」编排逻辑。
4.  **素材库接入**：配置 ChatPAN Material 模块，验证 `insertMaterial with tags` 检索准确性与延迟。
5.  **调度器落地**：实现 `asyncio.gather` 并行分发（评分判断器可多实例取中位数）、模板渲染传参、结果回注 Router 上下文。
6.  **校验与 Replan 闭环**：在 Router Prompt 中强制植入「校验 → 决策 → Replan」思维链模板；判卷模式增加「维度完整性校验」「评分分布异常检测」。
7.  **迭代回环建设**：开发「人工复核标注界面 → 写回素材库 → 触发异步重抽维度」全链路自动化。
8.  **跑通 5 个端到端案例**：人工打分验证规划准确率、工具调用成功率、Replan 触发合理性、Rubric 迭代有效性。
9.  **建立版本三位一体**：Router Prompt 版本、Assistant Schema 版本、助手清单版本、素材库标签版本、Rubric 版本同步管理。

> **技术栈提示**：核心调度逻辑约 200 行 Python + 5 个 Prompt 模板（通用 Router、维度抽取、评分判断、复核辅助、迭代触发），无特殊依赖，可快速移植至 LangChain、AutoGen、Dify、Coze 等编排框架。

---

## 五、 交叉引用与延伸阅读

| 页面 | 关联说明 |
|------|----------|
| [[multi-agent-mental-model-router]] | 姐妹页：双智能体架构、思维模型路由、模型库检索、并行多视角求解、结构化答案聚合的结构化定义与术语规范 |
| [[ai-agents-paradigm-shift-software-2]] | 宏观背景：AI Agents 从内容生成工具升级为通用问题求解器的核心逻辑，文中已收录 Router Assistant 任务编排模式及 ChatPAN 多助手协同工程化落地实证 |
| [[chatgpt-as-commander-not-oracle]] | 分工心法对标：把模型从「求答案」改造成「接指令交活儿」，与本页「Router 只规划、Work 只执行」分工逻辑一致 |
| [[gpt-reverse-training-playbook]] | 方法论源头：先让 GPT 当教练教会人，再由人训练 GPT，可用于训练 Router 的「规划判断力」与分析型助手的「匹配判断力」 |
| [[outline-instruction-rule-distillation]] | 指令迭代纪律：细纲修改→问题记录表→归因分层→指令规则升级，适用于 Router/Work/汇聚三层 Prompt 的持续优化 |
| [[ai-writing-preference-loop]] | 偏好沉淀机制：把人工对汇聚结果的修改转化为汇聚层偏好规则，长期提升 `synthesis.decision_guide` 贴合度；判卷模式中「人工修正评分→写回素材库」同构 |
| [[chatgpt-role-instruction-framework]] | 三要素框架基础页：身份/任务/约束设定的通用方法论，本页 Router 与三角色 Prompt 均遵循此框架 |
| [[tietu-human-machine-collaboration-sop]] | SOP 工程化对标：贴图号「人把关、机器辅助」的可执行 SOP，展示约束设定与人审关口的工程化落地 |
| [[chatgpt-api-no-code-automation-pipeline]] | 自动化延伸：将 Router+Work 封装为 API 节点，接入无代码流程编排工具形成闭环流水线 |
| [[agent-peer-bridge-shared-workbench]] | 团队协作视角：主机 Codex 通过登录入口页开放给团队共用，记忆不搬运、会话隔离，与 Router Assistant 共享 Room 记忆机制形成对照 |
| [[chatgpt-prompt-calibration-layers]] | 提示词校准体系：五轴校准（认知-结构-语境-语言-身份），可用于判卷模式中「维度抽取 Prompt」与「评分判断 Prompt」的持续打磨 |

---

## 六、 关键词速查表

| 关键词 | 定义 | 归属层级 |
|--------|------|----------|
| Router Assistant | 实例化的调度型智能体，负责任务规划、助手动态编排、结果校验回环、最终聚合 | 通用架构核心 |
| Work Assistant | 实例化的执行型智能体，封装单一业务能力/工具/模型，标准化接口供 Router 调用 | 通用架构叶子节点 |
| 双智能体架构 | 调度层与执行层显式分离、标准化契约协作的最小编排单元 | 架构范式 |
| 任务规划 | Router 将用户意图拆解为带依赖、带校验标准、带回退预案的步骤序列 | 核心能力 1 |
| 记忆回传 | 利用平台原生记忆系统实现步骤级显式数据流传递与全局上下文共享 | 核心能力 2 |
| 工具动态调用 | Router 根据运行时上下文语义匹配 Assistant Summary/Schema，动态决定调用链路 | 核心能力 3 |
| 模型库说明书 | 思维模型路由模式下的中间契约，定义模型适用边界、入参出参、SOP、少样本 | 专用模式契约 |
| 分析型助手 | 专用模式下的 Router 变体：仅负责「读懂问题+匹配模型库」不产出答案 | 专用角色 1 |
| 执行型助手 | 专用模式下的 Work Assistant 变体：仅负责「应用单一思维模型求解」并行实例化 | 专用角色 2 |
| 结果汇聚层 | 专用模式下的聚合器：收敛多模型解法，输出可对比、可决策、可追溯的结构化答案 | 专用角色 3 |
| **维度抽取器** | **判卷模式下的分析型助手：从优劣样本归纳判卷量表 JudgmentRubric** | **判卷角色 1** |
| **评分判断器** | **判卷模式下的执行型助手：依据 Rubric 对新内容逐维打分，输出 ScoringResult** | **判卷角色 2** |
| **insertMaterial with tags** | **ChatPAN 原生功能：按业务标签精准检索素材注入上下文，支撑 Few-shot 分层抽样** | **判卷核心基建** |
| **JudgmentRubric** | **判卷量表结构化契约：维度定义、权重、等级描述、锚点样本引用，版本化管理** | **判卷核心中间件** |
| **自我迭代闭环** | **人工修正→样本入库→触发重抽维度→版本灰度→生效，实现评判标准持续进化** | **判卷核心流程** |
| 结构化答案聚合 | 汇聚层输出标准 Schema：含 routing_summary、solutions[]、synthesis、traceability | 专用交付物 |
| 版本三位一体 | Router Prompt 版本、说明书版本、模型库版本同步管理，汇聚层 traceability 全记录 | 运维纪律 |
| 中间确认关口 | 分析型助手输出入选清单后，用户可干预再触发执行层的人工回环机制 | 人机协作边界 |

---

## 版本记录

| 版本 | 日期 | 变更说明 | 操作人 |
|------|------|----------|--------|
| 1.0 | 2023-07-27 | 初版：沉淀大铭飞书分享的 ChatPAN 思维模型自动路由双智能体实践 | 知识库策展人 |
| 2.0 | 2026-01-16 | **重大重构**：引入通用 Router Assistant 调度架构（任务规划/记忆回传/工具动态调用），将思维模型路由作为特化模式纳入；补全 Work Assistant 接口规范、Execution Plan Schema、实战指标、最小原型清单；更新标题、描述、标签对齐最新主题 | 知识库策展人 |
| **3.0** | **2026-11-17** | **本次更新**：新增「Few-shot 判卷场景落地实证」完整章节（三），沉淀 `insertMaterial with tags` 分层抽样、两阶段协作（维度抽取→评分判断）、自我迭代闭环的产品雏形工程化细节；更新适配场景判据表、最小原型清单、关键词表；补全交叉引用至提示词校准、逆向训练等方法论页面 | 知识库策展人 |

---

> 本页面为结构化知识沉淀，方法本体以大铭 2023-07-27 及 2023-09-14 飞书文档实战复盘与最新接口实验为准。实战建议采用 **「通用架构做骨架、专用模式插槽位、版本三位一体做运维」** 三层落地策略。通用架构可直接服务于客服、销售、运营等复杂流程自动化；思维模型路由作为决策支持插件挂载至通用架构的一个 Work Assistant 或独立 Room 中；**Few-shot 判卷模式作为评测类任务的标准化解决方案**，复用通用调度层与素材库基建，替换 Work Assistant 为「维度抽取器/评分判断器」，即可快速交付具备自我进化能力的评测产品。

## 来源

- [20230920_27_derep](../sources/20230920_27_derep.md)
