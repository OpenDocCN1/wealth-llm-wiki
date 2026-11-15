---
title: 知识星球风向标帖子自动推送至企业微信机器人复盘案例
description: 记录赚钱航海学员小五在 ChatGPT+海外工具站航线中，用 Go 语言配合 ChatGPT 辅助开发、调用知识星球 API 实现风向标帖子自动推送至企业微信的完整工具复盘案例。
category: agent-engineering
tags:
- 知识星球
- 风向标
- 企业微信机器人
- Go语言
- ChatGPT辅助开发
- 自动化推送
- 赚钱航海
- 海外工具站
- 小五
date: 2024-01-15
updated: '2026-11-15'
---

## 案例背景与动机

**主人公**：赚钱航海第 N 期学员 **小五**，参与「ChatGPT + 海外工具站」航线。

**核心痛点**：
- 航海期间，「风向标」板块每日产出高质量情报密集，白天上班无暇实时跟进。
- 晚上补看历史记录耗时长、易遗漏，产生「错过一个亿」的焦虑感。
- 现有推送渠道（服务号/订阅号）门槛高（需企业认证、仅订阅号支持），不适合个人快速接入。

**解决方案**：利用 **Go 语言**编写跨平台机器人，**调用知识星球 API 拉取风向标动态**，通过 **企业微信群机器人 Webhook** 实时推送至个人/工作群。

**核心价值**：将「被动翻阅」转为「主动送达」，降低信息获取成本，复用碎片化时间（如上班摸鱼间隙）消费高价值情报。

## 技术实现架构

### 技术选型理由
| 组件 | 选型 | 关键决策依据 |
|------|------|--------------|
| **主语言** | **Go (Golang)** | 编译产物无依赖、单文件部署，原生支持 Windows/Linux/macOS 跨平台分发，适合个人服务器/闲置设备部署。 |
| **AI 辅助** | **ChatGPT (GPT-4)** | 处理 JSON 结构体定义、HTTP 请求封装、时间格式转换、正则清洗等「又烦又无聊」的样板代码，人工专注业务流程串联。 |
| **数据源** | **知识星球 Web API** | 非官方公开文档，但通过浏览器抓包获取 Cookie 后可直接调用，返回结构化 JSON，含话题分类、正文、图片、创建时间等字段。 |
| **推送通道** | **企业微信群机器人** | 免认证、免备案、配置即用，支持 Markdown/文本/图文消息，天然适配「上班族已在企微」场景。 |
| **部署载体** | 个人服务器 / NAS / 闲置笔记本 | 仅需执行 Shell 启动二进制文件，配合 `systemd`/`supervisor`/`crontab` 守护进程。 |

### 核心流程时序
```mermaid
sequenceDiagram
    participant User as 使用者
    participant Bot as Go 机器人
    participant ZSXQ as 知识星球 API
    participant WeCom as 企业微信 Webhook
    User->>Bot: 配置 Cookie / Webhook / 筛选规则
    loop 定时任务 (如每 30 分钟)
        Bot->>ZSXQ: 携带 Cookie 请求最新话题列表
        ZSXQ-->>Bot: 返回 JSON (含风向标帖子)
        Bot->>Bot: 本地过滤: 按分类/关键词/时间筛选
        Bot->>Bot: 格式化: 转 Markdown/文本卡片
        Bot->>WeCom: POST 消息体
        WeCom-->>Bot: 返回 errcode=0
    end
    WeCom->>User: 群内/私聊收到推送
```

### 关键技术细节
1. **知识星球 API 逆向要点**
   - 登录后获取 `access_token` / `cookie`（含 `ab_test`、`zsxq_access_token` 等字段）。
   - 请求端点：`https://api.zsxq.com/v2/groups/{group_id}/topics?count=20&sort_type=create_time`。
   - 响应体中 `topic.category.name == "风向标"` 为目标帖子；需处理 `talk`、`article`、`question` 等多种内容类型，提取 `text`、`images`、`create_time`。

2. **企业微信机器人消息组装**
   - 使用 `markdown` 类型，标题加粗、关键词高亮、附原文链接（`https://wx.zsxq.com/dweb2/index/topic_detail/{topic_id}`）。
   - 图片需先上传至企微媒体库获取 `media_id`，或直接发送图文消息 (`news` 类型) 规避外链图片防盗链。

