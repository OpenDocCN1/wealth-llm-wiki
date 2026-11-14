---
title: Midjourney 实操手册：从基础入门到商业级产品关键词两大公式
description: 整合 Midjourney 基础操作、参数命令体系，新增商业级产品关键词两大核心公式（摄影写法/工艺品写法）及精选摄影师、设计师、渲染软件、材质、设计流派清单，补全从
  Shutterstock 提取关键词到商业定制出图的完整进阶路径。
category: agent-engineering
tags:
- midjourney
- AI绘画
- 实操手册
- prompt
- 商业定制
- 摄影写法
- 工艺品写法
- 关键词公式
- 电商主图
- agent-engineering
date: 2026-04-26
updated: '2026-11-14'
---

本页以天辉（「AI 绘画联盟」星球创始人、龙哥盟航海家）放出的 Midjourney 基础实操手册为骨架，叠加饼公子 2023-06-19 在龙哥盟分享的《非科班也能快速搭思路，用 Midjourney 把商品图做出来》实战复盘，把“跑通第一张图”到“命令与参数体系”再到“商业级产品关键词两大公式”的完整路径沉淀下来。同时记录这份手册背后的行动心法：先动手，好事才有机会上门；再共建，让手册越长越厚。

## 先动手，再共建

天辉在龙哥盟发过《赚钱一句话，衍生一个“AI 绘图”IP》的帖子，因此拿到一颗龙珠，此后把精力集中在 AI 绘画上。今年 3 月初，他在航海中做了一场启航分享《AI 绘画的新进展和未来趋势：ChatGPT 带来的变革》，并把分享内容全部授权给航海伙伴，允许大家拿去变现。很多圈友当天就拿到正反馈，还有人直接发来感谢红包。这个“先动起来”的起点，让圈友 @浅色 8ug 的喵 正式踏上 AI 绘画之路，并写下《1 年没赚回门票，2 月航海我赚了 5 倍》。

他说过一句话：“能帮到人的才叫人脉。”所以他又额外准备了这份 Midjourney 基础攻略，想把人再往前推一步。这里的心法可以对照 [[ai-service-first-deal-loop]] 中的最小成交闭环：先跑通一个动作，再谈更多；也可以对照 [[ai-partner-project-engagement]] 中“持续分享保持可见度”的起步姿态。

---

## 一、跑通第一张图

### 出图核心操作：/imagine

在聊天框输入 `/imagine`，在弹出的菜单中选择 `imagine prompt`，在输入框里写描述词。例如输入 `vibrant califonia flower`（充满活力的加利福尼亚花朵），按回车即可。画面会一点点生成，一分钟内就能产出一张图。这是 Midjourney 最核心的一步，所有 AI 绘图操作都绕不开它。

### 付费订阅

免费额度有限，想多用功能需要付费订阅。订阅入口在官网账户页。大致三档：

- 基础版：10 美元/月，适合少量出图、轻度使用
- 标准版：30 美元/月，适合大量出图、重度使用
- 企业版：60 美元/月，适合重要图片、保密使用

按年订阅可在原价基础上打八折。

---

## 二、把描述这件事搞明白：Prompt

Prompt 本质是一段很短的文本短语，用来告诉机器你想画出什么。完整的方法论还可参考 [[ai-painting-keyword-control-archive]] 中“把关键词写到位”的提示词写作切口。

### 简单 Prompt

一个词、一个短语，甚至一个 emoji 都能作为提示词，例如 `a dog`、`The big tree beside the street`、`🤖`。

### 进阶 Prompt

进阶提示词可以包含一个或多个图片链接（Image Prompts，即图生图/垫图）、多段文本描述，以及一个或多个参数。参数放在提示词最末尾，固定格式一般是 `--` 加英文字符，例如 `--ar 3:4` 代表长宽比 3:4，`--v 4` 代表使用第 4 版模型。

### Prompt 六条心得

