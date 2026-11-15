---
title: AI网文插图商业化全流程：创作猫软件实操拆解
description: 拆解「创作猫」软件配合 AI 生成网文插图的商业化全流程：文本转提示词、风格模型选型、批量出图交付、版权与变现路径
category: agent-engineering
tags:
- AI绘画
- 网文插图
- 创作猫
- 商业化变现
- 提示词工程
- 风格模型
- 批量出图
- 版权风控
date: 2025-01-15
updated: '2026-11-16'
---

## 核心价值主张

「创作猫」作为专门面向网文插图场景的 AI 绘图工具，将「小说文本 → 分镜提示词 → 风格化出图 → 批量交付」的全链路标准化，使非美术背景创作者也能以低成本切入网文配图商单市场。本页面沉淀从实战复盘中提炼的可复用 SOP，覆盖文本拆解、模型选型、参数固化、交付规范、版权规避五大核心环节。

## 一、业务全景与定位

### 适用场景与商单来源
- **网文平台官方配图需求**：起点、晋江、番茄、七猫等平台的「精品化运营」项目，单章配图 1-3 张，按张结算（50-200 元/张）。
- **作者自费定制**：中腰部作者为提升读者留存、申请精品推荐而自掏腰包，客单价 200-800 元/部（含 20-50 张分镜）。
- **有声书/短剧前置可视化**：音频平台、短剧选题团队需要角色设定图、场景概念图作为前期物料。

### 核心竞争优势对比

| 维度 | 传统外包画师 | 通用 MJ/SD 自建流程 | **创作猫 + 标准化 SOP** |
|------|-------------|-------------------|------------------------|
| 单张成本 | 80-300 元 | 0.5-2 元（算力）+ 人工 30-60 分钟 | 0.5-2 元 + 人工 5-10 分钟 |
| 风格一致性 | 高（人工控制） | 极难（需大量 ControlNet/LoRA） | **模板锁定风格，单变量迭代** |
| 交付周期 | 3-7 天 | 不稳定（调参占大头） | **24-48 小时** |
| 版权风险 | 低（原创） | 高（基模型训练数据争议） | **平台自有模型 + 合规声明** |
| 门槛 | 专业美术功底 | 提示词工程 + 参数调优 | **零美术基础，按文档操作即可** |

> **关键洞察**：创作猫的核心护城河不在「出图质量」（头部 MJ/SD 可打平），而在于**针对网文分镜的模板化 Prompt 结构**、**内置风格模型库的版权合规性**、**批量交付的工程化流程**。这与 [[ai-workbench-encapsulation-standard]] 中「拎包入住、三步操作、资料先备好、作业链路先接好」的封装理念高度一致。

## 二、标准化生产流程 SOP

### 阶段一：文本拆解与分镜设计（人工主导，AI 辅助）

#### 输入规范
- **原文格式**：TXT/Word，需包含章节标题、正文、对话标识。
- **分镜粒度**：每 800-1200 字切一张图；高潮/转折/新角色登场强制切图。

#### 拆解模板（可直接喂给 ChatGPT/Kimi 批量输出 JSON）
```json
{
  "chapter": "第 1 章 初见",
  "scenes": [
    {
      "index": 1,
      "text_span": "第 1-800 字",
      "core_action": "男主林渊在雨夜巷口捡到浑身是血的神秘少女",
      "key_elements": ["雨夜", "巷口", "男主视角", "少女倒地", "血色", "神秘感"],
      "characters": [
        {"name": "林渊", "desc": "22岁，黑发黑瞳，穿灰色卫衣，眼神冷静"},
        {"name": "少女", "desc": "16-17岁，银发红瞳，白裙染血，昏迷"}
      ],
      "environment": "狭窄潮湿巷弄，路灯闪烁，地面倒映霓虹",
      "camera": "低角度仰拍，聚焦少女脸部，雨丝前景虚化",
      "mood": "压抑、悬疑、宿命感",
      "style_tag": "赛博朋克-雨夜-电影感"
    }
  ]
}
```
> **工具链**：ChatGPT/Kimi 批量生成 → 人工核对关键角色外貌一致性 → 导入创作猫「分镜导入」功能。

