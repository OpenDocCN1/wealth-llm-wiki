---
title: Stable Diffusion 变现导向入门指南：从「六脉神剑」全景认知到 img2img + ControlNet 最小闭环跑通工具服务变现
description: 面向新手的 Stable Diffusion 极简入门页，先以「六脉神剑」六大核心维度建立全景方位感，再聚焦「工具服务变现」选型心法与「图生图
  + ControlNet」核心最小闭环，以降低随机出图与账号依赖的认知负担，快速跑通从出图到交付的变现路径。新增隐藏光影图、隐形文字引流图、塔罗牌美女抽卡多LoRA融合、AI错位视觉幻术作为
  ControlNet 亮度模型的四大实战微项目，强化『图生图+ControlNet』最小闭环的可复用性与爆款实证权重。
category: agent-engineering
tags:
- Stable Diffusion
- AI绘画
- 变现入门
- img2img
- ControlNet
- 工具服务变现
- 最小闭环
- 新手指南
- 六脉神剑
- 全景认知
- 艺术二维码
- 隐藏光影图
- 隐形文字引流图
- 塔罗牌美女抽卡
- 多LoRA融合
- AI错位视觉
- 幻术
- ControlNet亮度模型
- qrcode_monster
- brightness
- 侠狼
- 林书
- 吴东子
date: 2026-03-05
updated: '2026-11-21'
---

## 概述

本页沉淀自 2023-06-28 大刘在龙哥盟航海分享的《SD 工具的实操方法和案例应用分享》、2023 年侠狼分享的《别再被 AI 绘画教程劝退了！低成本快速上手 Stable Diffusion，隐藏光影图轻松做》、2023-07-17 玉米分享的《【技术图文教学】新手零基础用 SD 做📕抖音引流隐文图》、2023-08-31 林书分享的《新手30小时上手Stable Diffusion：从零到塔罗牌美女抽卡的实战复盘》（**30小时实战多LoRA融合塔罗牌美女抽卡完整入门复盘**），以及 2023-09-05 吴东子分享的《流量密码！AI 幻术终极教程，3 步做出百万爆款视频！》（**AI 错位视觉幻术三步法实证百万播放**），定位为**新手从零跑通变现路径的极简入口**。

不同于面面俱到的百科式教程，本页分两层设计：
1. **前置导航——「六脉神剑」全景认知框架**：先建立方位感，搞清环境、参数、模组、脚本、插件/扩展、提示词六大核心维度各自负责什么、怎么相互配合，避免陷入细节迷宫。
2. **核心主线——最小可行闭环**：只保留两条核心主线：
   - **工具服务变现选型心法**：工具无贵贱，能用顺手且服务变现的才是好工具；先想清楚变现路径，技术只是出图手段。
   - **图生图 + ControlNet 最小闭环**：所有演示案例（帆布袋实物、头像壁纸、四维彩超风格、历史人物还原、**艺术二维码**、**隐藏光影图**、**隐形文字引流图**、**塔罗牌美女抽卡多LoRA融合**、**AI 错位视觉幻术**）本质上都是同一套 `img2img + ControlNet` 参数组合的微调复用。

配合既有页面 [[stable-diffusion-architecture-overview]]（架构总览页）、[[stable-diffusion-advanced-practical-guide]]（进阶商业化能力图谱）、[[stable-diffusion-lora-finetuning-playbook]]（LoRA 炼丹与真人模特定制）、[[artistic-qr-code-sd-controlnet-workflow]]（艺术二维码 SOP）、[[stable-diffusion-colab-batch]]（Colab 云端批量部署）、[[ai-visual-dislocation-viral-video-playbook]]（AI 幻术短视频 SOP）形成「全景认知→入门→进阶→定制→场景化→云端批量→爆款视频」完整学习链路。

---

## 全景认知框架：六脉神剑（新手入门前的方位地图）

> **「如果你正处于 Stable Diffusion 的入门阶段，这张导航图能帮你迅速定位自己目前在整体体系中的位置。废话不多说，直接进入主题。」** —— Chris LEN

Stable Diffusion 的整体架构可以拆解成 6 个关键维度，姑且称之为**「六脉神剑」**。要学好 Stable Diffusion，第一步就是要搞清楚这 6 个维度各自指什么、相互怎么配合。下面逐一展开，**每维度后标注本页或关联页的深入锚点**，读完即知去哪里细读。

