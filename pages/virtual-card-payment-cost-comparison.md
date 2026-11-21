---
title: 虚拟卡支付成本对比与出海收款全流程实操
description: 整合 nobepay/depay 单订阅场景对比与 Mercury 无限虚拟卡实战细节，覆盖商户白名单、单笔限额、支付宝免手续费额度、OpenAI/Google
  支付失败率归零、Firstbase 落地美国主体、Stripe/Wise/Kraken 回流闭环的完整选型对照表与落地 SOP。
category: agent-engineering
tags:
- 虚拟卡
- Mercury
- nobepay
- depay
- Wise
- Stripe
- Firstbase
- ChatGPT Plus
- OpenAI
- 跨境收款
- USDT
- 支付宝绑定
- 商户白名单
- 单笔限额
- KYC
- 出海收款
date: 2023-04-10
updated: '2026-11-21'
---

## 核心结论速览

| 场景 | 推荐方案 | 关键理由 |
| --- | --- | --- |
| 仅订阅 ChatGPT Plus 等单一低频小额支付 | **nobepay** | 免月租、开卡 1U、充值费 3%，单笔成本最低 |
| 月跨境消费 > 60U 的中高频场景 | **depay** | 充值费 1.35%、月租 1U，量大摊薄月租后更划算 |
| 需要**无限开卡、按商户/金额管控、绑定支付宝免手续费、解决 OpenAI/Google 等服务支付失败**的长期出海业务 | **Mercury (配合美国 LLC)** | 真实银行级虚拟卡、商户白名单+单笔限额、支付宝 200 元内免 3% 手续费、支付成功率接近 100%、可配合 Stripe/Wise/Kraken 形成完整回流闭环 |

> **判断口径**：单一订阅用 nobepay/depay 即可；一旦涉及**多平台并发、风控规避、资金回流、企业级信用**等需求，Mercury+美国主体是目前实测可复用性最强的「一站式基建」。

---

## 一、三大主流虚拟卡方案横向对照表

| 对比维度 | nobepay | depay | **Mercury (需美籍 LLC)** |
| --- | --- | --- | --- |
| **开卡成本** | 1U/张 | 免费 | 免费（无限量开卡） |
| **充值服务费** | 3% | 1.35% | 0%（USD 入金免手续费） |
| **月租/管理费** | 免月租 | 1U/月 | 无 |
| **入金方式** | USDT(不可提现)、人民币(≥500 元不可提现)、美元 | USDT、USDC 等稳定币 | USD 电报汇款、Wise、Stripe、Kraken(USDT→EUR→Wise) 等合规渠道 |
| **卡段选择** | 556766(≥30U)、531847(≥10U 但易被拒) | 固定卡段 | 由 Mercury 分配，支持**商户白名单**、**单笔/单日/单月限额**、**一次性卡** |
| **KYC/实名** | 微信实名+手机号+问卷+KYC | 邮箱+KYC | 护照+驾照(英译件)+地址公证(1583 表)+EIN |
| **账单地址** | 美国地址生成器(选免税州) | 自定义 | **真实私人邮箱地址**，可用于 AdSense 验证信、实体卡转寄 |
| **支付宝绑定** | 不支持 | 不支持 | **支持，单笔 ≤200 元免 3% 手续费** |
| **OpenAI/Google/支付失败率** | 需优质节点+匹配账单地址，仍有拒付风险 | 同上 | **实测基本归零**，因卡段为真实银行 BIN、账单地址真实、可设商户白名单 |
| **资金可提现性** | USDT 入金后不可提现，仅可消费 | 同左 | **全链路可提现**：Mercury→Wise→国内银行卡/支付宝/🛰️ |
| **适用阶段** | 个人探索期、单一订阅 | 个人高频消费期 | **团队/业务规模化期、长期出海基建** |
| **隐性门槛** | 低 | 低 | 需注册美国 LLC、办理 EIN、通过 Mercury 审核（约 1-2 周） |
| **年维护成本(估)** | 仅消费手续费 | ~36U(手机号)+12U(月租)+消费手续费 | **~$1,048/年**（Firstbase 首年 $399 + 地址 $350 + 代理 $299 + 美手机号 $36） |