3. **Go 工程化细节**
   - `config.yaml` 外置敏感信息（Cookie、Webhook URL、关键词白名单/黑名单）。
   - 优雅关闭：捕获 `SIGTERM`/`SIGINT` 刷新缓冲区、持久化游标（`last_topic_id`/`last_fetch_time`）防重复推送。
   - 交叉编译：`GOOS=linux GOARCH=amd64 go build -o fengxiang-bot-linux` / `GOOS=windows GOARCH=amd64 go build -o fengxiang-bot.exe`。

## ChatGPT 辅助开发实录（AI-as-Copilot 模式）

> 「写代码过程中，ChatGPT 帮他搞定了几个又烦又无聊的格式转换需求，这波 AI 辅助开发，真香。」—— 小五

### 典型协作场景
| 场景 | 人工指令 | ChatGPT 产出 | 人工复核点 |
|------|----------|--------------|------------|
| **JSON → Struct 定义** | 「把这段知识星球返回的 JSON 转成 Go struct，注意 `topic.category` 可能为 null」 | 完整 `type TopicResp struct {…}` 含 `json` tag 与指针字段 | 字段命名风格、嵌套层级是否完整 |
| **HTTP 客户端封装** | 「写个带重试、超时、自动附带 Cookie 的 GET 封装，返回 `[]byte`」 | `func DoRequest(url string, cookie string) ([]byte, error)` 含 `http.Client` 复用 | 超时值、重试策略、Cookie 头格式 |
| **时间解析与时区** | 「把 `2024-01-15T14:30:00.000Z` 解析成 CST 时间，并格式化为 `2024-01-15 22:30`」 | `time.Parse(time.RFC3339, s).In(loc).Format("2006-01-02 15:04")` | 时区数据库是否打包 (`tzdata`)、夏令时边界 |
| **Markdown 转义** | 「企微 Markdown 不支持 HTML，帮我把字符串里的 `<` `>` `_` `*` 转义」 | `strings.NewReplacer("_", "\\_", "*", "\\*", …).Replace(s)` | 覆盖企微文档列出的所有特殊字符 |
| **单元测试骨架** | 「给 `FilterTopics` 写个 table-driven test，覆盖关键词命中/不命中/大小写」 | `func TestFilterTopics(t *testing.T) { cases := []struct{…} }` | 用例覆盖率、边界条件（空字符串、全匹配） |

### 协作心法沉淀
- **角色定位**：ChatGPT =「接指令、交活儿的外包员工」，人工 =「架构师、验收官、拍板者」[[chatgpt-as-commander-not-oracle]]。
- **任务拆解**：将「写一个推送机器人」拆解为「定结构体、写请求、写过滤、写推送、写主循环、写配置、写部署脚本」七个独立 Prompt，单轮上下文不超 200 行代码。
- **存档点机制**：每完成一个模块跑通测试即 `git commit -m "feat: add topic filter"`，形成可回滚的检查点 [[ai-coding-session-discipline]]。
- **两试换面**：同一报错（如时间解析 panic）连续两次让 ChatGPT 改不通，立刻切换人工阅读标准库源码/文档，避免陷入「幻觉循环」 [[ai-coding-session-discipline]]。

## 部署与使用指南

### 前置条件
1. 拥有知识星球账号，已加入目标星球（需获取 `Cookie`）。
2. 拥有企业微信，建立群聊并添加「群机器人」，获取 `Webhook URL`。
3. 具备基础 Shell 操作能力（上传文件、修改权限、编辑 systemd 服务）。

### 部署步骤（摘自飞书文档）
```bash
# 1. 下载对应平台二进制
wget https://github.com/xiaowu/fengxiang-bot/releases/download/v0.1.0/fengxiang-bot-linux-amd64
chmod +x fengxiang-bot-linux-amd64

# 2. 准备配置文件 config.yaml
cat > config.yaml <<EOF
zsxq_cookie: "your_zsxq_cookie_here"
webhook_url: "https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=xxx"
group_id: 1234567890           # 知识星球群组 ID
fetch_interval_min: 30         # 拉取间隔
keywords_include: ["AI", "出海", "变现"]  # 白名单关键词
keywords_exclude: ["招聘", "广告"]       # 黑名单关键词
EOF

# 3. 后台运行 / 注册系统服务
nohup ./fengxiang-bot-linux-amd64 -c config.yaml > bot.log 2>&1 &
# 或写入 /etc/systemd/system/fengxiang-bot.service 启用开机自启
```

