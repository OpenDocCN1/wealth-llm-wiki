---
title: ChatGPT 辅助爬虫实战工作流：从零基础 Selenium 到数据服务商 Ajax 接口分析
description: 整合亮仔零基础 Selenium 爬虫案例与灰豚/考古加类数据服务商 Ajax 接口分析方法论，覆盖非程序员 AI 结对编程全流程、异步加载机制识别、JSON
  接口定位、请求构造与反爬规避的实战路径
category: agent-engineering
tags:
- ChatGPT
- Python爬虫
- Selenium
- Ajax接口分析
- 灰豚
- 考古加
- 数据服务商
- 非程序员
- 零基础入门
- 影刀RPA
- 增量修复
- 反爬规避
- agent-engineering
date: 2023-09-21
updated: '2026-11-25'
---

## 核心观察：两类典型场景的 AI 辅助爬虫实战路径

本页面沉淀两条互补的 AI 辅助爬虫实战路径：

1. **亮仔案例**（2023-09-21）：非程序员用 ChatGPT + Selenium 爬取搜狗微信/知乎搜索结果，解决「动态渲染+翻页+反爬」工程化问题
2. **灰豚/考古加类数据服务商**（2023-09-26）：针对**异步加载/Ajax 接口**站点的接口定位、请求构造、JSON 解析与反爬规避方法论

两者共同验证：**「先搞清业务逻辑与加载机制，再让 AI 写代码，人把关验收」**是非程序员用 AI 写爬虫的通用可复用范式。

---

## 场景一：亮仔案例 —— ChatGPT + Selenium 全流程结对（原有内容）

> 详见原页面完整记录：从需求拆解、初版生成、异常定位到增量修复的完整闭环，含飞书教程与影刀 RPA 替代方案。

### 关键方法论回顾

| 环节 | 核心心法 | 可迁移要点 |
|------|----------|------------|
| 需求结构化 | 给出「目标 URL、检索词、翻页深度、输出字段、文件命名规则」 | 形成需求表达清单，降低沟通歧义 |
| 增量修复 > 重写 | **贴全量脚本+完整报错+现象**，要求「局部修补」而非「重写」 | 变更可控、历史逻辑保留、调试成本线性 |
| 安全策略封装 | 随机等待、Chrome Profile 复用、单日上限、验证码人工兜底 → 封装 `safe_get()` | 复用函数隔离反爬对抗逻辑 |
| RPA 兜底 | 影刀 RPA 零代码拖拽 + ChatGPT 仅作选择器修复助手 | 彻底不碰代码人员的兜底方案 |

### 交叉引用
- [[chatgpt-python-crawler-beginner-archive]]——龙哥、青澈君双样本互证的入门闭环
- [[ai-coding-session-discipline]]——五要素报错模板、两试换面、留存档点
- [[chatgpt-as-commander-not-oracle]]——命令式使用、人审关口
- [[android-rpa-social-media-automation-playbook]]、[[web-rpa-tool-selection-and-troubleshooting]]——RPA 替代代码脚本

---

## 场景二：灰豚/考古加类数据服务商 —— Ajax 接口分析与 GPT 辅助爬取方法论

> 来源：[20230926_17_derep](../sources/20230926_17_derep.md) —— 作者实战复盘：为何绕过源平台直接爬数据服务商、异步加载机制识别、接口定位与请求构造全路径。

### 为什么选数据服务商而非源平台？

| 维度 | 源平台（如淘宝/抖音） | 数据服务商（灰豚/考古加/蝉妈妈/飞瓜等） |
|------|----------------------|------------------------------------------|
| 反爬强度 | 地狱级：风控模型成熟、指纹识别、行为分析、频控极严 | 相对宽松：核心能力在「造锁」而非「开锁」，反爬投入有限 |
| 数据完整度 | 需自行聚合多接口、处理加密签名 | 已聚合清洗好，直接提供结构化 JSON/导出 |
| 维护成本 | 极高：接口频繁变更、加密算法更新 | 低：接口相对稳定、文档化程度高 |
| 合规风险 | 高：直接对抗平台 ToS | 可控：开会员、按规则调用、属正常商业行为 |

> **核心判断**：「能开锁的人不一定擅长造锁」。数据服务商的核心竞争力在数据清洗聚合，反爬往往是被动投入，**边际成本远低于源平台**。

