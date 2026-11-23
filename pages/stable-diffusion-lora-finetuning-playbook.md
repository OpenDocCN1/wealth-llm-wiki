---
title: Stable Diffusion LoRA 定向训练实操手册：儿童人像专用训练与风格迁移、真人转漫画、快速换脸对比、过拟合控制与推理加速
description: 系统沉淀儿童人像垂类 LoRA 训练全流程：单件服装/人脸高还原换装、真人转漫画风格参数、ControlNet 人像多控制、ReActor/Roop/InsightFace
  快速换脸对比、过拟合策略与推理加速。融合资深设计师/摄影师/宝妈三重视角实战复盘，覆盖素材标准、Tag 打标、云端炼丹、批量化 SOP、商业化边界与资产沉淀体系。
category: agent-engineering
tags:
- Stable Diffusion
- LoRA
- ControlNet
- 儿童人像
- 真人转漫画
- 换脸对比
- ReActor
- Roop
- InsightFace
- 过拟合控制
- 推理加速
- 单件服装训练
- 人脸 LoRA
- 电商虚拟试穿
- 服装还原度
- 淘宝模特换装
- 模型微调
- 保姆级教程
- 一站式整合包
- Segment Anything
- lora-scripts
- BooruDatasetTagManager
- 商业化定价
- Mac云端炼丹
- 青椒云
- AutoDL
- 人脸换装
- 模型管理
- 双路径复用
- 星九实战
- 人像可控生成
- agent-engineering
date: 2026-07-05
updated: '2026-11-24'
---

## 概述

本页聚焦 **「儿童人像专用 LoRA 训练与风格迁移实操」** 这一细分实战课题：通过为单个儿童人脸/单件服装单独炼制 LoRA 并**拉满过拟合程度**，实现该人脸/服装在 AI 模特身上的高还原度换装/换脸/风格迁移，直指儿童定制照、证件照制作、真人转漫画、亲子创意写真等场景的落地边界。

核心认知锚点来自社群实战讨论与资深从业者复盘：
> **彦灵**：想让模型严格还原一件特定服装/人脸，就得为这件衣服/人脸单独炼一个 LoRA，并且把过拟合程度拉满，这样生成时的还原度才会接近原图。

> **她乡的书同（资深设计师/摄影师/宝妈）**：AI 儿童人像定制服务于「想留住孩子当下模样」「不想折腾实拍」「想要创意风格」的家长群体。真人转漫画需「人脸 LoRA 锁身份 + 风格 LoRA 锁画风 + ControlNet 锁结构」三重保障。快速换脸首选 ReActor（速度/质量平衡），Roop 适合批量，InsightFace 做人脸检测对齐底座。

**星九三个月人像赛道实战总结** 进一步强化了人脸维度的可控性方法论：
- 人脸高保真还原底层逻辑：单人像 LoRA + 过拟合 + ControlNet 多控制
- 真人转漫画高相似度路径：风格 LoRA + 人脸 LoRA 双注入 + 线稿控制
- 模板照片换脸操作细节：ReActor/Roop + 分辨率对齐 + 光影融合
- 个人 LoRA 极速训练与 SDXL 创意写真生产：云端炼丹 + 参数化复现

在此基础上，整合吴东子保姆级 LoRA 炼丹教程、Segment Anything 插件辅助蒙版生成、lora-scripts 训练全流程、ControlNet 协作管线、《瞬息全宇宙》病毒视频风格复刻案例，以及 **Mac 免本地环境云端炼丹全链路（AutoDL/青椒云现成镜像部署）**、**儿童素材准备标准（20-30 张多角度照片，含安全合规要求）**、**Tag 打标模板与「核心特征不标注」原则**，形成从「单人像/单件服装建模 → 参数化复现 → 批量化产出 → 商业化变现」的结构化知识页。

**本次更新新增**：
1. 模型管理实操技巧——中文文件夹分类、同名预览图缩略图、**LoRA 模型双路径统一复用技巧（通过 Additional Networks 设置指向原生 Lora 目录，避免重复占用磁盘空间）**、ControlNet 模型简化放置路径与 SDXL 模型下载指引
2. **儿童人像专用素材规范与安全合规清单**
3. **真人转漫画风格迁移完整参数表与工作流**
4. **快速换脸三大工具深度对比测评**
5. **星九五大专题实战参数化复现**

与既有入门路径可对照 [[stable-diffusion-beginner-guide]]，云端批量出图实践可参考 [[stable-diffusion-colab-batch]]，AI 模特生产线思路见 [[ai-ecommerce-mj-model-production]]，虚拟模特变现闭环与能力边界见 [[ai-virtual-model-ecommerce-photo-archive]] 与 [[ai-virtual-model-garment-restoration-limits]]，AI 儿童定制变现全景见 [[ai-avatar-customization-monetization-playbook]]。

---

## 核心工作流零：模型管理实操技巧（新增）

### 一、模型目录中文分类与可视化管理

**1. 文件夹用中文命名**  
在 `models` 模型文件夹里，可按习惯建中文子文件夹（如「真人大模型」「动漫大模型」「LoRA-儿童人脸」「LoRA-服装」「LoRA-漫画风格」）。查看和调用都会方便很多：
- 想看分类模型时，只需在界面里勾选「显示文件夹」，所有归类一目了然
- 切换大模型时，也可以凭这些中文文件夹的名字快速锁定目标

**2. 给模型配同名的预览图**  
如果准备一张与模型文件同名的图片（如 `chilloutmix.safetensors` 对应 `chilloutmix.png`），放进对应目录，界面中就会自动调用这张图作为缩略图。视觉化管理模型，找起来更直观。

### 二、LoRA 模型：双路径统一复用，避免重复占用磁盘空间

**问题背景**  
LoRA 模型通常有两个存放位置：
- 原生 LoRA 放在：`安装目录\models\Lora`
- 插件 LoRA（Additional Networks）放在：`安装目录\extensions\sd-webui-additional-networks\models\lora`

同一个模型往往要复制两份，硬盘空间被白白占用。

**解决方案**  
进入「设置」里的 **Additional Networks**，把路径改成原生 LoRA 路径（`安装目录\models\Lora`）。这样插件和原生就共用同一个模型库，磁盘空间立刻省下一大块。

> **操作路径**：Settings → Additional Networks → "Extra networks directory" 填入原生 LoRA 目录绝对路径 → Apply settings → Reload UI

### 三、ControlNet 模型：简化放置路径与 SDXL 模型下载指引

**技巧 1：不用放在深层目录**  
很多教程让用户把 ControlNet 模型放到 `安装目录\extensions\sd-webui-controlnet\models`，路径很长。其实只要放到 `安装目录\models\ControlNet` 目录中，ControlNet 就能自动识别。

**技巧 2：SDXL 模型用起来**  
现在 ControlNet 对 SDXL 支持已相当成熟。需将 Stable Diffusion WebUI 升级到 1.6，ControlNet 升级到 1.1.410，然后下载专为 SDXL 设计的 ControlNet 模型，放入上述目录即可。

**官方 ControlNet 模型下载地址**：  
https://huggingface.co/lllyasviel/sd_control_collection/tree/main  
- 含 3 个 SD1.5 专用模型（含 IP-Adapter、Recolor）
- **41 个支持 SDXL 的模型**（截图未全部展示）

**腾讯 T2I-Adapter 模型下载地址**：  
https://huggingface.co/TencentARC/T2I-Adapter/tree/main/  
- 支持 SD1.5：18 个
- 支持 SDXL：3 个

**小结**：除 ControlNet 原有 14 个基础模型外，新增 44 个支持 SDXL、21 个支持 SD1.5 的模型可选。新模型已大量到位，建议下载体验。

---

## 核心工作流一：Mac 免本地环境云端炼丹全链路

### 痛点背景
Mac 用户（尤其是 M 系列芯片）本地跑 SD 训练显存不足、环境配置极其折腾。实测最省心路径：**全程云端，用现成镜像，几分钟开工**。星九实测全流程云端跑通，无需本地 GPU。

### 两大平台对比与选型建议

| 维度 | AutoDL | 青椒云 |
|------|--------|--------|
| **镜像生态** | 社区镜像多，需筛选带 ReActor/Roop/LoRA 脚本的镜像 | 大佬打包现成镜像（如朱尼酱镜像），开箱即用 |
| **显价** | 按秒计费，A40 约 0.7 元/小时 | 类似，常有新用户券 |
| **适合阶段** | SD 推理、换脸、需自定义环境时 | **LoRA 训练（炼丹）首选**，一键跑通 |
| **网络/下载** | 国内直连，下载模型快 | 同上 |
| **避坑** | 低配（如 T4/3060）跑训练/换脸极慢甚至 OOM，**必选 A40/A100/4090** | 同理，选高显存机型 |

### 实战部署 SOP（以青椒云 LoRA 训练为例）

