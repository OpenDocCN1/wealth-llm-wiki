---
title: 出海收款全链路基建手册：美籍 LLC、EIN、Mercury、Stripe、Wise、Kraken 与虚拟卡实操
description: 系统拆解出海收款全链路：美籍 LLC 落地、EIN 与 Mercury 银行开户、Stripe 企业号接入、Wise 回流兑换、Kraken
  USDT 进欧转 SEPA、虚拟卡多场景绑定、合规维护成本预估，形成可直接上手的跨境资金基建 SOP。补入 12 天 1300 元半 DIY 与 14 天标准版双实战复盘样本，强化注册地址对后续开卡可行性的关键影响、Firstbase
  年度合规维护成本（约 600 美元）等避坑细节，完善跨境收款基建 SOP 的实证库。并关联数字游民「美区四件套」（手机号、地址、公司、银行卡）配套申请视角，提供从零到一的完整落地指引。
category: agent-engineering
tags:
- 出海收款
- 美国 LLC
- EIN
- Mercury 银行
- Stripe
- Wise
- Kraken
- 虚拟卡
- 跨境资金基建
- 合规维护
- 实战复盘
- 12天跑通
- 14天跑通
- 数字游民
- 美区四件套
date: 2024-01-15
updated: '2026-11-24'
---

## 概览

本页面将零散的出海收款实操经验沉淀为结构化 SOP，覆盖**主体落地 → 银行开户 → 收单接入 → 资金回流 → 虚拟卡场景 → 合规维护**六大环节。每个环节给出关键决策点、工具选择、实操细节与成本预估，并交叉引用知识库中既有的跨境电商、支付基建、合规运营页面。

> 核心材料仅需**护照 + 驾照**，务必如实填写，虚假信息极易触发风控封停。

> **双样本互证**：本页同时收录「12 天 1300 元半 DIY 低成本样本」与「14 天标准版全链路样本」，两种路径分别适配「极致预算控制」与「追求服务托管省心」两类人群，形成可对照决策的实证库。