**1. 提示词不要太长**。一个词或一个 emoji 已足够生成图像；太短的提示词更偏 Midjourney 默认风格，太长也不代表效果更好，很多元素不一定会被完整呈现。

**2. 语法重要，但没“用词”重要**。Midjourney 对语法和句子结构不敏感，对用词非常敏感。尽量用更具体的同义词，比如与其写 big，不如试 enormous、larger、crucial、important、considerable、material。单词数量越少，每个词的影响力越大；用逗号分隔语义，用括号、连字符或 and、with、of 组合元素。

**3. 多写想要什么，别写不想要什么**。写“一个没有蛋糕的派对”，画面里反而可能出现蛋糕。要移除元素，用后面的 `--no` 参数。

**4. 细节尽量多想一点**。Prompt 更像是“限定词”，你限定的部分会被认真理解，未限定的部分由 AI 自由发挥。可以从这些方向补充细节：主题、媒介、环境、光线、颜色、情绪、构图。

**5. 数量词要具体**。“three cats”比“cats”更贴近想法，“a flock of birds”比“birds”更有画面感。

**6. 学会用修饰词**。指定艺术媒介（颜料、蜡笔、刮板、印刷机、亮片、墨水、彩纸）、精确描述、不同时代的视觉风格、情绪词、颜色、环境，都能大幅改变画面气质。

---

## 三、Blend：不用写提示词的图像融合

Blend 不需要描述词，直接把 2 到 5 张图丢进去，AI 会把它们融合成一张新图。限制是不能在图的基础上再加文字描述；想要一边垫图一边描述，或一次融合超过 5 张图，应使用图生图。为了让融合效果更好，输入的两张图最好保持比例一致。

使用方式：输入 `/blend`，选中后按提示上传图片，点击发送即可。点击 “more” 按钮找到 “dimensions” 可以调整长宽比。

---

## 四、模型与分辨率扩大

### 模型怎么选

目前有 1、2、3、4、5 几个常规版本，数字越大模型越新；另有 Niji（动漫）、Test、Testp 等特殊模型。用法是在描述词后加后缀：`--v 1`、`--v 2`、`--v 3`、`--v 4`、`--v 5`、`--niji`、`--test`、`--testp`。

- **v5**：一致性高，擅长理解自然语言提示，能生成更高分辨率图像。
- **v4**：当前默认模型（不带后缀即用它）。对动物、地点、物体有更多知识积累，处理小细节能力强，也能应对多角色或对象的复杂提示。v4 内部有 4a、4b、4c 三个子版本，`--style 4a`、`--style 4b`、`--style 4c` 切换，其中 `--style 4c` 等价于 `--v 4`。
- **旧模型**：v1、v2、v3、hd 各有风格和适用场景。
- **Niji**：Midjourney 与 Spellbrush 合作，专门用于动画与插画风格，对动漫审美、动态镜头、动作场景、人物中心构图表现强。
- **Test/Testp**：测试模型，可搭配 `--creative` 获得更多样化组合。test 风格更强烈，testp 更偏写实。

切换模型可以在描述词后追加后缀，也可以用 `/settings` 命令在菜单中点选。

### 分辨率扩大

Midjourney 先生成一张低分辨率“四宫格”预览图，旁边有按钮：U1–U4 放大对应位置那张图，V1–V4 以对应位置的图为基础再延伸生成 4 张新图。点击 U 放大后还会出现新的放大选项。

放大方案对照：

- **默认 U 阶放大**：平滑提升细节与画幅，清晰度逐步增强、尺寸变大；初版网格中的瑕疵往往在放大时被重新演绎。
- **Light Upscale（轻量放大）**：用 `--uplight` 或 Light Upscale Redo 按钮，强化少量纹理与细节，风格更柔和、噪点感更低。
- **Beta Upscale（轻细节放大）**：用 `--upbeta` 或 Beta Upscale Redo 按钮，额外细节不多，对人像、光滑材质尤为友好，画面保持度高。
- **Upscale to Max（最大化放大）**：源自 v1、v2、v3、hd 时代的专用按钮，能强行拉大并堆叠细节，现行模型已不支持。
- **Niji 模型自带 U 阶放大**：专为 `--niji` 动漫模型优化，可加 `--upanime`。
- **Remaster（重塑）**：把用 v1、v2、v3 模型生成的旧放大图，按 `--test` 与 `--creative` 的逻辑融合原始构图与 test 模型表现力，再次升级。

