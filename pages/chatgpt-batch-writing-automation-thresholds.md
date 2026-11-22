---
title: ChatGPT 批量写作自动化工程范式：从 7 级标题树遍历到多账号轮询与落盘容灾
description: 沉淀基于 Markdown 大纲解析器的 7 级标题树遍历、单节点 Prompt 标准化、多账号轮询与指数退避重试、单文件落盘 + CSV
  备用的完整批量自动化工程范式，实测 1 天完成 150 万字交付。
category: agent-engineering
tags:
- ChatGPT
- 批量写作
- 自动化工程
- Markdown解析器
- 7级标题树
- Prompt标准化
- 多账号轮询
- 指数退避重试
- 单文件落盘
- CSV备用
- 容灾设计
- AI工程化
date: 2023-06-13
updated: '2026-11-23'
---

## 核心定位：把「写作」重构为「生产线工程」

本页固化一套**已跑通实战**的 ChatGPT 批量写作自动化工程范式：  
- **输入**：主题 → 7 级标题树（Markdown）  
- **处理**：单节点标准化 Prompt + 多账号轮询调度 + 指数退避重试  
- **输出**：单节点单文件落盘 + CSV 备用 + 最终合并交付  
- **人工介入仅限**：一级/二级大纲策略拍板、最终质量把关、异常兜底  

实测数据：150 万字订单，**个人有效投入 < 1 天**，7 级标题树覆盖全文，单次平均产出 ~970 字，全链路零人工拼接。

---

## 架构全景：四层工程栈

| 层级 | 核心组件 | 关键技术决策 | 复用价值 |
|------|----------|--------------|----------|
| **大纲层** | Markdown 解析器 + 7 级标题树遍历器 | 以 Markdown 作为唯一中间格式，解析器输出有序节点列表，直接驱动下游 | 任意长文拆解通用骨架 |
| **生成层** | 单节点标准化 Prompt 模板 + 变量注入引擎 | Prompt 固定化、仅注入「当前节点标题路径 + 父节点摘要 + 全局风格约束」 | 消除「每段重写 Prompt」的认知负荷 |
| **调度层** | 多账号池 + 轮询调度器 + 指数退避重试（7 min 基准） | Jupyter Notebook 进程内直接跑，账号池隔离额度，超限自动等待→重试→切号 | 规避单账号 200 次/天硬上限，零人工值守 |
| **存储层** | 单节点单 `.md` 落盘 + CSV 索引双写 | 每完成一节即写入 `{章节路径}.md`，同步追加 CSV 行（路径、字数、耗时、状态） | 任意中断可断点续跑，CSV 供审计/复盘 |

---

## 大纲层：Markdown 解析器与 7 级标题树遍历

### 为什么必须是 7 级？
- ChatGPT 单次稳定输出 ≈ 1000 字（实测 970 字）  
- 150 万字 ÷ 1000 ≈ 1500 个生成单元  
- 2 级大纲（章/节）远不够，**需向下拆解至叶子节点**  
- 经验法则：`N=6`（即 7 级标题 `#` ~ `#######`）可将任意长文拆至「单次可完成」粒度

### 解析器实现要点
```python
# 伪代码：Markdown 标题树提取 → 扁平有序节点列表
def parse_outline(md_text: str) -> List[Dict]:
    """
    返回列表，每项：
    {
      'level': 1~7,
      'title': '标题文本',
      'path': ['一级标题','二级标题',...,'当前标题'],  # 完整祖先路径
      'line_no': 行号,
      'parent_path': ['一级',...,'父级']  # 用于上下文注入
    }
    """
```
- **输入**：人工/半自动产出的 7 级 Markdown 大纲（一二级可人工干预，三级以下建议全自动展开）  
- **输出**：有序节点列表，**直接作为生成层的迭代器**  
- **关键优势**：遍历顺序即写作顺序，天然保证上下文依赖（父节点先于子节点生成）

### 与既有页面的映射
- [[chatgpt-super-writer-bot-archive]]：同属「全自动真批量」路线，彼处聚焦长文续写上下文衔接，本页聚焦**树状大纲驱动的并行化生成**  
- [[chatgpt-api-no-code-automation-pipeline]]：无代码编排视角的对照；本页展示**代码级编排**的极致可控性  
- [[outline-instruction-rule-distillation]]：细纲修改沉淀为指令规则，可复用于大纲层的模板化扩展

