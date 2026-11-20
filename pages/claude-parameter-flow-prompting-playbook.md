---
title: Claude 参数执行顺序与 XML 结构化提示词实战手册
description: 补全 Claude 参数流执行顺序（自上而下、自左向右扫描）、官方 XML 标签结构化提示词方法论、志愿者打卡思考提示词实战案例，以及 Claude
  与 GPT-4 写作风格对比心得。
category: llm-systems
tags:
- Claude
- 参数执行顺序
- XML标签
- 结构化提示词
- 官方方法论
- 打卡思考提示词
- 志愿者实战
- Claude对比GPT4
- 写作风格差异
- 李拜日
date: '2023-09-05'
updated: '2026-11-21'
---

## 核心洞察

本页面承接 [[claude-parameter-flow-prompting-playbook]]，补全三个关键缺口：

1. **参数执行顺序显性化**：Claude 对参数的扫描遵循 **「自上而下逐行、行内自左向右」** 的确定性顺序，同一参数重复出现非报错、非冗余，而是按顺序覆盖/叠加。
2. **官方结构化范式**：Claude 提示词工程师推荐使用 **XML 标签** 替代自由文本，将上下文、约束、示例、任务显式分块，显著降低歧义与幻觉。
3. **实战样本落地**：以「👸号爆文项目志愿者打卡思考」为场景，完整展示 XML 结构化提示词的骨架、推演思路与复用模板。

> 「参数流是『写配置』，XML 结构化是『写规范』。前者解决**怎么下指令**，后者解决**指令长什么样**。」—— 李拜日

---

## 一、Claude 参数执行顺序澄清

### 扫描规则

| 维度 | 规则 | 说明 |
|------|------|------|
| **行级顺序** | 从第一行到最后一行依次扫描 | 后出现的同名参数会覆盖或追加前值 |
| **行内顺序** | 单行内从左向右依次解析 | `/role 编剧 /genre 悬疑` 先锁定角色再锁定题材 |
| **同名参数** | 允许重复，按顺序生效 | 可用于「分阶段注入上下文 → 最后下任务」 |

### 实战示例

```text
/role 资深短视频运营
/viral_pattern 痛点-期待-方案-钩子
/platform 抖音
/viral_pattern 痛点-共鸣-方案-行动号召   # 覆盖前一行，针对不同账号调整结构
/target_audience 宝妈/30-35岁/二线城市
/task 拆解附件爆款视频，输出可复刻脚本模板
```

> **避坑提示**：若需「叠加」而非「覆盖」，请用不同参数名（如 `/viral_pattern_v1` `/viral_pattern_v2`）或在单行内用分隔符合并。

### 与参数流提问法的协同

- [[claude-parameter-flow-prompting-playbook]] 定义了「参数声明语法」与「参数字典沉淀」
- 本页补充「执行语义」，使参数字典可进一步标注 **执行优先级**、**覆盖策略**、**分阶段注入节点**

---

## 二、XML 标签结构化提示词：官方方法论

### 为什么要用 XML 标签

| 痛点 | 自由文本提示词 | XML 标签方案 |
|------|----------------|--------------|
| 上下文边界模糊 | 靠换行/标点靠感觉 | `<context>...</context>` 显式包裹 |
| 约束与任务混淆 | 易被模型「选择性执行」 | `<constraints>...</constraints>` `<task>...</task>` 强分离 |
| 示例注入无标记 | Few-shot 混在指令里 | `<examples>...</examples>` 独立区块，便于增删 |
| 复用/维护困难 | 改一处全身牵动 | 模块化标签，单块替换不影响其它 |

> 来源：Claude 官方提示词工程师分享（内部文档/社区公开演讲），核心主张：**「结构化即可控性」**。

### 标准骨架模板

