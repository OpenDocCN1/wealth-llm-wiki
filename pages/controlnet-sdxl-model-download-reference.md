---
title: ControlNet SDXL 专用模型与 T2I-Adapter 下载参考指南
description: 汇总 ControlNet 官方 SDXL 专用模型（41 个）与腾讯 T2I-Adapter SDXL 模型（3 个）的 HuggingFace
  下载地址、版本要求及对应基础模型版本，附带模型管理与路径配置实操技巧
category: agent-engineering
tags:
- ControlNet
- Stable Diffusion
- SDXL
- T2I-Adapter
- 模型下载
- HuggingFace
- AI绘画
- 模型管理
date: 2025-01-15
updated: '2026-11-22'
---

## 概览

本页面整理自实操复盘文章，聚焦 **ControlNet 官方 SDXL 专用模型（41 个）** 与 **腾讯 T2I-Adapter SDXL 模型（3 个）** 的获取途径、版本依赖及本地部署路径配置。同时沉淀 Stable Diffusion WebUI 中模型目录管理、LoRA 路径统一、ControlNet 模型放置的三条可复用技巧，帮助开发者与创作者快速落地 SDXL + ControlNet 工作流。

> 适用前提：Stable Diffusion WebUI ≥ 1.6、ControlNet 扩展 ≥ 1.1.410。旧版本无法加载 SDXL 专用模型。

---

## 一、ControlNet 官方 SDXL 模型库（41 个）

### 下载地址
🔗 **HuggingFace 官方仓库**：<https://huggingface.co/lllyasviel/sd_control_collection/tree/main>

### 模型构成
- **SD1.5 专用**：3 个（含 IP-Adapter、Recolor 等）
- **SDXL 专用**：41 个（截图未全量展示，仓库内完整列出）

### 版本要求
| 组件 | 最低版本 | 说明 |
|------|----------|------|
| Stable Diffusion WebUI | 1.6+ | 原生支持 SDXL 基础模型 |
| ControlNet 扩展 | 1.1.410+ | 支持 SDXL 专用 ControlNet 模型加载 |

> ⚠️ 若 WebUI 或 ControlNet 版本不达标，模型列表中不会出现 SDXL 选项，或加载后报错。

---

## 二、腾讯 T2I-Adapter SDXL 模型库（3 个）

### 下载地址
🔗 **HuggingFace 官方仓库**：<https://huggingface.co/TencentARC/T2I-Adapter/tree/main/>

### 模型构成
- **SD1.5 专用**：18 个
- **SDXL 专用**：3 个

### 适用场景
T2I-Adapter 为轻量级适配器，推理速度较 ControlNet 更快，适合对延迟敏感的实时生成场景。SDXL 版本仅 3 个，覆盖基础控制类型（如 Canny、Depth、OpenPose 等），具体模型名以仓库最新列表为准。

---

## 三、本地部署路径配置实操技巧

### 模型目录中文分类管理
在 `models/` 根目录下按业务建立中文子文件夹（如 `大模型/`、`LoRA/`、`ControlNet/`、`T2I-Adapter/`）。
- WebUI 界面勾选「显示文件夹」后，下拉列表按文件夹分组，检索效率显著提升。
- 切换大模型时可直接按中文文件夹名定位，避免英文命名带来的认知负荷。

### 模型配同名预览图
在模型文件同级目录放置同名 `.png/.jpg` 预览图，WebUI 自动识别为缩略图，实现可视化选型。

### LoRA 路径统一，释放磁盘空间
**问题**：原生 LoRA 与 `sd-webui-additional-networks` 插件 LoRA 默认分离，同一模型需存两份。
**解决**：
1. 进入 `设置 → Additional Networks`
2. 将 `Extra networks path` 改为原生 LoRA 路径：`models/Lora`
3. 重启 WebUI，插件与原生共用同一模型库，磁盘占用减半。

### ControlNet / T2I-Adapter 模型放置简化路径
**误区**：官方文档常建议放入深层扩展目录：
```
extensions/sd-webui-controlnet/models/
extensions/sd-webui-t2i-adapter/models/
```
**实测可行的简化路径**：
```
models/ControlNet/        ← ControlNet 所有模型（含 SD1.5 与 SDXL）
models/T2I-Adapter/       ← T2I-Adapter 所有模型
```
ControlNet 扩展启动时会自动扫描 `models/ControlNet/`，无需额外配置。T2I-Adapter 同理。

> ✅ 推荐统一规范：所有第三方控制模型集中在 `models/` 一级子目录，便于跨项目迁移与版本管理。

---

## 四、模型清单速查表（含 HuggingFace 直链模板）

### ControlNet SDXL 41 个模型（部分示例，完整列表以仓库为准）
| 任务类型 | 模型文件名（示例） | HuggingFace 直链模板 |
|----------|-------------------|---------------------|
| Canny | `control_v11p_sdxl_canny.safetensors` | `https://huggingface.co/lllyasviel/sd_control_collection/resolve/main/control_v11p_sdxl_canny.safetensors` |
| Depth | `control_v11p_sdxl_depth.safetensors` | `https://huggingface.co/lllyasviel/sd_control_collection/resolve/main/control_v11p_sdxl_depth.safetensors` |
| OpenPose | `control_v11p_sdxl_openpose.safetensors` | `https://huggingface.co/lllyasviel/sd_control_collection/resolve/main/control_v11p_sdxl_openpose.safetensors` |
| ... | ... | 将文件名替换即可 |

