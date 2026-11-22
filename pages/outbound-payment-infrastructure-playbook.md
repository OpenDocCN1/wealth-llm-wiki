---
title: 出海收款全链路基建手册：美籍 LLC、EIN、Mercury、Stripe、Wise、Kraken 与虚拟卡实操
description: 系统拆解出海收款全链路：美籍 LLC 落地、EIN 与 Mercury 银行开户、Stripe 企业号接入、Wise 回流兑换、Kraken
  USDT 进欧转 SEPA、虚拟卡多场景绑定、合规维护成本预估，形成可直接上手的跨境资金基建 SOP。补入 14 天跑通境外主体 + 离岸银行 + Stripe
  全链路的实战复盘样本，含实体卡绑支付宝消费、OpenAI/SaaS 订阅扣款零失败的验证细节。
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
- 14天跑通
date: 2024-01-15
updated: '2026-11-22'
---

## 概览

本页面将零散的出海收款实操经验沉淀为结构化 SOP，覆盖**主体落地 → 银行开户 → 收单接入 → 资金回流 → 虚拟卡场景 → 合规维护**六大环节。每个环节给出关键决策点、工具选择、实操细节与成本预估，并交叉引用知识库中既有的跨境电商、支付基建、合规运营页面。

> 核心材料仅需**护照 + 驾照**，务必如实填写，虚假信息极易触发风控封停。

---

## 一、为什么要建海外主体

1. **长期稳定的跨境收付款通道** + 对应的银行结算通道  
2. **绕过大陆身份限制**：多数境外服务对中国大陆访问/支付有限制，审核更严  

> 关联：[[cross-border-platform-selection-guide]]、[[cross-border-ecommerce-chatgpt-prompt-playbook]]

---

## 二、境外手机号准备

| 号段 | 服务商 | 套餐/保号成本 | 备注 |
|------|--------|--------------|------|
| 英国 | giffgaff | 180 天发 1 条短信 ≈ £0.3 | 官网免费申请，国内电商亦可买现成号 |
| 美国 | Ultra Mobile PayGo | $3/月 | 适合接收验证码、绑定银行/Stripe |

> 关联：[[google-search-overseas-account-arbitrage-playbook]]（海外号码采购渠道对比）

---

## 三、司法管辖区选择与 Firstbase 一站式落地实录

### 常见路径对比
- **英格兰公司**：注册更快更便宜，配合 [[wise-referral-mediabuy-arbitrage]] 中的 Wise 企业账户即可收付款  
- **美国 LLC（怀俄明州）**：本文主攻路径，适合个人开发者/小团队，后续可同步备英格兰主体  

### Firstbase 全流程（SaaS 看板可追溯，比淘宝中介透明）

| 步骤 | 关键动作 | 耗时/成本 | 关键细节 |
|------|----------|-----------|----------|
| 1. 选州/主体 | 怀俄明州 + LLC | — | 无州税、隐私保护好 |
| 2. 地址与公证 | 租用私人邮箱地址 + Notarize 远程视频见证 + 填 1583 表 | 含于 Firstbase 费用 | 驾照英译件（淘宝 ¥几十）需与证件照同页 A4 打印；视频需简单英语交流、展示翻译件、确认意愿签名 |
| 3. EIN 申请 | Firstbase 代办 | ~10 个工作日 | 收到 IRS 通知函即完成 |
| 4. Mercury 开户 | Firstbase 递交 EIN + 护照 | 1 个工作日 | 审核极快，拿到账号、路由号、虚拟卡权限 |

> 关联：[[cross-border-service-automation-playbook]]（服务商自动化交付参考）、[[company-registration-free-diy-guide]]（自助注册对比）

### 落地后可用资产
- **私人邮箱地址** = 账单地址 + 实体卡转寄地 + AdSense 验证信收件地  
- **Mercury 账户** = 无限虚拟预付卡、商户白名单/单笔限额、可绑定支付宝（≤200 元免 3% 手续费）  
- **进阶**：申领 ITIN → 申请个人信用卡  

---

## 四、Stripe 企业号接入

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
| Firstbase 首年注册 | $399 | 含州政府费 |
| Firstbase 地址/邮箱 | ~$350/年 | 私人邮箱 + 扫描转发 |
| Firstbase 代理/年报/报税工具 | ~$299/年 | 含 Registered Agent、Annual Report、Tax Filing 工具 |
| **合计首年** | **~$1,084** | 后年约 $685 |
| **替代方案** | **自行拆解采购** | 注册找 Registered Agent $50-100、地址找虚拟办公室 $200-300、报税找 CPA $500-1,000，可更灵活控制成本 |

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
3. **资金流向留痕**：USDT → Kraken → EUR → Wise → CNY 全链路保留截图、TXID、合同，备查  
4. **虚拟卡隔离**：每业务一卡，设额度、设白名单，杜绝“万能卡”  
5. **年报/报税不缺席**：怀俄明州 Annual Report $62/年，联邦 5472/1120 表按时申报，逾期罚款 $25,000 起  