### 异步加载机制识别：为何常规爬虫抓不到数据？

```
传统同步渲染：HTML 响应体包含完整数据 → 直接解析 DOM 即可
灰豚/考古加类站点：
  1. 首屏返回「页面框架 + JS 入口」
  2. 前端 JS 执行 → 发起 Ajax/Fetch 请求到后端 API
  3. API 返回 JSON → 前端渲染填充
  4. 翻页/筛选/排序均触发新的 Ajax 请求
```

**直接在 `response.text` 找数据 = 找不到** —— 必须去 **Network 面板** 找真正返回数据的 **XHR/Fetch 请求**。

### 实战四步法：从打开 F12 到跑通脚本

#### 步骤 1：定位数据接口（Network 面板筛选流）

```
打开目标页 → F12 → Network → XHR/Fetch → 触发翻页/筛选/搜索
筛选条件：
  ✅ 方法：POST/GET 均可
  ✅ 响应：Content-Type: application/json
  ✅ 体积：通常 > 1KB（纯配置接口通常很小）
  ✅ 字段：preview 中能看到目标字段（如 blogger_id、followers、avg_read 等）
```

> **GPT 辅助点**：把可疑接口的 **Request URL、Headers、Payload、Response 全部复制给 GPT**，让它：
> - 判断哪个是主数据接口
> - 解析参数含义（哪些是固定、哪些是动态签名/token）
> - 生成对应的 Python `requests` 代码骨架

#### 步骤 2：参数逆向与签名还原

| 参数类型 | 识别特征 | 处理策略 |
|----------|----------|----------|
| 固定参数 | 翻页/筛选不变 | 硬编码或配置化 |
| 业务参数 | `page=2&size=20&keyword=美妆` | 直接映射业务逻辑 |
| 动态签名 | `sign=xxx&timestamp=xxx&nonce=xxx` | **重点攻克**：搜 JS 关键字 `sign`/`md5`/`hmac`/`crypto`，定位加密函数 |
| Cookie/Token | `Authorization: Bearer xxx` / `Cookie: session=xxx` | 登录后复制完整 Cookie，或提取 `localStorage`/`sessionStorage` 的 token |

> **GPT 辅助点**：把**混淆后的 JS 片段**贴给 GPT，让它：
> - 还原加密逻辑（常见：MD5/SHA256/HMAC + 固定盐 + 参数排序拼接）
> - 生成 Python 对应的 `sign` 计算函数
> - **注意**：高度混淆/加密（如 webpack chunk、wasm）时，GPT 可能无法还原，需改用 **Selenium/Playwright 直接执行 JS** 取签名

#### 步骤 3：请求构造与反爬规避

```python
# 核心模板（GPT 生成后人工微调）
import requests, time, random, json
from urllib.parse import urlencode

SESSION = requests.Session()
SESSION.headers.update({
    "User-Agent": "Mozilla/5.0 ... Chrome/120 ...",
    "Referer": "https://www.huitun.com/",  # 必带，防热链保护
    "Origin": "https://www.huitun.com",
    "Content-Type": "application/json",   # 或 application/x-www-form-urlencoded
    # "Authorization": f"Bearer {TOKEN}",  # 若需 token
})
# Cookie 直接粘贴完整字符串
SESSION.headers["Cookie"] = "你的完整 Cookie 字符串"

def safe_post(url, payload, max_retry=3):
    for i in range(max_retry):
        try:
            # 动态签名：若有 sign 算法，在此计算注入 payload
            # payload["sign"] = calc_sign(payload, SECRET_KEY)
            r = SESSION.post(url, json=payload, timeout=15)
            if r.status_code == 200:
                data = r.json()
                if data.get("code") == 0:  # 业务码判断
                    return data["data"]
            # 403/429/业务码非0 → 触发重试
        except Exception as e:
            pass
        time.sleep(random.uniform(2, 5) * (i + 1))  # 指数退避 + 抖动
    raise RuntimeError(f"请求失败：{url}")

# 翻页循环
all_items = []
for page in range(1, MAX_PAGE + 1):
    payload = {"page": page, "size": 20, "keyword": "美妆"}
    data = safe_post(API_URL, payload)
    items = data.get("list", [])
    if not items:
        break
    all_items.extend(items)
    print(f"第 {page} 页：{len(items)} 条，累计 {len(all_items)}")
    time.sleep(random.uniform(1.5, 3.5))

# 导出
import pandas as pd
pd.DataFrame(all_items).to_excel("huitun_美妆博主.xlsx", index=False)
```