1. **注册登录** → 实名认证 → 领新用户券
2. **租用实例**：
   - 地区：任意（推荐延迟低的）
   - GPU：**A40 (48G) / A100 (40G/80G) / 4090 (24G)** —— 训练 LoRA 显存≥24G 才舒服
   - 镜像：**「朱尼酱 LoRA 训练整合包」** 或搜索关键词 `lora-scripts`、`kohya_ss`、`train`、`reactor` 的社区镜像
   - 系统盘：50G+；数据盘：100G+（存素材、模型、产出）
3. **创建实例** → 等待 1-2 分钟启动 → 点击「JupyterLab」或「WebUI」入口
4. **进 JupyterLab**：
   - 终端执行 `cd /workspace`（或镜像指定的工作目录）
   - 素材上传：左侧文件树拖拽上传，或 `scp`/`rz` 上传
   - 跑训练脚本：按镜像自带 `README.md` 或 `train.sh`/`train.py` 运行
5. **进 WebUI（如自带）**：直接在界面训练/推理，无需命令行
6. **产出下载**：训练好的 `.safetensors` 在 `output/` 或 `/workspace/lora/`，JupyterLab 右键下载或 `scp` 拉回本地

### AutoDL 部署 ReActor/Roop 换脸补充流程
1. 同理租 A40+，选镜像搜 `reactor` `roop` `face_swap` `insightface` 的社区镜像
2. 创建实例 → 打开 WebUI → 扩展页确认 ReActor/Roop 已启用 → 上传人脸图 → 图生图/文生图开启换脸即可
3. **实测提示**：换脸对显存敏感，A40 48G 跑 512×512 批量换脸稳；3060/2080Ti 易 OOM

### 云端训练/推理通用避坑清单
- **镜像选错** = 白花钱：必须确认镜像预装 `lora-scripts`/`kohya_ss`/`sd-webui` + 依赖库（xformers、bitsandbytes、torch 2.0+、insightface、onnxruntime）
- **数据盘挂载点**搞错：素材、模型、产出全放数据盘（`/workspace` 或 `/data`），系统盘满了实例会挂
- **断点续训**：训练脚本加 `--resume` 或手动指定 `last.ckpt`，防实例抢占/断网丢进度
- **成本控制**：训练跑完**立即释放实例**，只保留数据盘（多数平台数据盘保留收费极低），下次挂载即用

---

## 核心工作流二：儿童人像专用素材准备标准（20-30 张多角度照片 + 安全合规）

### 儿童人脸 LoRA 素材规范（来自星九实战归档 + 书同实战经验）

| 维度 | 标准 | 关键理由 |
|------|------|----------|
| **数量** | **20～30 张** | 太少（<10）欠拟合，太多（>50）边际效益递减且训练慢 |
| **清晰度** | **越高越好**，建议 ≥1024px 长边 | 细节保留越丰富，生成时纹理/五官越锐利 |
| **角度多样性** | **中景、近景、远景、上下左右、正侧面** 都来一点 | 覆盖不同视角、距离，防止模型只学会单一角度 |
| **表情一致性** | **表情自然、微笑/平视，尽量贴近目标生成表情** | 表情差异大模型会学到「表情变化」而非「身份特征」 |
| **光线** | **充足、均匀、无强阴影**，避免闪光灯红眼 | 阴影会被学成脸部特征，导致生成假阴影 |
| **背景/妆容/服装** | **能简单就别复杂**，纯色背景优先，衣服不遮挡五官 | 复杂背景/花哨服装引入噪声，模型易「跑偏」学背景 |
| **瑕疵处理** | **痘痘、泪沟等明显瑕疵可轻微修容**，但**严禁过度美颜/磨皮/瘦脸/大眼** | 瑕疵会被学进去；过度美颜破坏真实纹理，反而拉垮泛化能力 |
| **五官轮廓** | **清晰完整**，无遮挡（发丝、手、饰品、帽檐） | 遮挡会被学成特征，生成时出现鬼影 |
| **年龄跨度** | **同一年龄段照片为主**，跨度不超过 3 个月 | 儿童生长快，跨度大导致模型学到「成长」而非「身份」 |

> **书同实战金句**：「孩子动不动、表情变化大，拍 30 张合格素材得拍 200 张。建议用连拍模式+逗拍玩具，在户外自然光下完成，别进影棚闪光灯吓哭娃。」

### 单件儿童服装素材规范

| 维度 | 标准 |
|------|------|
| 分辨率 | 越高越好，细节保留越丰富 |
| 数量 | 推荐 50 张，**最低 15 张** |
| 背景 | 纯色背景优先（白/灰/绿幕） |
| 角度 | 平视为主，前后侧多角度，局部特写（领口、袖口、印花、拉链、扣子）多给 |
| 服装要求 | 完整入镜、同一件衣服多角度、不被手挡住、条件允许用透明人台/儿童模特架单独拍 |
| 面料还原 | 重点拍摄纹理细节：针织圈圈、牛仔斜纹、真丝光泽、蕾丝镂空、功能面料压胶线 |

### 🔴 儿童数据安全合规红线（必读）

| 红线项目 | 要求 | 违规后果 |
|----------|------|----------|
| **肖像授权** | 必须有监护人**书面签署**《肖像授权书》，明确授权范围（训练/推理/商用/期限） | 侵犯肖像权，面临民事赔偿/刑事风险 |
| **数据本地化** | 训练素材/中间产物/成品**不上传公有云非自有 bucket**，云端训练用加密数据盘，训练后立即销毁实例 | 数据泄露合规责任 |
| **平台合规** | 生成图**不得用于证件照/医疗/身份认证等法定场景**，显著标注「AI 生成演示」 | 平台封号、法律诉讼 |
| **儿童隐私** | 严禁将儿童真实姓名/身份证/定位/学校等 PII 写入 Prompt/元数据/文件名 | 违反《个保法》《未保法》 |
| **内容安全** | 启用 NSFW 检测，生成后自动过滤暴露/暴力/恐怖内容，人工复核上架 | 传播违规内容 |

---

## 核心工作流三：Tag 打标模板与「核心特征不标注」原则

### 打标核心逻辑
把人物/服装特征转成文字 → 变成数据给模型学习。**打标质量直接决定 LoRA 学到什么、泛化能力强不强。**

### 标准打标模板（四维结构化）

```text
# 维度 1：主题/触发词（必填，位置置顶）
1girl, ohwx_face_xiaobao_202401  # 儿童人脸 LoRA 触发词（生僻词/拼音/编码+日期版本）
1girl, ohwx_garment_Hanfu_001    # 服装 LoRA 触发词

# 维度 2：主要人物/服装特征（选填，描述核心视觉属性）
# 人脸：发色、发型、瞳色、肤色倾向、显著面部特征（痣、雀斑、眉型）
black hair, bob cut, brown eyes, fair skin, straight bangs
# 服装：品类、版型、面料肌理、图案、颜色、细节（领型、袖型、拉链、扣子、刺绣）
hanfu, qiyao ruqun, silk fabric, floral pattern, pastel pink, cross collar, wide sleeves, embroidered hem

# 维度 3：动作/姿态/视角（选填，描述拍摄条件）
standing, looking at viewer, upper body, front view, slight smile, hands at sides

# 维度 4：光影/环境/质量（选填，描述拍摄环境）
soft natural lighting, outdoor, simple background, highres, masterpiece, best quality, 8k
```

### 「核心特征不标注」原则（关键实战心法）

> **原文金句**：「有个细节：**你希望保留的特征，千万别写进 tag 里**。比如你想让发色永远不变、眉型不变、服装版型不变，这属于你自带的核心特征，那就不用标注。」

| 核心特征类别 | 例子 | 不标注的效果 | 标注了的后果 |
|--------------|------|--------------|--------------|
| **人脸身份锚点** | 发色、瞳色、脸型、眉型、眼型、显著痣/疤/胎记 | 模型将其视为「不可变先验」，生成时强制保持 | 模型认为这是「可变条件」，配合提示词会随意改变 |
| **服装结构锚点** | 版型（如齐腰襦裙）、核心部件（如交领、马面褶、特定扣子）、面料大类 | 模型锁定结构，仅在纹理/细节上微调 | 模型可能改变版型、删减部件、误判面料 |
| **品牌/商品识别码** | LOGO 位置、特有刺绣图案、专利剪裁线 | 生成时自动保留，成为防伪水印 | 可能被提示词覆盖或丢失 |

### 打标质量自检标准
> **原文验证法**：「最后检验 tag 打得好不好：拿原来的 tag 去生成图片，生成的越像，说明 tag 打得越好。」

1. 取训练集中 3-5 张图对应的 tag
2. 在 WebUI 文生图/图生图（denoising=0.3-0.5）跑 4-8 张
3. **肉眼对比**：五官/服装结构/纹理是否高度还原原图
4. 不达标 → 回头查：核心特征误标注？噪声标签过多？触发词位置不对？

### BooruDatasetTagManager 批量清洗实操
1. **工具下载**：百度网盘 `https://pan.baidu.com/s/1LAmiYYjj8JXALvu6s5VFgg?pwd=tcvw` (提取码 tcvw)
2. **目录结构**：
   ```
   lora-scripts/
   └── train/
       └── [模型名拼音]/
           └── [训练步数]_[模型名]/
               ├── 图片文件
               └── 对应txt标签
   ```
   - 示例：`train/xiaobao_face/8_xiaobao_face/`、**全路径不可含中文**
