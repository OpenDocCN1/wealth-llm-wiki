---
title: SlowMist《区块链黑暗森林自救手册》GitHub 外链情报源登记
description: 登记 SlowMist 开源《区块链黑暗森林自救手册》GitHub 仓库入口，固化链上资产安全实战指南的权威参考源与待补读状态，关联 MEV
  盗币脚本预警、空投交互风控、钱包助记词安全等交叉主题。
category: blockchain-security
tags:
- SlowMist
- 区块链安全
- 黑暗森林
- 自救手册
- GitHub开源
- 链上资产安全
- 钱包安全
- 待补读
- 外链归档
date: 2023-09-14
updated: '2026-11-22'
---

## 概览

本页面登记 **SlowMist（慢雾安全团队）开源维护的《区块链黑暗森林自救手册》** GitHub 仓库入口，作为知识库内「链上资产安全实战指南」的权威外链情报源。手册系统梳理加密世界常见高风险陷阱与应对思路，覆盖钱包私钥/助记词管理、授权管理、钓鱼识别、MEV 陷阱、供应链攻击等核心生存法则，属于**必读参考级**资料，现标记为**待补读**，需逐章沉淀至知识库相关专题页。

> **来源归档**：龙哥的收藏夹 2023-09-14 推荐，原文标题《区块链黑暗森林自救手册》，含 GitHub 直链入口。

## 核心入口

| 项目 | 链接 | 说明 |
|------|------|------|
| **GitHub 仓库主页** | <https://github.com/slowmist/Blockchain-dark-forest-selfguard-handbook> | 官方维护仓库，含多语言版本 |
| **中文版 README 直达** | <https://github.com/slowmist/Blockchain-dark-forest-selfguard-handbook/blob/main/README_CN.md#download> | 手册目录与下载入口锚点 |
| **PDF/电子书下载** | 仓库 `README_CN.md#download` 区 | 提供离线阅读格式 |

## 手册知识图谱（待拆解沉淀）

手册目录结构映射到本知识库现有/待建专题：

| 手册章节/主题 | 对应知识库专题 | 状态 | 备注 |
|---------------|----------------|------|------|
| 钱包分级与私钥/助记词离线管理 | `wallet-hierarchy-mnemonic-offline`（待建） | 待补读 | 关联 [[web3-airdrop-research-archive]] 中「搞懂钱包助记词」模块 |
| 授权管理与 Revoke 工具链 | `token-approval-revoke-toolchain`（待建） | 待补读 | 需对比多链撤销授权工具 |
| 钓鱼网站/恶意签名识别 | `phishing-signature-recognition`（待建） | 待补读 | 关联 [[mev-scam-script-warning]] 「盗币脚本伪装特征」 |
| MEV 抢跑/夹子攻击陷阱 | [[mev-scam-script-warning]] | **已有页面** | 重点：网上流传 MEV 策略极大概率是盗币脚本 |
| 供应链攻击/依赖投毒 | `supply-chain-attack`（待建） | 待补读 | 关联 [[crypto-code-profit-opportunities-archive]] 「魔改节点底层代码」风险面 |
| 交易所/跨链桥风控 | `cex-bridge-risk`（待建） | 待补读 | 需结合近期多签/升级合约事件复盘 |
| 物理安全/社工/内鬼威胁 | `physical-social-insider`（待建） | 待补读 | 非技术层面，纳入个人安全 SOP |

## 交叉引用速查

- **MEV 盗币脚本预警** → [[mev-scam-script-warning]]  
  手册中「MEV 陷阱」章节可作为此页面的权威背书素材。
- **空投交互全流程风控** → [[web3-airdrop-research-archive]]  
  手册「授权管理/钓鱼识别」与该页面「环境隔离/虚拟机矩阵/RPA 自动化」形成**纵深防御**体系。
- **技术掘金三条主线风险提示** → [[crypto-code-profit-opportunities-archive]]  
  手册「供应链攻击/节点魔改风险」对应该页面评论区「算力内卷/工程门槛/盗币脚本」讨论。
- **新人低门槛入场安全底线** → [[web3-low-barrier-entry]] / [[nft-launch-new-low-barrier-entry]]  
  手册作为「入圈必读安全基线」，与 BRC20/NFT 打新实战复盘构成**收益-风险对照组**。

## 待办：结构化沉淀计划

1. **逐章拆解**：按手册目录建立子页面或段落，统一命名规范 `slowmist-handbook-<chapter-slug>`。
2. **工具链固化**：提取手册推荐工具（Revoke.cash, Rabby, Pocket Universe 等）建立 `security-toolchain-catalog` 索引页。
3. **案例对齐**：收集手册引用的真实被盗/钓鱼案例，关联至 `case-study-<incident>` 页面，形成「手册理论-实战案例-工具操作」三位一体。
4. **版本追踪**：在页面 frontmatter 增加 `handbook_version` 字段，定期同步上游仓库更新日志。

## 版本与维护记录

| 日期 | 动作 | 备注 |
|------|------|------|
| 2023-09-14 | 登记入库 | 由龙哥的收藏夹推荐，初次固化 GitHub 情报源 |
| 2025-08-16 | 结构化重写 | 补充交叉引用、沉淀计划、版本追踪机制 |

> **提示**：手册内容随攻击手法演进持续更新，建议每季度同步一次上游 `main` 分支变更，并将新增章节纳入沉淀计划。

## 来源

- [20230920_78_derep](../sources/20230920_78_derep.md)
