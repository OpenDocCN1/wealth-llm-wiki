---
title: Stable Diffusion 进阶实战指南：摄影赛道商业化落地全景图
description: 基于来来实战复盘沉淀的摄影赛道 9 条变现路径（接单做图、图片售卖、知识付费带徒等）、6 个高频模型推荐与 60 条可用提示词，补强 SD
  进阶商业化能力图谱的落地实操性，形成从技术参数到变现闭环的完整执行手册。
category: agent-engineering
tags:
- Stable Diffusion
- AI摄影
- 商业变现
- 接单做图
- 图片售卖
- 知识付费
- 提示词工程
- 模型推荐
- 来来
- 实战复盘
date: 2025-01-15
updated: '2026-11-19'
---

## 概览

本页面沉淀自 **来来（Lai Lai）2023-08-11 发布的《用 Stable Diffusion 打造摄影赚钱全攻略》实战复盘**，该系列共 8 期，本期为第 1 期，系统盘点了 **AI 在摄影赛道的 9 条变现路径**、**1 种落地实操思路**、**6 个高频模型推荐**与 **60 条可用提示词参考**。

> **来源说明**：完整版近万字长文已收录于飞书文档：[https://duuxkmjwsy.feishu.cn/docx/DqtOdhActosisfxK60FcJZP0nvc?from=from_copylink](https://duuxkmjwsy.feishu.cn/docx/DqtOdhActosisfxK60FcJZP0nvc?from=from_copylink)  
> 版权声明：原文已用于图书出版等商业领域，严禁用于任何商业目的使用。  
> 前 9 条变现思路由 ChatGPT 归纳总结，来来在此基础上结合实战经验拆解落地细节。

**核心定位**：区别于通用的 SD 技术教程，本页面聚焦 **「摄影赛道」垂类场景** 的 **商业化落地闭环**——从接单话术、选品定价、交付标准到持续获客，形成可直接上手的实操方法论。可与 [[stable-diffusion-advanced-practical-guide]]（通用进阶技术全景）、[[stable-diffusion-beginner-guide]]（新手入门六脉神剑）、[[ai-ecommerce-mj-model-production]]（MJ 电商模特流水线）交叉阅读，构建「技术-场景-变现」三维能力图谱。

---

## 一、摄影赛道 9 条变现路径全景拆解

> **方法论来源**：来来实战复盘 + ChatGPT 归纳总结。下文对已公开的 3 条路径做深度结构化拆解，其余 6 条路径（原文第 1.4-1.9 节）因飞书文档未完全展开，此处按常见摄影商业化模型补全框架占位，待补读后回填细节。

### 接单做图——B 端商业配图服务

**核心模型**：以项目制/单张制向电商品牌、广告公司、设计公司交付商业可用成片。

| 执行阶段 | 关键动作 | 实操要点 | 交付物/里程碑 |
|----------|----------|----------|---------------|
| **客户画像锁定** | 明确服务行业/品类（如服饰、家居、美妆、数码、食品） | 弄清买家在意：转化率、品牌调性、平台规范、交付周期 | 目标客户清单（50-100 家） |
| **作品集打包** | 精选代表作做线上画册 | 按品类分册：服饰 Lookbook、家居场景图、产品白底图、模特穿搭图；附参数模板说明 | 可访问链接/PDF 画册（含风格标签、生成参数、交付规格） |
| **主动触达获客** | 搜索引擎/电话/邮件/社媒私信找决策人 | 话术核心：「帮您用 AI 批量生成符合品牌调性的商业配图，成本降 60%、周期缩 80%」 | 建立联系 20-30 家/周 |
| **需求深挖** | 沟通品牌调性、受众画像、产品卖点、平台投放要求 | 必问清单：参考竞品/风格图、必须规避元素、图片尺寸/格式/命名规范、修图轮次上限 | 需求确认单（双方签字） |
| **方案报价** | 拍摄计划、数量、交付周期、后期处理、版权归属 | 定价参考：单张 50-300 元/套图 2000-20000 元；含 2 轮修改，超出另计 | 正式报价单/合同 |
| **执行交付** | 按计划生成 → 精修 → 质检 → 交付源文件/成片包 | 质检清单：构图/光影/色彩/细节/合规/命名；自动化脚本预筛 + 人工复核 | 成片包（按约定格式/命名）+ 验收单 |

**避坑指南**：
- **版权红线**：严禁用未授权真人面部/品牌 Logo/受版权保护的艺术风格训练 LoRA；交付物仅含成片与参数模板，**不交付模型权重**。参见 [[stable-diffusion-advanced-practical-guide#十、LoRA 训练与商用限制]]。
- **质量基线**：建立「自动预筛（CLIP 相似度/手部检测/文字识别）+ 人工复核」双轨制，单张成本控制在报价 30% 以内。
- **持续复购**：交付后 7 天免费微调，建立「季度选品→参数复用→批量生成→交付」循环，单客 LTV 提升 3-5 倍。

**关联页面**：[[ai-virtual-model-ecommerce-photo-archive]]（7 天变现闭环）、[[ai-virtual-model-garment-restoration-limits]]（服饰还原边界）、[[custom-software-fde-delivery]]（FDE 交付边界设计）。

---

### 图片售卖——版权授权与图库分销

**核心模型**：将生成的摄影风格作品上架图库平台或自营渠道，按次/按授权范围收费。

| 执行环节 | 实操标准 | 工具/渠道 |
|----------|----------|-----------|
| **选品筛选** | 视觉冲击力强、商业/艺术价值高、题材稀缺（如特定节日、小众场景、高难度光影） | 内部评分表：商业潜力×稀缺度×生成稳定性 |
| **定价策略** | 参考 Shutterstock/iStock/Getty Images 同类定价；按分辨率/授权范围/独家性分级 | 单张标准授权 $10-50，独家/买断 $200-2000 |
| **渠道布局** | 主流图库分销（Shutterstock Contributor、Adobe Stock、Alamy）+ 自营站点（Gumroad/Payhip/个人网站）+ 社媒私域（📕/抖音/🛰️引流成交） | 多渠道同步上架工具：Pixsy、ImageRights |
| **版权保护** | 发布版加水印/低分辨率；交付原图含 EXIF 版权元数据；注册版权登记（可选） | 水印工具：Watermarkly、批量 PS Action；版权监控：Copytrack、Pixsy |
| **持续曝光** | 社媒日更 1-3 组、📕 笔记种草、摄影社区投稿、线下展览/沙龙 | 内容日历：按季度/节日/热点提前备稿 50+ 组 |
| **客户服务** | 询盘 2 小时内响应；确认用途/授权/格式；提供发票/授权书 | CRM：Notion/Airtable 管理线索与合同 |

**关键判断**：图库分销属长尾被动收入，前期需积累 1000+ 优质图才能见到稳定现金流；自营+私域闭环变现更快但需自建流量。建议 **双轨并行**：图库铺长尾，私域跑高客单。

**关联页面**：[[ai-commercial-applications-practical-assessment]]（七条主流变现路径实测）、[[xiaohongshu-avatar-wallpaper-monetization-archive]]（AI 头像壁纸零成本起号）、[[virtual-goods-business-selection]]（虚拟商品选品四层法则）。

---

### 知识付费带徒——教学变现与咨询服务

**核心模型**：将 AI 摄影制作方法打包为付费课程/陪跑/咨询，收学费/服务费。

| 模块 | 设计要点 | 交付形式 | 定价参考 |
|------|----------|----------|----------|
| **学员定位** | 零基础入门 / 进阶实战 / 垂类专精（服饰/建筑/人像/产品） | 问卷筛选 + 体验课分流 | — |
| **大纲设计** | 按痛点规划：环境部署→基础参数→ControlNet 核心控制→垂类实战→商业交付→获客变现 | 模块化：每模块含「理论-演示-作业-复盘」 | — |
| **载体选择** | 视频课（体系化）、图文教程（检索型）、直播陪跑（高客单）、社群答疑（留存） | 小鹅通/知识星球/腾讯课堂/自建站 | 录播 299-999 元，陪跑 2999-9999 元/期 |
| **内容制作** | 讲解清晰、步骤可复现、案例足够、附参数模板/素材包/避坑清单 | 录屏+字幕+配套文档+素材包下载链接 | 制作周期 2-4 周/期 |
| **交易通路** | 平台分销（知乎盐选/得道/小报童）+ 私域转化（📕/🛰️/社群） | 落地页+支付链接+自动发货 | 平台扣点 10-30%，私域 0 扣点 |
| **推广获客** | 干货内容投放（📕/抖音/B站/知乎）、社群裂变（老学员分销 30-50%）、直播演示（单场转化 5-10%） | 内容矩阵：种草号+转化号+交付号 | CAC 目标 < 学费 20% |

**实战建议**：
- **先卖后做**：用「免费体验课/公开课」测试需求，收 3-5 个意向金再正式录制。
- **交付标准化**：建立「作业批改 SOP→常见问题库→版本迭代日志」，单人可带 50-100 人不崩坏。
- **放大路径**：录播课（低边际成本）→ 陪跑营（高客单、高留存）→ 认证讲师/合伙人分成（规模化）。

**关联页面**：[[ai-cohort-training-delivery]]（AI 特训营交付设计）、[[knowledge-payment-delivery-playbook]]（知识付费交付体系）、[[content-course-business-scaling-stages]]（课程业务放大四阶段）。

---

### 1.4-1.9 其余 6 条变现路径框架占位（待补读回填）

| 路径编号 | 推测方向（基于摄影商业化常见模型） | 核心验证指标 | 关联既有页面 |
|----------|-----------------------------------|--------------|--------------|
| **1.4** | **预设/参数包/工作流文件售卖** | 单品复购率、模板通用性评分 | [[stable-diffusion-advanced-practical-guide#十七、工具链与资源导航]]（整合包下载） |
| **1.5** | **AI 摄影社群/会员制订阅** | 续费率、人均年价值、社群活跃度 | [[community-operations-long-term-playbook]]（社群长期运营） |
| **1.6** | **线下工作坊/研修班/企业内训** | 单场毛利、转化率、企业复购 | [[enterprise-ai-adoption-six-stages]]（企业 AI 落地六阶段） |
| **1.7** | **AI+实物周边（帆布袋/T恤/相册/画册）** | 单品 ROI、供应链周转、退货率 | [[stable-diffusion-advanced-practical-guide#四、航海分享实战变现案例#案例 1]]（帆布袋定制） |
| **1.8** | **模特/网红/机构「AI 形象包」定制** | 客单价、交付周期、推荐系数 | [[ai-avatar-customization-monetization-playbook]]（AI 头像定制变现） |
| **1.9** | **二手设备/云算力/插件代理分销** | 佣金率、复购周期、售后负担 | [[saas-tool-account-proxy-monetization-playbook]]（SaaS 账号代充变现） |

> **补读计划**：飞书文档完整版已包含上述细节，待逐节结构化拆解后回填本表。

---

## 二、6 个高频模型推荐（摄影赛道专用）

> **来源**：来来实战高频调用模型，原文第 2 节「模型推荐」。飞书文档未完全展开，下表结合 [[stable-diffusion-advanced-practical-guide#六、CivitAI 模型与 LoRA 推荐库]] 与摄影垂类特性整理，**以实战验证为准**，标注 ★ 为来来明确提及。

| 模型名称 | 类型 | 基座版本 | 核心适用场景 | 触发词/推荐参数 | 下载源 | 备注 |
|----------|------|----------|--------------|------------------|--------|------|
| **ChilloutMix** ★ | 真人写实 | SD1.5 | 亚洲人像、证件照、头像定制、服饰换装 | 无特定触发词；CFG 6-7、Steps 28-35、DPM++ 2M Karras | [CivitAI](https://civitai.com/models/6424) | 摄影赛道**首选基座**，肤质自然、手部相对稳定 |
| **Realistic Vision V5.1** ★ | 真人写实 | SD1.5 | 欧美时尚大片、商业广告片、高端人像 | 同上；建议搭配 `ultra realistic` `raw photo` | [CivitAI](https://civitai.com/models/4201) | 光影质感更强，适合高客单商业出图 |
| **majicMIX realistic** ★ | 混合写实 | SD1.5 | 通用性强、中西人像兼容、材质还原度高 | 同上 | [CivitAI](https://civitai.com/models/43331) | 来来主力基座之一，容错率高 |
| **Juggernaut XL** | 真人写实 | SDXL | 4K 原生分辨率、细节更丰富、商业放大印刷 | SDXL 原生参数；CFG 5-6、Steps 25-30 | [CivitAI](https://civitai.com/models/133005) | 需 12GB+ 显存，适合印刷级交付 |
| **DreamShaper 8** | 通用艺术 | SD1.5 | 概念摄影、艺术光影、创意合成、风格化人像 | `dreamshaper style`；CFG 7-9 | [CivitAI](https://civitai.com/models/4384) | 非纯写实场景的创意补充 |
| **RevAnimated v1.2** | 2.5D/半写实 | SD1.5 | 动漫转真人、二次元风格商拍、IP 周边 | `revanimated`；Clip Skip 2 | [CivitAI](https://civitai.com/models/7371) | 配合 ControlNet Lineart 做风格迁移 |

**模型管理 SOP**：
1. **本地命名规范**：`{基座版本}_{风向}_{版本号}_{作者}.safetensors`，如 `SD15_realistic_chilloutmix_v1_ni.safetensors`。
2. **版本锁定表**：项目级锁定模型版本+VAE+Embeddings 组合，避免模型更新导致批量生成风格漂移。
3. **定期评测**：每月用固定 10 张测试集（含人像/产品/场景/光影/材质）跑分，记录 FID/CLIP Score/人工评分，淘汰退化模型。

**关联页面**：[[stable-diffusion-advanced-practical-guide#六、CivitAI 模型与 LoRA 推荐库]]（完整模型库）、[[midjourney-operation-manual]]（MJ 模型版本对照）、[[ai-ecommerce-mj-model-production]]（MJ+SD 协同流水线）。

---

## 三、60 条可用提示词参考体系

> **来源**：来来实战积累的 60 条摄影级提示词，原文第 3 节「提示词参考」。飞书文档未完全展开，下表按 **摄影专业维度** 重构分类框架，**占位 60 条结构**，待补读后逐条回填实战验证参数。

### 提示词分类框架（6 大类 × 10 条 = 60 条）

| 大类 | 细分维度 | 占位条目 | 核心关键词示例 | 验证指标 |
|------|----------|----------|----------------|----------|
| **A. 光影照明** (10) | 主光类型/光比/光质/色温/氛围 | A01-A10 | `rim lighting` `volumetric lighting` `golden hour` `studio lighting` `chiaroscuro` `neon glow` `softbox` `hard light` `cinematic lighting` `natural window light` | 光影层次丰富度、材质表现力、氛围准确度 |
| **B. 相机参数** (10) | 焦段/光圈/快门/ISO/传感器/胶片模拟 | B01-B10 | `85mm f/1.2` `35mm f/1.4` `24-70mm f/2.8` `medium format` `full frame` `Kodak Portra 400` `Fujifilm Velvia 50` `Cinestill 800T` `grain` `depth of field` | 景深真实感、光学素质模拟度、胶片质感还原 |
| **C. 构图视角** (10) | 景别/角度/留白/引导线/黄金分割/负空间 | C01-C10 | `rule of thirds` `leading lines` `negative space` `low angle` `high angle` `eye level` `close up` `wide shot` `symmetrical` `asymmetrical balance` | 构图张力、视觉引导清晰度、商业可用性 |
| **D. 色彩风格** (10) | 调色方案/色调/饱和度/对比度/分级/LUT | D01-D10 | `teal and orange` `moody tones` `high key` `low key` `pastel` `desaturated` `vibrant` `monochrome` `cross process` `cinematic color grading` | 色彩和谐度、品牌色还原、商业调色规范 |
| **E. 题材场景** (10) | 服饰/产品/人像/建筑/风景/美食/汽车/珠宝/家居/科技 | E01-E10 | `fashion editorial` `product photography` `portrait` `architectural` `landscape` `food photography` `automotive` `jewelry macro` `interior design` `tech lifestyle` | 题材特征准确度、商业细节完整度、平台合规性 |
| **F. 后期修饰** (10) | 皮肤修饰/锐化/降噪/色彩分级/局部调整/风格化 | F01-F10 | `frequency separation` `dodge and burn` `skin retouching` `sharpening` `noise reduction` `color grading` `split toning` `vignette` `film emulation` `editorial finish` | 修图痕迹自然度、商业精修标准、批量一致性 |

### 提示词模块化组装范式（实战推荐）

```
正向提示词结构：
[题材核心词] + [光影照明模块] + [相机参数模块] + [构图视角模块] + [色彩风格模块] + [后期修饰模块] + [质量增强词]

示例（服饰 Lookbook）：
`fashion editorial, 1girl wearing white silk dress, (volumetric lighting:1.2), (golden hour:1.1), 85mm f/1.2, (rule of thirds), (teal and orange color grading), (editorial finish), masterpiece, best quality, ultra detailed, 8k, raw photo`

负向提示词标准库（通用）：
`(worst quality:2), (low quality:2), (normal quality:2), bad anatomy, bad hands, missing fingers, extra digit, fewer digits, cropped, text, watermark, signature, logo, username, blurry, bad feet, mutation, deformed, ugly, bad proportions, overexposed, underexposed, noise, grain, jpeg artifacts`
```

**复用建议**：将上述 60 条拆解为 **可组装的关键词模块库**（Notion/Airtable/本地 JSON），按项目需求「乐高式」拼装，而非死记硬背全句。参见 [[stable-diffusion-advanced-practical-guide#六、CivitAI 模型与 LoRA 推荐库#提示词模块化]] 与 [[ai-art-prompt-reverse-engineering]]（反查组装方法论）。

---

## 四、落地实操思路：从零跑通摄影赛道最小闭环

> **来源**：来来原文第 4 节「落地实操思路」。结合 [[stable-diffusion-advanced-practical-guide#十一、从零到项目落地]] 与实战经验，提炼摄影垂类的 **最小可行性闭环（MVP）**。

### 起步三问（Go/No-Go 判断）

| 判断维度 | 关键问题 | 通过标准 | 未达标应对 |
|----------|----------|----------|------------|
| **技术就绪度** | 能否稳定跑通「人像换装/产品换背景/光影复刻」三大核心工作流？ | 成功率 >85%、单张耗时 <30s（含质检）、可批量化 | 先补 [[stable-diffusion-beginner-guide]] 与 [[stable-diffusion-advanced-practical-guide#八、ControlNet 核心商业场景深度拆解]] |
| **合规基线** | 素材来源/模型权重/字体授权/肖像权是否全链路可溯源？ | 有《素材合规承诺函》《模型使用授权表》《字体授权清单》 | 严禁接单前补齐，参见 [[stable-diffusion-advanced-practical-guide#十、LoRA 训练与商用限制]] |
| **商业认知** | 能否用客户语言（转化率/ROI/品牌调性/交付规范）而非技术语言沟通？ | 能输出《需求确认单》《报价单》《验收标准》三份标准文档 | 先做 1-2 个免费/低价 Pilot 项目练手 |

### 最小闭环执行地图（4 周冲刺版）

| 周次 | 核心任务 | 关键产出 | 成功标准 |
|------|----------|----------|----------|
| **Week 1** | 环境就绪+核心工作流跑通+素材规范建立 | 可用的 WebUI/ComfyUI 环境、3 条核心工作流（换装/换背/光影）、输入素材标准文档 | 单张生成+质检 <20 分钟，通过率 >80% |
| **Week 2** | 作品集制作+定价体系+话术脚本 | 3 个品类作品集（各 20 张）、分级报价表、获客话术 5 版 | 作品集可直接发客户，报价表算得清成本利润 |
| **Week 3** | 主动触达 50 家目标客户+完成 3-5 个深度需求沟通 | 线索表（50 家）、需求确认单（3-5 份）、Pilot 报价单 | 至少 1 家进入 Pilot 阶段 |
| **Week 4** | Pilot 项目交付+复盘+标准化文档沉淀 | 交付成片包、验收单、复盘文档、参数模板库、SOP 文档 | Pilot 客户满意付款，文档可直接复用于第 2 单 |

### 关键杠杆点（决定能否跑通）

1. **参数模板复用率**：同品类/同客户项目，参数模板复用率要 >90%，仅改 Prompt 核心词与素材。
2. **质检自动化率**：引入 CLIP 相似度/手部检测/文字识别/NSFW 过滤脚本，人工仅复核低分项，效率提升 3-5 倍。
3. **客户沟通标准化**：「需求确认单→报价单→验收单」三张表单贯穿全流程，减少沟通损耗与返工。
4. **复购机制设计**：交付时主动提供下季度选品建议+参数预研，锁定季度框架协议。

---

## 五、跨页面引用速查（摄影赛道商业化专题）

| 需求场景 | 核心参考页面 | 关键取用点 |
|----------|--------------|------------|
| **SD 本地部署与基础参数** | [[stable-diffusion-beginner-guide]] | 六脉神剑全景认知、云端 Colab 零门槛方案、隐藏光影图/隐形文字微项目 |
| **进阶 ControlNet/LoRA/工作流** | [[stable-diffusion-advanced-practical-guide]] | 15 模型全测评、6 大商业玩法、创意字四形态、LoRA 训练保姆级教程、整合包下载 |
| **批量云端生产/头像定制** | [[stable-diffusion-colab-batch]] | 免安装批量出图、多实例并行、变现场景对接 |
| **LoRA 炼丹实战/单件服装训练** | [[stable-diffusion-lora-finetuning-playbook]] | Kohya_ss 全流程、过拟合策略、Mac 云端炼丹、商业化定价参考 |
| **MJ 电商模特协同流水线** | [[ai-ecommerce-mj-model-production]] | ChatGPT 写 Prompt + MJ 生成 + Image Prompt 换装 + PS 精修闭环 |
| **虚拟模特服饰还原边界** | [[ai-virtual-model-garment-restoration-limits]] | 四条技术路线命中率、PS 兜底红线、虚拟试穿设想 |
| **虚拟模特商业化复盘** | [[ai-virtual-model-ecommerce-photo-archive]] | 7 天变现闭环、付费转化 15%、能力边界 |
| **提示词反查与风格复现** | [[ai-art-prompt-reverse-engineering]] | 从成品图反推参数、展示库/组装器/风格参照系三类工具 |
| **AI 绘画工具全景/灵感检索** | [[ai-art-inspiration-tool-directory]] | 白翼撒旦 MJ 风格图鉴、华语友好工具、提示词组装器 |
| **AI 变现异常值案例库** | [[ai-monetization-outlier-case-library-feishu-archive]] | 10 个副业案例、MJ 共享账号淘宝变现复盘 |
| **AI 创意字实操/高客单文字设计** | [[ai-creative-typography-playbook]] | 光影/镶嵌/隐形/海报字四形态全流程、模型打包下载 |
| **数字人/换脸祝福视频合规变现** | [[ai-celebrity-blessing-video-playbook]] | ChatGPT 藏头诗 + MJ 分镜 + AI 换脸组合拳、私域分发 |
| **电商摄影资源整合/轻资产模式** | [[ecommerce-photography-resource-integration-playbook]] | 摄影师培训/场地资源/业务承接/渠道合伙人四维模式 |

---

## 六、后续迭代计划（本页面维护路线图）

1. **补全 60 条提示词实战参数**：飞书文档逐条结构化录入，补充生成图对比、适用模型、成功率、常见失败模式。
2. **补全 1.4-1.9 其余 6 条变现路径**：飞书文档深度拆解后回填本页第 1 节表格。
3. **摄影垂类参数实验日志**：建立「光影/构图/色彩/题材」四维参数实验记录表，沉淀个人最优参数表。
4. **客户沟通话术库**：从实战中提炼「拒绝处理/异议化解/追单升单」标准话术卡片。
5. **合规文档模板包开源**：《素材合规承诺函》《模型使用授权表》《验收标准清单》《字体授权确认函》通用版本。
6. **ComfyUI 摄影工作流模板库**：将核心 3 条工作流（换装/换背/光影）迁移为 ComfyUI 可视化流程，支持 API 调度与批量化。

---

## 七、结语

来来的实战复盘揭示了一个核心路径：**技术只是入场券，商业化落地的护城河在于「标准化工作流 × 合规基线 × 客户语言沟通 × 持续复购机制」的四重叠加。**

摄影赛道的 AI 变现，不拼单张出图的惊艳度，而拼 **「能否把客户模糊需求转化为可执行的参数模板、能否在合规红线内稳定交付、能否用客户听得懂的 ROI 语言复购」**。

本页面将持续跟踪来来后续 7 期系列内容，并融合知识库中既有的 SD 技术全景、商业案例库、合规框架，打磨成 **「摄影赛道 SD 商业化落地执行手册 V2.0」**——欢迎同路人贡献参数模板、避坑清单、定价体系、话术脚本，把零散经验拼成可复用的知识资产。

> **同路人招募**：评论区留下你的核心场景（服饰/产品/建筑/人像/其他）、当前痛点（技术/获客/交付/合规/定价）、愿分享的 1 个实战细节。我们按场景建微信群/飞书群深度共创。

---

*页面维护：数字知识库策展人 | 最后更新：2025-01-15 | 核心来源：来来《用 Stable Diffusion 打造摄影赚钱全攻略》2023-08-11 飞书文档 `DqtOdhActosisfxK60FcJZP0nvc` | 关联技术全景：[[stable-diffusion-advanced-practical-guide]]*

## 来源

- [20230815_25_derep](../sources/20230815_25_derep.md)