```xml
<system>
  <role>你是资深短视频运营专家，擅长爆款拆解与脚本复刻</role>
  <background>
    用户正在参与「👸号爆文项目」志愿者打卡，需每日输出一条拆解笔记。
  </background>
</system>

<context>
  <platform>微信公众号（👸号）</platform>
  <target_audience>女性成长/职场/情感赛道，25-35岁，一二线城市</target_audience>
  <reference_materials>
    <material id="viral_1">附件：近期爆款文章链接/全文</material>
    <material id="viral_2">附件：对标账号历史爆款合集</material>
  </reference_materials>
</context>

<constraints>
  <constraint id="length">单条拆解 300-500 字，便于打卡发布</constraint>
  <constraint id="structure">必须包含：核心钩子、结构拆解、可复用模板、个人感悟四段</constraint>
  <constraint id="tone">专业但不装，像朋友复盘，避免学术术语堆砌</constraint>
  <constraint id="avoid">不输出通用建议（如「标题要吸睛」），只输出针对该篇的具体拆解</constraint>
</constraints>

<examples>
  <example id="demo_1">
    <input>某篇 10w+ 文章标题/正文</input>
    <output>
      【核心钩子】标题用「反常识+具体数字」制造张力……
      【结构拆解】开头悬念→中间分层论证→结尾金句收尾……
      【可复用模板】「为什么[常识]是错的？[数据]告诉你真相」……
      【个人感悟】这个「反常识开头」我下周选题直接试用……
    </output>
  </example>
</examples>

<task>
  请对附件 <material ref="viral_1"/> 进行拆解，输出格式严格遵循 <constraint ref="structure"/>。
  同时在「个人感悟」处结合志愿者自身账号定位给出 1 条可执行动作。
</task>

<output_format>
  markdown 代码块，便于直接复制到飞书/Notion
</output_format>
```

### 关键标签语义对照表

| 标签 | 作用 | 是否必填 | 备注 |
|------|------|----------|------|
| `<system><role>` | 定身份、设定能力边界 | ✅ | 等同参数流 `/role`，但可写长文本 |
| `<system><background>` | 交代业务背景、项目上下文 | ✅ | 减少模型「猜意图」 |
| `<context>` | 环境变量：平台、受众、素材引用 | ✅ | 素材用 `<material id="">` 索引，任务区引用 |
| `<constraints>` | 硬性约束清单，每条带 `id` | ✅ | 任务区可 `<constraint ref="id"/>` 反向引用 |
| `<examples>` | Few-shot 示例，输入输出成对 | ⭕ | 建议 1-3 条，过多反而干扰 |
| `<task>` | 核心指令，引用上方 id | ✅ | 单一明确动作，避免多任务混写 |
| `<output_format>` | 输出格式强制要求 | ⭕ | markdown/json/yaml 等 |

> **最小可用子集**：`<system><role>` + `<context>` + `<constraints>` + `<task>` 四块即可覆盖 80% 场景。

---

## 三、志愿者打卡思考提示词实战案例

### 场景背景

- **项目**：「👸号爆文项目」志愿者招募，2 天拉 34 位圈友上船
- **目标**：每人每日产出 1 条「爆款拆解+个人感悟」打卡笔记，坚持 21 天
- **痛点**：志愿者多为非写作背景，不会拆解、不会复盘、不知如何迁移
- **定位**：不做「帮写文章」的提示词（红海），做「辅助思考/打卡」的脚手架（蓝海）

### 完整提示词（飞书文档同款）

> 完整版已整理至飞书文档，含变量说明、进阶用法、常见问题 FAQ：  
> https://jx8v8j88mr6.feishu.cn/docx/MAZxdyTFBoWZcsxj2AKcjuDqnMh?from=from_copylink

