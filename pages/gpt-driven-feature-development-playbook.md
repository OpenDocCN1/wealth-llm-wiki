---
title: GPT驱动功能开发五步工作法
description: 峰兄实战总结的用GPT从0到1开发软件功能模块的五步工作流：需求梳理、数据库设计、接口文档、后端代码实现、单元测试，形成可复用的AI辅助后端开发方法论。
category: agent-engineering
tags:
- GPT辅助开发
- 后端开发
- AI编程工作流
- 需求工程
- 数据库设计
- 接口文档
- 单元测试
- 峰兄
- 龙哥盟
date: 2023-06-15
updated: '2026-11-27'
---

## 概览

本页面沉淀世界五百强外企程序员**峰兄**实战总结的 **GPT驱动功能开发五步工作法**，将从0到1开发一个软件功能模块的过程标准化为五个关键环节：

1. **需求梳理** —— 把模糊业务语言转为结构化需求文档
2. **数据库设计** —— 从需求推导 ER 图、建表语句、索引策略
3. **接口文档** —— 定义契约先行，生成 OpenAPI/Swagger 规范
4. **后端代码实现** —— 按分层架构生成 Controller/Service/Repository 代码
5. **单元测试** —— 覆盖核心逻辑、边界条件、异常路径的测试用例

> **作者背景**：峰兄，世界五百强外企后端工程师，龙哥盟核心圈友，后加入「点金帮」专注企业级 GPT 培训与 AI 解决方案交付，八个月实现从零到六位数收入[[fengxiong-ai-entrepreneurship-8month-case]]。

## 核心工作流详解

### 步骤 1：需求梳理 —— 从业务语言到结构化规格

**目标**：消除歧义，产出《功能需求规格说明书》作为下游环节的唯一事实源头。

**关键动作**
- 向 GPT 投喂：**业务背景、用户角色、核心流程、验收标准、非功能性约束**
- 要求输出：**用例图、流程图、状态机、数据字典、API 契约草案**
- **人审关口**：产品/架构/测试三方联评，确认无歧义后冻结版本[[ai-coding-session-discipline]]。

**提示词骨架示例**
```text
# 角色
资深业务分析师，擅长把模糊需求拆解为可执行规格。

# 输入
- 业务背景：{...}
- 核心用户旅程：{...}
- 验收标准（Given/When/Then）：{...}
- 非功能约束：性能/安全/合规/兼容性

# 任务
输出结构化需求文档，包含：
1. 用例图（Mermaid）
2. 核心流程时序图
3. 实体关系与数据字典
4. API 契约草案
5. 验收清单（Checklist）

# 约束
- 禁止臆造未提及的业务规则
- 发现歧义必须标注「待确认」而非自行判断
```

### 步骤 2：数据库设计 —— 从实体关系到物理建表

**目标**：得到可直接执行的 DDL、索引策略、迁移脚本、回滚方案。

**关键动作**
- 基于步骤 1 的数据字典，让 GPT 生成 **概念/逻辑/物理三级模型**
- 明确命名规范、分库分表策略、软删除、乐观锁、审计字段等工程约定
- **人审关口**：DBA/架构评审索引覆盖率、大宽表拆分、读写分离兼容性。

**输出清单**
| 产物 | 说明 |
|------|------|
| `V1.0.0__init_schema.sql` | 基线建表脚本 |
| `index_strategy.md` | 索引设计理由与 `EXPLAIN` 预估 |
| `migration_checklist.xlsx` | 兼容性/回滚/数据清洗核对表 |

### 步骤 3：接口文档 —— 契约先行，前后端解耦

**目标**：生成 **OpenAPI 3.0 / Swagger** 规范文档，作为前后端并行开发、测试编写用例、网关配置的单一事实源头。

**关键动作**
- 输入：步骤 1 的 API 契约草案 + 步骤 2 的实体定义
- 要求 GPT 输出：`paths`、`components/schemas`、`securitySchemes`、`examples`、`error_codes`
- 引入 **契约测试** 思维：生成 `Pact`/`Spring Cloud Contract` 存根，保证实现不偏离文档[[ai-coding-session-discipline]]。