> **数字游民视角补充**：本页同步关联数字游民「美区四件套」（手机号、地址、公司、银行卡）配套申请实战视角，作者已将完整申请流程整理为飞书文档持续维护：[`cijczs95il.feishu.cn/wiki/KDyTwGDdGiRPDKk4ijFcX5SPnFo`](https://cijczs95il.feishu.cn/wiki/KDyTwGDdGiRPDKk4ijFcX5SPnFo)，可作为本页 SOP 的配套参考资料。

---

## 一、为什么要建海外主体

1. **长期稳定的跨境收付款通道** + 对应的银行结算通道  
2. **绕过大陆身份限制**：多数境外服务对中国大陆访问/支付有限制，审核更严  

> 关联：[[cross-border-platform-selection-guide]]、[[cross-border-ecommerce-chatgpt-prompt-playbook]]

---

## 二、境外手机号准备（美区四件套之「手机号」）

| 号段 | 服务商 | 套餐/保号成本 | 备注 |
|------|--------|--------------|------|
| 英国 | giffgaff | 180 天发 1 条短信 ≈ £0.3 | 官网免费申请，国内电商亦可买现成号 |
| 美国 | Ultra Mobile PayGo | $3/月 | 适合接收验证码、绑定银行/Stripe |

> 关联：[[google-search-overseas-account-arbitrage-playbook]]（海外号码采购渠道对比）

---

## 三、司法管辖区选择与落地路径对比（美区四件套之「公司」与「地址」）

### 常见路径对比
- **英格兰公司**：注册更快更便宜，配合 [[wise-referral-mediabuy-arbitrage]] 中的 Wise 企业账户即可收付款  
- **美国 LLC（怀俄明州）**：本文主攻路径，适合个人开发者/小团队，后续可同步备英格兰主体  

### 路径 A：Firstbase 一站式托管（标准版，约 14 天）

| 步骤 | 关键动作 | 耗时/成本 | 关键细节 |
|------|----------|-----------|----------|
| 1. 选州/主体 | 怀俄明州 + LLC | — | 无州税、隐私保护好 |
| 2. 地址与公证 | 租用私人邮箱地址 + Notarize 远程视频见证 + 填 1583 表 | 含于 Firstbase 费用 | 驾照英译件（淘宝 ¥几十）需与证件照同页 A4 打印；视频需简单英语交流、展示翻译件、确认意愿签名 |
| 3. EIN 申请 | Firstbase 代办 | ~10 个工作日 | 收到 IRS 通知函即完成 |
| 4. Mercury 开户 | Firstbase 递交 EIN + 护照 | 1 个工作日 | 审核极快，拿到账号、路由号、虚拟卡权限 |

> 关联：[[cross-border-service-automation-playbook]]（服务商自动化交付参考）、[[company-registration-free-diy-guide]]（自助注册对比）

### 路径 B：半 DIY 低成本落地（实证样本，12 天 / ~1300 元 RMB）

> 来源：归档文章《12天，1300块，我把美国公司注册了（亲测避坑）》及配套飞书文档 `https://cijczs95il.feishu.cn/docx/XVbidP1jQoa9LtxINW7cG9rfnkh`

| 环节 | 实操策略 | 关键避坑点 |
|------|----------|------------|
| 注册州 | 怀俄明州（或新墨西哥州） | **注册地址直接决定后续能否开通 Mercury 等特定银行卡**；个别州/地址类型会导致特定卡种死活办不下来 |
| 代理/地址 | 自行对比廉价 Registered Agent（约 $50-100/年）+ 虚拟邮箱地址（约 $200-300/年） | 避开 Firstbase 捆绑的高价地址服务；地址必须为实体商业地址而非纯转发 |
| EIN 申请 | IRS 官网在线申请（SS-4 表）或传真，自行免费办理 | 无需付费代办，通常即时或几周内获批 |
| Mercury 开户 | 自行提交 EIN 信、护照、地址证明、运营说明 | 若地址合规、材料完整，通常 1-3 个工作日通过 |

**核心差异**：路径 B 需自行拆解「注册代理、地址服务、EIN 申请、银行开户」四步并对接不同供应商，省去 Firstbase $399 首年服务费，但需承担更高的信息检索与沟通成本。**注册地址的选择是成败关键**，务必在下单前确认该地址能支持目标银行（Mercury、Relay 等）开户。

### 落地后可用资产（两路径通用，对应美区四件套之「地址」「公司」「银行卡」）
- **私人邮箱地址** = 账单地址 + 实体卡转寄地 + AdSense 验证信收件地  
- **Mercury 账户** = 无限虚拟预付卡、商户白名单/单笔限额、可绑定支付宝（≤200 元免 3% 手续费）  
- **进阶**：申领 ITIN → 申请个人信用卡  

---

## 四、Stripe 企业号接入（美区四件套之「银行卡」延伸——收单端）

1. 拿到 EIN 后直接注册 Stripe，切中文界面填中文资料  
2. 护照完成身份核验（KYC）  
3. 提现路径挂 **Mercury** 账户  
4. 同步可开 **Lemon Squeezy**、**Paddle**（官网审核更严）  

> 关联：[[cross-border-ecommerce-chatgpt-prompt-playbook]]（Stripe 提示词模板）、[[saas-tool-account-proxy-monetization-playbook]]（SaaS 账号代充变现）

---

## 五、Wise 个人通道与资金回流

| 环节 | 实操要点 |
|------|----------|
| 注册 | 大陆护照即可 |
| 激活入金 | **最麻烦**：Mercury 有余额可直接划转激活；无余额找代充相对省事 |
| 实体/虚拟卡 | 大陆身份下不可直接申请 → **激活后改境外地址再申请**（$9，需地址证明） |
| 结汇提现 | Wise 余额直兑 CNY → 国内银行卡/🛰️/支付宝，**综合成本低于走香港卡，汇率更贴市场价** |
| 备选 | **Payoneer** 功能类似，建议一并备齐 |

> 关联：[[wise-referral-mediabuy-arbitrage]]（Wise 推荐套利实战）、[[overseas-blog-affiliate-ai-content-production]]（海外联盟收款回流）

---

## 六、Kraken USDT → EUR → Wise SEPA 路径

1. Kraken 支持大陆护照注册  
2. USDT 充入后 **勿用一键兑换** → 通过订单簿挂单买入 EUR（费率更优）  
3. 选择 **SEPA 转账** → 1 个工作日到 Wise 欧元钱包  
4. **为何不走 USD**：大陆注册无 ACH 选项；EUR SEPA 手续费仅 €1  

> 关联：[[overseas-live-social-app-monetization-infrastructure]]（海外虚拟货币体系）、[[snatch-deal-electronics-category]]（低价套利资金周转）

---

## 七、虚拟卡多场景绑定矩阵

| 场景 | 卡源 | 关键配置 | 优势 |
|------|------|----------|------|
| OpenAI / ChatGPT Plus | Mercury 虚拟卡 | 单商户白名单 + 单笔限额 | 付费失败率趋零，不想续费直接废弃卡号 |
| Google Cloud / AdSense | Mercury 虚拟卡 | 仅限 Google 消费 | 隔离风控，避免关联封号 |
| 支付宝线下刷卡 | Mercury 虚拟卡 | 绑定支付宝，≤200 元免 3% 费率 | 海外实体卡体验，国内直接花美元余额 |
| 订阅类服务（不提供在线退订） | Mercury 虚拟卡 | 一次性卡号/设定到期日 | 直接废弃卡号 = 自动止损 |
| 广告投放/媒体购 | Mercury / Wise 虚拟卡 | 按平台分卡、设额度 | 账单地址一致、风控隔离 |

> 关联：[[browser-extension-zero-to-one-ai-assisted]]（虚拟卡自动化绑定脚本）、[[ai-voice-tts-tool-project-playbook]]（Stripe 接入独立开发者变现）

---

## 八、合规维护成本预估（年化）

| 项目 | 费用（USD） | 备注 |
|------|-------------|------|
| 美国手机号 | ~$36 | Ultra Mobile PayGo |
| Firstbase 首年注册 | $399 | 含州政府费（仅路径 A） |
| Firstbase 地址/邮箱 | ~$350/年 | 私人邮箱 + 扫描转发（路径 A 持续项） |
| Firstbase 代理/年报/报税工具 | ~$299/年 | 含 Registered Agent、Annual Report、Tax Filing 工具（路径 A 持续项） |
| **路径 A 合计首年** | **~$1,084** | 后年约 $685 |
| **路径 B 拆解采购（参考评论区实证）** | **~$600/年** | Registered Agent $50-100 + 虚拟地址 $200-300 + CPA报税/年报 $300-500，**显著低于路径 A** |
| 怀俄明州 Annual Report | $62/年 | 州政府固定费用，两路径必缴 |

> ⚠️ **避坑实证**：评论区多位实操者确认，Firstbase 地址+报税代理套餐**一年约 $600**（约 4300 元 RMB），做预算时必须计入持续现金流。  
> 关联：[[limited-partnership-tax-distribution-principle]]（合伙企业税务）、[[golden-tax-phase4-ecommerce-compliance]]（金税四期合规）

---

## 九、延伸价值与生态打通

| 资产 | 衍生用途 |
|------|----------|
| 美国主体 + EIN + Mercury | Apple Developer / Google Play Console 以公司名义申请，品牌更正规 |
| 美国主体 | 申请 **OpenAI Startup Credits**、**AWS Activate**、**Stripe Atlas** 等创始团队扶持计划 |
| 虚拟卡体系 | 绑定 **Cursor**、**GitHub Copilot**、**Midjourney** 等 AI 工具订阅，彻底解决支付失败 |
| 资金回流链路 | 配合 [[cross-border-blue-ocean-product-selection]] 选品验算、[[amazon-refined-placement-small-team-playbook]] 精铺运营，实现“收美元、结人民币、再投广告”闭环 |

---

## 十、风控红线与避坑清单

1. **实名实证**：护照/驾照必须真实，翻译件与原件信息一致  
2. **地址一致性**：账单地址、银行地址、Stripe 地址、税务地址 **四地址合一**  
3. **注册地址前置验证**：**下单注册前必须确认该地址支持目标银行开户**（Mercury、Relay、Brex 等白名单地址库不同），这是半 DIY 路径最大变量  
4. **资金流向留痕**：USDT → Kraken → EUR → Wise → CNY 全链路保留截图、TXID、合同，备查  
5. **虚拟卡隔离**：每业务一卡，设额度、设白名单，杜绝“万能卡”  
6. **年报/报税不缺席**：怀俄明州 Annual Report $62/年，联邦 5472/1120 表按时申报，逾期罚款 $25,000 起  

> 关联：[[business-dark-side-and-integrity-line]]（跨境贸易诈骗与合同风控）、[[ruin-risk-management-playbook]]（毁灭性风险管理）

---

## 十一、最小可行启动清单（MVP Checklist）

- [ ] 护照 + 驾照（含英译件）准备就绪  
- [ ] 注册 giffgaff 英国号 + Ultra Mobile 美国号  
- [ ] **路径选择**：A) Firstbase 一站式下单  B) 自行拆解：Registered Agent + 虚拟地址 + IRS 申请 EIN + Mercury 自主开户  
- [ ] 收到 Mercury 账号 → 开虚拟卡 → 绑定支付宝测试 ≤$200 免手续费  
- [ ] Stripe 注册 → KYC → 提现挂 Mercury  
- [ ] Wise 注册 → 激活入金（Mercury 划转/代充） → 申请虚拟卡  
- [ ] Kraken 注册 → USDT 充入 → 订单簿买 EUR → SEPA 转 Wise  
- [ ] 建立「四地址一致」表格 + 年报/报税日历提醒  
- [ ] 申请 Apple/Google 开发者账号 + OpenAI/AWS 创始额度  

