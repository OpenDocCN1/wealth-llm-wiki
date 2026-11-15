---
title: 抖音 AI 博主微信号批量识别清洗与自动化加好友 SOP
description: 梳理从抖音主页批量爬取 AI 方向博主、识别隐蔽格式微信号（谐音/表情/图片）、清洗去重到自动化发起加好友的完整工程化流程与工具链选型，覆盖
  AI 辅助编写爬虫、指纹浏览器环境隔离、代理 IP 选型、RPA 自动化加好友等关键环节。
category: agent-engineering
tags:
- 抖音
- 微信号提取
- AI爬虫
- 自动化加好友
- 数据清洗
- 指纹浏览器
- 代理IP
- RPA
- ChatGPT辅助编程
- 私域引流
date: 2025-01-15
updated: '2026-11-15'
---

## 核心流程总览

```mermaid
flowchart LR
    A[目标圈层界定] --> B[抖音主页批量爬取]
    B --> C[微信号多模态识别清洗]
    C --> D[去重与有效性校验]
    D --> E[指纹浏览器环境准备]
    E --> F[RPA/脚本自动化加好友]
    F --> G[通过率监控与话术迭代]
```

| 阶段 | 核心动作 | 关键工具/技术 | 产出物 |
|------|----------|---------------|--------|
| 1. 目标界定 | 确定垂类关键词、博主画像、数量级预估 | 抖音搜索/第三方数据平台 | 种子 URL 列表 |
| 2. 批量爬取 | 主页 HTML/JSON 采集、翻页、反反爬 | Python + Playwright/DrissionPage、代理 IP 池 | 原始主页数据集 |
| 3. 多模态识别 | 文本正则、谐音映射、OCR 识图、表情符号解码 | 正则规则库、PaddleOCR/Tesseract、emoji 映射表 | 结构化微信号候选集 |
| 4. 清洗去重 | 格式归一化、黑名单过滤、有效性预校验 | Pandas 去重、手机号段校验、微信搜索接口探测 | 干净待加好友名单 |
| 5. 环境隔离 | 一机一卡一 IP、指纹浏览器配置、账号养号 | AdsPower/HubStudio + 动态住宅 IP | 独立登录环境矩阵 |
| 6. 自动化加好友 | RPA 模拟人工操作、频控节奏、异常熔断 | 影刀/自写 Userscript、人工复核关口 | 加好友结果日志 |
| 7. 复盘迭代 | 通过率统计、话术 A/B 测试、封号风控分析 | 看板仪表盘、复盘模板 | 下一轮优化清单 |

## 目标圈层界定与种子获取

### 垂类关键词扩展策略
- **核心词**：`AI`、`人工智能`、`ChatGPT`、`Midjourney`、`Stable Diffusion`、`大模型`、`AIGC`、`提示词`、`数字人`
- **长尾组合**：`AI 变现`、`AI 绘画教程`、`AI 写作`、`AI 编程`、`AI 副业`、`AI 创业`、`AI 工具评测`
- **竞品/同行账号**：已知头部账号主页 → 关注列表/粉丝列表 → 二度人脉雪球采集

### 种子 URL 采集渠道
| 渠道 | 优势 | 局限 | 采集方式 |
|------|------|------|----------|
| 抖音原生搜索 | 实时、权重高 | 频控严、需登录 | 登录态 Cookie + 关键词分页爬取 |
| 蝉妈妈/飞瓜/新抖 | 结构化字段全、有联系方式字段 | 付费、覆盖非头部不全 | API/导出 CSV |
| 抖音创作者中心/星图 | 官方认证、商单意向强 | 需资质、门槛高 | 人工筛选导出 |
| 第三方采集器 | 批量快、去重好 | 维护成本高、易失效 | 现成工具/自建 |

> 💡 **实战提示**：先跑「蝉妈妈/新抖导出 CSV」拿到 80% 结构化数据，再用爬虫补全「简介/评论区/置顶视频」等非结构化藏号位置。