> 💡 批量下载建议：使用 `huggingface-cli` 或 `git lfs clone` 整仓拉取，再按需挑选移入 `models/ControlNet/`。

### T2I-Adapter SDXL 3 个模型（示例）
| 任务类型 | 模型文件名（示例） | HuggingFace 直链模板 |
|----------|-------------------|---------------------|
| Canny | `t2iadapter_canny_sdxl.safetensors` | `https://huggingface.co/TencentARC/T2I-Adapter/resolve/main/t2iadapter_canny_sdxl.safetensors` |
| Depth | `t2iadapter_depth_sdxl.safetensors` | `https://huggingface.co/TencentARC/T2I-Adapter/resolve/main/t2iadapter_depth_sdxl.safetensors` |
| OpenPose | `t2iadapter_openpose_sdxl.safetensors` | `https://huggingface.co/TencentARC/T2I-Adapter/resolve/main/t2iadapter_openpose_sdxl.safetensors` |

---

## 五、版本兼容性快速自检清单

| 检查项 | 命令/操作 | 预期结果 |
|--------|-----------|----------|
| WebUI 版本 | 启动页页脚或 `git log --oneline -1` | ≥ 1.6.0 |
| ControlNet 扩展版本 | 扩展面板 → ControlNet → 版本号 | ≥ 1.1.410 |
| SDXL 基础模型 | `models/Stable-diffusion/` 下有 `sd_xl_base_1.0.safetensors` | 存在 |
| ControlNet 模型识别 | 刷新模型列表 → ControlNet 面板下拉框 | 出现 `control_v11p_sdxl_*` 等选项 |
| T2I-Adapter 模型识别 | 同理检查 T2I-Adapter 面板 | 出现 `t2iadapter_*_sdxl` 选项 |

---

## 六、关联知识页面交叉引用

### Stable Diffusion 核心工作流
- [[stable-diffusion-architecture-overview]] — SD 架构全景拆解（环境、参数、模组、脚本、扩展、提示词六大维度）
- [[stable-diffusion-beginner-guide]] — 零门槛入门：安装模型、基础设置、ControlNet 三步闭环
- [[stable-diffusion-advanced-practical-guide]] — 进阶商业化：9 条变现路径、6 个高频模型、60 条提示词参考
- [[stable-diffusion-lora-finetuning-playbook]] — LoRA 定向训练全流程（过拟合策略、电商虚拟试穿、商业化定价）

### ControlNet 典型落地场景
- [[ai-creative-typography-playbook]] — 创意字四大形态（光影字、镶嵌字、隐形字、海报字）的 ControlNet 参数调优 SOP
- [[ai-visual-dislocation-viral-video-playbook]] — 幻术短视频：ControlNet 精细控制错位视觉的标准化 SOP
- [[artistic-qr-code-sd-controlnet-workflow]] — 艺术二维码生产工作流：`qrcode_monster` + `brightness` 双模型参数调优
- [[sd-hidden-light-shadow-tutorial-feishu-archive]] — 隐藏光影图：ControlNet 亮度模型在 Colab 云端零门槛跑通
- [[sd-hidden-text-traffic-diversion-playbook]] — 隐形文字/藏字图引流私域完整实操方法论

### 模型管理与工具链
- [[stable-diffusion-colab-batch]] — Colab 免安装批量出图，配合多实例并行海量生产
- [[sd-multi-lora-tarot-card-playbook]] — 多 LoRA 融合制作塔罗牌美女抽卡的完整实操路径
- [[ai-art-inspiration-tool-directory]] — AI 绘画灵感检索库、提示词组装器、华语友好工具三条分轨清单
- [[ai-art-prompt-reverse-engineering]] — 从成品图反推提示词参数的方法路径与工具分类

---

## 七、常见问题排查

| 现象 | 可能原因 | 解决方案 |
|------|----------|----------|
| ControlNet 面板无 SDXL 模型选项 | WebUI < 1.6 或 ControlNet < 1.1.410 | 升级两者至最低版本要求 |
| 模型下载后不显示 | 放错目录（如放在 `extensions/.../models/` 但未重启） | 移入 `models/ControlNet/` 并重启 WebUI |
| T2I-Adapter 报错 `KeyError` | 模型文件名与代码期望不匹配 | 核对 HuggingFace 仓库最新文件名，重命名后重试 |
| 显存溢出（OOM） | SDXL 基础模型 + ControlNet 双模型显存超限 | 开启 `--medvram` / `--lowvram` 启动参数，或使用 8bit 量化模型 |
| 生成图像与控制图不对齐 | 预处理器未启用或类型不匹配 | ControlNet 面板启用对应预处理器（如 `canny`、`openpose`） |

---

## 八、更新日志

| 日期 | 版本 | 变更内容 |
|------|------|----------|
| 2025-01-15 | 1.0 | 初稿：整合 ControlNet 41 个 SDXL 模型、T2I-Adapter 3 个 SDXL 模型下载地址、版本要求、路径配置技巧、自检清单及交叉引用 |

---

> 📌 **一句话摘要**：ControlNet 官方已就绪 41 个 SDXL 专用模型，腾讯 T2I-Adapter 补足 3 个轻量适配器；WebUI ≥ 1.6 + ControlNet ≥ 1.1.410，模型统一放入 `models/ControlNet/` 与 `models/T2I-Adapter/` 即可开箱即用。

## 来源

- [20230926_21_derep](../sources/20230926_21_derep.md)