---

## 十二、双实战复盘样本库（新增 12 天半 DIY 样本）

### 样本 1：12 天 / ~1300 元 RMB 半 DIY 低成本样本（最新补入）

> 来源：归档文章 `12天，1300块，我把美国公司注册了（亲测避坑）`、飞书文档 `https://cijczs95il.feishu.cn/docx/XVbidP1jQoa9LtxINW7cG9rfnkh`、参考对照文档 `https://tj51bxige8.feishu.cn/docx/Lc2rdmvvuoWEvfxvPYvcrB1Cn6c`

| 指标 | 实测数据 |
|------|----------|
| **总耗时** | 12 天（实操）+ 犹豫期共 ~1 个月 |
| **总现金支出** | ~1300 元 RMB（约 $180 USD，含州费、代理首年、地址首年、公证等） |
| **核心路径** | 怀俄明 LLC + 廉价 Registered Agent + 虚拟商业地址 + IRS 免费申请 EIN + Mercury 自主开户 |
| **关键验证** | Mercury 开户成功、EIN 获批、Stripe 接入可行 |
| **核心避坑经验** | 1. **注册地址决定开卡生死**，须预验证；2. Firstbase 年维护含地址+报税约 $600/年，半 DIY 拆解可降至 ~$600/年总成本；3. 驾照翻译件须与证件照同页 A4 打印用于 Notarize/银行视频见证 |

