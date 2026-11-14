---
title: Midjourney 商业产品出图提示词体系：从关键词挖掘到双公式实战
description: 系统沉淀饼公子《非科班也能快速搭思路，用 Midjourney 把商品图做出来》全文：Shutterstock 关键词挖掘工作流、摄影写法与工艺品写法双公式、5
  大摄影师 / 5 大设计师 / 渲染软件 / 材质 / 设计流派精选表、珠宝与沙发双案例实操、品牌 + 设计师组合玩法及商业落地边界提示。
category: agent-engineering
tags:
- Midjourney
- 商业出图
- 提示词工程
- 商品摄影
- 工艺品渲染
- Shutterstock
- 关键词挖掘
- 非设计师入门
- AI 电商
- 饼公子
date: 2023-06-19
updated: '2026-11-14'
---

## 概览

本页面沉淀饼公子 2023-06-19 在知识星球发布的实战分享《非科班也能快速搭思路，用 Midjourney 把商品图做出来》。核心在于为**非设计专业背景**的从业者提供一套**可落地的商业级 Midjourney 提示词构建体系**，覆盖从灵感来源挖掘、双公式组装、精选参考表、实战案例到商业落地边界的完整链路。

> **适用场景**：接到商业定制需求、需快速产出商品概念图/思路图、缺乏系统设计训练的 AI 绘图操作者。
> **核心心法**：「用摄影/渲染的专业逻辑写提示词，用 Shutterstock 反查行业通用视觉词汇，用『品牌 + 设计师』组合玩法打开差异化思路。」

---

## 一、灵感与关键词挖掘工作流：Shutterstock 反查法

### 为什么选 Shutterstock
- 老牌创意素材库，覆盖照片、插画、矢量、视频、音频
- 素材分类极细，广告、出版、网页、演示等商业场景全覆盖
- **核心价值**：能快速捕捉到某品类的**行业视觉规律与通用描述词汇**

### 标准操作步骤
1. 访问 `https://www.shutterstock.com/zh/`（需🪜）
2. 导航：浏览 → 图片 → 选择品类，或直接搜索品类关键词（如「手提包」）
3. 在结果页鼠标悬停图片 → 点击浮现的「关键词」提示
4. 下拉查看完整关键词列表，**直接复制**（建议切英文界面再复制）
5. 粘贴进 Midjourney 测试，再按目标微调

### 实战微调原则
| 目标 | 保留/修改策略 |
|------|----------------|
| 想要「保留背景整体画面感」 | 保留背景/环境/光效描述，重写主体部分 |
| 想要「主体高度还原参考图」 | 重点保留/细化主体描述（材质、结构、细节），背景可简化或替换 |
| 兼顾两者 | 先用垫图 逼近主体外观，再套双公式重组全画面 |

> **避坑提示**：Shutterstock 导出的关键词常含机翻痕迹（语序生硬、冗余词），直接喂 MJ 效果不稳，**必须人工梳理语序、去冗余、补专业术语**后再用。

---

## 二、商品提示词双核公式

做商业定制时，**按甲方 Brief 选公式**。两大公式分别对应「实拍摄影感」与「三维渲染/工艺品感」，底层逻辑互不冲突，可并行备选。

### 公式 A：摄影写法——最稳、最通用的商业广告逻辑

> **核心认知**：绝大多数商业广告本质是摄影作品。用摄影师思维写词，基本不翻车。

#### 标准公式
```
商业摄影/商业美拍 + 摄影师 + 拍摄机位 + 产品主体 + 场景环境 + 光线效果
```

#### 关键要素精选表

