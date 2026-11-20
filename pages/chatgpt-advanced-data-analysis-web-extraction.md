---
title: ChatGPT Advanced Data Analysis + MHTML 零代码网页数据抽取实操
description: 利用 ChatGPT Advanced Data Analysis（原 Code Interpreter）配合浏览器保存的 MHTML 文件，无需编写代码即可完成网页结构化数据抽取。核心流程：目标页另存为
  MHTML → 上传至 ADA → 指定 CSS class 选择器 → 导出 CSV。适合零编程基础人员快速获取单页列表类数据，边界在于无法自动翻页、需人工定位
  class、大文件受限于上下文窗口。
category: agent-engineering
tags:
- ChatGPT
- Advanced Data Analysis
- Code Interpreter
- MHTML
- 网页数据抽取
- 零代码
- 结构化数据
- CSS 选择器
- AI Agent
- 毅鸣
date: 2024-01-15
updated: '2026-11-20'
---

## 核心价值

**一句话定位**：让完全不会写代码的人，也能在 5 分钟内把「长列表型网页」的关键字段变成可下载的 CSV 表格。

- **门槛极低**：只需会「右键另存为」「按 F12 找 class」「用自然语言提需求」三项基础操作
- **保真度高**：MHTML 打包了样式、脚本、图片，离线也能完整还原 DOM 结构，避免单存 HTML 丢失资源
- **可复用性**：同一类页面（如电商列表、文章索引、榜单）只需换 class 名称即可复用提示词模板
- **典型收益**：作者实测从龙哥盟精华帖检索工具页抽取 30+ 条店铺风向记录，人工复制需 20 分钟，ADA 方案 3 分钟出表

> **来源锚点**：毅鸣《不写代码也能把网页数据搬回家？ChatGPT+Advanced Data Analysis 偷偷帮你搞定》（星球原文链接：`t.zsxq.com/11NJz2LL9`）

## 实操全流程

### 页面落地为 MHTML
| 步骤 | 操作 | 关键点 |
|------|------|--------|
| 1.1 | 打开目标网页 | 确保列表已完全加载（懒加载需下拉触发） |
| 1.2 | 右键 →「另存为」 | 格式下拉框选 **「网页，单文件 (*.mhtml)」** |
| 1.3 | 命名保存 | 建议用业务标识命名，如 `xhs_store_trend_20240115.mhtml` |

> **为什么是 MHTML？** 它把 HTML、CSS、JS、图片 Base64 编码后打包进单文件，上传后模型能直接解析完整 DOM 树；单存 `.html` 会丢失外链资源，导致 class 结构失真。

### 启动 Advanced Data Analysis 并上传
- 进入 ChatGPT Plus 界面，切换模型到 **GPT-4**，勾选 **Advanced Data Analysis**（原 Code Interpreter）
- 点击「+」上传刚才的 `.mhtml` 文件，等待「文件已就绪」提示

### 定位目标字段的 CSS class
1. 回到浏览器目标页，按 **F12** 打开开发者工具
2. 点击左上角「选择元素」图标（或 `Ctrl+Shift+C`）
3. 鼠标悬停/点击列表中某一行的目标字段（如店名、链接、标签）
4. 在 Elements 面板复制该节点的 `class` 属性值
   - 若同一字段对应多个 class，取**最稳定、最唯一**的一个
   - 示例：店名用 `.shop-title`，链接用 `.shop-link`，标签用 `.tag-item`

> **零基础技巧**：在提示词里直接把 class 名贴给模型，说「帮我把 class 为 `.shop-title` 的文本、`.shop-link` 的 href、`.tag-item` 的文本全抓出来，存成三列 CSV」

### 编写提示词并迭代
**最小可用提示词模板**：
```text
请解析上传的 MHTML 文件，提取以下字段并导出 CSV：
- 店名：class 为 ".shop-title" 的元素 innerText
- 链接：class 为 ".shop-link" 的元素 href 属性
- 标签：class 为 ".tag-item" 的所有元素 innerText，用 " | " 拼接
要求：
1. 处理中文编码，确保 CSV 不乱码
2. 去除首尾空白字符
3. 直接给我下载链接
```

**常见迭代点**：
- 首轮常漏掉中文编码 → 补「用 utf-8-sig 编码写入」
- 列表有分页 → 说明「只抓当前页，翻页需人工重复上传」
- 嵌套结构复杂 → 让模型先 `print(soup.prettify()[:2000])` 看结构再调选择器

### 下载与验收
- 模型返回 `.csv` 下载链接，点击保存
- 用 Excel / WPS 打开，核对：行数≈列表条数、字段对齐、无乱码
- 若异常，把报错堆栈或前 5 行原始文本贴回对话，继续微调

## 关键技术点速查表

