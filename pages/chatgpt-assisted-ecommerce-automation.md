---
title: ChatGPT 辅助电商运营自动化脚本生成通用打法：以闲鱼二手书表单为例
description: 沉淀用 ChatGPT 快速生成电商运营侧 Userscript/Tampermonkey 自动化脚本的通用打法：需求拆解、提示词引导、分步验证、人工兜底，以闲鱼二手书表单自动化为实证样本
category: agent-engineering
tags:
- ChatGPT
- Userscript
- Tampermonkey
- 闲鱼
- 二手书
- 表单自动化
- 电商运营
- AI辅助开发
- 提示词工程
- 人工兜底
date: 2025-01-15
updated: '2026-11-13'
---

## 核心打法概述

本页面固化一套**用 ChatGPT 快速生成电商运营侧 Userscript/Tampermonkey 自动化脚本的通用打法**，核心四步：

1. **需求拆解**：把重复性表单操作拆成原子动作（选分类、选店、填标题、填描述、勾选上架）
2. **提示词引导**：采用「角色设定 + 任务拆解 + 约束条件 + 分步验证」的结构化提示词模板
3. **分步验证**：每个原子功能单独跑通、再串联，遇到报错用「五要素报错模板」回传给模型
4. **人工兜底**：反爬、验证码、违禁词检测等不可控环节保留人工介入口，不追求全自动闭环

> 实证样本：闲鱼二手书发布表单自动化，从人工逐条填写 → ChatGPT 生成 Tampermonkey 脚本 → 实现「自动匹配分类、自动选店、自动写标题描述、自动勾选立即上架」，后续计划接入违禁书自动检测。

## 实证样本：闲鱼二手书表单自动化

### 业务背景与痛点
- 场景：闲鱼二手书无货源模式，需申请出版物许可证，证件办理期间先跑通发布流程
- 痛点：每天手动上传几十本，**分类、店铺、标题、描述、上架勾选**高度模板化，重复劳动占比 > 80%
- 目标：把重复劳动交给脚本，精力集中在选品、定价、文案差异化上

### 已实现功能清单
| 原子动作 | 实现方式 | 验证状态 |
|----------|----------|----------|
| 自动匹配分类 | DOM 选择器 + 关键词映射表 | ✅ 已跑通 |
| 自动选定店铺 | 多店矩阵下拉框定位 + 预设店铺 ID | ✅ 已跑通 |
| 自动写入商品标题 | 模板变量替换（书名+成色+价格锚点） | ✅ 已跑通 |
| 自动写入商品描述 | 富文本编辑器注入 + 固定话术块拼装 | ✅ 已跑通 |
| 自动勾选「立即上架」 | Checkbox 触发 click 事件 | ✅ 已跑通 |
| 违禁书自动检测 | 计划接入关键词黑名单 + ISBN 校验 API | 🔄 规划中 |

### 技术栈与部署形态
- **Userscript / Tampermonkey**：零部署、浏览器端直跑、无需服务器
- **选择器策略**：优先 `data-*` 属性 > 稳定 class > XPath 兜底，规避前端迭代导致的失效
- **配置外置**：分类映射、店铺 ID、话术模板均放在脚本头部 `CONFIG` 对象，非程序员也能改

## 通用打法详细拆解