**反爬规避清单**（按优先级）：
1. **完整 Cookie + Referer + Origin** —— 90% 站点仅验证这三项
2. **随机延迟 + 指数退避** —— 模拟人类节奏，避免频控
3. **复用 Session** —— 保持连接池、Cookie 自动更新
4. **动态签名还原** —— 若有 `sign` 必须破解，否则请求直接 403
5. **IP 池/代理** —— 单日 > 5000 请求或高频并发时才需上
6. **浏览器指纹对齐** —— `sec-ch-ua`、`sec-fetch-*` 等头部补全（Playwright 自动处理）

#### 步骤 4：JSON 结构解析与字段映射

```
典型响应结构：
{
  "code": 0,
  "msg": "success",
  "data": {
    "total": 12345,
    "page": 1,
    "size": 20,
    "list": [
      {
        "blogger_id": "123456789",
        "nickname": "美妆达人小A",
        "platform": "douyin",
        "followers": 125000,
        "avg_read": 45000,
        "avg_like": 3200,
        "category": ["美妆", "护肤"],
        "contact": {"wechat": "xxx", "email": "xxx@xxx.com"}
      }
    ]
  }
}
```

**GPT 辅助点**：把完整 JSON 贴给 GPT，让它：
- 生成 `Pydantic`/`dataclass` 模型
- 写出 `list` → `DataFrame` 的字段映射表（含类型转换、空值处理）
- 输出 `to_excel`/`to_csv`/`to_sql` 入库代码

### 博主 ID 批量获取的实战技巧

> 文章提到：「ID 是唯一的，常规做法是先拿到目标链接列表，再根据链接批量提取 ID。」

**两条路径**：
1. **搜索/筛选接口直接返回 `blogger_id`** —— 最省事，直接入库
2. **只有详情页链接**（如 `https://www.huitun.com/blogger/123456789`） —— 正则/URL 解析批量提取：
   ```python
   import re
   ids = [re.search(r"/blogger/(\d+)", url).group(1) for url in url_list if "/blogger/" in url]
   ```

**对标账号优先**：手头有对标博主主页链接 → 直接提取 ID → 反查服务商内部 ID → 锚定精准样本，**避免全量爬取触发风控**。

### 频控与服务器损耗：爬得慢才能爬得久

| 策略 | 参数建议 | 适用场景 |
|------|----------|----------|
| 单请求延迟 | `random.uniform(1.5, 3.5)` 秒 | 基础礼貌 |
| 页间延迟 | `random.uniform(3, 8)` 秒 | 翻页场景 |
| 单日上限 | 2000-5000 条（视会员等级） | 避免触发日级风控 |
| 错误熔断 | 连续 5 次 403/429 → 停 30 分钟 | 自动保护 |
| 会员等级利用 | 高等级会员通常频控更宽 | 充分利用已付费权益 |

> **原则**：**「各取所需，别一口气爬太猛」** —— 服务器也有成本，可持续爬取靠克制。

---

## 统一对比：两类场景的技术选型决策树

```
目标站点加载方式判断
    │
    ├─ 静态 HTML / 服务端渲染（直接可见数据）
    │   └─ requests + BeautifulSoup/lxml → 最轻量、最快
    │
    ├─ 动态渲染 / 单页应用（数据在 JS 变量/内联脚本）
    │   ├─ 简单场景：Selenium/Playwright 直接执行 JS 取变量
    │   └─ 复杂场景：Network 找接口 → 转接口爬取（见下）
    │
    └─ 异步加载 / Ajax / Fetch（灰豚/考古加/蝉妈妈/飞瓜/新榜等）
        │
        ├─ 接口无签名/简单签名（MD5/时间戳）
        │   └─ requests + 手工/ GPT 还原签名 → 高效、稳定
        │
        ├─ 接口高度加密/混淆（WASM/VM/多层混淆）
        │   ├─ 方案 A：Playwright/Selenium 登录后 → 直接调用前端 JS 函数取签名/数据
        │   └─ 方案 B：影刀 RPA / Automa 录制浏览器操作 → 零代码兜底
        │
        └─ 需登录/会员 Cookie
            └─ 复用浏览器 Profile / 手工粘贴 Cookie → 维持登录态
```