```xml
<system>
  <role>你是「爆款拆解教练」，擅长引导新手从 0 到 1 学会结构化拆解与迁移应用</role>
  <background>
    志愿者正在参加「👸号爆文项目」21天打卡训练营。
    任务：每日阅读 1 篇爆款文章，输出「拆解笔记+个人感悟」在群内打卡。
    痛点：不会看结构、找不到钩子、感悟流于泛泛、不知如何套用到自己选题。
  </background>
</system>

<context>
  <platform>微信公众号（女性成长/职场/情感）</platform>
  <volunteer_profile>
    <account_positioning>{用户自填：如 职场女性的副业探索}</account_positioning>
    <writing_experience>{用户自填：如 从未系统写过公众号}</writing_experience>
    <current_goal>{用户自填：如 3个月内做到单篇 5000 阅读}</current_goal>
  </volunteer_profile>
  <today_material>
    <title>{文章标题}</title>
    <link>{文章链接}</link>
    <full_text>{文章全文或关键段落}</full_text>
  </today_material>
</context>

<constraints>
  <constraint id="structure">输出必须包含四段：【核心钩子】【结构拆解】【可复用模板】【个人感悟与行动】</constraint>
  <constraint id="hook_analysis">核心钩子须从「标题/开头/金句/结构/选题角度」五维中挑 1-2 个最关键的说透</constraint>
  <constraint id="template_concrete">可复用模板须给出「句式/结构/角度」三层可直接套用的模板化表达</constraint>
  <constraint id="personal_action">个人感悟必须落地为「本周选题/下篇文章/具体动作」之一，拒绝空泛感叹</constraint>
  <constraint id="tone">语气：鼓励为主、点拨为辅、像老友陪练，不说教、不贴标签</constraint>
</constraints>

<examples>
  <example id="demo_1">
    <input>
      <title>「我用 AI 把月薪 3k 变 30k，只做了这 3 件事」</title>
      <full_text>……</full_text>
    </input>
    <output>
      【核心钩子】标题用「具体数字对比+仅做 3 件事」制造极强诱惑感；开头直接抛结果截图，建立信任锚点。
      【结构拆解】结果先行→方法拆解（工具+提示词+流程）→避坑指南→复现清单→结尾邀请进群。
      【可复用模板】
        - 句式：「我用 [工具/方法] 把 [现状] 变 [结果]，只做了 [数字] 件事」
        - 结构：结果证据→核心步骤拆解→关键避坑→可执行清单→低门槛邀约
        - 角度：「普通人视角的降维打击」「零成本复现路径」
      【个人感悟与行动】我的账号定位是「职场女性副业探索」，这个「普通人视角+具体数字+可复现清单」的结构下周直接套用，选题定为「我用 Notion 把碎片时间变成副业收入，只做了这 2 件事」，今晚先整理 SOP 清单。
    </output>
  </example>
</examples>

<task>
  请基于 <context><today_material/></context> 与 <context><volunteer_profile/></context>，
  按 <constraint ref="structure"/> 要求输出今日打卡笔记。
  重点引导志愿者完成「从拆解到迁移」的思考闭环。
</task>

<output_format>
  markdown，四段式标题加粗，便于直接发群打卡
</output_format>
```

### 设计思路复盘（推演路径）

| 步骤 | 关键动作 | 对应标签 | 设计意图 |
|------|----------|----------|----------|
| 1 | 定身份：教练而非代写 | `<system><role>` | 确立「授人以渔」立场，输出必带引导性 |
| 2 | 装背景：项目+痛点+用户画像 | `<system><background>` + `<context><volunteer_profile>` | 让模型知晓「谁在用、用在什么场景、卡在哪」 |
| 3 | 立约束：四段式+各段细则 | `<constraints>` | 将「打卡合格标准」显式化，便于模型自检、人工验收 |
| 4 | 给示例：真实拆解+迁移动作 | `<examples>` | 用 1 条高质量样本锚定「好长什么样」 |
| 5 | 下任务：引用变量+指定闭环 | `<task>` | 单一任务、显式引用、强调「思考闭环」而非「生成文本」 |

> **可复用模式**：该骨架可直接迁移至「读书笔记打卡」「课程复盘打卡」「竞品分析打卡」等所有「素材输入→结构化输出→个人迁移」场景，仅替换 `<system><role>`、`<context><volunteer_profile>`、`<constraints>` 细则。

---

## 四、Claude 与 GPT-4 写作风格对比心得

### 直接结论（作者实测口径）

| 维度 | GPT-4 | Claude（Claude 2 / 3 系列） | 备注 |
|------|-------|----------------------------|------|
| **综合实力** | 领先 | 略逊 | 逻辑、指令遵循、代码、长文推理 GPT-4 更稳 |
| **人味/自然度** | 稍显「教科书/客服感」 | 更像「真人聊天/老友复盘」 | 主观体感，因人而异 |
| **中文长文写作** | 结构工整、用词规范 | 行文流畅、情绪颗粒度细 | Claude 更擅长「共情型」「叙事型」文本 |
| **抗封号/可用性** | 频繁风控、需备选方案 | 相对稳定、API/网页均顺滑 | 作者主因「不想再被封号折腾」选 Claude |
| **结构化提示词响应** | 对 JSON/Function Calling 支持原生更好 | XML 标签/自然语言结构化表现优异 | 非程序员用 XML 更友好 |

