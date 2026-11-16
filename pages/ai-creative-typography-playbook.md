---
title: AI 创意字四大形态全流程实操手册：光影字、镶嵌字、隐形字、海报字
description: 系统拆解 AI 创意字四大核心形态的完整制作流程：底图准备、主模型选择、关键词编写、ControlNet 参数调优，附应用场景与变现思路、模型文件打包下载。基于吴东子
  7 天实测复盘沉淀，覆盖 Stable Diffusion + ControlNet 可复用 SOP。
category: agent-engineering
tags:
- AI绘画
- Stable Diffusion
- ControlNet
- 创意字
- 光影字
- 镶嵌字
- 隐形字
- 海报字
- 提示词工程
- 参数调优
- 商业变现
- 模型打包
- 吴东子
date: 2023-07-18
updated: '2026-11-17'
---

## 概览

本页面沉淀自吴东子 2023-07-18 发布的飞书文档《肝了整整七天！AI 创意字完整拆解课》，系统梳理 **光影文字、镶嵌文字、隐形文字、海报文字** 四大 AI 创意字形态的端到端制作方法论。核心逻辑围绕 **底图准备 → 主模型选择 → 关键词编写 → ControlNet 参数调优** 四大环节展开，并为每种形态标注适配场景与变现路径，文末附带全套模型文件下载入口。

> **来源**：吴东子，飞书文档《AI 创意字四大形态拆解与实操全流程》（2023-07-18）  
> **模型包**：文末网盘地址含全部所需模型文件，下载即用

---

## 核心制作四步法（通用底层逻辑）

无论哪种形态，稳定复现的关键都在于把以下四个环节按序跑通：

| 环节 | 核心动作 | 关键判断点 |
|------|----------|------------|
| **1. 底图准备** | 文字轮廓图 / 遮罩图 / 深度图 / 线稿图的生成与预处理 | 分辨率、对比度、边缘干净度是否满足 ControlNet 输入要求 |
| **2. 主模型选择** | 依据风格需求挑选大模型（实写、插画、赛博朋克、极简等） | 模型与目标风格的收敛度、是否需要 LoRA 叠加 |
| **3. 关键词编写** | 正向提示词锁定风格/材质/光照，反向提示词屏蔽伪影/变形 | 权重分配、语序对生成结果的影响、是否引入风格参照词 |
| **4. ControlNet 调优** | 模块预处理器选择、控制权重、起止控制步长、Resize Mode 设置 | 不同形态对应的 ControlNet 模型（Canny/Depth/Lineart/MLSD 等）参数差异 |

> **跨页引用**：该四步法与 [[stable-diffusion-advanced-practical-guide]] 中的「5 大商业落地玩法」工作流、[[artistic-qr-code-sd-controlnet-workflow]] 的 ControlNet 参数调优 SOP、[[ai-art-prompt-reverse-engineering]] 的提示词拆解方法论形成互补，建议并行阅读。

---

## 形态一：光影文字

### 视觉特征
利用光影投射、折射、透射形成文字轮廓，常见于霓虹灯投影、阳光穿过树叶投影、玻璃折射字等效果。

### 适配场景
- 品牌 Logo 光影演绎
- 活动海报主视觉
- 电商主图氛围强化
- 视频片头字效

### 制作要点
| 环节 | 关键配置 |
|------|----------|
| 底图 | 纯黑背景 + 白色文字轮廓（或矢量导出 PNG），分辨率 1024×1024 以上 |
| 主模型 | 实写类大模型（如 Realistic Vision、Juggernaut XL）或赛博朋克风格模型 |
| 关键词 | `volumetric lighting, caustics, light projection, sharp focus, 8k, ray tracing, octane render` + 材质词（`glass, neon, water surface`） |
| ControlNet | **Depth** 模型，预处理器 `depth_midas`，控制权重 0.8~1.0，起控步长 0.0~0.2，止控步长 0.8~1.0，Resize Mode: `Scale to Fit` |

### 变现思路
- 单张定制光影字 50~200 元/单（视复杂度）
- 批量生成光影字素材包上传素材网（站酷海洛、视觉中国、Adobe Stock）
- 接品牌方年度视觉包单（含 Logo 光影字、海报字、动态字效）