**规范化字段示例**
```yaml
/components/schemas/CreateOrderRequest:
  type: object
  required: [userId, skuId, quantity]
  properties:
    userId:
      type: string
      format: uuid
      description: 下单用户 ID
    skuId:
      type: string
      format: uuid
    quantity:
      type: integer
      minimum: 1
      maximum: 99
  example:
    userId: "a1b2-c3d4..."
    skuId: "sku-001"
    quantity: 2
```

### 步骤 4：后端代码实现 —— 分层架构下的增量生成

**目标**：在 **Controller → Service → Repository → Domain** 分层架构下，逐层生成可编译、可部署、可观测的代码。

**关键动作**
1. **脚手架先行**：用 GPT 生成统一的 `pom.xml`/`build.gradle`、统一异常、统一响应、链路追踪、审计拦截器等基础设施代码
2. **单元级生成**：**一次只生成一个类/方法**，附带同层级的单测骨架
3. **增量修复纪律**：同一处连续两次失败 → **换层面**（换提示词/换上下文/换模型）而非盲目重试[[ai-coding-session-discipline]]
4. **存档点机制**：每闯过一关（编译通过/单测绿/集成测过）在 Git 打标签 `checkpoint/feat-xxx-stepN`，便于秒级回滚

**分层生成顺序建议**
```mermaid
graph TD
    A[Domain Entity/VO/Enum] --> B[Repository Interface + Query DSL]
    B --> C[Service Interface + Impl]
    C --> D[Controller + DTO + Validator]
    D --> E[Integration Test Skeleton]
```

**典型 Prompt 片段**
```text
# 角色
Spring Boot 3.x 资深后端工程师，遵循《阿里巴巴 Java 开发手册》与团队内部规约。

# 上下文
- 已冻结需求文档 v1.2
- 数据库 DDL v1.0.0
- OpenAPI 文档 v1.1
- 现有代码库结构：{tree -L 3}

# 任务
实现 OrderService.createOrder(CreateOrderRequest)：
1. 幂等性校验（Redis 分布式锁 + 数据库唯一索引兜底）
2. 库存扣减（乐观锁 + 补偿机制）
3. 订单落库（事务边界最小化）
4. 发布领域事件 OrderCreatedEvent

# 约束
- 只输出 OrderServiceImpl.java 与对应单测骨架
- 禁止引入未在 pom.xml 声明的依赖
- 所有异常统一抛出 BizException(code, message)
```

### 步骤 5：单元测试 —— 守住回归底线

**目标**：核心业务逻辑 **行覆盖 ≥ 85%、分支覆盖 ≥ 70%**，且测试可作为活文档。

**关键动作**
- **测试金字塔**：单测 70% + 集成测 20% + 契约测 10%
- **命名规范**：`givenXxx_whenXxx_thenXxx` / `shouldXxxWhenXxx`
- **数据构建**：用 `TestDataBuilder` 模式替代硬编码，配合 `@Sql`/`Testcontainers` 隔离环境
- **边界与异常**：每个公共方法至少覆盖 **正常路径、空指针、越界、并发冲突、下游超时/熔断** 五类场景
- **CI 门禁**：合并请求必须通过 `mvn verify` + `sonar` 质量阈，失败阻断合并[[ai-coding-session-discipline]]。

## 实战效能对比（作者自述）

| 指标 | 纯手工 | GPT 五步法 | 提升 |
|------|--------|------------|------|
| 需求文档产出 | 4h | 45min | **5.3×** |
| DDL + 索引设计 | 2h | 20min | **6×** |
| OpenAPI 文档 | 3h | 30min | **6×** |
| 单模块后端代码（~800 行） | 1.5d | 3h | **4×** |
| 单测覆盖核心逻辑 | 1d | 1.5h | **5.3×** |
| **端到端交付周期** | **~4.5d** | **~1d** | **4.5×** |