## 批量爬取工程化实现

### 技术选型对照

| 方案 | 适用场景 | 优势 | 劣势 | 维护成本 |
|------|----------|------|------|----------|
| **DrissionPage (推荐)** | 登录态复用、动态渲染、反检测较强 | 同时支持 CDP 和 requests 双模式、无需浏览器驱动、启动快 | 文档相对较少、复杂交互需自行封装 | 低 |
| Playwright + Stealth 插件 | 复杂交互、多标签页、需截图调试 | 生态成熟、调试可视化、跨语言 | 资源占用大、指纹特征明显、易被风控 | 中 |
| Selenium + Undetected ChromeDriver | 旧项目迁移、团队熟悉度高 | 兼容性好、资料多 | 启动慢、内存大、指纹极易被识别 | 高 |
| 云端无头浏览器 | 规模化、分布式 | 无本地环境依赖、可弹性伸缩 | 费用高、调试不便、数据合规风险 | 高 |

### 核心代码骨架（DrissionPage 示例）

```python
from DrissionPage import ChromiumPage
import pandas as pd
import time, random, re, json
from pathlib import Path

class DouyinBlogCrawler:
    def __init__(self, cookie_path: str, proxy_pool: list = None):
        self.page = ChromiumPage()
        self.page.set.cookies(cookie_path)
        self.proxy_pool = proxy_pool or []
        self.data = []

    def rotate_proxy(self):
        if self.proxy_pool:
            proxy = random.choice(self.proxy_pool)
            self.page.set.proxy(proxy)

    def search_keyword(self, keyword: str, max_pages: int = 50):
        url = f"https://www.douyin.com/search/{keyword}?type=1"
        self.page.get(url)
        for _ in range(max_pages):
            self._extract_user_cards()
            if not self._next_page():
                break
            self.rotate_proxy()
            time.sleep(random.uniform(3, 6))

    def _extract_user_cards(self):
        cards = self.page.eles('@class=user-card')
        for card in cards:
            try:
                uid = card.attr('data-uid')
                nickname = card.ele('@class=nickname').text
                desc = card.ele('@class=desc').text if card.ele('@class=desc') else ''
                avatar = card.ele('tag:img').attr('src')
                self.data.append(dict(uid=uid, nickname=nickname, desc=desc, avatar=avatar))
            except Exception as e:
                print(f"[WARN] 卡片解析失败: {e}")

    def _next_page(self) -> bool:
        btn = self.page.ele('@class=next-page', timeout=2)
        if btn and btn.states.is_enabled:
            btn.click()
            time.sleep(random.uniform(2, 4))
            return True
        return False

    def save(self, path: str):
        pd.DataFrame(self.data).drop_duplicates('uid').to_csv(path, index=False)
```

### 反爬与存活策略
- **请求频控**：单 IP 单账号每分钟 ≤ 15 次主页请求，随机间隔 3-8 秒
- **指纹对齐**：Canvas/WebGL/音颈指纹噪声化、User-Agent 与操作系统一致性、时区/语言/分辨率真实分布
- **登录态维护**：Cookie 失效自动检测 → 扫码/短信重登 → 续写 Cookie 池
- **异常熔断**：连续 5 次 403/验证码/空数据 → 切换 IP/账号/暂停 30 分钟

## 微信号多模态识别与清洗

### 藏号位置全景图

