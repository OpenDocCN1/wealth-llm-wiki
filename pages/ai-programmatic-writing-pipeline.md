---
title: AI 程序化长文本生产线通用架构：大纲分级→代码遍历→API 编排→分片落盘→合并交付
description: 沉淀『大纲分级→代码遍历→API 编排→分片落盘→合并交付』的 AI 程序化长文本生产线通用架构，覆盖 7 级拆解判据、Markdown
  中间格式、检查点恢复、成本控制与商业交付验收全链路
category: agent-engineering
tags:
- AI写作
- 程序化生产线
- 长文本生成
- 大纲分级拆解
- Markdown中间格式
- 检查点恢复
- 成本控制
- 商业交付验收
- ChatGPT API
- 自动化流水线
date: 2025-01-15
updated: '2026-11-23'
---

## 概览

本页面沉淀一套**可复用的 AI 程序化长文本生产线通用架构**，实测单人单日完成 150 万字商业代写订单交付。核心逻辑是将「写作」重构为「工程化生产」：**大纲分级拆解 → 代码遍历调度 → API 编排执行 → 分片落盘持久化 → 合并交付验收**。

该架构解决了大模型单次输出长度受限、上下文窗口约束、API 配额限制、中间过程不可恢复等工程化难题，形成从「提示词技巧」向「工程化生产线」的跃迁，已在商业代写、课程论文、直播台本等场景验证落地。

> **关键指标实证**：150 万字订单，人工有效投入 < 1 天，7 级大纲拆解，单次平均 970 字输出，Markdown 中间格式全链路，分片文件 + CSV 双备用，多账号轮询 + 指数退避重试，最终合并交付 Word 格式，款项回收 70%+。

---

## 核心架构五层模型

```mermaid
flowchart TD
    A[主题/需求输入] --> B[大纲分级拆解器<br/>7级递归细化]
    B --> C[Markdown 结构化提纲<br/>标准化中间格式]
    C --> D[代码遍历调度器<br/>解析器+循环引擎]
    D --> E[API 编排执行层<br/>Prompt标准化+多账号轮询+退避重试]
    E --> F[分片落盘持久化<br/>单节点单MD文件+CSV备用]
    F --> G[检查点恢复机制<br/>断点续跑/增量重试]
    G --> H[合并交付验收<br/>MD→Word+质量抽检+格式规范]
```

---

## 一、大纲分级拆解：7 级拆解判据与实施标准

### 为什么是 7 级？

- **单次输出上限实测**：ChatGPT 单次稳定输出 ≈ 970 字（实测均值），理论上限 2000+ 但易截断。
- **目标字数倒推**：150 万字 ÷ 970 字/次 ≈ 1546 次调用 → 需要 ≥ 1500 个叶子节点。
- **树宽与深度平衡**：7 级（根级为第 1 级）可产出 2^6=64 到 3^6=729 个叶子节点/分支，配合不均匀拆分，恰好覆盖 1500+ 细节节点。

### 7 级层级语义定义

| 级次 | 语义角色 | 典型粒度 | 人工干预建议 |
|------|----------|----------|--------------|
| L1   | 篇/卷/章 | 整体宏观结构 | **必须人工把关**，决定骨架走向 |
| L2   | 章/节    | 一级主题块   | **建议人工微调**，对齐甲方目录 |
| L3   | 节/小节  | 核心论点/模块 | 可选人工复核，确保逻辑闭环 |
| L4   | 小节/条目 | 具体论证单元 | 交给 AI 生成，人工抽检 |
| L5   | 条目/要点 | 细节支撑点   | 全自动生成 |
| L6   | 要点/细目 | 单次输出载体 | 全自动生成，**叶子节点** |
| L7   | 细目/执行标题 | 最终写作单元 | **直接喂给 Prompt 写正文**，不再拆分 |

> **判据口诀**：拆到「AI 一次能写完、不需再拆、标题自包含上下文」即为叶子节点（通常落在 L6/L7）。

### 拆解过程的工程化实现

- **Prompt 标准化**：每一级拆解使用固定模板，仅替换「父标题」「层级数」「领域背景」。
- **格式契约**：AI 必须输出标准 Markdown 标题语法（`#` `# #` ...），禁止带序号、编号、特殊符号，便于解析器提取。
- **去重与补全**：拆解后跑一遍「标题去重 + 空标题剔除 + 层级跳跃检测」，发现跳级（如 L2 直连 L5）自动补齐中间层。

---

## 二、Markdown 中间格式：全链路的统一语言

### 选型理由

