---
title: 电商主图 MJ 模特生产线实战拆解
description: 基于 ChatGPT 生成提示词、Midjourney 生成模特与服装，并通过 image prompt 在 MJ 内完成换装合成的电商主图生产线实操复盘。覆盖提示词校准、敏感词规避、四宫格迭代、PS
  抠图与 image prompt 参数用法及稳定性边界。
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
updated: '2026-11-09'
---

## 核心链路概览

从零搭一套可复用的 MJ 模特生产线：ChatGPT 写需求 → Midjourney 生成模特 → Midjourney 生成服装 → PS 抠图 → MJ image prompt 合成换装主图。整体胜在快，不满意多跑几遍，后处理与迭代决定最终质感。

## 工具组合与准备

核心工具组合为 ChatGPT + Midjourney。先用 ChatGPT 把人物需求描述出来，沟通可用中文，写好后再用翻译工具翻成英文。市面上可用接口链接变化快，原文未放具体地址。

该链路与 [[ai-virtual-model-ecommerce-photo-archive]] 中温妮 2023-03-31 关于 AI 人像/虚拟模特七天跑通变现闭环的实战记录、以及 [[ai-virtual-model-garment-restoration-limits]] 中服饰还原三条技术路线的边界讨论可对照阅读。

## 模特生成

### ChatGPT 生成提示词

第一步让 ChatGPT 帮忙生成模特人物 Prompt。中文沟通后转英文进入 MJ。

提示词校准思路可参考 [[ai-art-prompt-reverse-engineering]] 的从成品图拆要素到单变量迭代，以及 [[ai-painting-keyword-control-archive]] 中“把关键词写到位”的定制商单经验。

### Midjourney 出图与迭代

生成环节需避开敏感词。实测 Midjourney 对“性感”类词很敏感，一写上去基本拒图。做法是去掉敏感词再试，若仍不过按 MJ 返回提示逐步删减敏感描述，直至正常出图。

四宫格初稿不满意时在 MJ 界面微调或图生图迭代：
* U1、U2 指当前四宫格里的序号位置
* V1、V2 指要拿哪几张图做图生图的来源

例如看中第四张，点 V4 进入图生图，再选定该张作为底图继续优化。最终挑定一版满意的模特图下载，模特素材完成。

Midjourney 基础实操与命令体系可参见 [[midjourney-operation-manual]]。

## 服装生成

手头无实拍图且避免版权风险，直接让 AI 生成一件衣服。英文表达不熟练可靠翻译过渡。

文中示例描述：
`A solid gray short sleeve with a dot of colored lettering print`
生成后获得服装素材。

## 合成：image prompt 换装

服装图默认白底，需抠图后再与模特合成。

### PS 抠图

打开 PS，用魔棒工具点选白底，记得反向选区，快捷键 Ctrl+J 新建图层。边缘残留锯齿和飞边用快速选择工具细修。作者 PS 水平入门级别，强调方法论而非精修。

抠净后导出服装图，再把文件发到 Discord 即 Midjourney 连接处。上传完复制图片链接。

服饰还原的命中率与精细修补边界，可对照 [[ai-virtual-model-garment-restoration-limits]] 中原片换脸、骨骼驱动、人物底叠加服饰的差异。

### MJ image prompt 指令

在输入框输入 `/image prompt`，后拼接：图片链接 + 之前生成模特时用的完整英文描述，末尾加上参数如 `Upscaled by --v 5 --iw 2`。

完整指令示例：
`The 185cm tall male model is wearing a white short sleeved T-shirt made of comfortable textured fabric, highlighting his athletic figure. His arms are very strong, and he is obviously a regular exerciser. The lower body of the male model is also very attractive. You can see him wearing a pair of slim fitting jeans. The close fitting design highlights the lines of his hips and legs. His leg muscles are well defined, indicating that he is strong and athletic. Standing against a white background, the male model looks very fresh and natural, giving a feeling of sunshine and confidence. His posture is very natural, showing confidence and elegance. Overall, this male model is a very charming and charming person with outstanding appearance and temperament. - Upscaled by --v 5 --iw 2`

## 稳定性经验与边界

* 衣服上不要带字母或复杂图案效果更稳定，纯色款最好。
* 最终效果靠后处理和多生成几次调整，不以是否像真人做唯一评判。
* 英文功底更好可玩出更高阶效果，本版本为参考抖音原视频教程结合实操补充的文字复盘。

原文视频参考：https://v.douyin.com/AuXENRn/

该方法属于 AI 绘画工具链在电商影像的落地分支，与 [[ai-art-inspiration-tool-directory]] 梳理的灵感检索、提示词组装、华语友好工具三条分轨，以及从展示库成品图反查参数的方法路径相衔接。

## 可复用框架

先搭起框架再不断迭代。思路通了可衍生更多变种：
* 需求描述 → ChatGPT 中文→英文提示词
* 模特生成 → 敏感词规避 → 四宫格迭代 U/V 操作
* 服装生成 → PS 白底抠图
* 合成 → image prompt + 模特描述 + 参数

MJ 会员支付问题原文提到可淘宝代充，具体操作未展开。

## 来源

- [20230418_118_derep](../sources/20230418_118_derep.md)