| 维度 | 推荐词汇 / 参考对象 | 备注 |
|------|---------------------|------|
| **基础定调** | Commercial Photography / Commercial Beauty Shooting | 固定前缀，锁定商业质感 |
| **摄影师（5 位精选）** | 1. Hiroshi Nonami（野波浩）——日系产品，细节与纹理<br>2. Tom Nagy（汤姆·纳吉）——加拿大，创意+精准技术，质感强<br>3. Steven Rothfeld（斯蒂文·罗斯菲尔德）——美式，擅长食物饮品，光色诱人<br>4. Jean Cazals（尚·卡扎尔）——法式，食物为主，构图创意与光控优秀<br>5. Mitchell Feinberg（米切尔·费恩伯格）——美式，奢侈品珠宝，极致细节精致感 | 来自 ChatGPT 整理，实测 MJ 能识别其风格特征 |
| **机位** | Close-up 特写、Front View 正面、Top-down 俯视、Low Angle 仰视、Macro 微距 | 按产品卖点选：珠宝用微距/特写，家具用正面/俯视 |
| **产品主体** | 品名 + 材质 + 质感 + 类型 + 颜色 + 结构细节 | 越具体越可控，如「Brown Leather Handbag, Crocodile Texture, Gold Hardware」 |
| **场景环境** | Solid Color Background 纯色背景、Studio Setting 棚拍环境、Seaside 海边、Bamboo Forest 竹林、Minimalist Interior 极简室内 | 纯色/棚拍最稳；生活化场景需配合光效协调 |
| **光线效果** | Natural Light 自然光、Studio Lighting 棚拍光、Caustics 色散/聚焦光斑、Diffraction 衍射、Rim Light 轮廓光、Volumetric Lighting 体积光 | 珠宝/玻璃/金属必加 Caustics/Rim Light；织物/哑光材质宜柔光 |

---

### 公式 B：工艺品/渲染写法——更具冲击力、可突破实拍物理限制

> **适用场景**：概念设计阶段、需强调材质工艺美感、非实拍可行的奇幻/未来感、产品静态展示图。

#### 标准公式
```
设计师 + 产品主体 + 渲染软件 + 材质 + 场景环境 + 光线效果 + 设计流派
```

#### 关键要素精选表

| 维度 | 推荐词汇 / 参考对象 | 备注 |
|------|---------------------|------|
| **设计师（5 位精选）** | 1. Philippe Starck（菲利普·史塔克）——法式创新感，跨家居/照明/家具<br>2. Karim Rashid（卡里姆·拉希德）——加拿大，高饱和色彩、流畅线条，家居用品<br>3. Patricia Urquiola（帕特里夏·乌尔基奥拉）——西班牙，传统+现代融合，家具灯具<br>4. Marcel Wanders（马塞尔·万德斯）——荷兰，奇幻浪漫，家居/照明/餐具<br>5. Tom Dixon（汤姆·迪克森）——英式工业风，灯具家具代表 | MJ 对这几位风格学习度高，调用稳定 |
| **产品主体** | 品名 + 质感 + 工艺 + 纹理 + 类型 + 颜色 | 比摄影写法更强调「工艺/纹理」词汇，如「Hand-stitched, Embossed Pattern」 |
| **渲染软件** | C4D (Cinema 4D)、Maya、Blender、Unity Engine、Unreal Engine 5、Octane Render、V-Ray、Redshift、KeyShot | 写软件名即可触发对应渲染质感；C4D/Octane/UE5 最常用 |
| **材质** | Metal 金属、Stone 石材、Gemstone 宝石、Textile/Leather 纺织皮革、Ceramic 陶瓷、Glass 玻璃、Wood 木材、Plastic/Resin 塑料树脂 | 可叠加：Polished 抛光、Brushed 拉丝、Matte 哑光、Translucent 半透明 |
| **场景环境** | 同摄影写法，或 Abstract Background 抽象背景、Floating Search 浮空展示 | 工艺品写法常用浮空/渐变抽象背景突显主体 |
| **光线效果** | 同摄影写法，额外可加：Global Illumination 全局光照、Subsurface Scattering 次表面散射、HDRI Lighting | SSS 必加于玉石/蜡/皮肤/半透材质；HDRI 提升环境真实感 |
| **设计流派（7 大流派）** | 1. Traditional Craft 传统手工艺（陶瓷/木工/玉雕/纺织/刺绣）<br>2. Art Nouveau 新艺术运动（自然曲线，家具/玻璃/珠宝）<br>3. Art Deco 装饰艺术（几何/镜面/奢华，家居/珠宝）<br>4. Bauhaus 包豪斯（功能/简约，家具/灯具/陶瓷）<br>5. Mid-century Modern 中世纪现代（流畅线条/有机造型，家具/照明）<br>6. Scandinavian Design 北欧设计（简约/功能/天然材质，家具/陶瓷/玻璃）<br>7. Pop Art 波普艺术（大胆色彩/流行符号，家居装饰) | 选一个流派即可锁定整体设计语言，避免风格混杂 |

---

## 三、双案例实操对照：珠宝与沙发

> 所有案例均使用 **V5.1 + `--style raw`** 提升真实感、降低 MJ 默认审美干扰。

### 珠宝设计案例

