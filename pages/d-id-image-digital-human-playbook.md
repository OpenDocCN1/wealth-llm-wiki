---
title: D-ID 图片数字人视频全流程制作手册
description: 从 Midjourney 生成高清人像、D-ID 零成本/低成本账号体系（无限邮箱白嫖、淘宝代开会员）、音频搬运与视频生成、剪映去水印提字幕的完整
  SOP，覆盖语录/书单/带货等跨赛道批量应用。
category: agent-engineering
tags:
- D-ID
- 图片数字人
- Midjourney
- AI视频制作
- 剪映
- 批量生产
- 内容变现
- 语录赛道
- 书单带货
- 零成本起号
date: 2025-01-15
updated: '2026-11-16'
---

## 核心定位与适用场景

本手册沉淀「一张图 → 一条片」的图片数字人视频全链路 SOP，核心优势在于 **单条产出 3-10 分钟、零真人出镜、可跨赛道批量复制**。适用于：
- **语录/书单/国学/情感** 等文本驱动型短视频起号
- **带货口播**（自录音频 + 数字人形象）低成本测品
- **矩阵号批量运营**：单人可日产 50-100 条，配合 [[douyin-monetization-models-map]] 中的「图文二创带货」与「直播切片授权带货」双模型放大
- **私域引流前置**：视频号原「展示功能」虽已关闭，但账号权重做起后仍可挂车带货、导流 👸号，参考 [[wechat-channels-nostalgia-account-cold-start]] 怀旧号冷启动与 [[video-account-daily-update-hotspot-growth]] 视频号日更打法

> ⚠️ **平台红利窗口提示**：视频号「展示功能」入口已关闭（文中截图为历史状态），新号无法再享「关注视频号自动关注 👸号」的被动涨粉红利；但账号跑通后的带货、广告分成、私域导流路径不受影响。

---

## 完整制作流水线（四阶段）

```mermaid
flowchart LR
    A[Midjourney<br/>高清人像生成] --> B[D-ID<br/>图片驱动合成视频]
    C[音频素材库<br/>搬运/自录/TTS] --> B
    B --> D[剪映<br/>去水印+提字幕+包装]
    D --> E[多平台分发<br/>抖音/视频号/快手/小红书]
```

### 第一阶段：Midjourney 生成高清数字人形象

| 关键动作 | 参数/技巧 | 备选方案 |
|----------|-----------|----------|
| **人像 Prompt 组装** | 摄影写法：`portrait of [角色描述], 85mm lens, f/1.8, soft lighting, 8k, hyperrealistic --ar 9:16 --v 6.0 --style raw` | 使用 [[midjourney-commercial-product-prompting]] 中的「摄影写法/工艺品写法」双公式与精选摄影师/渲染软件/材质清单 |
| **角色一致性** | `--cref` (Character Reference) + `--cw 100` 锁定面部特征；或训练 LoRA（见 [[stable-diffusion-lora-finetuning-playbook]]） | 白板起号可直接用 MJ 单张出图，不追求多条视频同一角色 |
| **高清放大** | MJ 内置 Upscale（Subtle/Creative） → 再用 Topaz/CodeFormer 修复细节 | 国内替代：[[ai-art-inspiration-tool-directory]] 收录的「搞定设计」「无界 AI」等可直接出高清人像 |
| **避坑点** | 仅支持**人物类图片**；风景/物品/卡通非人脸无法在 D-ID 驱动 | 若需卡通/动漫风，改用 [[ct8-crazytalk-quote-video-playbook]] 的 CrazyTalk8 或 [[shunxi-quanyuzhou-ai-video-playbook]] Stable Diffusion 动漫转视频工作流 |

> 🔗 关联页面：[[midjourney-operation-manual]]（基础操作与参数命令体系）、[[ai-ecommerce-mj-model-production]]（电商主图级换装合成管线）、[[baiyi-mj-style-atlas-feishu-archive]]（白翼撒旦风格图鉴合集，可视化风格对照）

---

### 第二阶段：D-ID 账号体系与视频合成