### 何时选「接口直爬」vs「浏览器自动化」？

| 维度 | 接口直爬 | 浏览器自动化 |
|------|----------|--------------|
| 速度 | 极快（无渲染开销） | 慢（需启动浏览器、渲染、等待） |
| 稳定性 | 依赖签名还原成功率 | 高（模拟真人操作，天然通过指纹检测） |
| 维护成本 | 低（接口变动少） | 中（DOM 选择器易失效） |
| 反爬对抗 | 需自行处理签名、频控、IP | 天然规避大部分指纹/行为检测 |
| 适用人群 | 懂基本 HTTP/JS 逆向 | 完全不懂代码/不想碰逆向 |
| GPT 辅助度 | 高（代码生成、签名还原、JSON 解析） | 中（选择器修复、异常排查） |

> **经验法则**：**优先尝试接口直爬（1-2 小时能跑通即采用）；卡在签名/加密超过半天 → 直接切 Playwright/Selenium/RPA**。这与亮仔案例中「增量修复 > 重写」同构：**在可控成本内拿到结果优于追求技术洁癖**。

---

## GPT 在全链路中的分工矩阵（更新版）

| 阶段 | 场景一：Selenium 爬搜索列表 | 场景二：Ajax 接口直爬数据服务商 | 人工必须把关的点 |
|------|----------------------------|--------------------------------|------------------|
| 需求澄清 | 给「目标站、关键词、翻页、字段、输出格式」 | 给「目标站、筛选条件、字段、频控策略、Cookie 来源」 | 业务边界定义、合规底线 |
| 代码生成 | 生成 `webdriver` 初始化、显式等待、XPath、翻页循环、DataFrame 写入 | 生成 `requests.Session`、Headers 构造、签名函数、翻页循环、异常重试、导出 | 核心逻辑是否符合预期 |
| 选择器/参数 | 给 XPath/CSS 选择器 | 给 Request URL、Headers、Payload 结构、签名算法还原 | **选择器稳健性**、**签名正确性** |
| 异常处理 | `StaleElementReference`、`TimeoutException` 修复 | `403/429` 熔断、签名失效、Cookie 过期、JSON 结构变更 | 熔断阈值、重试策略、人工兜底入口 |
| 增量修复 | **贴全量脚本+报错+现象 → 要求局部修补** | **贴全量脚本+报错+响应样本 → 要求局部修补** | 变更范围 < 15%、核心流程不动 |
| 安全封装 | `safe_get()`、`random_sleep()`、Profile 复用 | `safe_post()`、指数退避、签名注入、Cookie 刷新 | 频控参数、熔断逻辑、日志记录 |
| 兜底方案 | 影刀 RPA 录制流程 + GPT 修选择器 | Playwright 执行 JS 取签名 / RPA 录制 | 成本收益比、团队技能匹配 |

---

## 可复用检查清单（合并版）

### 通用前置
- [ ] 明确目标：抓什么、存成什么、跑多久、预算多少
- [ ] 确认合规：会员 ToS 允许、频控在许可范围、不破解核心加密
- [ ] 准备 Cookie/Token：登录后导出完整 Cookie 字符串，验证有效期

### 场景一：Selenium/Playwright 路径
- [ ] 目标站是否需登录？可否复用本地 Chrome Profile（`user-data-dir`）？
- [ ] 列表页分页/无限滚动？翻页按钮选择器是否稳定？
- [ ] 详情字段容器 class 是否固定？需不需备选选择器？
- [ ] 安全策略（随机等待/Profile 复用/人工兜底）是否封装成独立函数？
- [ ] 异常处理覆盖 `StaleElementReference`/`TimeoutException`/`NoSuchElementException`？
- [ ] 产出「脚本+运行日志+异常复盘记录」三件套？