| 藏号位置 | 典型形态 | 识别手段 | 优先级 |
|----------|----------|----------|--------|
| **主页简介** | `V: abc123`、`薇信：abc123`、`➕vx:abc123` | 正则 + 关键词词典 | ⭐⭐⭐⭐⭐ |
| **抖音号/ID** | `douyin_id: wx_abc123` | 直接提取 | ⭐⭐⭐⭐ |
| **置顶视频文案/评论区置顶** | `关注公众号：xxx`、`加我薇信领资料` | 视频详情接口 + 评论接口 | ⭐⭐⭐⭐ |
| **粉丝群/粉丝团公告** | 群公告含微信号 | 群接口/网页端群页面 | ⭐⭐⭐ |
| **背景图/头像水印** | 图片上印微信号 | OCR (PaddleOCR) | ⭐⭐⭐ |
| **谐音/变体** | `威心`、`微ㄒ`、`VX`、`WX`、`薇ㄨ`、`加🅅` | 同音字映射表 + 正则模糊匹配 | ⭐⭐⭐⭐ |
| **Emoji/特殊符号** | `➕vx`、`📩abc123`、`👉微信` | Emoji 语义映射 + 临近文本提取 | ⭐⭐⭐ |
| **零宽字符/不可见字符** | `V​X​:​a​b​c` (零宽空格) | Unicode 归一化 (NFKC) + 过滤不可见字符 | ⭐⭐ |

### 识别规则库建设（可迭代版）

```python
# wechat_patterns.py
import re

KEYWORDS = [
    r'微信', r'薇信', r'威信', r'VX', r'V信', r'VX号', r'微ㄨ', r'薇ㄨ',
    r'加微', r'加V', r'联系方式', r'私信', r'领资料', r'进群', r'交流'
]

SEPARATORS = r'[：:=\-\s\|、·\.\~\_\*\+\#\@\!\？\?\，\、\；\;]'

# 核心正则：关键词 + 分隔符 + 6-20 位字母数字下划线减号
CORE_PATTERN = re.compile(
    rf'({"|".join(KEYWORDS)}){SEPARATORS}*([A-Za-z0-9_\-]{{6,20}})',
    re.IGNORECASE
)

# Emoji 语义映射
EMOJI_MAP = {
    '➕': '加', '➖': '减', '✅': '通过', '❌': '拒绝',
    '📩': '私信', '📬': '收信', '👉': '看这', '👇': '看下',
    '🌈': '微信', '💌': '私信', '🔑': '钥匙/加', '🆔': 'ID'
}

def normalize_text(text: str) -> str:
    """NFKC 归一化 + 全角转半角 + Emoji 语义替换"""
    import unicodedata
    text = unicodedata.normalize('NFKC', text)
    for emoji, meaning in EMOJI_MAP.items():
        text = text.replace(emoji, meaning)
    return text

def extract_candidates(text: str) -> list[str]:
    text = normalize_text(text)
    return [m[1] for m in CORE_PATTERN.findall(text)]
```

### OCR 兜底识别（头像/背景图/视频封面）

```python
from paddleocr import PaddleOCR
import requests
from PIL import Image
import io

ocr = PaddleOCR(use_angle_cls=True, lang='ch', show_log=False)

def ocr_image_url(url: str) -> list[str]:
    try:
        resp = requests.get(url, timeout=10)
        img = Image.open(io.BytesIO(resp.content))
        result = ocr.ocr(img, cls=True)
        texts = [line[1][0] for page in result for line in page]
        return [normalize_text(t) for t in texts]
    except Exception as e:
        print(f"[OCR ERR] {url}: {e}")
        return []

def extract_from_images(user_data: dict) -> list[str]:
    candidates = []
    for field in ['avatar', 'background_image', 'pinned_video_cover']:
        if url := user_data.get(field):
            candidates.extend(ocr_image_url(url))
    return candidates
```

### 清洗去重管线

```python
import phonenumbers
import pandas as pd

def clean_wechat_ids(raw_list: list[str]) -> list[str]:
    # 1. 基础归一化
    normalized = set()
    for w in raw_list:
        w = w.strip().lower().replace(' ', '').replace('_', '').replace('-', '')
        if 6 <= len(w) <= 20 and re.match(r'^[a-z0-9]+$', w):
            normalized.add(w)
    
    # 2. 黑名单过滤（官方客服、广告号、测试号）
    BLACKLIST = {'weixin', 'wx', 'vx', 'kefu', 'service', 'admin', 'test', 'demo'}
    normalized = {w for w in normalized if w not in BLACKLIST}
    
    # 3. 手机号误判剔除（11位纯数字）
    normalized = {w for w in normalized if not (w.isdigit() and len(w) == 11)}
    
    # 4. 微信 ID 规则校验（字母开头、无连续特殊字符）
    def valid_wxid(w):
        if not w[0].isalpha(): return False
        if re.search(r'[_\-]{2,}', w): return False
        return True
    normalized = {w for w in normalized if valid_wxid(w)}
    
    return list(normalized)
```