#### 零成本「无限邮箱白嫖」方案
```
1. 准备一个主邮箱（Gmail/Outlook/自建域名邮箱）
2. 利用「无限邮/别名」特性：`username+1@gmail.com` `username+2@gmail.com` …
3. 每个别名注册一个 D-ID 体验账号 → 约 10 条免费视频额度
4. 用完即弃，换别名重新注册
```
- **访问加速**：D-ID 为海外服务，需「开魔法」或部署在海外节点的浏览器隔离环境（参考 [[fingerprint-browser-multi-account-isolation]] 多账号隔离方案）
- **批量管理**：配合 [[rpa-chatgpt-content-automation-training-camp-case]] 中的 RPA 自动化注册/登录/提交/下载全流程

#### 低成本「淘宝代开会员」方案（推荐长期玩家）
| 步骤 | 操作要点 | 成本 |
|------|----------|------|
| 1. 找服务商代开最低档会员 | 提供支付链接，**严禁绑定自己银行卡**（无密支付极快） | ~38 元 |
| 2. 服务商绑定其卡开通基础权限 | 账号内仍挂着服务商卡 | — |
| 3. **自己手动点升级** → 直接开通最高级权限 | 利用残留支付卡免密扣款，拿下 ~100+ 视频/月额度 | 省去数千元官方订阅费 |
| 4. 多囤几个账号轮换 | 规避单账号额度/风控上限 | 长期可用 |

> ⚠️ **风控纪律**：同一设备/IP 批量登录极易关联封号，**必须**使用指纹浏览器 + 住宅代理 IP 隔离（见 [[proxy-ip-types-and-selection]] 选型纪律与 [[fingerprint-browser-multi-account-isolation]] 实操对照表）。

#### D-ID 合成操作 SOP
1. 登录 → 网页翻译（推荐「火山翻译」插件） → **Create Video**
2. 上传 MJ 生成的**竖版 9:16 高清人像**（仅支持人脸）
3. 点击右上角 **Add Audio** → 两种上传方式：
   - **直接拖入视频文件**（MP4/MOV）：D-ID 自动提取音轨，**省去单独提取音频步骤**
   - 上传纯音频（MP3/WAV）：自录/TTS/搬运后转码
4. 点击 **Generate Video** → 约 1 分钟出片 → 下载（自带 D-ID 水印 Logo）

---

### 第三阶段：音频素材获取与合规策略

| 来源 | 适用场景 | 获取方式 | 合规处理 |
|------|----------|----------|----------|
| **抖音/快手/视频号热门语录音频** | 语录/书单/情感赛道 | 小程序/网页端「去水印下载」→ 直接拖入 D-ID | **二创去重**：变调±2 半音、变速 0.95/1.05、混入环境音、切片重组 |
| **自录/找配音员** | 带货口播/知识付费/个人 IP | 手机录音/专业麦克风/[[ai-voice-tts-tool-project-playbook]] TTS 工具站 | 原创音频无版权风险，建议备案存证 |
| **公共领域/CC0 素材** | 古诗词/经典语录/白噪 | LibriVox、公共领域有声书、自建素材库 | 确认版权状态，保留来源日志 |

> 🔗 工具链关联：[[batch-video-production-tool-capabilities]]（批量提取音频/字幕/改尺寸）、[[short-drama-editing-viral-replication-sop]]（爆款音频字幕逻辑复刻）、[[ai-singing-voice-cloning-tutorial]]（声音克隆定制专属音色）

---

### 第四阶段：剪映去水印、提字幕、成片包装

#### 去水印（D-ID Logo）三种实操路径
| 方法 | 适用条件 | 耗时 | 痕迹 |
|------|----------|------|------|
| **剪映「智能抠图/遮挡」+ 贴纸/画笔遮盖** | Logo 位置固定（右下角） | ~30 秒/条 | 无画质损耗 |
| **画幅裁剪/缩放** | 允许损失边缘画面 | ~10 秒/条 | 画面缩小、构图变化 |
| **AI 视频修复（Runway Gen-1/Topaz/代码脚本）** | 批量百条以上 | 需部署/付费 | 效果最自然 |

> 推荐新手用**剪映遮盖法**：导入视频 → 画面比例锁定 9:16 → 贴纸/素材库找纯色块/装饰贴纸盖住 Logo → 关键帧跟随（如 Logo 固定则无需关键帧）。