---

## 五、出图命令

命令的触发格式是在聊天框输入 `/` 加英文关键词，常用命令包括：

- `/ask`：向机器人提问
- `/blend`：多张图片融合
- `/daily_theme`：查看每日主题推送
- `/docs`：检索官方手册（需添加 Charon the FAQ Bot 机器人）
- `/faq`：常见问答
- `/fast`：切换 fast 绘图模式
- `/help`：基础帮助
- `/imagine`：图像生成核心入口
- `/info`：查看账号信息、剩余时长
- `/stealth`：私密绘图模式
- `/public`：公开绘图模式
- `/subscribe`：付费订阅链接
- `/settings`：查看与修改默认设置
- `/prefer option`、`/prefer option list`、`/prefer suffix`：自定义参数组合
- `/show`：借助 Job ID 复现历史作品
- `/relax`：切换 relax 绘图模式
- `/remix`：开启修饰模式

### 用户信息查询类命令

- `/info` 可查看当前排队任务、运行中任务、订阅类型、到期时间、剩余 fast 时长等。
- `/subscribe` 查看订阅状态并续订。
- `/fast` 使用优先算力，速度更快但每月有额度限制，耗尽后无法继续生成；`/relax` 使用闲置服务器资源，不受时长限制，可无限生成，日常速度差异不大、高峰期明显变慢，仅标准版与企业版可用。
- `/public` 与 `/stealth` 控制作品是否进入画廊供他人按描述词搜索。

### 设置与预设

- `/settings` 可一键设定默认行为，按钮变绿即表示后续无需重复输入命令或参数。可以默认选择模型版本、质量、风格等。
- `/prefer option set <名称> <值>` 把多个参数打包成一个自定义词；`/prefer option list` 查看映射；把 value 清空并发送即可删除。
- `/prefer suffix` 为所有提示词自动追加指定后缀，只能加参数，不能加普通词汇。

### 历史作品复现：/show

用 Job ID 找回并继续编辑历史作品。查找 Job ID 的方法：从个人主页 `midjourney.com/app/` 查找、从图片链接中解析（`jobId=` 后的字符串）、从下载文件名提取、在图片下方发送 📧 表情让机器人返回图片信息。

---

## 六、出图参数

当前可用参数：`--ar`、`--chaos`、`--no`、`--q`、`--seed`、`--stop`、`--style`、`--stylize`、`--uplight`、`--upbeta`、`--niji`、`--hd`、`--test`、`--testp`、`--v`、`--creative`、`--iw`、`--sameseed`、`--video`。已弃用参数包括：`--width`/`--w`、`--height`/`--h`（被 `--ar` 取代），`--fast`（被 `--quality` 取代）等。

### 核心参数详解