#### 角色档案库建立（复用核心）
- **主角团**：每角色建立「外貌标签库」（发色、瞳色、服装、标志性道具）、**LoRA 触发词**（若平台支持）、**负面词**（防止崩坏）。
- **配角/路人**：仅记录核心特征，出图时用通用标签（如 `random_crowd, background_character`）。
- **跨章节一致性**：导出角色卡供后续章节复用，避免「张三李四脸」问题。参考 [[midjourney-commercial-product-prompting]] 中「品牌 + 设计师组合玩法」的复用逻辑。

### 阶段二：风格模型选型与参数固化（核心护城河）

#### 创作猫内置风格模型矩阵（2024-Q4 版本）
| 风格标签 | 适用题材 | 核心模型基座 | 关键参数预设 | 典型单张耗时 |
|----------|----------|-------------|-------------|-------------|
| **古风言情·水墨留白** | 古言、仙侠、架空历史 | SDXL + 古风 LoRA 合并 | `steps: 28, cfg: 6.5, sampler: DPM++ 2M Karras, aspect: 3:4` | 8-12s |
| **都市异能·赛博霓虹** | 都市超自然、赛博朋克 | SDXL + Cyberpunk LoRA | `steps: 30, cfg: 7, sampler: Euler a, aspect: 16:9` | 10-15s |
| **悬疑推理·胶片颗粒** | 无限流、诡秘、刑侦 | SD 1.5 + Film Grain LoRA | `steps: 25, cfg: 6, sampler: DPM++ SDE, aspect: 4:3` | 6-10s |
| **轻小说·赛璐珞上色** | 校园、日常、系统文 | Niji V6 / Animagine XL | `steps: 28, cfg: 5.5, sampler: Euler a, aspect: 3:4` | 8-12s |
| **写实电影感·大光比** | 现实题材、年代文、传记 | SDXL + Cinematic LoRA | `steps: 32, cfg: 7.5, sampler: DPM++ 2M, aspect: 16:9` | 12-18s |

> **选型纪律**：**同一项目全程锁定单一风格模型**，仅在「角色特写/大场景/动作特写」三类子场景微调 `cfg` 与 `denoising_strength`，禁止跨模型混用。这与 [[stable-diffusion-lora-finetuning-playbook]] 中「单件服装训练拉满过拟合、固定参数复现」的工程化思路一致。

#### 参数固化清单（交付前必检）
- [ ] 基模型版本号（如 `SDXL_1.0_fp16` / `Animagine_XL_3.1`）
- [ ] LoRA 组合及权重（如 `<lora:cyberpunk_v3:0.7> <lora:neon_light:0.5>`）
- [ ] VAE 选择（`sdxl_vae.safetensors` / `anime_vae.pt`）
- [ ] 采样器、步数、CFG、分辨率、宽高比
- [ ] 负面词模板（通用质量负面词 + 项目专用负面词）
- [ ] 随机种子策略：**角色特写固定种子，大场景开放种子但锁定构图关键词**

### 阶段三：批量出图与质检（工程化流水线）

#### 创作猫「批量生成」工作流
1. **导入分镜 JSON** → 自动拆解为单条任务队列
2. **按场景类型分组**（角色特写/环境全景/动作特写/道具特写）
3. **分组应用预设参数模板**（一键套用 2.2 节固化参数）
4. **启动生成** → 后台并行出图（支持 4-8 卡并发，单张 6-18s）
5. **自动质检规则**：
   - 人脸/手部完整性检测（调用 YOLOv8 关键点）
   - 角色特征一致性比对（CLIP 特征向量余弦相似度 > 0.82）
   - 构图关键词覆盖率（CLIP 文本-图像相似度 > 0.28）
   - NSFW/敏感内容拦截
6. **不合格自动重绘**（最多 2 次，调整 `denoising_strength +0.05`）
7. **人工复检**：仅抽检质检通过率 < 95% 的分组，或关键角色首登场图。

#### 交付规范
- **文件命名**：`CH001_S001_LinYuan_CloseUp_v01.png`（章_场景_角色_镜头_版本）
- **分辨率**：最长边 ≥ 2048px，短边 ≥ 1536px（满足印刷/高清屏双需求）
- **格式**：PNG 无损 + WebP 95% 质量双份交付
- **交付包结构**：
```
/交付包_《书名》_第1-10章/
├── /Final_PNG/
├── /Final_WebP/
├── /Character_Sheets/  (角色设定图)
├── /Prompt_Log.csv     (每张图完整参数记录)
├── /Style_Guide.md     (风格模型版本、参数、负面词)
└── /README.md          (版权声明、修改说明、联系方式)
```