#### 一键提字幕 + 样式标准化
1. 剪映 → **文字 → 识别字幕** → 自动生成时间轴字幕
2. **批量样式预设**：字体（推荐「霞鹜文楷」/「站酷快乐体」免费商用）、字号、描边、阴影、位置（安全区内）保存为「我的字幕模板」
3. **关键词高亮**：用「文本编辑 → 选中关键词 → 单独设置颜色/放大」强化完播率
4. **导出设置**：1080P/30fps/码率 8-12 Mbps → 直接发布或入素材库

#### 成片包装清单（提升完播与转化）
- **前 3 秒钩子**：字幕放大动画 + 音效/闪白/特效（参考 [[short-drama-editing-viral-replication-sop]] 开头黄金 3 秒 SOP）
- **进度条/集数标识**：如「语录 1/50」激励连刷
- **引导组件**：评论区置顶/主页挂链/视频号小黄车/👸号名片
- **去重叠加**（矩阵号必做）：镜像翻转、滤镜微调、噪点、调速 ±2%、插入 0.5s 纯色帧——见 [[short-video-recut-dedup-playbook]] 七步去重细节

---

## 跨赛道批量应用矩阵

| 赛道 | 形象风格 | 音频来源 | 变现路径 | 实操参考页 |
|------|----------|----------|----------|------------|
| **国学/语录/书单** | 老者/小和尚/国风仕女 | 搬运热门语录/自录朗读 | 视频号带货（书/茶/文创）、👸号导流卖课、小程序测一测 | [[ct8-crazytalk-quote-video-playbook]]、[[douyin-silver-haired-booklist-playbook]] |
| **情感/心理/励志** | 温柔女性/治愈男性/动漫角色 | 搬运情感电台/自录文案 | 咨询导流、心理测试小程序、书单带货 | [[xiaohongshu-money-healing-case-study]]、[[silver-hair-paid-content-market]] |
| **知识付费/个人 IP** | 真人克隆/专业形象 | 自录课程音频 | 课程销售、社群会员、1v1 咨询 | [[ai-digital-human-cost-collapse-and-content-ceiling]]「1:1 定制」节、[[high-ticket-education-conversion-assets]] |
| **电商带货/好物分享** | 真人/模特/场景化形象 | 自录带货话术/[[douyin-sales-script-chatgpt-batch-playbook]] 批量生成 | 视频号/抖音/快手小黄车、精选联盟 CPS | [[douyin-graphic-secondary-creation-ecommerce-playbook]]、[[video-account-mixing-editing-launch-guide]] |
| **本地生活/同城引流** | 本地真人/店主形象 | 自录店铺介绍/客户见证 | 团购券核销、私域成交、商家代运营 | [[local-commercial-property-leasing-playbook]]、[[physical-store-local-short-video-playbook]] |

> 💡 **批量化决策模型**：单账号日更 3-5 条 → 3-5 个账号组矩阵 → 用 [[matrix-content-platform-seeding-selection]]「围绕产品做内容 → 全平台铺量 → 择优深耕」纪律放大；账号隔离环境复用 [[fingerprint-browser-multi-account-isolation]] 与 [[wechat-account-farm-isolation]] 方案。

---

## 成本与效率测算（单条视频）

| 环节 | 零成本方案 | 低成本方案 | 进阶方案 | 备注 |
|------|------------|------------|----------|------|
| **人像生成** | MJ 共享号/国内免费替代 | MJ 标准会员 $30/月 | MJ 专业会员 $60/月 + LoRA 训练 | 单张图可复用 N 条视频 |
| **D-ID 合成** | 无限邮箱白嫖（~10 条/号） | 淘宝代开会员 38 元/号（100+ 条） | 官方 Pro $49/月（200 条） | 白嫖需算人工注册成本 |
| **音频获取** | 搬运/免费 TTS | 付费 TTS/配音平台 | 专业配音/声音克隆 | 版权风险自控 |
| **剪映处理** | 免费版（含识别字幕） | 专业版会员 | 批量脚本/Remotion 代码化 | 熟练后 3-5 分钟/条 |
| **账号环境** | 实体机+4G/热点 | 指纹浏览器+住宅代理 | 云手机/物理机阵列 | 见 [[proxy-ip-types-and-selection]] 选型纪律 |
| **综合单条成本** | **~0.5-1 元**（含人工折算） | **~1-2 元** | **~3-5 元** | 规模化后边际成本趋近 0 |