## 环境隔离与账号矩阵准备

### 指纹浏览器选型与配置

| 维度 | AdsPower | HubStudio | 比特浏览器 | 自建 |
|------|----------|-----------|------------|------|
| **免费额度** | 5 环境/月 | 50 环境/永久 | 10 环境/月 | 无限 |
| **团队协作** | 成熟、权限细 | 基础 | 基础 | 需自建 |
| **RPA 集成** | 本地 API + 本地脚本 | 本地 API | 本地 API | 完全可控 |
| **指纹真实度** | 高（内核深度修改） | 高 | 中 | 最高（自定义） |
| **推荐场景** | 成熟团队、需协作 | 个人/小团队、预算敏感 | 入门尝试 | 技术强、规模大 |

> 🔗 详细对比与配置 SOP 见 [[fingerprint-browser-multi-account-isolation]]

### 代理 IP 选型纪律

| IP 类型 | 适用阶段 | 成本 | 存活率 | 推荐指数 |
|---------|----------|------|--------|----------|
| **动态住宅 IP** | 爬取、加好友执行期 | 高（¥5-15/GB） | 95%+ | ⭐⭐⭐⭐⭐ |
| 静态住宅 IP | 账号养号、长期登录 | 中（¥30-80/月/个） | 90%+ | ⭐⭐⭐⭐ |
| 数据中心/服务器 IP | 仅测试、非登录态采集 | 低 | <50%（易被标记） | ⭐ |
| 手机 IP (4G/5G) | 单账号高权重操作 | 高（实体卡） | 99% | ⭐⭐⭐⭐⭐ |

**选型口诀**：爬取用动态住宅池轮换；养号/登录用静态住宅一对一绑定；核心大号上实体手机卡。  
详见 [[proxy-ip-types-and-selection]]

### 账号养号标准化流程（7 天周期）

| 天数 | 动作 | 目的 | 判标 |
|------|------|------|------|
| Day 1 | 实名注册、绑定手机、设置头像/昵称/简介（无营销词） | 建立真实人设 | 注册成功、无风控提示 |
| Day 2-3 | 每日 15-20 分钟：刷推荐、点赞、评论、关注同城/垂类账号 | 建立兴趣标签、活跃度 | 首页推荐 80%+ 垂类内容 |
| Day 4-5 | 发 1-2 条纯生活/学习笔记、回复评论、加 2-3 个同行好友 | 建立内容资产、社交图谱 | 笔记正常展示、好友通过 |
| Day 6-7 | 模拟目标加好友频次的 10% 干跑、观察限流/封号信号 | 压测环境安全边界 | 无异常、通过率正常 |

## 自动化加好友执行层

### 技术路线对比

| 路线 | 实现方式 | 优势 | 劣势 | 适用规模 |
|------|----------|------|------|----------|
| **影刀 RPA (推荐入门)** | 可视化流程图、图像/元素定位、异常捕获 | 零代码、调试直观、社区模板多 | 稳定性依赖 UI 变动、并发弱 | ≤ 50 号/天 |
| **自写 Userscript + Tampermonkey** | 注入微信网页版/PC 客户端 WebView | 轻量、可复用、易版本控制 | 需懂前端、微信客户端更新易失效 | ≤ 200 号/天 |
| **DrissionPage/CDP 直驱** | 代码级控制、元素选择器、无 UI 依赖 | 稳定性高、并发强、可做复杂逻辑 | 开发门槛高、调试成本大 | 无上限 |
| **云控/群控软件** | 一机多开、统一下发指令 | 效率极高、管理集中 | 封号风险极高、合规风险大 | **不推荐** |