---

## 生成层：单节点 Prompt 标准化

### Prompt 模板结构（固定化，仅注入变量）
```
系统角色：你是专业的{领域}作者，擅长{风格标签}。
任务：根据以下大纲节点撰写正文内容。
大纲路径：{path_str}  # 如 "第一章 > 1.1 节 > 1.1.1 小节 > ... > 当前节点"
父节点摘要：{parent_summary}  # 已生成的父节点 200 字摘要，提供上下文连贯性
全局风格约束：{style_guide}  # 人称/时态/术语表/禁用词/段落长度等
输出要求：
1. 仅输出正文，不含标题标记
2. 字数 800-1200 字
3. 必须自然衔接上文，避免重复
4. 使用 Markdown 段落格式
```
### 变量来源
| 变量 | 来源 | 更新频率 |
|------|------|----------|
| `path_str` | 解析器输出 `path` 字段 | 每节点 |
| `parent_summary` | 生成层完成父节点后自动摘要（可再调用一次摘要 Prompt） | 每父节点 |
| `style_guide` | 项目级常量，存 `style_guide.md` | 项目级一次性维护 |

### 标准化收益
- **消除 Prompt 漂移**：同一项目所有节点共用同一模板，仅数据不同  
- **可审计/可回测**：把模板版本号写入 CSV，事后可按版本复现任意节点  
- **人审关口前移**：仅需审核模板而非 1500 个单独 Prompt  
- 关联 [[judgment-memo-review-loop]]：将模板版本作为「候选判定」的基线，人工修改仅针对模板迭代

---

## 调度层：多账号轮询 + 指数退避重试

### 硬约束
- ChatGPT 官方限制：**单账号 ≈ 200 次/天**（含生成+摘要+纠错）  
- 150 万字 ≈ 1500 节点 × 1 次生成 = 1500 次调用 → **需 ≥ 8 账号池**（留冗余）

### 调度器伪代码
```python
class AccountPool:
    def __init__(self, accounts: List[Account]):
        self.accounts = accounts
        self.ptr = 0
        self.quota = {acc: 200 for acc in accounts}  # 日配额
        self.cooldown = {acc: 0 for acc in accounts}  # 冷却剩余秒数

    def acquire(self) -> Account:
        # 1. 跳过冷却中账号
        # 2. 选配额最多账号
        # 3. 配额归零 → 标记冷却 24h
        ...

    def release(self, acc: Account, success: bool, err: Optional[Exception]):
        if success:
            self.quota[acc] -= 1
        else:
            # 指数退避：基准 7 min，最大 60 min
            wait = min(7 * 2 ** retry_count, 60) * 60
            self.cooldown[acc] = wait
            # 记录失败节点到 CSV（status=RETRY）
```

### 实战细节
| 场景 | 处理策略 |
|------|----------|
| 429 Too Many Requests | 立即标记该账号冷却 7 min，切下一账号重试当前节点 |
| 网络超时/5xx | 同账号重试 2 次（间隔 30s/60s），仍失败则标记冷却 7 min 切号 |
| 内容违规/拒答 | 记录节点 `status=BLOCKED`，人工介入队列，不消耗重试预算 |
| 账号池耗尽 | 暂停进程，写入检查点，等待次日凌晨配额重置自动恢复 |

### 与既有页面的映射
- [[wechat-account-farm-isolation]]：公众号矩阵的多号隔离纪律（UIBOT+SessionBox+VPS）可迁移至此  
- [[fingerprint-browser-multi-account-isolation]]：指纹浏览器+代理 IP 方案，适用于需浏览器端模拟的场景  
- [[agent-permission-release-tiers]]：账号池属于「常规修改/可回退」层级，模型自主轮询；账号采购/充值属于「不可逆损失」层级，需人审拍板

---

## 存储层：单文件落盘 + CSV 备用（容灾核心）

### 文件命名规范
```
output/
├── 01_第一章/
│   ├── 01_1.1_第一节/
│   │   ├── 001_1.1.1_小节标题.md
│   │   └── 002_1.1.2_另一小节.md
│   └── ...
├── 02_第二章/
│   └── ...
└── generation_index.csv
```

