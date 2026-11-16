---
title: 电商主图 MJ 模特生产线实战拆解
description: 基于 ChatGPT 生成提示词、Midjourney 生成模特与服装，并通过 image prompt 在 MJ 内完成换装合成的电商主图生产线实操复盘。补入
  PS 创成式填充作为后段精修环节：背景一键替换、构图比例微调、裁切区域智能补全、去水印/去杂物，打通「MJ 生成底图 → PS 精修定稿」的完整电商出图闭环。
category: agent-engineering
tags:
- AI模特
- 虚拟模特
- 电商主图
- Midjourney
- ChatGPT
- 提示词
- image prompt
- Photoshop
- 创成式填充
- Adobe Firefly
- agent-engineering
date: 2026-01-10
updated: '2026-11-16'
---

## 核心链路概览

从零搭一套可复用的 MJ 模特生产线：关键词溯源 → 提示词组装 → 模特生成 → 服装生成 → PS 抠图 → MJ image prompt 合成换装 → **PS 创成式填充精修定稿**。整体胜在快，不满意多跑几遍，后处理与迭代决定最终质感。

该链路与 [[ai-virtual-model-ecommerce-photo-archive]] 中温妮 2023-03-31 关于 AI 人像/虚拟模特七天跑通变现闭环的实战记录、以及 [[ai-virtual-model-garment-restoration-limits]] 中服饰还原三条技术路线的边界讨论可对照阅读。**PS 创成式填充实操细节可参考 [[ps-generative-fill-practical-playbook]]。**

## 关键词溯源：Shutterstock 反查素材词

非设计出身者面对商业定制需求时，首要难题是「不知道该写什么词」。快速破局的方法是去成品素材库「抄作业」。