### 适用人群画像
- **核心用户**：赚钱航海/龙哥盟圈友，每日关注风向标，白天在企微在线。
- **延展用户**：任何「信息源在知识星球、接收端在企微」的知识工作者（如行业研报星球、付费社群星球）。
- **二开玩家**：需自定义筛选、摘要、转发飞书/钉钉/Telegram 的开发者，可直接 Fork 代码扩展。

## 现存短板与迭代路线图

| 版本 | 状态 | 核心目标 | 技术债/风险 |
|------|------|----------|-------------|
| **v0.1 (当前)** | ✅ 已发布 | 定时拉取 → 关键词过滤 → 企微 Markdown 推送 | 部署需 Shell 基础；Cookie 失效无自动刷新机制；仅支持单群推送。 |
| **v0.2** | 🚧 规划中 | 增加分类订阅（风向标/精华/问答）、多群路由、推送去重（基于 `topic_id` 持久化） | 需引入轻量级嵌入式 DB (Badger/Bolt) 或 JSON 文件锁。 |
| **v0.3** | 💡 构想 | 接入 **GPT-4o-mini** 做内容摘要/标签抽取/中英翻译，推送「一条风向标 = 标题 + 三句摘要 + 标签 + 原文链接」 | Token 成本控制（预估单条 0.002 USD）、Prompt 稳定性、摘要幻觉兜底。 |
| **v1.0** | 🌟 远景 | 封装为 **飞书机器人/钉钉机器人/Telegram Bot** 多端适配，提供 Docker 镜像一键部署，降低门槛至「复制粘贴一行命令」 | 多平台消息协议适配、配置热加载、可观测性（Prometheus metrics / 结构化日志）。 |

## 交叉引用与知识关联

- **情报源头**：[[fengxiangbiao-crowding-and-co-creation]]（风向标机制、共创奖励、入选标准） | [[fengxiangbiao-newbie-mindmap-guide]]（新手导航思维导图）
- **AI 辅助开发范式**：[[chatgpt-as-commander-not-oracle]]（命令式使用心法） | [[ai-coding-session-discipline]]（五要素报错、两试换面、存档点） | [[chatgpt-assisted-crawler-workflow]]（爬虫协作工作流对标）
- **自动化管线对标**：[[chatgpt-api-no-code-automation-pipeline]]（RPA+API 双路线对比） | [[ai-no-code-mini-app-productization]]（Codex/WorkBuddy 从 0 到产品化路径）
- **部署运维轻量化**：[[browser-extension-zero-to-one-ai-assisted]]（零基础 AI 辅助开发入门） | [[custom-software-fde-delivery]]（FDE 交付中「首版自用、演示跑通不等于可交付」的工程纪律）
- **同类工具生态**：[[multi-platform-auto-publishing-tool-shiren]]（施仁多平台自动发布工具） | [[chatgpt-super-writer-bot-archive]]（渣渣浩超级写手机器人全自动批量）

## 结语

小五的这个案例，是「懒人驱动工具进步」在 AI 时代的微缩样本：
1. **痛点真实**：高频、高价值、强时效性的信息获取场景。
2. **门槛可控**：Go 单二进制 + 企微机器人 + 逆向 API，无需申请审核、无需服务器备案。
3. **AI 红利显性**：ChatGPT 承担 70% 样板代码，人工聚焦 30% 业务决策与异常兜底，两天交付可用版本。
4. **生态可延展**：代码开源、配置外置、接口标准化，为后续接入 LLM 摘要、多端分发、可视化配置留足接口。

> **工具地址（飞书文档含完整部署教程与二进制下载）**：
> https://mwbd1qmlmx.feishu.cn/docx/BNZsd608eoQZffxlFzccXVVmnbb

> **评论区金句**：「有需求就会迭代」—— 小五 | 「突然觉得程序员真香」—— 匿名圈友

## 来源

- [20230627_083_derep](../sources/20230627_083_derep.md)