### CSV 索引字段
```csv
node_id,level,title,path,file_path,word_count,duration_sec,status,retry_count,account_used,timestamp
001,7,"1.1.1 小节标题","第一章 > 1.1 节 > 1.1.1 小节标题","output/01_第一章/01_1.1_第一节/001_1.1.1_小节标题.md",970,42,SUCCESS,0,acc_3,2023-06-13 10:15:22
002,7,"1.1.2 另一小节",...,...,...,RETRY,1,acc_1,2023-06-13 10:16:05
```

### 容灾能力
| 故障类型 | 恢复动作 | 恢复时间 |
|----------|----------|----------|
| 进程崩溃/断电 | 读取 CSV，找 `status != SUCCESS` 的节点，按 `node_id` 顺序续跑 | < 1 分钟 |
| 单节点生成异常（乱码/截断） | 手动删该 `.md`，改 CSV `status=RETRY`，重跑 | < 30 秒 |
| 账号池全挂 | 等待配额重置，进程自动从检查点续跑 | 0 人工干预 |
| 最终合并 | 遍历目录树按 `node_id` 拼接，或直接用 CSV 排序合并 | 秒级 |

### 与既有页面的映射
- [[davinci-jianying-rpa-mixing-pipeline]]：混剪流水线的「容错复位」模式（启动自检+断点续跑）同源  
- [[web-rpa-tool-selection-and-troubleshooting]]：RPA 异常处理模式（分类→自愈→人工队列）直接复用  
- [[tietu-codex-workbuddy-pipeline]]：贴图协作链路的「材料表+二创+交付验收」结构，本页简化为「大纲表+生成+落盘」

---

## 端到端运行流程（可直接复制的 SOP）

### 准备阶段（人工，约 30-60 分钟）
1. 明确主题/领域/风格 → 写 `style_guide.md`  
2. 让 ChatGPT 产出 1-2 级大纲 → 人工修正 → 存 `outline_v1.md`  
3. 运行「大纲自动展开脚本」把 1-2 级展开至 7 级 → 存 `outline_v2.md`（可抽查 3-4 级）  
4. 准备 8-10 个 ChatGPT 账号（建议：Plus 账号 + 普通账号混搭），录入账号池配置文件  

### 启动生成（Jupyter Notebook 单 Cell 运行）
```python
# 伪代码主流程
nodes = parse_outline(read_file('outline_v2.md'))
pool = AccountPool(load_accounts('accounts.json'))
csv_writer = CSVWriter('generation_index.csv')

for node in nodes:
    if node['level'] < 7: continue  # 仅叶子节点生成正文
    acc = pool.acquire()
    prompt = render_template(TEMPLATE, node, load_parent_summary(node))
    try:
        content = acc.call(prompt)
        save_md(node, content)
        csv_writer.write(node, content, 'SUCCESS', acc.id)
        pool.release(acc, True, None)
    except Exception as e:
        csv_writer.write(node, '', 'RETRY', acc.id, retry_count+1)
        pool.release(acc, False, e)
    time.sleep(random.uniform(1, 3))  # 礼貌性间隔
```

### 监控与兜底（可选，建议有条件上）
- 另开一个 Notebook 跑「监控仪表盘」：读 CSV 实时显示进度/成功率/账号配额/预计完工时间  
- 设置 Telegram/企业微信告警：连续 5 分钟无进度、账号池可用数 < 2、错误率 > 20%  

### 最终合并交付（人工，约 10 分钟）
```bash
# 方案 A：用 CSV 排序合并（最稳）
python merge_by_csv.py generation_index.csv > final_manuscript.md

# 方案 B：遍历目录树合并（需保证文件名排序正确）
python merge_by_fs.py output/ > final_manuscript.md

# 方案 C：Pandoc 转 Word
pandoc final_manuscript.md -o final_manuscript.docx --reference-doc=template.docx
```

---

## 关键工程决策复盘（避坑指南）