### 需求拆解：从业务流程到原子动作清单
```markdown
# 标准拆解模板
## 业务流程
1. 打开发布页 → 2. 选分类 → 3. 选店 → 4. 填标题 → 5. 填描述 → 6. 勾选上架 → 7. 点发布

## 原子动作表
| 步骤 | 操作类型 | 目标元素特征 | 变量输入 | 异常分支 |
|------|----------|--------------|----------|----------|
| 2 | 单选下拉 | `select[name="category"]` | ISBN→分类映射表 | 无匹配分类→人工选 |
| 3 | 单选下拉 | `select[data-shop-id]` | 预设店铺 ID | 店铺失效→报警 |
| 4 | 文本输入 | `input#title` | 模板：`{书名} {成色} {价格锚点}` | 超字数→截断提示 |
| 5 | 富文本注入 | `.editor-container` | 固定话术块 + 动态参数 | 编辑器未就绪→轮询等待 |
| 6 | Checkbox | `input[name="autoPublish"]` | 常量 true | 已勾选→跳过 |
```

> **关联页面**：[[xianyu-listing-eight-elements]] 已沉淀闲鱼二手书上架八要素（主图、闲鱼币折扣、标题词眼、文案模板、低价引流、标签叠加、圈子导流、地区借力），本脚本覆盖其中标题、描述、标签/分类、上架勾选四项。

### 提示词引导：结构化模板与角色设定

#### 核心提示词骨架（可直接复用）
```markdown
# Role
你是一名资深前端自动化工程师，擅长编写 Tampermonkey/Userscript，熟悉电商后台 DOM 结构与反爬规避。

# Task
为「闲鱼二手书发布页」编写自动填表脚本，实现下列原子动作：
1. 自动匹配分类（依据 ISBN 查映射表）
2. 自动选定店铺（多店矩阵下拉框）
3. 自动写入标题/描述（模板变量替换）
4. 自动勾选「立即上架」

# Constraints
- 选择器优先级：data-* > 稳定 class > XPath 兜底
- 所有配置集中在脚本头部 CONFIG 对象，键名语义化
- 每个原子动作封装为独立 async 函数，返回 {success, error?}
- 遇到验证码/滑块/频控直接抛出 MANUAL_INTERVENTION 错误码，不重试
- 兼容 Tampermonkey @grant GM_xmlhttpRequest / GM_setValue / GM_getValue
- 代码风格：ES6+、JSDoc 注释、单文件 ≤ 300 行

# Verification Protocol
1. 先只给「自动匹配分类」函数，我跑通再要下一个
2. 报错时我会按「五要素报错模板」回传，你只改对应函数
3. 全部函数就绪后，再给串联主流程 `autoFillAll()`
```

#### 关键引导技巧
| 技巧 | 作用 | 示例 |
|------|------|------|
| **角色前置** | 锁定代码风格与工程化约束 | 「资深前端自动化工程师」 |
| **分阶段交付** | 降低上下文长度、便于单点验证 | 先给函数、再给主流程 |
| **错误码约定** | 统一人工兜底触发条件 | `MANUAL_INTERVENTION` |
| **配置外置化** | 非技术人员可直接改参数 | `CONFIG.categoryMap` |
| **选择器策略显性化** | 减少前端迭代导致的维护成本 | 优先级表写进约束 |

> **关联页面**：[[chatgpt-role-instruction-framework]] 三要素框架（身份/任务/约束）直接复用；[[chatgpt-as-commander-not-oracle]]「命令式使用」心法贯穿全程——人拆需求、定接口、判验收，模型只交代码。

### 分步验证：最小可跑通单元 + 五要素报错回传

#### 验证节奏
```mermaid
graph LR
    A[原子函数 1: 匹配分类] -->|跑通| B[原子函数 2: 选店铺]
    B -->|跑通| C[原子函数 3: 写标题]
    C -->|跑通| D[原子函数 4: 写描述]
    D -->|跑通| E[原子函数 5: 勾选上架]
    E -->|跑通| F[串联主流程 autoFillAll]
    F -->|跑通| G[真实环境压测 20 单]
    G -->|通过| H[释放给运营使用]
```

#### 五要素报错模板（报错时一次性贴给 ChatGPT）
```markdown
## 报错上下文
1. **目标函数**：`autoSelectCategory()`
2. **复现步骤**：打开发布页 → 执行脚本 → 控制台报错
3. **完整报错堆栈**：
   ```
   TypeError: document.querySelector(...) is null
       at autoSelectCategory (userscript.html:42)
   ```