> 📊 **对标参照**：[[ct8-crazytalk-quote-video-playbook]] 单条 10-15 分钟产出、月涨粉 10w+；[[ai-digital-human-cost-collapse-and-content-ceiling]] 记录「成片成本压到每分钟两元以内」、数字人直播入门档位约 1 小时素材。

---

## 常见问题与避坑清单

| 问题 | 根因 | 解决方案 |
|------|------|----------|
| **D-ID 生成嘴型对不上/表情僵硬** | 源图非正脸/光影复杂/音频语速过快 | MJ 提示词加 `front face, looking at camera, even lighting`；音频预处理：语速 1.0x、去静音、归一化响度 |
| **视频号/抖音判搬运/限流** | 纯搬运音频+通用模板/去重不彻底 | 1) 音频二创（变调/变速/混音） 2) 画面叠加唯一标识（水印/贴纸/进度条） 3) 矩阵号错峰发布/不同 IP/不同设备指纹 |
| **账号批量注册被风控** | 设备指纹/IP/邮箱域名关联 | 指纹浏览器配置文件隔离 + 静态住宅代理（每账号独享 IP）+ 域名邮箱/主流大厂邮箱别名 |
| **剪映识别字幕准确率低** | 音频底噪/方言/语速极快 | 前置降噪（Au/剪映降噪）、切分短句、人工校对关键词、训练专属声模（[[ai-singing-voice-cloning-tutorial]]） |
| **跨平台分发压缩画质** | 平台二次转码 | 导出 1080P 高码率（12-15 Mbps）、H.264 High Profile、关键帧间隔 2s、色域 Rec.709 |
| **带货转化低** | 选品/话术/人设不匹配 | 用 [[douyin-book-short-video-paid-traffic-playbook]]「选品四法三避坑」+ [[xiaohongshu-ecommerce-conversion-copywriting]]「3 分钟填空法」标准化话术 |

---

## 进阶演进路线图

```mermaid
graph TD
    A[单人单号跑通 SOP] --> B[矩阵号批量化<br/>RPA/Remotion 自动化]
    B --> C[音频/人像/文案 模块化素材库]
    C --> D[私域沉淀+多元变现<br/>带货/广告/课程/咨询]
    D --> E[团队化/代运营输出<br/>标准化交付体系]
    
    A --> F[技术迭代<br/>换脸/声音克隆/实时驱动]
    F --> G[1:1 真人数字人定制<br/>高客单 ToB 服务]
```

| 阶段 | 核心动作 | 关键指标 | 参考实证 |
|------|----------|----------|----------|
| **0→1 单号验证** | 手工跑通全流程、日更 3 条、连发 14 天 | 单条完播率>30%、涨粉>100/条、0 违规 | [[video-account-short-video-2day-50k-case]] 两天 5 万播极速冷启动 |
| **1→10 矩阵放大** | 5-10 号轮换、RPA 批量合成/发布、素材库标准化 | 日产 50-100 条、账号存活率>80%、月 GMV/广收益破万 | [[douyin-live-clip-authorization-ecommerce-playbook]] 万号矩阵月 GMV 千万级 |
| **10→100 团队/产品化** | 素材/话术/账号/环境「四库」产品化、SOP 文档化、招人/代运营 | 单人效能>30 万/月、交付标准化、可复制培训新人 | [[content-operation-team-management-system]] 15 人团队年变现 1000 万+ |

---

## 合规与长期主义边界

1. **版权合规**：
   - 音频优先**自录/授权/CC0**；搬运必做实质性二创（变调/变速/混音/重新剪辑）
   - 人像用 MJ 生成（商用权随会员归属）或自有肖像/授权素材，**严禁用明星/网红/私人照片**
   - 字体/贴纸/音效/转场素材使用**免费商用/自购授权**库