> 关联：[[business-dark-side-and-integrity-line]]（跨境贸易诈骗与合同风控）、[[ruin-risk-management-playbook]]（毁灭性风险管理）

---

## 十一、最小可行启动清单（MVP Checklist）

- [ ] 护照 + 驾照（含英译件）准备就绪  
- [ ] 注册 giffgaff 英国号 + Ultra Mobile 美国号  
- [ ] Firstbase 下单：怀俄明 LLC + 地址公证 + EIN + Mercury 开户  
- [ ] 收到 Mercury 账号 → 开虚拟卡 → 绑定支付宝测试 ≤$200 免手续费  
- [ ] Stripe 注册 → KYC → 提现挂 Mercury  
- [ ] Wise 注册 → 激活入金（Mercury 划转/代充） → 申请虚拟卡  
- [ ] Kraken 注册 → USDT 充入 → 订单簿买 EUR → SEPA 转 Wise  
- [ ] 建立「四地址一致」表格 + 年报/报税日历提醒  
- [ ] 申请 Apple/Google 开发者账号 + OpenAI/AWS 创始额度  

---

## 十二、14 天全链路实战复盘样本（新增验证细节）

> 来源：语雀文档 `www.yuque.com/for_lazy/thfiu8/yd69rb1n2px4dd2m` 与公众号文章 `mp.weixin.qq.com/s/YdgxU1cG3Skmk9Vy6WWqGw`

### 核心结果
- **耗时**：整整 14 天跑通境外主体 + 离岸银行 + Stripe 全链路
- **收款验证**：全球客户打款直接入账，美元结算、USDT 结算双轨覆盖
- **实体卡绑支付宝**：随账户附带的员工实体卡关联支付宝后，日常消费完全无缝
- **订阅扣款零失败**：OpenAI、各类 SaaS 订阅扣款再无支付失败、地址校验不通过问题

### 关键时间节点复盘
| 天数 | 里程碑 | 关键动作 |
|------|--------|----------|
| Day 1-2 | 资料准备 | 护照、驾照英译件、境外手机号（giffgaff + Ultra Mobile）就绪 |
| Day 3-5 | Firstbase 下单 | 怀俄明 LLC + 地址公证 + EIN 申请 + Mercury 开户提交 |
| Day 6-10 | 银行开户 | Mercury 审核通过，拿到账号、路由号、虚拟卡权限、实体卡寄出 |
| Day 11-12 | Stripe 接入 | EIN 注册 Stripe、护照 KYC、提现挂 Mercury |
| Day 13 | 资金回流 | Wise 激活入金、Kraken USDT→EUR→SEPA 路径跑通 |
| Day 14 | 场景验证 | 实体卡绑支付宝消费、OpenAI/SaaS 订阅扣款测试全通过 |

### 避坑实证补充
1. **驾照翻译件**：淘宝 ¥几十搞定，必须与证件照同页 A4 打印，Notarize 视频见证时需展示
2. **Mercury 实体卡**：寄往 Firstbase 私人邮箱地址，再转寄国内，全程可追踪
3. **支付宝绑卡**：≤200 元单笔免 3% 手续费，适合高频小额消费验证
4. **Stripe KYC**：切中文界面填中文资料，护照人脸核验一次通过
5. **Wise 激活**：有 Mercury 余额直接划转最省事，无余额找代充商相对靠谱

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

> **一句话总结**：用 **Firstbase 一站式** 跑通「美籍 LLC + EIN + Mercury」三件套，再接 **Stripe 收单**、**Wise 结汇**、**Kraken USDT 桥**、**Mercury 虚拟卡矩阵**，年维护成本 **<$1.1k**，即可获得长期稳定、可审计、可规模化的跨境资金基建。14 天实战复盘印证：实体卡绑支付宝消费无缝、OpenAI/SaaS 订阅扣款零失败。提前布局，规避大陆身份被封控常态化风险。祝出海顺利、账户安全、资金顺畅 💰

![](img/1c37d505930596d12a88ab23e11aa07a.png)

## 来源

- [20230926_81_derep](../sources/20230926_81_derep.md)