4. **当前 DOM 片段**（DevTools Copy outerHTML）：
   ```html
   <select name="category" class="ant-select-hidden" style="display:none"></select>
   ```
5. **预期 vs 实际**：预期选中「图书/教材」，实际抛错元素不存在

## 约束提醒
- 请只修改 `autoSelectCategory` 函数
- 保持 CONFIG 结构不变
- 选择器按优先级重试：data-category → .ant-select → XPath
```

> **关联页面**：[[ai-coding-session-discipline]] 完整沉淀了「五要素报错模板」「两试换面」「存档点」「五环节定位」「只读排查」五大执行纪律，本打法直接复用。

### 人工兜底：不可控环节的显性设计

| 不可控环节 | 兜底策略 | 触发信号 | 人工动作 |
|------------|----------|----------|----------|
| 验证码/滑块 | 抛出 `MANUAL_INTERVENTION`，脚本暂停，浏览器弹 toast 提示 | 检测到 `.captcha-container` / `slider` | 手动完成验证 → 点「继续」按钮（脚本监听 `continueBtn`） |
| 违禁词拦截 | 发布前预检：本地黑名单 + 远程 API，命中则标红不提交 | `checkForbiddenWords()` 返回 `true` | 人工改标题/描述 → 重新点「自动填表」 |
| 前端结构变更 | 选择器失效计数 > 3 次/周 → 自动发飞书通知维护者 | `selectorFailCount` 持久化存储 | 维护者更新 SELECTOR_MAP 映射表 |
| 账号风控/限流 | 检测到「操作过于频繁」文案 → 指数退避 + 人工换号 | 文案匹配 / 频控 HTTP 429 | 切换账号 / 等待解封 |

> **关联页面**：[[agent-permission-release-tiers]] 权限分级思路迁移至此——常规修改（选择器、模板）由运营自主，收费/权益/规则重写（违禁词库更新、风控策略调整）必须弹回开发者确认。

## 复用清单：把打法沉淀为可直接拿走的资产

### 通用提示词模板文件（`prompt-templates/userscript-gen.md`）
- 角色、任务、约束、验证协议四段式
- 附带「五要素报错模板」与「选择器优先级表」两个附件区块
- 变量区：`{{PLATFORM}}` `{{FORM_URL}}` `{{ATOMIC_ACTIONS}}` `{{CONFIG_SCHEMA}}`

### 标准化 CONFIG Schema（`schemas/xianyu-book-config.json`）
```json
{
  "categoryMap": { "ISBN前缀": "分类值" },
  "shopIds": ["shop_001", "shop_002"],
  "titleTemplate": "{bookName} {condition} 闲鱼币抵扣",
  "descBlocks": ["话术块1", "话术块2"],
  "forbiddenKeywords": ["违禁词1", "违禁词2"],
  "selectors": {
    "category": "[data-category]",
    "shop": "[data-shop-id]",
    "title": "#title",
    "desc": ".editor-container",
    "publish": "input[name='autoPublish']"
  }
}
```

### 最小验证清单（`checklists/userscript-smoke-test.md`）
- [ ] 单函数跑通：每个原子函数在 Console 单独调用返回 `{success: true}`
- [ ] 串联跑通：`autoFillAll()` 无报错、表单字段全部回填正确
- [ ] 异常分支：验证码页、违禁词页、网络断开页分别触发兜底
- [ ] 真实压测：连续发布 20 单，成功率 ≥ 95%，零违规
- [ ] 维护性：前端迭代后，仅改 `selectors` 配置即可恢复，无需动代码

## 迁移指南：把打法复用到其他电商表单场景

| 目标场景 | 复用点 | 需调整点 |
|----------|--------|----------|
| 抖音小店商品发布 | 原子拆解法、提示词骨架、验证节奏 | 选择器映射、富文本编辑器注入方式、风控特征 |
| 拼多多商家后台批量改价 | CONFIG 外置化、错误码约定、人工兜底 | 列表页批量勾选、分页处理、频控策略 |
| 亚马逊 Listing 编辑 | 五要素报错模板、存档点纪律 | 多标签页协同、变体管理、合规预检 |
| 视频号小店订单打单 | 角色设定、分步验证 | 打印组件调用、面单模板、物流接口 |

> **关联页面**：[[browser-extension-zero-to-one-ai-assisted]] 记录从零基础到首个浏览器扩展的完整路径，本打法可视为其「运营侧表单自动化」垂类特化版；[[chatgpt-assisted-crawler-workflow]] 同属「ChatGPT 生成自动化代码」谱系，区别在于爬虫侧重「取数」，本打法侧重「填表+提交」。

## 常见坑位与规避对策

| 坑位 | 现象 | 规避对策 |
|------|------|----------|
| 选择器过度依赖 class | 前端重构 class 名导致全挂 | 强制要求 `data-*` 属性优先，无则向产品/前端提需求埋点 |
| 富文本编辑器注入失效 | `contentEditable` div 内容不触发 React/Vue 双向绑定 | 派发 `input`/`change` 事件 + 直接赋值 `innerHTML` 双管齐下 |
| 多店矩阵下拉框懒加载 | 脚本跑时下拉选项尚未渲染 | `waitForSelector` 轮询 + `MutationObserver` 监听选项挂载 |
| 闲鱼币/优惠券勾选项动态 | 不同类目显示不同促销组件 | CONFIG 增加 `promotionSelectors` 映射表，按类目动态勾选 |
| 账号切换后 Cookie 失效 | Tampermonkey 无法跨域读取 Cookie | 约定：脚本只负责填表，登录态由人工在浏览器侧维护 |

## 进阶演进路线

1. **配置平台化**：把 CONFIG 从脚本头部迁移到本地 JSON 文件 / 远程 Feishu 表格，运营改配置无需碰代码
2. **选品端联动**：接入 [[xianyu-beginner-product-selection]] 的选品雷达，ISBN 扫描 → 自动查映射 → 生成发布任务队列
3. **违禁词语义化**：从关键词黑名单升级为小模型（如 `bert-base-chinese` 微调）做语义级拦截
4. **多平台统一框架**：抽象 `BaseFormFiller` 类，平台差异仅体现在 `selectors` 与 `actionAdapters` 两个注入点
5. **人工兜底数据回流**：每次人工介入自动记录（字段、值、原因），定期训练/补全自动化规则，逐步提升自动化率

## 交叉引用索引

- 方法论源头：[[chatgpt-as-commander-not-oracle]]、[[chatgpt-role-instruction-framework]]、[[ai-coding-session-discipline]]
- 同谱系实践：[[chatgpt-assisted-crawler-workflow]]、[[browser-extension-zero-to-one-ai-assisted]]、[[chatgpt-python-crawler-beginner-archive]]
- 业务场景落地：[[xianyu-secondhand-book-automation-development]]、[[xianyu-secondhand-book-light-asset-manual-operation]]、[[xianyu-listing-eight-elements]]、[[xianyu-beginner-product-selection]]
- 组织/权限沉淀：[[agent-permission-release-tiers]]、[[human-assist-first-ai-entry]]、[[light-start-validation-and-upstream-bet-risk]]
- 运营侧配套：[[ai-workbench-business-pipeline]]、[[tietu-human-machine-collaboration-sop]]、[[tietu-startup-path-and-skill-accumulation]]

## 版本记录
| 版本 | 日期 | 变更摘要 | 操作人 |
|------|------|----------|--------|
| 1.0 | 2025-01-15 | 初版：固化四步打法、实证样本、提示词模板、验证清单、迁移指南 | 策展人 |

## 来源

- [20230613_157_derep](../sources/20230613_157_derep.md)