| 维度 | Markdown 优势 |
|------|---------------|
| 解析确定性 | 标题层级 `#` 数量即层级，无歧义 |
| 版本友好 | 纯文本，Git/CVS 可直接 diff |
| 工具生态 | Python `markdown-it`、`mistune` 等成熟解析器 |
| 人工可读 | 中间过程人工抽检零门槛 |
| 终局转换 | `pandoc` 一键 → Word/PDF/HTML，保留结构 |

### 格式规范（契约）

```markdown
# L1 一级标题
## L2 二级标题
### L3 三级标题
#### L4 四级标题
##### L5 五级标题
###### L6 六级标题（叶子节点，直接写作单元）
```

**禁止**：
- 任何形式的编号（`1.` `1.1` `第一章`）
- 非标题行以 `#` 开头
- 标题内包含换行或 `|` `---` 等干扰解析字符

### 解析器实现要点

```python
# 伪代码：提取所有叶子节点标题及其完整路径
def extract_leaf_nodes(md_text: str) -> List[Dict]:
    """
    返回列表，每项包含：
    - level: 1~6
    - title: 标题文本
    - path: ["L1标题", "L2标题", ..., "当前标题"]  # 完整祖先链
    - line_no: 源文件行号（用于定位/调试）
    """
    # 使用 markdown-it 解析 AST，遍历 heading 节点
    # 维护栈记录当前层级祖先
    # 遇到 level=6 或 后续无更深层级时判定为叶子
    pass
```

**输出产物**：`leaf_nodes.json` / `leaf_nodes.csv`，字段含 `id, level, title, path, prompt_ready`，直接喂给下游调度器。

---

## 三、代码遍历与 API 编排：调度引擎核心逻辑

### 遍历策略：深度优先 + 批量预取

- **深度优先**：保证上下文连贯性，父节点完成后再写子节点，避免「写到一半发现大纲要改」。
- **批量预取**：一次性将所有叶子节点 Prompt 预生成，写入队列，避免运行时拼接 Prompt 的开销与错漏。

### API 编排三大硬约束与对策

| 硬约束 | 现实表现 | 工程对策 |
|--------|----------|----------|
| **单次输出长度** | ~970 字/次 | 7 级拆解保证叶子节点 ≤ 1000 字 |
| **速率限制** | 200 req/day/账号（官方） | **多账号轮询池** + **指数退避重试**（首次 7min，倍增上限 60min） |
| **上下文窗口** | 4k/8k/32k/128k | **无上下文依赖设计**：每次调用仅含「系统指令+叶子标题+祖先路径摘要」，不带历史正文 |

### 调度器伪代码骨架

```python
class Scheduler:
    def __init__(self, accounts: List[Account], leaf_nodes: List[Node], output_dir: Path):
        self.account_pool = RoundRobinPool(accounts)  # 轮询池
        self.queue = PriorityQueue(leaf_nodes)        # 可按优先级/依赖排序
        self.output_dir = output_dir
        self.checkpoint = CheckpointManager(output_dir / "checkpoint.json")

    def run(self):
        while not self.queue.empty():
            node = self.queue.pop()
            if self.checkpoint.is_done(node.id):
                continue
            account = self.account_pool.next()
            prompt = self.build_prompt(node)
            try:
                content = account.call_api(prompt, max_tokens=2000, temperature=0.3)
                self.save_shard(node, content)
                self.checkpoint.mark_done(node.id)
            except RateLimitError:
                self.account_pool.backoff(account, base_min=7)
                self.queue.push_front(node)  # 重入队头
            except Exception as e:
                self.log_error(node, e)
                # 可配置：失败 N 次后标记人工介入

    def build_prompt(self, node: Node) -> str:
        return f"""
        你是专业作家。请根据以下大纲路径，撰写「{node.title}」一节。
        大纲路径：{' > '.join(node.path)}
        要求：字数 800-1200，专业深度，无废话，Markdown 纯文本输出，不加标题。
        """.strip()

    def save_shard(self, node: Node, content: str):
        # 单文件落盘：{output_dir}/shards/{node.id}.md
        # 同时追加写入 CSV 备用：id,title,path,content,status,timestamp
        pass
```

---

## 四、分片落盘与检查点恢复：工程化容灾设计

### 分片落盘规范

| 产物 | 路径 | 说明 |
|------|------|------|
| 正文分片 | `shards/{node_id}.md` | 单叶子节点完整正文，**文件名 = 节点唯一 ID**，便于归并排序 |
| 进度记录 | `checkpoint.json` | `{ "done": [id1, id2...], "failed": [{id, error, retry_count}], "last_update": "ISO8601" }` |
| CSV 备用 | `shards_backup.csv` | 字段：`id,title,path,content,status,retries,timestamp`，便于 Excel/数据库导入排查 |

### 恢复策略