> **注**：Mercury 方案的「隐性门槛」实为**一次性合规投入**，后续边际成本极低且能力上限极高。若仅做个人订阅，ROI 不划算；一旦涉及「团队多卡管控、企业收款、广告投放、SaaS 采购、资金合规回流」，性价比反超前两者。

---

## 二、Mercury 无限虚拟卡深度实测细节

### 核心能力矩阵

| 能力项 | 实测表现 | 备注 |
| --- | --- | --- |
| **无限开卡** | 后台可随时新建，无数量上限 | 适合「一卡一用途」隔离风控 |
| **商户白名单** | 可指定仅允许 Google、OpenAI、AWS 等特定商户扣款 | 遇到无在线退订服务，直接废弃卡号即可 |
| **单笔/单日/单月限额** | 支持精细化额度控制 | 防止误扣款、被盗刷、订阅涨价 |
| **一次性虚拟卡** | 支持生成一次性卡号 | 适用于不信任的单次采购 |
| **账单地址真实性** | 使用 Firstbase 提供的私人邮箱地址 | 通过 AdSense 验证信、实体卡邮寄验证 |
| **支付宝绑定** | 实测可绑，**单笔 ≤200 元免 3% 手续费** | 超 200 元按 3% 收费，适合小额高频消费 |
| **OpenAI/ChatGPT Plus/Google Cloud/Apple Developer/Google Play** | **支付失败率实测归零** | 卡段为真实银行 BIN，账单地址真实，IP 仅需普通美区节点 |
| **实体卡** | 可申请寄送至 Firstbase 地址再转运 | 部分需实体卡的场景(如 POS 机验证)可用 |

### 开卡与使用 SOP（配合 Firstbase）

1. **注册美国 LLC**（怀俄明州推荐，无州税、隐私保护好）  
   → 通过 **Firstbase** 一站式完成：主体登记、地址公证(1583 表+Notarize 视频见证)、EIN 申请、Mercury 开户推荐  
   → 所需材料：**护照 + 驾照英译件(淘宝 ~几十元) + 证件与住址合并打印 A4**  
2. **Mercury 开户**：Firstbase 代提交 EIN+护照，**1 个工作日内通过**  
3. **后台建虚拟卡**：  
   - 设定**商户白名单**（如仅允许 `openai.com`）  
   - 设定**单笔限额 $25 / 月限额 $30**（对应 ChatGPT Plus）  
   - 账单地址自动带出 Firstbase 私人邮箱地址  
4. **绑定支付宝**：卡号/CVV/有效期/账单地址填入支付宝，「单笔 200 元免手续费」生效  
5. **订阅/付款**：挂普通美区节点即可，**无需账单地址与节点强一致**（因地址真实）

> **避坑**：  
> - Firstbase 非最便宜，可拆解「注册、地址、EIN、代理、报税、开户」分别找服务商或自助，**自行组合**更省钱  
> - 驾照英译件必须与证件照同页 A4 打印，Notarize 视频见证时需展示  
> - Mercury 审核极严，**务必如实填写护照/驾照信息**，虚假信息必导致风控封停

---

## 三、出海收款完整回流闭环（Mercury → Stripe/Wise/Kraken → 国内）

### 资金流向拓扑

```mermaid
flowchart LR
    A[海外客户/平台] -->|USD| B(Stripe 企业号)
    A -->|USDT| C(Kraken)
    B -->|T+2 结算| D[Mercury 账户]
    C -->|USDT→EUR 挂单| E[Wise EUR 钱包]
    E -->|SEPA 1€/笔| D
    D -->|本地转账/ACH| F[Wise USD 账户]
    F -->|兑换 CNY| G[国内银行卡/支付宝/🛰️]
    D -->|实体/虚拟卡消费| H[OpenAI/Google/AWS/广告投放/支付宝≤200元]
```

### 关键节点实操要点