#### 摄影写法
```text
Commercial Photography, Jewelry Photography, Mitchell Feinberg, Macro Shot, 
18K Gold Diamond Ring, Princess Cut Center Stone, Pavé Setting, 
Studio Setting, Gradient Gray Background, 
Studio Lighting, Rim Light, Caustics, Sharp Focus, 8K --style raw --v 5.1
```
**关键点**：指定 Mitchell Feinberg（珠宝摄影大师）+ 微距机位 + 钻石专业术语 + Rim Light/Caustics 还原火彩。

#### 工艺品写法
```text
Philippe Starck, Luxury Ring, 18K Rose Gold, Diamond, Pavé Setting, 
C4D, Octane Render, Precious Metal, Gemstone, 
Floating, Abstract Dark Background, 
Global Illumination, Subsurface Scattering, Rim Light, 
Art Deco Design Style --style raw --v 5.1
```
**关键点**：Starck 风格 + C4D/Octane 双渲染 + 材质细分 + Art Deco 流派（几何奢华感契合珠宝）。

---

### 沙发设计案例

#### 摄影写法
```text
Commercial Photography, Furniture Photography, Tom Nagy, Front View, 
Modular Sofa, Bouclé Fabric, Beige, Rounded Arms, Deep Seat, 
Minimalist Living Room, Large Window, Natural Light, 
Soft Diffused Lighting, Volumetric Lighting, 8K --style raw --v 5.1
```
**关键点**：Tom Nagy（质感擅长）+ 正面机位 + 面料材质细节 + 生活化场景 + 自然柔光。

#### 工艺品写法
```text
Patricia Urquiola, Modular Sofa, Bouclé Fabric, Beige, Rounded Forms, 
Blender, Cycles Render, Textile, Wood, 
Studio Setting, Clean Gradient Background, 
Studio Lighting, Soft Shadows, Global Illumination, 
Scandinavian Design, Mid-century Modern --style raw --v 5.1
```
**关键点**：Urquiola（软体家具强）+ Blender/Cycles + 双流派叠加（北欧+中古）形成「温暖克制」调性。

---

## 四、第三种玩法：品牌 + 设计师 组合策略

> **核心思路**：「请设计师 X 为品牌 Y 设计产品」——利用 MJ 对知名品牌调性与设计师风格的双重学习，快速生成**带品牌辨识度的差异化概念图**。

### 玩法 1：单一品牌调性迁移
```
Product Design, [Brand Name] Style, [Product Category], [Material/Color Details], Studio Lighting --style raw --v 5.1
```
示例：`Hermès Style, Handbag, Togo Leather, Saddle Stitch, Gold Hardware` → 自带爱马仕「马鞍缝线+托戈皮+金属扣」视觉基因。

### 玩法 2：设计师 × 品牌 双重加持
```
[Designer Name] Design for [Brand Name], [Product Category], [Spec Details], [Rendering/Photo Setup] --style raw --v 5.1
```
示例：`Philippe Starck Design for Dyson, Hair Dryer, Metallic Finish, Blender, Octane` → 同时得到 Starck 的有机曲面感与 Dyson 的工程美学。

### 实战提示与风险边界
| 提示 | 说明 |
|------|------|
| **并非所有设计师/品牌组合都有效** | MJ 对部分冷门设计师学习不足；强调性品牌（如 Supreme, Balenciaga）调性极强，难被外部设计师风格覆盖 |
| **侵权风险自甄别** | 概念图/内部沟通图可用；若用于对外发布、生产制造，需规避商标、专利外观、商业外观权风险 |
| **组合实验低成本** | 单张出图成本极低，建议建立「品牌×设计师」组合测试表，批量跑通后再筛选 |

---

## 五、商业落地边界与交付纪律

> 饼公子原文结语强调：**MJ 做概念图、思路图极高效，但落地仍离不开工业设计师与工厂配合。**

### MJ 能做到的（高价值区）
- 0→1 方向探索：一天跑出 20+ 可讨论方向
- 甲方沟通对齐：用图说话替代口头描述，大幅降低认知偏差
- 素材产出：背景图、氛围图、营销物料配图、电商主图参考
- 设计师协作前置：给工业设计师/建模师提供明确的「风格参考图+材质意向」