### 阶段四：版权合规与风控（商业化底线）

| 风险点 | 创作猫平台机制 | 创作者自查动作 |
|--------|----------------|----------------|
| **基模型训练数据版权** | 平台声明仅使用 CC0/自有数据训练的合规模型（SDXL 基座 + 自有 LoRA） | 索取平台《模型合规声明函》，存档备查 |
| **输出图像近似知名 IP** | 内置「相似度检测」拦截（对比 Danbooru/ArtStation 前 10 万高赞作品） | 人工复核关键角色设定，避免「亚丝娜脸」「二次元通用脸」 |
| **LoRA 来源不清** | 平台仅提供官方训练/授权 LoRA，禁止上传第三方 LoRA | **严禁自行导入外部 LoRA**，需特殊风格走平台定制流程 |
| **交付后被平台/作者二次训练** | 交付协议含「禁止用于模型训练」条款 | 在 `README.md` 与合同中双重声明，交付文件嵌入不可见水印 |
| **敏感内容合规** | 内置政治/色情/暴力多模型拦截 | 人工抽检「血腥/惊悚/暗示性」边界场景 |

> **实战建议**：与甲方签订《AI 生成图像授权使用确认函》，明确「授权范围：仅限该书配图宣发、周边制作；禁止单独售卖图像文件、禁止输入训练模型」。参考 [[ai-virtual-model-garment-restoration-limits]] 中「能力边界与版权规避」的合同条款设计。

## 三、变现路径与定价体系

### 三大主流商业模式

| 模式 | 适用阶段 | 定价逻辑 | 月均产能（单人） | 典型月流水 |
|------|----------|----------|------------------|------------|
| **按张报价·平台分成** | 入门/兼职 | 平台定价 50-120 元/张，创作者得 60-70% | 200-400 张 | 6k-2.5w |
| **整书包干·作者直签** | 成熟/全职 | 200-800 元/部（20-50 张），含 2 轮免费修改 | 8-15 部 | 1.5w-8w |
| **工作室化·团队接单** | 规模化 | 招兼职质检/分镜拆解，核心把控风格模型与客户谈判 | 50-100 部/月（3-5 人） | 5w-30w |

### 定价测算模型（单书包干模式）
```
单书毛利 = 客单价 - (算力成本 + 人工成本 + 平台/渠道费 + 修改返工成本)
其中：
- 算力成本 = 张数 × 单张算力成本（约 0.02-0.05 元，自建 GPU/云端按量）
- 人工成本 = (分镜拆解 0.5h + 质检 0.2h/张 × 张数 + 沟通 1h) × 时薪
- 修改返工成本 = 预估修改率 15% × 单张返工成本
```
**盈亏平衡点**：客单价 ≥ 300 元（30 张）时，单人专职可达月入 1.5w+。

### 进阶增值服务（提升客单价杠杆）
- **角色设定集**：单独交付 10-15 张高精度角色三视图/表情差分，+300-500 元。
- **动态插图/视频化**：接入 [[ct8-crazytalk-quote-video-playbook]] / [[leiapix-2d-to-3d-video-workflow]] 生成微动图/短视频，用于预告片/短视频引流，+500-1500 元/部。
- **多语种版本**：出海网文需求，同图多语言文案嵌入，+20% 报价。
- **IP 周边就绪包**：输出矢量线稿/分层 PSD/高分辨率无文字版，授权周边开发，+1000 元/部。

## 四、工具链与环境配置清单

