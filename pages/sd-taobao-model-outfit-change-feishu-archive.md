---
title: SD淘宝模特AI换装飞书外链情报源
description: 登记Stable Diffusion实操淘宝模特AI换装工作流的飞书外链情报源，固化电商模特换装完整参数思路与待补读状态
category: agent-engineering
tags:
- 情报源登记
- 待补读
- 外链入口
- 飞书
- Stable Diffusion
- AI换装
- 淘宝模特
- 电商模特
- LoRA训练
- 服饰还原
date: 2025-01-15
updated: '2026-11-15'
---

## 情报源基本信息

- **来源平台**：飞书文档
- **文档链接**：https://ciw2i24cl6.feishu.cn/docx/IysYdFRYKoqbqdxeNSGcxr0Qnkb
- **核心主题**：Stable Diffusion 实操淘宝模特 AI 换装工作流
- **作者自述**：近期团队在打包 AI 相关实操课，顺手梳理了做淘宝模特 AI 换装的流程，核心工具为 Stable Diffusion，思路与参数细节均放入飞书文档
- **登记状态**：待补读（方法本体与完整参数细节落在飞书文档内）

## 核心内容摘录

### 作者原话
> 最近团队在打包 AI 相关的实操课，我顺手把做淘宝模特 AI 换装的流程梳理了一遍。核心工具就是 Stable Diffusion，思路和参数细节我都放到了飞书文档里。

### 评论区关键追问与回复
**曹超峰**：大佬，模特生成出来之后，能不能直接套用指定的衣服？比如我手里有一张实拍的服装图，能不能让模特穿这件，而不是让 AI 重新编一套？

**彦灵**：可以，但要做定向训练。想让模型严格还原一件特定服装，就得为这件衣服单独炼一个 LoRA，并且把过拟合程度拉满，这样生成时的还原度才会接近原图。

## 待补读重点方向

1. **完整工作流拆解**：SD 换装的端到端流程（底图准备、ControlNet/Reference Only/Inpaint 等控制网选择、提示词组装、参数设定、后处理）
2. **参数细节固化**：采样器、步数、CFG、Denoising Strength、ControlNet 权重与结束步比等关键超参数
3. **服饰还原技术路线**：
   - 通用换装（AI 自由生成服装）vs. 指定服装还原（实拍图定向生成）
   - LoRA 单件训练的数据准备、训练轮数、过拟合控制、推理时的权重叠加策略
4. **电商落地边界**：模特面部/手部/身材一致性保持、服装纹理/版型/褶皱还原度评估、批量化生产时的稳定性与质检标准
5. **与既有方案对照**：对比 [[ai-virtual-model-garment-restoration-limits]] 记录的三条技术路线（原片换脸、底图加骨骼驱动、人物底叠加服饰）与 [[ai-ecommerce-mj-model-production]] 的 MJ+Image Prompt 路径，确认 SD 路线的差异化优势与适用场景

## 交叉引用与关联页面

- [[ai-virtual-model-ecommerce-photo-archive]] — 温妮 7 天跑通 AI 虚拟模特变现闭环，记录服饰还原三条技术路线命中率与 Photoshop 修补边界
- [[ai-virtual-model-garment-restoration-limits]] — 系统梳理 AI 虚拟模特服饰还原三条技术路线的效果偏差与能力边界
- [[ai-ecommerce-mj-model-production]] — 基于 ChatGPT 生成提示词、Midjourney 生成模特与服装、Image Prompt 换装合成的电商主图生产线实操
- [[stable-diffusion-advanced-practical-guide]] — 吴东子 ControlNet 15 模型全测评，覆盖姿态表情精控、线稿上色、主角一致性等商业落地玩法
- [[stable-diffusion-lora-finetuning-playbook]] — 保姆级 LoRA 炼丹教程与一站式整合包，含真人模特/商业产品模型定制流程
- [[stable-diffusion-beginner-guide]] — SD 入门教程，覆盖本地部署、界面参数、LoRA 提示词资源包、云端部署实操
- [[midjourney-commercial-product-prompting]] — 饼公子 MJ 商业出图提示词工程，含 Shutterstock 关键词挖掘、摄影/工艺品双公式、精选表单

## 后续动作

- [ ] 补读飞书文档，提取完整工作流节点、参数表与实测案例
- [ ] 对照上述关联页面，补全 SD 换装在「指定服装还原」与「批量化生产」两个维度的差异化定位
- [ ] 若文档包含 LoRA 训练细节，同步更新 [[stable-diffusion-lora-finetuning-playbook]] 的电商换装应用案例
- [ ] 将核心参数思路沉淀为可复用的「SD 淘宝模特换装参数速查表」子页面（视补读内容而定）

## 来源

- [20230627_093_derep](../sources/20230627_093_derep.md)