### MJ 做不到/不建议直接做的（必交接区）
| 领域 | 必须由专业角色把关的关键点 |
|------|----------------------------|
| **结构工程** | 尺寸公差、壁厚、加筋、装配结构、受力分析 |
| **材料工艺** | 真实材料物性、表面处理工艺、注塑/冲压/五金工艺可行性、成本核算 |
| **合规安全** | 国标/行标、环保认证（ROHS/REACH）、锐边倒角、儿童用品安全规范 |
| **生产转化** | 3D 建模（Rhino/SolidWorks/UG）、工程图出图、开模 DFM 评审、试模跟进 |

### 建议交付 SOP
1. **MJ 阶段**：按双公式产出 3-5 组风格迥异的方向图 → 甲方/内部评审定向
2. **设计师接手**：工业设计师按定向图建模、出工程图、BOM 梳理
3. **工厂验证**：打样、测试、修模、小批量试产
4. **全程留痕**：保留 MJ 提示词、版本迭代图、评审决策记录，便于复盘与复用

---

## 六、关联知识库页面速查

| 相关主题 | 页面链接 | 互补关系 |
|----------|----------|----------|
| Midjourney 基础操作与参数命令体系 | [[midjourney-operation-manual]] | 本页双公式为进阶应用层，基础参数、基础指令见该页 |
| AI 电商模特/虚拟模特生产线 | [[ai-ecommerce-mj-model-production]] | 换装合成、服饰还原边界，与商品静态图形成「人+品」完整电商素材链 |
| 虚拟模特服饰还原能力边界 | [[ai-virtual-model-garment-restoration-limits]] | 三条技术路线命中率对比，说明何时必须回归 PS/实拍 |
| Midjourney 共享账号变现复盘 | [[midjourney-shared-account-monetization-playbook]] | 信息差变现全链路，对比本页「技能变现」路径 |
| AI 绘画提示词反查与风格复现 | [[ai-art-prompt-reverse-engineering]] | 从成品图反推提示词的通用方法，可复用于本页案例复盘 |
| AI 绘画灵感检索与工具目录 | [[ai-art-inspiration-tool-directory]] | Shutterstock 之外的灵感源站点、风格图鉴（如白翼撒旦 MJ 风格合集） |
| 内容工作台与提示词沉淀流程 | [[content-workbench-pipeline]] | 将本页双公式、精选表封装为 Skill/模板，接入飞书妙记→AI 提炼→所见即所得改稿全链路 |
| 判定记录与指令规则沉淀 | [[judgment-memo-review-loop]] / [[outline-instruction-rule-distillation]] | 把每次商品出图的「甲方 Brief → 提示词 → 选图 → 修改」沉淀为可复用指令规则 |

---

## 七、速查卡片：双公式一页通

```
┌────────────────────────────────────────────────────────────────────┐
│                    商品提示词双公式速查卡                          │
├──────────────────┬────────────────────────────────────────────────┤
│ 摄影写法         │ Commercial Photography + 摄影师(5选1) + 机位   │
│                  │ + 产品主体(材质/结构/色) + 环境 + 光效         │
│ 适用             │ 实拍感主图、详情页氛围图、营销物料、甲方最易通过│
├──────────────────┼────────────────────────────────────────────────┤
│ 工艺品写法       │ 设计师(5选1) + 产品主体(工艺/纹理) + 渲染软件  │
│                  │ + 材质 + 环境 + 光效 + 设计流派(7选1)         │
│ 适用             │ 概念设计、材质工艺特写、非实拍可行风格、差异化 │
├──────────────────┼────────────────────────────────────────────────┤
│ 组合玩法         │ 品牌风格迁移 / 设计师×品牌双重加持             │
│ 风险             │ 侵权自查、强调性品牌难覆盖、冷门设计师失效     │
├──────────────────┼────────────────────────────────────────────────┤
│ 关键参数         │ --v 5.1 --style raw (提升真实感/降低审美干扰)  │
│ 灵感源           │ Shutterstock 搜品类 → 悬停取关键词 → 人工梳理  │
│ 落地边界         │ MJ 负责「方向/氛围/材质意向」，结构/工艺/合规/生产│
│                  │ 须交接工业设计师+工厂验证                        │
└──────────────────┴────────────────────────────────────────────────┘
```

---

> **更新记录**  
> - 2023-06-19：初版沉淀，基于饼公子知识星球原文整理  
> - 后续可补充：实战中的「品牌×设计师」组合测试表、不同品类的高频提示词模板库、与 [[content-workbench-pipeline]] 集成的 Skill 封装版本

## 来源

- [20230627_023_derep](../sources/20230627_023_derep.md)
