---
title: ChatGPT 辅助零基础爬虫实战工作流
description: 亮仔分享 ChatGPT 辅助非程序员编写爬虫的完整实战案例，从需求澄清、Selenium 脚本生成、异常定位到增量修复，附飞书教程链接与
  RPA 替代方案，补强非程序员用 AI 写爬虫的可复用路径
category: agent-engineering
tags:
- ChatGPT
- Python爬虫
- Selenium
- 非程序员
- 零基础入门
- 影刀RPA
- 增量修复
- 飞书教程
- agent-engineering
date: 2023-09-21
updated: '2026-11-22'
---

## 核心观察：非程序员用 AI 把「跨平台热文聚合」变成可跑通的脚本

作者 **亮仔**（社群成员）面临痛点：AIGC 话题爆发期，需在 🛰️（微信公众号/视频号生态）与知乎两大平台高频切换抓取热文，耗时费力。搜狗搜索恰好能同时覆盖两平台内容，遂决定**让 ChatGPT 生成一套 Python + Selenium 自动化采集脚本**，实现「一日一抓、自动入表」。

- **输入**：检索词「AIGC」、目标站点搜狗微信/知乎搜索、翻页深度 10 页
- **过程**：需求结构化 → ChatGPT 生成初版脚本 → 实测报错 → 异常信息回喂 → 增量修复 → 全量跑通
- **产出**：
  - 可复用的 `sogou_zhihu_aigc_crawler.py`（含翻页、字段提取、Excel 写入）
  - 飞书完整教程文档：[`bc8fd5oefm.feishu.cn/docx/F8VxdpYUxovdgkxVeTpcPZLXn4P`](https://bc8fd5oefm.feishu.cn/docx/F8VxdpYUxovdgkxVeTpcPZLXn4P)
  - 后续补充：**完全不依赖 Python 环境的影刀 RPA 爬虫方案**（见作者主页第二弹）

> 该案例不直接产生收入，但完成后获得实打实的正反馈：**「把一件烦人的手工活交给脚本，自己腾出时间做决策」**。这与 [[action-methodology-resonance-framework]] 中「微动作启动正反馈飞轮」的心法一致。

## 技术路径：Selenium 模拟真人浏览 + ChatGPT 全程结对

### 为什么选 Selenium 而非 requests/Playwright

| 考量点 | 说明 |
|--------|------|
| 搜狗反爬策略 | 对无浏览器指纹、固定 UA、高频请求极其敏感；Selenium 复用真实 Chrome Profile 可大幅降低封禁率 |
| 翻页交互复杂 | 搜狗微信搜索结果页为动态渲染，翻页按钮需 JS 触发，Selenium 原生支持 |
| 非程序员认知负荷 | 「打开浏览器 → 点翻页 → 抓字段」的心智模型与 Selenium API 一一对应，沟通成本最低 |

### ChatGPT 在链路中的分工（命令式使用模式）

| 环节 | 人工做什么 | ChatGPT 做什么 | 验收标准 |
|------|------------|----------------|----------|
| 需求拆解 | 给出「目标 URL、检索词、翻页深度、输出字段、文件命名规则」 | 生成 `webdriver` 初始化、显式等待、XPath 定位、翻页循环、DataFrame 写入的完整骨架 | 能跑通首页样本 |
| 异常定位 | 把完整报错堆栈、当前脚本、运行结果（仅末页数据）贴回对话 | 定位「列表累积变量作用域错误 + 写入时机过早」两大漏洞，给出修正版 | 连续跑 10 页无丢数据、无 403/超时 |
| 增量修复 | **坚持把当前脚本完整贴回**，要求「在原有逻辑上局部修补」而非「重写」 | 仅修改有缺陷的函数/变量，保持其余逻辑稳定 | 变更行数 < 15%，核心流程不重构 |
| 安全策略 | 补充「随机等待 2-5s、复用本地 Chrome Profile、单日上限 200 条、验证码人工兜底」 | 将策略封装为 `safe_get()`、`random_sleep()` 等复用函数 | 实测单日 100 条零封号 |

> 这种「人定规则、模型填代码、人抽检」的分工模式，与 [[chatgpt-as-commander-not-oracle]] 的「命令式使用、人审关口」完全对齐。

## 关键转折：从「仅保留末页」到「全量入表」的异常复盘

### 现象还原

1. **初版脚本跑完**，控制台抛 `StaleElementReferenceException`，但 `AIGC_20230315.xlsx` 已生成
2. **打开表格**：仅有第 10 页的 10 条记录，前 9 页数据全丢
3. **作者直觉**：不是反爬拦截，是「数据没存住」

### ChatGPT 两轮诊断对比

| 轮次 | 提问方式 | ChatGPT 回复特征 | 作者动作 |
|------|----------|------------------|----------|
| 第 1 轮 | 仅贴报错堆栈 + 现象描述 | 给出通用性解释（`StaleElementReference` 成因、显式等待写法），未定位业务逻辑漏洞 | 判断「太泛，解决不了丢数据问题」 |
| 第 2 轮 | **贴全量初版脚本 + 报错 + 运行结果** | 精准指出两处硬伤：<br>① `data_list` 在翻页循环外初始化，导致每页覆盖上一页<br>② `to_excel` 在循环内调用，每页覆盖写入 | 直接替换两处代码，再跑即通 |

> **核心心法**：把「上下文完整度」作为第一生产力——**给模型的不是报错，而是「当前完整代码 + 完整报错 + 完整现象」**。这与 [[ai-coding-session-discipline]] 中「五要素报错模板一次交齐证据」互为表里。

## 方法论落点：增量修复 > 重写，非程序员的「稳」胜过「快」

### 为什么拒绝「重写一份」

| 策略 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| **增量修复**（本案例） | 变更可控、历史逻辑保留、调试成本线性 | 需人工判断「哪里动、哪里不动」 | 已有可跑通骨架、仅需修补局部缺陷 |
| 重写/换实现 | 可能引入更优架构 | **一切从头调试、引入新 Bug 概率高、非程序员无法评估优劣** | 原方案根本不可行（如架构选型错误） |

> 作者实测：**「每次让它另写一份，它都换新实现，等于把已调通的翻页、定位、写入逻辑全推倒重来」**。这与 [[chatgpt-python-crawler-beginner-archive]] 中龙哥、青澈君双样本互证的「亲手跑通再封装」路径完全一致。

### 可迁移的最小闭环（非程序员可直接套用）

```mermaid
flowchart TD
    A[明确目标：抓什么、存成什么、跑多久] --> B[让 ChatGPT 给『需求表达清单』]
    B --> C[按清单填参数 → 获得初版脚本]
    C --> D[本地跑通首样本]
    D --> E{全量跑通?}
    E -- 否 --> F[贴全量脚本+完整报错+现象 → 要求增量修复]
    F --> D
    E -- 是 --> G[封装安全策略 → 沉淀为可复用模板]
    G --> H[换关键词/站点 → 只改选择器与字段映射]
```

## 进阶替代方案：影刀 RPA 完全不依赖 Python 环境

针对评论区 **越越** 提出的「完全不懂代码的人连 Python 环境都装不上」痛点，作者后续输出了 **影刀 RPA 爬虫方案**（第二弹）：

- **零代码可视化拖拽**：用影刀录制浏览器操作（打开搜狗 → 输入关键词 → 翻页 → 提取字段），生成流程图
- **ChatGPT 仅作「选择器修复助手」**：把报错的 XPath 贴给 GPT，让它给出更稳健的定位写法，再回填影刀节点
- **优势**：无需装 Python、chromedriver、虚拟环境；原生支持定时触发、多账号隔离、异常重试
- **适用人群**：完全不懂代码、只想「录制一次、定时跑」的运营/产品/运营助理

> 这条路径与 [[android-rpa-social-media-automation-playbook]]、[[web-rpa-tool-selection-and-troubleshooting]] 中的「移动端/Web 端 RPA 替代代码脚本」思路一致，**工具链下沉、认知门槛再降一级**。

## 社群验证与边界

| 验证维度 | 结果 | 说明 |
|----------|------|------|
| 复用性 | ✅ 换关键词「ChatGPT」「Midjourney」即可跑通 | 仅需修改 `SEARCH_KEYWORD` 与字段 XPath |
| 安全性 | ✅ 单日 100 条、连续 7 天零封号 | 依赖 Chrome Profile 复用 + 随机等待 + 人工兜底 |
| 门槛 | ⚠️ 需会「装 Python、开虚拟环境、跑脚本、看报错行号」 | 纯零基础仍需 1-2 小时补齐环境基础，参考 [[chatgpt-python-crawler-beginner-archive]] 入门路径 |
| 扩展性 | 🔄 翻页逻辑耦合搜狗 DOM，换站点需重写选择器 | 后续可抽象出 `PagePaginator` 基类，降低迁移成本 |
| RPA 替代 | ✅ 影刀方案实测可跑通同款需求 | 适合彻底不碰代码的团队成员 |

## 与既有实战页面的交叉引用

- **同类「AI 写爬虫」小白工作流**：[[chatgpt-python-crawler-beginner-archive]]——龙哥、青澈君双样本互证的「从装 Python 到 Excel 导出」完整闭环
- **抖音 AI 博主微信号批量采集**：[[douyin-ai-blogger-wechat-scraping-feishu-archive]]——同样用「模拟真人 + AI 生成代码」规避风控
- **小红书反爬环境下油猴脚本『凌云采集器』**：[[xiaohongshu-keyword-tool-viral-topic-selection]]——梨云用 ChatGPT 手搓采集器，解决列表滚动去重、详情素材按标题命名、多渠道一键切换
- **AI 结对编程执行纪律**：[[ai-coding-session-discipline]]——报错一次交齐证据、两试换面、留存档点，保障脚本从「跑通」到「稳跑」
- **命令式使用 ChatGPT**：[[chatgpt-as-commander-not-oracle]]——人定规则（选择器/停用词/标签体系），模型填代码，人抽检验收
- **RPA 替代代码脚本**：[[android-rpa-social-media-automation-playbook]]、[[web-rpa-tool-selection-and-troubleshooting]]——影刀/Automa 等可视化工具进一步降低门槛
- **风向标信号处理**：[[fengxiangbiao-crowding-and-co-creation]]——本脚本可作为「日级热文聚合」的轻量化风向标数据源，验证「信号捕捉→快速验证→落袋」闭环

## 可复用检查清单（迁移到新目标站点/关键词时）

- [ ] 目标站点是否需要登录？是否可复用本地 Chrome Profile（`user-data-dir`）？
- [ ] 列表页是分页还是无限滚动？翻页按钮 XPath/CSS 是否稳定？
- [ ] 详情页字段（标题/链接/来源/时间）容器 class 是否固定？需不需备选选择器？
- [ ] 安全策略（随机等待/Profile 复用/人工兜底）是否封装成独立函数 `safe_get()`？
- [ ] 异常处理是否覆盖 `StaleElementReference`、`TimeoutException`、`NoSuchElementException` 三大高频坑？
- [ ] 产出物是否包含「脚本+运行日志+异常复盘记录」三件套，便于二次传播与归档？
- [ ] **若团队有完全不懂代码成员**，是否准备了影刀 RPA 版本作为兜底方案？

## 飞书教程入口

- **Python + Selenium 完整版**：[`bc8fd5oefm.feishu.cn/docx/F8VxdpYUxovdgkxVeTpcPZLXn4P`](https://bc8fd5oefm.feishu.cn/docx/F8VxdpYUxovdgkxVeTpcPZLXn4P)
- **影刀 RPA 零代码版**：见作者主页第二弹（评论区已标注）

## 作者联系方式

- 🛰️：`ylw282426`（亮仔）
- 如有具体数据抓取需求，欢迎评论区留言，作者考虑后续做成专题

## 来源

- [20230926_17_derep](../sources/20230926_17_derep.md)
