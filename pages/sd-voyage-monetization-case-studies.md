---
title: SD 航海分享·大刘专场：四大变现案例全链路复盘
description: 固化 2023-06-28 航海分享大刘专场的四大变现案例：AI 绘画落地实物周边、头像壁纸批量生产、四维彩超风格复刻、历史人物照片还原。以变现需求倒推
  SD 实操，梳理 Stable Diffusion webUI 核心工作流（img2img + ControlNet）、模型库管理、抠图合成与交付闭环，形成社群可复用的
  SD 变现案例库。
category: agent-engineering
tags:
- Stable Diffusion
- AI变现
- 航海复盘
- ControlNet
- 图生图
- 实物周边
- 头像壁纸
- 四维彩超
- 历史人物还原
- 大刘
date: 2023-06-28
updated: '2026-11-16'
---

## 概览

本页面沉淀 2023-06-28 赚钱航海「SD 工具的实操方法和案例应用分享」大刘专场的核心内容。分享确立**「从变现需求倒推工具实操」**的核心心法：工具无贵贱，顺手且能服务变现的才是好工具。四大实战案例覆盖 **实物周边、头像壁纸批量、四维彩超风格、历史人物还原** 四条已跑通的变现路径，全部基于 Stable Diffusion webUI 的 `图生图 + ControlNet` 核心工作流，差异仅在于 **底模选择、LoRA 叠加、重绘幅度与预处理器** 的微调。

> **适用对象**：想用 SD 落地变现的新手、已有出图基础但缺变现路径的实操者、需快速建立模型库与交付 SOP 的团队。
> **核心判据**：技术不难，关键是先想清变现路径；真有需求再深入研究也不迟。

---

## 四大变现案例全链路拆解

### 案例一：AI 绘画落地实物周边（帆布袋、T恤、包装、鼠标垫等）

**变现逻辑**：线下服装、产品包装、宣传物料均需配图，AI 出图 → 发给商家制作 → 交付实物，随机性容忍度高，适合新手首单验证。