### 场景二：Ajax 接口直爬路径
- [ ] F12 Network 找到真实数据接口？确认 `Response` 含目标字段？
- [ ] 参数分类：固定/业务/动态签名/Cookie → 全部落笔成表？
- [ ] 签名算法是否还原？高度混淆时是否有 Playwright 执行 JS 兜底？
- [ ] Headers 完整性：`Referer`/`Origin`/`Cookie`/`sec-ch-ua`/`Content-Type` 全齐？
- [ ] 频控策略：单请求延迟、页间延迟、单日上限、错误熔断、IP 池触发条件？
- [ ] JSON 解析：Pydantic 模型、字段映射表、空值/类型异常处理？
- [ ] 导出格式：Excel/CSV/数据库，含去重、增量更新逻辑？

### 团队协作
- [ ] **纯零基础成员**是否准备影刀 RPA/Automa 零代码版本？
- [ ] 代码版本管理：Git 提交每次增量修复，便于回滚与复盘
- [ ] 文档沉淀：接口参数表、签名算法、频控参数、异常案例库 → 团队知识库

---

## 飞书教程入口

| 案例 | 链接 | 说明 |
|------|------|------|
| 亮仔 Python + Selenium 完整版 | [`bc8fd5oefm.feishu.cn/docx/F8VxdpYUxovdgkxVeTpcPZLXn4P`](https://bc8fd5oefm.feishu.cn/docx/F8VxdpYUxovdgkxVeTpcPZLXn4P) | 含需求拆解、初版、异常修复、RPA 替代方案 |
| 灰豚/考古加 Ajax 接口分析演示 | [`bc8fd5oefm.feishu.cn/docx/SrOXdYezPogfRnx4wnAcb3w8nVR`](https://bc8fd5oefm.feishu.cn/docx/SrOXdYezPogfRnx4wnAcb3w8nVR) | 含 F12 定位接口、参数逆向、签名还原、完整代码演示 |

---

## 作者联系方式

- 🛰️：`ylw282426`（亮仔）
- 如有具体数据抓取需求（搜索列表类 / 数据服务商 Ajax 类），欢迎评论区留言，作者考虑后续做成专题

---

## 关联知识页面（交叉引用索引）

| 主题 | 页面 | 关联点 |
|------|------|--------|
| AI 结对编程纪律 | [[ai-coding-session-discipline]] | 五要素报错、两试换面、留存档点、增量修复 |
| 命令式使用 ChatGPT | [[chatgpt-as-commander-not-oracle]] | 人定规则、模型填代码、人审关口 |
| 零基础爬虫入门互证 | [[chatgpt-python-crawler-beginner-archive]] | 龙哥、青澈君、亮仔三样本互证 |
| 抖音 AI 博主微信号采集 | [[douyin-ai-blogger-wechat-scraping-feishu-archive]] | 同类「模拟真人 + AI 生成代码」规避风控 |
| 小红书反爬下油猴采集器 | [[xiaohongshu-keyword-tool-viral-topic-selection]] | 梨云 ChatGPT 手搓采集器、列表滚动去重 |
| RPA 替代代码脚本 | [[android-rpa-social-media-automation-playbook]]、[[web-rpa-tool-selection-and-troubleshooting]] | 影刀/Automa 可视化工具降低门槛 |
| 风向标信号处理 | [[fengxiangbiao-crowding-and-co-creation]] | 本爬虫可作「日级热文聚合」轻量化风向标数据源 |
| 提示词工程进阶 | [[prompt-engineering-learning-path-playbook]] | few-shot 学习、历史样本归档、双模型协作 |
| 内容工厂自动化 | [[content-factory-rpa-ai-playbook]] | AI 内容工厂两大落地样本、评论分析 SOP |
| 程序化长文本生产线 | [[ai-programmatic-writing-pipeline]] | 大纲分级→代码遍历→API 编排→分片落盘→合并交付 |

---

## 更新日志

| 版本 | 日期 | 变更摘要 |
|------|------|----------|
| 1.0 | 2023-09-21 | 发布亮仔 Selenium + ChatGPT 爬虫完整案例 |
| 2.0 | 2023-09-26 | **新增**灰豚/考古加类数据服务商 Ajax 接口分析方法论，合并为双场景统一页面 |
| 2.1 | 2026-11-22 | 补全技术选型决策树、GPT 分工矩阵、可复用检查清单合并版，强化交叉引用 |

---

*本页面持续迭代中，欢迎实战者贡献新站点接口特征、签名算法还原案例、RPA 兜底实录，共同完善「非程序员用 AI 写爬虫」的方法论资产库。*

## 来源

- [20231107_10_derep](../sources/20231107_10_derep.md)