- `--ar`（`--aspect`）：调整宽高比，用冒号分隔两个整数，默认 1:1。例如 `--ar 3:4` 适合小红书，`--ar 9:16` 适合抖音竖屏。
- `--chaos`：混沌度，0–100，默认 0。数值越高，结果越出乎意料、构图越天马行空；数值低则更稳定可控。
- `--no`：排除不想出现的元素，例如 `--no yellow` 表示剔除黄色。与复杂提示词中的负权重 `red::-.5` 语义等效。
- `--q`（`--quality`）：渲染质量等级，可选 0.25、0.5、1、2。质量调高耗时长、细节丰富并增加 GPU 算力消耗，但不影响分辨率本身。追求手绘抽象感时低质量也可能更合适。
- `--seed`：种子号，0–4294967295，用随机数值生成视觉噪场作为初始起点。相同提示词与种子时图像相似；v4、v5 与 niji 在提示词、种子和参数固定时可完全重写一样画面，v1-v3/test/testp 只能生成相似但不完全相同的图。`--sameseed` 让初始网格四张图使用相同起始噪点，只兼容 v1、v2、v3、test、testp。
- `--stop`：停止步数，10–100，默认 100。数值越小停止越早，图像越模糊、细节越少；只对初始生成有效，放大阶段不响应，但初始图像更柔和会影响最终放大细节。
- `--style`：切换 v4 系列子风格（4a/4b/4c），如 `--style 4b`。
- `--stylize`（`--s`）：控制默认美学风格介入程度，数值越高越艺术化，但可能偏离提示词。不同模型默认值与可调范围不同。
- `--tile`：平铺参数，生成的图像可作为重复瓷砖使用，适合无缝织物、壁纸、纹理图案。
- `--v`（`--version`）：指定模型版本。
- `--video`：保存生成四张初始图像的进度短视频。生成时给描述词加 `--video`，生成结束后在目标图上添加 ✉️ 信封反应，可获得下载链接。目前只有 v1、v2、v3、test、testp 支持，且无法记录放大过程。

### 图生图进阶与图像权重

图像提示可以单独使用、与文本混合，也可以把多张不同风格的图片组合。基础操作是先把图片上传到聊天框，拖拽进输入框获得图片链接，再继续写描述词和参数。v4/v5 会把图像当作生图起点，结构、配色、构图更贴近参考，但有时显刻板；v3 更偏向抽象灵感参考。

`--iw` 调节图像提示与文本提示的权重，默认 0.25，可变范围从 -10000 到 10000，数值越大参考图存在感越强，仅早期模型生效。相关的三套服饰还原技术路线可参考 [[ai-virtual-model-garment-restoration-limits]]。

### Remix 修图

启用 Remix 后，可以在变化时修改提示词、参数、模型版本，借助初始图像的整体组成作为新 Job 的一部分继续演化，适合改变光影、变换环境或重塑主题。开启方式：`/prefer remix` 或在 `/settings` 中打开 Remix mode。启用后，V1–V4 和 Make Variations 操作都会先弹出文本框，允许基于原有描述调整。

### 复杂提示词：多样 Prompt 与权重

用 `::` 作为分隔符可以把两个或多个独立概念分开处理。例如 `hot dog` 生成热狗图，`hot:: dog` 则得到一只“温暖的狗”。双冒号之间不要有空格。

在双冒号后加数字可指定相对权重：模型 1、2、3 只接受整数，模型 4 支持小数，未指定时默认为 1。权重看相对比例，例如 `hot::2 dog` 与 `hot::100 dog` 效果相同（只要比例相同）。负权重可移除元素，例如 `red::-.5` 降低红色程度；`--no red` 是等效写法。

---

## 七、免费出图时长

给图片评分可以赚免费时长：在任何页面点 😊 给你喜欢的画面投票。每天评分排名前 1000 的用户，可获得 1 小时免费 Fast 模式时长；高评分图片会进入社区的 Rank 版块。当赠送时长到账时会收到 Midjourney Bot 的消息提醒。Web 端评分入口：`midjourney.com/app/ranking/`。

---

## 八、先别等完全体

手册后面还有命令列表、更多参数、图生图进阶、Remix、免费时长等内容会逐步补全，但核心提醒是：先别急着等“完全体”，先把第一张图跑出来，再去感受命令和参数的差异。动手之后，好事才会真的发生。同时也鼓励使用者参与共建：读到某个片段有启发，写下使用心得；发现哪里可补，标上章节号后 @ 天辉，合适的内容会被贴到攻略下方，让手册越长越厚。这种“先手工跑通、再沉淀复用”的思路，与 [[ai-workbench-business-pipeline]] 中“先跑通业务链路再封装成 Skill”的做法一脉相承。