| 节点 | 关键动作 | 避坑/技巧 |
| --- | --- | --- |
| **Stripe 企业号** | 用 EIN 注册，中文界面填中文资料，护照 KYC，提现挂 Mercury | Lemon Squeezy、Paddle 同步开设，**审核官网更严** |
| **Wise 个人号** | 大陆护照注册，**激活入金最麻烦** | ① Mercury 有余额直接划转激活 ② 找代充省事。激活后改境外地址申请实体卡+3虚拟卡($9) |
| **Kraken 兑换 USDT** | 大陆护照注册，**不要一键兑换**，用订单簿挂单买 EUR，**走 SEPA 转 Wise EUR 钱包**，手续费 1€/笔 | 无 ACH 选项，美元通道不通；EUR SEPA 到账 T+1 |
| **Wise→国内** | 直接兑换 CNY 提现到银行卡/支付宝/🛰️ | 综合成本**低于走香港卡结汇**，汇率更贴近市场价 |
| **Payoneer** | 功能类似 Wise，**建议一并备用** | 分散单点风险 |

### 年度维护成本预估（Mercury 方案）

| 费用项 | 金额(USD) | 说明 |
| --- | --- | --- |
| 美国手机号 | ~36/年 | Ultra Mobile PayGo $3/月 |
| Firstbase 首年注册 | 399 | 含注册、地址、EIN、首年代理 |
| Firstbase 地址/邮箱 | ~350/年 | 私人邮箱地址、信件转扫描 |
| Firstbase 代理/年报/报税工具 | ~299/年 | 合规维持必需 |
| **首年合计** | **~1,084** | 后续每年 ~$685(无注册费) |
| **可选：自行拆解服务商** | **可降 30%-50%** | 如用 Registered Agent 单独买地址、自己报税等 |

> **延伸价值**：有了美籍 LLC + EIN + Mercury，**Apple Developer / Google Play Developer 可用公司名义申请**，品牌更正规；**OpenAI 启动额度等创始团队扶持计划**也可尝试申请。

---

## 四、nobepay / depay 单订阅场景实测复盘（存档保留）

> 以下内容源自 2023-04 实测 ChatGPT Plus 订阅，适用于**「仅需单一低频订阅、不想折腾主体」**的个人用户。

### 费用结构对比（再版）

| 项目 | nobepay | depay |
| --- | --- | --- |
| 开卡成本 | 1U | 免费 |
| 充值服务费 | 3% | 1.35% |
| 月租 | 免 | 1U/月 |
| 适用判据 | **单平台小额订阅更划算** | **月消费 > 60U 更划算** |

### 实测费用拆解（nobepay 路径）

| 步骤 | 金额 | 备注 |
| --- | --- | --- |
| 欧易买 36 USDT | 248.05 CNY | 触发实名，建议三级认证全做，否则冻结 7 天 |
| 欧易提币手续费 | 1 USDT | 固定费 |
| nobepay 入金费 2% | ~0.7 USDT | 到账 34.3 USDT |
| 开卡费 | 1 USDT | 卡段 556766(≥30U) |
| 存卡 30U 扣 3% | ~0.9 USDT | 单笔 3% 服务费 |
| ChatGPT Plus 扣款 | 20 USDT | $20/月 |
| **合计消耗** | **~23.6 USDT ≈ 163 CNY** | 剩余 12.4 USDT 留存账户，**不可提现仅可消费** |
| **次月续费预估** | **21-22 USDT ≈ 144-152 CNY** | 省去开卡费，受汇率波动 ±1 USDT |

### 关键边界与避坑

- **USDT 入金后不可提现**，必须按需充值  
- **卡段选择**：556766 起充 30U 稳妥；531847 起充 10U 但反馈易被拒、需重开  
- **账单地址**：用美国地址生成器生成，**选免税州(OR/AK/DE/MT/NH)**，**与节点地区一致**  
- **订阅失败多因节点不稳**，换优质线路重试；连续被拒暂停 24 小时再试  
- **depay 卡转让基本不可行**（绑定实名信息）  
- **虚拟卡通用风控逻辑**可对照 [[etsy-registration-resource-and-workflow]]、[[etsy-newbie-entry-and-local-account-loop]]

---

## 五、选型决策树（按业务阶段）

