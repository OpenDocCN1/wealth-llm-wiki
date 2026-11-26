---
title: GPTs 汇总站聚合搭建全流程实操手册
description: 复盘从零搭建 GPTs 汇总站（gpt-stores.com）的全流程：WordPress 快速起站、全网采集 chat.openai.com/g/g-
  链接、Google 插件批量抓取结构化数据、向量化处理与 Chrome 插件嵌入 ChatGPT 实现站内检索的完整实操路径
category: agent-engineering
tags:
- GPTs
- WordPress
- 数据采集
- Chrome插件
- 向量化检索
- ChatGPT插件
- AI工程化
- 站点聚合
date: 2023-11-16
updated: '2026-11-26'
---

## 概览

本页面复盘作者 **啊洛** 从零搭建 **GPTs 汇总站（gpt-stores.com）** 的完整实操路径。项目覆盖 **WordPress 快速起站**、**全网链接采集**、**Chrome 插件批量抓取结构化数据**、**WordPress API 批量入库**、**数据向量化** 与 **Chrome 插件嵌入 ChatGPT 实现站内检索** 五大核心环节，形成一套可复用的「采集 → 结构化 → 入库 → 向量化 → 检索增强」工程化闭环。

> **核心成果**：上线站点 [gpt-stores.com](https://gpt-stores.com)，实现 ChatGPT 界面内原生风格的站内检索体验。

---

## 一、站点快速起站：WordPress 零代码搭建

### 技术选型理由
- **WordPress** 成熟生态、插件丰富、REST API 完备，适合「内容型聚合站」快速交付
- 免费主题套装满足基础展示需求，避免前端开发投入

### 关键动作清单
| 步骤 | 动作 | 备注 |
|------|------|------|
| 1 | 域名绑定 + 基础设置 | SSL、固定链接、时区等 |
| 2 | 安装免费主题套装 | 可视化编辑器直接调整布局 |
| 3 | 搭建导航菜单 | 分类、标签、搜索入口 |
| 4 | 页面排版微调 | 先跑通流程，后续迭代细节 |

> **经验**：主题选择「够用即可」，核心精力投入数据侧；页面结构预留「分类/标签/搜索」三大入口，便于后续数据落地。

---

## 二、全网链接采集：以 `chat.openai.com/g/g-` 为锚点的规模化爬取

### 采集范围与源
- **目标模式**：`chat.openai.com/g/g-*` 格式的 GPTs 分享链接
- **覆盖源**：Google、Twitter (X)、Reddit 及其他相关站点
- **去重策略**：全量抓取后统一去重清洗，建立唯一链接池

### 工程化实现要点
- **分布式爬虫 / 多账号轮询** 规避单源频控
- **增量更新机制**：设定定时任务，仅抓取新增/变更链接
- **链接池存储**：建议落库（MySQL/PostgreSQL）而非本地文件，便于后续批量处理与断点续传

> **跨页引用**：[[chrome-extension-multi-platform-keyword-content-automation]] 中的「多平台联想词聚合」与「目标 URL 自动爬取净化改写」思路可迁移至本环节的链接发现与清洗。

---

## 三、结构化数据批量抓取：Chrome 插件 + 内容脚本方案

### 技术架构
```
Chrome Extension (Manifest V3)
  ├─ Background Service Worker：任务调度、队列管理、断点续传
  ├─ Content Script：注入 `chat.openai.com/g/g-*` 页面，提取 DOM/网络请求中的结构化字段
  └─ Popup / Sidepanel：进度可视化、异常重试、导出控制
```

### 核心字段清单（建议标准化）
| 字段 | 来源 | 备注 |
|------|------|------|
| `gpt_id` | URL 最后一段 | 唯一键 |
| `title` | 页面标题 / h1 |  |
| `description` | 描述区块 |  |
| `author` | 作者名片 | 可选 |
| `category/tags` | 标签区 | 多值 |
| `avatar_url` | 头像图片 | 入库前下载落本地/CDN |
| `prompt_hint` | 对话示例/提示词片段 | 供向量化语料 |
| `capabilities` | tools: browser/dalle/code_interpreter | 结构化数组 |
| `source_url` | 原始分享链接 | 溯源 |

### 关键工程细节
- **指数退避重试**：单链接失败自动重试 3 次，间隔 2s/4s/8s
- **多账号 Cookie 池**：轮询规避登录态失效与风控
- **进度持久化**：`chrome.storage.local` 记录「已完成/失败/待重试」队列，浏览器关闭可恢复
- **批量导出**：支持 JSONL/CSV 一键下载，直连入库脚本

> **跨页引用**：[[chatgpt-browser-extension-ecosystem]] 记录了 AIPRM、ShareGPT、HARPA AI 等成熟插件的架构对比；[[gpts-no-code-custom-creation-playbook]] 中的「Configure 标签页指令自动生成」思路可参考用于字段映射配置化。

---

## 四、数据入库：WordPress REST API 批量写入

### 数据模型映射
| GPTs 字段 | WordPress 对象 | 存储方式 |
|-----------|----------------|----------|
| 基础信息 | Custom Post Type: `gpts` | `wp_posts` + `wp_postmeta` |
| 分类/标签 | Taxonomy: `gpts_category` / `gpts_tag` | 原生分类法 |
| 作者/头像 | ACF 字段 / 用户关联 | 灵活扩展 |
| 向量 ID | `wp_postmeta` -> `vector_id` | 关联向量库 |

### 批量导入脚本骨架
```python
import requests, json, time

WP_API = "https://gpt-stores.com/wp-json/wp/v2"
AUTH = ("user", "app_password")  # Application Passwords

def upsert_gpts(item):
    payload = {
        "title": item["title"],
        "content": item["description"],
        "status": "publish",
        "categories": [get_or_create_cat(c) for c in item["categories"]],
        "tags": [get_or_create_tag(t) for t in item["tags"]],
        "meta": {
            "gpt_id": item["gpt_id"],
            "source_url": item["source_url"],
            "author_name": item.get("author"),
            "avatar_url": item.get("avatar_url"),
            "capabilities": item.get("capabilities", []),
            "vector_id": ""  # 向量化后回填
        }
    }
    # 幂等：先按 gpt_id 查询是否存在
    existing = query_by_meta("gpt_id", item["gpt_id"])
    if existing:
        return update_post(existing["id"], payload)
    return create_post(payload)

# 主流程
for record in jsonl_stream("gpts_structured.jsonl"):
    try:
        upsert_gpts(record)
        time.sleep(0.2)  # 限流保护
    except Exception as e:
        log_failed(record, e)
```

### 避坑指南
- **Application Passwords** 替代用户名密码，权限最小化
- **幂等键** 必须用 `gpt_id` 而非标题，防止重名覆盖
- **媒体文件** 头像先上传 `/wp/v2/media` 再关联 `meta.avatar_id`
- **分批提交**：每批 50-100 条，失败重试队列单独跑

> **跨页引用**：[[chatgpt-wordpress-auto-publishing-case]] 同为「Java+Vue+PHP+WordPress」技术栈的 SEO 自动化全链路，其「关键词→ChatGPT 生成→自动发布」流水线与本项目「采集→结构化→入库」在 WP API 调用层高度同构。

---

## 五、向量化与检索增强：Chrome 插件嵌入 ChatGPT 原生界面

### 向量化流水线
```
结构化 JSONL
   │
   ├─ 文本拼接：title + description + prompt_hint + capabilities
   ├─ 分块：单条 ≤ 512 tokens（避免单文档过长）
   ├─ Embedding：text-embedding-3-small / bge-m3 等
   └─ 入库：Pinecone / Weaviate / Milvus / pgvector
        └─ 记录 vector_id 回写 WordPress meta
```

### Chrome 插件检索侧实现
| 模块 | 说明 |
|------|------|
| **Sidepanel** | Manifest V3 `side_panel` API，固定右侧栏，不遮挡对话 |
| **搜索输入** | 防抖 300ms，最小字符 2，命中高亮 |
| **向量检索** | 前端直连向量库 HTTP API（需 CORS/代理），或自建 Edge Function 转发 |
| **结果渲染** | 卡片列表：标题、标签、一句话简介、「打开原链接」「复制 Prompt」按钮 |
| **UI 风格** | 参考 ChatGPT 原生设计系统（色值、圆角、图标、字重） |
| **上下文注入** | 可选：点击「注入对话」将 GPTs 简介作为 system prompt 片段追加 |

### 审核与发布要点
- **Chrome Web Store** 隐私政策需声明「读取 chat.openai.com 域名数据、发送向量检索请求」
- **内容安全策略 (CSP)**：`connect-src` 需加入向量库域名
- **版本迭代**：语义化版本号 + 更新日志，便于用户感知

> **跨页引用**：
> - [[chatgpt-plugin-personal-knowledge-base]] 采用「FastAPI + OpenAI Embeddings + 向量库」搭建个人知识库，其 RAG 检索链路与本项目「向量化 → Sidepanel 检索」一致，可复用 Embedding 模型选型与分块策略。
> - [[browser-extension-zero-to-one-ai-assisted]] 记录「一天完成 Chrome 插件从需求到上架」全流程，Manifest V3 升级、图标生成、隐私政策 AI 生成等实操细节可直接参考。

---

## 六、运营与迭代路线图

| 阶段 | 目标 | 关键动作 |
|------|------|----------|
| **MVP (当前)** | 站点可用、插件可用 | 完成上述五环节，上线 gpt-stores.com + 插件审核 |
| **内容增量** | 覆盖率提升 | 扩展采集源（GitHub Awesome 列表、Hugging Face Spaces、Discord 分享频道） |
| **检索质量** | 召回/精准双高 | 引入 Hybrid Search（向量 + 关键词 BM25）、Reranker (bge-reranker) |
| **个性化** | 推荐而非仅搜索 | 基于用户对话历史/收藏训练轻量推荐模型，Sidepanel 增加「为你推荐」 |
| **商业化探索** | 变现验证 | 置顶推广位、GPTs 开发者认领认证、API 调用套餐、联盟分成 |

---

## 七、可复用资产清单（交付物）

| 资产 | 形态 | 说明 |
|------|------|------|
| 采集链接池 | JSONL / SQL Dump | 含源平台、采集时间、去重版本号 |
| 结构化字段 Schema | JSON Schema | 版本化管理，兼容字段增减 |
| Chrome 插件源码 | GitHub Repo (私有/公开) | Manifest V3，含 Content Script/Background/Sidepanel |
| 向量化 Pipeline | Python 脚本 / Airflow DAG | 可定时跑增量 Embedding |
| WordPress 导入脚本 | Python / Node CLI | 支持幂等、断点续传、失败重试 |
| Sidepanel UI 组件库 | React + Tailwind | 复用 ChatGPT 设计语言，可移植到其他 RAG 插件 |

---

## 八、关键风控与合规提示

1. **数据来源合规**：仅采集公开分享链接，不破解登录态、不绕过付费墙；遵守 `robots.txt` 与平台 ToS
2. **用户隐私**：插件不上传用户对话内容，仅发送「搜索查询」到向量库
3. **商标风险**：域名/品牌名避开 "GPT Store" 等 OpenAI 注册商标，建议用描述性命名（如 `gpt-stores.com`）
4. **内容版权**：结构化字段属事实性信息（标题、描述、标签），非创作性表达，风险较低；Prompt 片段若涉及长文本建议脱敏或仅存哈希

---

## 九、交叉引用索引

| 相关主题 | 页面 | 复用点 |
|----------|------|--------|
| ChatGPT 插件生态 | [[chatgpt-browser-extension-ecosystem]] | 插件分类、变现模型、AIPRM/ShareGPT 对标 |
| 个人知识库 RAG | [[chatgpt-plugin-personal-knowledge-base]] | FastAPI + Embeddings + 向量库全链路 |
| 程序化写作流水线 | [[ai-programmatic-writing-pipeline]] | 大纲分级→代码遍历→API 编排→分片落盘→合并交付 |
| 多平台关键词自动化 | [[chrome-extension-multi-platform-keyword-content-automation]] | 联想词聚合、URL 采集改写、WordPress 自动发布 |
| GPTs 无代码定制 | [[gpts-no-code-custom-creation-playbook]] | Create/Configure 标签页、Code Interpreter、发布迭代 |
| AI 站群 SEO 流量 | [[ai-seo-site-cluster-traffic-model]] | 内容批量生成→CMS 自动发布→收录验证 |
| 浏览器插件零代码起步 | [[browser-extension-zero-to-one-ai-assisted]] | Manifest V3、图标、隐私政策、Chrome 商店发布 |

---

## 十、结语

从「一个周末搭站」到「插件嵌入 ChatGPT 原生界面」，本项目演示了 **「数据采集 → 结构化 → 入库 → 向量化 → 检索增强」** 的最小闭环。核心启发：

1. **工具链极简**：WordPress + Chrome Extension + 向量库，三件套跑通全链路
2. **工程化优先**：幂等入库、断点续传、增量向量化，避免人工兜底
3. **体验原生化**：Sidepanel 嵌入 ChatGPT，零学习成本，即搜即用
4. **数据资产化**：结构化字段 + 向量 ID 双键，支撑后续推荐、分析、商业化

> **飞书完整复盘**：[gczff68td0.feishu.cn/docx/QCVedXi6FozStFxDZqjcVDh1nVf](https://gczff68td0.feishu.cn/docx/QCVedXi6FozStFxDZqjcVDh1nVf?from=from_copylink)

---

*本页面基于作者 啊洛 2023-11-16 实战复盘整理，归属 `agent-engineering` 知识体系，持续更新迭代。*

## 来源

- [20231121_24_derep](../sources/20231121_24_derep.md)
