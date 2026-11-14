---
title: 电商主图 MJ 模特生产线实战拆解
description: 基于 ChatGPT 生成提示词、Midjourney 生成模特与服装，并通过 image prompt 在 MJ 内完成换装合成的电商主图生产线实操复盘。覆盖提示词校准、敏感词规避、四宫格迭代、PS
  抠图与 image prompt 参数用法及稳定性边界。补入非设计师用 Shutterstock 反查关键词、按摄影/渲染双公式组装商品词、再用 image prompt
  实现换装合成的完整变体链路，关联虚拟模特换装与服饰还原边界。
category: agent-engineering
tags:
- AI模特
- 虚拟模特
- 电商主图
- Midjourney
- ChatGPT
- 提示词
- image prompt
- agent-engineering
date: 2026-01-10
updated: '2026-11-14'
---

## 核心链路概览

从零搭一套可复用的 MJ 模特生产线：关键词溯源 → 提示词组装 → 模特生成 → 服装生成 → PS 抠图 → MJ image prompt 合成换装主图。整体胜在快，不满意多跑几遍，后处理与迭代决定最终质感。

该链路与 [[ai-virtual-model-ecommerce-photo-archive]] 中温妮 2023-03-31 关于 AI 人像/虚拟模特七天跑通变现闭环的实战记录、以及 [[ai-virtual-model-garment-restoration-limits]] 中服饰还原三条技术路线的边界讨论可对照阅读。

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

## 稳定性经验与边界

- 衣服上**不要带字母或复杂图案**，纯色款最稳定。
- 最终效果靠后处理和多生成几次调整，**不以是否像真人做唯一评判**。
- 英文功底更好可玩出更高阶效果，本版本为参考抖音原视频教程结合实操补充的文字复盘。
- 原文视频参考：https://v.douyin.com/AuXENRn/
- MJ 会员支付问题原文提到可淘宝代充，具体操作未展开。

该方法属于 AI 绘画工具链在电商影像的落地分支，与 [[ai-art-inspiration-tool-directory]] 梳理的灵感检索、提示词组装、华语友好工具三条分轨，以及从展示库成品图反查参数的方法路径相衔接。

## 可复用框架（全链路版）

先搭起框架再不断迭代。思路通了可衍生更多变种：

1. **关键词溯源** → Shutterstock 检索品类 → 提取英文关键词 → 按目标拆解保留/替换
2. **提示词组装** → 选定摄影写法/工艺品写法 → 填入摄影师/设计师、机位/软件、主体、环境、光效、流派
3. **模特生成** → ChatGPT 中文→英文提示词 → MJ 出图 → 敏感词规避 → U/V 迭代定稿
4. **服装/商品生成** → 套用同套公式 → MJ 出图 → PS 白底抠图
5. **合成换装** → Discord 传图取链 → `/image prompt 链接 + 模特完整描述 --v 5 --iw 2` → 多跑几轮挑选
6. **后处理** → PS 精修边缘、调色、加字版式 → 交付

## 来源

- [20230418_118_derep](../sources/20230418_118_derep.md)
- 饼公子《非设计出身的人怎么迅速找到设计灵感，用 Midjourney 完成商品出图》2023-06-19（知识星球/龙哥盟）
- [20230627_023_derep](../sources/20230627_023_derep.md)