### 影刀 RPA 关键节点设计

```
开始
  ├─ 循环读取 Excel（微信号、备注、话术分组）
  │   ├─ 打开微信 PC 端 → 搜索框输入微信号 → 回车
  │   ├─ 判断结果：
  │   │   ├─ "用户不存在" → 记录失败、继续下一个
  │   │   ├─ "发送好友申请" 页面 → 填入话术 → 点击发送 → 记录成功
  │   │   ├─ "已是好友" → 记录跳过
  │   │   └─ "操作过于频繁/验证码" → 触发熔断：等待 30-60 分钟、换 IP、换号
  │   ├─ 随机等待 15-45 秒（模拟人工节奏）
  │   └─ 每 20 条强制休眠 5-10 分钟
  └─ 结果写回 Excel + 推送飞书/企微通知
```

### 话术 A/B 测试矩阵

| 分组 | 话术模板 | 适用场景 | 预期通过率 |
|------|----------|----------|------------|
| A-同行互换 | `同行交流，互关学习，备注：AI变现` | 同垂类博主 | 35-45% |
| B-资料诱饵 | `整理了《AI工具箱/变现地图》想分享给你，通过后发你` | 有明确导磁资源 | 50-65% |
| C-项目合作 | `看到你在做AI方向，我们这边有[项目/资源]想探讨合作` | 高客单/有合作意向 | 20-30% |
| D-纯社交 | `内容很棒，想加个好友持续关注学习` | 无利益诉求、纯链接 | 15-25% |

> 💡 **实战纪律**：单账号日加 ≤ 20 人、单话术连续 5 次未通过即切换话术、通过率 < 10% 立即暂停该账号排查。

## 监控复盘与迭代闭环

### 核心看板指标

| 指标 | 计算口径 | 健康基线 | 异常阈值 | 应对动作 |
|------|----------|----------|----------|----------|
| **日加好友数** | 成功发送申请数/账号/天 | 15-20 | < 5 或 > 30 | <5 排查环境/话术；>30 立即降频 |
| **通过率** | 通过数/发送数 | 25-35% | < 10% | 换话术、换号、查环境 |
| **存活率** | 7 天后仍在好友列表/通过数 | > 85% | < 70% | 复盘话术是否过度营销、清理僵尸粉 |
| **封号/限流率** | 异常账号/总投入账号 | < 5% | > 10% | 全链路复盘：IP、指纹、频次、话术、账号质量 |
| **单有效好友成本** | (IP费+账号费+人力摊销)/有效好友数 | < ¥3 | > ¥5 | 优化采集精度、提升通过率、复用存量 |

### 复盘会议模板（周频）

1. **数据同步**：拉取看板快照、导出异常账号日志
2. **归因分析**：按「环境/话术/频次/账号质量/目标精度」五维拆解
3. **动作清单**：产出 3 条以内本周优化动作、责任人、验收标准
4. **规则沉淀**：新增识别规则、话术版本、频控参数入库版本化

## 合规与风控红线

| 红线 | 后果 | 规避策略 |
|------|------|----------|
| **单日单账号加好友 > 30** | 封号/永久限制加好友 | 硬性限流 20/天、分账号矩阵摊薄 |
| **使用云控/群控/多开器** | 设备指纹关联封号、法律风险 | 仅用指纹浏览器+真实设备/云手机一机一号 |
| **话术含诱导分享/传播/违规承诺** | 投诉封号、账号权重降级 | 话术白名单制、上线前合规审核 |
| **采集非公开数据/破解接口** | 法律风险、平台封禁 | 仅采集公开主页/简介/置顶视频等公开字段 |
| **购买/交易微信号** | 违规、账号无售后、法律风险 | 全流程自养号、实名主体可控 |

## 工具链清单与版本锁定