> **作者原话**：「我不敢称老师，顶多算个前排围观的小白。目前我的体感是，GPT4 的综合实力依然领先；我一直选择 Claude，更多是因为不想再被封号折腾了。」

### 选型建议决策树

```mermaid
flowchart TD
    A[需要写什么？] --> B{核心诉求}
    B -->|逻辑密集/代码/结构化输出/Function Calling| C[首选 GPT-4 / GPT-4o]
    B -->|情感共鸣/叙事长文/口语化文案/陪伴型对话| D[首选 Claude 3.5 Sonnet / Opus]
    B -->|怕封号/求稳定/国内直连/非技术背景| D
    B -->|两者都要/对比实测| E[双跑取长，用 [[chatgpt-role-instruction-framework]] Router 动态路由]
```

### 关于 JSON 与结构化输出的补充

- 作者明确表示：**现阶段水平「硬上 JSON 恐怕翻车概率更高」**，XML 标签+自然语言约束对非技术者更可控。
- 进阶方向：若需结构化输出接入下游系统，可在 `<output_format>` 指定 `json`，并在 `<constraints>` 增加 `strict_json: true`，配合 [[rag-corpus-processing-playbook]] 的「检索与生成解耦」架构落地。

---

## 五、关联知识页面与迁移路径

| 页面 | 关联点 | 迁移建议 |
|------|--------|----------|
| [[claude-parameter-flow-prompting-playbook]] | 参数流语法与执行顺序互补 | 将「参数字典」升级为「XML 标签库」，同源双模 |
| [[chatgpt-brtr-prompt-framework]] | BRTR 四字段可直接映射 XML 骨架 | `<system><role>`=Role, `<context>`=Background, `<constraints>`=Requirement, `<task>`=Task |
| [[chatgpt-role-instruction-framework]] | Router Assistant 可按任务类型动态选模型 | 将 Claude/GPT-4 选型决策树封装为 `/router_instruction` 参数 |
| [[wechat-viral-article-cot-prompt-workflow]] | CoT 爆文工作流可复用 `<examples>` 与 `<constraints>` 设计 | 打卡思考提示词作为 CoT 工作流的「每日微循环」前置环节 |
| [[ai-questioning-six-level-framework]] | 六层提问框架可用于 `<constraints>` 细则的深度拆解 | 引入「问题分量/权重案例」层级，提升约束颗粒度 |
| [[rag-corpus-processing-playbook]] | 语料处理与结构化生成的工程实践 | 将志愿者打卡积累的拆解库沉淀为 RAG 语料，支撑「历史最佳实践检索→新拆解生成」 |

---

## 六、待验证与演进方向

- [ ] **Claude 3.5 Sonnet / Opus** 下 XML 标签响应稳定性与长上下文表现
- [ ] **Claude Projects / Artifacts** 功能结合：将志愿者打卡提示词沉淀为 Project 级知识库，实现「人人有专属教练」
- [ ] **参数流与 XML 双模融合**：设计「参数流快速注入 → XML 精细控制」两阶段协议，适配「快速探索 → 定型交付」不同节奏
- [ ] **志愿者打卡数据飞轮**：收集 34 位志愿者 21 天打卡数据，分析「高完成率/高迁移率」提示词特征，反哺模板迭代
- [ ] **可视化提示词编辑器**：基于 XML Schema 生成低代码表单，进一步降低非技术门槛

---

## 七、一句话总结

**参数流解决「指令怎么下」，XML 结构化解决「指令长什么样」，志愿者打卡实战证明：把「教练思维」写进 `<system><role>`、把「合格标准」写进 `<constraints>`、把「迁移闭环」写进 `<task>`，非技术小白也能把大模型变成可复用的「思考脚手架」。**

---

## 来源

- [20230905_25_derep](../sources/20230905_25_derep.md)
- [20230912_21_derep](../sources/20230912_21_derep.md)
