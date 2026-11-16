---
title: Stable Diffusion 进阶玩法与商业落地实战指南
description: 整合吴东子 ControlNet 15 模型全测评深度实操，补全部署教程、素材采集、6 大商业落地玩法（动漫转写实、真人转动漫、姿态表情精控、线稿上色、主角一致性、AI
  创意字）及整合包下载入口，强化 SD 进阶商业化能力图谱；新增航海分享实战变现案例（帆布袋/头像/四维彩超/历史人物还原）、ControlNet 预处理器中文本地化技巧、CivitAI
  模型与 LoRA 推荐库、抠图工具链对接实物变现完整流程
category: agent-engineering
tags:
- Stable Diffusion
- ControlNet
- LoRA
- Midjourney
- AI绘画
- 商业落地
- 电商模特
- 模型微调
- 提示词工程
- 工作流沉淀
- 吴东子
- 整合包
- 变现案例
- 预处理器本地化
- 抠图工具链
- AI创意字
- 光影字
- 镶嵌字
- 隐形字
- 海报字
date: 2025-01-15
updated: '2026-11-17'
---

## 概览

本页面沉淀自作者历时两个月的 Stable Diffusion 系统学习与实战复盘，并**深度整合吴东子「一周深扒，15 款 ControlNet 全部摸透了」实战归档**，同时**补入航海分享（大刘 2023-06-28）中的变现导向 SD 实战案例**，聚焦**进阶玩法**、**商业场景落地**、**工具链对比**与**方法论沉淀**四大维度。核心观点：SD 的核心优势在于**可控性**与**本地化部署**，通过 ControlNet 实现精准的姿态、构图、结构控制，是其区别于 Midjourney 等闭源模型的关键护城河；但 LoRA 训练成果的商用版权仍处灰色地带，落地时需严守合规红线。