### 操作步骤
1. 打开 [Shutterstock](https://www.shutterstock.com/zh/)，需科学上网。
2. 浏览 → 图片 → 选择品类，或直接搜索目标品类关键词（如「手提包」）。
3. 鼠标悬停缩略图，点击浮现的「关键词」提示，展开完整关键词列表。
4. 建议将网页语言切为英文后再复制，得到标准化英文描述段。

### 实战示例：手提包
- 原始检索词：`Eco friendly beige fashionable canvas tote bag isolated on white background. Reusable grocery bag and shopping. Mock up design template. Front view.`
- 直接套用效果偏「帆布袋」，若需 LV 风格手提包，二次检索 `brown leather handbag`，提取某张满意图片的关键词。
- **关键决策点**：该关键词描述的是「整个画面构图」。需按目标拆解：
  - 要保留背景氛围 → 保留环境/光影描述，改写主体词；
  - 要还原主体本身 → 保留主体材质/结构描述，替换背景词。

> 提示词校准思路可参考 [[ai-art-prompt-reverse-engineering]] 的从成品图拆要素到单变量迭代，以及 [[ai-painting-keyword-control-archive]] 中「把关键词写到位」的定制商单经验。

## 提示词组装：商品关键词双公式

做商业定制时，得按甲方需求组织商品描述。在 Midjourney 里生成商品/模特，比较常用的有两种底层逻辑：

### 摄影写法——最稳妥的商业基线
大多数商业广告本质上都是摄影作品。用摄影逻辑写词，基本不会出错。

**公式**：
`商业摄影/商业美拍 + 摄影师 + 拍摄机位 + 产品主体 + 场景环境 + 光线效果`

- **商业摄影/商业美拍**：`Commercial Photography` / `Commercial Beauty Shooting`
- **推荐摄影师**（来自 ChatGPT 整理）：
  1. Hiroshi Nonami（野波浩）——日本商业产品摄影师，擅长捕捉细节与纹理
  2. Tom Nagy（汤姆·纳吉）——加拿大商业产品摄影师，创意与精准技术并重
  3. Steven Rothfeld（斯蒂文·罗斯菲尔德）——美国商业产品摄影师，擅长食物饮品
  4. Jean Cazals（尚·卡扎尔）——法国商业产品摄影师，主攻食物，构图创意强
  5. Mitchell Feinberg（米切尔·费恩伯格）——美国商业产品摄影师，擅长奢侈品珠宝
- **机位**：特写、正面、俯视、仰视等
- **产品主体**：具体品名、材质、质感、类型、颜色等
- **环境**：纯色背景、海边、竹林、室内等
- **光效**：自然光、棚拍光、色散、衍射等

### 工艺品/渲染写法——更强冲击感、适合概念图
很多商品用三维工艺/渲染能达到比摄影更强的视觉张力。

**公式**：
`设计师 + 产品主体 + 渲染软件 + 材质 + 场景环境 + 光线效果 + 设计流派`

- **推荐设计大师**（来自 ChatGPT 整理）：
  1. Philippe Starck（菲利普·史塔克）——创新感强，涵盖家居/照明/家具
  2. Karim Rashid（卡里姆·拉希德）——色彩鲜艳、线条流畅，擅长家居用品
  3. Patricia Urquiola（帕特里夏·乌尔基奥拉）——融汇传统与现代，擅长家具灯具
  4. Marcel Wanders（马塞尔·万德斯）——风格奇幻浪漫，涉及家居/照明/餐具
  5. Tom Dixon（汤姆·迪克森）——工业风家居代表，擅长灯具家具
- **产品主体**：品名、质感、工艺、纹理、类型、颜色等
- **渲染软件**：C4D、Maya、Blender、Unity Engine 等
- **材质**：金属、石材、宝石、纺织皮革、陶瓷、玻璃等
- **环境/光效**：同摄影写法
- **设计流派**（来自 ChatGPT 整理）：
  1. 传统手工艺：陶瓷、木工、玉石雕刻、纺织、刺绣等
  2. Art Nouveau 新艺术运动：自然曲线，用于家具/玻璃/珠宝
  3. Art Deco 装饰艺术：几何图形、镜面、奢华装饰
  4. Bauhaus 包豪斯：功能与简约，用于家具/灯具/陶瓷
  5. Mid-century Modern 中世纪现代：简洁流畅线条、有机造型
  6. Scandinavian Design 北欧设计：简约功能、自然材质
  7. Pop Art 波普艺术：大胆色彩与流行文化符号

### 实战对照：珠宝与沙发
均使用 `--v 5.1 --style raw` 提升真实感。

| 品类 | 摄影写法示例 | 工艺品写法示例 |
|------|--------------|----------------|
| 珠宝 | `Commercial Photography, Mitchell Feinberg, macro shot, 18k gold diamond necklace, luxury velvet display, studio lighting, volumetric lighting` | `Philippe Starck, 18k gold diamond necklace, C4D render, gold material, minimalist studio, rim light, Art Deco style` |
| 沙发 | `Commercial Beauty Shooting, Tom Nagy, front view, modular fabric sofa, beige linen texture, living room interior, natural window light` | `Karim Rashid, modular sofa, Blender render, textile fabric, pastel color, clean background, soft diffuse light, Mid-century Modern` |

### 隐藏玩法：品牌/设计师双引用
在上述两类之外，可直接调用知名品牌，甚至组合「某设计师为某品牌设计」。
- 示例 1：`Hermes Birkin bag, product photography` → 直接带出品牌调性
- 示例 2：`Philippe Starck design for Louis Vuitton, handbag` → 风格融合更强
> **风险提示**：并非所有设计师/品牌都能在 MJ 中生效；部分品牌调性过强难以改写；侵权风险需自行甄别。

Midjourney 基础实操与命令体系可参见 [[midjourney-operation-manual]]。

## 模特生成

### ChatGPT 生成提示词
第一步让 ChatGPT 帮忙生成模特人物 Prompt。中文沟通后转英文进入 MJ。可结合上述「摄影写法」公式，指定摄影师、机位、光效，得到更可控的模特基底。

### Midjourney 出图与迭代
- **敏感词规避**：实测 MJ 对「性感」类词极敏感，一写必拒。做法：去掉敏感词重试，若仍不过按返回提示逐步删减敏感描述，直至正常出图。
- **四宫格迭代**：
  - `U1`~`U4`：对应当前四宫格的序号，放大单张
  - `V1`~`V4`：以对应序号图为源做图生图迭代
  - 例：看中第 4 张 → 点 `V4` 进入图生图 → 再选定该张作为底图继续优化
- 最终挑定一版满意的模特图下载，模特素材完成。

## 服装/商品生成

手头无实拍图且避免版权风险，直接让 AI 生成。可套用上述「摄影写法」或「工艺品写法」公式。

文中示例（摄影写法）：
`A solid gray short sleeve with a dot of colored lettering print, commercial photography, studio lighting, white background`
生成后获得服装素材（默认白底）。

## 合成：Image Prompt 换装

### PS 抠图
1. 打开 PS，魔棒工具点选白底 → 反向选区 → `Ctrl+J` 新建图层。
2. 边缘残留锯齿/飞边用快速选择工具细修。作者 PS 入门级，强调方法论而非精修。
3. 导出透明底服装图，发到 Discord/MJ 连接处，上传完复制图片链接。

> 服饰还原的命中率与精细修补边界，可对照 [[ai-virtual-model-garment-restoration-limits]] 中原片换脸、骨骼驱动、人物底叠加服饰的差异。

### MJ Image Prompt 指令
在输入框输入 `/image prompt`，后拼接：`图片链接 + 之前生成模特时用的完整英文描述`，末尾加参数如 `--v 5 --iw 2`。

**完整指令示例**：
```
https://cdn.discordapp.com/attachments/.../garment.png The 185cm tall male model is wearing a white short sleeved T-shirt made of comfortable textured fabric, highlighting his athletic figure. His arms are very strong, and he is obviously a regular exerciser. The lower body of the male model is also very attractive. You can see him wearing a pair of slim fitting jeans. The close fitting design highlights the lines of his hips and legs. His leg muscles are well defined, indicating that he is strong and athletic. Standing against a white background, the male model looks very fresh and natural, giving a feeling of sunshine and confidence. His posture is very natural, showing confidence and elegance. Overall, this male model is a very charming and charming person with outstanding appearance and temperament. --v 5 --iw 2
```
- `--iw` (Image Weight)：控制参考图影响权重，范围 0~2，数值越大越贴近参考图服装细节。

## PS 创成式填充精修环节（后段闭环补强）

合成换装输出的图虽已成型，但常存在**背景单一、构图比例不符投放规格、边缘衔接生硬、残留水印/杂物**等问题。引入 Photoshop Beta (v24.6+) 的 **创成式填充** 功能作为「后段精修统一入口」，打通 `MJ 生成底图 → PS 精修定稿` 完整电商出图闭环。

### 环境准备与安装要点
1. **Creative Cloud** 登录后，左侧「Beta 版应用」安装 **Photoshop (Beta)**。
2. **账号地区必须设为美国**，否则不显示 Beta 入口。
3. 试用期 7 天，后续可通过社区通用补丁长期使用（原文附网盘链接，自行甄别）。
4. **常见卡点**：
   - 一直提示「正值高峰耐心等待」 → 未开代理/魔法，先开全局代理再启动 PS。
   - 生成按钮置灰 → 点「帮助」登录 Adobe ID 激活。
   - Win10 专业版最稳，企业版/精简版易报错。

### 核心应用场景与操作 SOP

#### 背景一键替换 / 场景迁移
- **场景**：MJ 出图多为纯色/简易背景，电商投放需符合「白底主图」「场景图」「详情页长图」等多规格。
- **操作**：选区工具（套索/矩形/对象选择）框选背景区域 → 点击上下文工具栏「创成式填充」 → 输入提示词如 `clean white background, studio lighting, e-commerce product photo` 或 `modern living room, soft natural light, minimal style` → 生成 3 备选缩略图挑选 → 图层面板自动生成「生成图层」，非破坏性编辑可随时回退。
- **技巧**：不输入提示词直接生成，PS 会根据主体自动脑补最合理的环境光影。

#### 构图比例微调 / 画布扩展
- **场景**：主图需 1:1，详情页需 3:4 或长图，视频封面需 16:9，重新跑 MJ 成本高且难控一致性。
- **操作**：`裁剪工具 (C)` 扩展画布至目标比例 → 选中透明/空白扩展区 → 创成式填充（可留空提示词） → 自动延伸主体周围纹理、光影、地面，保持透视一致。
- **边界**：仅适用于**固定机位、背景相对静止**的画面；若画面四周有动态物体（飘发、飞衣角、运动模糊），扩展易错位，需先在 MJ 端用 `--ar` 指定比例重跑。

#### 裁切区域智能补全 / 爆款图「二创」去重
- **场景**：参考竞品爆款图，仅保留主体核心区，其余区域用 AI 补全生成差异化新图，规避平台查重。
- **操作**：矩形选框保留主体核心 → 反选 → 创成式填充（提示词可指定 `clean gradient background` 或留空） → 快速产出「同主体、异背景/构图」新素材。
- **合规提示**：仅作素材差异化参考，**严禁直接盗用他人主体元素**；建议配合 MJ 重新生成主体，仅借用构图/色调参考。

#### AI 绘画细节修复 / 去水印 / 去杂物
- **场景**：MJ/Stable Diffusion 常见手指畸形、配饰穿模、不知名水印、背景杂物。
- **操作**：套索工具精确圈选问题区域 → 创成式填充（提示词留空或写 `remove watermark, seamless texture` / `realistic human fingers, correct anatomy`） → 生成 3 版挑最自然者 → 必要时再做一次局部精修。
- **优势**：秒级修复，避免「重新跑图 → 又出新问题」的循环；配合图层蒙版可随时对比前后。

#### 固定机位视频比例转换（延伸用法）
- **场景**：横屏素材需出竖屏版（或反向），不想重拍。
- **流程**：视频导入 PS → 视频时间轴取关键帧导出关键帧序列图 → 批量执行「画布扩展 + 创成式填充」 → 导回 PR/剪映合成视频。
- **限制**：仅适用于**背景静止、主体运动幅度小**的固定机位素材。

### 工作流集成建议
- **日常节奏**：每天用第三方数据工具（蝉妈妈/千瓜/飞瓜等）拆解类目爆款图文 → 识别高转化构图/色调/场景 → 用 MJ 按「摄影/渲染双公式」生成自有主体底图 → PS 创成式填充按投放规格批量出背景、改比例、修细节 → 直接上传千川/聚光/信息流测素材。
- **千川图文投放现状**：目前内测期，直投易判「低效素材」，需找直客报白；可提前建立「MJ 生成 → PS 精修 → 规格矩阵」素材库，抢全量开放红利期。

## 稳定性经验与边界（更新版）

- 衣服上**不要带字母或复杂图案**，纯色款最稳定。
- MJ 换装 + PS 精修**不以是否像真人做唯一评判**，以「能跑通投放审核、转化数据达标」为准。
- 英文功底更好可玩出更高阶效果，本版本为参考抖音原视频教程结合实操补充的文字复盘。
- 原文视频参考：https://v.douyin.com/AuXENRn/
- MJ 会员支付问题原文提到可淘宝代充，具体操作未展开。
- **PS 创成式填充为 Adobe Firefly 模型驱动，商用版权归 Adobe，按 Creative Cloud 订阅协议可商用；若账号为共享/破解版，商用风险自担。**

## 可复用框架（全链路闭环版）

先搭起框架再不断迭代。思路通了可衍生更多变种：

1. **关键词溯源** → Shutterstock 检索品类 → 提取英文关键词 → 按目标拆解保留/替换
2. **提示词组装** → 选定摄影写法/工艺品写法 → 填入摄影师/设计师、机位/软件、主体、环境、光效、流派
3. **模特生成** → ChatGPT 中文→英文提示词 → MJ 出图 → 敏感词规避 → U/V 迭代定稿
4. **服装/商品生成** → 套用同套公式 → MJ 出图 → PS 白底抠图
5. **合成换装** → Discord 传图取链 → `/image prompt 链接 + 模特完整描述 --v 5 --iw 2` → 多跑几轮挑选
6. **PS 精修定稿（新增闭环）** → 导入 PS Beta → 按投放规格执行：背景替换 / 画布扩展 / 裁切补全 / 细节修复 / 去水印 → 导出多规格成品（主图/详情页/视频封面/直播间素材）
7. **交付/投流** → 归档素材库（按品类/风格/规格标签） → 千川/聚光/信息流批量测款 → 数据复盘迭代提示词与精修策略

## 来源

- [20230418_118_derep](../sources/20230418_118_derep.md)
- 饼公子《非设计出身的人怎么迅速找到设计灵感，用 Midjourney 完成商品出图》2023-06-19（知识星球/龙哥盟）
- [20230627_023_derep](../sources/20230627_023_derep.md)
- PS2023beta 版的 Ai 创成式填充应用实例分享（归档文章）
- [20230711_103_derep](../sources/20230711_103_derep.md)