| 技术点 | 说明 | 避坑提示 |
|--------|------|----------|
| **MHTML 解析库** | ADA 内置 `bs4` + `lxml`，可直接 `BeautifulSoup(mhtml_content, 'lxml')` | 大文件（>10MB）可能超时，建议先在浏览器「另存为」时只保留列表容器区域 |
| **class 选择器** | 支持 `.class`、`[attr=value]`、`:nth-child()` 等 CSS 语法 | 动态生成的 class（如 `.css-1x2y3z`）不可复用，改用父级稳定 class + 相对定位 |
| **中文编码** | `df.to_csv('out.csv', index=False, encoding='utf-8-sig')` | 不加 `-sig` 用 Excel 打开会乱码 |
| **上下文窗口** | 单次上传文件 + 代码 + 输出共享 128k tokens | 超长列表分批上传，或先用脚本切片再喂模型 |
| **无法联网** | ADA 不能自动翻页、登录、执行 JS 渲染 | 需人工完成「登录→翻页→另存 MHTML」全链路，ADA 只负责解析 |

## 适用场景与边界判断

### ✅ 适合的场景
- **静态/半静态列表页**：电商商品列表、文章索引、榜单排行、目录页
- **字段固定、结构规整**：每行同构，class 稳定
- **单页数据量 < 200 条**：一次上传即可搞定
- **一次性/低频抽取**：不值得写爬虫、配置 RPA 的临时需求

### ❌ 不适合的场景
| 场景 | 替代方案 |
|------|----------|
| 需登录、验证码、JS 渲染才能看到数据 | [[chatgpt-assisted-crawler-workflow]]（Selenium + ChatGPT 生成脚本） |
| 多页/无限滚动、需自动翻页 | [[chatgpt-api-no-code-automation-pipeline]]（API + RPA/Webhook 闭环） |
| 高频/定时监控、数据入库 | 自建爬虫 / [[web-rpa-tool-selection-and-troubleshooting]]（影刀/Automa 定时任务） |
| 单页 > 500 条或文件 > 15MB | 先用浏览器插件/脚本切片，再分批喂 ADA |
| 复杂嵌套/动态 class/Shadow DOM | 人工写解析脚本，或 [[ai-coding-session-discipline]] 结对编程模式 |

## 评论区补充视角（实战印证）

| 观点 | 代表 | 核心信息 |
|------|------|----------|
| **「没有合适指令模型会抓不到；单页文件无法跨页」** | 良辰美 | 确认 ADA 非联网 Agent，需人工喂单页、写精确选择器 |
| **「对不懂代码的人，比手工复制仍省时间」** | 毅鸣（作者回复） | 定位核心受众：零基础、低频、单页场景 |
| **「可封装成工具复用」** | 人好话不多 | 指向工程化方向：把「上传→解析→下载」做成本地脚本/插件，复用选择器配置 |
| **「代码解释器本身不能联网，效率不算高」** | 伟业 | 客观边界：不替代爬虫/RPA，只是「无代码门槛下的权宜之计」 |

## 交叉引用与延伸阅读

### 同技术栈进阶路径
- [[chatgpt-assisted-crawler-workflow]]：从「手工存 MHTML」进化到「ChatGPT 生成 Selenium 脚本自动登录翻页抓取」
- [[chatgpt-api-no-code-automation-pipeline]]：用官方 API + 无代码编排（Webhook/IFTTT）构建全自动采集→清洗→入库流水线
- [[chatgpt-python-crawler-beginner-archive]]：零基础用 ChatGPT 写出首个可跑通的 Python 爬虫（含环境搭建、定位 class、异常定位、增量修复）
- [[ai-coding-session-discipline]]：长期与 AI 结对写代码的五要素报错模板、两试换面、存档点、五环节定位等执行纪律

### 同场景替代方案
- [[web-rpa-tool-selection-and-troubleshooting]]：影刀/Automa/阿里系 RPA 零代码配置网页端自动化，含 13 次拖拽实操 ChatGPT 批量输入输出案例
- [[batch-video-clip-tool-feishu-archive]] / [[batch-video-production-tool-capabilities]]：批量剪辑工具的「文案抽取/批量配音/尺寸裁剪」能力，适配视频号/抖音素材流水线
- [[chrome-extension-multi-platform-keyword-content-automation]]：技术老baby 自研 Chrome 扩展，一键汇总六大平台联想词 → ChatGPT 批量写稿 → WordPress 自动发布

### 方法论迁移
- [[chatgpt-feeding-guide-multimodal-input]]：PDF/网页/长文本/数据表/书籍/聊天记录等多模态投喂 ChatGPT 的通用技巧与上下文管理
- [[chatgpt-message-editing-batch-workflow]]：通过修改对话历史实现「指令固定、材料可替换」的批量处理模式，避免重复敲提示词
- [[chatgpt-prompt-calibration-layers]]：从伪代码分步、行业行话、英文提示词三层校准到身份四问、人物 DNA、指令引导词自检的五轴校准体系

### 同作者其他沉淀
- [[chatgpt-book-review-prompt-playbook]]：枫晓陌 7 步拆书稿工作流 + 5W1H/蒙太奇/笛卡尔/洋葱阅读四大方法论集成 Prompt
- [[chatgpt-wechat-emotional-viral-writing-six-steps]]：公众号爆文六步法/三环流水线/双角色提示词/标题盲测/入池验证全链路 SOP

---

> **页面维护提示**：若 ADA 版本迭代带来新能力（如原生支持分页、增大上下文、内置选择器可视化工具），请在「关键技术点速查表」与「适用场景与边界判断」同步更新，并补充实测案例。

## 来源

- [20230905_28_derep](../sources/20230905_28_derep.md)