### 样本 2：14 天标准版全链路样本（既有）

> 来源：语雀文档 `www.yuque.com/for_lazy/thfiu8/yd69rb1n2px4dd2m` 与公众号文章 `mp.weixin.qq.com/s/YdgxU1cG3Skmk9Vy6WWqGw`

| 指标 | 实测数据 |
|------|----------|
| **总耗时** | 整整 14 天跑通境外主体 + 离岸银行 + Stripe 全链路 |
| **收款验证** | 全球客户打款直接入账，美元结算、USDT 结算双轨覆盖 |
| **实体卡绑支付宝** | 随账户附带的员工实体卡关联支付宝后，日常消费完全无缝 |
| **订阅扣款零失败** | OpenAI、各类 SaaS 订阅扣款再无支付失败、地址校验不通过问题 |
| **关键时间节点** | Day 1-2 资料准备 → Day 3-5 Firstbase 下单 → Day 6-10 Mercury 开户 → Day 11-12 Stripe 接入 → Day 13 资金回流 → Day 14 场景验证 |

### 双样本对照决策表

| 维度 | 样本 1：半 DIY 低成本 | 样本 2：Firstbase 标准版 |
|------|----------------------|--------------------------|
| **适合人群** | 预算极度敏感、愿自行对接多供应商、英语沟通无障碍 | 预算相对宽裕、追求单一入口托管、怕麻烦/怕踩坑 |
| **首年现金流** | ~$180（不含后续年费） | ~$1,084（含首年服务费） |
| **年维护成本** | ~$600（拆解采购） | ~$685（Firstbase 续费） |
| **时间成本** | 高（需自行研究、对接、填表、视频见证） | 低（看板跟进、材料提交一次） |
| **成功率风险** | 取决于地址预验证与材料自查严谨度 | 高（服务商承担合规审核责任） |
| **推荐指数** | ⭐⭐⭐⭐（强执行力者） | ⭐⭐⭐⭐⭐（大多数人） |