| 脉络 | 核心职责 | 关键决策点 | 本页/关联页深入锚点 |
|------|----------|------------|---------------------|
| **1️⃣ 环境** | 硬件（显存/内存/硬盘）+ 软件（Python/Git/梯子/整合包） | 本地部署 vs Colab/云端 vs 网吧突击；显存≥4G 还是 0 显存 | 本页「环境就绪」阶段、[[stable-diffusion-colab-batch]]、[[artistic-qr-code-sd-controlnet-workflow#零基础网吧突击实证]] |
| **2️⃣ 参数** | 采样器、步数、CFG、重绘幅度、分辨率、高清修复等 | 哪些参数必须懂、哪些用默认、如何组合成可复用预设 | 本页「关键参数速查表」、[[stable-diffusion-advanced-practical-guide#参数与采样器]] |
| **3️⃣ 模组** | Checkpoint、LoRA、Embedding、Hypernetwork、VAE 五大类模型的下载、存放、组合调用 | 大模型决定画风底色、LoRA 做微调、Embedding 修细节；怎么建个人模型库 | 本页「商用模型库与爆款风格参数表」、[[stable-diffusion-lora-finetuning-playbook]]、**本页「塔罗牌美女抽卡多LoRA融合实证」** |
| **4️⃣ 脚本** | 给生成结果「附魔」的按指令办事员：X/Y/Z 图表、连环漫画、Prompt Matrix 等 | 哪些脚本是变现必备、怎么把脚本固化进 SOP | [[stable-diffusion-advanced-practical-guide#脚本与自动化]] |
| **5️⃣ 插件/扩展** | 给 SD 系统「附魔」：ControlNet、ADetailer、Regional Prompter、Ultimate SD Upscale 等 | **ControlNet 是变现核心插件**，其余按需装；怎么管理版本与冲突 | 本页「ControlNet 预处理器选择速查」、[[stable-diffusion-advanced-practical-guide#ControlNet-15-模型全测评]] |
| **6️⃣ 提示词** | 正向/反向提示词、权重语法、风格词汇、通配符、提示词模板库 | 怎么写、怎么管、怎么从成品图反推（反查） | [[ai-art-prompt-reverse-engineering]]、[[ai-art-inspiration-tool-directory]] |

### 六脉神剑的协作关系（一张图看懂）

```mermaid
graph TD
    A[环境: 硬件+软件底座] --> B[模组: 大模型+LoRA+Embedding]
    A --> C[插件: ControlNet+ADetailer+...]
    B --> D[参数: 采样器/CFG/步数/重绘幅度]
    C --> D
    D --> E[脚本: X_Y_Z/漫画/批量]
    E --> F[提示词: 正向+反向+权重]
    F --> G[出图]
    G --> H[后处理/抠图/合成/验证]
    H --> I[交付/变现]
```

> **新手阅读建议**：
> 1. 先通读本表建立「六脉神剑」心智地图，知晓每个维度在流水线中的位置。
> 2. 带着地图跳转到下方「最小可行闭环」与四大微项目，**只关注闭环里真正用到的那几个维度**（环境→模组→插件/ControlNet→参数→提示词），其余维度「用到再查」。
> 3. 等跑通第一笔变现后，再按需补齐脚本自动化、模型库管理、提示词反查等进阶技能。

---

## 核心心法：工具服务变现选型

> **「手上所有东西都是工具，别让工具框住思路。AI 绘图不一定非得靠 AI 软件完成，AI+人工往往更快。工具选择的核心标准就一个：你更熟悉、能更快达成目标的就先用。」** —— 大刘

### 决策矩阵

| 维度 | Midjourney | Stable Diffusion WebUI | 网页小工具/Colab |
|------|------------|------------------------|------------------|
| **上手门槛** | 低（Discord/网页） | 中（本地/云部署） | 低（浏览器即用） |
| **可控性** | 有限（参数少） | 满（ControlNet/LoRA/脚本） | 视封装程度而定 |
| **账号依赖** | 强（付费/共享号风控） | 无（本地/自有服务器） | 弱（Colab 封号风险） |
| **批量/自动化** | 弱 | 强（API/脚本/工作流） | 中（Colab 多实例并行） |
| **适合变现场景** | 快速出概念图、风格探索 | 定制服务、电商主图、批量交付、需精确控制的商单、**艺术二维码**、**隐藏光影图**、**隐形文字引流图**、**塔罗牌美女抽卡多LoRA融合**、**AI 错位视觉幻术** | 零门槛测试、小批量引流素材、无 GPU 设备用户 |

### 新手选型建议

- **有显卡、想做定制服务/电商主图/批量交付/艺术二维码/隐藏光影图/隐形文字引流图/塔罗牌多LoRA融合/AI 幻术视频** → 直接本地部署 SD WebUI（参考 [[stable-diffusion-advanced-practical-guide#本地部署与整合包]]）
- **无显卡、想先跑通流程验证需求** → 用 Colab/云端部署（参考 [[stable-diffusion-colab-batch]]），但注意账号隔离风险
- **只需少量风格探索、不想折腾环境** → 先用 MJ 或网页小工具跑通变现闭环，再决定是否投入 SD
- **零基础、无显卡、想最快跑通一个可变现项目** → **用 Colab/云端部署，按「隐藏光影图 SOP」或「艺术二维码 SOP」或「隐形文字引流图 SOP」或「塔罗牌美女抽卡多LoRA融合 SOP」或「AI 错位视觉幻术三步法」一步步跑通**，这是本页新增的最短验证路径（见下文四大微项目对比）

> ⚠️ **Colab 风控提示**：归档评论区明确指出 Google Colab 对 SD 相关代码管控收紧，继续使用有封号风险。**实操纪律：最好别用主力号，买渠道靠谱的小号，号便宜、关键是买渠道靠谱**。此纪律与 [[wechat-account-farm-isolation]]、[[fingerprint-browser-multi-account-isolation]] 中的账号隔离思想一致。

---

## 最小可行闭环：img2img + ControlNet

所有变现案例均基于同一套核心工作流：

```mermaid
graph LR
    A[参考图/二维码/光影底图/文字模板/塔罗牌底图/错位素材] --> B[img2img 重绘]
    A --> C[ControlNet 预处理器]
    C --> D[线稿/深度/姿态/分块/亮度/QR码模板/多LoRA融合/错位结构控制]
    B --> E[大模型 + 提示词 + 多LoRA]
    D --> E
    E --> F[输出图]
    F --> G[抠图/后处理/扫码验证/光影验证/文字验证/塔罗牌效果验证/视频合成]
    G --> H[实物/数字交付/短视频发布]
```

### 关键参数速查表（可直接复用）

| 参数 | 常用区间 | 说明 |
|------|----------|------|
| **重绘幅度** | 0.6~0.9（快速转换）<br>0.2×多次（精细控制） | 越大越接近提示词，越小越保留原图结构 |
| **ControlNet 预处理器** | `lineart_coarse`/`lineart_realistic`（线稿）<br>`canny`（边缘）<br>`openpose`（姿态）<br>`depth`（深度）<br>`tile`（高清修复/局部重绘）<br>`brightness`（亮度/二维码/隐藏光影/隐形文字/错位专用） | 决定「保留原图什么结构」；详见 [[stable-diffusion-advanced-practical-guide#ControlNet-15-模型全测评]] |
| **ControlNet 模型** | 对应预处理器的 `.pth` 模型<br>**二维码/隐藏光影/隐形文字/错位专用：`control_v1p_sd15_brightness`、`qrcode_monster`** | 如 `control_v11p_sd15_canny`、`control_v11p_sd15_lineart` 等 |
| **大模型** | 见下文「商用模型库」 | 决定整体画风基调 |
| **LoRA** | 0.6~1.0 权重，支持多LoRA叠加 | 风格/人物/服饰微调；详见 [[stable-diffusion-lora-finetuning-playbook]]、**本页「塔罗牌多LoRA融合参数表」** |
| **面部修复** | 动漫→真人：开<br>真人→动漫：关 | 避免真人转动漫时脸部崩坏 |
| **采样器/步数** | DPM++ 2M Karras / 20~35 步 | 兼顾速度质量的通用配置 |

> **实操口诀**：想快 → 重绘幅度 0.6~0.9，出几张选一版；想稳 → 重绘幅度 0.2，小步多次迭代，结果放回参考区继续推。此口诀与 [[stable-diffusion-advanced-practical-guide#姿态表情精控]] 中的迭代策略一致。

---

## 四大 ControlNet 实战微项目对比

本页提供四个零门槛微项目，均复用同一最小闭环，仅输入图与参数微调不同：

| 维度 | **隐藏光影图** | **艺术二维码** | **隐形文字引流图** | **塔罗牌美女抽卡多LoRA融合** | **AI 错位视觉幻术** |
|------|----------------|----------------|-------------------|----------------------------|-------------------|
| **核心效果** | 换角度/打光浮现隐藏图案 | 正常观看是艺术图，扫码可用 | 正常观看是普通图，特定角度/亮度显现隐形文字 | 多LoRA融合生成塔罗牌风格美女，支持抽卡玩法 | 静态图生成错位视觉短视频，制造幻境感 |
| **验证标准** | 手电筒照射/换角度能否浮现隐藏内容 | **微信/支付宝能否扫码通过** | **肉眼/手机调亮度能否读出文字** | **塔罗牌风格一致性、美女形象稳定性、多LoRA融合无冲突** | **短视频播放量、完播率、涨粉转化** |
| **输入图准备** | 1张正常图 + 1张黑白图案图 | 高纠错级二维码源图（H级，400px+） | 1张载体图 + 1张白底黑字文字图 | **塔罗牌底图/构图参考图 + 多个风格/人物LoRA** | **爆款素材/表情包/风景图 + 结构控制图** |
| **变现路径** | 定制单/引流钩子/小工具 | 定制单/引流钩子/小工具/企业名片 | **📕/抖音引流私域/接单定制/账号养成** | **塔罗牌抽卡小程序/私域变现/收徒教学/数字藏品** | **短视频流量变现/星图广告/课程产品化/素材包售卖** |
| **平台友好度** | 通用 | 通用 | **📕/抖音目前识别有限、基本不限流（2023-07实测）** | **小红书/抖音/视频号塔罗牌赛道高互动、易变现** | **抖音/视频号/小红书/快手短视频赛道极强爆发力** |
| **学习曲线** | 极短（Colab几分钟） | 短（网吧半天） | **极短（零基础照着做，配完整图文步骤）** | **中等（需理解LoRA融合权重平衡，30小时可掌握）** | **短（三步法标准化，数天可跑通爆款）** |
| **参考教程** | 侠狼飞书文档 | 归档作者网吧突击记录/飞书案例库 | 玉米飞书文档 | **林书飞书文档：30小时完整复盘** | **吴东子飞书文档：三步法标准化流程+模型资源包** |
| **实证样本** | 侠狼零基础Colab教程 | 归档作者网吧半天出数百张 | 玉米单图15万+曝光、4000+点赞 | **林书30小时/一周业余时间、从零到塔罗牌抽卡完整作品** | **吴东子实证：多条百万/千万播放案例、四大错位方向全覆盖** |

> **选型建议**：
> - **想最快验证变现闭环、无显卡、零基础** → 先跑「隐形文字引流图」（📕/抖音双平台引流实测有效、教程最详细）
> - **想做线下实物/名片/企业服务** → 跑「艺术二维码」（扫码可用性是硬指标、企业付费意愿强）
> - **想做创意周边/治愈系/隐藏彩蛋** → 跑「隐藏光影图」（反差感强、适合情感类/女性向变现）
> - **想切入塔罗牌/玄学/抽卡赛道、掌握多LoRA融合核心技能** → 跑「塔罗牌美女抽卡多LoRA融合」（**林书30小时实证：从零基础到完整塔罗牌抽卡作品，掌握多LoRA权重平衡、人物一致性控制、商业化变现路径**）
> - **想切入短视频爆款赛道、掌握图生视频核心技能、追求极致流量爆发** → 跑「AI 错位视觉幻术」（**吴东子实证：三步法标准化、四大错位方向全覆盖、百万/千万播放量级可复用、附模型资源包**）

---

## AI 错位视觉幻术：三步复刻破百万级短视频实证

> **「所谓的 AI 幻术，本质上是借助人工智能生成让观感产生错位、仿佛进入幻境的图像。这类素材凭借新鲜好玩的属性，在短视频社区迅速走红，出现了大量播放破百万、破千万的案例。当下最具爆发力的打法，就是挑选已经在网络上刷屏的梗或者表情素材，通过 AI 再创作一次。」** —— 吴东子（2023-09-05 归档文章）

### 为什么选 AI 错位视觉幻术做第四个实战微项目

| 维度 | 说明 |
|------|------|
| **技术复用度** | 核心仍是 `img2img + ControlNet(brightness/lineart/canny/depth)`，进阶掌握**静态图生动态视频**、**错位结构控制**、**多预处理器组合**，是从「单图出图」到「短视频爆款生产」的关键跨越 |
| **验证标准客观** | **短视频播放量、完播率、涨粉转化**是硬指标，主观审美次之；吴东子实证多条百万/千万播放案例 |
| **变现路径极清晰** | **短视频流量变现（星图广告/中视频计划/创作者分成）、课程产品化（教学变现）、素材包/模型包售卖、私域引流卖高客单服务**，单条爆款可带动全链路变现 |
| **赛道红利期** | **2023-09 实测：抖音/视频号/小红书/快手 AI 幻术赛道极强爆发力、平台算法强推、易破圈**，早期入场享受流量红利 |
| **学习曲线可控** | **三步法标准化：图像抠取 → SD基础参数 → ControlNet精细控制**，零基础数天可跑通，吴东子整理打包模型资源包、飞书详细教程，直接拿来即用 |
| **可迁移性极强** | 掌握错位视觉生产后，直接迁移到 **创意广告制作、影视级特效预览、游戏场景概念设计、建筑漫游动画、电商产品展示视频** 等所有商业级视频场景 |

### 实战复盘：吴东子三步法标准化流程（来源：2023-09-05 归档文章）

- **背景**：投入数天时间把市面上流行的幻术玩法全部拆解一遍，形成一套可操作的标准流程
- **核心成果**：多条百万/千万播放爆款案例，覆盖四大错位方向，形成可复用标准化 SOP
- **三大核心环节**：
  1. **图像抠取**：将素材主体精准抠图，准备干净的输入图层
  2. **Stable Diffusion 基础参数**：大模型选择、采样器、步数、CFG、重绘幅度、分辨率等核心参数配置
  3. **ControlNet 精细控制**：亮度/线稿/边缘/深度等多预处理器组合，实现错位结构的精准控制
- **四大可尝试方向**：
  - 自然景观错位（山水倒影、空间扭曲、穿越感）
  - 二次元风格错位（动漫角色、赛博朋克、奇幻世界）
  - 建筑结构错位（埃舍尔式无限楼梯、空间折叠、几何悖论）
  - 表情包错位（热门梗图再创作、IP形象错位、表情包动态化）
- **关键心得**：**「选对素材是前提（蹭热梗/爆款二创），参数标准化是保障，ControlNet 多控制器组合是核心，视频剪辑合成是放大器」**

> 📎 **完整教程与模型资源包**：[飞书文档](https://ry5hwpuf7b.feishu.cn/docx/OQdZdGoXaorykxxIWpTc35Jenfc?from=from_copylink)——含分步演示、参数模板、四大错位方向案例、模型资源包网盘下载、批量生产脚本

### AI 错位视觉幻术专用参数速查表（直接复用）

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| **大模型** | `revAnimated_v11`（插画/景观风）、`ChilloutMix`（真人/写实风）、`Anything_V5`（二次元风）、`DreamShaper 8`（通用/赛博风） | **按错位方向选模型**：自然景观→revAnimated；二次元→Anything；建筑→DreamShaper；表情包→ChilloutMix/专用模型 |
| **ControlNet 单元 1（核心）** | 预处理器：`brightness`<br>模型：`control_v1p_sd15_brightness`<br>权重：0.85~1.0<br>引导结束：0.8 | **亮度控制核心**，保留原图明暗结构制造错位感，同艺术二维码/隐藏光影/隐形文字核心模型复用 |
| **ControlNet 单元 2（结构锁定）** | 预处理器：`canny` / `lineart_realistic`<br>模型：`control_v11p_sd15_canny` / `control_v11p_sd15_lineart`<br>权重：0.7~0.85<br>引导结束：0.75 | **边缘/线稿锁定**，保证错位后的结构不崩、透视关系合理，建筑/景观方向必加 |
| **ControlNet 单元 3（深度/空间）** | 预处理器：`depth` / `depth_leres`<br>模型：`control_v11f1p_sd15_depth`<br>权重：0.6~0.8<br>引导结束：0.7 | **空间深度控制**，自然景观/建筑结构方向必加，制造空间穿越/折叠感 |
| **ControlNet 单元 4（姿态/表情）** | 预处理器：`openpose` / `openpose_full`<br>模型：`control_v11p_sd15_openpose`<br>权重：0.8~1.0<br>引导结束：0.8 | **人物/表情包方向必加**，锁定面部表情、肢体姿态，防止错位导致五官崩坏 |
| **重绘幅度** | 0.55~0.75（按方向微调） | 自然景观/建筑：0.6~0.7；二次元/表情包：0.55~0.65；越低越保留原结构 |
| **采样器/步数** | DPM++ 2M Karras / 25~35 步 | 多 ControlNet 融合需更多步数收敛 |
| **分辨率** | 512×512 / 768×768 / 512×768（竖版视频） | 短视频建议 9:16 或 3:4，后续高清修复至 1024×1536+ |
| **高清修复** | 开启，Upscaler: `4x-UltraSharp` / `ESRGAN_4x`<br>重绘幅度：0.3~0.4<br>步数：20 | **必开**，视频素材需高分辨率细节，防止压缩画质损失 |
| **视频合成** | 图生视频工具：Runway Gen-2 / Pika / Stable Video Diffusion / LeiaPix / 剪映关键帧动画 | **四大方向选工具**：景观/建筑→Runway/Pika/SVD；二次元→LeiaPix/剪映；表情包→剪映关键帧/表情包生成器 |

### 四大错位方向专用参数微调表（直接套用）

#### ① 自然景观错位（山水倒影/空间扭曲/穿越感）
| 参数 | 推荐值 | 素材建议 |
|------|--------|----------|
| 大模型 | `revAnimated_v11` / `DreamShaper 8` | 高清风景大片、航拍图、名胜古迹 |
| CN 单元 1 | brightness (0.95) | 保留原图光影层次 |
| CN 单元 2 | canny (0.8) | 锁定山脉/水面/地平线结构 |
| CN 单元 3 | depth (0.75) | **核心**：制造前后景分离、空间穿越感 |
| 提示词重点 | `floating islands, gravity shift, mirror reflection, surreal landscape, dreamlike, volumetric lighting, 8k` | 强调超现实、反重力、镜像反射 |

#### ② 二次元风格错位（动漫角色/赛博朋克/奇幻世界）
| 参数 | 推荐值 | 素材建议 |
|------|--------|----------|
| 大模型 | `Anything_V5` / `Counterfeit XL` / 专用二次元模型 | 热门动漫角色图、赛博朋克概念图、P站高赞插画 |
| CN 单元 1 | brightness (0.9) | 保留原图色块明暗 |
| CN 单元 2 | lineart_realistic (0.85) | **核心**：锁定线稿结构，防止线条断裂/变粗 |
| CN 单元 3 | openpose (0.9) | 角色方向必加：锁定面部表情、手部姿态 |
| 提示词重点 | `anime style, cel shading, dynamic composition, perspective distortion, neon lights, cyberpunk aesthetic, masterpiece` | 强调赛璐珞上色、动态构图、透视扭曲 |

#### ③ 建筑结构错位（埃舍尔式/空间折叠/几何悖论）
| 参数 | 推荐值 | 素材建议 |
|------|--------|----------|
| 大模型 | `DreamShaper 8` / `revAnimated_v11` | 埃舍尔作品、几何建筑、无限楼梯、MC Escher 风格图 |
| CN 单元 1 | brightness (0.85) | 保留明暗层次 |
| CN 单元 2 | canny (0.9) | **核心**：锁定几何线条、透视汇聚点 |
| CN 单元 3 | depth (0.8) | **核心**：制造多层空间重叠、折叠感 |
| CN 单元 4 | mlsd (0.7) | 直线结构增强：锁定水平/垂直/对角线 |
| 提示词重点 | `M.C. Escher style, impossible geometry, infinite staircase, recursive architecture, optical illusion, mathematical precision, surreal` | 强调不可能几何、无限递归、光学幻觉 |

#### ④ 表情包错位（热门梗图再创作/IP形象错位/动态化）
| 参数 | 推荐值 | 素材建议 |
|------|--------|----------|
| 大模型 | `ChilloutMix` / `Realistic Vision V5` / 专用表情包模型 | 网络热门表情包、IP形象三视图、自制梗图 |
| CN 单元 1 | brightness (0.8) | 保留表情包关键明暗特征 |
| CN 单元 2 | openpose_full (1.0) | **核心**：全身/面部/手部关键点全锁定 |
| CN 单元 3 | canny (0.7) | 边缘轮廓辅助锁定 |
| 视频合成 | **剪映关键帧动画 / 表情包生成器 / Live2D** | **非图生视频模型**，用关键帧做微表情/抖动/放大缩小动画 |
| 提示词重点 | `meme style, exaggerated expression, clean lines, flat color, vector art style, trending meme, high contrast` | 强调扁平化、夸张表情、矢量风、高对比度 |

### 从「跑通三步法」到「百万播放变现」的最短动作清单

| 步骤 | 动作 | 产出 | 耗时 |
|------|------|------|------|
| 1 | 下载吴东子飞书文档模型资源包，配置本地/Colab SD 环境，加载 brightness/canny/depth/openpose/mlsd 模型 | 可用的 SD 环境 + 完整模型库 | 30~60 分钟 |
| 2 | 挑选 1 个四大方向的爆款素材（热门梗/高赞风景/经典建筑/热门表情包），完成图像抠取/分层 | 干净的输入素材图层 | 15~30 分钟 |
| 3 | 按对应方向参数表配置 ControlNet 多单元（3-4个单元组合），生成 20-50 张测试图 | 3-5 张错位效果极佳的关键帧图 | 30~60 分钟 |
| 4 | 用对应视频合成工具（Runway/Pika/SVD/LeiaPix/剪映）将关键帧合成 5-15 秒短视频 | **首条可发布的 AI 幻术短视频** | 15~30 分钟 |
| 5 | 发布抖音/视频号/小红书/快手：配文「AI 幻术/错位视觉/这也太神了」+ 热门话题标签 | **首批种子流量**（实测易破万播放、高完播率） | 10 分钟 |
| 6 | 复盘数据：播放/完播/涨粉/评论 → 筛选爆款方向 → 批量复制同参数跑素材矩阵 | **稳定爆款参数卡 + 素材库** | 1~3 天 |
| 7 | 接商单/开课/卖素材包/引流私域：单条定制 99~999 元、课程 299~1999 元/期、素材包 99~299 元/套 | **首笔收入/规模化变现** | 1~2 周 |

> **变现切入点参考**（结合吴东子实测与既有页面）：
> - 单条定制 99~999 元（品牌创意广告、IP 形象错位视频、婚礼/纪念日定制幻术视频）
> - **课程产品化**：299~1999 元/期（含参数卡、模型包、素材库、剪辑 SOP、变现指导）——见 [[ai-healing-landscape-video-playbook#课程产品化路径]]
> - 素材包/模型包售卖 99~299 元/套（四大方向关键帧素材包、ControlNet 参数预设包、专用模型合集）
> - **引流私域卖高客单服务**（AI 视频定制、品牌创意策划、短视频代运营、账号矩阵搭建）——见 [[artistic-qr-code-as-traffic-tool#圈层杠杆与表达者红利]]
> - **账号矩阵起号**：AI 幻术视频极易爆、涨粉快、泛娱乐粉丝精准，适合做抖音/视频号/小红书/快手矩阵养权重、后续切换创意/广告/电商变现赛道——见 [[douyin-monetization-models-map]]、[[video-account-natural-flow-ecommerce-complete-playbook]]
> - **星图广告/中视频计划/创作者分成**：单条爆款 100万+ 播放可接商单、开通分成计划，月入 1-10 万+ 可复用——见 [[ai-digital-human-cost-collapse-and-content-ceiling#D-ID-实证]]、[[video-account-yuque-14-articles-archive]]

---

## 塔罗牌美女抽卡多LoRA融合：新手30小时实战复盘实证

> **「从真正开画算起，我也就花了不到30个小时，大概一周的业余时间。能写这篇分享，是因为自己已经画了不少图，有一些实在的体感可以拿出来聊聊，帮后来的人避开一些坑。」** —— 林书（2023-08-31 归档文章）

### 为什么选塔罗牌美女抽卡多LoRA融合做进阶实战微项目

| 维度 | 说明 |
|------|------|
| **技术复用度** | 核心仍是 `img2img + ControlNet`，进阶掌握**多LoRA叠加融合**、**人物一致性控制**、**风格统一性管理**，是从「单一任务」到「复杂商业项目」的关键跨越 |
| **验证标准客观** | **塔罗牌风格一致性、美女形象稳定性、多LoRA融合无冲突、抽卡玩法可落地**是硬指标，主观审美次之 |
| **变现路径极清晰** | **塔罗牌抽卡小程序/私域变现/收徒教学/数字藏品/账号矩阵**，单价 9.9~299 元/次，或做成「塔罗牌生成工具」批量售卖，或作为引流钩子卖高客单玄学服务 |
| **赛道红利期** | **2023-08 实测：小红书/抖音/视频号塔罗牌赛道高互动、易变现、付费意愿强**，早期入场享受流量红利 |
| **学习曲线可控** | **零基础30小时/一周业余时间可掌握**，林书实证：从环境搭建到完整塔罗牌抽卡作品，完整复盘可复制 |
| **可迁移性极强** | 掌握多LoRA融合后，直接迁移到 **虚拟模特换装、IP角色一致性生成、电商主图批量制作、游戏立绘批量生成、AI 幻术角色一致性控制** 等所有商业级场景 |

### 实战复盘：林书30小时零基础入门全流程（来源：2023-08-31 归档文章）

- **背景**：AR应用产品经理，零AI绘画基础，利用一周业余时间（约30小时）啃透SD基础模型与多LoRA融合
- **核心成果**：完成塔罗牌美女抽卡完整作品集，掌握从环境搭建、模型选择、LoRA训练/融合、ControlNet控制到商业化变现的全链路
- **关键里程碑**：
  - **前5小时**：环境搭建（本地/Colab）、基础模型下载、WebUI熟悉、txt2img/img2img基础参数
  - **前10小时**：单LoRA使用、常用LoRA推荐、提示词工程基础、ControlNet单模型控制（openpose/canny/lineart）
  - **前20小时**：**多LoRA融合核心技巧**——权重平衡、触发词管理、冲突解决、人物一致性ControlNet组合
  - **前30小时**：塔罗牌完整项目——22张大阿卡纳风格统一、美女形象一致性、抽卡交互逻辑设计、成品图整理交付
- **核心心得**：**「多LoRA融合的核心是权重平衡与触发词隔离；人物一致性靠ControlNet openpose+IP-Adapter双保险；商业化变现靠标准化SOP与私域承接」**

> 📎 **完整教程与参数模板**：[飞书文档](https://hiuinilx1w.feishu.cn/docx/TcQHdSlv4oacbUxNi9WcBHr5nmb)——含分步演示、参数模板、22张塔罗牌LoRA配置表、多LoRA融合避坑指南、商业化变现路径设计

### 塔罗牌多LoRA融合专用参数速查表（直接复用）

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| **大模型** | `ChilloutMix` / `Realistic Vision V5` / `majicMIX realistic` | **真人/半写实风格首选**，塔罗牌美女需真实感与艺术感平衡 |
| **基础LoRA（人物一致性）** | 自训练/下载的**同一美女面部LoRA**（权重 0.8~1.0） | **核心：全套22张牌共用同一面部LoRA**，保证人物身份一致 |
| **风格LoRA（塔罗牌风格）** | `Tarot Style` / `Medieval Fantasy` / `Oil Painting`（权重 0.6~0.8） | 统一艺术风格，建议单张牌最多叠加1-2个风格LoRA |
| **服饰/道具LoRA** | `Renaissance Dress` / `Mystic Accessories` / `Tarot Symbols`（权重 0.5~0.7） | 区分不同牌面的服饰道具差异，权重最低避免干扰面部 |
| **ControlNet 单元 1** | 预处理器：`openpose` / `openpose_full`<br>模型：`control_v11p_sd15_openpose`<br>权重：1.0<br>引导结束：0.8 | **人物姿态锁定**，全套牌面共用同一组pose序列 |
| **ControlNet 单元 2（可选）** | 预处理器：`canny`<br>模型：`control_v11p_sd15_canny`<br>权重：0.6<br>引导结束：0.6 | **构图边缘锁定**，保证牌面边框/版式一致 |
| **ControlNet 单元 3（进阶）** | 预处理器：`ip-adapter`（需额外安装）<br>模型：`ip-adapter_sd15` / `ip-adapter-faceid`<br>权重：0.8<br>引导结束：0.7 | **人脸身份锁定**，配合面部LoRA双保险，极大提升一致性 |
| **重绘幅度** | 0.55~0.65（img2img模式，以草图/构图图为基础） | 保留构图结构，给LoRA足够发挥空间 |
| **采样器/步数** | DPM++ 2M Karras / 28~35 步 | 多LoRA融合需更多步数收敛 |
| **分辨率** | 512×768 / 768×1152（竖版塔罗牌比例） | 后续高清修复至 1024×1536+ |
| **高清修复** | 开启，Upscaler: `4x-UltraSharp` / `ESRGAN_4x`<br>重绘幅度：0.3~0.4<br>步数：20 | 必开，塔罗牌商业交付需高分辨率细节 |
| **提示词模板** | 见下方「塔罗牌22张标准提示词结构」 | 统一结构，仅替换核心象征元素 |

### 塔罗牌22张大阿卡纳标准提示词结构（可直接套用）

```markdown
# 统一前缀（所有牌面共用）
(masterpiece, best quality, ultra high res:1.2), photorealistic, raw photo,
1girl, solo, {{FACE_LORA_TRIGGER}}, perfect face, detailed eyes, {{HAIR_DESC}},
{{OUTFIT_LORA_TRIGGER}}, {{CARD_SPECIFIC_OUTFIT}}, intricate jewelry, tarot card symbols,

# 统一后缀（所有牌面共用）
tarot card style, medieval fantasy aesthetic, oil painting texture, dramatic lighting,
volumetric lighting, golden ratio composition, ornate border, gold foil accents,
mystical atmosphere, {{CARD_SYMBOLS}},

# 负向提示词（统一）
(worst quality:2), (low quality:2), (normal quality:2), lowres, bad anatomy, bad hands,
missing fingers, extra digit, fewer digits, cropped, jpeg artifacts, signature, watermark,
username, blurry, deformed face, ugly face, mutated hands, distorted fingers,
```

#### 22张牌核心象征元素替换表（仅展示关键差异部分）

| 牌名 | `{{CARD_SPECIFIC_OUTFIT}}` | `{{CARD_SYMBOLS}}` | `{{HAIR_DESC}}` | 姿态关键词 |
|------|---------------------------|-------------------|----------------|-----------|
| 0 愚者 | white feathered hat, ragged traveler clothes, bindle | white dog, cliff edge, rose, sun | messy blonde hair, wind blown | walking forward, carefree, looking up |
| I 魔术师 | red robe, infinity symbol belt, wand pointing up | cup, sword, pentacle, wand on table | blonde hair, confident gaze | standing behind table, one hand up one down |
| II 女祭司 | blue white robe, crown, scroll, pomegranate veil | twin pillars, moon, water, pomegranates | long dark hair, veil | seated between pillars, serene |
| III 皇后 | crown, flowing gown, scepter, Venus symbol | wheat, waterfall, forest, shield | long wavy hair, crowned | seated on throne, nurturing pose |
| IV 皇帝 | armor, red cloak, crown, ram heads, scepter | mountains, ram, ankh | short beard, stern | seated on stone throne, authoritative |
| V 教皇 | papal vestments, triple crown, crossed keys | two acolytes, pillars, scroll | grey hair, wise | seated, blessing gesture |
| VI 恋人 | nude figures, angel above, mountain, tree | serpent, apple, flames | flowing hair, romantic | standing, reaching toward each other |
| VII 战车 | armor, star canopy, sphinxes, wand | city walls, stars, wheels | determined, hair back | standing in chariot, forward motion |
| VIII 力量 | white robe, infinity hat, lion | flowers, mountain, gentle | long hair, calm | closing lion's mouth, gentle strength |
| IX 隐士 | grey cloak, lantern, staff | mountain peak, snow, stars | white beard, wise | standing on peak, holding lantern high |
| X 命运之轮 | wheel, sphinx, anubis, snake | Hebrew letters, clouds, alchemical | - | rotating wheel, cycles |
| XI 正义 | crown, sword, scales, red robe | pillars, purple cloth | white hair, stern | seated, holding scales and sword |
| XII 倒吊人 | blue pants, red shirt, halo | tree, inverted, golden light | reddish hair, serene | hanging upside down, peaceful |
| XIII 死神 | black armor, white horse, flag | rising sun, bishop, king, child | skeleton or pale | riding horse, transformation |
| XIV 节制 | white robe, triangle square, cups | water flow, path, mountains | blonde, balanced | pouring water between cups |
| XV 恶魔 | bat wings, goat head, inverted pentagram | chains, naked figures, fire | dark hair, horns | seated on pedestal, dominating |
| XVI 塔 | lightning struck tower, falling figures | flames, yods, dark sky | disheveled, shocked | tower collapsing, dramatic fall |
| XVII 星星 | nude, kneeling, water jars | stars, bird, pool, ibis | long hair, peaceful | pouring water, starlight |
| XVIII 月亮 | crayfish, path, two towers | dog, wolf, moon drops | - | howling at moon, reflection |
| XIX 太阳 | naked child, white horse, sunflowers | red banner, wall, sun face | blonde, joyful | riding horse, arms outstretched |
| XX 审判 | angel, trumpet, rising dead | cross flag, mountains, sea | varied, awakening | rising from coffins, arms up |
| XXI 世界 | nude dancer, wreath, batons | four creatures, corners | flowing hair, integrated | dancing in wreath, completion |

> **使用方法**：将统一前缀 + 对应行的四个变量 + 统一后缀 组合即得完整提示词。`{{FACE_LORA_TRIGGER}}` 替换为你的面部LoRA触发词，`{{OUTFIT_LORA_TRIGGER}}` 替换为基础服饰LoRA触发词。

### 多LoRA融合权重平衡黄金法则（林书实证总结）

| 原则 | 具体操作 | 避坑指南 |
|------|----------|----------|
| **面部LoRA权重最高** | 面部LoRA 0.8~1.0，锁死身份 | ❌ 面部LoRA < 0.7 导致人脸漂移 |
| **风格LoRA次之** | 1-2个风格LoRA 共计 0.6~0.8 | ❌ 超过3个风格LoRA 导致风格混乱 |
| **服饰/道具LoRA最低** | 单个 0.5~0.7，总和不超过 1.0 | ❌ 服饰LoRA权重过高干扰面部特征 |
| **触发词严格隔离** | 每个LoRA用独立触发词，提示词中按类别分组 | ❌ 触发词冲突导致LoRA互相打架 |
| **ControlNet双保险** | openpose锁姿态 + IP-Adapter锁人脸 | ❌ 只靠LoRA不靠CN，一致性不可控 |
| **分批次生成验证** | 先跑3张验证面部一致性 → 再批量跑22张 | ❌ 一次性全跑，失败成本极高 |

### 从「跑通多LoRA融合」到「塔罗牌抽卡变现」的最短动作清单

| 步骤 | 动作 | 产出 | 耗时 |
|------|------|------|------|
| 1 | 搭建环境，下载基础模型 + 面部LoRA + 3-5个风格/服饰LoRA | 可用的SD环境 + 模型库 | 3~5 小时 |
| 2 | 训练/获取**专属面部LoRA**（20-30张同一人不同角度照片） | 专属面部LoRA（核心资产） | 2~4 小时（含训练等待） |
| 3 | 配置ControlNet openpose + IP-Adapter，准备22组统一pose序列 | 姿态/人脸双控制管线 | 3~5 小时 |
| 4 | 按标准提示词结构生成第0张「愚者」验证全流程 | **首张验证通过的塔罗牌** | 1~2 小时 |
| 5 | 微调LoRA权重/提示词直到面部/风格/构图三一致 | **稳定参数配置卡** | 3~5 小时 |
| 6 | 批量生成22张大阿卡纳，人工筛选精修 | **完整塔罗牌套装** | 5~8 小时 |
| 7 | 高清修复 + 抠图 + 套版式（可画/PS/即时设计） | **商业级交付素材包** | 3~5 小时 |
| 8 | 接入抽卡小程序/私域变现/发小红书引流 | **首笔收入/种子用户** | 1~2 周 |

> **变现切入点参考**（结合林书实测与既有页面）：
> - 单次抽卡 9.9~29.9 元（微信小程序/网页/H5）
> - 全套22张高清数字藏品 99~299 元/套
> - **引流私域卖高客单玄学服务**（塔罗牌解读、运势咨询、情感挽回、定制塔罗牌）——见 [[xiaohongshu-tarot-ai-case-feishu-archive]]、[[xiaohongshu-metaphysics-high-ticket-conversion-playbook]]
> - 收徒教学 299~999 元/期（含模型包、参数表、小程序源码、变现指导）
> - 做成「塔罗牌生成工具」SaaS/小程序，收会员费/单次费——见 [[ai-voice-tts-tool-project-playbook#工具化项目变现逻辑]]
> - **账号矩阵起号**：塔罗牌美女图易爆、涨粉快、女粉精准，适合做小红书/抖音/视频号矩阵养权重、后续切换玄学/情感/美妆变现赛道——见 [[xiaohongshu-account-weight-cultivation]]、[[douyin-silver-haired-booklist-playbook]]

---

## 隐形文字引流图：新手验证「最小闭环」与「工具服务变现」的最快样本

> **「上周末刚被一波 AI 产出的藏字图刷屏，一张图在📕两天狂揽 15 万+曝光，点赞破 4000，收藏超 1000，评论 300+，更关键的是到现在热度还在持续，依旧源源不断被推流。说明平台目前对这种隐藏文字的图像识别有限，基本不做限流。这招简直就是把公域流量导到🛰️私域的利器。」** —— 玉米（2023-07-17 归档文章实测数据）

### 为什么选隐形文字引流图做第一个实战微项目

| 维度 | 说明 |
|------|------|
| **技术复用度** | 纯 `img2img + ControlNet(brightness)`，零 LoRA、零训练、零额外模型，仅需 brightness 预处理器与对应模型 |
| **验证标准客观** | **调屏幕亮度/换角度/手机拍照能否读出隐形文字**是唯一硬指标，主观审美次之，新手不易自我欺骗 |
| **变现路径极清晰** | **📕/抖音发图引流 → 私域接单定制 → 单价 9.9~99 元/条**，或做成「隐形文字生成小工具」批量售卖，或作为引流钩子卖高客单服务 |
| **平台红利期** | **2023-07 实测：📕/抖音对隐形文字识别有限、基本不限流**，早期入场享受流量红利（引用归档文章实测口径） |
| **学习曲线极短** | **零基础照着图文步骤做**，配完整参数模板，无需本地显卡，Colab/云端几分钟部署，10~30 分钟可跑通第一张可用图 |
| **可迁移性强** | 掌握 `brightness` 控制逻辑后，直接迁移到 `lineart`/`canny`/`openpose`/`depth`/`tile`/`qrcode_monster` 等所有 ControlNet 场景，包括艺术二维码、隐藏光影图、**塔罗牌多LoRA融合**、**AI 错位视觉幻术** |

### 实战复盘：玉米零基础图文教程（来源：2023-07-17 归档文章）

- **背景**：藏字图在📕刷屏，单图两天 15 万+ 曝光、4000+ 点赞、1000+ 收藏、300+ 评论，热度持续不衰，平台基本不限流
- **核心价值**：把公域流量导到私域的利器，做过内容的人都知道这价值有多香
- **核心参数组合**：
  - 大模型：任意风格模型（教程内置推荐模型）
  - ControlNet 单元：预处理器 `brightness`，模型 `control_v1p_sd15_brightness`，权重 0.8~1.0，引导结束 0.8
  - 重绘幅度：0.6~0.75（平衡载体图美观度与隐形文字清晰度）
  - 提示词：常规风格提示词 + `masterpiece, best quality, highres` + 载体图内容描述
  - **输入图**：一张载体图（风景/人像/插画等正常显示内容）+ 一张白底黑字文字图（作为隐形内容，通过 brightness 编码进亮度通道）
- **产出**：一张看起来正常的图片，调屏幕亮度/换角度/手机拍照后清晰显现隐形文字
- **关键心得**：**「隐形文字可读性是工艺底线，载体图创意是溢价空间，平台识别盲区是流量红利窗口」**

> 📎 **完整教程与参数模板**：[飞书文档](https://txtvyc0oe3h.feishu.cn/docx/U1eDdWarPojv4dxyscXcIpZunG4)——含分步演示、参数模板、载体图/文字图准备指南、成功/失败对比、批量生成思路

### 隐形文字引流图专用参数速查表（直接复用）

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| **大模型** | 教程内置推荐模型 / `revAnimated_v11`（插画风）、`ChilloutMix`（真人/写实风）、`Anything_V5`（二次元风） | 决定载体图的艺术风格基调，建议选线条干净、色块清晰的模型 |
| **ControlNet 单元** | 预处理器：`brightness`<br>模型：`control_v1p_sd15_brightness`<br>权重：0.85~1.0<br>引导开始：0.0<br>引导结束：0.8 | **核心控制单元**，将隐形文字编码进亮度通道 |
| **重绘幅度** | 0.6~0.75 | 越低越像载体图（隐形效果弱），越高越艺术（隐形效果强但载体图可能变形） |
| **采样器/步数** | DPM++ 2M Karras / 25~30 步 | 平衡速度质量 |
| **分辨率** | 512×512 / 768×768 / 1024×1024 | 正方形最稳，后续可高清修复；📕建议 3:4 或 1:1 |
| **输入图准备** | 1) 载体图：构图简洁、色块分明、留白区域多的图片（风景/极简插画/纯色背景）<br>2) 文字图：白底黑字、字体粗细适中、文字间距大、建议 512px+，字数 2-8 字最佳 | **文字图即作为 ControlNet 的 brightness 输入源**，白底黑字对比度最高、隐形效果最稳 |

### 从「跑通隐形效果」到「可交付变现」的最短动作清单

| 步骤 | 动作 | 产出 | 耗时 |
|------|------|------|------|
| 1 | 打开教程飞书文档，按步骤配置 Colab/本地 WebUI，加载 brightness 模型 | 可用的 SD 环境 | 5~10 分钟 |
| 2 | 准备一张「简洁载体图」+ 一张「白底黑字文字图」 | 两张输入图 | 5 分钟 |
| 3 | 按参数表填入 ControlNet brightness 设置，上传两图，生成 5~10 张 | 1~3 张隐形文字清晰可读的成品 | 10~20 分钟 |
| 4 | 手机调屏幕最高亮度/换角度/拍照验证隐形文字清晰可读 | **验证通过的成品图** | 1 分钟 |
| 5 | 用美图秀秀/可画/佐糖合成「对比展示图」（正常态 vs 高亮度/拍照态） | 成品图 + 对比演示图/视频 | 5 分钟 |
| 6 | 发📕/抖音/视频号：配文「调亮度看隐藏彩蛋/调屏幕亮度有惊喜」 | **首批种子流量/私域咨询**（实测单图 15 万+ 曝光） | 5 分钟 |
| 7 | 接第一单：确认客户需求的载体图+隐形文字 → 复用参数出图 → 交付 | **第一笔收入** | 15~30 分钟/单 |

> **变现切入点参考**（结合归档文章实测与既有页面）：
> - 单条定制 9.9~29.9 元（闲鱼/淘宝/📕私信/抖音私信）
> - 批量包装 99~299 元/10 条（企业隐形口号、活动物料、情侣/闺蜜专属隐形照片）
> - **引流私域卖高客单服务**（AI 头像、AI 绘画教学、社群会员、定制周边、情感咨询）——见 [[artistic-qr-code-as-traffic-tool#圈层杠杆与表达者红利]]、[[xiaohongshu-private-message-diversion-playbook]]
> - 做成「一键生成」小工具/网页/小程序/Colab 封装，收会员费/单次费——见 [[ai-voice-tts-tool-project-playbook#工具化项目变现逻辑]]
> - **账号养成/矩阵起号**：隐形文字图易爆、涨粉快，适合做📕/抖音账号矩阵养权重、后续切换变现赛道——见 [[xiaohongshu-account-weight-cultivation]]、[[douyin-bluev-zero-fans-free-playbook]]

---

## 隐藏光影图：新手验证「最小闭环」与「工具服务变现」的零门槛样本

> **「无需本地部署、Colab云端跑通、ControlNet亮度模型实操隐藏光影效果，隐藏光影图是验证『工具服务变现』与『最小闭环』的完美新手微项目：零门槛、反馈快、可视化验证、可直接引流变现。」**

### 为什么选隐藏光影图做第一个实战微项目

| 维度 | 说明 |
|------|------|
| **技术复用度** | 纯 `img2img + ControlNet(brightness)`，零 LoRA、零训练、零额外模型，仅需 brightness 预处理器与对应模型 |
| **验证标准客观** | **换角度/打光后能否浮现隐藏图案**是唯一硬指标，主观审美次之，新手不易自我欺骗 |
| **变现路径清晰** | 朋友圈/小红书/抖音发图引流 → 私域接单定制 → 单价 9.9~99 元/条，或做成「隐藏光影生成小工具」批量售卖，或作为引流钩子卖高客单服务 |
| **学习曲线极短** | **无需本地显卡**，Colab/云端几分钟部署，按教程 10~30 分钟可跑通第一张可用图（实证：侠狼飞书教程「打开就能用，整个过程几分钟就能搞定」） |
| **可迁移性强** | 掌握 `brightness` 控制逻辑后，直接迁移到 `lineart`/`canny`/`openpose`/`depth`/`tile`/`qrcode_monster` 等所有 ControlNet 场景，包括艺术二维码、隐形文字引流图、**塔罗牌多LoRA融合**、**AI 错位视觉幻术** |

### 实战复盘：侠狼零基础 Colab 云端教程（来源：归档文章）

- **背景**：Stable Diffusion 对电脑配置要求高，大多数新手机器跑不起来，连第一步都迈不过去
- **解法**：**不用在自己电脑上折腾，不用下载任何模型，打开 Colab 链接就能用，整个过程几分钟搞定，成本几块钱**
- **核心参数组合**：
  - 大模型：任意风格模型（如 `revAnimated`、`ChilloutMix`、`Anything`、教程内置模型）
  - ControlNet 单元：预处理器 `brightness`，模型 `control_v1p_sd15_brightness`，权重 0.8~1.0，引导结束 0.8
  - 重绘幅度：0.6~0.75（平衡艺术性与隐藏效果）
  - 提示词：常规风格提示词 + `masterpiece, best quality, highres` + 隐藏内容描述
  - **输入图**：一张普通图片（作为正常显示内容）+ 一张黑白图案图（作为隐藏内容，通过 brightness 编码进亮度通道）
- **产出**：一张看起来正常的图片，手机手电筒照射/换角度/调亮度后浮现隐藏图案/文字
- **关键心得**：**「隐藏效果可验证性是工艺底线，创意内容是溢价空间」**

> 📎 **完整教程与 Colab 链接**：[飞书文档](https://vchmk6v2g8.feishu.cn/docx/GvF7drKbaoxkrsxnwFNc51whn0K)——含分步演示、参数模板、Colab 部署链接、成功/失败对比、批量生成脚本

### 隐藏光影图专用参数速查表（直接复用）

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| **大模型** | 教程内置模型 / `revAnimated_v11`（插画风）、`ChilloutMix`（真人/写实风）、`Anything_V5`（二次元风） | 决定正常显示时的艺术风格基调 |
| **ControlNet 单元** | 预处理器：`brightness`<br>模型：`control_v1p_sd15_brightness`<br>权重：0.85~1.0<br>引导开始：0.0<br>引导结束：0.8 | **核心控制单元**，将隐藏图案编码进亮度通道 |
| **重绘幅度** | 0.6~0.75 | 越低越像原图（隐藏效果弱），越高越艺术（隐藏效果强但正常图可能变形） |
| **采样器/步数** | DPM++ 2M Karras / 25~30 步 | 平衡速度质量 |
| **分辨率** | 512×512 / 768×768 / 1024×1024 | 正方形最稳，后续可高清修复 |
| **输入图准备** | 1) 正常显示图：任意风格图片<br>2) 隐藏内容图：高对比度黑白图案/文字，白底黑字/黑底白字均可，建议 512px+ | 隐藏内容图即作为 ControlNet 的 brightness 输入源 |

### 从「跑通隐藏效果」到「可交付变现」的最短动作清单

| 步骤 | 动作 | 产出 | 耗时 |
|------|------|------|------|
| 1 | 打开教程 Colab 链接，按步骤运行单元格（无需注册/登录/下载） | 可用的 SD WebUI 云端实例 | 3~5 分钟 |
| 2 | 准备一张「正常图」+ 一张「隐藏内容黑白图」 | 两张输入图 | 5 分钟 |
| 3 | 按参数表填入 ControlNet brightness 设置，上传两图，生成 5~10 张 | 1~3 张隐藏效果明显的成品 | 10~20 分钟 |
| 4 | 手机手电筒照射/调屏幕亮度/换角度验证隐藏内容浮现 | **验证通过的成品图** | 1 分钟 |
| 5 | 用美图秀秀/可画/佐糖合成「对比展示图」（正常态 vs 手电筒照射态） | 成品图 + 对比演示图/视频 | 5 分钟 |
| 6 | 发小红书/朋友圈/抖音/视频号：配文「手电筒照一下/隐藏彩蛋」 | 首批种子流量/咨询 | 5 分钟 |
| 7 | 接第一单：确认客户需求的正常图+隐藏内容 → 复用参数出图 → 交付 | **第一笔收入** | 15~30 分钟/单 |

> **变现切入点参考**：
> - 单条定制 9.9~29.9 元（闲鱼/淘宝/小红书私信/抖音私信）
> - 批量包装 99~299 元/10 条（企业名片隐藏码、活动物料、婚礼请柬彩蛋）
> - 引流私域卖高客单服务（AI 头像、AI 绘画教学、社群会员、定制周边）——见 [[artistic-qr-code-as-traffic-tool#圈层杠杆与表达者红利]]
> - 做成「一键生成」小工具/网页/小程序/Colab 封装，收会员费/单次费——见 [[ai-voice-tts-tool-project-playbook#工具化项目变现逻辑]]

---

## 艺术二维码：新手验证「最小闭环」与「工具服务变现」的最佳样本

> **「从零配置到可交付成品，艺术二维码是验证『工具服务变现』与『最小闭环』的完美新手项目：门槛低、反馈快、可扫码验证、可直接引流变现。」**

### 为什么选艺术二维码做第一个实战项目

| 维度 | 说明 |
|------|------|
| **技术复用度** | 纯 `img2img + ControlNet(brightness/qrcode_monster)`，零 LoRA、零训练、零额外模型 |
| **验证标准客观** | **能不能扫码**是唯一硬指标，主观审美次之，新手不易自我欺骗 |
| **变现路径清晰** | 朋友圈/小红书发图引流 → 私域接单定制 → 单价 9.9~99 元/条，或做成「二维码生成小工具」批量售卖 |
| **学习曲线短** | 网吧电脑/入门显卡 2~4 小时可跑通第一张可用图（实证：归档作者本地停电去网吧突击，半天出数百张效果图） |
| **可迁移性强** | 掌握 `brightness`/`qrcode_monster` 控制逻辑后，直接迁移到 `lineart`/`canny`/`openpose`/`depth`/`tile` 等所有 ControlNet 场景、**多LoRA融合**、**AI 错位视觉幻术** |

### 实战复盘：零基础网吧突击记录（来源：归档文章）

- **背景**：本地大面积停电，个人电脑跑不动 SD，零 SD 基础
- **动作**：去网吧，按圈友经验帖一步步装秋叶整合包、下模型、配 ControlNet、调参数
- **核心参数组合**：
  - 大模型：任意风格模型（如 `revAnimated`、`ChilloutMix`、`Anything`）
  - ControlNet 单元 1：预处理器 `brightness`，模型 `control_v1p_sd15_brightness`，权重 0.8~1.0，引导结束 0.8
  - ControlNet 单元 2（可选，增强识别率）：预处理器 `none`，模型 `qrcode_monster`，权重 0.6~0.8
  - 重绘幅度：0.6~0.75（平衡艺术性与可识别性）
  - 提示词：常规风格提示词 + `masterpiece, best quality, highres`
- **产出**：半天生成数百张，筛选出几十张**手机微信/支付宝直接扫码通过**的艺术二维码
- **关键心得**：**「扫码可用性是工艺底线，艺术性是溢价空间」**（引用 [[artistic-qr-code-as-traffic-tool]] 核心判断）

> 📎 **完整案例库与分步演示**：[飞书文档](https://i2iygt5qes.feishu.cn/docx/UfoMdnVv7o6E0YxdUcuchWQnnfd)——含 20+ 风格案例、参数截图、失败对比、扫码验证录屏、批量生成脚本

### 艺术二维码专用参数速查表（直接复用）

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| **大模型** | `revAnimated_v11`（插画风）、`ChilloutMix`（真人/写实风）、`Anything_V5`（二次元风） | 决定艺术风格基调 |
| **ControlNet 单元 1** | 预处理器：`brightness`<br>模型：`control_v1p_sd15_brightness`<br>权重：0.85<br>引导开始：0.0<br>引导结束：0.8 | **核心控制单元**，保留二维码亮度结构 |
| **ControlNet 单元 2（推荐）** | 预处理器：`none`<br>模型：`qrcode_monster`（需额外下载）<br>权重：0.7<br>引导结束：0.75 | **增强识别率**，配合 brightness 双保险 |
| **重绘幅度** | 0.6~0.75 | 越低越像原码（识别率高），越高越艺术（识别率低） |
| **采样器/步数** | DPM++ 2M Karras / 25~30 步 | 平衡速度质量 |
| **分辨率** | 768×768 或 512×512 | 二维码建议正方形，后续可高清修复 |
| **二维码源图** | 高对比度、白底黑块、纠错级 H、尺寸 ≥ 400px | 用 [qrbtf.com](https://qrbtf.com) 或 [goqr.me](https://goqr.me) 生成，**务必真机测试能扫**再进 SD |

### 从「跑通扫码」到「可交付变现」的最短动作清单

| 步骤 | 动作 | 产出 | 耗时 |
|------|------|------|------|
| 1 | 生成高纠错级二维码源图（H 级，400px+） | `qrcode_source.png` | 5 分钟 |
| 2 | 按上表参数跑 20~50 张，真机微信/支付宝扫码验证 | 3~5 张可扫码通过的成品 | 30~60 分钟 |
| 3 | 用 PS/可画/佐糖把成品合成「应用场景图」（名片、海报、包装袋、手机壳） | 成品图 + 场景合成图 | 15 分钟 |
| 4 | 发小红书/朋友圈/视频号：配文「扫码试试/定制同款」 | 首批种子流量/咨询 | 10 分钟 |
| 5 | 接第一单：确认客户链接/内容 → 换二维码源图 → 复用参数出图 → 交付 | **第一笔收入** | 30 分钟/单 |

> **变现切入点参考**：
> - 单条定制 9.9~29.9 元（闲鱼/淘宝/小红书私信）
> - 批量包装 99~299 元/10 条（企业名片、活动物料）
> - 引流私域卖高客单服务（AI 头像、AI 绘画教学、社群会员）——见 [[artistic-qr-code-as-traffic-tool#圈层杠杆与表达者红利]]
> - 做成「一键生成」小工具/网页/小程序，收会员费/单次费——见 [[ai-voice-tts-tool-project-playbook#工具化项目变现逻辑]]

---

## 三大变现案例复盘：同一闭环、不同参数微调

### 线下实物定制：帆布袋/ T 恤/鼠标垫/包装盒

- **变现逻辑**：网页写提示词 → 生成图片 → 发给商家制作 → 等货。对随机性容忍度高，只需会基础 txt2img/img2img 即可。
- **案例**：樱花建筑插画印帆布袋，媳妇实用出街，客单价可覆盖设计+制作成本。
- **关键点**：成品图引流（把图片与实物结合，让用户更直观），可参考 [[xiaohongshu-avatar-wallpaper-monetization-archive]] 中「成品图+私域引流」打法。
- **工具链**：SD WebUI → 佐糖/美图秀秀/可画抠图 → 印刷厂/按需印刷平台。

### 头像/壁纸快速制作：二次元⇄三次元、风格迁移

- **变现逻辑**：单张 9.9~99 元，或引流私域做高客单定制（真人模特/宠物模型/全家福风格化）。
- **核心组合**：`img2img + ControlNet(lineart/canny/openpose)` + 换大模型（真人向/二次元向）。
- **实操细节**：
  - **动漫转真人**：大模型选 `chilloutmix`/`Realistic Vision`，预处理器 `lineart_realistic` + `canny`，勾选面部修复，重绘幅度 0.63。
  - **真人转动漫**：大模型选 `Anything`/`Counterfeit`/`ReV Animated`，预处理器 `lineart_coarse` + `canny`，**不勾选**面部修复。
  - **历史人物还原/四维彩超风格**：同理，只换大模型与提示词（见下文参数复刻区）。
- **批量化**：配合 [[stable-diffusion-colab-batch]] 多实例并行，或本地脚本循环，人工筛选交付。

### 四维彩超/治愈系插画/盲盒风等爆款风格复刻

- **变现逻辑**：蹭热点风格做引流素材、卖提示词/模型包、接定制单。
- **核心逻辑**：**大模型决定整体画风，LoRA 在基础上做精细化训练**。熟练玩家准备一套模型库，按场景切换。
- **参数复刻见下文「商用模型库与爆款风格参数表」**。

### 塔罗牌美女抽卡多LoRA融合：玄学赛道商业化标杆

- **变现逻辑**：标准化22张大阿卡纳 → 接入抽卡小程序/私域变现 → 高客单玄学服务/收徒/数字藏品。
- **核心优势**：**人物一致性极强（面部LoRA+IP-Adapter双保险）、风格统一（风格LoRA锁定）、可交互（抽卡玩法）、女粉精准（小红书/抖音/视频号高转化）**。
- **林书30小时实证**：从零基础到完整商业级塔罗牌套装，掌握多LoRA融合核心技能，可直接迁移到虚拟模特、IP角色、电商主图等商业场景。
- **工具链**：SD WebUI + 多LoRA + ControlNet(openpose+canny+IP-Adapter) → 高清修复 → 可画/PS套版式 → 小程序/H5/私域交付。

### AI 错位视觉幻术：短视频爆款赛道商业化标杆

- **变现逻辑**：三步法标准化生产 → 矩阵号分发 → 爆款复制 → 多重变现（流量分成/星图广告/课程/素材包/私域高客单）。
- **核心优势**：**制作标准化程度极高（三步法）、爆发力极强（百万/千万播放实证）、四大方向全覆盖（景观/二次元/建筑/表情包）、模型资源包开箱即用**。
- **吴东子实证**：投入数天拆解全网幻术玩法，形成可操作标准流程，多条百万/千万播放案例，模型资源包已打包分享。
- **工具链**：SD WebUI + ControlNet 多单元组合(brightness+canny/depth/openpose/lineart/mlsd) → 高清修复 → 图生视频/剪映合成 → 多平台分发 → 变现闭环。

---

## 商用模型库与爆款风格参数表（可直接拿去用）

### 大模型（Checkpoint）推荐清单

| 类别 | 模型名 | Civitai 链接 | 适用场景 |
|------|--------|--------------|----------|
| **3D 写实/真人向** | ChilloutMix | https://civitai.com/models/6424 | 真人头像、模特换装、四维彩超、历史人物还原、**塔罗牌美女**、**AI 幻术表情包/真人向** |
| | Realistic Vision V2.0 | https://civitai.com/models/4201 | 高质感真人、商业人像 |
| | majicMIX realistic | https://civitai.com/models/43331 | 亚裔真人、电商模特 |
| **2D/插画/动漫** | Anything V5 | https://civitai.com/models/9409 | 通用二次元、角色扮演、**AI 幻术二次元方向** |
| | Counterfeit XL | https://civitai.com/models/4468 | 扁平插画、轻小说封面 |
| | ReV Animated | https://civitai.com/models/7371 | 治愈系、吉卜力风、半写实插画 |
| **艺术二维码/隐藏光影/隐形文字/塔罗牌/AI 幻术友好** | revAnimated_v11 | https://civitai.com/models/7371 | 插画风二维码、治愈风二维码、隐藏光影图、隐形文字引流图、**塔罗牌插画风**、**AI 幻术自然景观/建筑方向** |
| | DreamShaper 8 | https://civitai.com/models/4384 | 通用性强、兼容多风格二维码/隐藏光影/隐形文字/**AI 幻术建筑/赛博/通用方向** |

> **模型切换操作**：左上角下拉选模型 → 点右侧刷新按钮（无需重启）。LoRA 在下方 `LoRA` 标签页勾选，自动填入提示词格式 `<lora:名称:权重>`。

### LoRA 推荐清单（风格/人物/服饰微调）

| LoRA 名称 | Civitai 链接 | 适用场景 | 建议权重 |
|-----------|--------------|----------|----------|
| 墨心 MoXin | https://civitai.com/models/12597 | 汉服、古风人物 | 0.7~0.9 |
| 汉服 LoRA | https://civitai.com/models/15365 | 传统服饰细节 | 0.6~0.8 |
| 吉卜力 Studio Ghibli | https://civitai.com/models/6526 | 治愈系插画、壁纸 | 0.6~0.8 |
| 盲盒 Blindbox | https://civitai.com/models/25995 | 盲盒手办风、周边设计 | 0.7~1.0 |
| **塔罗牌专用 LoRA** | 见林书飞书文档 | **Tarot Style / Medieval Fantasy / Renaissance Dress / Mystic Accessories / Tarot Symbols** | **0.5~0.8（按类别分级）** |
| **AI 幻术专用 LoRA** | 见吴东子飞书文档资源包 | **Cyberpunk Distortion / Optical Illusion / Escher Geometry / Meme Style / Surreal Landscape** | **0.6~0.8（按方向选用）** |
| 更多商用 LoRA | 见 [[stable-diffusion-lora-finetuning-playbook#商用-lora-推荐库]] | 单件服装训练、真人模特定制 | — |

### 爆款风格参数复刻表（直接复制可用）

#### ① 治愈系插画（📕 爆款风格）
- **大模型**：`revAnimated_v11`
- **LoRA**：`墨心 (0.8)` + `吉卜力 (0.7)`
- **提示词**：按常规插画提示词写，风格由模型+LoRA 接管

#### ② 四维彩超/新生儿真实风
- **大模型**：`braBeautifulRealistic_v40`
- **正向提示词**：
  ```
  (Best quality, masterpiece), ultra high res, (photorealistic), raw photo,
  a newborn baby who has just been born is sleeping peacefully. The photo is realistic and captured through photography with a simple background. There are numerous authentic details in the photo, including the pores on the baby's skin, realistic hair, and the use of natural lighting or artificial lighting through a daylight-simulating bulb, highlighting the baby's features. The photo has no black borders, providing a full view of the baby and its surroundings.
  ```
- **重绘幅度**：0.6
- **Steps**：31，采样器：`DPM++ 2M Karras`
- **无 ControlNet**（纯 img2img 重绘）

#### ③ 历史人物还原（韩愈案例）
- **大模型**：`chilloutmix_NiPrunedFp32Fix`
- **正向提示词**：
  ```
  (Best quality, masterpiece), ultra high res, (photorealistic), raw photo,
  1 old man, solo, male focus, facial hair, Red phoenix eye, mustache, beard, hanfu,
  (raised eyebrows), hat, simple background, black hair, black eyes, upper body
  ```
- **负向提示词**：`lineart, motion lines`
- **重绘幅度**：0.63
- **ControlNet**：预处理器 `lineart_realistic`，模型 `canny`

#### ④ 动漫转真人/真人转动漫通用模板
| 方向 | 大模型 | 预处理器 | 模型 | 面部修复 | 重绘幅度 |
|------|--------|----------|------|----------|----------|
| 二次元→三次元 | ChilloutMix / Realistic Vision | `lineart_realistic` / `lineart_coarse` | `canny` | **开** | 0.6~0.9 |
| 三次元→二次元 | Anything / Counterfeit / ReV Animated | `lineart_coarse` | `canny` | **关** | 0.6~0.9 |

#### ⑤ 艺术二维码通用模板
| 风格 | 大模型 | ControlNet 单元 1 | ControlNet 单元 2 | 重绘幅度 | 备注 |
|------|--------|-------------------|-------------------|----------|------|
| 插画/治愈风 | revAnimated_v11 | brightness + control_v1p_sd15_brightness (0.85) | qrcode_monster (0.7) | 0.65 | 最稳、识别率最高 |
| 写实/真人风 | ChilloutMix | brightness + control_v1p_sd15_brightness (0.9) | qrcode_monster (0.75) | 0.7 | 需多跑几张筛选 |
| 二次元/动漫风 | Anything_V5 | brightness + control_v1p_sd15_brightness (0.8) | qrcode_monster (0.65) | 0.6 | 线条感强、易识别 |
| 暗黑/赛博朋克 | DreamShaper 8 | brightness + control_v1p_sd15_brightness (0.85) | qrcode_monster (0.7) | 0.7 | 高对比度风格识别率较好 |

#### ⑥ 隐藏光影图通用模板
| 风格 | 大模型 | ControlNet 单元 | 重绘幅度 | 备注 |
|------|--------|-----------------|----------|------|
| 插画/治愈风 | revAnimated_v11 | brightness + control_v1p_sd15_brightness (0.85) | 0.65 | 正常图美观、隐藏效果稳 |
| 写实/真人风 | ChilloutMix | brightness + control_v1p_sd15_brightness (0.9) | 0.7 | 适合人像类隐藏 |
| 二次元/动漫风 | Anything_V5 | brightness + control_v1p_sd15_brightness (0.8) | 0.6 | 线条感强、隐藏轮廓清晰 |
| 暗黑/赛博朋克 | DreamShaper 8 | brightness + control_v1p_sd15_brightness (0.85) | 0.7 | 高对比度、隐藏效果强 |

#### ⑦ 隐形文字引流图通用模板
| 风格 | 大模型 | ControlNet 单元 | 重绘幅度 | 备注 |
|------|--------|-----------------|----------|------|
| 极简插画/留白风 | revAnimated_v11 | brightness + control_v1p_sd15_brightness (0.9) | 0.65 | **载体图留白多、文字最清晰、📕/抖音最易爆** |
| 风景/摄影风 | ChilloutMix / Realistic Vision | brightness + control_v1p_sd15_brightness (0.85) | 0.7 | 适合风景照片藏文字、真实感强 |
| 二次元/动漫风 | Anything_V5 | brightness + control_v1p_sd15_brightness (0.8) | 0.6 | 线条感强、隐形文字轮廓清晰 |
| 暗黑/赛博朋克 | DreamShaper 8 | brightness + control_v1p_sd15_brightness (0.85) | 0.7 | 高对比度、隐形效果强、适合科技/游戏风 |

#### ⑧ 塔罗牌美女抽卡多LoRA融合模板（新增）
| 风格 | 大模型 | 面部LoRA | 风格LoRA | 服饰LoRA | ControlNet组合 | 重绘幅度 | 备注 |
|------|--------|----------|----------|----------|----------------|----------|------|
| **半写实真人风（主推）** | ChilloutMix / Realistic Vision V5 | 专属面部 0.9 | Tarot Style 0.7 | Renaissance Dress 0.6 | openpose(1.0)+IP-Adapter(0.8) | 0.6 | **商业级交付标配、人物一致性最强** |
| 油画古典风 | DreamShaper 8 | 专属面部 0.85 | Oil Painting 0.75 | Medieval Fantasy 0.65 | openpose(1.0)+canny(0.6) | 0.65 | 适合高客单艺术藏品 |
| 二次元插画风 | Anything_V5 / Counterfeit | 专属面部 0.8 | Anime Tarot 0.7 | Mystic Accessories 0.6 | openpose(0.9)+IP-Adapter(0.7) | 0.55 | 适合年轻女性向、周边产品 |
| 赛博神秘风 | revAnimated_v11 | 专属面部 0.85 | Cyber Tarot 0.7 | Tech Wear 0.6 | openpose(1.0)+depth(0.5) | 0.6 | 适合科技/游戏联名、NFT |

#### ⑨ AI 错位视觉幻术四大方向模板（新增）
| 方向 | 大模型 | CN 单元 1 | CN 单元 2 | CN 单元 3 | CN 单元 4 | 视频合成工具 | 重绘幅度 |
|------|--------|-----------|-----------|-----------|-----------|-------------|----------|
| **自然景观错位** | revAnimated_v11 | brightness(0.95) | canny(0.8) | depth(0.75) | - | Runway/Pika/SVD | 0.65 |
| **二次元风格错位** | Anything_V5 | brightness(0.9) | lineart_realistic(0.85) | openpose(0.9) | - | LeiaPix/剪映 | 0.6 |
| **建筑结构错位** | DreamShaper 8 | brightness(0.85) | canny(0.9) | depth(0.8) | mlsd(0.7) | Runway/Pika/SVD | 0.65 |
| **表情包错位** | ChilloutMix | brightness(0.8) | openpose_full(1.0) | canny(0.7) | - | **剪映关键帧/表情包生成器** | 0.55 |

---

## ControlNet 预处理器选择速查（更新版）

归档分享时 ControlNet 频繁更新，预处理器迭代快。**建议及时更新**：秋叶启动器点「更新」；星空包等手动装的进 `extensions/sd-webui-controlnet` 右键 `Git Bash Here` 执行 `git pull`。

### 常用预处理器 → 适用场景映射表

| 预处理器 | 对应模型 | 保留结构 | 典型场景 |
|----------|----------|----------|----------|
| `lineart_coarse` / `lineart_realistic` | `control_v11p_sd15_lineart` | 粗/细线稿 | 线稿上色、风格迁移、动漫⇄真人、**AI 幻术二次元/表情包线稿锁定** |
| `canny` | `control_v11p_sd15_canny` | 边缘轮廓 | 构图锁定、建筑/产品结构保持、**塔罗牌版式锁定**、**AI 幻术自然景观/建筑/表情包边缘锁定** |
| `openpose` / `openpose_full` | `control_v11p_sd15_openpose` | 人体姿态/手势/面部 | 动作迁移、姿态固定、换装保持姿势、**塔罗牌人物姿态序列**、**AI 幻术表情包/角色姿态锁定** |
| `depth` / `depth_leres` | `control_v11f1p_sd15_depth` | 空间深度 | 室内设计、建筑透视、复杂场景空间感、**AI 幻术自然景观/建筑空间穿越感** |
| `tile` | `control_v11f1e_sd15_tile` | 高频细节/局部 | 高清修复、局部重绘、纹理增强（见 [[stable-diffusion-advanced-practical-guide#高清修复与局部重绘]]） |
| `mlsd` | `control_v11p_sd15_mlsd` | 直线/几何结构 | 室内/建筑线框、家具边缘、**AI 幻术建筑几何结构锁定** |
| `seg` / `seg_ofade20k` | `control_v11p_sd15_seg` | 语义分割区域 | 区域级控制、换天空/换地面/局部替换 |
| **`brightness`** | **`control_v1p_sd15_brightness`** | **亮度/二维码模块/隐藏图案/隐形文字/错位核心** | **艺术二维码核心控制、隐藏光影图核心控制、隐形文字引流图核心控制、塔罗牌/幻术亮度结构保持** |
| **`none` + `qrcode_monster`** | **`qrcode_monster`（外部模型）** | **二维码几何结构** | **艺术二维码增强识别率** |
| **`ip-adapter` / `ip-adapter_faceid`** | **`ip-adapter_sd15` / `ip-adapter-faceid`** | **人脸身份/图像特征** | **塔罗牌/虚拟模特/IP角色人脸一致性双保险** |

> **中文汉化包**：秋叶包用户可把汉化文件复制到 `extensions\stable-diffusion-webui-localization-zh_CN\localizations` 目录，预处理器列表即显示中文名。

---

## 风格复刻/模仿爆款的标准化动作

> **「看到好风格想复刻，核心是找到对应模型。大模型决定整体画风，LoRA 则在大模型基础上针对人物或风格做精细化训练。」**

### 三步复刻法

1. **找模型**：在 Civitai/哩布哩布/Toast 等模型站搜关键词（风格名+作者名），或用 [[ai-art-prompt-reverse-engineering]] 方法从成品图反推模型+提示词。
2. **跑基线**：只加载该大模型+对应 LoRA，用通用提示词（如 `masterpiece, best quality, 1girl, solo`）出 10~20 张，观察底色是否对味。
3. **微调参数**：固定模型，只调 `提示词细节`、`ControlNet 预处理器类型`、`重绘幅度` 三个变量，单变量对比，锁定最稳参数组合。

### 多LoRA融合复刻进阶法（塔罗牌实证新增）

1. **拆解目标风格**：识别「人物身份」「艺术风格」「服饰道具」三层LoRA需求
2. **配置专属面部LoRA**：训练/获取核心人物LoRA，权重锁定 0.8~1.0
3. **叠加风格LoRA**：1-2个风格LoRA，总权重 0.6~0.8，触发词隔离
4. **点缀服饰LoRA**：按差异化需求添加，单个 0.5~0.7，总和≤1.0
5. **ControlNet三件套**：openpose锁姿态 + canny锁构图 + IP-Adapter锁人脸
6. **单变量迭代**：每次只调一个LoRA权重或一个CN参数，建立参数-效果对照表

### AI 幻术复刻进阶法（吴东子实证新增）

1. **选对素材**：蹭热梗/二创爆款/经典IP/高赞风景/经典建筑/热门表情包
2. **图像抠取分层**：主体/背景/前景分层，准备干净输入图
3. **按方向套参数卡**：四大方向参数表直接套用，仅换大模型与输入图
4. **ControlNet多单元组合**：brightness核心+方向专用(2-3个单元)，单变量微调
5. **批量生成关键帧**：固定种子批量出图，筛选错位效果最佳的3-5帧
6. **视频合成工具选型**：按方向选Runway/Pika/SVD/LeiaPix/剪映，合成5-15秒短视频

### 避坑清单

- ❌ 不要在没跑通基线前就叠加多个 LoRA/ControlNet/脚本
- ❌ 不要用训练步数极少（<500 steps）或未标注触发词的 LoRA
- ❌ 不要在商单中直接用未验证的「最新版」预处理器/模型，先在测试环境跑通
- ❌ **多LoRA融合时，面部LoRA权重<0.7、风格LoRA>3个、触发词冲突、缺少ControlNet双保险**
- ❌ **AI 幻术时，单素材单方向跑通前不贪多、不蹭不熟悉的热梗、视频合成工具不选错**
- ✅ 建立个人「模型-参数-场景」对照表，复用即可（参考 [[stable-diffusion-advanced-practical-guide#工作流沉淀]]）

---

## 后处理与交付：抠图、成品图、实物落地、视频合成

### 抠图工具链（选熟悉、能解决问题的即可）

| 工具 | 形式 | 优点 | 适用场景 |
|------|------|------|----------|
| 佐糖 (picwish.cn) | 网页版 | 免费、批量、自动识别主体 | 头像、单品、人像主体分离 |
| 美图秀秀 | 客户端/网页 | 熟悉度高、有精细抠图笔 | 需手动微调边缘 |
| 可画 / 即时设计 / MasterGo | 网页设计工具 | 矢量导出、直接套版式 | 海报、包装、名片、塔罗牌版式排版 |
| Photoshop (Beta) 生成式填充 | 本地 | AI 补全背景、换背景一键搞定 | 复杂背景替换、比例调整（见 [[ps-generative-fill-practical-playbook]]） |

### 视频合成工具链（AI 幻术专用）

| 工具 | 适用方向 | 优点 | 学习成本 |
|------|----------|------|----------|
| Runway Gen-2 | 自然景观/建筑/通用 | 质量最高、运动自然、支持图生视频/文生视频 | 中（需梯子、有免费额度） |
| Pika Labs | 自然景观/建筑/通用 | Discord/网页可用、中文支持较好、免费额度大 | 低 |
| Stable Video Diffusion (SVD) | 自然景观/建筑/通用 | 开源、可本地部署、无限制 | 高（需显存8G+、配置复杂） |
| LeiaPix Converter | 二次元/插画/深度动效 | 免费、2D转3D深度动画、一键出视频 | 极低 |
| 剪映专业版 | 表情包/关键帧动画/通用剪辑 | 国产免费、关键帧动画强、素材库丰富、模板多 | 低 |

### 成品图/视频引流纪律

> **「若需引流，建议出成品图，即把图片与产品结合，让用户更直观。比如加到包装袋、杯子上等，可自由发挥。」**

- 头像/壁纸类：直接发高清大图 + 水印/签名
- 实物定制类：**必须产出「实物合成图/实拍图」** → 发小红书/朋友圈/视频号 → 私域成交
- 艺术二维码类：**必须录制/截图「真机扫码通过」视频/图** → 发内容引流 → 私域成交（见 [[artistic-qr-code-as-traffic-tool#扫码可用性的工艺底线]]）
- 隐藏光影图类：**必须录制/截图「手电筒照射/换角度浮现隐藏内容」视频/图** → 发内容引流 → 私域成交（核心卖点即「反差感」）
- **隐形文字引流图类：必须录制/截图「调屏幕亮度/换角度/手机拍照显现隐形文字」视频/图** → 发📕/抖音/视频号引流 → 私域成交（核心卖点即「反差感+隐私感」，实测单图 15 万+ 曝光）
- **塔罗牌抽卡类：必须录制/截图「抽卡动画/翻牌效果/完整牌面展示」视频/图** → 发小红书/抖音/视频号引流 → 私域成交（核心卖点即「互动感+神秘感+美女IP」，女粉精准高转化）
- **AI 幻术视频类：必须发布「完整短视频+制作过程/参数卡/素材包」组合内容** → 发抖音/视频号/小红书/快手引流 → 私域成交（核心卖点即「视觉冲击+神秘感+可复制性」，泛娱乐粉极易爆、涨粉快）
- 合成实物图可用 PS/可画/即时设计套模板，或用 [[ai-ecommerce-mj-model-production]] 中的 `PS 创成式填充` 一键换背景/调比例

---

## 从入门到接单的最短路径建议（更新版·含四大微项目+AI幻术进阶路径）

| 阶段 | 目标 | 关键动作 | 预估耗时 | 对应页面 |
|------|------|----------|----------|----------|
| **0. 环境就绪** | 能稳定出图 | **Colab/云端零门槛启动**（推荐新手首选）或本地部署/网吧跑通 WebUI，装好 ControlNet、汉化包、常用大模型 3~5 个、**下载 brightness/qrcode_monster/IP-Adapter/canny/depth/openpose/mlsd 模型** | 0.5~2 天 | [[stable-diffusion-colab-batch]]、[[stable-diffusion-advanced-practical-guide#本地部署与整合包]] |
| **1. 闭环跑通** | 完成 5 个微项目的「参考图→成品图/视频」 | 按本页「五大微项目」（**隐形文字引流图、隐藏光影图、艺术二维码、塔罗牌多LoRA融合、AI 错位视觉幻术**）各复刻 1 遍，产出成品并尝试**文字验证/手电筒验证/扫码验证/抽卡演示/视频发布测流量** | 1~14 天 | 本页五大微项目参数表、侠狼/玉米/林书/吴东子飞书教程、艺术二维码飞书案例库 |
| **2. 风格定型** | 拿得出手的 1~2 个招牌风格 | 用「三步复刻法」锁定 2 套「模型+LoRA+参数」组合，建立参数卡片（**必须含 1 套亮度模型参数 + 1 套多LoRA融合参数 + 1 套 AI 幻术参数**） | 3~14 天 | [[ai-art-prompt-reverse-engineering]]、本页参数表 |
| **3. 最小变现** | 收到第一笔钱 | 发成品图/验证视频引流（📕/抖音/朋友圈/闲鱼/视频号），接 1~3 单低价定制（9.9~99 元），跑通「沟通需求→出图/制视频→修图/剪辑→交付→收款」全流程（**推荐先接隐形文字引流图单，验证最快；次选艺术二维码/隐藏光影图；进阶挑战塔罗牌多LoRA融合/AI 幻术视频，单价更高、私域转化更强、爆发力更强**） | 1~4 周 | [[ai-service-first-deal-loop]]、[[xiaohongshu-avatar-wallpaper-monetization-archive]]、[[artistic-qr-code-as-traffic-tool]]、[[xiaohongshu-tarot-ai-case-feishu-archive]]、[[ai-visual-dislocation-viral-video-playbook]]、归档文章实测数据 |
| **4. 标准化/放大** | 稳定接单/招学徒/做课 | 沉淀 SOP、训练专属 LoRA（真人模特/单品服饰/塔罗牌面部/幻术专用风格）、上 ControlNet 进阶（姿态/分块/高清修复/亮度/二维码/IP-Adapter/多LoRA融合/多单元组合/视频合成） | 持续 | [[stable-diffusion-lora-finetuning-playbook]]、[[stable-diffusion-advanced-practical-guide]]、[[artistic-qr-code-sd-controlnet-workflow]]、**林书飞书文档（塔罗牌完整SOP）**、**吴东子飞书文档（AI 幻术完整SOP+模型包）** |

---

## 与既有知识库的交叉引用速查（更新版·含四大微项目+AI幻术赛道）

| 需求 | 目标页面 | 核心价值 |
|------|----------|----------|
| **全景架构总览（六脉神剑对应的完整维度拆解）** | [[stable-diffusion-architecture-overview]] | 系统拆解环境、参数、模组、脚本、插件/扩展、提示词六大核心维度，为新手建立全景认知地图 |
| 进阶商业化能力图谱（ControlNet 15 模型/LoRA 训练/工作流沉淀） | [[stable-diffusion-advanced-practical-guide]] | 从入门到商单的完整进阶地图 |
| LoRA 炼丹/真人模特定制/单件服装训练/过拟合策略 | [[stable-diffusion-lora-finetuning-playbook]] | 让 SD 从玩具变工具的核心技能 |
| 艺术二维码 SOP（brightness + qrcode_monster） | [[artistic-qr-code-sd-controlnet-workflow]] | 可直接接单的低门槛引流工具 |
| 艺术二维码作为引流工具的商业化路径 | [[artistic-qr-code-as-traffic-tool]] | 圈层杠杆、表达者红利、扫码可用性底线、系统化做课 |
| Colab 云端部署/批量出图/零门槛工作流 | [[stable-diffusion-colab-batch]] | 无显卡/低配电脑也能跑通的云端实操 |
| AI 电商模特/换装生产线 | [[ai-ecommerce-mj-model-production]]、[[ai-virtual-model-garment-restoration-limits]] | 服饰还原边界与技术路线对照 |
| 提示词反推/风格复现方法论 | [[ai-art-prompt-reverse-engineering]] | 从成品图反推可复现参数的标准化路径 |
| 灵感检索/提示词组装/工具清单 | [[ai-art-inspiration-tool-directory]] | 素材库与组装器的分工协作 |
| 账号隔离/多号矩阵/环境风控 | [[wechat-account-farm-isolation]]、[[fingerprint-browser-multi-account-isolation]] | 批量运营的基建纪律 |
| 首单成交/最小成交闭环 | [[ai-service-first-deal-loop]] | 先跑通「接单-交付-收款」再考虑放大 |
| 内容工作台/素材沉淀/多平台分发 | [[content-workbench-pipeline]] | 从出图到分发的完整生产链路 |
| 零基础网吧突击实证/硬件受限变通 | [[artistic-qr-code-sd-controlnet-workflow#零基础网吧突击实证]] | 无显卡/低配电脑也能跑通的实操变通 |
| 隐藏光影图 Colab 零门槛教程 | 侠狼飞书文档 | 无需本地部署、打开即用的最短验证路径 |
| 隐形文字引流图零基础教程 | 玉米飞书文档 | 零基础照着做、📕/抖音双平台实测有效的最快变现路径 |
| **塔罗牌美女抽卡多LoRA融合30小时实战复盘** | **林书飞书文档** | **从零基础到商业级塔罗牌套装的完整实证、多LoRA融合核心技能、玄学赛道变现路径** |
| **AI 错位视觉幻术三步法百万播放实证** | **吴东子飞书文档** / [[ai-visual-dislocation-viral-video-playbook]] | **三步法标准化、四大错位方向全覆盖、模型资源包开箱即用、百万/千万播放量级可复用** |
| 📕引流私域变现全链路 | [[xiaohongshu-private-message-diversion-playbook]]、[[xiaohongshu-account-weight-cultivation]] | 合规引流、账号养成、私域转化标准化 SOP |
| **塔罗牌/玄学赛道高客单变现** | [[xiaohongshu-tarot-ai-case-feishu-archive]]、[[xiaohongshu-metaphysics-high-ticket-conversion-playbook]] | AI批量内容、零门槛交付、群聊引流、高转化单价、矩阵号规模化 |
| **AI 幻术短视频变现全链路** | [[ai-healing-landscape-video-playbook]]、[[video-account-natural-flow-ecommerce-complete-playbook]] | 课程产品化、星图广告、矩阵号放大、私域高客单转化 |

---

## 常见卡点 FAQ（源自归档评论区与实战复盘，新增五大微项目专项）

| 问题 | 成因 | 解决方案 |
|------|------|----------|
| 显存充足但 9:16 比例出图一片黑 | 分辨率过高超显存、或模型不支持该比例 | 降低分辨率（如 512×896），或用 `Hires. Fix`/ControlNet `tile` 高清修复；见 [[stable-diffusion-advanced-practical-guide#高清修复与局部重绘]] |
| Colab 跑着跑着断连/封号 | Google 风控/显存不足/运行时超时 | 用小号、买靠谱渠道号；改用本地/云服务器/自建 GPU 实例；参考 [[stable-diffusion-colab-batch#账号封号风险提示]] |
| 动漫转真人脸崩/真人转动漫脸僵 | 面部修复开关反了 | **动漫→真人：开**；**真人→动漫：关** |
| ControlNet 完全不生效/报错 | 版本不匹配/模型文件缺失/预处理器未下载 | 更新 ControlNet（`git pull`），确认 `models/ControlNet` 下有对应 `.pth` 模型，首次用某预处理器会自动下载模型需联网 |
| 出图风格怎么调都不对 | 大模型选错/LoRA 权重过高/提示词与模型风格冲突 | 回到「三步复刻法」第 2 步：只跑大模型+通用提示词看底色，再叠加 LoRA/ControlNet |
| 想批量出图但人工筛选太慢 | 无自动化评分/筛选机制 | 接入 [[content-factory-rpa-ai-playbook]] 中的「选品分析→MJ/PS批产→多平台分发」思路，或自建简单评分脚本（CLIP 分数/人工抽检） |
| **艺术二维码扫不出来/识别率极低** | 重绘幅度过高/brightness 权重过低/二维码源图纠错级不够/未用 qrcode_monster 增强 | 1) 重绘幅度降到 0.6 以下 2) brightness 权重拉到 0.9+ 3) 二维码源图用 H 级纠错、400px+ 4) 必须加 qrcode_monster 单元 5) 真机微信+支付宝双测 |
| **艺术二维码出图全黑/全白/成噪点** | 模型与 brightness 不兼容/预处理器选错/CN 版本过旧 | 1) 换 DreamShaper/revAnimated 等兼容模型 2) 确认预处理器选 `brightness` 而非 `canny`/`lineart` 3) 更新 ControlNet 到最新版 |
| **局部二维码/局部融合怎么做** | 想只让画面一部分是二维码、其余部分自由发挥 | 用 `Inpaint`/`ControlNet tile`/PS 合成：先生成全图二维码 → PS 抠出二维码区域 → 其余区域用 img2img 重绘 → 合成；或用 [[stable-diffusion-advanced-practical-guide#高清修复与局部重绘]] 中的局部重绘工作流 |
| **隐藏光影图隐藏内容完全看不出来** | 重绘幅度过高/brightness 权重过低/隐藏内容图对比度不够/正常图过于复杂干扰 | 1) 重绘幅度降到 0.55~0.65 2) brightness 权重拉到 0.9~1.0 3) 隐藏内容图用纯黑白、高对比度、线条粗细适中 4) 正常图选大色块简单构图、避免细节过多 5) 手机手电筒近距离直照/调屏幕最高亮度验证 |
| **隐藏光影图正常态图片变形严重/崩坏** | 重绘幅度过高/大模型与 brightness 冲突/提示词过强 | 1) 重绘幅度降到 0.5~0.6 2) 换 revAnimated/DreamShaper 等兼容性好的模型 3) 提示词简化，只保留风格词、质量词 4) brightness 引导结束调到 0.7~0.75，让后段步数回归提示词主导 |
| **隐形文字引流图隐形文字完全读不出来** | 重绘幅度过高/brightness 权重过低/文字图对比度不够/载体图过于复杂干扰/字数过多 | 1) 重绘幅度降到 0.55~0.65 2) brightness 权重拉到 0.9~1.0 3) 文字图用纯白底黑字、字体加粗、字间距大、2-8字最佳 4) 载体图选极简构图、大面积留白、避免纹理细节过多 5) 手机调屏幕最高亮度/侧对光源/拍照验证 |
| **隐形文字引流图载体图变形/崩坏** | 重绘幅度过高/大模型与 brightness 冲突/提示词过强 | 1) 重绘幅度降到 0.5~0.6 2) 换 revAnimated/DreamShaper 等兼容性好的模型 3) 提示词简化，只保留风格词、质量词 4) brightness 引导结束调到 0.7~0.75 |
| **塔罗牌多LoRA融合面部不一致/漂移严重** | 面部LoRA权重过低/无IP-Adapter/触发词冲突/面部LoRA训练素材不足 | 1) 面部LoRA权重拉到0.9+ 2) 必须加IP-Adapter FaceID双保险 3) 触发词严格隔离 4) 面部LoRA训练用20-30张高质量不同角度照片 |
| **塔罗牌多LoRA融合风格混乱/服饰穿帮** | 风格LoRA过多/权重过高/服饰LoRA干扰面部/无ControlNet锁构图 | 1) 风格LoRA≤2个，总权重≤0.8 2) 服饰LoRA权重≤0.7 3) 必须加canny锁构图 4) 单变量调试建立参数表 |
| **塔罗牌批量生成22张中部分牌面崩坏** | 统一参数不适用特定牌面/随机种子波动/未分批验证 | 1) 建立22张牌参数微调表（仅替换象征元素） 2) 固定种子批量生成 3) 先跑3张验证再全量 4) 失败单张单独微调 |
| **AI 幻术视频画面闪烁/不连贯/错位效果弱** | 关键帧间差异过大/视频合成工具选错/ControlNet锁定不够/重绘幅度不当 | 1) 固定种子生成关键帧、仅替换微小提示词差异 2) 按方向选对工具（景观/建筑→Runway/Pika/SVD；二次元→LeiaPix；表情包→剪映关键帧） 3) 增加ControlNet单元数量/权重 4) 重绘幅度按方向表微调 |
| **AI 幻术视频发布后限流/不推荐/违规** | 素材版权风险/平台识别为AI生成/标题标签违规/高频发布触发风控 | 1) 素材自制/二创/授权/无版权风险 2) 标题带#AI绘画 #AI幻术 #人工智能 标签 3) 单账号日发≤3条、矩阵号分发 4) 真人出镜/真实场景混剪降低AI特征 |
| **Colab 运行报错/显存不足/模型下载失败** | 免费版 Colab 显存限制/网络不通 HuggingFace/运行时断连 | 1) 选 `Runtime → Change runtime type → T4 GPU` 2) 教程内置模型优先，避免自行下载 3) 运行前先跑「检查显存/挂载硬盘」单元格 4) 备用方案：用 AutoDL/阿里云/Featurize 等国内 GPU 平台，单价 0.5~1 元/小时 |

---

## 结语

> **「工具无贵贱，能用顺手且服务变现的才是好工具。技术流大佬随意。」**

本页只给你一张**「能跑通变现的最小地图」**：
- 先用 **「六脉神剑」全景认知框架** 建立方位感，知晓环境、参数、模组、脚本、插件、提示词六大维度在流水线中的位置。
- 选工具看「能否服务变现」，别陷入参数调优兔子洞
- 所有商单本质都是 `img2img + ControlNet` 同一闭环的参数微调
- **新手最强验证路径 A（零门槛、最快变现）：打开玉米飞书教程，跑通「隐形文字引流图」——调亮度即读出隐形文字，无需本地部署、无需显卡、几分钟上手、📕/抖音双平台实测流量红利期、单图 15 万+ 曝光实证**
- **新手最强验证路径 B（零门槛、反馈最快）：打开侠狼 Colab 教程，跑通「隐藏光影图」——手电筒一照浮现隐藏内容即通过，无需本地部署、无需显卡、几分钟上手**
- **新手最强验证路径 C（本地/网吧、变现最直接）：去网吧/借台电脑，跑通「艺术二维码」——扫码能用即通过，不可用即调参，反馈最快、企业付费意愿最强**
- **新手最强进阶路径 D（掌握核心商业技能、切入高客单赛道）：按林书飞书文档，跑通「塔罗牌美女抽卡多LoRA融合」——30小时/一周业余时间，从零基础掌握多LoRA融合、人物一致性控制、IP-Adapter双保险、抽卡交互设计、玄学赛道商业化全链路，单价9.9-299元、收徒/数字藏品/私域高客单多重变现**
- **新手最强爆款路径 E（掌握短视频核心技能、追求极致流量）：按吴东子飞书文档，跑通「AI 错位视觉幻术」——三步法标准化、四大错位方向全覆盖、模型资源包开箱即用、百万/千万播放量级可复用、课程/素材包/商单/私域多重变现**
- 先跑通 5 个微项目（隐形文字引流图、隐藏光影图、艺术二维码、塔罗牌多LoRA融合、AI 错位视觉幻术） → 锁定 2-3 套招牌参数 → 发成品图/验证视频引流 → 接第一单 → 再沉淀 SOP/训练 LoRA/上进阶

把这页存下来，按「最短路径建议」一步步做，**第一笔钱到手前，别看别的教程**。

## 来源

- [20230718_110_derep](../sources/20230718_110_derep.md)
- [20230831_林书_SD塔罗牌](../sources/20230831_林书_SD塔罗牌.md)
- [20230905_32_derep](../sources/20230905_32_derep.md)
- [20230905_吴东子_AI幻术](../sources/20230905_吴东子_AI幻术.md)
- [20230912_03_derep](../sources/20230912_03_derep.md)