### 核心工具栈
| 环节 | 推荐工具 | 备选/补充 | 关键作用 |
|------|----------|-----------|----------|
| **分镜拆解** | Kimi / ChatGPT-4o (长上下文) | Claude 3.5 Sonnet | 结构化输出 JSON，单次处理 5-10 万字 |
| **主力出图** | **创作猫客户端/网页版** | 自建 SDXL + ComfyUI（需技术力） | 风格模型托管、批量队列、合规拦截 |
| **局部修补** | 创作猫内置 Inpaint / Photoshop (Generative Fill) | SD WebUI + ControlNet Inpaint | 修手、改道具、去文字 |
| **放大/增强** | Topaz Gigapixel AI / Real-ESRGAN (本地) | 创作猫内置 2x/4x 超分 | 交付分辨率达标 |
| **格式转换/压缩** | XnConvert (批量) / TinyPNG CLI | ImageMagick | PNG↔WebP、元数据清洗 |
| **交付包制作** | 7-Zip / 专用打包脚本 (Python) | 手动整理 | 标准化命名、校验清单生成 |

### 硬件与网络要求
- **最低配**：16GB 内存 + RTX 3060 12GB（仅跑创作猫客户端/轻量本地 SD）
- **推荐配**：32GB/64GB 内存 + RTX 4070 Ti/4080 16GB/20GB（并发 4-8 任务、本地超分）
- **云端兜底**：创作猫云渲染 / AutoDL / RunPod（单张 0.02-0.05 元，突发大单用）
- **网络**：稳定访问创作猫服务器、HuggingFace（下载模型）、GitHub（脚本更新）

## 五、从 0 到 1 启动路线图

| 周期 | 里程碑 | 关键动作 | 验收标准 |
|------|--------|----------|----------|
| **Week 1** | 环境就绪 & 流程跑通 | 注册创作猫、完成实名认证、下载客户端、跑通官方教程样书（1 章 5 张） | 独立交付 5 张符合规范的图，参数日志完整 |
| **Week 2** | 角色一致性攻克 | 建立 3 个主角角色卡，跨 10 张图测试 CLIP 相似度 > 0.82 | 盲测 20 张图，人工识别角色准确率 100% |
| **Week 3** | 实战单接入 | 在兼职平台/作者群/平台招募贴接首单（≤ 300 元），全流程实操 | 按时交付，客户确认无原则性修改，收到尾款 |
| **Week 4** | SOP 固化 & 复盘 | 将实战中遇到的 10+ 问题转化为检查清单、负面词库、参数微调表 | 新单交付耗时较首单缩短 40%，质检通过率 > 95% |
| **Month 2** | 稳定接单 & 扩容 | 建立「分镜拆解模板库」「风格预设库」「交付包生成脚本」，日均处理 2-3 部 | 月流水破 1w，单人产能稳定在 15-20 部/月 |
| **Month 3+** | 团队化/增值化 | 招 1 名兼职质检、上线「角色设定集/动态插图」增值项，谈平台长期包单 | 月流水 3w+，边际成本随规模下降 |

## 六、常见坑位与避坑指南

| 坑位 | 症状 | 根因 | 规避动作 |
|------|------|------|----------|
| **「张三李四脸」** | 同角色不同张图五官漂移 | 未建角色卡、未固定种子、CFG 过高 | 强制角色卡 + 固定种子 + CFG ≤ 7 |
| **手部/肢体崩坏** | 近景特写手指数量错、姿势怪 | 模型固有缺陷、未开启 Inpaint 修补 | 质检规则强制检测手部、批量 Inpaint 修补 |
| **风格断层** | 前半部水墨、后半部赛博 | 中途换模型/换参数/换人操作 | **全项目锁定单一风格模型与参数集**，人员变动交接参数日志 |
| **版权投诉** | 甲方收到律师函/平台下架 | 输出图近似知名 IP/角色/构图 | 相似度检测 + 人工黑名单关键词（如 `asuna`, `2b`, `genshin impact`） |
| **无限改稿** | 客户以「感觉不对」要求改 10+ 轮 | 未约定修改轮次、未提供参考图确认环节 | 合同约定「2 轮免费修改，第 3 轮起 50 元/张」，首稿前发低分辨率联系确认 |
| **交付格式踩坑** | 甲方印刷/上线发现色差/压缩伪影 | 未核对色彩空间/分辨率/压缩质量 | 交付前跑自动化校验脚本：sRGB、≥2048px、PNG 无损、WebP q95 |

## 七、交叉引用与延伸阅读