| 环节 | 推荐主力工具 | 备选/补充 | 版本锁定建议 |
|------|--------------|-----------|--------------|
| 爬虫开发 | DrissionPage 4.0+ | Playwright 1.40+ | `requirements.txt` 固定版本、CI 锁定 |
| 代理 IP | 动态住宅池（自建/采购） | 静态住宅池 | IP 池 API 版本化、定期可用性探测 |
| 指纹浏览器 | AdsPower 5.0+ / HubStudio 3.0+ | 比特浏览器 | 配置文件导出版本化、团队同步 |
| RPA 自动化 | 影刀 3.0+ / 自写 Userscript | AutoJS (安卓) | 流程文件 `.rpa` 纳入 Git 管理 |
| OCR 识别 | PaddleOCR 2.7+ (CPU/GPU) | Tesseract 5.3+ | 模型文件版本锁定、精度基线测试 |
| 数据清洗 | Pandas 2.1+ + 自建规则库 | Polars | 规则库 `wechat_patterns.py` 语义化版本 |
| 监控看板 | 飞书多维表格 + 仪表盘 / Grafana | Excel + 定时任务 | 指标定义文档化、SQL 版本化 |

## 从 0 到 1 的最小可行实施清单（MVP）

| 步骤 | 动作 | 预计耗时 | 产出验收 |
|------|------|----------|----------|
| 1 | 确定 1 个细分垂类关键词（如 `AI绘画教程`），导出 50 个种子主页 | 0.5 天 | CSV 含 uid/nickname/desc |
| 2 | 用 DrissionPage 跑通单账号登录、翻页、提取简介字段 | 1 天 | 结构化 JSON 50 条 |
| 3 | 接入正则规则库，跑通「简介→微信号候选」识别，人工抽查准确率 | 0.5 天 | 识别准确率 > 85% |
| 4 | 注册 3 个小号，配 3 个静态住宅 IP，在 AdsPower 建 3 环境，走完 7 天养号 | 7 天（可并行） | 3 个账号通过养号判标 |
| 5 | 影刀录制「搜微信号→发申请→填话术→发送」流程，单号跑通 10 条测试 | 0.5 天 | 通过率 > 20%、无封号 |
| 6 | 串联全链路：爬取→识别→清洗→分发到 3 号轮流加→结果回写表格 | 1 天 | 端到端跑通、日志完整 |
| 7 | 复盘数据，输出「识别规则补全、话术优化、频控调整」3 条动作 | 0.5 天 | 动作清单+责任人+截止日 |

> ⚡ **核心原则**：**先跑通单条最小链路，再并行扩规模**；每个环节都要有「人工复核关口」与「可回滚快照」。

## 常见坑位速查表

| 现象 | 可能原因 | 排查顺序 | 典型解法 |
|------|----------|----------|----------|
| 爬虫突然全量 403/验证码 | Cookie 失效 / IP 被封 / 指纹暴露 | 1. 检查 Cookie 有效性 2. 换 IP 池 3. 升级指纹配置 | Cookie 池自动续期 + 动态住宅 IP 轮换 + Canvas 噪声 |
| OCR 识别率极低 | 图片模糊/水印干扰/字体稀有 | 1. 下载原图人工核验 2. 调整 PaddleOCR 参数 3. 训练微调 | 仅对高价值账号（粉丝>10w）做 OCR、其余靠文本规则 |
| 加好友通过率骤降 | 话术被风控 / 账号权重低 / 频次过高 | 1. 换话术 A/B 测试 2. 检查账号养号天数 3. 降频观察 | 话术库轮换、新号延长养期、单日上限再减半 |
| 批量加好友后好友列表不显示/消失 | 微信客户端缓存/同步延迟 / 对方撤回 / 被系统回收 | 1. 重启微信/重新登录 2. 网页版微信核对 3. 观察 24h | 以网页版/接口查询为准、结果写入数据库而非依赖客户端显示 |
| 环境隔离失效（多号关联封号） | 同 IP 登录多号 / 指纹配置重复 / 团队共用环境未隔离 | 1. 核对 IP 账号绑定表 2. 导出指纹配置去重 3. 审计团队操作日志 | 严格「一号一 IP 一指纹一设备」，团队协作走 [[agent-peer-bridge]] 共用主机模式 |