2. **平台规则红线**：
   - **虚假人设/冒充专家/医疗承诺** → 封号+法律风险（参考 [[wechat-content-compliance-and-niche-selection]] 七类绝对禁区）
   - **AI 生成内容标注**：抖音/视频号/小红书均要求显性标识「AI 生成」，发布页勾选或文案声明
   - **营销号判定**：单一带货/硬广/诱导分享 → 限流；需「内容价值+人设信任+柔性转化」三位一体

3. **可持续护城河**：
   - **素材库护城河**：自建「高转化音频/高完播人像/高点击封面/高转化话术」四库，持续复盘迭代（见 [[content-factory-rpa-ai-playbook]]「巨量算数选品法」与「抖音 SEO 下拉词套娃」）
   - **私域资产沉淀**：公域流量→🛰️/👸号/社群/小程序，建立「信任-复购-裂变」飞轮（参考 [[private-domain-3plus1-co-progression-closing-method]]、[[friends-circle-auto-conversion-system]]）
   - **技术迭代跟进**：关注 HeyGen/即梦/可灵/Runway Gen-3 等新工具，在「成本/效果/合规」三角中动态调整技术栈

---

## 快速启动检查清单（新手 Day 0-3）

- [ ] 注册/准备 Midjourney 账号（或确定国内替代工具）
- [ ] 跑通 1 张人像 → D-ID 合成 → 剪映去水印提字幕 → 发布全流程
- [ ] 搭建 1 个指纹浏览器环境 + 1 个住宅代理 IP 测试 D-ID 登录
- [ ] 收集 10 条目标赛道爆款音频（去水印下载 → 变调变速去重）
- [ ] 建立剪映「字幕模板/贴纸遮盖/导出预设」三件套
- [ ] 选定 1 个赛道，产出 3 条测试片，不同账号/不同时段发布，记录数据
- [ ] 复盘：完播率、互动率、涨粉、违规情况 → 决定是否放大/调整赛道

---

## 关键页面交叉引用速查

| 维度 | 核心页面 | 备注 |
|------|----------|------|
| **人像生成** | [[midjourney-operation-manual]]、[[midjourney-commercial-product-prompting]]、[[ai-ecommerce-mj-model-production]]、[[baiyi-mj-style-atlas-feishu-archive]] | Prompt 公式、风格图鉴、电商级换装 |
| **数字人合成** | [[ai-digital-human-cost-collapse-and-content-ceiling]]、[[ct8-crazytalk-quote-video-playbook]]、[[digital-human-live-streaming-application-assessment]] | D-ID/HeyGen/CT8/直播级对比 |
| **音频工程** | [[ai-voice-tts-tool-project-playbook]]、[[ai-singing-voice-cloning-tutorial]]、[[batch-video-production-tool-capabilities]] | TTS/克隆/批量提取 |
| **视频后期** | [[short-video-recut-dedup-playbook]]、[[davinci-jianying-rpa-mixing-pipeline]]、[[short-drama-editing-viral-replication-sop]] | 去重/剪映/达芬奇/爆款复刻 |
| **账号环境** | [[fingerprint-browser-multi-account-isolation]]、[[proxy-ip-types-and-selection]]、[[wechat-account-farm-isolation]] | 多号隔离/代理选型/风控纪律 |
| **分发变现** | [[matrix-content-platform-seeding-selection]]、[[douyin-monetization-models-map]]、[[video-account-mixing-editing-launch-guide]]、[[private-domain-3plus1-co-progression-closing-method]] | 矩阵纪律/变现图谱/私域闭环 |
| **合规边界** | [[wechat-content-compliance-and-niche-selection]]、[[xiaohongshu-traffic-diagnosis-playbook]]、[[cross-language-content-migration-originality]] | 禁区/限流自测/版权演进 |

---

> 📌 **本手册迭代日志**：
> - v1.0 (2025-01-15) 初版：固化郭耀天实操 SOP，补全账号体系、音频合规、剪映细节、跨赛道矩阵与成本测算
> - 后续将跟进：HeyGen/即梦/可灵等新工具对标测评、Remotion 代码化流水线沉淀（参考 [[codex-remotion-video-pipeline]]）、真人 1:1 数字人定制交付标准化（参考 [[custom-software-fde-delivery]] FDE 交付规范）

## 来源

- [20230711_095_derep](../sources/20230711_095_derep.md)