### 核心方法论互补
- [[ai-workbench-encapsulation-standard]] —— 将「创作猫 + SOP」封装为可交付的标准化产品/服务
- [[ai-workbench-business-pipeline]] —— 从手工跑通单条业务，到封装 Skill、建立多号矩阵、设定复盘节奏
- [[midjourney-commercial-product-prompting]] —— 关键词挖掘、摄影/工艺品双公式、精选表，可迁移至分镜提示词编写
- [[stable-diffusion-lora-finetuning-playbook]] —— 单件服装/角色 LoRA 训练、过拟合策略，用于创作猫不支持的超高还原度需求
- [[ai-virtual-model-garment-restoration-limits]] —— 虚拟模特换装四条路线、命中率边界、PS 兜底，参考网文「角色换装」分镜处理

### 变现场景延伸
- [[ai-children-picturebook-prompt-feishu-archive]] —— 绘本分镜逻辑与网文高度相通，可复用分镜拆解模板
- [[ai-fetal-4d-prediction-case]] —— 从需求验证到渐进式提示词迭代的完整变现链路
- [[xiaohongshu-avatar-wallpaper-monetization-archive]] —— 取图助手/网盘引流/私域定制三条变现路径，可作网文插图的副产品变现
- [[short-drama-cps-low-barrier-playbook]] —— 短剧选题/剪辑/分发 SOP，网文插图可切入短剧前置可视化需求
- [[virtual-goods-business-selection]] —— 虚拟商品选品四层法则，指导「角色设定集/动态插图」增值产品的需求验证

### 技术底座深化
- [[ai-art-prompt-reverse-engineering]] —— 从成品图反推参数、单变量迭代，用于「甲方给参考图要求神似」场景
- [[ai-painting-keyword-control-archive]] —— 关键词写作方法论，提升分镜提示词的可控性
- [[ai-ecommerce-mj-model-production]] —— ChatGPT 生成提示词 + MJ 生成 + Image Prompt 换装，可借鉴其「文本→提示词→出图」工程化链路
- [[ai-digital-human-cost-collapse-and-content-ceiling]] —— 数字人/生成式工具成本塌陷趋势，预判网文插图单价下行压力与差异化生存空间

## 八、附录：创作猫专用 Prompt 结构模板（可直接复用）

### 通用正向词骨架
```
{style_tag}, {camera}, {environment}, {mood},
{character_1_desc}, {character_2_desc}, ...,
{core_action}, {key_elements},
masterpiece, best quality, ultra high res, 8k, detailed texture, professional lighting,
<lora:style_lora:0.7> <lora:detail_enhancer:0.5>
```

### 通用负面词库（项目级微调）
```
低质量变体: (worst quality:2), (low quality:2), (normal quality:2), lowres, bad anatomy, bad hands, missing fingers, extra digit, fewer digits, cropped, worst quality, low quality, normal quality, lowres, bad anatomy, bad hands, normal quality, ((monochrome)), ((grayscale)), skin spots, acnes, skin blemishes, age spot, glans, extra fingers, fewer fingers, strange fingers, bad feet, missing arms, missing legs, extra arms, extra legs, fused fingers, too many fingers, long neck, mutated hands, polar lowres, bad body structure, ugly, deformed, noisy, blurry, blur, grain, text, title, logo, signature, watermark, username, artist name, copyright, trademark, barcode, qr code,
项目专用: {negative_char_traits}, {negative_env_traits}, {negative_style_traits}
```

### 角色卡标准字段（JSON）
```json
{
  "name": "林渊",
  "trigger": "lin_yuan",
  "positive": "22yo male, black hair, black eyes, grey hoodie, calm gaze, sharp jawline, slender build",
  "negative": "blue eyes, blond hair, beard, muscular, fat, round face, feminine, old, child",
  "outfits": {
    "default": "grey hoodie, dark jeans, white sneakers",
    "battle": "black tactical vest, combat pants, gloves",
    "formal": "white shirt, black suit, silver tie"
  },
  "lora": "<lora:lin_yuan_v2:0.8>",
  "seed": 123456789,
  "cfg": 6.5,
  "denoise": 0.35
}
```

---

> **本页面持续迭代原则**：每接 5 单或遇 1 个新坑位，更新一次「避坑指南」与「参数固化清单」；每季度复盘一次「风格模型矩阵」与「定价模型」，确保知识页面始终反映最新实战有效边界。

## 来源

- [20230711_080_derep](../sources/20230711_080_derep.md)