3. **操作步骤**：
   - File → Load → 选中训练文件夹
   - 点 `+` 号添加触发词（用生僻词/拼音，**位置选 Top**），如 `ohwx_face_xiaobao_202401`
   - **批量删除**所有与核心特征相关的原有标签（保留触发词），Ctrl 多选 → 点 `❌`
   - File → Save，打开 txt 验证仅剩触发词 + 少量非核心描述（光影、视角等）

---

## 核心工作流四：Segment Anything 插件辅助蒙版生成（图生图换人换景/换装/局部重绘）

### 适用场景
给儿童照片换背景、换衣服、换发型、修复局部崩坏，**保留儿童主体身份不变**；也可用于人脸区域精准蒙版换脸。

### 插件部署
1. **安装来源**：GitHub `https://github.com/continue-revolution/sd-webui-segment-anything` → WebUI 扩展页「从网址安装」→ 应用并重启
2. **模型选择**（按显存）：
   - >10G：`vit_h`（精度最高）
   - 6-10G：`vit_l`（平衡）
   - <6G：`vit_b`（速度快）
   - 下载地址：百度网盘 `https://pan.baidu.com/s/1Xqo1LA8ho0R2SN5YIEW18A?pwd=wxbj` (提取码 wxbj)
3. **模型放置**：`webui/extensions/sd-webui-segment-anything/models/sam/`，文件名不可改

### 蒙版生成操作
1. 展开 Segment Anything 面板，上传需保留主体/人脸的图片
2. **左键点选**保留区域（显示黑点），**右键点选**排除区域（显示红点）
3. 点击 `Preview Segmentation` 生成蒙版，得到 3 张分割图/蒙版图/预览图
4. 放大预览判断效果，右键另存最佳蒙版图

### 图生图参数配置（局部重绘·上传蒙版模式）
| 参数 | 推荐值 | 关键说明 |
|------|--------|----------|
| 缩放模式 | 拉伸 | - |
| 蒙版模式 | **重绘非蒙版内容** | SA 输出主体为白色，黑色才是蒙版；选错会改动主体 |
| 蒙版蒙住内容 | 原图 | - |
| 重绘区域 | 全图 | - |
| 蒙版边缘 | 32 | 默认 |
| 迭代步数 | 50 (显存不足降至 20-30) | - |
| 采样算法 | DPM++ 2S a Karras | - |
| 面部修复 | 启用 (CodeFormer/GFPGAN) | 人脸换脸/修复必开 |
| 图片尺寸 | 与原图一致或倍数 | <768 易废图，>2000 易爆显存 |
| 提示词相关性 | 7 | - |
| 重绘幅度 | 0.75 (换装/换景) / 0.4-0.5 (局部修复) | - |

### ControlNet 配合（Canny 边缘锁结构/Depth 锁空间/LineArt 锁线稿）
- 预处理器/模型：`canny` / `canny` 或 `depth_leres++` / `control_v11f1p_sd15_depth` 或 `lineart_anime` / `control_v11p_sd15_lineart`
- 必勾：`启用`、`Pixel Perfect`、`Allow Preview`、低显存优化(4-6G)
- 点爆炸图标预览线稿/深度图

### 提示词模板（儿童换装/换景示例）
```text
# 正向
ohwx_face_xiaobao_202401, ohwx_garment_Hanfu_001, 1girl, solo, black hair, bob cut, brown eyes, hanfu, qiyao ruqun, silk fabric, floral pattern, pastel pink, standing, ancient garden, pavilion, soft lighting, highres, masterpiece, best quality

# 反向
bw, worst quality, low quality, (deformed, distorted, disfigured:1.3), poorly drawn, bad anatomy, wrong anatomy, extra limb, missing limb, floating limbs, (mutated hands and fingers:1.4), disconnected limbs, mutation, mutated, ugly, disgusting, blurry, amputation, cloned, easynegative, ng_deepnegative_v1_75t, badhandv4
```

---

## 核心工作流五：真人转漫画风格迁移完整工作流（书同/星九实战总结）

### 核心公式：人脸 LoRA（锁身份）+ 风格 LoRA（锁画风）+ ControlNet（锁结构）

### 推荐模型组合

| 角色 | 推荐模型 | 备注 |
|------|----------|------|
| **底模** | `revAnimated_v122.safetensors` / `anythingV5_v5PrtRE.safetensors` / `bluePencil_v10.safetensors` | 二次元/插画/赛璐珞风格首选 |
| **人脸 LoRA** | 自训 `ohwx_face_xiaobao_202401` (Dim 64, 过拟合版) | 权重 1.0-1.2 |
| **风格 LoRA** | `Makima_ChainsawMan_v1` / `Ghibli_Style_v2` / `MakotoShinkai_Style` / `Watercolor_Anime_v3` | 权重 0.6-0.8，**不超过 0.8 否则覆盖身份** |
| **ControlNet** | OpenPose (1.0) + Depth (0.8) + LineArt_Anime (1.0, Guidance End 0.8) | 三控制并行 |

### 完整参数配置表

| 参数 | 值 | 说明 |
|------|-----|------|
| **采样方法** | DPM++ 2M Karras / Euler a | Euler a 更有手绘感 |
| **迭代步数** | 30-40 | - |
| **CFG Scale** | 7-8 | - |
| **分辨率** | 768×1024 (竖图) / 1024×1024 (方图) | 儿童写真多竖构图 |
| **高清修复** | 启用，R-ESRGAN 4x+ / 4x-UltraSharp，重绘幅度 0.3-0.4，放大 2x | 保线稿锐度 |
| **Denoising Strength** | 0.35-0.45 (img2img) / 1.0 (txt2img+ControlNet) | 低重绘保真，高重绘风格化 |
| **LoRA 权重** | 人脸 1.1 / 风格 0.7 | **人脸权重必须 ≥ 风格权重** |
| **ControlNet 权重** | OpenPose 1.0 / Depth 0.8 / LineArt 1.0 | LineArt Guidance End 0.8 留后段自由度给上色 |
| **ADetailer** | 启用，面部模型 `face_yolov8n.pt`，手部模型 `hand_yolov8n.pt` | 修复 ControlNet 导致的面部/手部崩坏 |

### 提示词模板（真人转漫画）
```text
# 正向
ohwx_face_xiaobao_202401, 1girl, solo, masterpiece, best quality, anime style, cel shading, thick outlines, flat color, vibrant colors, detailed face, beautiful eyes, (black hair:1.1), (bob cut:1.1), (brown eyes:1.1), looking at viewer, slight smile, soft lighting, simple background

# 风格触发词（按需添加）
<lora:Ghibli_Style_v2:0.7> studio ghibli style, hayao miyazaki, background art
<lora:MakotoShinkai_Style:0.7> makoto shinkai style, lens flare, detailed sky, volumetric lighting
<lora:Watercolor_Anime_v3:0.7> watercolor, wet on wet, soft edges, pastel colors

# 反向
bw, worst quality, low quality, (deformed:1.3), (bad anatomy:1.2), (mutated hands:1.4), (bad face:1.3), ugly, blurry, noisy, grain, text, watermark, signature, logo, realistic, photograph, 3d, cgi, depth of field
```

### 避坑实战口诀
> **书同**：「风格 LoRA 权重一旦超 0.8，孩子就不像孩子了；LineArt 不加 Guidance End 0.8，后期上色会跑偏；ADetailer 不开，ControlNet 硬控下的五官极其僵硬。」

---

## 核心工作流六：快速换脸三大工具深度对比测评（ReActor vs Roop vs InsightFace）

### 核心定位差异

| 工具 | 核心定位 | 适用场景 | 学习成本 | 批量能力 |
|------|----------|----------|----------|----------|
| **ReActor** | **速度/质量平衡的首选**，WebUI 原生扩展，一键换脸 | 单张/少量高质量换脸、商业交付、实时预览 | 低（装扩展即用） | 中（支持批量但较慢） |
| **Roop** | **批量/视频换脸老牌**，独立运行/扩展双模式 | 批量图片换脸、视频换脸、离线处理 | 中（需配置 onnx/insightface） | 高（原生批量/视频流水线） |
| **InsightFace** | **人脸检测/对齐/嵌入底座**，非直接换脸工具 | 为 ReActor/Roop/自建管线提供人脸检测、关键点、Embedding | 高（开发者工具） | 极高（库级调用） |

### 实测对比表（星九/书同/社群实测综合）

