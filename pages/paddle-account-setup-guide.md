---
title: Paddle 账号从注册到通过审核的保姆级图文教程
description: 面向独立开发者出海收款的 Paddle 账号完整开通指南：域名准备清单、注册细节避坑、域名所有权验证 DNS 配置、被拒申诉邮件模板、Onfido
  身份核验实操要点，助你一周内拿下收款权限。
category: agent-engineering
tags:
- Paddle
- 出海收款
- 独立开发者
- SaaS变现
- 域名验证
- Onfido实名认证
- 支付基建
date: 2024-01-15
updated: '2026-11-30'
---

## 概览

出海做正向收费的工具产品，迟早要接支付。无论做订阅还是单次售卖，都得让用户能顺利付款。海外支付渠道里，比较常见的有 Lemon Squeezy、Paddle、Stripe。官网分别是：

- Lemon Squeezy：https://www.lemonsqueezy.com/
- Paddle：https://paddle.com
- Stripe：https://stripe.com

这三家里，Stripe 的门槛最高，基本要求有香港或海外公司资质。如果综合看申请成本和接入难度，**Paddle 更值得优先考虑**。本教程将完整流程拆解为三个阶段：**域名验证 → 商业信息验证 → 身份验证**，配合实操截图与申诉模板，助你一周内拿下收款权限。

> 关联阅读：[[outbound-payment-infrastructure-playbook]] 系统梳理 Paddle 作为独立开发者/小团队出海收款低门槛首选渠道的完整开通流程，覆盖域名验证、商业信息验证、身份验证三阶段审核全链路。

---

## 一、域名验证（Domain Verification）

### 官网最低标准清单

注册 Paddle 之前，先把官网打磨一下。审核人员会重点看这些页面：

| 页面 | 核心要求 |
|------|----------|
| **全站 HTTPS** | 必须支持 HTTPS 访问 |
| **首页** | 清楚看出产品是 SaaS 定位，包含使用场景、核心功能、FAQ、客服联系邮箱 |
| **Pricing Plan** | 写明订阅价格或套餐 |
| **Privacy Policy** | 必备合规页面 |
| **Terms Of Service** | 必备，建议包含 Payments & Refund Policy 段落 |

> 避坑指南：如果现在网站还比较简陋，**不建议闭门造车**，直接拆解同行竞品的内容结构，先照着搭。等申请下来了，再慢慢改成自己的。

### 注册账号三个避坑细节

1. **注册邮箱前缀**：最好用护照上的名字拼音，方便最后一步身份核验；
2. **User Setting 填写**：Last Name、First Name 也要填护照拼音；
3. **注册类型**：选“独立开发者”，邮编填 `000000`，地址可以填中国（这里随意写没关系）。

### 提交域名审核

注册完成后，打开 Request Domain Approval 页面：  
https://vendors.paddle.com/request-domain-approval

把域名提交上去，然后等邮件通知。

### DNS 配置验证域名所有权

如果收到验证域名所有权的邮件，就去域名服务商处配置 DNS：

- **类型**：TXT
- **Value**：填邮件里提供的 code

配置完成后继续等邮件，直到进入审批流程。

### 被拒申诉邮件模板

被拒也别灰心，这很常见。常见提示：`There was a problem enabling Paddle checkouts on your domain`。

这时候可以回复邮件，参考模板如下：

```
Dear Paddle Verification Team,

Thanks for your reply.

We run a SaaS business and strictly follow the Paddle Terms and Conditions.

[Brand Name] ([website].com) is an online SaaS tool for [specific business scenario].

Could you clarify which part does not comply? Also, please advise what improvements are needed so that we can apply for a recheck.

Many thanks,
[Brand Name] Team
```

一般过 1-2 天，就会收到 `Domain has been approved` 和 `Domain Ownership Verified` 两封邮件。

---

## 二、商业信息验证 & 身份验证（Business Verification & Identity Verification）

紧接着还会来第三封邮件，标题一般是：**Action Required: Paddle identity verification checks**。

邮件里会说，Paddle 委托第三方服务 **Onfido** 来核验你的商业信息和个人身份，你需要：