---

## 九、商业级产品关键词两大公式（核心新增）

> 来源：饼公子 2023-06-19 龙哥盟分享《非科班也能快速搭思路，用 Midjourney 把商品图做出来》

非设计专业的人接到商业定制需求时，第一反应往往是手足无措。临时补设计基础来不及，但可以通过**结构化关键词公式**快速锁定设计方向，用 Midjourney 高效产出商品图。完整进阶路径为：

**Shutterstock 检索品类 → 提取关键词 → 套用公式 → 迭代出图 → 商业定制交付**

### 思路来源：Shutterstock 关键词提取法

**网址**：[https://www.shutterstock.com/zh/](https://www.shutterstock.com/zh/)（需🪜）

**操作路径**：浏览 → 图片 → 选择品类 → 搜索关键词 → 鼠标悬停图片查看浮现关键词 → 点进详情页拉到底获取完整关键词列表 → 切换网页语言为英文 → 复制关键词到 Midjourney 测试

**实操示例（手提包）**：
- 搜索「手提包」→ 点击单张图 → 获取关键词：「环保米色时尚帆布手提袋隔离在白色背景上。可重复使用的杂货袋和购物。模型的设计模板。正面视图」
- 调整语序逻辑后丢入 MJ 测试
- 若想要 LV 风格手提包，搜「棕色牛皮手提包」提取关键词，再按目标调整：保留背景描述则改写非背景部分；突出产品本身则重写产品描述

---

### 公式一：摄影写法（商业广告本质多为摄影作品）

> **核心逻辑**：用商业摄影的逻辑写商品，基本不会出错。

**公式结构**：
```
商业摄影/商业美拍 + 摄影师 + 拍摄机位 + 产品主体 + 场景环境 + 光线效果
```

**关键词对应**：
- 商业摄影/商业美拍：`Commercial Photography` / `Commercial Beauty Shooting`
- 拍摄机位：特写、正面、俯视、仰视等
- 产品主体：具体品名、材质、质感、类型、颜色等
- 环境：纯色背景、海边、竹林、室内等
- 光效：自然光、棚拍光、色散、衍射等

#### 精选商业产品摄影师清单（来自 ChatGPT 整理）

| 摄影师 | 国籍/风格 | 擅长领域 | 关键词建议 |
|--------|-----------|----------|------------|
| **Hiroshi Nonami (野波浩)** | 日本 | 商业产品摄影，捕捉细节与纹理，作品精致吸睛 | `Hiroshi Nonami style` |
| **Tom Nagy (汤姆·纳吉)** | 加拿大 | 商业产品摄影，创意与精准技术，质感表现强 | `Tom Nagy style` |
| **Steven Rothfeld (斯蒂文·罗斯菲尔德)** | 美国 | 食物饮料摄影，光色诱人 | `Steven Rothfeld style` |
| **Jean Cazals (尚·卡扎尔)** | 法国 | 食物摄影，构图创意与光线控制优秀 | `Jean Cazals style` |
| **Mitchell Feinberg (米切尔·费恩伯格)** | 美国 | 奢侈品珠宝摄影，注重细节精致感 | `Mitchell Feinberg style` |

#### 实战示例：珠宝设计（摄影写法）
```
Commercial Photography, Mitchell Feinberg, close-up shot, diamond necklace, platinum material, intricate pavé setting, white studio background, dramatic studio lighting, volumetric lighting, caustics, 8k, highly detailed --v 5.1 --style raw --ar 3:4
```

#### 实战示例：沙发设计（摄影写法）
```
Commercial Photography, Hiroshi Nonami, front view, modern minimalist sofa, bouclé fabric texture, warm beige color, living room interior, natural window light, soft shadows, 8k, photorealistic --v 5.1 --style raw --ar 3:4
```

---

### 公式二：工艺品写法（三维渲染/工艺品视角，冲击力更强）

> **核心逻辑**：很多商品用三维工艺/渲染能达到比摄影更棒的效果。

**公式结构**：
```
设计师 + 产品主体 + 渲染软件 + 材质 + 场景环境 + 光线效果 + 设计流派
```

**关键词对应**：
- 产品主体：品名、质感、工艺、纹理、类型、颜色等
- 渲染软件：`C4D`、`Maya`、`Blender`、`Unity Engine` 等
- 材质：金属、石材、宝石、纺织皮革、陶瓷、玻璃等
- 环境：纯色背景、海边、竹林、室内等
- 光效：自然光、棚拍光、色散、衍射等
- 设计流派：见下表

#### 精选工艺品/工业设计大师清单（来自 ChatGPT 整理）

| 设计师 | 国籍/风格 | 擅长领域 | 关键词建议 |
|--------|-----------|----------|------------|
| **Philippe Starck (菲利普·史塔克)** | 法国 | 创新感强，涵盖家居、照明、家具等 | `Philippe Starck style` |
| **Karim Rashid (卡里姆·拉希德)** | 加拿大 | 色彩鲜艳、线条流畅，擅长家居用品 | `Karim Rashid style` |
| **Patricia Urquiola (帕特里夏·乌尔基奥拉)** | 西班牙 | 融汇传统与现代，擅长家具灯具 | `Patricia Urquiola style` |
| **Marcel Wanders (马塞尔·万德斯)** | 荷兰 | 风格奇幻浪漫，涉及家居照明餐具 | `Marcel Wanders style` |
| **Tom Dixon (汤姆·迪克森)** | 英国 | 工业风家居产品代表，擅长灯具家具 | `Tom Dixon style` |

#### 精选渲染软件关键词
- `Cinema 4D` / `C4D` — 运动图形、产品可视化首选
- `Maya` — 影视级建模渲染
- `Blender` — 开源全能，几何节点强
- `Unreal Engine` / `Unity Engine` — 实时渲染、交互展示
- `Octane Render` / `Redshift` / `V-Ray` / `Corona Renderer` — 离线渲染器，写实度极高

#### 精选材质关键词库
| 材质大类 | 细分关键词示例 |
|----------|----------------|
| **金属** | `brushed aluminum`、`polished stainless steel`、`brass`、`titanium`、`anodized metal`、`gold plating` |
| **石材/宝石** | `marble`、`onyx`、`travertine`、`quartz`、`diamond`、`sapphire`、`emerald cut` |
| **纺织/皮革** | `bouclé fabric`、`nappa leather`、`suede`、`velvet`、`linen`、`woven textile` |
| **陶瓷/玻璃** | `matte ceramic`、`glazed porcelain`、`frosted glass`、`borosilicate glass`、`crystal glass` |
| **木材/天然** | `walnut wood`、`oak veneer`、`bamboo`、`rattan`、`cork` |

#### 精选设计流派/风格关键词库

| 设计流派 | 时期/特征 | 适用品类 | 关键词建议 |
|----------|-----------|----------|------------|
| **传统手工艺** | 各地文化独有 | 陶瓷、木工、玉石雕刻、纺织、刺绣 | `traditional craftsmanship`、`artisanal` |
| **Art Nouveau (新艺术运动)** | 19世纪末-20世纪初，自然曲线 | 家具、玻璃、珠宝 | `Art Nouveau`、`organic curves`、`whiplash lines` |
| **Art Deco (装饰艺术)** | 20-30年代，几何图形、镜面、奢华 | 家居、珠宝 | `Art Deco`、`geometric patterns`、`mirrored surfaces`、`luxury` |
| **Bauhaus (包豪斯)** | 20世纪初德国，功能与简约 | 家具、灯具、陶瓷 | `Bauhaus`、`functionalism`、`minimalist geometric` |
| **Mid-century Modern (中世纪现代)** | 50-60年代，简洁流畅线条、有机造型 | 家具、照明 | `Mid-century Modern`、`organic shapes`、`tapered legs` |
| **Scandinavian Design (北欧设计)** | 简约功能、自然材质 | 家具、陶瓷、玻璃 | `Scandinavian Design`、`hygge`、`light wood`、`neutral palette` |
| **Pop Art (波普艺术)** | 60年代，大胆色彩与流行文化符号 | 家居装饰 | `Pop Art`、`bold colors`、`graphic patterns`、`halftone` |

#### 实战示例：珠宝设计（工艺品写法）
```
Philippe Starck, diamond ring, platinum band, micro-pavé setting, brilliant cut center stone, C4D, Octane Render, precious metal material, gemstone material, black velvet background, dramatic rim lighting, caustics, 8k, masterpiece --v 5.1 --style raw --ar 3:4
```

#### 实战示例：沙发设计（工艺品写法）
```
Karim Rashid, modular sofa, vibrant orange upholstery, molded polyurethane foam, seamless design, Blender, Cycles, plastic polymer material, textile material, minimalist studio background, soft studio lighting, subsurface scattering, 8k, highly detailed --v 5.1 --style raw --ar 3:4
```

---

### 隐藏玩法：品牌 + 设计师组合拳

除了知名设计师，还能直接调用知名品牌，甚至两者结合，形成**“请某位著名设计师为某个品牌设计产品”**的思路。

#### 玩法一：源自知名品牌的产品
```
product design, [品牌名], [产品类别], [材质细节], [环境光效], --v 5.1 --style raw
```
示例：`product design, Hermès, handbag, togo leather, saddle stitching, studio lighting, white background`

#### 玩法二：著名设计师操刀的知名品牌产品
```
[设计师名] for [品牌名], [产品类别], [材质工艺], [渲染规格], --v 5.1 --style raw
```
示例： `Philippe Starck for Kartell, chair, polycarbonate, injection molding, C4D, Octane, studio lighting`

> ⚠️ **提示**：并非所有设计师/品牌都能起效。部分品牌调性太强难以改变，也有些设计师风格未被 MJ 所学习。**侵权风险需自行甄别**，商业交付前务必确认合规边界。

---

## 十、电商主图模特生产线补充实操：敏感词规避、U/V迭代与 /image prompt 服装合成

本节承接 [[ai-ecommerce-mj-model-production]] 中 ChatGPT 生成提示词、Midjourney 生成模特与服装并通过 image prompt 在 MJ 内完成换装合成的电商主图生产线实操复盘，补充归档文章《电商主图里模特也能 AI 来了：从零搭一套可复用的 MJ 模特生产线》里可直接复用的操作细节。

### 核心工具组合：ChatGPT + Midjourney

先把需求描述写出来。第一步让 ChatGPT 帮忙生成模特的人物 Prompt，沟通可以用中文，写好后再用翻译工具翻成英文。市面上可用的接口链接变化很快，归档中未放具体地址，建议自行确认稳定入口。

### 敏感词规避

实测 Midjourney 对“性感”这类词很敏感，一写上去基本直接拒图。规避做法是把敏感词去掉再试，若仍不过，按 MJ 返回的提示逐步删减敏感描述，直到能正常出图为止。这是电商模特生产线的首道风控，与 [[ai-painting-keyword-control-archive]] 的关键词写作纪律一致。

### U/V 四宫格迭代

四张初稿出来后，若不满意可微调或直接图生图迭代，在 MJ 界面操作：

- U1、U2 等指的是当前四宫格里的序号位置，用于放大。
- V1、V2 等指的是要拿哪几张图去做图生图的来源。

例如看中第四张，点 V4 进入图生图，再选定该张作为底图继续优化。挑定满意版本后下载，模特素材即完成。

### /image prompt 服装合成与 --iw --v 参数

衣服素材可同步用 Midjourney 生成，例如描述 “A solid gray short sleeve with a dot of colored lettering print”。生成后衣服图默认白底，需抠图：

- PS 用魔棒工具点选白底，记得反向选区，快捷键 Ctrl+J 新建图层。
- 边缘残留锯齿与飞边用快速选择工具细修。

抠干净后导出，上传到 Discord 对接 Midjourney，复制上传后获得的图片链接。

在输入框输入 `/image prompt`，后面依次拼接：图片链接 + 之前生成模特时用的完整英文描述，末尾加上参数。

**归档中的完整指令示例**：
```
The 185cm tall male model is wearing a white short sleeved T-shirt made of comfortable textured fabric, highlighting his athletic figure. His arms are very strong, and he is obviously a regular exerciser. The lower body of the male model is also very attractive. You can see him wearing a pair of slim fitting jeans. The close fitting design highlights the lines of his hips and legs. His leg muscles are well defined, indicating that he is strong and athletic. Standing against a white background, the male model looks very fresh and natural, giving a feeling of sunshine and confidence. His posture is very natural, showing confidence and elegance. Overall, this male model is a very charming and charming person with outstanding appearance and temperament. - Upscaled by --v 5 --iw 2
```

**实操经验**：衣服上不要带字母或复杂图案，效果更稳定，纯色款最好。`--v` 指定模型版本，`--iw` 调节图像提示与文本提示的权重，数值越大参考图存在感越强。此流程与 [[ai-ecommerce-mj-model-production]] 中 image prompt 参数用法及稳定性边界的讨论相呼应。

### 迭代与变现心法

该版本为参考抖音原视频教程 https://v.douyin.com/AuXENRn/ 后，结合自身实操补充的文字复盘。英文功底越好可玩出更高级效果。整体思路是先把框架搭起来，后续不断迭代；MJ 会员无 Visa 卡时，归档作者提及可淘宝找人代充。最终效果靠后处理和多次生成调整，方法胜在快，不满意就多跑几遍。

本生产线与 [[ai-virtual-model-garment-restoration-limits]] 中的服饰还原三条技术路线、命中率与 Photoshop 修补边界共同构成电商模特 AI 影像的能力边界图谱。

---

## 十一、交叉引用速查

| 相关主题 | 页面链接 | 关联点 |
|----------|----------|--------|
| AI 绘画关键词写作与定制商单 | [[ai-painting-keyword-control-archive]] | 关键词写到位、敏感词规避、定制商单案例 |
| 电商主图 MJ 模特生产线 | [[ai-ecommerce-mj-model-production]] | ChatGPT 生成提示词、image prompt 换装、稳定性边界 |
| AI 虚拟模特服饰还原能力边界 | [[ai-virtual-model-garment-restoration-limits]] | 三条技术路线、命中率、PS 修补边界 |
| AI 作画工具目录与灵感检索 | [[ai-art-inspiration-tool-directory]] | 提示词反查、风格复现、可视化风格对照 |
| 提示词反向工程与风格复现 | [[ai-art-prompt-reverse-engineering]] | 从成品图反推参数、单变量迭代 |
| 白翼撒旦 MJ 风格图鉴合集 | [[baiyi-mj-style-atlas-feishu-archive]] | 可视化风格对照、stop 指令鬼影效果 |
| AI 工作台业务链路与 Skill 封装 | [[ai-workbench-business-pipeline]] | 先跑通再封装、返工点沉淀 |
| 内容工作台流水线 | [[content-workbench-pipeline]] | 素材沉淀、选题挖掘、偏好学习、多平台分发 |
| 首笔 AI 变现最小闭环 | [[ai-service-first-deal-loop]] | 先动手跑通、不挑项目、接单交付收款 |

---

## 来源

- [20230418_118_derep](../sources/20230418_118_derep.md)
- 饼公子 2023-06-19 龙哥盟分享《非科班也能快速搭思路，用 Midjourney 把商品图做出来》
- [20230627_023_derep](../sources/20230627_023_derep.md)