## 进阶演进方向

| 方向 | 价值点 | 技术前置 | 预期 ROI |
|------|--------|----------|----------|
| **AI 语义级识别** | 覆盖「长文案软广留号」「评论区隐晦引导」等规则难覆盖场景 | Fine-tune 小模型 / Prompt + GPT-4o 批量推理 | 识别召回率 +15-25% |
| **图谱式人脉拓展** | 从种子账号 → 关注/粉丝/共同互动 → 二三度人脉，构建行业知识图谱 | 图数据库、社区发现算法 | 种子扩充 10-50 倍、精准度更高 |
| **全自动化养号矩阵** | RPA 模拟真人刷视频、点赞、评论、发圈，批量孵化高权重账号 | 行为序列建模、反检测对抗 | 账号成活率 60%→90%、单号价值 3-5 倍 |
| **加好友后自动化运营** | 通过后自动打标签、发欢迎语、推物料、分层入群、后续跟进 | SCRM/私域运营工具链、会话存档合规 | 转化率 2-3 倍、人效 10 倍 |
| **合规化数据闭环** | 采集/存储/使用全链路合规审计、用户授权记录、数据最小化 | 隐私计算、合规中台 | 规避法律风险、支持规模化商业化 |

## 关联知识页面速查

| 维度 | 核心关联页面 | 备注 |
|------|--------------|------|
| **AI 辅助爬虫开发** | [[chatgpt-assisted-crawler-workflow]]、[[chatgpt-python-crawler-beginner-archive]] | 从需求拆解到代码交付的完整协作流 |
| **环境隔离基建** | [[fingerprint-browser-multi-account-isolation]]、[[proxy-ip-types-and-selection]] | 指纹浏览器选型、IP 采购与轮换纪律 |
| **RPA 自动化落地** | [[web-rpa-tool-selection-and-troubleshooting]]、[[rpa-mobile-redpacket-scraping-case]]、[[davinci-jianying-rpa-mixing-pipeline]] | 影刀/Automa/DrissionPage 多路线对照 |
| **账号矩阵与养号** | [[wechat-account-farm-isolation]]、[[douyin-employee-account-matrix-playbook]]、[[douyin-enterprise-account-matrix-playbook]] | 微信/抖音多平台矩阵体系 |
| **私域引流与转化** | [[private-domain-cps-seven-models-playbook]]、[[xiaohongshu-private-message-diversion-playbook]]、[[wechat-group-acquisition-channels-playbook]] | 加好友后的承接、分层、变现全链路 |
| **工程化纪律** | [[ai-coding-session-discipline]]、[[chatgpt-as-commander-not-oracle]]、[[codex-remotion-video-pipeline]] | AI 结对编程、人机分工、流水线封装标准 |

## 版本记录

| 版本 | 日期 | 核心变更 | 贡献者 |
|------|------|----------|--------|
| v1.0 | 2025-01-15 | 初版：完整 SOP、代码骨架、规则库、工具链、坑位表、演进路线 | 策展人 |
| v1.1 | 待定 | 接入实战数据回填：识别准确率、通过率、单有效好友成本基线 | 实操复盘后更新 |

---

> **方法论来源致谢**：本页面核心思路复刻自 @乔帮主 早期分享的完整方法论体系，结合实战踩坑与工程化封装沉淀而成。完整操作细节见飞书文档：[完整操作文档](https://xjfih5idi1.feishu.cn/wiki/Z4RHwXeEViHX4DkmBgQcPV1pnCb?from=from_copylink)

> **情报源登记**：[[douyin-ai-blogger-wechat-scraping-feishu-archive]] — 登记该飞书外链情报源，固化技术路径、工具链与实操边界。

## 来源

- [20230711_018_derep](../sources/20230711_018_derep.md)