```text
START
├─ 仅个人订阅 ChatGPT Plus / Midjourney / Notion 等单一服务
│   └─ 月支出 < $30 → nobepay（最省心、免月租）
│   └─ 月支出 > $60 → depay（充值费低、月租可摊薄）
│
├─ 团队协作/多服务并发/需隔离风控/广告投放/企业采购
│   └─ 有精力注册美籍 LLC（1-2 周） → Mercury 方案（上限最高、可回流、可绑支付宝）
│   └─ 暂无精力/预算 → 先用 nobepay/depay 过渡，同步启动 LLC 注册
│
└─ 需要合规收款（Stripe/Paddle/Lemon Squeezy）+ 资金回流
    └─ 必选 Mercury + Wise + Kraken 闭环（唯一实测全链路合规可落地）
```

---

## 六、风险提示与合规红线

| 风险点 | 影响 | 缓解措施 |
| --- | --- | --- |
| **虚假身份开户** | Mercury/Stripe/Wise 封号、资金冻结、法律追责 | **务必如实填写护照/驾照，配合真实地址公证** |
| **USDT 入金不可逆** | nobepay/depay 余额仅能消费、无法提现 | 严格按需充值，大额资金走 Mercury+Wise 合规通道 |
| **节点/指纹污染导致拒付** | 订阅失败、账号风控 | 使用**干净住宅 IP**，账单地址与节点地区一致，配合 [[fingerprint-browser-multi-account-isolation]] 环境隔离 |
| **政策突变(如 Mercury 关闭中国用户通道)** | 现有卡失效、无法开新卡 | **保留备选方案**：Wise 企业卡、Airwallex、Payoneer 虚拟卡，**多通道并行** |
| **汇率/手续费隐性损耗** | 长期累计成本显著 | 定期对比 [[outbound-payment-infrastructure-playbook]] 中各通道实时费率，**大额走 Kraken SEPA→Wise** |
| **税务合规** | 美国 LLC 需年报+报税(即使零申报)，国内可能涉及 CRS | Firstbase 含报税工具，**或自聘 CPA**，切勿裸奔 |

---

## 七、交叉引用与延伸阅读

| 页面 | 关联点 |
| --- | --- |
| [[outbound-payment-infrastructure-playbook]] | 完整的「美籍 LLC→Mercury→Stripe→Wise/Kraken→国内」基建 SOP 与费用对比 |
| [[fingerprint-browser-multi-account-isolation]] | 多账号环境隔离，防止虚拟卡支付时的指纹关联风控 |
| [[etsy-registration-resource-and-workflow]] | Etsy 注册中付款卡、IP 环境、风控的通用逻辑，可类比迁移 |
| [[etsy-newbie-entry-and-local-account-loop]] | 虚拟卡在平台风控中的位置与实操边界 |
| [[saas-tool-account-proxy-monetization-playbook]] | SaaS 工具账号共享/代充业务中的虚拟卡应用场景 |
| [[midjourney-shared-account-monetization-playbook]] | Midjourney 共享账号变现中的虚拟卡采购与风控对抗 |
| [[chatgpt-plus-registration-archive]] | ChatGPT Plus 订阅全链路（含科学上网、账号注册、Plus 订阅、API Key） |
| [[google-cash-project-feishu-archive]] | Wise/Kraken 实操细节与静水流深海外项目体系 |
| [[overseas-projects-3-articles-source-archive]] | 英文工具站、Wise 套利、联盟营销等海外项目的资金回流实证 |

---

## 八、更新日志

| 日期 | 版本 | 变更摘要 |
| --- | --- | --- |
| 2023-04-10 | v1.0 | nobepay/depay 单订阅对比首版 |
| 2026-11-09 | v2.0 | **重大重构**：引入 Mercury 无限虚拟卡实测细节、Firstbase 落地美籍 LLC 全流程、Stripe/Wise/Kraken 合规回流闭环、支付宝免手续费额度、OpenAI/Google 支付失败率归零等核心实证，完善三方对照表与决策树 |

---

> **一句话总结**：**探索期用 nobepay/depay 低成本验证；规模期必上 Mercury+美籍主体，解决「开卡管控、支付成功率、资金回流、合规身份」四大核心痛点，构建可长期复用的出海金融基建。**

## 来源

- [20230912_55_derep](../sources/20230912_55_derep.md)