---

## 形态二：镶嵌文字

### 视觉特征
文字由花朵、晶体、金属零件、自然元素（树叶、贝壳）、食物等微观物体拼贴/镶嵌而成，强调材质肌理与立体感。

### 适配场景
- 化妆品/珠宝/酒类包装字效
- 杂志封面排版字
- 节日营销专题字（如春花镶嵌字、冰晶镶嵌字）
- 电商详情页装饰性标题

### 制作要点
| 环节 | 关键配置 |
|------|----------|
| 底图 | 文字轮廓蒙版（白字黑底），边缘需平滑无锯齿 |
| 主模型 | 材质表现力强的模型（如 DreamShaper、RevAnimated）+ 对应材质 LoRA（`flower_lora`, `crystal_lora`, `metal_lora`） |
| 关键词 | `inlaid, embedded, mosaic, macro photography, texture detail, subsurface scattering, 8k, unreal engine 5` + 具体材质词（`rose petals, amethyst, gold filigree, autumn leaves`） |
| ControlNet | **Canny** 模型，预处理器 `canny`，控制权重 1.0~1.2，起控步长 0.0，止控步长 1.0，Resize Mode: `Crop and Resize` |

### 变现思路
- 单字定制 30~150 元，整套字库报价 2000~8000 元
- 制作「镶嵌字生成器」小程序/网页工具，按次付费或会员制
- 与包装设计公司合作，作为字效外包供应商

---

## 形态三：隐形文字

### 视觉特征
文字隐藏在画面纹理、噪点、自然景观、抽象图案中，需特定角度/光线/滤镜才能识别，或通过视觉欺骗实现「隐形」。

### 适配场景
- 密室逃脱/解谜游戏线索设计
- 品牌隐藏彩蛋营销（扫码揭示）
- 艺术展览互动装置
- 社交媒体互动贴图（找字挑战）

### 制作要点
| 环节 | 关键配置 |
|------|----------|
| 底图 | 文字轮廓反相（黑字白底）或灰度渐变图，作为 ControlNet 输入 |
| 主模型 | 抽象/纹理生成类模型（如 `TextureXL`、自训练的纹理 LoRA） |
| 关键词 | `camouflage, hidden text, optical illusion, noise pattern, texture blending, seamless pattern, high frequency detail` |
| ControlNet | **Lineart** / **MLSD** 模型，预处理器 `lineart_standard` 或 `mlsd`，控制权重 0.6~0.8，起控步长 0.2~0.4，止控步长 0.6~0.8，Resize Mode: `Scale to Fit` |

### 变现思路
- 设计「隐形字互动 H5」为品牌导流，项目制报价 5000~30000 元
- 制作隐形字贴纸/周边（需特定滤镜/偏光片可见），走电商零售
- 知识付费：录制隐形字设计教程，定价 99~299 元

---

## 形态四：海报文字

### 视觉特征
文字与画面深度融合，字体本身成为海报主视觉载体，包含 3D 立体字、质感字、动态变形字、环绕构图字等。

### 适配场景
- 电影/剧集/综艺主视觉海报标题
- 演唱会/音乐节主视觉字效
- 新媒体爆款文章封面字
- 品牌年度关键词海报系列

### 制作要点
| 环节 | 关键配置 |
|------|----------|
| 底图 | 文字矢量轮廓 + 可选的构图引导线（几何形状、透视网格） |
| 主模型 | 综合能力强的大模型（SDXL 基础模型、Juggernaut XL、DreamShaper XL）+ 风格 LoRA |
| 关键词 | `typography poster, 3d text, lettering design, composition, dynamic layout, cinematic lighting, volumetric fog, masterpiece, 8k` + 设计流派词（`swiss design, brutalism, y2k, vaporwave, bauhaus`） |
| ControlNet | **多 ControlNet 叠加**：<br>1. `Canny` 锁定字形结构（权重 1.0）<br>2. `Depth` 控制空间层次（权重 0.8）<br>3. `OpenPose` / `Reference Only` 控制字符动态/风格一致性（可选） |