| 维度 | ReActor (SD WebUI 扩展) | Roop (独立/扩展) | InsightFace (库/自建) |
|------|-------------------------|------------------|----------------------|
| **换脸相似度** | ⭐⭐⭐⭐⭐ (95%+) | ⭐⭐⭐⭐ (90%+) | N/A (底座) |
| **光影融合** | 优秀（自动匹配目标光影） | 一般（需后期调色） | N/A |
| **分辨率支持** | 最高 1024×1024 (显存允许可更高) | 最高 512×512 (更高极慢) | 任意 (看模型) |
| **多脸处理** | 支持指定索引/全替换 | 支持多源多目标 | 支持多脸检测/排序 |
| **视频换脸** | ❌ 不支持 | ✅ 原生支持 (ffmpeg管线) | ✅ 可自建管线 |
| **部署难度** | ⭐ (一键装扩展) | ⭐⭐ (需下载模型/配置环境) | ⭐⭐⭐⭐ (代码集成) |
| **显存占用** | 中等 (~4-6GB) | 高 (~6-8GB) | 低 (~1-2GB) |
| **推理速度** | ~2-3秒/张 (A40) | ~3-5秒/张 (A40) | ~50-100ms/张 (纯推理) |
| **商业化就绪度** | **最高** (WebUI集成、参数可视化、批量队列) | 中 (需脚本封装) | 低 (需二次开发) |

### 选型决策树

```mermaid
flowchart TD
    A[需要换脸] --> B{是否视频/批量>100张?}
    B -- 是 --> C[Roop 独立版 + ffmpeg 管线]
    B -- 否 --> D{是否追求极致相似度+光影融合+WebUI集成?}
    D -- 是 --> E[ReActor 扩展首选]
    D -- 否 --> F{是否自建管线/需极高吞吐/需人脸属性分析?}
    F -- 是 --> G[InsightFace + 自建 ONNX Runtime 管线]
    F -- 否 --> E
```

### ReActor 实战最佳参数（WebUI 扩展页）

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| **Face Detection Model** | `buffalo_l` / `antelopev2` | `buffalo_l` 准确率最高，`antelopev2` 速度快 |
| **Face Restore** | `CodeFormer` / `GFPGAN v1.4` | CodeFormer 综合最优 |
| **Restore Visibility** | 1.0 | 完全修复 |
| **CodeFormer Weight** | 0.5 | 平衡保真与修复 |
| **Gender Detection** | 启用 | 避免男女脸结构错位 |
| **Face Swap Model** | `inswapper_128.onnx` | 官方标准模型 |
| **Source Face Index** | 0 (单源) / 指定索引 (多源) | 从左到右/从上到下排序 |
| **Target Face Index** | -1 (全替换) / 指定索引 | -1 替换检测到的所有人脸 |

### Roop 批量/视频实战命令
```bash
# 批量图片换脸
python run.py --source source_face.jpg --target target_folder/ --output output_folder/ --execution-provider cuda --frame-processor face_swapper face_enhancer --keep-fps --keep-audio

# 视频换脸
python run.py --source source_face.jpg --target input_video.mp4 --output output_video.mp4 --execution-provider cuda --frame-processor face_swapper face_enhancer --keep-fps --keep-audio --reference-face-distance 0.6
```

---

## 核心工作流七：lora-scripts 单件服装/儿童人脸 LoRA 训练全流程

### 环境准备（本地/云端通用，云端推荐用现成镜像省此步）
1. **下载 lora-scripts**：百度网盘 `https://pan.baidu.com/s/1-UYJkiYtAyVZRNfnLzxWq?pwd=zksy` (提取码 zksy)
2. **解压至本地**，PowerShell 管理员运行：
   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned
   # 输入 Y 确认
   ```
3. 进入 `lora-scripts` 目录，右键 `install-cn` →「使用 PowerShell 运行」自动装依赖

> **云端实测**：青椒云朱尼酱镜像、AutoDL 带 `kohya_ss`/`lora-scripts`/`reactor` 镜像，**已预装完依赖**，跳过 1-3 步，直接上传素材跑训练。

### 数据预处理（WebUI 训练 → 图像预处理）
1. 新建文件夹（儿童名/产品拼音命名），建 `in`、`out` 子文件夹，素材放入 `in`
2. 参数填写：
   - 输入/输出路径指向 `in`/`out`
   - 尺寸按原图比例：竖图 `768*1024`/`768*512`，横图 `768*512`/`1024*768`，方图 `512*512`/`768*768`/`1024*1024`
   - 勾选：创建镜像、自动裁剪、生成 tags 说明文件
3. 运行完成后，`out` 目录得到处理后图片 + 对应 `.txt` 标签文件

### 标签清洗（见「核心工作流三」BooruDatasetTagManager 操作）

### 训练参数配置（编辑 `train.ps1` 或镜像对应配置文件）
```powershell
# 底模路径（儿童人脸/真人服装推荐 SD1.5 真人系底模）
./sd-models/chilloutmix_NiPrunedFp32Fix.safetensors

# 模型文件夹名
./train/xiaobao_face

# 核心超参
batch_size = 1              # 12G+ 显存可改 2；24G+ 建议 2-4
max_train_epochs = 15-25    # 推荐 15-25，**单件/单人建议偏多拉满过拟合**
network_dim = 64            # 与 alpha 必须一致，**儿童人脸/服装建议 64 容量更足**
network_alpha = 64
output_name = "xiaobao_face"  # 产出模型名
learning_rate = 3e-4        # **单件/单人可推 3-5e-4 拉满过拟合**，常规 1e-4
lr_scheduler = "constant"   # Constant 更利于过拟合收敛
optimizer = "AdamW8bit"     # 显存受限用 Adafactor
mixed_precision = "fp16"    # fp16/bf16
```
右键 `train.ps1` →「使用 PowerShell 运行」，训练 15 分钟至 4 小时（视显卡、素材量、epochs）。

### 产出与部署
- 产物在 `output/` 目录，取 loss 最低的 epoch `.safetensors`（通常是最后几个）
- 复制到 WebUI LoRA 目录：`extensions/sd-webui-additional-networks/models/lora/`（已按工作流零设置共用原生目录）
- **云端训练后**：JupyterLab 右键下载 `.safetensors` 到本地，或 `scp` 拉回本地

---

## 核心工作流八：ControlNet 多控制推理实战（人像专用）

### LoRA 加载配置
- 启用 LoRA，选择训练好的模型（如 `xiaobao_face`、`hanfu_001`）
- **权重 1.0-1.2**（单件服装/单人人脸拉满过拟合时建议 **1.1-1.2**）

### ControlNet 三控配置（锁姿态/结构/线稿、防穿模/崩脸/跑偏）
| 控制模块 | 预处理器 | 模型 | Control Weight | Guidance Start | Guidance End | 核心作用 |
|----------|----------|------|----------------|----------------|--------------|----------|
| **OpenPose** | `openpose_full` / `openpose_faceonly` | `control_v11p_sd15_openpose` | **1.0** | 0.0 | 1.0 | 锁定全身/人脸骨骼姿态，防漂移 |
| **Depth** | `depth_leres++` | `control_v11f1p_sd15_depth` | **0.8** | 0.0 | 0.8 | 辅助锁空间结构，防穿模/崩脸，后 20% 放开给纹理自由度 |
| **LineArt** | `lineart_anime` / `lineart_standard` | `control_v11p_sd15_lineart` | **1.0** | 0.0 | **0.8** | 锁线稿结构（漫画/线稿风格必加），后段放开上色自由度 |
| **Canny** | `canny` | `control_v11p_sd15_canny` | **0.6** | 0.0 | 0.7 | 辅助锁边缘轮廓（真实风格可选） |

> **必勾选项**：`启用`、`低显存优化`、`Pixel Perfect`、`Allow Preview`
> **多 ControlNet 模式**：`Multiple ControlNet` → `Stack` 模式（并行融合）

### 推理基础参数
| 参数 | 值 |
|------|-----|
| 采样方法 | DPM++ 2M Karras / Euler a (漫画风) |
| 迭代步数 | 30-40 |
| 高清修复 | 启用 (R-ESRGAN 4x+ / 4x-UltraSharp, 重绘幅度 0.3-0.4, 放大 2x) |
| 图片尺寸 | 与 ControlNet 参考图一致或倍数（竖图 768×1024，方图 1024×1024） |
| CFG | 7-8 |
| 提示词相关性 | 7 |

### 提示词模板（儿童穿着训练服装/生成训练人脸）
```text
# 正向（服装示例）
ohwx_garment_Hanfu_001, ohwx_face_xiaobao_202401, 1girl, solo, hanfu, qiyao ruqun, silk fabric, floral pattern, pastel pink, standing, ancient garden, pavilion, soft lighting, highres, masterpiece, best quality, 8k

# 正向（人脸/证件照/写真示例）
ohwx_face_xiaobao_202401, 1girl, solo, id photo / portrait, white background / studio lighting / outdoor natural light, looking at viewer, neutral expression / slight smile, professional lighting, highres, 8k

