---
title: 微信公众号矩阵 RPA+AI 全链路 SOP：从素材批产到草稿积攒定时发布
description: 梳理微信公众号矩阵从素材准备（Midjourney/SD批量出图、ChatGPT批量写稿/洗稿）、RPA自动排版入库（UIBOT+SessionBox多号隔离、VPS并行）、草稿积攒策略到人工定时发布的全链路
  SOP，含登录态维护、扫码频次、代码迁移与调试避坑实录
category: agent-engineering
tags:
- 微信公众号
- 公众号矩阵
- RPA自动化
- UIBOT
- SessionBox
- VPS并行
- Midjourney
- Stable Diffusion
- ChatGPT
- 批量写稿
- 洗稿
- 草稿积攒
- 流量主
- 登录态维护
- 扫码频次
- 代码迁移
- 调试避坑
date: 2023-07-20
updated: '2026-11-17'
---

## 项目背景与核心判断

作者良辰美在 2023 年 7 月观察到龙哥盟社群内「👸号流量主矩阵项目」被置顶加精后讨论度爆发，判断该赛道核心在于 **批量化、矩阵化、全自动化**。虽未参与官方航海计划，但通过星球内干货自行跑通 RPA 全流程，后对接圈友合作约一个月，主跑美女图文号。最终因素材断供、流量主提现受阻、大环境收紧而停止，决定提前公开打法。

> **核心洞见**：👸号自动化本身不难，难的是对爆款的判断和把握。光靠流量主收益低、需日更且属搬砖模式；想做成管道收益，需结合小程序与社群做留存与多次触达。参考 [[程序员田同学被动收入案例|tietu-traffic-master-monetization]] 从流量主到小程序矩阵、社群留存的进化路径。

---

## RPA 自动化落地全流程

### 工具选型：UIBOT + SessionBox + VPS

| 组件 | 作用 | 关键参数与避坑 |
|------|------|----------------|
| **UIBOT** | 核心 RPA 工具，代码跨电脑直接迁移，免费版可用 | 识别率与易用性不如影刀，需自行调试鼠标定位、元素识别 |
| **SessionBox** | 浏览器插件实现多号隔离登录 | 单机建议 ≤5 号，极限约 10 号；超过易触发风控 |
| **VPS** | 释放本地鼠标键盘，支持多脚本并行 | 单 VPS 单脚本利用率低；建议一机多脚本或引入 GPTPLUS 插件分流写稿任务 |

> **跨工具对照**：同类「影刀 RPA + 指纹浏览器 + GPT」方案见 [[百度墨斗鱼 RPA 自动化案例|baidu-moudouyu-rpa-automation-case]]、[[RPA+ChatGPT 训练营案例|rpa-chatgpt-content-automation-training-camp-case]]；网页端 RPA 选型与排障详见 [[Web RPA工具选型与排障|web-rpa-tool-selection-and-troubleshooting]]。

### 登录态维护与扫码频次

- **登录态存活**：约 **3 天** 需重新扫码
- **扫码频次**：一周内需扫 **2–3 次**
- **扫码豁免**：可在「安全中心」关闭「发布需管理员扫码确认」开关，减少人工干预

### 单机多号调度策略

1. **模式 A**：单号持续攒草稿，24 小时不停生成
2. **模式 B**：一台机器定时轮询 5–6 个号，依次生成草稿并直接发布
3. **作者实操**：采用 **单号批量攒草稿**——素材充足时可积攒 **200–300 篇** 备用，再由人工在手机端每日定时发布 1 篇