1. 点击 Onfido 发来的链接；
2. 填写姓名、出生日期等个人资料；
3. **拍摄护照或驾驶证并上传**；
4. 配合平台自拍。

### 证件上传要点

- **拍原始文件**，别用扫描件；
- 同时确认你的证件属于 Onfido 支持范围（护照、驾驶证均可）。

### 自拍要点

- 摘掉眼镜；
- 选光线充足的房间；
- 站在素净背景前；
- 把脸完整露出来；
- 摘掉帽子或围巾。

> 核心提示：**护照一定要提前准备好**，点击链接按指引走就行。

### 审核结果处理

- 如果审核顺利，你会收到通过邮件；
- 如果被卡住了，直接回复邮件补充证明身份；
- 最终等来 **Paddle Account Request (Approved)** 这封邮件，就代表大功告成。

---

## 三、时间周期与后续建议

| 阶段 | 预估耗时 | 关键动作 |
|------|----------|----------|
| 域名准备 + 注册 | 0.5-1 天 | 补齐 5 个必备页面、按护照拼音注册 |
| 域名验证 + DNS | 1-2 天 | 提交域名、配置 TXT 记录、如被拒用模板申诉 |
| Onfido 身份核验 | 1-3 天 | 上传护照原件照片 + 标准自拍 |
| **全流程合计** | **约 1 周** | 拿到 Approved 邮件即可接入收款 |

### 后续动作建议

1. **尽快接入 SDK / Checkout**：拿到权限后第一时间在官网接入 Paddle Checkout 或 Billing API，跑通一笔真实交易，巩固账号信誉；
2. **同步完善退款政策**：在 Terms Of Service 里把退款流程、周期写清楚，降低后续争议率；
3. **关联虚拟卡支付**：如需给海外供应商付款，可参考 [[virtual-card-payment-cost-comparison]] 选择 Mercury、Wise、Firstbase 等虚拟卡方案完成资金闭环；
4. **建立合规归档**：把域名验证邮件、Onfido 通过截图、Approved 邮件归档留存，便于后续申诉或审计。

---

## 四、常见踩坑速查表

| 症状 | 可能原因 | 解决动作 |
|------|----------|----------|
| 域名长时间不通过 | 官网缺页面、非 HTTPS、内容像导流站 | 补齐清单 5 页、强制 HTTPS、去营销感 |
| 收到拒信但无具体原因 | 审核人员模板回复 | 用标准申诉模板追问具体不合规点 + 承诺整改 |
| Onfido 证件被拒 | 扫描件/翻拍件/证件过期/不在支持列表 | 重拍原件彩色照、确认证件类型在支持范围 |
| 自拍反复不过 | 戴眼镜、背景杂乱、光线不足、遮挡五官 | 按 2.2 标准重拍，必要时换白天自然光 |
| 账号突然被冻结 | 交易异常、退款率高、未按承诺发货 | 先在 Dashboard 看风控提示、准备发货凭证、回复邮件申诉 |

---

## 五、延伸阅读与工具链

- [[outbound-payment-infrastructure-playbook]] —— Paddle 全流程开通与 Stripe、Lemon Squeezy 横向对比
- [[virtual-card-payment-cost-comparison]] —— Mercury / Wise / Firstbase / nobepay 等虚拟卡横评，解决出海付款端
- [[independent-site-operating-models-playbook]] —— 独立站八大运营模式，帮你把收款权限转化为真实 GMV
- [[cross-border-ecommerce-chatgpt-prompt-playbook]] —— 用 ChatGPT 批量生成合规的 Terms、Privacy、Refund Policy 文案
- [[search-quotient-framework]] —— 以搜索词为抓手做 SEO，让官网在审核前就有自然流量证据

---

> **一句话心法**：把官网当「合规样板间」装修一次、按护照拼音实名注册、被拒就用标准模板追问、护照自拍一次过——**一周拿下 Paddle，不再为收款发愁。**

## 来源

- [20240109_32_derep](../sources/20240109_32_derep.md)