> **说明**：数据为作者在「点金帮」企业级交付项目中的实测中位数，受团队熟练度、业务复杂度、模型版本影响较大，仅供参考。

## 关键纪律与避坑指南

| 纪律 | 违反后果 | 对应环节 |
|------|----------|----------|
| **需求冻结后不改**，变更走 Change Request 流程 | 下游全部返工，信任崩塌 | 步骤 1 |
| **DDL 先评审再执行**，禁止「先跑再改」 | 线上锁表、数据不一致 | 步骤 2 |
| **接口文档即契约**，实现偏离文档视为 Bug | 前后端联调地狱、网关放行脏数据 | 步骤 3 |
| **单次只生成一个类**，编译不过不进入下一步 | 上下文污染、幻觉叠加 | 步骤 4 |
| **单测先行/并行**，不写测试不提 MR | 重构不敢动、回归靠祈祷 | 步骤 5 |

## 与现有知识体系的映射

| 本工作流环节 | 关联既有页面 | 互补关系 |
|--------------|--------------|----------|
| 需求梳理/接口契约 | [[ai-assisted-fullstack-web-workflow]] | 全栈视角下的契约先行实践 |
| 代码生成纪律/存档点 | [[ai-coding-session-discipline]] | 同源的「五要素报错模板」「两试换面」「存档点」纪律 |
| 爬虫/数据采集场景 | [[chatgpt-assisted-crawler-workflow]] | 非标准 CRUD 场景的 AI 结对范式 |
| 编程私教/零基础入门 | [[ai-programming-tutor-prompt-playbook]] | 从「被辅助」到「教会人再被人训练」的反向训练闭环 |
| 视频/前端生成管线 | [[codex-remotion-video-pipeline]] | Codex 编排 + 代码化渲染的工程化对标 |
| 浏览器插件/小程序零代码 | [[browser-extension-zero-to-one-ai-assisted]]、[[ai-no-code-mini-app-productization]] | 非后端工程师的同源方法论迁移 |
| API 自动化/无代码流程 | [[chatgpt-api-no-code-automation-pipeline]] | 从「代码生成」延伸到「流程编排」的第二增长曲线 |

## 完整版参考

- **飞书文档**（含完整 Prompt 模板、代码片段、评审清单）：  
  https://l0lupq5bcjq.feishu.cn/docx/G48SdYOWKo7LCLxAh6DcqgiInwe
- **作者进阶路径**：镜像站试水失败 → 提示词工程深耕 → 私有模型企业知识库 → 加入点金帮聚焦企业级 GPT 培训与解决方案[[fengxiong-ai-entrepreneurship-8month-case]]
- **工具链补充**：Warp 智能终端替代传统 zsh/oh-my-zsh，提升终端交互效率[[fengxiong-warp-ai-terminal-feishu-archive]]

## 迭代建议

1. **把五步做成 Skill/Plugin**：将每步的 Prompt 模板、校验清单、产出物模板封装进团队共享的 AI 工作台，实现「拎包入住」[[ai-workbench-encapsulation-standard]]。
2. **引入「人审关口」显性化**：在 GitLab CI 嵌入「需求评审通过」「设计评审通过」「测试覆盖达标」三个强制 Gate，防止人工跳过[[agent-permission-release-tiers]]。
3. **度量而非感知**：收集「Prompt 调用次数/代码行数」「人工修改比例」「缺陷逃逸率」三指标，量化工作流成熟度[[measurement-prerequisite-growth]]。
4. **向上游延伸**：把「需求梳理」前置为「机会评估 → 原型验证 → 需求冻结」三阶段，形成从商机到交付的完整价值流[[complaint-driven-demand-discovery]]。

---

> **一句话总结**：把「写代码」拆成「需求→数据→契约→实现→测试」五个可度量、可评审、可回滚的标准动作，再用 GPT 在每个动作上加杠杆——**工具不替代工程纪律，纪律让工具不再失控**。

## 来源

- [20231128_24_derep](../sources/20231128_24_derep.md)