1. **启动即恢复**：读取 `checkpoint.json`，`done` 列表直接跳过，`failed` 列表按 `retry_count < MAX_RETRY` 重入队列。
2. **增量校验**：跑完后扫描 `shards/` 目录，对比 `leaf_nodes.json`，发现缺失/空文件自动补跑。
3. **人工介入入口**：`failed` 中 `retry_count >= MAX_RETRY` 的节点，导出 `manual_review.csv`，人工单独处理后再放回流程。

> **实战价值**：实测 150 万字全程出现 3 次网络抖动、2 次账号限流，均靠检查点自动恢复，**零人工守夜、零重跑全量**。

---

## 五、合并交付与商业验收：从工程产物到可收款交付件

### 合并流水线

```bash
# 1. 按大纲顺序排序分片 ID（leaf_nodes.json 已含序号）
# 2. 顺序拼接 Markdown，自动插入标题层级（从 leaf_nodes 还原）
# 3. pandoc 转 Word：pandoc merged.md -o delivery.docx --reference-doc=template.docx
# 4. 质量抽检：抽取 5% 节点，人工核对字数/专业度/格式
# 5. 交付包：delivery.docx + 质检报告.md + 结项备忘录
```

### 交付验收清单（商业合同对齐）

| 验收项 | 标准 | 验收方式 |
|--------|------|----------|
| 字数达标 | ≥ 合同约定字数 × 0.98 | `wc -w` / Word 统计 |
| 结构完整 | 含合同目录所有章节，层级一致 | 目录树对比脚本 |
| 格式规范 | 标题样式/正文字体/行距/页眉脚符合模版 | 对照 `template.docx` 抽检 |
| 专业度 | 无明显 AI 味（如「作为 AI 语言模型」「以下是...」），术语准确 | 专家抽读 5% |
| 交付格式 | `.docx` + `.pdf`（只读归档） | 双格式提交 |

### 款项回收节奏

- **首款 30%**：大纲定稿确认后
- **中款 40%**：首批 50 万字交付验收后
- **尾款 30%**：全文交付验收后
- **实测**：150 万字项目，首中尾款均按节点到账，**无扯皮、无退稿**。

---

## 六、成本控制与规模化放大策略

### 成本结构拆解（150 万字实测）

| 成本项 | 单价 | 用量 | 合计 | 备注 |
|--------|------|------|------|------|
| ChatGPT Plus 账号 | $20/月 | 8 个 | $160 | 轮询池，单账号 200 req/day |
| API 额度（按量） | $0.002/1k tokens | ~200M tokens | $400 | 含输入+输出，gpt-3.5-turbo |
| 算力/环境 | 本地 Jupyter / 云服务器 | - | ~$50 | 可忽略 |
| **总直接成本** | | | **~$610** | 约 ¥4,400 |
| **项目收款** | | | **¥50,000+** | **ROI > 10x** |

### 放大路径：从「单人跑单」到「产品化交付」

| 阶段 | 核心动作 | 关键指标 |
|------|----------|----------|
| **MVP 验证** | 手工跑通 1 单，沉淀 Prompt 模板、解析器、调度器 | 单日 150 万字、成本 < ¥5k |
| **工具封装** | 打包为 CLI / Web UI：输入主题/字数/模版 → 自动产出 Word | 非技术人员可操作、交付周期 < 4h |
| **Skill 化** | 封装进 [[ai-workbench-business-pipeline]] 技能库，配套「选题→大纲→生成→质检→交付」SOP | 单人并行 3-5 单、月产 500 万字+ |
| **产品化** | 对外售卖「行业报告/课程教案/小说大纲」生成服务，标准化定价 | 标准品 SKU、客单价 ¥2k-20k、复购率 > 40% |

> **核心洞察**：**「拆级判据 + Markdown 契约 + 分片落盘 + 检查点恢复」** 四件套是可复用的**工程资产**，不随具体项目消耗，边际成本趋近零。

---

## 七、避坑指南与常见失效模式

| 失效模式 | 症状 | 根因 | 预防/修复 |
|----------|------|------|-----------|
| **大纲跳级** | L2 直连 L5，生成内容断层 | AI 拆解未约束层级步长 | 解析器强制检测 `level_diff > 1` 报错并自动补齐 |
| **标题污染** | 标题含编号/符号，解析器误判层级 | Prompt 未禁用编号 | Prompt 显性禁止「任何编号/符号」，解析器再做一次正则清洗 |
| **上下文丢失** | 叶子节点内容与祖先主题无关 | 仅喂叶子标题，无祖先路径 | `build_prompt` 必须注入 `path` 完整祖先链 |
| **账号全军覆没** | 所有账号同一天限流 | 并发过高、无退避 | **令牌桶限流** + **指数退避** + **账号池隔离**（不同 IP/设备指纹） |
| **合并乱序** | 最终 Word 章节顺序错误 | 文件名非按大纲序 | 分片文件名 = `序号_id.md`，合并时按序号排序 |
| **字数虚高** | 含大量废话/重复/Markdown 语法 | `max_tokens` 过大、无字数约束 | Prompt 硬性要求 `800-1200字`，后处理剔除 `---` `#` 等非正文 |