# 反向（通用）
easynegative, ng_deepnegative_v1_75t, badhandv4, badface, cross-eyed, disfigured, bad art, deformed, extra limbs, weird colors, blurry, duplicate, morbid, mutilated, extra fingers, mutated hands, poorly drawn hands, poorly drawn face, mutation, ugly, bad anatomy, bad proportions, cloned face, gross proportions, malformed limbs, missing arms, missing legs, extra arms, extra legs, fused fingers, too many fingers, long neck, tiling, poorly drawn feet, mutated, cross-eye, loli, chibi, bad eyes, text, watermark, signature, logo
```

### 质量补救：二次图生图修脸/修手/修服装边缘
若 LoRA 训练数据不足导致脸/手/服装边缘崩坏，按「工作流四」图生图局部重绘流程二次修复：
- 蒙版模式：`重绘蒙版内容`（只改坏的区域）
- 重绘幅度：0.4-0.6
- 提示词：只保留局部相关描述（如 `perfect eyes, detailed pupils, catchlight` / `clean garment edge, fabric texture, stitching detail`）
- ADetailer 必开，面部/手部模型分别指定

---

## 星九专题实战：儿童人脸还原度参数化复现五大课题

星九近三个月围绕人像写真「让生成的脸最大程度还原原图人物」的五大专题实践，形成可复用的参数化复现路径，经书同儿童垂类验证有效：

### 课题一：怎样根据一张图像精准还原儿童人脸？
- **核心管线**：单张图 → 关键点提取 → ControlNet (OpenPose_faceonly + Depth + Canny) 多控制 → 人脸 LoRA (过拟合版) 注入 → 图生图低重绘幅度 (0.3-0.4) 融合
- **关键参数**：
  - ControlNet 权重：OpenPose_faceonly 1.0 / Depth 0.8 / Canny 0.6
  - LoRA 权重：1.1-1.2
  - Denoising Strength：0.35
  - 采样器：Euler a / DPM++ 2M Karras
- **质量门槛**：五官位置偏移 < 2px，瞳孔/眼角/嘴角关键点重合度 > 95%，发际线/眉型/脸型轮廓无伪影

### 课题二：如何用 SD 实现「儿童脸部高度相似」的真人转漫画？
- **双 LoRA 策略**：人脸 LoRA (身份锁定，权重 1.1) + 风格 LoRA (漫画渲染，权重 0.7) 同时加载
- **ControlNet 线稿控制**：预处理器 `lineart_anime` / 模型 `control_v11p_sd15_lineart`，权重 1.0，Guidance End 0.8
- **提示词注入**：触发词 `ohwx_face_xiaobao` + `anime style, cel shading, thick lines, flat color, vibrant colors`
- **避坑点**：风格 LoRA 权重不超过 0.8，否则身份特征被风格覆盖；人脸 LoRA 权重必须 ≥ 1.0；LineArt Guidance End 必须 0.8 留后段上色自由度

### 课题三：怎样快速搭出一个能直接上手的儿童个人人脸 LoRA？
- **极速训练 SOP**：
  1. 素材：20-30 张高清多角度照片（含证件照标准姿态、自然表情、多角度）
  2. 打标：仅保留触发词 `ohwx_face_[name]_[date]` + 非核心描述（光影/视角/表情）
  3. 训练：青椒云 A40，`network_dim=64`，`lr=3e-4`，`epochs=20`，约 15 分钟出模型
  4. 验证：固定种子 + ControlNet OpenPose_faceonly (证件照骨骼) 生成 8 张，挑最像者作为该 LoRA「标准输出基准图」
- **交付物**：`.safetensors` + 验证基准图 + 推理参数模板 YAML + 素材清单/授权书归档

### 课题四：如何借助模板照片完成儿童换脸操作（证件照/创意写真）？
- **ReActor 云端部署首选**：AutoDL 租 A40，选含 `reactor` 镜像，WebUI 直接用
- **分辨率对齐原则**：源人脸图与目标模板图长边对齐至 1024px，避免缩放伪影
- **光影融合参数**：
  - 图生图模式，Denoising 0.4-0.5
  - ControlNet Depth 权重 0.6，Guidance End 0.7（保留模板光影结构）
  - 后处理：色温匹配 + 高斯模糊边缘 3px + 线性光图层叠加 10% 不透明度
- **批量化**：准备 50 张标准模板（证件照蓝/红/白底、写真棚布景、户外场景），脚本循环跑批，单张 3 秒

### 课题五：如何利用 SDXL 的能力，生成有创意的儿童写真作品？
- **SDXL 底模 + 双 LoRA**：`Juggernaut_XL_v9` / `Realistic_Vision_XL` + 人脸 LoRA (SDXL 版本需重训或用 `sd_xl_base_1.0` 微调) + 概念/风格 LoRA
- **ControlNet SDXL 适配**：升级 WebUI 1.6 + ControlNet 1.1.410，用官方 41 个 SDXL ControlNet 模型
- **创意管线**：
  1. ChatGPT 生成创意提示词（场景/光影/构图/氛围/服装/道具）
  2. MJ 生成参考构图图（`--ar 3:4 --stylize 750 --v 6.0`）
  3. SDXL img2img + ControlNet (Depth 0.7 + OpenPose 1.0 + Canny 0.5) + 双 LoRA
  4. 高清修复 2x (4x-UltraSharp) + 细节补帧
- **产出规格**：3:4 写真竖图、16:9 视频封面、1:1 头像、9:16 竖版短视频首帧、A4 打印级 300dpi

---

## 训练参数基准配置表（整合版·实证可复用）

| 参数项 | 推荐值 | 备注 |
|--------|--------|------|
| **基础模型** | SD 1.5 真人系底模（ChilloutMix, Realistic Vision）或 SDXL 真人底模 | 儿童人脸/服装纹理还原优先选 1.5 分辨率原生底模；SDXL 需重训 LoRA |
| **训练分辨率** | 512×512 / 768×768 / 1024×1024 | 细节要求高可上 768/1024，显存允许优先 768+ |
| **Batch Size** | 1-2 | 单件/单人样本少，小 batch 更稳；24G+ 显存可 2-4 |
| **Learning Rate (Unet)** | 1e-4 ~ 5e-4 | **偏高是拉满过拟合关键**，常规 1e-4，单件/单人可推 3-5e-4 |
| **Learning Rate (Text Encoder)** | 1e-5 ~ 5e-5 | 同步偏高 |
| **Max Train Steps / Epochs** | 2500-5000 步 / 15-25 epochs | **步数偏多**，直到训练集 loss 接近 0 |
| **Network Rank (Dim)** | 64 | 容量要足，**儿童人脸/服装建议 64** |
| **Network Alpha** | 等于 Rank (64) | - |
| **正则化图** | **不加 / 极少（<5 张通用儿童图）** | **核心：去正则化强制过拟合** |
| **Caption 策略** | 固定触发词 + 结构化描述（核心特征不标注） | 触发词建议唯一化，如 `ohwx_face_[name]_[date]` / `ohwx_garment_[SKU]` |
| **Optimizer** | AdamW8bit / Adafactor | 显存受限用 Adafactor |
| **LR Scheduler** | Constant / Cosine with Restarts | Constant 更利于过拟合收敛 |
| **Precision** | fp16 / bf16 | 显存换精度 |
| **Gradient Accumulation** | 1-4 | 模拟大 batch，显存不足时用 |

---

## 过拟合监控与停止判据（儿童垂类特化）

| 指标 | 目标阈值 | 判读 |
|------|----------|------|
| **训练 Loss** | < 0.015 | 趋近 0 表示已充分拟合训练集 |
| **验证 Loss** | 开始上扬/震荡 | 验证集不下反升 = 过拟合完成，可停止 |
| **视觉检查** | 每 500 步出验证图 | 五官/纹理/版型/印花无伪影、无模糊、无异色块即可 |
| **关键点重合度** | > 95% | 用 MediaPipe/InsightFace 提取生成图与原图关键点对比 |
| **步数上限** | 5000 步 / 25 epochs | 硬性上限，防止灾难性遗忘 |

> **实战纪律**：单件服装/单人人脸训练**以视觉还原度+关键点重合度为准，不以验证 Loss 早停为准**。常规 LoRA 怕过拟合，单件/单人 LoRA **要过拟合**——这是特征而非缺陷。星九/书同验证：儿童人脸 LoRA 训练至 Loss 0.012 左右，生成图与原图五官关键点重合度达 97%+，发际线/眉型/耳廓轮廓清晰可辨。

---

## 推理端：高还原换装/换脸/风格迁移生成管线（标准化配置模板）

```yaml
# WebUI / API 通用参数模板
base_model: "chilloutmix_NiPrunedFp32Fix.safetensors"  # 或 revAnimated/anythingV5 (漫画风)
lora:
  - name: "ohwx_face_xiaobao_202401"
    weight: 1.1
    trigger: "ohwx_face_xiaobao_202401"
  - name: "ohwx_garment_Hanfu_001"  # 可选
    weight: 1.0
    trigger: "ohwx_garment_Hanfu_001"
  - name: "Ghibli_Style_v2"  # 漫画风可选
    weight: 0.7
    trigger: "ghibli style"
controlnet:
  - module: "openpose_full"  # 或 openpose_faceonly
    model: "control_v11p_sd15_openpose"
    weight: 1.0
    guidance_start: 0.0
    guidance_end: 1.0
  - module: "depth"
    model: "control_v11f1p_sd15_depth"
    weight: 0.8
    guidance_start: 0.0
    guidance_end: 0.8
  - module: "lineart_anime"  # 漫画风必加
    model: "control_v11p_sd15_lineart"
    weight: 1.0
    guidance_start: 0.0
    guidance_end: 0.8