> **人审关口**：发布动作保留人工执行，规避「机器代发」风控；草稿生成全自动化。同类「人工加智能三环流水线」见 [[微信公众号爆文人机分工|chatgpt-wechat-emotional-viral-writing-six-steps#三环流水线]]。

### 代码迁移与调试避坑实录

- **代码迁移**：UIBOT 脚本可直接跨电脑复用，但 **大概率需本地微调**（分辨率、浏览器版本、元素选择器差异）
- **调试门槛**：不懂 RPA 者难以启动；会用者亦需 **半天左右** 调通
- **配套资源**：作者提供 **脚本截图合集**（百度网盘 `tfay`）与 **远程教学视频**（百度网盘 `5rju`），但不保证开箱即用
- **核心原理**：固定鼠标坐标 → 定时触发点击/输入 → 循环读取表格素材 → 填入标题、正文（一图一段）、原创声明、话题标签 → 保存草稿/发布

> **同类迁移避坑**：[[AI编程会话纪律|ai-coding-session-discipline]] 中「存档点」「只读排查」「五环节定位」可迁移至 RPA 调试；[[长周期事务案件移交|ai-long-running-case-file-handoff]] 的「材料分层」「增量更新」适用于脚本版本管理。

---

## 素材批量生产体系

### 图片素材：Midjourney / Stable Diffusion 双轨

| 路线 | 适用场景 | 成本与效率 | 关键配置 |
|------|----------|------------|----------|
| **Midjourney** | 快速出图、风格多样、无需本地算力 | 按月订阅；官网/代充均可 | Prompt 模板化、参数固定、批量提交 |
| **Stable Diffusion** | 本地化、可控性强、长期更省 | 需独显（推荐 24G+ 显存）；作者借用 64G 内存+6T 显存工作站，**约 1 秒/张** | 美女/垂类 LoRA 模型、ControlNet 姿态控制、RPA 定时触发生成 |

> **教程引用**：作者特别致谢 [[吴东子 Stable Diffusion 胎教级教程|stable-diffusion-advanced-practical-guide]]（耗时 80 小时整理）。
> **进阶玩法**：RPA 接管 SD WebUI，实现关键词自动轮换、参数微调、24 小时无人出图。参考 [[Stable Diffusion Colab 批量出图|stable-diffusion-colab-batch]] 零门槛云端方案。

### 文案素材：ChatGPT 批量写稿 + 洗稿管线

#### 直出模式（低门槛）
- 给定 Prompt 模板，仅替换关键词循环调用
- 适用：美女图文号等对文案要求不高的赛道

#### 精细模式（高上限）
- 搭建 **GPT-4 写作流程**：选题 → 大纲 → 分段扩写 → 润色 → 合规检查
- 用 RPA 将人工步骤固化为自动化节点
- 参考 [[ChatGPT 六步写作流程|chatgpt-six-step-writing-workflow]]、[[微信公众号情感向六步法|chatgpt-wechat-emotional-viral-writing-six-steps#六步法]]、[[超级 SEO 助手全自动流水线|chatgpt-batch-writing-automation-thresholds]]

#### 洗稿/采集管线（三大来源）
1. **关键词下 10W+ 爆款**：跨多个 👸号采集
2. **关键词下最新文章**：全平台抓取
3. **锁定博主历史全文**：现成工具或自建爬虫

> **实操现状**：前两类已跑通 RPA 自动化；第三类预留接口。采集→清洗→改写→入库形成闭环。同类「ChatGPT 辅助爬虫工作流」见 [[ChatGPT辅助爬虫工作流|chatgpt-assisted-crawler-workflow]]。

### 写稿辅助工具：GPTPLUS 插件
- 解决 VPS 单脚本利用率低、浏览器易卡死问题
- 直达地址：`https://fnkip.xet.tech/s/1ygto4`（含详细手册）
- 实现：本地电脑自由操作，VPS 并行跑多脚本，写稿任务分流至插件侧

---

## 草稿积攒与发布策略

| 维度 | 策略细节 | 目的 |
|------|----------|------|
| **积攒量级** | 单号 200–300 篇草稿池 | 应对素材波动、保证日更不断供 |
| **发布频次** | 人工手机端每日定时发 1 篇 | 规避「机器代发」风控、保留人审关口 |
| **排版标准** | 一图一段、统一原创声明、固定话题标签 | 标准化降低审核风险、提升入池率 |
| **迭代节奏** | 代码定型后冻结，仅优化素材与 Prompt | 避免频繁改动引入新 Bug、稳定产出 |

> **对照参考**：[[贴图号流量主变现|tietu-traffic-master-monetization]] 中「题图话真」四要素、「冷启动积攒 21 篇周备稿」、「发前八条自查」；[[微信公众号航海复盘|wechat-official-account-voyage-playbook]] 中「冷启动期每日更新纪律」「入池触发机制」。

---

## 变现模型与进化路径

### 现状局限
- **单一流量主**：单价约 80–100 元/万阅（文中+底部广告），仅底部约 50–70 元/万阅
- **日更压力大**：属搬砖模式，无复利
- **提现风险**：大环境收紧导致流量主提现受阻

### 进化方向：管道化收益闭环
1. **小程序矩阵**：接入流量主+自有商品/服务，实现被动收入
2. **社群留存**：私域沉淀 → 多次触达 → 高客单转化
3. **知识付费/虚拟资料**：将「选品/排版/运营 SOP」产品化

> **标杆案例**：[[程序员田同学被动收入案例|tietu-traffic-master-monetization]]——12 个小程序 + 15 个 👸号，月被动 5 万+；[[贴图号工作台业务链路|ai-workbench-business-pipeline]]——先手工跑通再封装 Skill，AI 分工比例量化。

---

## 关键风控边界与合规红线

| 风控点 | 触发条件 | 应对策略 |
|--------|----------|----------|
| **机器代发判定** | 高频、固定间隔、无人工痕迹 | 保留人工扫码发布、随机化发布间隔 |
| **多号关联** | 同 IP/指纹/设备登录多号 | SessionBox 隔离 + 代理 IP + 控制单机 ≤5 号 |
| **内容重复/低质** | 批量相似文案、纯搬运 | 洗稿管线 + 人工抽检 + 原创声明 |
| **登录态异常** | 频繁扫码、异地登录 | 固定设备/固定 IP、扫码间隔 ≥3 天 |

> **平台意图解读**：[[贴图号平台流量窗口与真人规则|tietu-platform-traffic-window-and-real-person-rules]] 详细拆解微信对「真人创作」的奖励与「机器代发」的打击逻辑。

---

## 可复用 SOP 检查清单（最小可行版）

### 基建层
- [ ] 准备 1 台高配工作站（或 Colab/云 GPU）跑 SD；或开通 MJ 订阅
- [ ] 搭建 UIBOT 环境，导入基础脚本模板
- [ ] 安装 SessionBox，配置 3–5 个浏览器会话
- [ ] 申请 1–2 台 VPS（Windows、2C4G 起），部署脚本并行
- [ ] 开通 GPTPLUS/ChatGPT API，配置写稿 Prompt 库

### 素材层
- [ ] 建立 **图片 Prompt 库**：按风格/体位/服饰分类，固定参数
- [ ] 建立 **文案 Prompt 库**：直出版 + 精细版 + 洗稿版三套
- [ ] 跑通 **采集→清洗→入库** 三条洗稿来源管线
- [ ] 素材表格标准化：`标题 | 图片路径 | 正文段落1 | 正文段落2 | ... | 话题标签`

### 生产层
- [ ] 单号跑通：读表 → 填编辑器 → 保存草稿 → 循环
- [ ] 多号调度：定时任务轮询或单号全天候攒稿
- [ ] 登录态监控：日志记录扫码时间，提前预警

### 发布层
- [ ] 手机端建立「定时发布」日历提醒
- [ ] 发布前三检：排版完整性、原创声明、合规自查
- [ ] 数据复盘：阅读/在看/转发/入池率 → 反哺选题与素材

### 进化层
- [ ] 接入小程序矩阵（流量主/商品/工具）
- [ ] 搭建私域社群（🛰️/企微），设计留存与转化路径
- [ ] 将 SOP 文档化、视频化，对外培训/分佣变现

---

## 交叉引用速查表

| 知识域 | 核心页面 | 关联点 |
|--------|----------|--------|
| **RPA+AI 内容工厂** | [[AI内容工厂 RPA AI 实战|ai-content-factory-rpa-ai-playbook]]、[[内容工厂 RPA AI|content-factory-rpa-ai-playbook]] | 矩阵化降本增效、工具筛选验证、量化指标 |
| **多账号隔离基建** | [[指纹浏览器多账号隔离|fingerprint-browser-multi-account-isolation]]、[[公号流量主 RPA 自动化|wechat-account-farm-isolation]] | SessionBox/AdsPower/比特浏览器对比、UIBOT+SessionBox 实操 |
| **AI 批量出图** | [[Midjourney 操作手册|midjourney-operation-manual]]、[[Stable Diffusion 进阶实战|stable-diffusion-advanced-practical-guide]]、[[SD Colab 批量|stable-diffusion-colab-batch]] | Prompt 工程、LoRA 训练、ControlNet、云端零门槛 |
| **AI 批量写稿** | [[ChatGPT 六步写作|chatgpt-six-step-writing-workflow]]、[[公众号情感向六步法|chatgpt-wechat-emotional-viral-writing-six-steps]]、[[超级 SEO 助手|chatgpt-batch-writing-automation-thresholds]] | 结构化流水线、双角色提示词、CMS 自动发布 |
| **洗稿/采集管线** | [[ChatGPT 辅助爬虫|chatgpt-assisted-crawler-workflow]]、[[抖音微信号提取自动加好友|douyin-wechat-id-extraction-auto-add-playbook]] | RPA 采集、AI 清洗、去重入库 |
| **流量主变现进化** | [[贴图号流量主变现|tietu-traffic-master-monetization]]、[[程序员田同学被动收入|tietu-traffic-master-monetization]]、[[AI工作台业务链路|ai-workbench-business-pipeline]] | 单价测算、矩阵放大、小程序/社群管道化 |
| **风控与合规** | [[贴图号平台流量窗口|tietu-platform-traffic-window-and-real-person-rules]]、[[公众号内容合规|wechat-content-compliance-and-niche-selection]] | 真人创作奖励、机器代发打击、AI 内容占比红线 |
| **调试与迁移纪律** | [[AI编程会话纪律|ai-coding-session-discipline]]、[[长周期事务移交|ai-long-running-case-file-handoff]] | 存档点、只读排查、材料分层、增量更新 |

---

## 结语：从「跑通脚本」到「跑通生意」

> **作者复盘**：「我前期大部分时间都耗在脚本开发上了，看着很努力，但真正变现的部分不多。」

**核心启示**：
1. **工具是样品，定制才是生意**——脚本跑通只是 0→1，SOP 沉淀与爆款判断力才是 1→10 的护城河
2. **先手工跑通，再封装自动化**——[[AI工作台封装标准|ai-workbench-encapsulation-standard]]「拎包入住」三步：资料先备、链路先接、模型封底
3. **单一流量主非终点**——需向「小程序矩阵+私域社群+知识付费」三位一体进化，构建管道收益
4. **风控红线不可试探**——登录态、扫码、多号隔离、内容原创度，每项都是生死线

> **同频案例**：[[祥叔 YouTube 名人名言 AI 教程|youtube-celebrity-quote-ai-tutorial-feishu-archive]] 同为「文本转语音+图片生成视频+批量 RPA」逻辑，**技术上不难，难在选对赛道与沉淀能赚钱的 SOP**。

---

## 附件资源索引（需自行验证有效性）

| 资源 | 链接 | 提取码 | 说明 |
|------|------|--------|------|
| UIBOT 脚本截图合集 | `https://pan.baidu.com/s/1VGyuAgEC5wKogMNqjItLMg` | `tfay` | 多版本截图，大概率需本地调试 |
| 远程教学视频 | `https://pan.baidu.com/s/1gYuEPbdOaC-XOXn8pXJceQ` | `5rju` | 付费圈友内部讲解录屏，逻辑参考用 |
| 当前在用代码合集 | `https://pan.baidu.com/s/1kLMy1vARTclWJKgQ0YKuBg` | `p8ks` | 作者自用版，需自行研究 |
| GPTPLUS 插件手册 | `https://fnkip.xet.tech/s/1ygto4` | — | 解决 VPS 并行写稿、浏览器卡死 |
| 吴东子 SD 胎教级教程 | 星球内置链接 | — | 80 小时整理，SD 入门首选 |

> **提醒**：外部链接时效性不可控，建议优先在知识库内对应页面查找最新可用方案。

## 来源

- [20230718_113_derep](../sources/20230718_113_derep.md)