> **来源说明**：完整图文版与详细操作截图见飞书文档：[https://wx65rrreyex.feishu.cn/docx/SQ8JdLEmroom9WxGtgScIfyinTg](https://wx65rrreyex.feishu.cn/docx/SQ8JdLEmroom9WxGtgScIfyinTg)  
> 吴东子 ControlNet 15 模型全测评原文归档：[https://ry5hwpuf7b.feishu.cn/docx/NeqIdWC9PovqQ6xruAJcErqHnxc](https://ry5hwpuf7b.feishu.cn/docx/NeqIdWC9PovqQ6xruAJcErqHnxc)  
> 吴东子 AI 创意字完整拆解课归档：[https://ry5hwpuf7b.feishu.cn/docx/VfbzdxsF6orYgSxE7tXcRWyMnBf](https://ry5hwpuf7b.feishu.cn/docx/VfbzdxsF6orYgSxE7tXcRWyMnBf)  
> 航海分享实战案例来源：大刘《SD 工具的实操方法和案例应用分享》2023-06-28  
> 文中「CN」统指 **ControlNet** 插件；第 6-3 节商业落地的换模特、换背景实现均依赖 ControlNet；**LoRA 模型目前不可商用**，落地前务必确认授权边界。

---

## 一、核心定位：为什么选 Stable Diffusion？

### 与 Midjourney 的本质差异

| 维度 | Stable Diffusion | Midjourney |
|------|------------------|------------|
| **部署形态** | 本地/私有化部署，数据不出域 | 云端 SaaS，依赖 Discord/Web 界面 |
| **可控性** | **极高**：ControlNet、Inpaint、LoRA、Hypernetwork 等精细控制 | 中等：主要靠 Prompt 与参数，局部修改依赖 Vary/Zoom/Remix |
| **迭代速度** | 秒级出图，支持批量、流水线自动化 | 受队列限制，批量需开多账号或用第三方工具 |
| **商用风险** | 模型权重开源（SD1.5/SDXL），但衍生 LoRA/Checkpoint 版权复杂 | 官方声明付费用户拥有商用权，但不提供模型资产所有权 |
| **学习曲线** | 陡峭：需懂参数、插件、模型管理、显存优化 | 平缓：自然语言 Prompt 即可上手 |
| **适用场景** | **标准化、可复现、需精准控制的商业流水线**（电商模特、建筑渲染、IP 角色一致性、AI 创意字） | **探索期、灵感期、非标准化创意输出**（概念图、插画、情绪板） |

> **关键判断**：SD 不是 MJ 的「平替」，而是**工业级生产工具**与**创意探索工具**的分野。商业落地若需「同一模特换 50 套服装、同一场景换 20 个角度、同一姿态生成 100 张一致性角色、文字融入光影/纹理/场景中形成创意海报」，SD + ControlNet 是唯一可规模化的方案。参见 [[midjourney-operation-manual]]、[[ai-ecommerce-mj-model-production]]。

### 两个月学习曲线的关键拐点

| 阶段 | 核心任务 | 产出物 | 耗时参考 |
|------|----------|--------|----------|
| **入门（Week 1-2）** | 本地部署/WebUI 操作、基础参数、Prompt 语法、常用模型下载 | 能跑通 txt2img/img2img，出可用图 | 20-30h |
| **进阶（Week 3-6）** | **ControlNet 全系列用法**、**LoRA 训练/推理**、Inpaint/Outpaint、ControlNet+LoRA 组合、X/Y/Z Plot 批量对比 | 掌握「姿态锁定、构图锁定、线稿上色、深度引导、文字融合」等核心控制能力 | 60-80h |
| **落地（Week 7-8）** | 真实商业项目拆解：电商换模特、换背景、IP 角色一致性、批量出图流水线、质检 SOP、AI 创意字定制 | 产出可交付的标准化工作流文档、素材包、参数模板 | 40-60h |

> **避坑提示**：不要试图一次性学全所有插件。**ControlNet 15 种预处理器只需精通 5-6 种**（OpenPose、Canny、Depth、Lineart、Tile、MLSD）即可覆盖 90% 商业场景。参见 [[stable-diffusion-beginner-guide]]、[[stable-diffusion-lora-finetuning-playbook]]。

---

## 二、ControlNet 15 模型全景图与部署教程

### 模型分类速查表（吴东子实测整理）

| 类别 | 模型/预处理器 | 核心能力 | 典型输入素材 | 商业落地场景 | 难度 |
|------|--------------|----------|--------------|--------------|------|
| **姿态/人体** | **OpenPose** | 骨骼关键点提取，精准控制姿态、手势、面部 | 人体图/视频帧 | 换模特保持姿态、动作规范化生成、模特动作迁移 | ⭐⭐ |
| | **OpenPose_Full** | 含面部+手部关键点的完整版 | 人体特写 | 精细表情/手势控制、证件照姿态标准化 | ⭐⭐ |
| | **DW_OpenPose** | 更精准的手部/面部检测 | 高清人像 | 手部动作还原、微表情捕捉 | ⭐⭐⭐ |
| **结构/边缘** | **Canny** | 边缘结构保持，线稿上色、草图转实图 | 线稿/边缘图/实拍图 | 产品线稿渲染、建筑草图出图、Logo 矢量化、**隐形字边缘控制** | ⭐ |
| | **Lineart / Lineart_anime** | 更细腻线条提取，动漫/插画风友好 | 手绘线稿/漫画分镜 | 漫画分镜上色、插画线稿着色、IP 角色线稿批量上色、**海报字线条控制** | ⭐⭐ |
| | **MLSD** | 直线结构检测，室内/建筑线条敏感 | 室内照片/建筑图 | 室内设计结构保持、建筑线条提取、**镶嵌字几何结构控制** | ⭐⭐ |
| **深度/空间** | **Depth / Depth_Anything** | 空间结构/景深保持，换背景不塌陷 | 实拍图/3D渲染图 | 换背景保持空间关系、室内设计换风格、产品放新场景、**光影字立体感控制** | ⭐⭐ |
| | **Normal_Map** | 法线贴图，表面几何细节 | 3D模型渲染/实拍 | 材质细节保持、浮雕/纹理生成 | ⭐⭐⭐ |
| | **Seg / Seg_UFADE20K** | 语义分割，区域级控制 | 实拍图 | 区域替换、局部重绘、分区域换装 | ⭐⭐ |
| **特殊控制** | **Tile** | 局部细节增强、高清修复、放大重绘 | 低分辨率图/需放大图 | 电商主图 4K 放大、局部重绘修复、细节补全、**创意字高清放大** | ⭐ |
| | **Inpaint** | 重绘区域蒙版控制 | 蒙版图 | 局部修改、去水印、物体移除、换装局部、**创意字局部微调** | ⭐⭐ |
| | **IP-Adapter / Reference_Only** | 图像风格/特征注入（非官方 CN，常配合） | 参考风格图/人脸图 | 风格迁移、人脸身份保持、服装纹理注入、**创意字风格一致性** | ⭐⭐ |
| | **Shuffle** | 打乱图像特征重组 | 任意图像 | 创意变体生成、灵感探索 | ⭐⭐⭐ |
| | **T2I_Adapter** | 轻量级适配器，多条件融合 | 多类型条件图 | 多控制条件并行、移动端部署 | ⭐⭐⭐ |
| | **QR_Code / QR_Code_Monster** | 二维码结构保持生成艺术二维码 | 二维码图 | 品牌营销艺术二维码、可扫码海报 | ⭐⭐ |

> **实战口诀**：**「姿态用 OpenPose，结构用 Canny/Depth/MLSD，线稿用 Lineart，分割用 Seg，放大用 Tile，局部用 Inpaint，风格用 IP-Adapter，二维码用 QR_Code，创意字用 Depth+Canny+Lineart+Tile 组合拳」**——按需求选预处理器，而非全开。

### 本地部署标准化流程（Windows + NVIDIA GPU）

```
1. 环境准备
   - Python 3.10.11（勿用 3.11+，兼容性最稳）
   - Git for Windows
   - NVIDIA 驱动 ≥ 530，CUDA 11.8 / 12.1
   - 显存 ≥ 8GB（跑 SDXL/多 ControlNet 建议 16GB+）

2. WebUI 克隆与启动（推荐 Automatic1111 v1.9+）
   git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui.git
   cd stable-diffusion-webui
   # 编辑 webui-user.bat 添加启动参数：
   set COMMANDLINE_ARGS=--xformers --enable-insecure-extension-access --api --listen
   .\webui-user.bat

3. ControlNet 插件安装
   - 扩展页 → 可用页 → 搜索 "ControlNet" → 安装 "sd-webui-controlnet" (by Mikubill)
   - 或直接克隆到 extensions 目录：
     cd extensions
     git clone https://github.com/Mikubill/sd-webui-controlnet.git
   - 重启 WebUI，Settings → ControlNet → 勾选 "Allow other script to control this extension"、"Do not append map to output"、"Save detected maps"

4. 15 个预处理器模型下载（约 6.5GB）
   - 方式 A：首次启用各预处理器时自动下载（需科学上网）
   - 方式 B：手动下载打包好放入 models/ControlNet/annotators/
     HuggingFace: lllyasviel/ControlNet-v1-1 (SD1.5) / lllyasviel/ControlNet-v1-1 (SDXL)
     关键文件：body_pose_model.pth, hand_pose_model.pth, facenet.pth, dpt_hybrid-midas-501f0c75.pt, network-latest.onnx 等
   - 方式 C：使用吴东子整合包（含全部预处理器模型+常用基座+VAE+Embeddings），下载见文末

5. 验证部署
   - txt2img 页勾选 ControlNet → 单元 1 → Enable → Preprocessor 选 "openpose_full" → Model 选 "control_v11p_sd15_openpose"
   - 传入一张人体图 → Generate → 输出骨骼图与生成图同构即成功
```

> **避坑**：预处理器模型版本必须与 ControlNet 插件版本对应；SD1.5 与 SDXL 模型**不可混用**；显存不足加 `--lowvram --medvram` 启动参数。

---

## 三、素材采集与预处理标准化规范

### 各模型对应的素材准备 SOP

| 模型 | 素材来源 | 采集/制作标准 | 关键质检项 | 批量化工具 |
|------|----------|--------------|------------|------------|
| **OpenPose 系列** | 自拍/模特拍摄/视频截帧/动作素材库 | 分辨率≥512、全身/半身/特写分类、光照均匀、背景纯净 | 关键点完整无遮挡、手部可见、面部朝正 | `openpose-cli` 批量跑关键点 JSON、自动裁剪对齐 |
| **Canny** | 产品线稿/建筑草图/手绘边缘/实拍图转边缘 | 线条闭合清晰、无噪点、分辨率匹配生成分辨率 | 边缘完整度>95%、无断线、线宽一致 | Photoshop Action / `cv2.Canny` 批量脚本 |
| **Depth** | 实拍场景图/3D渲染深度图/MiDaS 推理生成 | 景深层次分明、主体与背景深度差明显 | 深度图灰度分布合理、无伪影 | MiDaS/Depth-Anything 批量推理脚本 |
| **Lineart** | 手绘线稿/漫画分镜/矢量图转线稿 | 线条纯净无阴影、闭合区域明确、风格统一 | 线条连续性、无色块残留 | `lineart-anime` 批量转换、Clip Studio 导出 |
| **MLSD** | 室内全景/建筑立面/结构化场景 | 直线结构丰富、透视正确、无广角畸变 | 直线检测召回率>90% | 手动筛选为主 |
| **Seg** | 实拍图/分割数据集/自动分割生成 | 语义类别准确、边界贴合、类别数可控 | mIoU>0.85（自测） | SAM/SEEM 自动分割 + 人工修正 |
| **Tile** | 低分辨率成品图/需放大素材 | 无严重压缩伪影、主体完整 | 原图质量下限：512×512 | 无需额外处理 |
| **Inpaint** | 需修改区域蒙版（白=重绘，黑=保留） | 蒙版边缘羽化 5-10px、覆盖完整目标区域 | 蒙版与目标对齐、无多余区域 | Photoshop / `cv2.dilate` 自动扩展 |
| **IP-Adapter / Ref** | 风格参考图/人脸参考图/服装细节图 | 单主体、光照标准、特征显著、分辨率≥512 | 特征可识别度高、无版权风险 | 人工精选 + 批量重命名 |
| **QR_Code** | 标准二维码图（纠错级 H/最高） | 纯黑白、边距≥4 模块、版本≤10 | 扫码通过率 100%（多设备测试） | `qrcode` 库批量生成标准码 |
| **创意字专用底图** | 文字矢量图/设计稿/手绘草图 | **纯黑文字透明底、边缘锐利、无描边、分辨率≥1024** | 文字识别度 100%、无断笔、笔画粗细均匀 | Illustrator/PS 导出 PNG、批量重命名脚本 |

> **素材合规红线**：**全链路自查素材版权**——模特肖像需书面授权、产品图需品牌方授权、场景图优先自拍/购买版权/CC0/MJ 付费生成；**严禁**爬虫抓取 Pixiv/ArtStation/Instagram/小红书等平台图片作为训练或 ControlNet 输入素材。创意字底图文字部分建议使用**无版权字体**（思源黑体、站酷快乐体、得意黑等）或**自购商用字体授权**。

---

## 四、航海分享实战变现案例（大刘 2023-06-28 复盘）

> **核心理念**：工具无贵贱，能用顺手且服务变现的才是好工具。技术只是出图手段，先想清楚变现路径，真有需求再深入研究也不迟。

### 案例 1：AI 画作变现到线下实物——帆布袋定制

**需求背景**：将 AI 生成的画作印制到帆布袋、T恤、外包装、宣传海报、鼠标垫等实物周边。

**操作流程**：
```
网页写描述词 → 生成图片 → 发给商家制作 → 等货
```

**实战参数**：
- **正向提示词**：`A beautiful painting of a building full of sakura, bridge, clouds, sunset, fairy tale, distant town, light effect, dream, Josan Gonzalez, artstation, 8k`
- **核心逻辑**：此类需求对随机性容忍度高，只需会基础 txt2img 操作即可
- **变现路径**：直接对接印刷厂/礼品定制商家，单品利润取决于供应链议价能力

**延展思路**：同款图可复用至 T 恤、手机壳、帆布鞋、抱枕等多品类，建立「图-品」映射表批量上架。

---

### 案例 2：头像、壁纸快速制作——二次元/三次元互转

**核心组合**：**图生图 + ControlNet**

#### 动漫转真人（二次元 → 三次元）
- **ControlNet 配置**：预处理器 `lineart_coarse`，模型 `canny`
- **大模型**：真人向模型（如 ChilloutMix、Realistic Vision）
- **关键技巧**：
  - **勾选面部修复**（动漫转真人建议开启，真人转动漫不要开，否则脸易崩）
  - **重绘幅度两种打法**：
    - 快速转换：设 0.6-0.9，出几张选一版
    - 精细控制：小步多次，重绘幅度每次 0.2，生成后把结果放回参考区继续迭代

#### 历史人物还原——韩愈复原案例
- **输入**：网上找的韩愈老照片
- **参数配置**：
  - **正向标签**：`(Best quality, masterpiece), ultra high res, (photorealistic), raw photo, 1 old man, solo, male focus, facial hair, Red phoenix eye, mustache, beard, hanfu, (raised eyebrows), hat, simple background, black hair, black eyes, upper body`
  - **负向标签**：`lineart, motion lines`
  - **底模**：`chilloutmix_NiPrunedFp32Fix`
  - **重绘幅度**：0.63
  - **ControlNet 预处理器**：`lineart_realistic` 模型 `canny`
- **效果**：大部分特征保留，不必完全一致，反而流量更好
- **变现路径**：📕/抖音头像定制单、历史人物还原内容号、教程售卖

---

### 案例 3：四维彩超风格宝宝预测图

**需求背景**：孕妈/准父母想看宝宝长相，四维彩超风格真实感强，客单价高、复购率高。

**操作要点**：
- **模式**：图生图，无插件
- **底模**：`braBeautifulRealistic_v40`
- **懒人正向标签**：
  ```
  (Best quality, masterpiece), ultra high res, (photorealistic), raw photo,
  a newborn baby who has just been born is sleeping peacefully. The photo is realistic 
  and captured through photography with a simple background. There are numerous 
  authentic details in the photo, including the pores on the baby's skin, realistic hair, 
  and the use of natural lighting or artificial lighting through a daylight-simulating bulb, 
  highlighting the baby's features. The photo has no black borders, providing a full view 
  of the baby and its surroundings.
  ```
- **重绘幅度**：0.6
- **Steps**: 31
- **采样器**：DPM++ 2M Karras

**商业化延展**：
- 对接孕妈社群/母婴群引流
- 单单 30-100 元，配合「生成+修图+打印寄送」全链路服务
- 可做成小程序/网页自助下单，实现半自动化交付

---

### 案例 4：爆款风格模仿——治愈系插画风

**核心逻辑**：看到好风格想复刻，核心是找到对应**底模 + LoRA 组合**。

**实战复刻参数**：
- **底模**：`revAnimated_v11`
- **LoRA 组合**：`墨心` + `吉卜力`
- **变现路径**：📕壁纸号、头像定制、插画周边、教程售卖

---

## 五、ControlNet 预处理器中文本地化技巧

**痛点**：ControlNet 频繁更新，预处理器名称全英文，新手难以对应功能。

**解决方案**（秋叶包/星空包通用）：
```
1. 复制汉化文件到：extensions\stable-diffusion-webui-localization-zh_CN\localizations 目录
2. 重启 WebUI
3. 预处理器下拉框即显示中文名称（如：线稿提取、直线线条、openpose 姿态等）
```

**选择逻辑参考**：[官方文档 annotator.md](https://github.com/lllyasviel/ControlNet-v1-1-nightly/blob/main/github_docs/annotator.md)

**常用类型中文对照**：
- 线稿提取 → `lineart` 系列
- 直线线条 → `MLSD`  
- 姿态检测 → `OpenPose` 系列
- 最新 `tile` 作者尚未完成汉化

---

## 六、CivitAI 模型与 LoRA 推荐库（实战高频）

> **选模原则**：大模型决定整体画风，LoRA 在大模型基础上针对人物或风格做精细化训练。熟练玩家会准备一套模型库，按场景切换。

### 3D 写实大模型
| 模型 | CivitAI 链接 | 适用场景 |
|------|-------------|----------|
| **ChilloutMix** | https://civitai.com/models/6424?modelVersionId=11745 | 亚洲真人面部、证件照、头像定制 |
| **Realistic Vision V2.0** | https://civitai.com/models/4201?modelVersionId=29460 | 欧美真人、时尚大片、商业摄影 |
| **majicMIX realistic** | https://civitai.com/models/43331?modelVersionId=48289 | 混合真实感、通用性强 |

### 2D 动漫/插画大模型
| 模型 | CivitAI 链接 | 适用场景 |
|------|-------------|----------|
| **Anything** | https://civitai.com/models/9409?modelVersionId=30163 | 通用二次元、角色扮演 |
| **Counterfeit** | https://civitai.com/models/4468?modelVersionId=57618 | 赛璐珞风格、动漫截帧感 |
| **ReV Animated** | https://civitai.com/models/7371?modelVersionId=46846 | 2.5D、半写实、治愈系 |

### 高频 LoRA 推荐
| LoRA | CivitAI 链接 | 适用场景 |
|------|-------------|----------|
| **盲盒风格** | https://civitai.com/models/25995/blindbox | 盲盒手办风、IP 周边设计 |
| **Studio Ghibli 吉卜力** | https://civitai.com/models/6526/studio-ghibli-style-lora | 吉卜力动画风格、治愈系插画 |
| **墨心 MoXin** | https://civitai.com/models/12597/moxinhanfu | 国风、汉服、古风人物 |
| **汉服** | https://civitai.com/models/15365/hanfu | 专门强化汉服细节 |

**模型切换操作**：
- 底模切换：左上角下拉菜单 → 点击下方刷新按钮（新模型无需重启即可加载）
- LoRA 使用：在提示词输入区下方展开 LoRA 面板 → 点击对应 LoRA 自动插入触发词 → 调整权重（建议 0.6-0.8）

---

## 七、抠图工具链对接实物变现完整流程

**核心原则**：关键是选熟悉且能解决问题的工具，不想学 PS 可用以下网页/轻量工具。

### 推荐工具对比

| 工具 | 形式 | 免费额度 | 适用场景 | 官网 |
|------|------|----------|----------|------|
| **佐糖** | 网页版 | 首次登录免费，有额度限制 | 批量抠图、电商白底图、证件照换底 | https://picwish.cn/ |
| **美图秀秀** | APP/网页 | 基础功能免费 | 人像精细抠图、换背景、美颜 | - |
| **可画** | 网页版 | 免费额度 | 设计师常用、支持 PSD 导出 | - |
| **即时设计** | 网页版 | 个人免费 | 专业设计工具、支持协作、抠图插件丰富 | - |
| **MasterGo** | 网页版 | 个人免费 | 类 Figma、设计交接友好、插件生态 | - |

### 佐糖网页版实操 SOP（以帆布袋/周边制作为例）

```
1. 打开 https://picwish.cn/ → 首次需登录
2. 上传 AI 生成的成品图
3. 自动跳转处理页，等待进度条 100%
4. 关键：立即下载可忽略，等进度条 100% 后会弹出保存框，自行选择路径
5. 下载透明背景 PNG → 发给印刷厂/导入设计软件排版
```

### 实物变现闭环设计

```
AI 生成图 → 抠图透明底 → 套版到产品模型图（PS/可画/即时设计） → 出效果图 → 
发📕/抖音/视频号引流 → 私域成交 → 对接供应链发货 → 售后复购
```

**引流技巧**：建议出「成品图」（图片与产品结合），让用户更直观。比如加到包装袋、杯子、T恤模型图上，可自由发挥。

**参考教程**：航海手册章节 7.2 刘楚宾教练内容，详细演示了从抠图到实物变现的完整操作。

---

## 八、ControlNet 核心商业场景深度拆解（进阶）

### 场景 A：电商服装——同一模特换装 / 同一服装换模特

```
流程标准化链路：
1. 素材准备
   - 底图：模特穿目标服装正面/侧面/细节图（≥3 张，分辨率≥1024）
   - 参考图：目标新模特正面大头照/半身照（光照、肤色、角度与底图尽量一致）
2. ControlNet 双分支并行
   - 分支 1：OpenPose（底图）→ 锁定姿态、手部、面部关键点
   - 分支 2：Depth/Canny（底图）→ 锁定服装轮廓、身体块面结构
3. Prompt 工程
   - 正向：`(masterpiece, best quality), 1girl, wearing [目标服装详细描述], [新模特面部特征], [光照环境描述]`
   - 负向：`(worst quality:2), (low quality:2), (normal quality:2), bad anatomy, bad hands, missing fingers, extra digit, fewer digits, cropped, text, watermark, signature, logo, username, blurry, bad feet`
4. 关键参数
   - Sampling: DPM++ 2M Karras / Euler a
   - Steps: 28-35
   - CFG: 6-7
   - Denoising: 0.4-0.6（保留服装纹理同时融合新面部）
   - ControlNet weight: OpenPose 1.0, Depth 0.8
   - Resize mode: Scale to Fit / Just Resize
5. 后处理质检清单
   - ☐ 服装纹理/Logo/拉链/扣子无变形
   - ☐ 新模特五官自然，无「第三只眼」「六指」「锁骨错位」
   - ☐ 光影融合自然，无明显贴图感
   - ☐ 手部/脚部完整（可用 Inpaint 单独修复）
   - ☐ 背景干净或按需替换（见场景 B）
6. 批量化：X/Y/Z Plot 同时跑「多模特×多角度×多光照」矩阵，人工抽检通过率 >85% 即可交付
```

> **实战避坑**：
> - **手部崩坏率最高** → 必加 `bad hands` 进负向，或用 `ControlNet OpenPose (hand only)` 单独控制手部，必要时 Inpaint 修复。
> - **服装细节丢失** → Denoising 不要超过 0.6，或用 `Reference Only` (IP-Adapter) 补充服装纹理参考。
> - **肤色/光照不融合** → 加入 `color correction`/`lighting match` 关键词，或后期 PS 曲线统一。
> - **版权红线**：**严禁使用真实明星/网红/未授权模特面部作为目标模特**，仅限自有版权模特库或合成虚拟面部。参见 [[ai-virtual-model-garment-restoration-limits]]、[[ai-virtual-model-ecommerce-photo-archive]]。

### 场景 B：产品/家居——换背景、换场景、换光影

```
流程标准化链路：
1. 素材准备
   - 主体图：产品抠图（透明背景）或实拍图（纯色/简洁背景）
   - 目标场景参考图：真实场景照片/3D 渲染图/MJ 生成的场景概念图
2. ControlNet 双分支
   - 分支 1：Canny（主体图）→ 锁定产品外轮廓、结构线
   - 分支 2：Depth（目标场景图）→ 锁定空间透视、地平线、大件家具块面
3. Prompt 工程
   - 正向：`product photography, [产品品类], [材质描述], placed in [目标场景详细描述], [光照类型: studio lighting / natural light / rim light], 8k, raw photo, commercial photography`
   - 负向：`blurry, low quality, distorted shape, watermark, text, logo, bad composition, cluttered background`
4. 关键参数
   - Denoising: 0.5-0.7（场景融合度与主体保真度平衡）
   - ControlNet weight: Canny 0.9-1.0, Depth 0.7-0.9
   - Control Mode: "My prompt is more important" / Balanced
5. 进阶技巧：IP-Adapter (Reference Only) + 目标场景图 → 注入场景风格/色调/氛围，而非结构
6. 批量化：同一产品跑 20-50 个场景变体，按「电商白底、生活场景、节日氛围、极简风、奢华风」分类交付
```

> **实战避坑**：
> - **产品变形/透视错** → Canny weight 提至 1.0，或改用 `Lineart` 保线更硬；必要时先做 3D 建模渲染出标准透视再进 SD。
> - **影子/接触面不真实** → Prompt 加 `contact shadow, ambient occlusion, realistic shading`，或后期 PS 做落地影。
> - **场景杂物干扰主体** → 用 Inpaint 局部重绘清理，或训练专用 LoRA 学习「干净商业摄影构图」。
> - **素材版权**：目标场景参考图必须可商用（自拍、购买版权、CC0、MJ 付费用户生成）。参见 [[ai-ecommerce-mj-model-production]]。

---

## 九、6 大商业落地玩法实操（吴东子实测复现）

### 玩法 1：动漫风转写实真人（Anime → Photorealistic）

**核心逻辑**：用 **Lineart_anime** 提取线稿结构 + **Depth** 保持空间 + **真实大模型** 重绘写实纹理。

```
工作流：
1. 基座模型：ChilloutMix / Realistic Vision V5.1 / Juggernaut XL（SDXL）
2. ControlNet 双分支：
   - Unit 0: Preprocessor: lineart_anime → Model: control_v11p_sd15_lineart (w=0.9)
   - Unit 1: Preprocessor: depth_midas → Model: control_v11f1p_sd15_depth (w=0.7)
3. Prompt：
   正向: (masterpiece, best quality, ultra-detailed, 8k, raw photo), photorealistic, [角色描述: 1girl, 面部特征, 发型, 服装], natural skin texture, subsurface scattering, cinematic lighting, depth of field
   负向: (worst quality:2, low quality:2, normal quality:2), illustration, anime, cartoon, drawing, 2d, flat color, cel shading, bad anatomy
4. 关键参数：
   - Denoising: 0.65-0.75（需较大重绘幅度转写实）
   - CFG: 7-8
   - Steps: 30-35
   - Hires. Fix: 4x-UltraSharp, Denoising 0.3, 2x 放大
5. 后处理：面部微调（Inpaint 仅重绘面部）、肤色统一、去除残留线条感
```

**商业应用**：动漫 IP 周边写实化、二次元角色真人化营销素材、虚拟偶像实体化预览。
**避坑**：动漫夸张比例（大眼、细腰）直接转写实会崩坏 → Prompt 加 `realistic proportions, human anatomy`，或先用 `img2img` 低 Denoising 调整比例再上 ControlNet。

---

### 玩法 2：真人照片转动漫风（Photo → Anime Style）

**核心逻辑**：用 **OpenPose** 锁定姿态 + **Canny/Lineart** 锁定轮廓 + **动漫大模型** 重绘风格。

```
工作流：
1. 基座模型：Anything V5 / Counterfeit V3 / Animagine XL / NijiJourney 风格 LoRA 合并模型
2. ControlNet 双分支：
   - Unit 0: Preprocessor: openpose_full → Model: control_v11p_sd15_openpose (w=1.0)
   - Unit 1: Preprocessor: lineart_anime → Model: control_v11p_sd15_lineart (w=0.8)
3. Prompt：
   正向: (masterpiece, best quality), anime style, [风格关键词: makoto shinkai style / studio ghibli / key visual], 1girl/1boy, [面部特征], [服装], vibrant colors, cel shading, detailed background
   负向: (worst quality:2, low quality:2), photorealistic, realistic, photo, 3d, 3d render, octane render, ugly, deformed
4. 关键参数：
   - Denoising: 0.55-0.65
   - CFG: 6-7
   - Steps: 28-32
   - Clip Skip: 2（动漫模型常需）
5. 批量化：同一组真人素材跑 5-10 种动漫风格 LoRA（各权重 0.6-0.8），客户选风格定版
```

**商业应用**：个人动漫头像定制、情侣/全家福动漫化、宠物动漫化、真人角色动漫化 IP 开发。关联 [[ai-avatar-customization-monetization-playbook]]。
**避坑**：真人面部特征过度写实会穿帮 → Denoising 不要太低；手部仍易崩 → 配合 `badhandv4` Embedding + OpenPose hand only 分支。

---

### 玩法 3：精准控制人物姿态与表情（Pose & Expression Control）

**核心逻辑**：**OpenPose_Full / DW_OpenPose** 全关键点控制 + **Inpaint** 面部/手部微调。

```
工作流：
1. 素材准备：
   - 姿态参考图：标准姿势图/动作捕捉数据渲染/自拍指定动作
   - 表情参考图：目标表情特写（可选，配合 FaceID/IP-Adapter）
2. ControlNet 三分支（显存允许）：
   - Unit 0: OpenPose_Full (w=1.0) — 身体+手部+面部关键点
   - Unit 1: Depth (w=0.6) — 空间透视辅助
   - Unit 2: IP-Adapter FaceID (w=0.7) — 指定身份面部（可选）
3. Prompt 精细化：
   - 姿态词：`standing, arms crossed, looking at viewer, confident smile`
   - 表情词：`detailed eyes, [表情: smiling/frowning/surprised/winking], perfect teeth`
   - 手部词：`detailed hands, fingers interlocked, natural hand pose`
4. 关键参数：
   - Control Mode: "Balanced" / "My prompt is more important"
   - Denoising: 0.4-0.5（姿态锁定强，重绘幅度小）
   - Steps: 30-35
5. 微调流程：
   - 首轮出图 → 标记手部/面部问题区域 → Inpaint 蒙版仅覆盖问题区 → Denoising 0.3-0.4 单独重绘 → 合成
```

**商业应用**：标准化证件照/形象照生成、模特动作规范化、虚拟试衣固定姿态、动作教学示范图生成、游戏/NPC 角色标准动作库。
**避坑**：复杂体态（扭曲、倒立、遮挡）OpenPose 检测失准 → 需人工修正关键点 JSON 或换用 DW_OpenPose + 多角度参考图融合。

---

### 玩法 4：手稿线稿 AI 自动上色（Lineart → Colored Illustration）

**核心逻辑**：**Lineart / Lineart_anime** 精准提取线条 + **语义分割** 区域控制 + **风格 Prompt** 定调色。

```
工作流：
1. 线稿预处理（关键）：
   - 纯黑线稿、白底、线条闭合、无阴影/网点/色块
   - 分辨率：1024×1024 或 2048×2048（高清上色）
   - 多角色/复杂场景建议分层：主体线稿+背景线稿分离
2. ControlNet 配置：
   - Unit 0: Preprocessor: lineart_anime → Model: control_v11p_sd15_lineart (w=1.0, Control Mode: ControlNet is more important)
   - Unit 1 (可选): Preprocessor: seg_ofade20k → Model: control_v11p_sd15_seg (w=0.8) — 区域语义控制
3. Prompt 模块化：
   基础: (masterpiece, best quality), anime coloring, cel shading, vibrant colors
   角色: 1girl, [发色], [瞳色], [服装颜色与材质]
   光影: [光源方向: rim light / soft light / backlight], subsurface scattering
   背景: [场景描述], depth of field
   负向: (worst quality:2, low quality:2), sketch, lineart, monochrome, grayscale, bad anatomy, color bleeding, messy lines
4. 关键参数：
   - Denoising: 0.7-0.85（线稿上色需较大重绘自由度）
   - CFG: 7-9
   - Steps: 30-40
   - Sampler: DPM++ 2M Karras / Euler a
5. 批量化与质检：
   - 同一线稿跑「日系赛璐珞/美漫平涂/水彩风/厚涂风」4 套风格参数
   - 质检：线条无色块溢出、分色准确、光影逻辑自洽、无多余肢体
```

**商业应用**：漫画分镜批量上色、插画线稿商业化着色、儿童涂色书生成、IP 角色多配色方案、设计草图快速效果图。关联 [[ai-children-picturebook-prompt-feishu-archive]]。
**避坑**：线稿未闭合会导致色块溢出 → 必须 PS/AI 修补闭合；复杂阴影线稿会被误判为结构 → 预处理去阴影仅保线条。

---

### 玩法 5：保持主角一致性（Character Consistency Across Scenes）

**核心逻辑**：**IP-Adapter FaceID / Reference Only** 身份锚点 + **OpenPose** 姿态控制 + **LoRA** 角色细节固化。

```
工作流：
1. 角色资产包准备（一次性投入）：
   - 训练角色 LoRA：20-30 张多角度、多表情、多光照高清图 → Rank 32/64 → 触发词 `ohwx_char_name`
   - 准备 FaceID 参考图：5-10 张正面/侧面高清面部图（纯净背景、光照标准）
   - 建立角色 Prompt 卡：固定面部特征、发型、服装基础款、身材比例关键词
2. 单场景生成流程：
   - 基座：角色 LoRA 合并基座 或 基座+LoRA 推理
   - ControlNet 双分支：
     * Unit 0: OpenPose (w=1.0) — 指定场景动作姿态
     * Unit 1: IP-Adapter FaceID (w=0.8) / Reference Only (w=0.7) — 注入面部身份
   - Prompt: `ohwx_char_name, [场景动作描述], [环境描述], [服装变体描述], masterpiece, best quality`
   - Denoising: 0.45-0.55（身份保持强，允许动作/环境变化）
3. 多场景一致性批量：
   - X/Y/Z Plot 矩阵：行=姿态(10种)，列=场景(5种)，页=服装(3种) → 单次 150 张
   - 自动质检脚本：CLIP 面部特征相似度 > 0.85、OpenPose 关键点匹配度 > 0.9
   - 人工抽检 20% → 通过率 > 90% 交付
4. 视频/动画一致性（进阶）：
   - 关键帧用上述流程生成 → 中间帧用 `Deforum` / `AnimateDiff` + ControlNet (OpenPose 视频序列) 插帧
   - 或用 `Consistent Character Video` 工作流（参考 [[shunxi-quanyuzhou-sd-video-feishu-archive]]）
```

**商业应用**：IP 角色多场景营销素材库、虚拟主播形象包、游戏角色立绘/宣传图系列、品牌虚拟代言人全套物料、连载漫画/绘本主角一致性。
**避坑**：LoRA 单独用无法保证动作一致；IP-Adapter 单独用无法保证细节一致（痣、配饰、发丝）；**必须三者组合**；长序列生成需建立「角色圣经」文档固化所有设定细节。

---

### 玩法 6：AI 创意字商业化落地（第六大玩法——新增）

> **核心来源**：吴东子《肝了整整七天！AI 创意字完整拆解课，光影字、隐形字、镶嵌字、海报字四种手法通透讲清！》2023-07-18  
> **完整归档**：[https://ry5hwpuf7b.feishu.cn/docx/VfbzdxsF6orYgSxE7tXcRWyMnBf](https://ry5hwpuf7b.feishu.cn/docx/VfbzdxsF6orYgSxE7tXcRWyMnBf)  
> **模型打包下载**：文末网盘地址含全部所需模型文件

**核心方法论四步法**：
```
底图准备 → 主模型选择 → 关键词编写 → ControlNet 参数调优
```

四大形态覆盖**品牌视觉、广告海报、包装设计、IP 周边、社交媒体内容**等高客单商业场景，单条定制订单 200-2000 元，批量模板化产出可做素材站/订阅制变现。

---

#### 光影文字——用光影勾勒文字轮廓，自带立体质感与氛围感

**适用场景**：品牌 Logo 升级、高端海报主视觉、新媒体封面图、灯光装置设计稿

**核心 ControlNet 配置**：
| 单元 | 预处理器 | 模型 | 权重 | 关键作用 |
|------|----------|------|------|----------|
| Unit 0 | **Depth / Depth_Anything** | `control_v11f1p_sd15_depth` | **1.0-1.2** | 文字立体深度、光影落点空间逻辑 |
| Unit 1 | **Canny** | `control_v11p_sd15_canny` | **0.6-0.8** | 文字边缘轮廓硬度控制 |
| Unit 2 | **Normal_Map**（可选） | `control_v11p_sd15_normalbae` | **0.4-0.6** | 表面材质细节、浮雕质感增强 |

**底图制作标准**：
- 纯黑文字透明底 PNG，分辨率 1024×1024 或 2048×2048
- 字体推荐：无衬线粗体（思源黑体 Heavy、站酷快乐体、得意黑）
- 笔画粗细均匀，避免极细笔画（<4px 易断），留白边距 ≥ 10% 画幅

**核心提示词模板**：
```
正向：
(masterpiece, best quality, ultra-detailed, 8k), 
[材质关键词: volumetric lighting / neon glow / bioluminescence / caustics / god rays / rim light], 
[环境关键词: dark studio / cyberpunk city / underwater / forest / cosmic space], 
[文字形态: 3d typography / floating letters / carved stone / glass sculpture / metal forging], 
cinematic composition, octane render, unreal engine 5, ray tracing, subsurface scattering

负向：
(worst quality:2, low quality:2, normal quality:2), flat, 2d, paper, cardboard, 
blurry, low contrast, overexposed, underexposed, noise, grain, 
watermark, text, logo, signature, username, bad anatomy, distorted letters
```

**关键参数**：
- **Denoising**: 0.55-0.7（需重绘幅度产生光影，但保留文字骨架）
- **CFG**: 7-9
- **Steps**: 30-40
- **Sampler**: DPM++ 2M Karras / Euler a
- **Control Mode**: "Balanced" 或 "ControlNet is more important"
- **Hires. Fix**: 2x 放大 + 4x-UltraSharp，Denoising 0.25

**进阶技巧**：
1. **多光源叠加**：Prompt 写 `multiple light sources, key light + fill light + rim light`
2. **材质实验**：跑矩阵测试 `glass / liquid metal / marble / jade / ice / fire / hologram`
3. **动态光影**：配合 AnimateDiff 生成呼吸光效/流动光纹短视频

**变现路径**：
- 单条定制：品牌方主视觉 500-2000 元/组（含 3-5 角度变体）
- 模板订阅：光影字风格包（10+ 材质×5 环境）月费 99-299 元
- 教程售卖：保姆级参数包 + 底图库 + 避坑指南 199-399 元

---

#### 镶嵌文字——将文字融入物体纹理/结构中，如木纹、石纹、金属、织物、植物脉络

**适用场景**：包装设计（茶叶/酒/化妆品）、材质样板图、工业设计概念图、IP 联名周边

**核心 ControlNet 配置**：
| 单元 | 预处理器 | 模型 | 权重 | 关键作用 |
|------|----------|------|------|----------|
| Unit 0 | **MLSD** | `control_v11p_sd15_mlsd` | **1.0** | 几何结构线条、文字骨架几何化 |
| Unit 1 | **Canny** | `control_v11p_sd15_canny` | **0.8** | 纹理边缘融合、材质过渡自然度 |
| Unit 2 | **Depth** | `control_v11f1p_sd15_depth` | **0.6** | 凹凸起伏、层次厚度感 |
| Unit 3 | **IP-Adapter / Reference_Only**（关键） | `ip-adapter-plus_sd15` | **0.7-0.9** | 注入目标材质风格（木纹/大理石/碳纤维/织物） |

**底图制作标准**：
- 文字矢量化导出 SVG → AI 中「拆分为网格/图案」或「混合工具」生成几何化线条骨架
- 或直接用纯黑粗体文字，依赖 MLSD 提取几何结构
- 推荐加入**基础几何图元**（圆角矩形、六边形、三角形网格）作为文字背板，增强结构感

**核心提示词模板**：
```
正向：
(masterpiece, best quality, 8k, ultra-realistic), 
[材质关键词: wood grain / marble texture / brushed metal / carbon fiber / knitted fabric / leaf venation / cracked earth / circuit board], 
[融合方式: inlaid / embedded / carved / etched / embossed / woven into], 
[文字形态: geometric typography / structural letters / modular letters], 
macro photography, product photography, 85mm lens, f/2.8, focus stacking, 
subsurface scattering, displacement mapping, micro detail

负向：
(worst quality:2, low quality:2), flat, sticker, label, printed, 
paper texture, low resolution, blurry, noise, 
watermark, text, logo, signature, username, 
floating, detached, separate, layer, overlay, photoshop
```

**关键参数**：
- **Denoising**: 0.5-0.65（材质融合需自由度，结构锁定需控制）
- **CFG**: 6-8
- **Steps**: 30-35
- **Control Mode**: Unit 0/1 "ControlNet is more important"，Unit 3 "Balanced"
- **Hires. Fix**: 2x + 4x-UltraSharp，Denoising 0.2

**进阶技巧**：
1. **材质库建立**：收集 50+ 高清材质参考图（Poliigon / Quixel / 实拍），建立 IP-Adapter 材质索引库
2. **多材质融合**：同一幅图不同文字用不同材质 → 分区域 Inpaint + 不同 Reference 图
3. **可制造性验证**：输出图送 3D 建模/渲染验证 CNC/注塑/刺绣工艺可行性

**变现路径**：
- 包装设计单：单款 1000-5000 元（含 3 材质方案+展开图+工艺备注）
- 材质字库订阅：20 材质×全字库 年费 2999 元/企业
- 设计师工具包：预训练 ControlNet 模型+参数表+材质参考包 599 元

---

#### 隐形文字——文字隐藏在场景细节/纹理/光影中，近看是纹理远看是文字，或需特定角度/光线才可见

**适用场景**：高端防伪设计、AR 交互海报、密室逃脱线索、品牌隐藏彩蛋、社交媒体互动内容

**核心 ControlNet 配置**：
| 单元 | 预处理器 | 模型 | 权重 | 关键作用 |
|------|----------|------|------|----------|
| Unit 0 | **Canny** | `control_v11p_sd15_canny` | **0.9-1.1** | 文字边缘融入背景纹理，边缘模糊度精控 |
| Unit 1 | **Depth** | `control_v11f1p_sd15_depth` | **0.7-0.9** | 场景空间深度、文字在景深中的位置关系 |
| Unit 2 | **Seg** | `control_v11p_sd15_seg` | **0.6-0.8** | 语义区域控制：文字仅出现在特定材质区域（如仅树叶/仅水面/仅墙面） |
| Unit 3 | **Tile**（关键） | `control_v11f1e_sd15_tile` | **0.4-0.6** | 微观纹理细节注入，使文字与背景纹理频域一致 |

**底图制作标准**：
- **双层底图法**：
  - Layer A：场景全景图（作为 img2img 基础图 + Depth/Seg 参考）
  - Layer B：纯黑文字透明底（作为 Canny/Tile 参考），**文字透明度 15%-30% 叠加到 Layer A 上**生成融合底图
- 文字字体：笔画简单、识别度高的无衬线体，**避免装饰性字体**
- 文字大小：占画幅 15%-25%，过大易被识破，过小失去隐藏意义

**核心提示词模板**：
```
正向：
(masterpiece, best quality, 8k, photorealistic), 
[场景描述: ancient forest / rainy street / textured wall / water surface / sand dunes / starry sky], 
[隐藏方式: camouflaged in texture / visible only at angle / revealed by polarizer / visible in reflection / appears in shadow], 
[文字状态: subtle / faint / ghosted / embedded in micro texture], 
natural lighting, microscopic detail, high frequency texture, 
frequency domain matching, perceptual invisibility

负向：
(worst quality:2, low quality:2), obvious, clear, readable, bold, 
high contrast, outline, stroke, border, highlight, 
watermark, text, logo, signature, username, 
floating, separate layer, digital artifact, glitch
```

**关键参数**：
- **Denoising**: 0.65-0.8（需较大重绘幅度让文字「消融」进纹理）
- **CFG**: 5-7（较低 CFG 减少模型强行生成清晰文字的倾向）
- **Steps**: 35-45
- **Control Mode**: "My prompt is more important"（提示词主导隐藏语义）
- **Hires. Fix**: 必开，2x 放大保微观纹理细节

**验证标准（交付前必测）**：
1. **常规观察**（50cm 距离）：文字不可见，场景自然
2. **近距离/放大观察**：隐约可见文字轮廓，像纹理一部分
3. **特定条件**：偏振镜/手机屏幕偏光/特定角度侧光/长曝光照片 → 文字清晰显现
4. **扫码/OCR 测试**：隐形二维码需在特定条件下 100% 识别通过

**变现路径**：
- AR 互动海报：单项目 3000-10000 元（含隐形字生成+AR 触发逻辑+H5 落地页）
- 防伪设计咨询：按 SKU 收费 500-2000 元/款
- 互动内容运营：品牌方购买「隐形字+社群裂变玩法」整包 2-5 万/季度

---

#### 海报文字——文字作为海报主视觉核心，与画面元素深度融合，构图张力强、信息传达清晰

**适用场景**：商业海报主视觉、展览 KV、专辑封面、书籍封面、活动主视觉、新媒体长图首图

**核心 ControlNet 配置**：
| 单元 | 预处理器 | 模型 | 权重 | 关键作用 |
|------|----------|------|------|----------|
| Unit 0 | **Lineart / Lineart_anime** | `control_v11p_sd15_lineart` | **1.0** | 文字线条结构、排版骨架绝对锁定 |
| Unit 1 | **Depth** | `control_v11f1p_sd15_depth` | **0.7-0.9** | 画面空间层次、文字与主体前后遮挡关系 |
| Unit 2 | **Canny** | `control_v11p_sd15_canny` | **0.6-0.8** | 图形元素边缘、文字与图形融合边界 |
| Unit 3 | **IP-Adapter / Reference_Only** | `ip-adapter-plus_sd15` | **0.5-0.7** | 整体风格统一（赛博朋克/国风/极简/未来感/复古） |

**底图制作标准**：
- **排版先行**：在 PS/AI/Figma 中完成文字排版、字号层级、字间距、行间距、对齐方式
- **导出三层**：
  1. 纯文字层（黑字透明底）→ Lineart 参考
  2. 排版草图（含占位图形/色块/引导线）→ Canny/Depth 参考
  3. 风格情绪板（3-5 张参考图）→ IP-Adapter 参考
- **安全区**：文字距边缘 ≥ 8% 画幅，避免关键笔画被裁切

**核心提示词模板**：
```
正向：
(masterpiece, best quality, 8k, typography poster), 
[风格关键词: swiss style / bauhaus / cyberpunk / guochao / minimal / brutalist / vaporwave / editorial design], 
[构图关键词: dynamic layout / grid system / asymmetrical balance / visual hierarchy / focal point], 
[文字处理: expressive typography / kinetic type / dimensional type / experimental layout], 
[主体融合: text interacting with subject / text as texture / text forming shape], 
professional graphic design, art direction, behance, pinterest, award winning

负向：
(worst quality:2, low quality:2), amateur, messy, cluttered, 
bad composition, unbalanced, poor hierarchy, 
illegible, unreadable, font soup, 
watermark, logo, signature, username, 
generic, template, stock photo, clipart
```

**关键参数**：
- **Denoising**: 0.5-0.65（风格重绘与排版保持平衡）
- **CFG**: 7-9
- **Steps**: 30-40
- **Control Mode**: Unit 0 "ControlNet is more important"，其余 "Balanced"
- **宽高比**：按海报规格设定（如 3:4、2:3、1:1.5、9:16），**非 1:1 必须在生成时指定**

**批量化产出 SOP**：
```
1. 建立「海报字模板库」：20+ 经典排版模板（网格/自由/径向/模块化）+ 10+ 风格 LoRA
2. 客户给文案+风格偏好 → 选模板+选风格 LoRA → 套用参数模板 → 单次生成 5-10 版本
3. 设计师 15 分钟微调（PS 修字形/调层级/补细节） → 交付定稿
4. 单海报交付周期：30 分钟以内，定价 300-800 元/张
```

**变现路径**：
- 单张海报定制：300-2000 元（含 3 版本+源文件+字体授权说明）
- 月度包海报服务：8-20 张/月，月费 5000-15000 元
- 模板包售卖：50+ 排版模板+参数表+风格 LoRA 推荐 399-999 元
- 企业内训：设计团队「AI 海报字 3 天速成」培训 2-5 万/场

---

#### 四大形态通用参数对照表（速查版）

| 参数 | 光影字 | 镶嵌字 | 隐形字 | 海报字 |
|------|--------|--------|--------|--------|
| **核心 ControlNet** | Depth(1.2)+Canny(0.7) | MLSD(1.0)+Canny(0.8)+IP-Adapter(0.8) | Canny(1.0)+Depth(0.8)+Seg(0.7)+Tile(0.5) | Lineart(1.0)+Depth(0.8)+Canny(0.7) |
| **Denoising** | 0.55-0.7 | 0.5-0.65 | **0.65-0.8** | 0.5-0.65 |
| **CFG** | 7-9 | 6-8 | **5-7** | 7-9 |
| **Steps** | 30-40 | 30-35 | 35-45 | 30-40 |
| **Control Mode** | Balanced | 结构锁定/风格平衡 | 提示词主导 | 线条锁定/其余平衡 |
| **Hires Fix** | 必开 2x | 必开 2x | **必开 2x+细节保持** | 按规格开启 |
| **关键避坑** | 光影过曝/文字断裂 | 材质贴图感/结构崩塌 | 文字过显/过隐/识别率 | 排版崩坏/字形变形/层级混乱 |

---

#### AI 创意字商业项目标准化交付包结构

```
AI创意字项目交付包/
├── 00_需求确认书.md           # 形态选择、文字内容、风格偏好、应用场景、验收标准
├── 01_底图规范/
│   ├── 文字矢量源文件.ai/.svg # 可编辑源文件
│   ├── 底图导出规范.md        # 分辨率/透明度/边距/字体授权证明
│   └── 合规承诺函.md          # 字体/素材版权合规确认
├── 02_生成参数模板/
│   ├── controlnet_参数表.json # 4单元完整配置
│   ├── prompt_模块库.md       # 材质/环境/风格/构图模块化Prompt
│   ├── x_y_z_矩阵.csv         # 批量测试矩阵（材质×环境×光影×风格）
│   └── 负向词库.md            # 通用+形态专用负向词
├── 03_工作流文档/
│   ├── WebUI_操作SOP.pdf      # 步骤截图+关键节点+常见报错对策
│   ├── ComfyUI_工作流.json    # 可直接加载的流水线（进阶交付）
│   └── 质检清单.xlsx          # 逐项：文字识别度/材质融合度/光影合理性/构图平衡/合规性
├── 04_成品交付/
│   ├── 定稿图/                # PNG/JPG/WEBP，按规格命名
│   ├── 多规格导出/            # 印刷版(300dpi CMYK)/屏幕版(72dpi sRGB)/社媒版(各平台规格)
│   ├── 过程文件/              # ControlNet预处理图/中间迭代图（可选）
│   └── 对比参考图/            # 底图vs生成图/多版本对比
├── 05_字体授权与使用指南.md    # 所用字体商用授权证明/替代免费字体建议/使用边界
├── 06_复盘与迭代建议.md       # 成功模式/失败模式/参数优化方向/下期建议
├── 07_发票与验收单.pdf
```

---

## 十、LoRA 训练与商用限制：必须守住的红线

### LoRA 训练标准化流程（SD1.5/SDXL 通用）

```
1. 数据集准备
   - 数量：单角色/风格/服装 20-50 张（质量>数量）
   - 分辨率：512×512 (SD1.5) / 1024×1024 (SDXL)
   - 标注：使用 `wd14 tagger` 自动打标 → 人工清洗（删无关标签、补核心特征标签、统一触发词）
   - 目录结构：
     /dataset
       /concept1
         img_001.jpg
         img_001.txt (含触发词: `ohwx character_name`)
         ...
   - 触发词设计：`ohwx_<concept_name>`（唯一、不与常用词冲突）

2. 训练参数模板（Kohya_ss / sd-scripts）
   - Base Model: SD1.5 (v1-5-pruned.ckpt) / SDXL (sd_xl_base_1.0.safetensors)
   - Network Rank (Dim): 32 (通用) / 64 (细节要求高) / 128 (极致还原，易过拟合)
   - Network Alpha: 等于 Rank 或 Rank/2
   - Learning Rate: 1e-4 (SD1.5) / 5e-5 (SDXL) — 可用 `lr_scheduler=cosine_with_restarts`
   - Batch Size: 1-2 (显存受限) / 4-8 (24GB+)
   - Epochs: 10-20（观察 Loss 收敛，TensorBoard 监控）
   - Save Every N Epochs: 1
   - Precision: fp16 / bf16
   - Optimizer: AdamW8bit (省显存)
   - Gradient Checkpointing: On
   - Shuffle Caption: On
   - Keep Tokens: 1 (保留触发词位置)

3. 验证与筛选
   - 每 Epoch 用固定 Seed + 固定 Prompt 验证（含触发词 + 不含触发词对比）
   - 选取 Loss 最低、视觉效果最稳、无过拟合（人脸僵硬、纹理油腻、背景污染）的权重
   - 合并多个 Epoch 权重（`merge_lora`）常比单一 Epoch 更稳

4. 发布包标准
   - .safetensors 权重文件
   - 预览图网格（含触发词/不含/不同 CFG/不同模型基座）
   - README：触发词、推荐权重 (0.6-0.9)、适用基座模型、训练数据来源声明、**商用授权声明**
```

> **工具链推荐**：Kohya_ss GUI（最完整）、sd-scripts CLI（自动化流水线）、SimpleTuner（SDXL 原生支持更好）。参见 [[stable-diffusion-lora-finetuning-playbook]]。

### LoRA 商用限制：法律与伦理边界

| 限制类别 | 具体表现 | 规避策略 |
|----------|----------|----------|
| **基座模型协议** | SD1.5/SDXL 基座为 OpenRAIL-M/CreativeML OpenRAIL++，允许商用，**但衍生模型需同协议开源** | 商用产出**仅作为生成工具内部使用**，不分发 .safetensors 文件；若需交付模型文件，需确认基座协议允许闭源分发 |
| **训练数据版权** | 训练图含受版权保护的角色/艺术家风格/品牌 Logo/真人肖像 | **仅用自有版权/CC0/授权素材训练**；严禁爬虫抓取 Pixiv/ArtStation/Instagram 等平台图片训练 |
| **真人肖像权** | 训练特定真人面部 LoRA 用于商业生成 | **必须获书面授权**；商业项目建议仅训练「虚拟模特/合成面部/通用风格」LoRA |
| **艺术家风格模仿** | 训练「XXX 风格」LoRA 批量生成商业插画 | 高风险：可能构成「风格模仿」侵权（国内外判例不一）；建议训练「通用风格类别」（如 `watercolor style`, `cel shaded`）而非特定画师 |
| **品牌/商标元素** | 训练含 Logo/特定产品外观的 LoRA | 严禁；产品外观建议用 ControlNet + IP-Adapter 单图引导，不固化进权重 |

> **红线总结**：**商业项目交付物 = 生成的图片/视频/工作流文档/参数模板，不含 LoRA 权重文件**。若客户要求交付模型，需单独签署《模型授权补充协议》，明确基座协议义务、训练数据来源合规性、使用范围限制、违约责任。参见 [[custom-software-fde-delivery]] 中的交付边界设计。

---

## 十一、从零到项目落地：完整思路沉淀

### 项目接入判断清单（Go/No-Go）

| 判断维度 | 关键问题 | 通过标准 |
|------------|----------|----------|
| **需求确定性** | 客户能否提供标准化输入（素材规格、参考图、验收标准）？ | 有详细《需求规格书》或愿意配合 1-2 轮需求澄清 |
| **可控性匹配** | 核心需求是否为「姿态/结构/构图/身份一致性/文字融合」等 ControlNet 强项？ | ≥80% 核心需求可由 ControlNet/Inpaint/IP-Adapter 解决 |
| **合规可行** | 素材来源、生成内容、交付形态是否全链路合规？ | 素材可溯源、无真人肖像风险、交付不含模型权重、字体授权齐全 |
| **算力成本** | 预估单张生成成本（显存/时间/电费/人工质检）是否低于客户预算？ | 单张成本 < 报价 30%，留足利润与返工缓冲 |
| **交付形态** | 客户要图、要工作流、要模型、要 API、要部署？ | 明确边界：**仅交付成品图+参数模板+SOP文档**，模型/部署/单独报价 |
| **迭代预期** | 客户预期修改轮次、响应时效？ | 合同约定「含 2 轮修改，超出按 ¥XXX/轮」，交付后 7 天免费微调 |

> **拒单信号**：客户说「帮我训个某明星 LoRA」「把这张网图里的人换成我老板」「要源文件随便改」「预算 500 元做 1000 张精修图」「用某大师风格做海报字不给授权」。

### 标准化交付包结构

```
项目交付包/
├── 00_项目确认书.md           # 范围、验收标准、时间节点、付款节点、双方签名
├── 01_素材规范/
│   ├── 输入素材标准.md        # 分辨率、命名、角度、光照、背景要求
│   └── 合规承诺函.md          # 客户确认素材版权/肖像权/字体授权合规
├── 02_生成参数模板/
│   ├── txt2img_参数表.json    # 采样器、Steps、CFG、Denoising、Hires Fix 等
│   ├── controlnet_参数表.json # 各预处理器权重、模式、Resize Mode
│   ├── prompt_模板库.md       # 正/负向模块化 Prompt（风格、光照、材质、相机参数）
│   └── x_y_z_plot_矩阵.csv    # 批量生成参数矩阵
├── 03_工作流文档/
│   ├── WebUI_操作SOP.pdf      # 步骤截图+关键节点说明
│   ├── 批量脚本/              # Python/Shell 自动化脚本（可选增项）
│   └── 质检清单.xlsx          # 逐项打勾：纹理/手部/光影/构图/合规/文字识别度
├── 04_成品交付/
│   ├── 精修图/                # 最终交付图（命名规范：SKU_角度_版本.png）
│   ├── 中间产物/              # ControlNet 预处理图、Inpaint 蒙版图（可选）
│   └── 对比参考图/            # 原图 vs 生成图并排对比
├── 05_复盘与迭代建议.md       # 成功率、失败模式、参数优化方向、下期建议
└── 06_发票与验收单.pdf
```

### 典型商业项目拆解案例

#### 案例 1：服装品牌「秋冬新款 Lookbook」—— 50 款 × 3 模特 × 4 角度 = 600 张

| 环节 | 耗时 | 关键动作 | 产出 |
|------|------|----------|------|
| 需求澄清 | 0.5 天 | 确认模特库（3 位签约模特授权）、服装拍摄标准（纯色背景、固定光位）、验收标准（服装细节准确率>95%、模特相似度>90%） | 需求规格书、素材规范 |
| 素材准备 | 1 天 | 客户上传 150 张服装图（50 款×3 角度），核对命名、分辨率、无遮挡 | 合格素材库 |
| 模特 LoRA 训练 | 1.5 天 | 3 位模特各训练 Face/Full-body LoRA（各 30 张训练图），验证相似度 | 3 个 LoRA（仅内部使用） |
| 参数调优 | 1 天 | 用 5 款服装跑矩阵测试：OpenPose+Depth 双分支、Denoising 0.4-0.6、CFG 6-7，人工抽检 200 张选最优参数组 | 定版参数模板 |
| 批量生成 | 2 天 | 单张 8s（3090×2 并行），日产 2000+，人工抽检 10%→全检通过率 88% | 600 张初版 |
| 质检返工 | 1.5 天 | 按清单逐张核对，失败件 Inpaint 修复手部/Logo/纹理，复测通过 | 600 张精修图 |
| 交付验收 | 0.5 天 | 客户按《验收清单》逐款确认，签收 | 验收单、尾款到账 |

**核心复盘**：
- **瓶颈在质检**：人工全检 600 张耗时 6h，后续引入「自动质检脚本」（CLIP 相似度+手部关键点检测+人脸质量评分）预筛，人工只看低分项，效率提升 3 倍。
- **模特 LoRA 复用**：同品牌下季复用，仅需微调 1 Epoch 适配新服装风格，训练成本降 80%。
- **定价公式**：`(显存成本+电费+人工时薪×耗时) × 1.5 风险系数 × 2.0 利润系数` → 单张报价 ¥35-50，项目总价 ¥2.1-3.0w。

#### 案例 2：家居品牌「新品场景图批量生成」—— 30 SKU × 10 场景 = 300 张

| 差异点 | 应对策略 |
|--------|----------|
| 无真人，主体为硬装/软装产品 | 用 **Canny+Depth** 锁定产品结构与空间透视，**不训练 LoRA** |
| 场景风格多样（北欧/新中式/极简/奶油风/工业风） | 建立 **风格 Prompt 模块库**，IP-Adapter 注入风格参考图，单张切换风格仅改 Prompt+Ref 图 |
| 产品材质细节高（织物纹理、木纹、金属拉丝） | **Tile + Ultimate SD Upscale** 两阶段：首先生成 1024，再 Tile 重绘至 4K 保细节 |
| 客户有 3D 模型源文件 | 优先用 Blender/C4D 渲染标准透视图 → SD 仅做材质写实化+环境融合，成功率从 70%→95% |

#### 案例 3：品牌方「双十一主视觉 AI 创意字海报」—— 光影字+海报字组合，5 组主视觉+20 张延展物料

| 环节 | 耗时 | 关键动作 | 产出 |
|------|------|----------|------|
| 需求澄清 | 0.5 天 | 确认主标语/副标语、品牌色规范、应用场景（线上/线下/户外大屏/包装）、验收标准（文字识别度 100%、品牌色 ΔE<2、构图符合设计规范） | 需求规格书、品牌规范文件 |
| 底图制作 | 1 天 | 设计师完成排版草图、文字矢量源文件、风格情绪板（3 张）、材质参考图（5 张） | 标准化底图包 |
| 参数调优 | 1.5 天 | 光影字跑材质矩阵（5 材质×3 光影），海报字跑排版矩阵（3 模板×4 风格），设计师抽检选定版 | 定版参数+风格 LoRA 索引 |
| 批量生成 | 1 天 | 主视觉 5 组×4 版本=20 张，延展物料 20 张（不同规格/裁切/配色），日产 100+ | 40 张初版 |
| 设计师精修 | 1 天 | PS 级微调：字形光学修正/品牌色校准/细节补全/构图微调，单张 15-30 分钟 | 40 张定稿 |
| 多规格导出 | 0.5 天 | 按清单导出：KV(300dpi)/社媒(1080×1440)/户外(72dpi 大尺寸)/包装展开图 | 交付包 |
| 交付验收 | 0.5 天 | 设计总监/品牌方逐项验收，签收 | 验收单、尾款到账 |

**核心复盘**：
- **设计师介入是质量跃迁关键**：AI 生成 85% 完成度，设计师 15% 微调决定商业交付质量
- **参数模板复用率极高**：同品牌下一季仅需替换文案/色板，参数模板 90% 复用
- **定价锚点**：主视觉单组 ¥5000-15000，全包 ¥3-8万，毛利率 60-75%

---

## 十二、ControlNet 组合拳进阶模式

| 组合模式 | 适用场景 | 典型参数配置 |
|----------|----------|--------------|
| **OpenPose + Depth** | 换模特+换背景同时进行，保持姿态与空间关系 | OpenPose w=1.0, Depth w=0.8, Denoising=0.5 |
| **Canny + Tile** | 线稿上色+高清放大一体化 | Canny w=1.0, Tile w=0.6, Hires. Fix 开启 |
| **OpenPose + IP-Adapter (FaceID)** | 换模特+指定面部身份（需 FaceID 模型） | OpenPose w=1.0, IP-Adapter FaceID w=0.8 |
| **Depth + Lineart** | 建筑/室内：保空间结构+保线条风格 | Depth w=0.9, Lineart w=0.7 |
| **三分支：OpenPose + Depth + Canny** | 最高保真：姿态+空间+轮廓三重锁定 | 权重 1.0/0.8/0.9，显存≥16GB，速度慢 3 倍 |
| **Lineart_anime + Depth + Seg** | 漫画分镜上色+空间+分区域控制 | Lineart w=1.0, Depth w=0.6, Seg w=0.7 |
| **OpenPose + Canny + IP-Adapter** | 虚拟试衣：姿态+服装轮廓+面部身份 | OpenPose 1.0, Canny 0.9, IP-Adapter 0.7 |
| **Depth + Canny + Normal_Map** | **光影字**：立体深度+边缘轮廓+材质法线 | Depth 1.2, Canny 0.7, Normal_Map 0.5 |
| **MLSD + Canny + IP-Adapter** | **镶嵌字**：几何结构+纹理边缘+材质风格 | MLSD 1.0, Canny 0.8, IP-Adapter 0.8 |
| **Canny + Depth + Seg + Tile** | **隐形字**：边缘融合+空间深度+语义区域+微观纹理 | Canny 1.0, Depth 0.8, Seg 0.7, Tile 0.5 |
| **Lineart + Depth + Canny + IP-Adapter** | **海报字**：排版骨架+空间层次+图形边界+整体风格 | Lineart 1.0, Depth 0.8, Canny 0.7, IP-Adapter 0.6 |

> **显存优化**：16GB 显存建议**串行跑双分支**（先跑 OpenPose 出中间图，再送入 Depth），或用 `--lowvram --xformers --medvram` 启动参数。24GB+ 可并行三分支。创意字四分支建议 24GB+ 或串行推理。

---

## 十三、工具链与资源导航

### 核心软件栈（版本锁定建议）

| 组件 | 推荐版本 | 说明 |
|------|----------|------|
| **WebUI** | Automatic1111 v1.9+ / ComfyUI (主流转向) | A1111 易上手，ComfyUI 更适合流水线自动化、API 对接 |
| **ControlNet** | v1.1.452+ (SD1.5) / v1.1.452+ (SDXL) | 预处理器模型放 `extensions/sd-webui-controlnet/models/` |
| **LoRA 训练** | Kohya_ss (GUI) / sd-scripts (CLI) / SimpleTuner (SDXL) | 训练脚本版本需与基座模型架构匹配 |
| **IP-Adapter** | IP-Adapter-plus (SD1.5) / IP-Adapter-SDXL (SDXL) | FaceID/Plus/Full 型号按需下载 |
| **Upscale** | 4x-UltraSharp / 4x-NMKD-Siax_200k / RealESRGAN | 放模型放 `models/ESRGAN/` |
| **反推/Tagger** | WD14 Tagger (内置) / CLIP Interrogator / DeepDanbooru | Prompt 反推、数据集打标 |
| **自动化** | `sd-webui-automation` / `ComfyUI-API` / `Python + requests` | 批量、定时、Webhook 触发生成 |

> **环境隔离**：**每项目一套 Conda/venv 环境**，锁定 `requirements.txt`，避免插件冲突、模型版本漂移。参见 [[ai-coding-session-discipline]] 中的环境管理纪律。

### 模型与资源下载源（优先级排序）

| 资源类型 | 首选源 | 备选源 | 避坑提示 |
|----------|--------|--------|----------|
| **基座 Checkpoint** | HuggingFace (官方/可信作者) | Civitai (高下载量/高评分) | 必看 License：OpenRAIL-M/CreativeML OpenRAIL++/自定义协议；避下载「合并模型」未标明来源者 |
| **LoRA** | Civitai (标注清晰、含训练设置、预览图全) | HuggingFace / GitHub Release | **商用项目前提：自训或确认授权**；下载后必跑安全扫描（PickleTensor 扫描） |
| **ControlNet 预处理器模型** | HuggingFace `lllyasviel/ControlNet-v1-1` / `controlnet-aux` | 官方 GitHub Release | 版本必须与 ControlNet 插件版本对应 |
| **VAE** | `vae-ft-mse-840000` (SD1.5) / `sdxl_vae.safetensors` (SDXL) | 官方发布页 | 不要用「万能 VAE」，按基座匹配 |
| **Embeddings (负向)** | `EasyNegative` / `badhandv4` / `DeepNegative` | Civitai | 仅作辅助，核心靠 Prompt 工程+ControlNet |
| **创意字专用模型包** | 吴东子整合包（文末网盘） | 自行组合下载 | 含：15预处理器模型+常用基座+VAE+Embeddings+IP-Adapter模型+5大玩法参数模板+创意字专用工作流 |

### 吴东子整合包下载入口（含 15 模型预处理器+常用基座+VAE+Embeddings+IP-Adapter+创意字工作流）

> **ControlNet 15 模型全测评飞书文档（含下载链接）**：[https://ry5hwpuf7b.feishu.cn/docx/NeqIdWC9PovqQ6xruAJcErqHnxc](https://ry5hwpuf7b.feishu.cn/docx/NeqIdWC9PovqQ6xruAJcErqHnxc)  
> **AI 创意字完整拆解课飞书文档（含模型打包下载）**：[https://ry5hwpuf7b.feishu.cn/docx/VfbzdxsF6orYgSxE7tXcRWyMnBf](https://ry5hwpuf7b.feishu.cn/docx/VfbzdxsF6orYgSxE7tXcRWyMnBf)  
> 包含：ControlNet 15 模型预处理器完整包、SD1.5/SDXL 常用基座模型精选、VAE、负向 Embeddings、IP-Adapter 模型、6 大玩法参数模板 JSON、批量脚本、素材规范清单、质检表格、ComfyUI 工作流文件。

### 学习与进阶路径推荐

| 目标 | 推荐路径 | 预估周期 |
|------|----------|----------|
| **零基础入门** | [[stable-diffusion-beginner-guide]] → B站「秋叶aaaki」/「Nenly」入门系列 → 跑通首张图 | 1-2 周 |
| **ControlNet 精通** | 官方 Wiki +「ControlNet 15 种预处理器实战」专题 → 仅练 OpenPose/Depth/Canny/Lineart/Tile/MLSD 6 核心 → 实战 3 个小项目 | 3-4 周 |
| **LoRA 训练落地** | [[stable-diffusion-lora-finetuning-playbook]] → Kohya_ss 保姆级教程 → 训 3 个不同类型 LoRA（角色/风格/服装/创意字风格） → 总结参数模板 | 2-3 周 |
| **商业流水线构建** | ComfyUI 官方教程 → 搭建「txt2img+ControlNet+Upsave+SaveImage」基础图 → 封装 API → 对接自动化脚本 → 落地 1 个真实订单 | 4-6 周 |
| **提示词工程体系化** | [[ai-art-prompt-reverse-engineering]]、[[ai-art-inspiration-tool-directory]] → 建立个人「风格-参数-模型」三维素材库 → 形成可复用 Prompt 模块库 | 长期积累 |
| **AI 创意字专项** | 吴东子创意字课程 → 跑通 4 形态基础参数 → 建立材质/风格/排版模板库 → 接 1 单真实商业项目 | 2-3 周 |

---

## 十四、常见误区与避坑指南

| 误区 | 真相 | 正确做法 |
|------|------|----------|
| 「SD 比 MJ 难，不如直接用 MJ」 | 两者定位不同：MJ 适合**发散**，SD 适合**收敛/量产/精控** | 业务分层：创意探索用 MJ，标准化生产用 SD，互为补充 |
| 「ControlNet 全开效果最好」 | 多 ControlNet 会相互冲突、显存爆炸、推理极慢 | **按需单开/双开/三开**，权重分层，串行推理 |
| 「训 LoRA 就能随心所欲生成」 | LoRA 只学分布，**不保证组合泛化**；过拟合会死记硬背训练图 | LoRA 仅作「身份/风格/材质锚点」，核心控制仍靠 ControlNet+Prompt |
| 「参数抄大神的就能出大神图」 | 参数与**模型、VAE、分辨率、预处理器版本、甚至显存大小**强绑定 | **建立个人参数实验日志**，同条件下单变量对比，沉淀自己的最优参数表 |
| 「批量出图全自动无需人工」 | 当前成功率 80-90%，**人工质检是兜底**，不可省略 | 设计「自动预筛+人工复核」双轨制，量大再上自动化质检模型 |
| 「买张 4090 就能接单赚钱」 | 硬件是门槛，**工作流标准化、合规把控、客户沟通、定价交付**才是核心竞争力 | 先跑通「单张生产→质检→交付」最小闭环，再买卡扩产能 |
| 「15 个模型都要精通」 | 实战高频仅 5-6 个，其余为特定垂类/实验性 | **按项目需求学**，遇到新场景再补对应模型 |
| 「创意字就是套个模板」 | 创意字核心是**材质理解+光影逻辑+排版设计+工程参数**四维能力 | 懂设计原理+懂工程参数，双轮驱动才能稳定商业交付 |

---

## 十五、跨页面引用速查

| 主题 | 关联页面 | 核心关联点 |
|------|----------|------------|
| **SD 入门与基础** | [[stable-diffusion-beginner-guide]] | 本地部署、界面参数、LoRA/提示词资源包、云端 Colab 方案 |
| **SD 批量云端生产** | [[stable-diffusion-colab-batch]] | 免安装批量出图、头像定制/模特换装/海报变现场景 |
| **LoRA 训练实战** | [[stable-diffusion-lora-finetuning-playbook]] | 保姆级炼丹教程、一站式整合包、真人模特/商业产品定制流程 |
| **MJ 电商模特流水线** | [[ai-ecommerce-mj-model-production]] | ChatGPT 写 Prompt + MJ 生成 + Image Prompt 换装、PS 抠图、稳定性边界 |
| **虚拟模特服饰还原边界** | [[ai-virtual-model-garment-restoration-limits]] | 三条技术路线命中率、Photoshop 兜底、虚拟试穿设想 |
| **虚拟模特商业化复盘** | [[ai-virtual-model-ecommerce-photo-archive]] | 7 天变现闭环、付费转化 15%、能力边界、评论区延伸设想 |
| **提示词反查与风格复现** | [[ai-art-prompt-reverse-engineering]] | 从成品图反推参数、展示库/组装器/风格参照系三类工具分工 |
| **AI 绘画工具全景** | [[ai-art-inspiration-tool-directory]] | 灵感检索库、提示词组装器、华语友好工具、白翼撒旦 MJ 风格图鉴 |
| **MJ 实操手册** | [[midjourney-operation-manual]] | Prompt、Blend、模型版本、命令体系、出图参数、免费时长 |
| **数字人成本与内容天花板** | [[ai-digital-human-cost-collapse-and-content-ceiling]] | 成本塌陷、渠道分销、内容天花板、1:1 定制祝福合规落地 |
| **AI 换脸祝福视频全链路** | [[ai-celebrity-blessing-video-playbook]] | ChatGPT 藏头诗 + MJ 分镜 + AI 换脸、合规策略、私域分发、MVP 验证 |
| **瞬息全宇宙 SD 视频** | [[shunxi-quanyuzhou-sd-video-feishu-archive]] | 穿越之旅/平行宇宙分支、模型包预设复用、百万点赞复刻路径 |
| **ControlNet 视频生成** | [[shunxi-quanyuzhou-ai-video-playbook]] | SD 插件安装、面板设置、参数复刻、差异化进阶玩法 |
| **AI 头像定制变现** | [[ai-avatar-customization-monetization-playbook]] | MJ 环境搭建、客户照片转化、内容分发、接单交付完整闭环 |
| **AI 绘画变现异常值案例** | [[ai-monetization-outlier-case-library-feishu-archive]] | 10 个副业案例、Midjourney 共享账号淘宝变现复盘 |
| **AI 创意字实操手册** | [[ai-creative-typography-playbook]] | 四大形态完整制作流程、应用场景、变现思路、模型文件打包下载 |

---

## 十六、后续迭代计划（作者自述）

1. **术语通俗化重写**：针对读者反馈的专业术语门槛，补充「白话版参数对照表」与「可视化流程图」。
2. **ComfyUI 迁移指南**：从 A1111 迁移到 ComfyUI 的节点对照、工作流复现、API 部署实战。
3. **SDXL 商业落地专题**：SDXL 原生分辨率、原生 ControlNet、IP-Adapter v2、LoRA 训练差异。
4. **自动化质检模型训练**：CLIP 相似度+手部/人脸/纹理/文字识别专用检测器训练与部署，接入 CI/CD 流水线。
5. **合规文档模板包**：《模型授权补充协议》、《素材合规承诺函》、《验收清单标准版》、《字体授权确认函》开源模板。
6. **15 模型边缘场景实战库**：收集 QR_Code 营销、Shuffle 创意、T2I_Adapter 移动端等低频高价值场景实录。
7. **创意字风格 LoRA 训练专题**：材质 LoRA/排版 LoRA/光影 LoRA 训练实战与商用合规路径。

---

## 十七、结语

Stable Diffusion 的商业价值不在「会不会用」，而在**能否把「可控生成」变成「标准化产能」**。ControlNet 是杠杆，LoRA 是锚点，工作流是引擎，**合规是护城河**。把每一个商业项目都跑成「需求→参数→批量→质检→交付→复盘」的闭环，把每一次踩坑都沉淀成参数模板与 SOP 文档，才是从「玩家」到「生产力提供者」的必经之路。

吴东子的一周 15 模型全测评，不仅把 ControlNet 的能力边界摸透，更给出了**素材采集标准、参数配置模板、6 大商业玩法可复用流程、整合包一键上手**；大刘的航海分享则从变现需求倒推，给出了**帆布袋/头像/四维彩超/历史人物还原**四大实战变现案例、**ControlNet 中文本地化**、**CivitAI 模型库精选**、**抠图工具链到实物变现**的完整最小闭环；吴东子的创意字课程则补全了**光影/镶嵌/隐形/海报**四类高客单文字设计的**全流程工程化方法论**——这是从「知道有这工具」到「能用这工具接单赚钱」的关键跨越。

> **同路人招募**：若你也在探索 SD 商业落地，欢迎交流工作流、参数模板、避坑清单、定价体系。评论区留下你的核心场景与痛点，我们把「零散经验」拼成「可复用知识库」。

---

*页面维护：数字知识库策展人 | 最后更新：2025-01-15 | 来源归档：飞书文档 `SQ8JdLEmroom9WxGtgScIfyinTg`、吴东子 ControlNet 15 模型全测评 `NeqIdWC9PovqQ6xruAJcErqHnxc`、吴东子 AI 创意字完整拆解 `VfbzdxsF6orYgSxE7tXcRWyMnBf`、大刘航海分享 2023-06-28*

## 来源

- [20230718_099_derep](../sources/20230718_099_derep.md)