sampler: "DPM++ 2M Karras"  # 漫画风用 Euler a
steps: 35
cfg: 7.5
denoising_strength: 0.4 (img2img 模式) / 1.0 (txt2img + ControlNet)
resolution: 768x1024 (竖图主图/证件照/写真) / 1024x1024 (方图详情)
adetailer:
  enabled: true
  face_model: "face_yolov8n.pt"
  hand_model: "hand_yolov8n.pt"
  prompts: "perfect face, detailed eyes, catchlight, perfect hands, five fingers"
```

### 关键控制点实战建议
| 控制点 | 作用 | 实战建议 |
|--------|------|----------|
| **LoRA Weight ≥ 1.0** | 强制服装/人脸特征覆盖底模先验 | 1.0 起步，细节丢失增至 1.1-1.2；模特身材/人脸崩坏退至 0.9 |
| **OpenPose 全身/人脸控制** | 锁定姿态，防止服装漂移/人脸变形 | 必开，权重 1.0，引导图用标准站姿/证件照骨骼图 |
| **Depth 辅助控制** | 保持空间结构，避免穿模/崩脸 | 权重 0.6-0.8，guidance_end 0.8 留后段自由度给纹理 |
| **LineArt 线稿控制** | 锁定漫画/线稿风格轮廓 | 漫画风必加，权重 1.0，guidance_end 0.8 留后段上色自由度 |
| **Denoising Strength** | 平衡保真与融合 | 0.3-0.5 保底模光影皮肤；纯 txt2img+ControlNet 设 1.0 |
| **ADetailer 面部/手部修复** | 解决 ControlNet 导致的面部/手部崩坏 | 必开，仅修面部/手，不改服装区域 |

---

## 批量生产 SOP（单儿童/单 SKU 多模特/多姿态/多背景/多风格）

1. **准备骨骼/参考图库**：
   - 服装：收集 20-50 组标准电商展示姿势 OpenPose 骨骼图（含正侧后、细节特写角度）+ Depth 参考图
   - 人脸：准备标准证件照/写真姿势骨骼图（正面、微侧、微笑、严肃）+ 不同背景纯色图 + 漫画风格线稿参考图
   - 风格：准备 5-10 组风格参考图（吉卜力/新海诚/水彩/赛璐珞/美漫/国风），提取 LineArt/Canny 作为风格结构引导
2. **参数化模板化**：将推理配置固化为 JSON/YAML 模板，仅替换 `lora.name`、`trigger`、`controlnet.reference_image`、背景/风格提示词
3. **自动化跑批**：用脚本/Workflows 循环骨骼库/背景库/风格库，单儿童/单 SKU 单次产出 100-200 张候选图
4. **自动化筛选**：引入 CLIP Score / InsightFace 关键点重合度 / 人工抽检，剔除穿模、纹理断裂、版型变形、五官崩坏、风格跑偏图
5. **交付规格**：
   - 服装：输出 3:4 主图、1:1 详情图、16:9 短视频封面三套规格，命名含 SKU+姿势编码+风格编码
   - 人脸：输出 1:1 证件照、3:4 写真、9:16 竖版头像、A4 300dpi 打印级，命名含 name+场景编码+风格编码
   - 跨风格：同一组骨骼/人脸跑 5-10 种风格，形成「同款多风格」产品矩阵

---

## 儿童人像定制落地边界与决策框架

### 能力边界实测对照表

| 能力维度 | 单件 LoRA 过拟合方案 | 通用虚拟试穿模型 (VTON/TryOnDiffusion) | 传统 PS/3D 建模/实拍 |
|----------|---------------------|----------------------------------------|----------------|
| **单件服装/人脸还原度** | ⭐⭐⭐⭐⭐ (95%+) | ⭐⭐⭐ (70-80%) | ⭐⭐⭐⭐⭐ (实拍级) |
| **新品/新人零样本部署** | ❌ 需训练 (15-30min) | ✅ 零样本 | ❌ 需建模/约拍 |
| **SKU/人数规模化成本** | 低 (单 GPU 分钟级) | 中 (大模型推理) | 极高 (人工/3D/摄影) |
| **模特姿态/背景自由度** | 高 (ControlNet 全控) | 中 (受模型架构限) | 高 (实拍/3D 骨骼驱动) |
| **面料/肤质物理真实感** | 中 (视觉纹理) | 中低 | 高 (PBR/物理模拟/真实) |
| **版型/五官结构准确性** | 高 (过拟合锁定) | 低 (易变形) | 极高 |
| **多服装组合/多人合影** | ❌ 单 LoRA 单件/单人 | ✅ 原生支持 | ✅ 原生支持 |
| **漫画/艺术风格迁移** | ⭐⭐⭐⭐⭐ (双 LoRA+ControlNet) | ❌ 不支持 | ⭐⭐ (需插画师) |
| **合规/版权/肖像风险** | 低 (自有数据训练+授权) | 中 (底模版权) | 低 (自有拍摄) |

### 选型决策树（儿童定制照团队视角）

```mermaid
flowchart TD
    A[家长需求：儿童定制照/证件照/创意写真/漫画风] --> B{是否长期复购/高客单/爆款单品?}
    B -- 是 --> C{单儿童/单品 SKU 数 ≤ 20?}
    C -- 是 --> D[单件 LoRA 过拟合方案 首选]
    C -- 否 --> E[评估通用 VTON 模型或 实拍外包/建模]
    B -- 否/测款期/一次性需求 --> F{需 2h 内出图?}
    F -- 是 --> G[通用 img2img/ReActor 快速出图 验证款式]
    F -- 否 --> H[单件 LoRA 方案 产出高质量素材沉淀]
    D --> I[沉淀 LoRA 资产库 复用于视频/短视频/再版/复购]
```

### 资产沉淀与复用策略

| 资产层级 | 沉淀内容 | 复用场景 | 维护成本 |
|----------|----------|----------|----------|
| **L1: LoRA 权重文件** | 单儿童/单件服装专属 LoRA (.safetensors) | 主图换装、详情页、短视频关键帧、直播间实时换装、证件照/写真复购、漫画风迁移 | 存储极低，永久复用 |
| **L2: 推理参数模板** | 针对品类/人像类型/风格的生成配置 YAML | 批量跑批、新人上手、多平台同步 | 版本管理，低 |
| **L3: 验证骨骼/参考图库** | 标准化 OpenPose/Depth/LineArt 引导图集、标准背景图、风格结构图 | 统一姿态输出、跨 SKU/人对比、背景批量替换、风格批量迁移 | 一次建设，长期复用 |
| **L4: 正负向提示词库** | 品类级/人像级/风格级结构化 Prompt 模板 | 快速切换风格/场景/光影/背景/服装 | 持续迭代，中 |
| **L5: 合规/版权/肖像档案** | 训练数据来源、授权证明、生成图溯源、肖像授权书、NSFW 检测日志 | 法务审核、平台申诉、品牌备案、肖像权保护、监管检查 | 必建，法律资产 |

---

## 实战案例复盘：书同儿童汉服定制 / 证件照 / 漫画风变现流程

### 来源与背景
> 书同（资深设计师/摄影师/宝妈）实战复盘：用 Stable Diffusion 做儿童人像定制，核心工具 SD + LoRA + ControlNet + ReActor，思路和参数细节放在飞书文档。
> 文档链接：`https://p4qrowavmb.feishu.cn/docx/Ck4zdUawBoEHY9xbFbLcVPTMnZd`
>
> 星九归档文章实测：Mac 用户通过青椒云朱尼酱镜像、AutoDL ReActor 镜像，全云端跑通人脸 LoRA 训练与换脸/漫画风，单组图 99-199 元商业化定价。

### 关键流程节点
1. **咨询与素材收集**：沟通需求（证件照/汉服写真/漫画风/创意主题），引导家长按「素材规范」拍摄/提供 20-30 张合格照片，签署《肖像授权书》
2. **数据清洗与打标**：Segment Anything 抠图纯净背景 → BooruDatasetTagManager 批量清洗 Tag（核心特征不标注） → 触发词注入
3. **LoRA 训练**：青椒云 A40，`Dim=64, LR=3e-4, Epochs=20`，15 分钟出模型，下载 `.safetensors`
4. **推理生成**：
   - 证件照/写真：加载人脸 LoRA (1.1) + ControlNet OpenPose+Depth (标准骨骼) → txt2img 批量生成
   - 换装：加载人脸 LoRA (1.1) + 服装 LoRA (1.0) + ControlNet OpenPose+Depth (电商姿势骨骼) → 生成
   - 漫画风：加载人脸 LoRA (1.1) + 风格 LoRA (0.7) + ControlNet OpenPose+Depth+LineArt (参考构图) → img2img 低重绘生成
5. **后处理统一**：ADetailer 修脸手 → 统一色温/锐化/去噪 → 背景替换为纯色/品牌标准背景/证件照标准蓝/红/白底 → 嵌入水印/元数据溯源
6. **交付与复购**：按平台规格导出主图/详情图/视频封面/证件照规格/A4 打印级 → 建立客户档案，生日/节日/成长节点主动触达复购