### 变现思路
- 单张海报字设计 500~5000 元（视客户体量与版权要求）
- 签约成为品牌/文娱公司指定字效供应商，月结/年框
- 打包「海报字风格 LoRA」在 Civitai / LiblibAI 上架分成
- 开设「AI 海报字设计实战班」，学费 299~1999 元

---

## 模型文件打包下载

文中所需全部模型已整理打包，含：
- 4 类形态对应的大模型（含 SDXL 与 SD1.5 版本）
- 材质/风格 LoRA 包（花卉、晶体、金属、霓虹、赛博朋克、包装设计等）
- ControlNet 模型文件（Canny、Depth、Lineart、MLSD、OpenPose）
- 预处理器模型文件

> **下载地址**：见原飞书文档末尾网盘链接（需自行转存）  
> **使用提示**：建议在 Stable Diffusion WebUI 的 `models/Stable-diffusion`、`models/Lora`、`extensions/sd-webui-controlnet/models` 对应目录下放入后重启生效。

---

## 交叉引用与延伸阅读

| 主题 | 关联页面 | 说明 |
|------|----------|------|
| ControlNet 深度调优 | [[stable-diffusion-advanced-practical-guide]] | 覆盖 ControlNet 15 模型测评、预处理器本地化、商业落地 5 大玩法 |
| 艺术二维码同构工作流 | [[artistic-qr-code-sd-controlnet-workflow]] | 同为 ControlNet + 底图控制范式，参数调优思路可迁移 |
| 提示词反查与风格复现 | [[ai-art-prompt-reverse-engineering]] | 从成品图反推关键词要素，辅助海报字风格词库构建 |
| 批量生产与变现闭环 | [[ai-mj-emoji-batch-monetization]] | 批量出图→矩阵分发→平台变现的完整 SOP，可映射至创意字素材包上架 |
| AI 绘画商业变现全景 | [[ai-commercial-applications-practical-assessment]] | 七大主流变现路径实测复盘，定位创意字在「私人订制/素材分成/团队裂变」中的位置 |
| 虚拟模特换装流程 | [[ai-ecommerce-mj-model-production]] | MJ 生成底图→PS 精修的电商闭环，海报字可复用「MJ 出底图→SD ControlNet 精控→PS 合成」链路 |
| LoRA 定向训练实证 | [[stable-diffusion-lora-finetuning-playbook]] | 单件服装/材质 LoRA 训练方法，可用于训练专属镶嵌字材质 LoRA |

---

## 实操清单（可直接复制到待办）

- [ ] 下载模型包并按目录归置，重启 WebUI 验证加载无报错
- [ ] 跑通光影字最小闭环：纯黑白底图 → Realistic Vision → Depth ControlNet → 出 3 张满意图
- [ ] 跑通镶嵌字最小闭环：白字黑底蒙版 → DreamShaper + flower_lora → Canny ControlNet → 出 3 张满意图
- [ ] 跑通隐形字最小闭环：反相底图 → TextureXL → Lineart ControlNet → 出 3 张满意图
- [ ] 跑通海报字最小闭环：矢量轮廓 → Juggernaut XL + 双 ControlNet(Canny+Depth) → 出 3 张满意图
- [ ] 整理 4 类形态的高复用提示词模板（含正反向、权重、风格参照词）
- [ ] 产出 20 张样片（每类 5 张），建立作品集/素材包
- [ ] 上架素材网/小程序/淘宝测试变现，记录转化数据
- [ ] 如跑通，封装为「AI 创意字定制服务 SOP」或「教程/工具」进行放大

---

## 版本记录

| 版本 | 日期 | 变更说明 |
|------|------|----------|
| v1.0 | 2023-07-18 | 首次沉淀：四大形态制作全流程、参数表、变现路径、模型包入口、交叉引用索引 |

---

> **提示**：本页面为结构化知识沉淀，具体参数需结合显存、模型版本、SD WebUI 版本实测微调。建议先跑通「最小闭环」再逐步扩展参数实验空间。

## 来源

- [20230718_099_derep](../sources/20230718_099_derep.md)