---

## 十三、关联知识页速查

| 领域 | 页面 | 核心价值 |
|------|------|----------|
| 跨境选品验算 | [[cross-border-blue-ocean-product-selection]] | 真实 SKU 费用拆解、客单价决策 |
| 亚马逊精铺运营 | [[amazon-refined-placement-small-team-playbook]] | 3-4 人小团队月销 $600k 方法论 |
| 站外推广自动化 | [[cross-border-service-automation-playbook]] | RPA + 工具站引流、3 人承接 20 人业务量 |
| 独立站 SEO + 联盟 | [[overseas-tool-site-building-playbook]] | 关键词挖掘 → AI 内容 → Vercel 部署 → 广告/订阅双轨 |
| 海外联盟套利 | [[wise-referral-mediabuy-arbitrage]] | Wise 推荐奖 + 品牌词低价竞价日入万镑 |
| 虚拟卡/账号代充变现 | [[saas-tool-account-proxy-monetization-playbook]] | ChatGPT Plus/Midjourney 共享账号信息差变现 |
| 合规/税务底层逻辑 | [[golden-tax-phase4-ecommerce-compliance]]、[[limited-partnership-tax-distribution-principle]] | 金税四期强征管、LP 先分后税实操 |
| 支付基建对比 | [[overseas-live-social-app-monetization-infrastructure]] | 虚拟货币体系、苹果/谷歌支付小开发者减免 |

---

> **一句话总结**：用 **Firstbase 一站式** 跑通「美籍 LLC + EIN + Mercury」三件套，再接 **Stripe 收单**、**Wise 结汇**、**Kraken USDT 桥**、**Mercury 虚拟卡矩阵**，年维护成本 **<$1.1k**；或走 **半 DIY 拆解采购** 将首年现金流压至 **~$180**、年维护 **~$600**，关键卡点在于**注册地址能否通过目标银行风控**。双样本实证印证：实体卡绑支付宝消费无缝、OpenAI/SaaS 订阅扣款零失败。提前布局，规避大陆身份被封控常态化风险。祝出海顺利、账户安全、资金顺畅 💰

![](img/1c37d505930596d12a88ab23e11aa07a.png)

## 来源

- [20231031_088_derep](../sources/20231031_088_derep.md)