| 环节 | 关键动作 | 工具/参数 |
|------|----------|-----------|
| 需求确认 | 客户提供喜好风格或参考图 | — |
| 出图 | 文生图/图生图写描述词，生成高清大图 | SD webUI，底模任意，提示词示例见下 |
| 抠图/合成 | 去背景、套版到实物模板 | 佐糖/美图秀秀/可画/即时设计/PS（见 [抠图工具链](#抠图与合成工具链)） |
| 交付 | 发给印刷/定制商家，等货验收 | — |

**实战提示词示例**（樱花建筑风）：
```
A beautiful painting of a building full of sakura, bridge, clouds, sunset, fairy tale, distant town, light effect, dream, Josan Gonzalez, artstation, 8k
```

**延展方向**：T恤印花、外包装插画、宣传海报、鼠标垫、手机壳（关联 [[phone-case-side-hustle]]）、马克杯等。思路一致：**出图 → 抠图 → 套版 → 发单**。

> 💡 **避坑提示**：实物类对分辨率要求高，建议输出 2048×2048 以上，或配合 High-Res Fix / Ultimate SD Upscale 放大；商家通常需透明底 PNG，抠图环节必须干净。

---

### 案例二：头像、壁纸批量生产（二次元⇄三次元、照片风格化）

**变现逻辑**：小红书/抖音/视频号头像壁纸号、私人定制单（30-100元/单）、批量账号矩阵分发（关联 [[xiaohongshu-avatar-wallpaper-monetization-archive]]、[[ai-avatar-customization-monetization-playbook]]、[[ai-mj-emoji-batch-monetization]]）。

**核心工作流**：`图生图 + ControlNet (lineart_coarse / canny / openpose / depth 等)`

| 转换方向 | 底模推荐 | ControlNet 预处理器 | 重绘幅度策略 | 面部修复 |
|----------|----------|---------------------|--------------|----------|
| 二次元 → 真人/三次元 | ChilloutMix / Realistic Vision / majicMIX realistic | `lineart_coarse` + `canny` | 0.6-0.9 快速出图；或 0.2 多步迭代 | **勾选** |
| 真人 → 二次元/动漫 | Anything / Counterfeit / ReV Animated | `lineart_anime` / `canny` | 同左 | **不勾选**（易崩脸） |
| 姿态保持/动作迁移 | 同左 | `openpose` / `openpose_full` | 0.5-0.7 | 按需 |

**实战参数复现——韩愈历史人物还原（风向标 17 号圈友案例复刻）**：
```
正向标签：
(Best quality, masterpiece), ultra high res, (photorealistic), raw photo,
1 old man, solo, male focus, facial hair, Red phoenix eye, mustache, beard,
hanfu, (raised eyebrows), hat, simple background, black hair, black eyes, upper body

负向标签：
lineart, motion lines

底模：chilloutmix_NiPrunedFp32Fix
重绘幅度：0.63
ControlNet 预处理器：lineart_realistic / 模型 canny
Steps: 30+ / Sampler: DPM++ 2M Karras
```
> **关键判读**：不必 100% 还原，特征保留即可，反而「神似不形似」更易出流量（抖音/小红书历史人物还原赛道验证）。

**批量化要点**：
- 建立 **模型库**（底模 + LoRA 组合表），按风格分类（见 [模型库管理](#模型库管理与切换策略)）
- 使用 **脚本/插件批量跑图**（如 `img2img batch`、`ControlNet batch`、或配合 [[stable-diffusion-colab-batch]] 云端并行）
- 交付前统一 **抠图+套版**（头像圆框、壁纸分辨率适配）

---

### 案例三：四维彩超风格复刻（新生儿写真/孕期纪念品）

**变现逻辑**：孕妈/宝妈群体高客单、强情感需求、复购率高（孕期→新生儿→百天→周岁），单单利润可观，适合私域高客单转化（关联 [[ai-fetal-4d-prediction-case]] 甜瓜×竹子双样本互证案例）。

**核心工作流**：`图生图（无 ControlNet）+ 真实系底模 + 高重绘幅度 + 写实提示词`

| 参数项 | 设置值 |
|--------|--------|
| 底模 | `braBeautifulRealistic_v40`（或 Realistic Vision 系列） |
| 正向标签 | 见下方「懒人标签」全量复制即可 |
| 重绘幅度 | 0.6 |
| Steps | 31 |
| 采样器 | DPM++ 2M Karras |
| ControlNet | **不启用**（依靠底模写实能力直接重绘） |

**懒人正向标签（可直接复用）**：
```
(Best quality, masterpiece), ultra high res, (photorealistic), raw photo,
a newborn baby who has just been born is sleeping peacefully. The photo is realistic and captured through photography with a simple background. There are numerous authentic details in the photo, including the pores on the baby's skin, realistic hair, and the use of natural lighting or artificial lighting through a daylight-simulating bulb, highlighting the baby's features. The photo has no black borders, providing a full view of the baby and its surroundings.
```

**实操提示**：
- 原图通常为模糊/低质四维彩超图，重绘幅度 0.6 能在保留轮廓前提下重构细节
- 若原图极模糊，可先用 `GFPGAN`/`CodeFormer` 面部修复预处理，再进 img2img
- 交付形式：高清数字图 + 实物相册/相框/亚克力立牌（打通 [[virtual-goods-business-selection]] 虚实结合变现）

---

### 案例四：历史人物/老照片还原（文化IP/教育/文创周边）

**变现逻辑**：文旅、博物馆、教育机构、文化周边开发方向，单价高、溢价强、可做系列化 IP（关联 [[aigc-anime-ip-popup-event-playbook]] 动漫IP快闪周边思路）。

**技术要点**：同案例二「真人→真人增强/修复」工作流，核心差异在于 **提示词的历史特征词注入**（服饰、发型、器物、背景年代感）与 **ControlNet 线稿锁定轮廓**。

**复用策略**：
1. 收集目标人物高清参考图（博物馆官网、公共领域档案）
2. 用 `lineart_realistic` / `canny` 锁定主体轮廓
3. 底模选写实系（ChilloutMix / Realistic Vision），重绘幅度 0.5-0.7
4. 提示词注入：`hanfu`/`tang dynasty clothing`/`song dynasty official` 等年代服饰词
5. 后期：PS/生成式填充修复背景、补全构图（关联 [[ps-generative-fill-practical-playbook]]）

---

## 核心技术栈与工具链沉淀

### Stable Diffusion webUI 最小可用环境

| 组件 | 推荐方案 | 备注 |
|------|----------|------|
| 启动器 | **秋叶启动器**（一键安装、更新、模型管理） | 适合本地显存≥8G N 卡用户 |
| 云端零门槛 | **Google Colab / AutoDL / RunPod** | 无显卡/显存不足首选，关联 [[stable-diffusion-colab-batch]] |
| 核心插件 | **ControlNet**（必装）、**ADetailer**、**Ultimate SD Upscale**、**Tag Complete** | 秋叶启动器自带，勾选即用 |
| 模型下载站 | **Civitai**、**Hugging Face**、LiblibAI | Civitai 模型页直链见下表 |

### 模型库管理与切换策略

> **原则**：熟练玩家准备一套「按场景分类的模型库」，需求来了直接切换，不现找现下载。

#### 常用底模速查表（大刘实战高频）

| 类别 | 模型名 | Civitai 链接 | 适用场景 |
|------|--------|--------------|----------|
| **3D 写实/真人** | ChilloutMix | https://civitai.com/models/6424?modelVersionId=11745 | 真人还原、四维彩超、历史人物、真人头像 |
| | Realistic Vision V2.0 | https://civitai.com/models/4201?modelVersionId=29460 | 写实摄影风、商业级人像 |
| | majicMIX realistic | https://civitai.com/models/43331?modelVersionId=48289 | 亚洲面容真人、商拍模特 |
| **2D 动漫/插画** | Anything V5 | https://civitai.com/models/9409?modelVersionId=30163 | 通用二次元、动漫头像 |
| | Counterfeit V3 | https://civitai.com/models/4468?modelVersionId=57618 | 细腻日系赛璐珞风 |
| | ReV Animated | https://civitai.com/models/7371?modelVersionId=46846 | 半写实/赛璐珞混合、治愈系插画 |
| **风格化 LoRA** | 墨心 MoXin | https://civitai.com/models/12597/moxinhanfu | 汉服/国风人物 |
| | 吉卜力 Studio Ghibli | https://civitai.com/models/6526/studio-ghibli-style-lora | 治愈系风景/角色 |
| | 盲盒 BlindBox | https://civitai.com/models/25995/blindbox | 3D 盲盒手办风 |
| | 汉服 LoRA | https://civitai.com/models/15365/hanfu | 传统服饰细节增强 |

**切换操作**：
- 底模：左上角下拉框选中 → 点击右侧刷新按钮（无需重启）
- LoRA：下方 `Lora` 标签页点击目标 LoRA → 自动填入提示词 `<lora:xxx:1>`，权重默认 1，可按需调 0.6-0.8

> 💡 **建模管理习惯**：在本地建立 `Models_Checkpoints`、`Models_Lora` 文件夹索引表（Excel/Notion），记录「模型名、触发词、适用风格、推荐权重、样图链接」，新人接手即用。

### ControlNet 预处理器选择速查（v1.1 夜间版更新后）

| 需求 | 预处理器 | 对应模型 | 典型场景 |
|------|----------|----------|----------|
| 线稿/边缘锁定 | `lineart_coarse` / `lineart_realistic` / `lineart_anime` | `control_v11p_sd15_lineart` | 线稿上色、草图转成品、风格迁移保结构 |
| 硬边缘/构图锁定 | `canny` | `control_v11p_sd15_canny` | 建筑/产品/构图严格场景 |
| 姿态/动作迁移 | `openpose` / `openpose_full` | `control_v11p_sd15_openpose` | 动作复刻、舞蹈/瑜伽/手势 |
| 深度/空间结构 | `depth` / `depth_leres` | `control_v11f1p_sd15_depth` | 室内/建筑/大场景空间感保持 |
| 法线/几何细节 | `normal_map` / `normal_bae` | `control_v11p_sd15_normalbae` | 3D 渲染风、几何感强化 |
| 分割/语义区域 | `seg_ofade20k` / `seg_ufade20k` | `control_v11p_sd15_seg` | 区域级控制、换天空/换地面 |
| **Tile 高清重绘** | `tile_resample` / `tile_colorfix` | `control_v11f1e_sd15_tile` | **高分辨率放大/局部重绘/修复**（作者尚未完全跑通，建议关注后续版本） |

**更新方式**：
- 秋叶启动器：扩展页 → ControlNet → 点击「检查更新/更新」
- 手动 Git：`cd extensions/sd-webui-controlnet && git pull`

**中文汉化**：将 `stable-diffusion-webui-localization-zh_CN/localizations` 下对应 JSON 复制到 ControlNet 扩展目录，重启生效。

---

### 抠图与合成工具链（零 PS 技能也能跑通）

| 工具 | 形式 | 免费额度 | 适用场景 | 备注 |
|------|------|----------|----------|------|
| **佐糖 (picwish.cn)** | 网页/小程序 | 每日免费若干张 | 单张/批量抠图、换背景、生成证件照 | 首次需登录，下载勿点「立即下载」，等进度条 100% 弹出保存框 |
| **美图秀秀** | 客户端/网页 | 基础功能免费 | 批量抠图、拼图、滤镜、文字 | 国人习惯最深，操作最顺 |
| **可画 / 即时设计 / MasterGo** | 网页端协作设计 | 免费版功能全 | 套版合成、排版、导出印刷规格 | 适合「图+框+字」合成交付件 |
| **Adobe Express / Firefly** | 网页 | 免费额度 | 生成式填充扩图、去杂物、换背景 | 需科学上网，关联 [[ps-generative-fill-practical-playbook]] |
| **RMBG-1.4 / BiRefNet** | 本地模型/ComfyUI节点 | 完全免费 | 批量自动化抠图、接入流水线 | 技术型团队首选，可对接 [[codex-remotion-video-pipeline]] 类自动化 |

**交付规范建议**：
- 头像：1024×1024 PNG 透明底 + 圆角蒙版版
- 壁纸：竖屏 1170×2532 / 横屏 2532×1170（iPhone 全机型覆盖）
- 实物周边：按商家要求分辨率（通常 300 DPI，长边≥3000px），透明底 PNG 或带出血 PSD

---

## 变现闭环：从出图到交付的标准化动作清单

```mermaid
flowchart LR
    A[明确变现路径\n(实物/虚拟/服务/私域高客单)] --> B[选定底模+LoRA组合\n建立模型索引表]
    B --> C[跑通单条工作流\nimg2img + ControlNet 参数固化]
    C --> D[批量化脚本/插件\n多实例并行/云端排队]
    D --> E[自动化抠图/套版\n佐糖/可画/本地模型]
    E --> F[成品交付\n数字包/实物代发/私域发单]
    F --> G[复盘数据\n单张耗时/良率/客单/复购]
    G --> A
```

| 阶段 | 关键指标 | 优化杠杆 |
|------|----------|----------|
| 出图 | 单张耗时、良率（可用图/总出图） | 固化参数模板、预设 Prompt 模板、ControlNet 预处理器预选 |
| 批量 | 日产能、显存/算力成本 | Colab 多实例 / AutoDL 多卡 / 本地多队列 |
| 后处理 | 抠图通过率、合成耗时 | 本地批量抠图模型 + 设计工具模板化 |
| 交付 | 客诉率、复购率、客单价 | 实物打样先行、私域 SOP 标准化话术、售后兜底 |

---

## 常见卡点与避坑指南

| 卡点 | 症状 | 根因 | 解法 |
|------|------|------|------|
| **账号/环境受限** | 想用 MJ 但共享号不稳/被封 | 依赖单一闭源工具 | **转 SD 本地/云端**，开源免费、可控、插件生态强 |
| **出图随机性大** | 抽卡几十张不满意 | 只用文生图、无 ControlNet、重绘幅度过高 | **必须上 ControlNet**，锁线稿/姿态/深度；重绘幅度 0.2 多步迭代 |
| **人脸崩坏/不像** | 真人转动漫脸变形、动漫转真人不像 | 面部修复勾选错误、底模不匹配、提示词缺特征词 | 真人→二次元**关闭**面部修复；二次元→真人**开启**；加 `facial feature` 类标签 |
| **分辨率不够印刷** | 发商家被嫌糊 | 默认 512/768 未放大 | High-Res Fix (2x) + Ultimate SD Upscale (4x) / 直接 1024/1536 训练底模 (SDXL) |
| **模型/LoRA 找不到** | 看教程下模型链接失效/版本对不上 | Civitai 需登录/模型版本迭代 | 建立**本地模型库索引表**，记录触发词、版本号、样图；优先用主流稳定版本 |
| **批量跑不动** | 本地显存炸/跑太慢 | 单张跑、无队列管理 | 秋叶启动器「任务队列」/ `sd-webui-infinite-image-browsing` / Colab 多笔记本并行 |
| **交付争议** | 客户嫌不像/要改无数次 | 无打样确认环节、无修改次数上限 | **先出 3-5 张低分辨率打样确认方向**，再高清出图；合同/话术约定「含 2 次微调」 |

---

## 关联知识库页面（交叉引用索引）

### SD 核心技能栈
- [[stable-diffusion-beginner-guide]] — 新手极简入门：工具服务变现选型心法 + img2img+ControlNet 最小闭环
- [[stable-diffusion-advanced-practical-guide]] — 进阶商业化：ControlNet 15 模型实测、5 大落地玩法、整合包下载、Civitai/LoRA 推荐库
- [[stable-diffusion-lora-finetuning-playbook]] — LoRA 炼丹实证：单件服装训练、过拟合策略、电商虚拟试穿边界、定价参考
- [[stable-diffusion-colab-batch]] — 零门槛云端批量：Colab 多实例并行、海量生产配合人工筛选

### 变现案例互证
- [[ai-fetal-4d-prediction-case]] — 甜瓜×竹子双样本：四维彩超赛道 17 天破万、百万播放全链路复盘
- [[ai-avatar-customization-monetization-playbook]] — MJ 真人卡通头像定制：30-100元/单、朋友圈裂变、收徒放大
- [[xiaohongshu-avatar-wallpaper-monetization-archive]] — 小红书头像壁纸号：零成本起号、三大爆款风格、私域定制变现
- [[ai-mj-emoji-batch-monetization]] — MJ 批量表情包：小红书涨粉、私域引流、表情开放平台上架
- [[phone-case-side-hustle]] — 手机壳轻库存副业：审美选品、1688拿货、渠道不堆货
- [[virtual-goods-business-selection]] — 虚拟商品选品四层法：付费动机校验、考试日历盯盘、最小测试链、SKU 赛马

### 工作流与工程化
- [[ai-art-prompt-reverse-engineering]] — 提示词反查与风格复现：从成品图拆解要素→组装器拼回参数→单变量迭代
- [[artistic-qr-code-sd-controlnet-workflow]] — SD+ControlNet 双模型艺术二维码完整 SOP
- [[ps-generative-fill-practical-playbook]] — PS 生成式填充实战：背景替换、构图重组、细节修复、去水印
- [[codex-remotion-video-pipeline]] — Codex+Remotion 视频流水线：规则固化、素材复用、两类片型沉淀
- [[batch-video-production-tool-capabilities]] — 批量剪辑工具能力清单：字幕、抽文案、改尺寸、批量配音

### 社群方法论与航海体系
- [[voyage-success-four-factors-framework]] — 航海成功四要素：动机纯度、目标具体化、行动闭环、心态韧性 + 21天执行节奏
- [[fengxiangbiao-crowding-and-co-creation]] — 风向标信息板机制：信号捕捉→快速验证→落袋正循环、长尾案例价值
- [[hanghai-douyin-search-seo-case]] — 航海学员八斤：风向标选题→12小时极速生产→搜索SEO→4K精准粉变现
- [[small-voyage-newbie-single-project-playbook]] — V小刀小红书航海：15天GMV破10万、3账号×3垂直赛道、1v1极致对标

---

## 附录：大刘专场原文关键信息卡片

| 字段 | 内容 |
|------|------|
| **分享标题** | SD 工具的实操方法和案例应用分享 |
| **分享人** | 大刘（程序员背景、偏技术研究、航海教练） |
| **分享日期** | 2023-06-28 |
| **归属航海** | 赚钱航海 5 月 30 日专场（航海手册「五、学会用 Stable Diffusion 完成 AI 绘画」配套） |
| **核心心法** | 工具无贵贱，顺手且服务变现的才是好工具；技术不难，关键先想清变现路径 |
| **核心工作流** | 图生图 + ControlNet（预处理器按需选：lineart/canny/openpose/depth/tile） |
| **四大案例** | 1. 实物周边（帆布袋/T恤/包装） 2. 头像壁纸批量（二次元⇄三次元） 3. 四维彩超风格 4. 历史人物还原 |
| **模型库策略** | 按场景分类建立底模+LoRA索引表，需来即切，不现找 |
| **抠图/合成** | 佐糖/美图秀秀/可画/即时设计/PS 生成式填充 — 选熟悉的 |
| **评论区印证** | 武汉圈友线下面基、秋叶启动器更新演示、ControlNet 汉化包分享 |

---

## 更新日志

| 日期 | 版本 | 更新内容 | 操作人 |
|------|------|----------|--------|
| 2023-06-28 | v1.0 | 初始沉淀：四大案例全链路、核心工作流、模型库表、ControlNet 预处理器速查、抠图工具链、避坑指南、交叉引用索引 | 知识库策展人 |
| 2024-XX-XX | v1.x | 待补充：SDXL 实战迁移、ComfyUI 工作流对标、批量化自动化脚本实证、实物周边供应链对接 SOP | — |

---

> **页面定位**：本页作为「SD 变现案例库」的**种子页**，后续每跑通一个新案例（如宠物肖像、建筑方案图、电商模特换装、IP 周边三视图）即在「四大案例」后追加「案例 N」结构化条目，并在「关联页面」补充对应实操手册链接，形成**持续生长的社群资产**。

## 来源

- [20230711_136_derep](../sources/20230711_136_derep.md)