---

## 八、关联知识页面与延伸阅读

### 同构方法论页面（可直接迁移的工程模式）

- [[chatgpt-batch-writing-automation-thresholds]] — 7 级标题树、Markdown 解析器、多账号轮询、指数退避、单文件落盘 + CSV 备用的完整工程范式
- [[ai-writing-side-hustle-practice-case]] — 三大实证案例：WPS AI 3h 5 篇万字论文、ChatGPT 6h 直播 Rundown、程序化 7 级大纲 + 批量生成 1 天 150 万字
- [[ai-content-factory-rpa-ai-playbook]] — AI 内容工厂从「降本增效」向「垂直 SaaS 化」演进，覆盖工具筛选、矩阵协作、量化指标、SOP 框架
- [[structured-prompt-engineering-playbook]] — 结构化 Prompt 入门方法论，含角色设定、分步指令、风格约束、迭代优化
- [[prompt-engineering-learning-path-playbook]] — Few-shot 学习进阶路径：历史样本归档 → JSONL → 分类别抽样 → 双模型协作评分

### 工作台与交付体系页面（上下游衔接）

- [[ai-workbench-business-pipeline]] — 先手工跑通业务链路，再封装 Skill，人审关口、交付验收、复盘节奏
- [[ai-workbench-encapsulation-standard]] — 「拎包入住」封装标准：资料先备、链路先接、模型参数封底层、三步前台操作
- [[content-workbench-pipeline]] — 内容工作台：飞书妙记同步素材、AI 选题、所见即所得改稿、批注偏好学习、多平台分发
- [[ai-writing-to-software-service-migration]] — AI 代写转向软件研发交付：Skill 生成商业需求文档、FDE 交付、企业 AI 服务判断

### 商业化与成本控制页面（规模化参考）

- [[ai-commercialization-essential-thinking]] — 大模型厂商卷 IaaS/PaaS，创业者深耕 SaaS 垂直场景的分层确定性路径
- [[paid-acquisition-unit-economics]] — 单位经济模型：ROI 核算、回本周期、流量窗口期、轻团队配置
- [[project-success-rate-7methods-framework]] — 从 0 到 1 的 7 条核心方法论：最小闭环、关键假设验证、止损线纪律

---

## 九、最小可行性验证清单（MVP Checklist）

若想在本周内跑通一条 10 万字级别的生产线，仅需完成下列 **5 个动作**：

1. **写解析器**（2h）：Python + `markdown-it`，输入 `.md` 输出 `leaf_nodes.json`（含 `id, level, title, path`）。
2. **定 Prompt 模板**（1h）：系统指令 + 祖先路径注入 + 字数约束 + 纯文本输出，存为 `prompt.txt`。
3. **跑调度脚本**（3h）：单账号版即可，含 `checkpoint.json` 读写、`shards/` 落盘、异常重试（指数退避 7min 起步）。
4. **合并转 Word**（0.5h）：`pandoc merged.md -o out.docx --reference-doc=template.docx`。
5. **实测 1 万字**（2h）：找个现成大纲（或让 AI 生成 4 级大纲人工补全到 6 级），全流程跑一遍，记录耗时/成本/报错。

**通过标准**：单次运行无需人工守夜、分片零丢失、合并文档结构正确、字数达标、成本可控。

---

## 十、结语：从「写作」到「写作工程」的范式跃迁

> **「拆到 AI 能单次搞定、用程序把重复劳动包圆、人只做策略与把关」** —— 这不是技巧，是**工程纪律**。

当把「写 150 万字」拆解为「跑 1500 个标准化调用」，写作就从不可控的创作劳动，变成了可预测、可复用、可放大的**生产线工程**。这才是 AI 时代个体/小团队承接大字数、高客单、长周期商业订单的**核心杠杆**。

---

**页面维护提示**：
- 实测数据随模型迭代（GPT-4o / Claude 3.5 / 本地模型）更新，建议每季度复核「单次输出均值」「速率限制」「成本单价」三项关键参数。
- 解析器、调度器、合并脚本建议沉淀为**私有代码仓库**，打 Tag 版本管理，作为核心资产复用。
- 商业交付模版（`template.docx`、验收清单、合同节点）同步维护在 `templates/` 目录，随项目类型扩展。

## 来源

- [20231017_036_derep](../sources/20231017_036_derep.md)