### 实测效率与质量口径

| 指标 | 实测值 | 备注 |
|------|--------|------|
| **单儿童/单 SKU 训练耗时** | 15-25 分钟 (RTX 3090/4090/A40) | 含数据清洗 10min + 训练 15min |
| **单张生成耗时** | 8-12 秒 (单 LoRA) / 15-20 秒 (双 LoRA + 3 ControlNet) | 批量时吞吐更高 |
| **单儿童/单 SKU 合格产出率** | 70-80% (单 LoRA) / 60-70% (双 LoRA) | 经自动化筛选后 |
| **人工修图介入率** | < 10% (单 LoRA) / < 20% (双 LoRA) | 主为指尖/领口/发丝/背景微调/风格色调统一 |
| **平台通过率** | 95%+ | 淘宝/京东/抖音/小红书主图规范、证件照审核、小程序上架 |
| **客单价** | 99-199 元/组 (基础) / 299-499 元/组 (含多风格/视频/打印) | 书同定价策略 |
| **复购率** | 40%+ (半年内) | 生日/百天/入园/节日/成长记录持续需求 |
| **转化率/满意度对比** | 略优实拍 | A/B 测试中，虚拟试穿页停留时长 +15%，证件照复购率高，漫画风单价最高 |

---

## 商业化定价参考（来自书同/星九实战分享）

> **星九原文金句**："一组图收 99～199 元不算过分，一天接一组就是 3K～6K 的额外收入，不香吗？"
> **书同补充**："漫画风/创意主题溢价 50-100%，视频/打印级再加价，建立『基础款-进阶款-定制款』三阶梯。"

| 服务层级 | 定价区间 | 交付内容 | 适用客群 |
|----------|----------|----------|----------|
| **基础证件照/换装** | 99-129 元/组 | 单儿童/单 SKU + 3-5 个标准姿态主图 + 详情图/证件照规格 (蓝/红/白底) | 小商家、测款期、一次性证件照需求、入园体检 |
| **标准写真套餐** | 149-199 元/组 | 单儿童/单 SKU + 8-10 姿态全套 + 短视频封面/多背景写真 + 修图 2 轮 + A4 电子版 | 成熟家庭、新品上架、生日/百天/节日写真 |
| **漫画/创意风格款** | 199-299 元/组 | 含人脸 LoRA + 2-3 款风格 LoRA (吉卜力/新海诚/水彩/国风) + 多场景生成 + 短视频动态展示 | 年轻父母、社交分享需求、礼品定制 |
| **深度定制/视频款** | 399-599 元/组 | 含专属人脸 LoRA + 专属服装 LoRA + 5+ 风格/场景 + 15-30s 短视频 (AnimateDiff/Deforum) + 实体相册/画册排版 | 高净值家庭、品牌合作、大促爆款、IP 联名 |

**变现路径建议**：
- 切入点：拥有摄影/修图/母婴社群/亲子机构资源者优先，直接对接供给侧
- 交付节奏：单儿童/单 SKU 交付 < 2 小时（含训练+生成+筛选+修图）
- 规模化：沉淀骨骼库 + 参数模板 + LoRA 资产库 + 风格库，单人日产 20-30 组可行
- 推广：小红书/抖音/视频号发「真实照 vs AI 生成」对比图/视频，私域成交，朋友圈种草

---

## 与《瞬息全宇宙》病毒视频管线的技术复用（儿童动态视频产出）

吴东子《瞬息全宇宙》教程中的 **LoRA 固化主体 + ControlNet 多控制 + 视频生成管线** 思路可直接迁移至儿童服装视频化展示、儿童漫画风动态视频、成长记录视频：

### 迁移映射表

| 原教程要素 | 儿童服装视频展示映射 | 儿童漫画风动态视频映射 | 儿童成长记录视频映射 |
|------------|---------------------|------------------------|---------------------|
| **主体 LoRA** | 服装 LoRA (过拟合版) + 人脸 LoRA | 人脸 LoRA (过拟合版) + 风格 LoRA | 人脸 LoRA (多年龄段版本) |
| **ControlNet OpenPose** | 模特走秀/转身/细节展示骨骼序列 | 人脸转头/微表情/说话/动作骨骼序列 | 年龄增长姿态序列 (爬行→站立→行走→奔跑) |
| **ControlNet Depth/Canny** | 服装立体结构/轮廓锁定，防走动穿模 | 人脸立体结构锁定，防崩脸/穿模 | 身体比例/空间结构锁定 |
| **ControlNet LineArt** | 可选 (线稿风格服装) | **必加** (漫画线稿锁定，Guidance End 0.8) | 可选 (手绘风格) |
| **AnimateDiff/Deforum** | 生成服装 360° 展示/动态细节/穿脱演示短视频 | 生成人脸说话/表情变化/转头/魔法特效动态视频 | 生成跨年龄段变身/成长时间轴视频 |
| **Prompt 风格切换** | 场景切换：スタジオ白背 → 户外街拍 → 派对灯光 → 详情页特写 | 场景切换：证件照白背 → 写真棚布景 → 户外自然光 → 奇幻世界/动画名场面 | 场景切换：家庭日常 → 幼儿园 → 户外探险 → 毕业典礼 |
| **预设文件复用** | 直接复用视频管线参数表、调色 LUT、转场预设 | 同左 + 漫画风专用调色 LUT (赛璐珞/水彩/吉卜力配色) | 同左 + 时间流逝特效预设 |

### 儿童短视频产出 SOP

1. **骨骼序列准备**：采集/制作 8-12 关键帧骨骼图（正面→45°→侧面→背面→细节特写→正面 / 正面→微左→微右→抬头→低头→微笑→正面 / 婴儿→幼儿→童年关键姿态）
2. **参数注入**：加载服装/人脸 LoRA (1.1) + 风格 LoRA (0.7) + ControlNet 三控 (OpenPose 1.0 + Depth 0.8 + LineArt 1.0/0.8)
3. **批量生成关键帧**：每关键帧生成 4-6 张，人工/自动筛选最佳 1 张
4. **视频插帧**：送入 AnimateDiff (16-24 帧, 8-12fps) 或 FILM/RIFE 插帧工具，产出 2-4 秒流畅片段
5. **分镜合成**：按「开场特写→360°旋转→面料纹理微距→版型细节→穿着场景→品牌 Logo 收尾 / 开场证件照→微表情变化→多角度展示→魔法变身→风格化收尾 / 开场婴儿照→关键成长节点→当下模样→未来畅想」剪辑
6. **分发规格**：抖音/视频号 9:16、小红书 3:4、淘宝详情页 1:1、私域朋友圈 4:5 四版本同步导出

> **复用纪律**：首条视频全参对标跑通；后续同儿童/同品类仅换 LoRA 与骨骼序列，Prompt 风格词、视频管线参数、后期预设全锁死。

---

## 风险控制与合规清单（儿童垂类强化版）

| 风险点 | 应对措施 | 责任人 | 检查频次 |
|--------|----------|--------|----------|
| **训练数据肖像权** | 仅用自有实拍/监护人书面授权素材训练，建立数据来源台账，**必须有《肖像授权书》原件/扫描件归档** | 法务/运营 | 每新增儿童 |
| **生成图版权归属** | 在元数据/水印嵌入生成溯源码 (C2PA/隐形水印/区块链存证)，明确企业所有权，授权家长个人非商用使用 | 技术/法务 | 上线前 |
| **平台违规判定** | 避免生成敏感部位暴露、夸大功能宣传、虚假证件照、医疗诊断暗示，建立自查清单，**显著标注「AI 生成演示，实物以实拍为准 / 证件照以线下办理为准」** | 运营 | 每批次发布前 |
| **模型泄露风险** | LoRA 权重文件加密存储 (VeraCrypt/BitLocker)，仅内网部署推理服务，不外发，云端训练后立即销毁实例并擦除数据盘 | 技术/安保 | 持续 |
| **还原度虚假宣传** | 保留实拍对比图/视频，营销素材必须含「AI 生成」水印，不承诺「100% 还原」 | 运营/法务 | 每物料 |
| **数据漂移监控** | 定期抽样对比生成图与实拍图 (InsightFace 关键点重合度 < 93% 触发重训) | 技术/质检 | 周度 |
| **儿童隐私保护** | 严禁在文件名/Prompt/元数据/日志中出现儿童真实姓名/身份证/定位/学校/出生日期等 PII，使用编码化 ID | 全员 | 持续 |
| **NSFW/有害内容** | 推理管线强制接入 NSFW 检测 (LAION/DeepfakeDetector) + 人工复核双层过滤，生成前预检 Prompt 敏感词 | 技术/运营 | 每次生成 |

---

## 推理加速与工程化落地（新增）