| 决策点 | 选项 A | 选项 B | 最终选择 | 理由 |
|--------|--------|--------|----------|------|
| 中间格式 | JSON | **Markdown** | Markdown | 人类可读、Git 友好、Pandoc 直通 Word/PDF、解析器极简 |
| 大纲展开方式 | 一次性全展开 | **分级渐进** | 分级渐进 | 1-2 级人工把关战略，3-4 级抽检，5-7 级全自动，风险可控 |
| Prompt 注入上下文 | 全文前文 | **父节点摘要+路径** | 父节点摘要 | Token 成本可控，连贯性足够，避免上下文窗口溢出 |
| 失败重试策略 | 无限重试 | **指数退避+切号** | 指数退避+切号 | 避免单账号触发风控封号，平摊额度压力 |
| 落盘粒度 | 全文单文件 | **单节点单文件** | 单节点单文件 | 任意粒度断点续跑，Git diff 可审计单节点变更 |
| 调度运行环境 | 云函数/服务器 | **Jupyter Notebook 本地** | 本地 Notebook | 零部署成本、可视化调试、中断即保存状态、适合单人/小团队 |

---

## 扩展与变体（已验证可行）

| 变体 | 修改点 | 适用场景 |
|------|--------|----------|
| **小说创作** | Prompt 加入「人物卡/世界观/前情提要」注入，增加「情节一致性检查」节点 | 长篇网文/出版小说 |
| **行业研报** | 引入「数据表/图表占位符」生成，后接 Python 绘图脚本自动填充 | 咨询报告/研报批量化 |
| **多语言同步** | 生成层并行跑中/英/日三语版 Prompt，合并层按语言分目录 | 出海内容/多语言站群 |
| **增量更新** | CSV 增加 `version` 字段，仅重跑 `status=DIRTY` 节点 | 维护期文档/知识库持续更新 |

---

## 与知识库核心页面的交叉引用矩阵

| 本页能力点 | 上游依赖 | 下游赋能 | 并行对照 |
|------------|----------|----------|----------|
| **大纲解析器** | [[outline-instruction-rule-distillation]] 细纲规则 | [[chatgpt-super-writer-bot-archive]] 长文续写上下文 | [[chatgpt-api-no-code-automation-pipeline]] 无代码编排 |
| **Prompt 标准化** | [[chatgpt-brtr-prompt-framework]] BRTR 模板 | [[judgment-memo-review-loop]] 判定记录基线 | [[chatgpt-writing-instruction-method-playbook]] 像素级拆解 |
| **多账号调度** | [[fingerprint-browser-multi-account-isolation]] 环境隔离 | [[agent-permission-release-tiers]] 权限分级 | [[wechat-account-farm-isolation]] 公众号矩阵 |
| **容灾落盘** | [[davinci-jianying-rpa-mixing-pipeline]] 容错复位 | [[tietu-codex-workbuddy-pipeline]] 协作链路审计 | [[web-rpa-tool-selection-and-troubleshooting]] RPA 异常处理 |
| **激励/验收** | [[community-incentive-and-exposure-allocation]] 激励反面教材 | [[ai-seo-site-cluster-traffic-model]] CMS 发布验收 | [[chatgpt-api-no-code-automation-pipeline]] 闭环流水线 |

---

## 待补齐的工程化清单（下一版本迭代方向）

1. **大纲自动展开 Agent**：把「1-2 级 → 7 级」做成可配置的 Agent（参考 [[chatgpt-role-instruction-framework]] Router Assistant），支持领域模板化  
2. **生成质量自评模块**：每节生成后自动跑一遍「自评 Prompt」（连贯性/完整性/合规性），分数 < 阈值自动入人工复核队列  
3. **增量更新管道**：支持「修改大纲局部 → 仅重跑受影响子树」的增量编译（类比 Makefile 依赖图）  
4. **多模型兜底**：账号池耗尽/模型降级时，自动切换至本地 Llama/本地部署模型（参考 [[llama2-text-generation-webui-deployment]]）  
5. **可视化监控面板**：Streamlit/Gradio 实时看板，替代人工 `tail -f CSV`  
6. **合规预检集成**：发布前自动跑敏感词/违规词/版权风险扫描（参考 [[xiaohongshu-ad-placement-creative-stability-guide]] 创意审核稳定性）

---

## 来源溯源
- 归档文章：[20230613_210_derep](../sources/20230613_210_derep.md) —— 《如何在 1 天内完成 1 部 2000000 字的巨著创作》
- 实战时间：2023-06 前后
- 实战主体：归档文章作者（实名隐匿，按知识库惯例仅记录方法论）
- 关键实证数据：150 万字、< 1 天人工投入、7 级标题树、单次 ~970 字、8-10 账号池、7 min 指数退避、单节点单文件+CSV 双写
- [20231017_036_derep](../sources/20231017_036_derep.md)