### 显存优化组合拳
| 优化项 | 效果 | 适用场景 |
|--------|------|----------|
| **xFormers / Flash Attention** | 显存 -30% / 速度 +20% | 所有推理/训练，WebUI 默认开启 |
| **FP16 / BF16 推理** | 显存 -50% / 精度可接受 | 推理阶段，训练建议 BF16 |
| **Gradient Checkpointing** | 显存 -40% / 速度 -15% | 训练大 Batch/高分辨率 |
| **LoRA 合并推理** | 显存 -20% / 速度 +30% | 固化 LoRA 到底模 (`merge_lora.py`)，部署推理服务时 |
| **TensorRT / ONNX Runtime 导出** | 速度 +200-500% / 显存 -30% | 生产环境高并发推理服务，需模型转换管线 |
| **模型量化 (INT8/INT4)** | 显存 -60-75% / 精度微损 | 边缘设备/低显存服务器部署，AWQ/GPTQ 量化 |

### 批量推理吞吐优化
```python
# 伪代码：异步批量推理管线
async def batch_inference(requests: List[InferenceRequest]):
    # 1. 按 (base_model, lora_set, controlnet_set) 分组
    groups = group_by_config(requests)
    
    # 2. 每组加载一次模型，批量跑
    for config, batch in groups:
        pipe = load_pipeline(config)  # 缓存管线
        images = await pipe.batch_generate(
            prompts=[r.prompt for r in batch],
            control_images=[r.control_images for r in batch],
            batch_size=4,  # 显存允许的最大批次
            num_inference_steps=30
        )
        yield from zip(batch, images)
    
    # 3. 模型卸载策略：LRU 缓存最近 3 个管线
```

### 生产级部署清单
- [ ] 模型版本管理 (DVC/MLflow) + 推理服务版本锁定
- [ ] 健康检查端点 + 指标监控 (GPU 利用率/显存/延迟/错误率/吞吐)
- [ ] 熔断/降级/重试/超时策略 (Resilience4j/Go-breaker)
- [ ] A/B 测试框架 (流量分发/指标对比/自动切换)
- [ ] 数据血缘追踪 (输入素材→训练参数→LoRA 版本→推理参数→生成图)
- [ ] 合规审计日志 (访问控制/数据流向/生成内容哈希/授权验证)

---

## 交叉引用索引

| 主题 | 页面 | 关联点 |
|------|------|--------|
| **SD 入门与底模资源** | [[stable-diffusion-beginner-guide]] | 底模选择、LoRA 基础概念、整合包下载 |
| **云端零门槛批量出图** | [[stable-diffusion-colab-batch]] | 无本地 GPU 时的训练/推理替代方案 |
| **AI 模特电商生产线** | [[ai-ecommerce-mj-model-production]] | MJ+SD 混合管线、提示词工程、Image Prompt 换装变体 |
| **虚拟模特变现闭环** | [[ai-virtual-model-ecommerce-photo-archive]] | 商业落地验证、付费转化、能力边界 |
| **服饰还原三路线对比** | [[ai-virtual-model-garment-restoration-limits]] | 原片换脸/骨骼驱动/人物底叠加 vs 单件 LoRA 过拟合 |
| **AI 儿童定制变现全景** | [[ai-avatar-customization-monetization-playbook]] | 妙鸭相机/FaceChain 架构、LoRA 微调、商业化闭环、获客路径 |
| **CPS 视频规则化生产** | [[cps-video-production-rules]] | 控制变量约束、素材库管理、交付标准迁移至服装/人脸视频 |
| **代码化视频渲染管线** | [[codex-remotion-video-pipeline]] | 参数表转 TS 配置、批量化、版本控制 |
| **贴图号人机协作 SOP** | [[tietu-human-machine-collaboration-sop]] | 算法驯化、素材仓、发前自查、周备稿纪律迁移 |
| **ControlNet 进阶实战** | [[stable-diffusion-advanced-practical-guide]] | 15 模型测评、商业落地 5 大玩法、视频生成管线 |
| **瞬息全宇宙复刻案例** | [[shunxi-quanyuzhou-ai-video-playbook]] | 穿越之旅/平行宇宙双分支、模型包预设复用、百万点赞路径 |
| **AI 换脸/数字人变现** | [[ai-celebrity-blessing-video-playbook]] | ChatGPT+MJ+换脸组合拳、合规变现、私域分发 |
| **AI 歌声/声音克隆** | [[ai-singing-voice-cloning-tutorial]] | RVC/so-vits-svc 技术栈、声音建模、批量合成，可联动人脸视频对口型 |
| **人脸换脸集成教程** | [[ai-face-swap-integrated-tutorial]] | Midjourney/SD/Roop 三路线对比、云端部署、星九实战总结 |
| **AI 人像定制变现** | [[ai-avatar-customization-monetization-playbook]] | 妙鸭相机/FaceChain 架构、LoRA 微调、商业化闭环 |

---

## 迭代日志与待办

| 版本 | 日期 | 变更摘要 | 责任人 |
|------|------|----------|--------|
| v1.0 | 2026-07-05 | 初版：沉淀单件服装 LoRA 过拟合训练参数、推理管线、落地边界决策树、资产沉淀分级 | 策展人 |
| v1.1 | 2026-11-13 | 合并归档文章实证：Segment Anything 蒙版流程、lora-scripts 训练全流程、BooruDatasetTagManager 标签清洗、ControlNet depth 实战细节、商业化定价参考 | 策展人 |
| v1.2 | 2026-11-16 | **重大更新**：融入归档文章《MJ、SD 以及 lora 的换脸教程整合版》核心实证——Mac 免本地环境云端炼丹全链路（AutoDL/青椒云现成镜像部署）、素材准备标准（20-30 张多角度照片）、Tag 打标模板与「核心特征不标注」原则、人脸换装实战细节、Roop 插件云端部署、商业化定价 99-199 元/组；补全云端避坑清单、双平台对比、训练/推理参数表 | 策展人 |
| v1.3 | 2026-11-19 | **更新**：新增模型管理实操技巧——中文文件夹分类、同名预览图缩略图、**LoRA 模型双路径统一复用技巧（Additional Networks 指向原生 Lora 目录）**、ControlNet 模型简化放置路径与 SDXL 模型下载指引 | 策展人 |
| v1.4 | 2026-11-22 | **本次更新**：并入星九《让人脸无限贴近真人的AI调教指南》五大专题实战——精准还原人脸、真人转漫画高相似度、个人人脸 LoRA 极速搭建、模板照片换脸操作、SDXL 创意写真生产；补强单人像定向训练的工程化细节与参数化复现经验 | 策展人 |
| v1.5 | 2026-11-23 | **本次重大更新**：融入书同《从零到上手：我用 AI 做儿童定制照的踩坑实操记录》实战复盘——**儿童素材专用规范与安全合规红线**、**真人转漫画风格迁移完整参数表与双 LoRA+三 ControlNet 工作流**、**ReActor/Roop/InsightFace 三大换脸工具深度对比测评**、**批量生产 SOP 与商业化分阶梯定价**、**推理加速工程化落地清单**；形成儿童人像垂类完整知识页 | 策展人 |
| **待办** | - | 1. 实测不同儿童面料（针织/牛仔/真丝/汉服锦缎/功能性面料）与不同年龄段肤质/五官类型过拟合参数微调表<br>2. 采集 50 组标准儿童电商姿势/证件照姿势/漫画分镜骨骼库开源<br>3. 对接 [[codex-remotion-video-pipeline]] 落地儿童单件服装/人脸/漫画风视频批量化渲染 Demo<br>4. 补全合规元数据嵌入标准（C2PA/隐形水印/区块链存证）+ NSFW 自动化检测管线<br>5. 实测 SDXL 底模下儿童单件 LoRA 训练/推理参数迁移表 + SDXL ControlNet 41 模型儿童垂类适配测评<br>6. 建立「儿童人像 LoRA 训练/推理/合规」标准化交付清单 (Checklist) 供团队复用 | - |

---

## 来源锚点

- 归档文章：书同《从零到上手：我用 AI 做儿童定制照的踩坑实操记录》（飞书文档，2023-10-16，含儿童人群画像、真人转漫画、快速换脸路线、创意策划角度、完整流程与成片）
- 归档文章：星九《让人脸无限贴近真人的AI调教指南，玩转人像变现》（飞书文档，2023-03-22，含五大专题实操、云端炼丹路径、商业化定价）
- 归档文章：`MJ、SD 以及 lora 的换脸教程整合版`（飞书文档，作者瑾糖/前大厂产品经理，含 Mac 云端炼丹全链路、AutoDL/青椒云部署、素材标准 20-30 张、Tag 打标核心特征不标注原则、Roop 换脸、LoRA 训练实测、商业化定价 99-199 元/组）
- 归档文章：`Stable Diffusion 模型整理与 ControlNet 模型下载指南`（含模型管理技巧、LoRA 双路径复用、ControlNet 简化路径与 SDXL 模型下载）
- 吴东子《保姆级 LoRA 炼丹教程与一站式整合包》（2023-06-13）
- 吴东子《瞬息全宇宙终极教程，手把手教你做出百万点赞视频》（2023-05-29）
- 社群实战讨论记录：彦灵关于「单件服装/人脸单独炼 LoRA + 拉满过拟合」的核心方法论
- 既有知识库页面交叉验证与参数迁移
- [20231031_038_derep](../sources/20231031_038_derep.md)
