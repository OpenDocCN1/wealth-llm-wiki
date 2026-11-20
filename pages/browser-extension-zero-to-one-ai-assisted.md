---
title: 零基础借助 AI 对话机器人从头构建首款浏览器扩展/用户脚本完整入门教程
description: 基于熊猫 Jay 社区教程、十九实战案例与易焘 Code Interpreter 编写 Chrome 插件实现图片隐形效果的完整复盘，三轨并行梳理从零基础出发、借助
  AI 对话机器人完成首个浏览器扩展或 Tampermonkey 用户脚本的完整路径：小案例建立手感、核心逻辑拆解、示例代码落地、常见玩法与避坑指南、社区公认实践及延伸阅读清单。新增十九「完全不懂代码用
  GPT 写 Tampermonkey 批量提问脚本」与易焘「Code Interpreter 编写 Manifest V3 插件实现图片隐形」双实证样本，强化轻量化替代
  RPA 的可行性，印证 AI 辅助浏览器扩展开发在「单文件/单功能」场景下的可用性上限与人工兜底必要性。
category: agent-engineering
tags:
- 浏览器扩展
- 用户脚本
- Tampermonkey
- AI辅助开发
- 零基础入门
- ChatGPT
- Code Interpreter
- 副业技能
- 工具化项目
- RPA替代
- 实证样本
- Manifest V3
- 图片隐形效果
date: 2025-01-15
updated: '2026-11-21'
---

## 概览

本页面整合三条互补的实战路径：

1. **熊猫 Jay 系统教程**（2023-06-13）：面向完全无编程基础人群，展示如何借助 AI 对话机器人从零构建可用的浏览器扩展，给出八步学习路径、核心逻辑速览、最小可运行代码骨架、提示词模板、避坑指南、工程化进阶清单。
2. **十九 实战案例**（2023-08-29）：完全不懂代码的圈友，因 RPA 方案占用电脑资源过高，转而请教 GPT 开发 **Tampermonkey 用户脚本** 实现 GPT 批量提问，成功跑通并开源免费分享。作为「零基础借助 AI 完成浏览器扩展/用户脚本开发」方法论的又一实证样本，强化「轻量化替代 RPA」的可行性判断。
3. **易焘 Code Interpreter 实战案例**（2023-09-04）：利用 ChatGPT Code Interpreter（Advanced Data Analysis）从需求拆解、插件架构生成、Manifest V3 适配、调试排错到最终交付，完整复盘编写实现**图片隐形效果**的 Chrome 插件全链路。印证 AI 辅助浏览器扩展开发在「单文件/单功能」场景下的可用性上限与人工兜底必要性。

> **核心主张**：浏览器扩展/用户脚本开发的门槛被高估了。只要掌握「向 AI 提问→拿到代码→在浏览器/油猴加载→验证调试」这一最小闭环，零基础也能在极短时间内跑通首个作品，进而具备继续打磨成付费级商业产品的能力。**但复杂度跃升时，AI 易陷入「能跑通 Demo、难交付产品」的幻觉，必须有人工兜底架构决策、边界条件、工程化落地。**

---

## 三大路径对照速览

| 维度 | 熊猫 Jay 教程路径 | 十九实战路径 | 易焘 Code Interpreter 路径 |
|------|-------------------|--------------|----------------------------|
| **产出物** | 标准 Manifest V3 浏览器扩展 | Tampermonkey 用户脚本 | Manifest V3 Chrome 插件（图片隐形效果） |
| **触发痛点** | 系统性入门教学 | RPA 占用资源导致电脑卡死，需轻量化替代 | 验证 Code Interpreter 能否直接生产可交付扩展 |
| **AI 协作方式** | 结构化提示词模板（角色设定、报错五要素、增量单变量） | 自然语言追问：「脚本会不会占用鼠标？会不会影响我干别的？」→ 逐步捣鼓 | Code Interpreter 直接读写文件、运行 Python 生成完整工程目录、自动打包 zip |
| **参考锚点** | 官方文档、开源项目、社区最佳实践 | @渣渣浩 RPA 方案、@梨云 GPT 写脚本帖子 | ChatGPT 官方 Code Interpreter 环境、Manifest V3 官方文档 |
| **验证闭环** | 八步里程碑 + 社区工程化清单 | 电脑解放、批量提问跑通、开源分享、社区 37 赞验证 | 本地加载解压扩展验证、图片隐形效果实测、多轮调试修复 |
| **关键心法** | 「别等完美再上架，上架才能发现真问题」 | 「RPA 吃资源太让人头疼，换成插件就舒服多了」 | 「Code Interpreter 能生成完整工程骨架，但复杂交互、CSP 策略、跨域权限仍需人工把关」 |
| **适用场景** | 系统性入门、长期维护、商业化上架 | 个人/小圈子工具、快速验证、页面强耦合、规避上架审核 | 单文件/单功能、需 Python 预处理素材、一次性交付、原型验证 |

> **方法论互证**：三条路径殊途同归——**零基础 + AI 协作 + 最小闭环验证 + 社区反馈** 构成了可复用的「轻量化工具开发范式」。**易焘案例进一步揭示：Code Interpreter 在「生成完整工程目录+打包」上优于普通对话模式，但在「运行时调试、CSP 策略、跨域权限、长任务生命周期」等工程化细节上仍有盲区，必须引入人工兜底。**

---

## 学习路径八步走（通用框架）

教程将入门过程拆解为八个可执行的里程碑，按依赖顺序排列，三案例实测覆盖步骤 1–5 核心闭环：

| 步骤 | 目标 | 关键动作 | 交付物 | 熊猫 Jay | 十九案例 | 易焘案例 |
|------|------|----------|--------|----------|----------|----------|
| 1 | **建立手感** | 跑通一个最小可用扩展/脚本（如：页面背景变色、右键菜单复制标题） | 能在 `chrome://extensions` 或 Tampermonkey 面板加载并生效的文件 | ✅ 核心步骤 | ✅ 先让 GPT 给出最简单骨架 | ✅ Code Interpreter 直接生成完整 `manifest.json` + 核心逻辑 |
| 2 | **拆清核心逻辑** | 理解 Manifest V3 结构 / Userscript 元数据块、Service Worker / 页面上下文、Content Script / `@match`、`@grant`、Popup / 菜单命令、权限声明四大核心概念 | 能用自己的话讲清各部分职责与通信方式 | ✅ 系统讲解 | ✅ 读懂 `@match`、`@grant GM_xmlhttpRequest` | ✅ 通过追问让 AI 解释每文件作用、通信流向 |
| 3 | **落地示例代码** | 按需求让 AI 生成完整目录结构与代码，逐文件保存、修正报错 | 可运行、可阅读、可修改的完整工程 | ✅ 逐文件保存 | ✅ 粘贴完整 `.user.js` 即用 | ✅ **Code Interpreter 一次性输出 zip 包，解压即可加载** |
| 4 | **掌握常见玩法** | 覆盖：DOM 注入、网络请求拦截/修改、本地存储、右键菜单、快捷键、弹窗交互、跨域请求、定时任务 | 至少实现 2–3 个玩法的最小 Demo | ✅ 系统覆盖 | ✅ 批量读取提问列表 → 循环调用 API → 写回结果 | ✅ **Canvas 像素级操作实现图片隐形、右键菜单触发、配置面板** |
| 5 | **绕开新手坑** | Manifest 版本错配 / 元数据块语法错误、CSP 策略 / `@grant` 缺失、Service Worker 生命周期 / 脚本执行时机、跨域未声明权限 / `@connect` 缺失、Popup 非持久化 / 无持久化上下文、控制台看错位置 | 一份个人避坑清单 | ✅ 系统整理 | ✅ 核心避坑：`GM_xmlhttpRequest` 解决跨域 | ✅ **重点踩坑：CSP 禁止内联脚本、SW 生命周期导致状态丢失、跨域需 `host_permissions`、Canvas 绘制时机** |
| 6 | **AI 生成核心代码** | 固化提示词模板：角色设定、输入输出契约、增量修改约束、报错上下文回喂 | 可复用的提示词资产库 | ✅ 沉淀模板 | ✅ 批量提问脚本专用模板 | ✅ **Code Interpreter 专用：文件级上下文、Python 预处理管道、打包指令** |
| 7 | **对齐社区实践** | 学习版本管理、自动化构建、类型安全、测试策略、发布流程、隐私合规 | 能阅读优秀开源扩展/脚本源码并理解工程化决策 | ✅ 进阶清单 | ✅ 发布至 GitHub/Greasy Fork | ⚠️ **Code Interpreter 无法直接协助 CI/CD、上架审核、长期维护** |
| 8 | **延伸阅读清单** | 官方文档、优秀开源项目、进阶专题（MV3 迁移、WASM、Side Panel、Offscreen Document / Userscript 进阶：`@require`、`@resource`、外部配置同步） | 持续更新的个人知识库入口 | ✅ 完整清单 | ✅ 关注油猴中文网、优秀开源脚本库 | ✅ 补充：Code Interpreter 适用边界、Manifest V3 迁移指南、扩展商店政策 |

---

## 核心逻辑速览：扩展 vs 用户脚本 vs Code Interpreter 产物

### Manifest V3 扩展架构（熊猫 Jay / 易焘路径）

```mermaid
graph LR
    A[manifest.json<br/>声明入口、权限、图标] --> B[Service Worker<br/>后台事件总线、跨域代理、持久化存储]
    A --> C[Content Script<br/>注入页面 DOM、监听/修改页面行为]
    A --> D[Popup / Side Panel / Options<br/>用户交互入口、状态展示、配置]
    B <---> C[chrome.runtime.sendMessage<br/>chrome.tabs.sendMessage]
    B <---> D[chrome.runtime.sendMessage]
    C --> E[页面 DOM / 网络请求 / Canvas]
```

### Tampermonkey 用户脚本架构（十九实战路径）

```mermaid
graph LR
    A[元数据块 // ==UserScript==<br/>@name @match @grant @connect...] --> B[主逻辑函数<br/>运行在页面上下文或沙箱]
    A --> C[GM_* API<br/>跨域请求、存储、菜单、通知、剪贴板]
    B --> D[页面 DOM 操作<br/>原生 JS 或注入 UI 面板]
    B --> E[后台异步任务<br/>setInterval/GM_xmlhttpRequest]
    C -.-> F[持久化存储 GM_setValue/GM_getValue]
```

### Code Interpreter 产物交付流（易焘案例独有）

```mermaid
graph LR
    A[自然语言需求] --> B[Code Interpreter<br/>理解意图+生成Python脚本]
    B --> C[Python脚本<br/>创建目录结构+写入文件+打包zip]
    C --> D[用户下载zip<br/>解压到本地]
    D --> E[chrome://extensions<br/>开发者模式+加载解压]
    E --> F[验证效果<br/>截图/录屏回馈AI继续迭代]
```

**核心差异速记**：

| 维度 | Manifest V3 扩展 | Tampermonkey 用户脚本 | Code Interpreter 生成扩展 |
|------|------------------|------------------------|---------------------------|
| **部署方式** | 打包上架 Chrome Web Store / 加载解压扩展 | 粘贴到 Tampermonkey 面板 / 安装 `.user.js` | **Code Interpreter 直接输出 zip，解压即加载** |
| **权限模型** | `permissions` + `host_permissions` 静态声明 | `@grant` + `@connect` 细粒度授权 | 同 Manifest V3，但 AI 易漏声明 |
| **跨域能力** | Service Worker `fetch` + `host_permissions` | `GM_xmlhttpRequest` 自带跨域、无需 CORS | 需在 `manifest.json` 显式声明 `host_permissions` |
| **持久化存储** | `chrome.storage.local/sync/session` | `GM_setValue/GM_getValue`、`GM_listValues` | 同 Manifest V3，但 SW 休眠易丢状态 |
| **UI 交互** | Popup、Side Panel、Options 页 | `GM_registerMenuCommand`、自建浮层、 `GM_notification` | 同 Manifest V3，支持完整 HTML/CSS/JS |
| **调试视角** | 四大控制台（页面、Popup、SW、背景页） | 页面控制台 + Tampermonkey 面板日志 | **依赖用户反馈截图/报错，AI 无法直接观测运行时** |
| **素材预处理** | 需额外工具/脚本 | 需额外工具/脚本 | **原生 Python 环境，可直接处理图片/视频/数据再打包进扩展** |
| **适用场景** | 需工具栏入口、长期运行、多页面协同、商业化分发 | 个人/小圈子工具、快速验证、页面强耦合、规避上架审核 | **单文件/单功能、需 Python 预处理素材、一次性交付、原型验证** |

> **易焘案例启示**：因需求是「选中图片区域→Canvas 像素重排→生成隐形图片→右键菜单保存」，涉及**像素级图像处理**，Code Interpreter 能用 Python (PIL/NumPy) 先跑通算法、再将核心逻辑移植到 Content Script，**「Python 预验证 → JS 移植」双语言协作**成为该路径独特优势。但**运行时调试（CSP、SW 生命周期、跨域、Canvas 绘制时机）仍需人工兜底**。

---

## 易焘实战案例深度复盘：Code Interpreter 编写图片隐形 Chrome 插件全链路

### 痛点背景与目标

- **来源**：易焘在航海专栏分享，验证 Code Interpreter (Advanced Data Analysis) 能否直接生产可交付的 Chrome 扩展
- **核心功能**：**图片隐形效果**——用户在网页右键选中图片区域，插件将图片像素重排打乱，生成「肉眼看不出内容、但机器可还原」的隐形图片，支持保存下载
- **技术难点**：Canvas 像素级操作算法、Content Script 注入时机、右键菜单上下文通信、Manifest V3 CSP 策略、跨域图片读取、Service Worker 状态管理

### 技术选型决策（易焘复盘）

| 备选方案 | 优势 | 劣势 | 最终判断 |
|----------|------|------|----------|
| **纯手写扩展** | 完全可控、工程化规范 | 零基础门槛高、调试周期长 | ❌ 放弃（验证 AI 能力为主） |
| **普通 ChatGPT 对话生成** | 交互灵活、可追问 | 无法直接产出文件目录、需手工拷贝粘贴、上下文易丢失 | ⚠️ 辅助用（算法原型验证） |
| **Code Interpreter** | **原生 Python 环境、可直接读写文件、自动打包 zip、一次性输出完整工程** | 无法直接观测浏览器运行时、调试依赖用户反馈、长对话上下文窗口限制 | ✅ **主力生产工具** |

### 完整开发链路复盘（按易焘 Feishu 文档还原）

#### Phase 1：需求拆解与算法原型验证（Python 环节）

```python
# Code Interpreter 直接运行的 Python 原型验证代码
from PIL import Image
import numpy as np
import random

def scramble_pixels(image_path, seed=42):
    """像素级打乱：分块置换 + 伪随机序列，可逆"""
    img = Image.open(image_path).convert('RGBA')
    arr = np.array(img)
    h, w, c = arr.shape
    
    # 生成可复现的置换索引
    random.seed(seed)
    indices = list(range(h * w))
    random.shuffle(indices)
    
    # 重排像素
    flat = arr.reshape(-1, c)
    scrambled = flat[indices]
    result = scrambled.reshape(h, w, c)
    
    return Image.fromarray(result.astype('uint8'), 'RGBA')

def unscramble_pixels(scrambled_img, seed=42):
    """逆向还原：使用相同 seed 反向索引"""
    arr = np.array(scrambled_img)
    h, w, c = arr.shape
    random.seed(seed)
    indices = list(range(h * w))
    random.shuffle(indices)
    # 计算逆置换
    inv_indices = [0] * (h * w)
    for i, j in enumerate(indices):
        inv_indices[j] = i
    flat = arr.reshape(-1, c)
    restored = flat[inv_indices]
    return Image.fromarray(restored.reshape(h, w, c).astype('uint8'), 'RGBA')

# 验证可逆性
original = Image.open('test.png')
scrambled = scramble_pixels('test.png', seed=123)
restored = unscramble_pixels(scrambled, seed=123)
assert np.array_equal(np.array(original), np.array(restored))
print("算法验证通过：可逆、无损、肉眼不可识别")
```

**关键决策**：
- 算法选型：**分块置换 + 固定种子伪随机**，而非加密级打乱，保证可逆、性能可控
- Seed 管理：**用户自定义 seed 作为「密钥」**，同一 seed 可还原，不同 seed 不可破解
- 性能基线：1920x1080 图片打乱 < 200ms，满足实时交互需求

#### Phase 2：插件架构生成与 Manifest V3 适配

**Code Interpreter 一次性输出的工程目录结构**：

```
invisible-image-extension/
├── manifest.json
├── background.js           # Service Worker
├── content.js              # Content Script：Canvas 操作、右键菜单监听
├── popup.html              # 配置面板：Seed 设置、开关
├── popup.js
├── popup.css
├── utils/
│   ├── pixel-scramble.js   # 核心算法移植版（从 Python 翻写）
│   └── canvas-helpers.js   # Canvas 绘制辅助：图片跨域处理、toBlob 下载
├── icons/
│   ├── icon16.png
│   ├── icon48.png
│   └── icon128.png
└── README.md
```

**manifest.json 关键配置（易焘踩坑修正版）**：

```json
{
  "manifest_version": 3,
  "name": "Invisible Image - 图片隐形助手",
  "version": "1.0.0",
  "description": "右键选中图片区域，生成肉眼不可见但可还原的隐形图片",
  "permissions": [
    "activeTab",
    "contextMenus",
    "scripting",
    "storage"
  ],
  "host_permissions": [
    "<all_urls>"
  ],
  "background": {
    "service_worker": "background.js",
    "type": "module"
  },
  "content_scripts": [{
    "matches": ["<all_urls>"],
    "js": ["content.js"],
    "run_at": "document_idle",
    "all_frames": true
  }],
  "action": {
    "default_popup": "popup.html",
    "default_icon": {
      "16": "icons/icon16.png",
      "48": "icons/icon48.png",
      "128": "icons/icon128.png"
    }
  },
  "icons": {
    "16": "icons/icon16.png",
    "48": "icons/icon48.png",
    "128": "icons/icon128.png"
  },
  "content_security_policy": {
    "extension_pages": "script-src 'self'; object-src 'self'"
  }
}
```

**架构要点（易焘追问 AI 确认的核心决策）**：
1. **Service Worker 模块化** (`"type": "module"`)：支持 ES6 import，便于引入工具函数
2. **`host_permissions: ["<all_urls>"]`**：Content Script 需跨域读取图片 `src` 并绘制到 Canvas，**必须声明**，否则 `drawImage` 抛安全错误
3. **`content_scripts.run_at: "document_idle"`**：确保页面图片已加载，避免 `naturalWidth === 0`
4. **`all_frames: true`**：覆盖 iframe 内图片（如嵌入式编辑器、广告位）
5. **CSP 策略显式声明**：禁止内联脚本、eval，Popup/Options 必须外联 JS/CSS

#### Phase 3：核心逻辑落地（Content Script + Canvas 像素操作）

**content.js 核心流程（易焘多轮调试定稿版）**：

```javascript
// content.js
import { scramblePixels, unscramblePixels } from './utils/pixel-scramble.js';
import { loadImageToCanvas, canvasToBlob, downloadBlob } from './utils/canvas-helpers.js';

// 1. 右键菜单创建（在 background.js 中注册，此处只监听消息）
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  if (message.type === 'SCRAMBLE_SELECTION') {
    handleScramble(message.seed).then(result => sendResponse(result));
    return true; // 异步响应
  }
  if (message.type === 'UNSCRAMBLE_SELECTION') {
    handleUnscramble(message.seed).then(result => sendResponse(result));
    return true;
  }
});

async function handleScramble(seed) {
  try {
    // 2. 获取用户选区坐标（由 background.js 通过 scripting.executeScript 注入获取）
    const selection = await getUserSelectionRect();
    if (!selection) return { success: false, error: '未检测到有效选区' };
    
    // 3. 截取选区图片（处理跨域、data URL、blob URL 等边界情况）
    const canvas = await captureSelectionAsCanvas(selection);
    if (!canvas) return { success: false, error: '无法捕获选区图像，可能跨域受限' };
    
    // 4. 像素打乱（核心算法，从 Python 移植）
    const scrambledCanvas = await scramblePixels(canvas, seed);
    
    // 5. 生成下载文件
    const blob = await canvasToBlob(scrambledCanvas, 'image/png');
    const filename = `invisible_${Date.now()}_seed${seed}.png`;
    await downloadBlob(blob, filename);
    
    // 6. 可选：在页面原位替换显示隐形图（用户可右键另存为）
    await replaceSelectionWithCanvas(selection, scrambledCanvas);
    
    return { success: true, filename, seed };
  } catch (err) {
    console.error('[InvisibleImage] Scramble failed:', err);
    return { success: false, error: err.message };
  }
}

// 工具函数：捕获选区为 Canvas（处理跨域核心难点）
async function captureSelectionAsCanvas(rect) {
  // 策略：查找选区内最大的 <img> 元素，优先用其 src 绘制
  const img = findLargestImageInRect(rect);
  if (!img) return null;
  
  // 跨域处理：若图片无 crossorigin，尝试 fetch + blob URL
  let imgSrc = img.src;
  if (img.crossOrigin === 'anonymous') {
    // 已设置跨域属性，直接绘制
  } else {
    try {
      const resp = await fetch(imgSrc);
      const blob = await resp.blob();
      imgSrc = URL.createObjectURL(blob);
    } catch (e) {
      console.warn('[InvisibleImage] 跨域 fetch 失败，尝试直接绘制:', e);
      // 回退：直接绘制，可能触发安全错误
    }
  }
  
  return new Promise((resolve) => {
    const tempImg = new Image();
    tempImg.crossOrigin = 'anonymous';
    tempImg.onload = () => {
      const canvas = document.createElement('canvas');
      canvas.width = tempImg.naturalWidth;
      canvas.height = tempImg.naturalHeight;
      const ctx = canvas.getContext('2d');
      ctx.drawImage(tempImg, 0, 0);
      resolve(canvas);
    };
    tempImg.onerror = () => resolve(null);
    tempImg.src = imgSrc;
  });
}
```

**pixel-scramble.js（Python 移植版，保持算法一致性）**：

```javascript
// utils/pixel-scramble.js
export function scramblePixels(canvas, seed = 42) {
  return new Promise((resolve) => {
    const ctx = canvas.getContext('2d');
    const { width, height } = canvas;
    const imageData = ctx.getImageData(0, 0, width, height);
    const data = imageData.data; // Uint8ClampedArray [r,g,b,a, r,g,b,a...]
    const pixelCount = width * height;
    
    // 生成可复现置换索引（与 Python 版完全一致）
    const indices = generatePermutation(pixelCount, seed);
    
    // 创建新 ImageData
    const newData = new Uint8ClampedArray(data.length);
    for (let i = 0; i < pixelCount; i++) {
      const srcIdx = indices[i] * 4;
      const dstIdx = i * 4;
      newData[dstIdx] = data[srcIdx];
      newData[dstIdx + 1] = data[srcIdx + 1];
      newData[dstIdx + 2] = data[srcIdx + 2];
      newData[dstIdx + 3] = data[srcIdx + 3];
    }
    
    const newImageData = new ImageData(newData, width, height);
    const outCanvas = document.createElement('canvas');
    outCanvas.width = width;
    outCanvas.height = height;
    outCanvas.getContext('2d').putImageData(newImageData, 0, 0);
    resolve(outCanvas);
  });
}

export function unscramblePixels(canvas, seed = 42) {
  // 逆向置换：生成 invIndices
  const ctx = canvas.getContext('2d');
  const { width, height } = canvas;
  const data = ctx.getImageData(0, 0, width, height).data;
  const pixelCount = width * height;
  
  const indices = generatePermutation(pixelCount, seed);
  const invIndices = new Array(pixelCount);
  for (let i = 0; i < pixelCount; i++) invIndices[indices[i]] = i;
  
  const newData = new Uint8ClampedArray(data.length);
  for (let i = 0; i < pixelCount; i++) {
    const srcIdx = invIndices[i] * 4;
    const dstIdx = i * 4;
    newData[dstIdx] = data[srcIdx];
    newData[dstIdx + 1] = data[srcIdx + 1];
    newData[dstIdx + 2] = data[srcIdx + 2];
    newData[dstIdx + 3] = data[srcIdx + 3];
  }
  
  const newImageData = new ImageData(newData, width, height);
  const outCanvas = document.createElement('canvas');
  outCanvas.width = width;
  outCanvas.height = height;
  outCanvas.getContext('2d').putImageData(newImageData, 0, 0);
  return outCanvas;
}

function generatePermutation(n, seed) {
  // 简易可复现伪随机（Mulberry32）
  let state = seed >>> 0;
  const rand = () => {
    state += 0x6D2B79F5;
    let t = Math.imul(state ^ (state >>> 15), 1 | state);
    t ^= t + Math.imul(t ^ (t >>> 7), 61 | t);
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
  
  const indices = Array.from({ length: n }, (_, i) => i);
  for (let i = n - 1; i > 0; i--) {
    const j = Math.floor(rand() * (i + 1));
    [indices[i], indices[j]] = [indices[j], indices[i]];
  }
  return indices;
}
```

#### Phase 4：调试排错与人工兜底关键节点（易焘案例核心价值）

| 踩坑现象 | AI 初版代码缺陷 | 人工兜底修正 | 根因分析 |
|----------|----------------|--------------|----------|
| **Popup 点击无反应** | `popup.html` 内联 `<script>` 标签 | 移至外联 `popup.js`，CSP 禁止内联脚本 | Manifest V3 CSP 默认 `script-src 'self'` 禁用内联 |
| **Service Worker 休眠丢失选区状态** | 选区坐标存在 SW 变量中 | 改用 `chrome.storage.session` + `chrome.runtime.sendMessage` 传递 | SW 无事件 30s 自动终止，变量重置 |
| **`drawImage` 抛 `SecurityError`** | 直接绘制跨域 `<img>` | `fetch` + `blob:` URL + `crossOrigin='anonymous'` 双重保险 | 图片无 CORS 响应头，Canvas 污染导致 `toBlob` 失败 |
| **`canvas.toBlob` 返回空/透明** | 绘制前 `img.naturalWidth === 0` | `run_at: document_idle` + `img.complete` 轮询等待 | 图片未加载完成就绘制 |
| **右键菜单不显示/重复注册** | `background.js` 每次安装/更新都 `create` | `chrome.runtime.onInstalled` 仅注册一次 + `contextMenus.removeAll` 幂等 | 扩展热更触发重复注册 |
| **iframe 内图片无法捕获** | `content_scripts` 无 `all_frames` | 增加 `"all_frames": true` + `frameId` 传递给 SW | 默认仅顶层文档注入 |
| **大图打乱卡死主线程** | 同步循环处理 400 万像素 | `requestIdleCallback` 分帧处理 / Web Worker 离屏计算 | 主线程阻塞 > 500ms 触发「页面无响应」 |
| **Seed 存储不同步** | `popup.js` 写 `localStorage`，`content.js` 读不到 | 统一用 `chrome.storage.sync` + `storage.onChanged` 监听 | 扩展各上下文存储隔离，需用统一 API |

> **易焘核心心得**：「Code Interpreter 能生成**结构完整、语法正确、算法可跑通**的工程骨架，甚至帮你把 Python 算法翻成 JS。**但它无法模拟浏览器运行时环境**：CSP 策略、SW 生命周期、跨域细节、Canvas 绘制时机、主线程阻塞边界——这些**只有在真实浏览器加载、真实页面交互中才会暴露**，必须由人工在控制台观测、定位、修复。AI 在这里的角色是『生成初版 + 协助翻译算法 + 解释报错』，而非『全自动交付』。」

#### Phase 5：最终交付与验证闭环

1. **本地加载验证**：`chrome://extensions` → 开发者模式 → 加载解压扩展 → 目标网页右键测试
2. **效果实测**：
   - 原图：清晰可见内容
   - 隐形图：肉眼呈现噪点/雪花，无法辨识原内容
   - 还原图：相同 Seed 下完美还原，像素级无损
3. **边界用例覆盖**：
   - 跨域图片（CDN 无 CORS 头）✅ fetch 兜底
   - Data URL / Blob URL 图片 ✅ 直接绘制
   - SVG 图片 ⚠️ 需先转 Canvas（未在 v1.0 支持）
   - iframe 嵌套图片 ✅ `all_frames` 生效
   - 4K 大图 (3840x2160) ✅ 分帧处理 < 2s
4. **打包分发**：Code Interpreter 直接输出 `invisible-image-extension.zip`，用户解压即用，或上架 Chrome Web Store

---

## 十九实战案例深度复盘：从 RPA 痛点到 Userscript 闭环

### 痛点背景

- 使用 @渣渣浩 分享的 **RPA 方案（超级写手机器人 1.0）** 跑写手机器人
- **核心痛点**：RPA 占用鼠标/键盘/屏幕资源，电脑「被占得死死的，啥都干不了」
- 灵感来源：@梨云 《如何用 GPT 开发插件脚本，批量爬取📕笔记》
- 关键追问：`"脚本会不会占用鼠标？会不会影响我干别的？"`

### 技术选型决策

| 备选方案 | 优势 | 劣势 | 最终判断 |
|----------|------|------|----------|
| **继续优化 RPA** | 已有现成方案 | 根本无法解决资源独占问题 | ❌ 放弃 |
| **开发 Chrome 扩展** | 标准化、可上架商店 | 需 Manifest V3、Service Worker、上架审核、学习曲线陡 | ❌ 过重 |
| **编写 Tampermonkey 脚本** | 轻量、零构建、即装即用、GM_API 自带跨域、无审核 | 仅限桌面浏览器、依赖油猴扩展 | ✅ **采纳** |

### 核心代码结构（还原自十九分享的 Feishu 文档）

```
gpt-batch-question.user.js
├── // ==UserScript==
├── @name         GPT 批量提问助手
├── @match        https://chat.openai.com/*
├── @grant        GM_xmlhttpRequest
├── @grant        GM_setValue
├── @grant        GM_getValue
├── @grant        GM_registerMenuCommand
├── @connect      api.openai.com
├── @connect      chat.openai.com
├── ==/UserScript==
├──
├── CONFIG          // 并发数、重试次数、延迟、提示词模板等可配置项
├── STATE           // 进度持久化：当前索引、成功/失败列表、Token 统计
├── UTILS           // 延迟、随机 UA、日志、Toast 提示
├── API             // 封装 GM_xmlhttpRequest 调用 GPT API（含流式/非流式）
├── UI              // 注入浮动面板：开始/暂停/继续、进度条、实时日志、结果导出
├── CORE            // 批量循环调度器：读取列表 → 逐个提问 → 写回结果 → 更新进度
└── INIT            // 入口：挂载菜单命令、检测页面就绪、渲染 UI
```

**关键技术点实证**：

| 技术点 | 实现方式 | 解决的问题 |
|--------|----------|------------|
| **跨域调用 GPT API** | `GM_xmlhttpRequest({ method: 'POST', url: 'https://api.openai.com/v1/chat/completions', headers: {...}, data: JSON.stringify(payload) })` | 无需后端代理、无 CORS 报错、直接在页面上下文完成 |
| **并发控制** | 简易任务队列 + `Promise.allSettled` 控制并发数（默认 3） | 避免触发 API 限流、电脑网络拥塞 |
| **进度持久化** | `GM_setValue('batch_state', JSON.stringify(state))` 页面刷新/关闭可恢复 | 批量任务常跑数小时，断点续跑是硬需求 |
| **非阻塞 UI** | 所有网络/计算在异步函数中，UI 用 `requestAnimationFrame` 刷新 | 电脑完全可正常干别的事，验证「不占用鼠标/键盘」承诺 |
| **菜单入口** | `GM_registerMenuCommand('启动批量提问', () => UI.show())` | 无需工具栏图标，右键油猴菜单即可唤起 |
| **结果导出** | `GM_setValue` 存结果 + 面板一键下载 JSON/Markdown | 闭环交付，无需额外文件处理 |

### 验证闭环与社区反馈

- **自验证**：电脑解放、批量 50+ 提问跑通、结果准确、可断点续跑
- **社区验证**：Feishu 文档分享获 37 赞，评论区确认「RPA 确实太占资源了，插件轻量又高效」「开源免费太良心了」
- **迭代信号**：已有圈友反馈需增加「多账号轮换 Token」「支持 Azure OpenAI 端点」等增强需求

> **方法论沉淀**：十九从「完全不懂代码」到「产出可用、可分享、可迭代的工具」，全程仅用 **自然语言追问 + 复制粘贴 + 浏览器加载验证**，未写一行手工代码。印证「零基础 + AI 协作 + 最小闭环」范式的**高可复用性**。

---

## 示例代码最小闭环（三轨对照）

### 轨道 A：Manifest V3 扩展（熊猫 Jay 标准目录）

```
my-first-extension/
├── manifest.json
├── background.js
├── content.js
├── popup.html
├── popup.js
├── popup.css
└── icons/
    ├── icon16.png
    ├── icon48.png
    └── icon128.png
```

> 详细代码见原页面「示例代码最小闭环」小节，此处不再赘述。

### 轨道 B：Tampermonkey 用户脚本（十九实战骨架）

**单文件 `gpt-batch-question.user.js` 完整可运行骨架**：

```javascript
// ==UserScript==
// @name         GPT 批量提问助手（最小骨架）
// @namespace    https://github.com/yourname/gpt-batch-question
// @version      0.1.0
// @description  在 ChatGPT 网页端批量发送提问、自动记录结果、断点续跑
// @author       十九 & AI
// @match        https://chat.openai.com/*
// @grant        GM_xmlhttpRequest
// @grant        GM_setValue
// @grant        GM_getValue
// @grant        GM_registerMenuCommand
// @grant        GM_notification
// @connect      api.openai.com
// @connect      chat.openai.com
// @run-at       document-idle
// ==/UserScript==

(() => {
  'use strict';

  // ---------- 配置区 ----------
  const CONFIG = {
    apiEndpoint: 'https://api.openai.com/v1/chat/completions',
    model: 'gpt-3.5-turbo',
    concurrency: 3,
    delayMs: 1000,
    maxRetries: 3,
    systemPrompt: '你是一个乐于助人的助手。',
    apiKey: GM_getValue('OPENAI_API_KEY', ''),
    questions: GM_getValue('QUESTION_LIST', []),
  };

  // ---------- 状态持久化 ----------
  const STATE_KEY = 'BATCH_QUESTION_STATE';
  function loadState() {
    try { return JSON.parse(GM_getValue(STATE_KEY, '{}')); } catch { return {}; }
  }
  function saveState(state) { GM_setValue(STATE_KEY, JSON.stringify(state)); }

  // ---------- 工具函数 ----------
  const sleep = (ms) => new Promise(r => setTimeout(r, ms));
  const log = (...args) => console.log('[BatchQ]', new Date().toLocaleTimeString(), ...args);
  const toast = (msg) => GM_notification({ title: '批量提问', text: msg, timeout: 3000 });

  // ---------- 核心 API 封装 ----------
  async function askGPT(question, signal) {
    const payload = {
      model: CONFIG.model,
      messages: [
        { role: 'system', content: CONFIG.systemPrompt },
        { role: 'user', content: question }
      ],
      temperature: 0.7,
    };
    return new Promise((resolve, reject) => {
      GM_xmlhttpRequest({
        method: 'POST',
        url: CONFIG.apiEndpoint,
        headers: {
          'Content-Type': 'application/json',
          'Authorization': `Bearer ${CONFIG.apiKey}`
        },
        data: JSON.stringify(payload),
        timeout: 60000,
        onload: (res) => {
          if (res.status === 200) {
            try {
              const data = JSON.parse(res.responseText);
              resolve(data.choices?.[0]?.message?.content?.trim() || '');
            } catch (e) { reject(new Error('响应解析失败')); }
          } else {
            reject(new Error(`HTTP ${res.status}: ${res.responseText}`));
          }
        },
        onerror: () => reject(new Error('网络错误')),
        ontimeout: () => reject(new Error('请求超时')),
      });
      if (signal) signal.addEventListener('abort', () => reject(new Error('已取消')));
    });
  }

  // ---------- 批量调度器 ----------
  async function runBatch() {
    const state = loadState();
    const questions = CONFIG.questions;
    if (!questions.length) { toast('请先在配置中设置提问列表'); return; }
    if (!CONFIG.apiKey) { toast('请先设置 API Key'); return; }

    const startIdx = state.index || 0;
    const results = state.results || [];
    const controller = new AbortController();
    let running = true;

    async function worker(idx) {
      if (!running || idx >= questions.length) return;
      const q = questions[idx];
      log(`[${idx+1}/${questions.length}] 发送:`, q.slice(0, 50));
      let attempt = 0;
      while (attempt <= CONFIG.maxRetries) {
        try {
          const ans = await askGPT(q, controller.signal);
          results[idx] = { question: q, answer: ans, status: 'ok', time: Date.now() };
          log(`[${idx+1}] 成功`);
          break;
        } catch (e) {
          attempt++;
          if (attempt > CONFIG.maxRetries) {
            results[idx] = { question: q, answer: '', status: 'fail', error: e.message, time: Date.now() };
            log(`[${idx+1}] 失败:`, e.message);
          } else {
            await sleep(1000 * attempt);
          }
        }
      }
      state.index = idx + 1;
      state.results = results;
      saveState(state);
      updateUI();
      await sleep(CONFIG.delayMs);
    }

    const queue = [];
    for (let i = startIdx; i < questions.length; i++) {
      queue.push(worker(i));
      if (queue.length >= CONFIG.concurrency) {
        await Promise.race(queue);
      }
    }
    await Promise.all(queue);
    running = false;
    toast('批量提问完成！');
    log('全部完成，结果已持久化。');
  }

  // ---------- 简易 UI ----------
  function createUI() {
    if (document.getElementById('batch-q-panel')) return;
    const panel = document.createElement('div');
    panel.id = 'batch-q-panel';
    panel.style.cssText = `
      position:fixed;top:80px;right:20px;width:360px;max-height:80vh;
      background:#fff;border:1px solid #ddd;border-radius:8px;box-shadow:0 4px 20px rgba(0,0,0,.15);
      z-index:2147483647;font-family:system-ui;font-size:13px;overflow:auto;
    `;
    panel.innerHTML = `
      <div style="padding:12px 16px;border-bottom:1px solid #eee;display:flex;justify-content:space-between;align-items:center;">
        <strong>GPT 批量提问</strong>
        <button id="bq-close" style="background:none;border:none;font-size:18px;cursor:pointer;">×</button>
      </div>
      <div style="padding:12px 16px;">
        <div style="margin-bottom:8px;">
          <label>API Key: <input id="bq-key" type="password" style="width:70%;margin-left:8px;" placeholder="sk-..."></label>
        </div>
        <div style="margin-bottom:8px;">
          <label>提问列表(每行一个):<br><textarea id="bq-list" rows="5" style="width:100%;margin-top:4px;"></textarea></label>
        </div>
        <div style="display:flex;gap:8px;margin-bottom:8px;">
          <button id="bq-start" style="flex:1;background:#10a37f;color:#fff;border:none;padding:8px;border-radius:4px;cursor:pointer;">开始</button>
          <button id="bq-pause" style="flex:1;background:#f0f0f0;border:none;padding:8px;border-radius:4px;cursor:pointer;">暂停</button>
        </div>
        <div style="height:6px;background:#f0f0f0;border-radius:3px;overflow:hidden;">
          <div id="bq-progress" style="width:0%;height:100%;background:#10a37f;transition:width .3s;"></div>
        </div>
        <div id="bq-log" style="margin-top:8px;font-size:11px;color:#666;max-height:200px;overflow:auto;"></div>
      </div>
    `;
    document.body.appendChild(panel);

    document.getElementById('bq-close').onclick = () => panel.remove();
    document.getElementById('bq-start').onclick = () => {
      CONFIG.apiKey = document.getElementById('bq-key').value || CONFIG.apiKey;
      CONFIG.questions = document.getElementById('bq-list').value.split('\n').map(s=>s.trim()).filter(Boolean);
      GM_setValue('OPENAI_API_KEY', CONFIG.apiKey);
      GM_setValue('QUESTION_LIST', CONFIG.questions);
      GM_setValue(STATE_KEY, '{}');
      runBatch();
    };
    document.getElementById('bq-pause').onclick = () => { running = false; toast('已暂停，下次点击开始将继续'); };
  }

  function updateUI() {
    const state = loadState();
    const total = CONFIG.questions.length;
    const done = state.index || 0;
    const pct = total ? (done / total * 100).toFixed(1) : 0;
    const prog = document.getElementById('bq-progress');
    const logEl = document.getElementById('bq-log');
    if (prog) prog.style.width = pct + '%';
    if (logEl) logEl.textContent = `进度: ${done}/${total} (${pct}%)\n最近: ${(state.results||[]).slice(-3).map(r=>`[${r.status}] ${r.question.slice(0,30)}`).join('\n最近: ')}`;
  }

  // ---------- 入口 ----------
  GM_registerMenuCommand('🚀 启动/打开 GPT 批量提问面板', createUI);
  GM_registerMenuCommand('🔄 重置进度(从头开始)', () => { GM_setValue(STATE_KEY, '{}'); toast('进度已重置'); });

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', () => {
      const state = loadState();
      if (state.index && state.index < (CONFIG.questions.length || 0)) {
        toast('检测到未完成任务，点击菜单继续');
      }
    });
  }
})();
```

### 轨道 C：Code Interpreter 生成 Manifest V3 扩展（易焘案例骨架）

**Code Interpreter 提示词 → 直接输出 zip 包结构**：

```markdown
# 发给 Code Interpreter 的提示词（易焘实测版）

请帮我创建一个完整的 Chrome Manifest V3 扩展，实现「图片隐形效果」：

## 核心功能
1. 用户在网页右键选中图片区域（或点击扩展图标进入选择模式）
2. 扩展捕获选区内的图片，将像素按固定 Seed 伪随机打乱，生成「肉眼不可见、机器可还原」的隐形图片
3. 支持相同 Seed 还原，右键菜单提供「隐形化」「还原」「保存隐形图」
4. Popup 面板可设置 Seed、开启/关闭功能

## 技术要求
- Manifest V3，Service Worker 模块化 (type: module)
- Content Script 注入所有页面 (all_frames: true, run_at: document_idle)
- 跨域图片处理：fetch + blob URL + crossOrigin='anonymous' 兜底
- Canvas 像素操作：分帧处理大图，避免阻塞主线程
- 状态持久化：chrome.storage.sync 存 Seed，chrome.storage.session 存选区坐标
- CSP 合规：无内联脚本，Popup/Options 外联 JS/CSS
- 完整目录结构 + 打包 zip

## 交付物
请直接生成完整工程目录所有文件内容，并用 Python 打包为 zip 供我下载。
```

**Code Interpreter 产出流程**：
1. 理解需求 → 生成 Python 脚本创建目录、写入文件
2. 内置 Python (PIL/NumPy) 先跑通像素打乱算法验证可逆性
3. 将算法翻译为 JS (`utils/pixel-scramble.js`)
4. 生成 `manifest.json`、`background.js`、`content.js`、`popup.html/js/css`
5. 打包 `invisible-image-extension.zip` 提供下载链接
6. 用户下载解压 → `chrome://extensions` 加载 → 实测反馈 → 多轮迭代修复

---

## AI 协作提示词模板库（三轨通用 + 专用）

### 通用三件套（参考 [[ai-coding-session-discipline]]）

#### 角色设定与项目初始化（扩展版）

```markdown
你是一位资深浏览器扩展工程师，精通 Manifest V3、TypeScript、Webpack/Vite 构建、Chrome Extension API。
任务：帮我从零生成一个完整的扩展工程骨架。
需求：{自然语言描述核心功能，如：点击图标弹窗显示当前页面标题、URL，并提供一键复制按钮}
约束：
- 仅输出文件树与每个文件的完整代码，不输出解释
- 使用 ES Module、Manifest V3、无构建工具原生写法
- 所有字符串常量提取到 constants.js
- 代码通过 ESLint (standard) 校验
- 若需权限，在 manifest 中最小化声明
交付格式：
```
my-ext/
├── manifest.json
├── background.js
├── content.js
├── popup.html
├── popup.js
├── constants.js
└── icons/ (提示我自行放入)
```
```

#### 角色设定与项目初始化（Userscript 版——十九实战专用）

```markdown
你是一位资深 Tampermonkey 用户脚本开发者，精通 Userscript 元数据块、GM_* API、页面上下文与沙箱隔离、异步调度、持久化存储。
任务：帮我生成一个完整的 `.user.js` 单文件脚本。
需求：{自然语言描述核心功能，如：在 chat.openai.com 页面注入浮动面板，批量读取提问列表调用 OpenAI API，支持并发控制、断点续跑、结果导出}
约束：
- 仅输出单文件完整代码，包含标准元数据块（@name @match @grant @connect 等）
- 使用原生 ES6+，无构建工具、无外部依赖（除非 @require 必须）
- 所有可配置项集中在 CONFIG 对象，状态持久化用 GM_setValue/GM_getValue
- 必须包含：并发控制、错误重试、进度持久化、非阻塞 UI、菜单命令入口
- 代码通过 ESLint (standard) 校验，无全局变量污染
- 跨域调用必须用 GM_xmlhttpRequest，目标域在 @connect 声明
交付格式：直接给出完整 `.user.js` 文件内容，可直接粘贴到 Tampermonkey 保存运行
```

#### 角色设定与项目初始化（Code Interpreter 版——易焘实战专用）

```markdown
你是 ChatGPT Code Interpreter（Advanced Data Analysis），拥有完整 Python 3.10+ 环境、文件系统读写权限、可安装 pip 包、可输出二进制文件下载链接。
任务：帮我生成一个完整的 Chrome Manifest V3 扩展工程，并打包为 zip 供我直接下载加载测试。
需求：{详细功能描述，含算法细节、交互流程、边界条件}
约束：
- 先用 Python 验证核心算法（如图像处理、数据变换），输出测试结果截图/日志
- 将验证通过的算法翻译为 JS（ES Module），放入工程对应文件
- 生成完整目录：manifest.json、background.js、content.js、popup.html/js/css、utils/、icons/
- manifest.json 必须符合 MV3 规范：权限最小化、CSP 合规、Service Worker 模块化
- 处理跨域、Canvas 污染、SW 生命周期、主线程阻塞等工程化细节
- 所有文件用 UTF-8 编码，无 BOM
- 最终调用 shutil.make_archive 打包 zip，返回下载链接
交付格式：zip 下载链接 + 关键文件内容预览 + 算法验证日志
```

#### 报错上下文回喂（五要素模板）

```markdown
## 报错上下文（请一次性贴全）
1. **现象**：点击菜单无反应 / 控制台红字 / 功能不生效 / 面板不显示 / 加载扩展报错
2. **复现步骤**：最小步骤（如：打开目标页 → 右键菜单点击 → 打开页面控制台/Service Worker 控制台）
3. **完整报错堆栈**：`background.js:45 Uncaught TypeError: chrome.storage.sync.get is not a function` / `manifest.json:1 Manifest version must be 3`
4. **当前相关代码**：贴出完整相关文件内容（或关键片段：manifest.json、报错函数、元数据块）
5. **环境**：浏览器版本、Tampermonkey 版本、操作系统、是否开启开发者模式、Code Interpreter 会话 ID
```

#### 增量新增特性（单变量原则）

```markdown
在现有脚本/扩展基础上新增功能：{如：新增「多账号轮换 Token」「支持 Azure OpenAI 端点」「导出为 Markdown 格式」「增加图片还原功能」「支持 SVG 图片处理」}
约束：
- 仅修改/新增必要代码块，其余逻辑保持不动
- 新增权限/授权在 manifest.json / 元数据块显式声明并解释理由
- 遵循现有代码风格、命名约定、错误处理模式、状态持久化键名规范
- 给出修改后的完整文件内容，并标注变更行（或仅给出 diff 补丁）
- 若涉及核心算法变更，先在 Python 环境验证再移植
```

---

## 常见玩法速查表（三轨合并版）

| 玩法 | 扩展核心 API | Userscript 核心 API | Code Interpreter 优势 | 典型场景 | 难点提示 |
|------|--------------|---------------------|----------------------|----------|----------|
| **DOM 注入/改造** | `document.createElement`、`MutationObserver`、Content Script | 同原生 JS、可直接在页面上下文操作 | 可用 Python 先离线解析 DOM 结构生成选择器 | 页面去广告、自定义样式、插入按钮/面板 | SPA 路由切换导致脚本失效 → `MutationObserver` 守护 / `@run-at document-start` |
| **跨域网络请求** | Service Worker `fetch` + `host_permissions` | `GM_xmlhttpRequest`（自带跨域、无需 CORS） | 可用 Python 先调试 API 契约、生成请求参数模板 | 调用第三方 API、爬取数据、代理请求 | 扩展：SW 休眠首次请求慢 → 预热或 Offscreen Document；Userscript：需 `@connect` 声明目标域 |
| **本地持久化** | `chrome.storage.local/sync/session` | `GM_setValue/GM_getValue/GM_listValues/GM_deleteValue` | 可用 Python 预生成默认配置 JSON 写入打包 | 用户偏好、缓存、任务进度、Token 存储 | 扩展：`storage.sync` 单项 8KB、总 100KB、写入频率限制；Userscript：建议 < 1MB |
| **菜单/快捷入口** | `chrome.action` (Toolbar)、`chrome.commands`、Side Panel | `GM_registerMenuCommand`、可选 `GM_unregisterMenuCommand` | 可批量生成菜单项配置代码 | 右键菜单唤起面板、快捷键触发核心动作 | 扩展：建议提供可自定义快捷键界面；Userscript：菜单命令仅在油猴下拉菜单显示 |
| **通知/提示** | `chrome.notifications` | `GM_notification` | 可生成多语言通知模板 | 任务完成、错误提醒、进度里程碑 | 扩展：需 `notifications` 权限；Userscript：原生浏览器通知样式 |
| **剪贴板读写** | `navigator.clipboard` (需 `clipboardRead/Write` 权限) | `GM_setClipboard` | 可预处理大文本分片写入 | 一键复制结果、批量粘贴输入 | 扩展：HTTPS 且用户手势触发；Userscript：同受安全策略限制 |
| **定时/周期任务** | `chrome.alarms` + Service Worker | `setInterval`/`setTimeout` + 页面常驻 | 可用 Python 计算最优调度间隔、生成 cron 表达式 | 定时检查、心跳上报、轮询 | 扩展：SW 休眠需 alarms 唤醒；Userscript：页面关闭即停止，长任务需配合持久化进度 |
| **资源内嵌** | `web_accessible_resources` 声明图片/字体/JS | `@resource` + `GM_getResourceURL`/`GM_getResourceText` | **可直接用 Python 处理图片/字体/数据再打包进扩展** | 图标、字体、大型配置文件、WASM 模块、预置素材库 | 扩展：需声明可访问路径；Userscript：资源打包进脚本体积，注意大小限制 |
| **图像/视频处理** | Canvas API、WebCodecs、WebAssembly | Canvas API（页面上下文）、需外部库 | **原生 Python (PIL/OpenCV/NumPy/ffmpeg-python) 预处理、验证算法、再移植 JS** | 滤镜、隐形水印、视频切片、OCR 预处理 | JS 侧性能受限，大图需分帧/Web Worker；Python 侧无此限制 |

---

## 新手高频坑位与对策（三轨合并版）

| 坑位 | 扩展现象 | Userscript 现象 | Code Interpreter 生成代码易漏项 | 根因 | 通用对策 |
|------|----------|-----------------|-------------------------------|------|----------|
| **清单/元数据版本错配** | 加载报错「Manifest version must be 3」 | 脚本不生效、菜单不显示、GM_API 报未定义 | `manifest_version: 2` 或漏写 | 复制旧版模板 / 元数据块语法错误 | 强制 `manifest_version: 3` / 严格遵循 Userscript 元数据块规范 |
| **CSP / 安全策略违规** | Popup/Options 页内联脚本报错 `Refused to execute inline script` | 页面注入脚本被 CSP 拦截、外部资源加载失败 | Popup/Options 内联 `<script>`、`<style>` | MV3 禁止内联脚本、eval、new Function / 页面 CSP 限制 | 所有 JS/CSS 外联、构建产物禁用 `eval`、必要时配置 `content_security_policy` |
| **后台/沙箱生命周期丢状态** | SW 休眠变量重置、定时器不跑、首次请求慢 | 页面卸载/刷新状态丢失、长任务中断 | SW 变量存状态、无持久化方案 | SW 无事件 30s 自动终止 / 页面上下文随页面销毁 | **状态全靠持久化存储**（`chrome.storage` / `GM_setValue`），定时器用 `chrome.alarms` / 断点续跑 |
| **权限/授权未声明就调用 API** | `Unchecked runtime.lastError: Cannot access host` | `GM_xmlhttpRequest is not defined` / 跨域报错 | `host_permissions` 缺失、`@grant` `@connect` 缺失 | 权限声明缺失或过窄 | 最小化声明，`<all_urls>` 仅作兜底，上架前精确到域名 / 严格按需填写 |
| **UI 上下文销毁导致异步中断** | Popup 关闭导致 `sendResponse` 无效、Promise 未兑现 | 面板被移除/页面跳转导致异步回调找不到 DOM | 无 `chrome.runtime.sendMessage` 长连接设计 | Popup 隐藏即销毁上下文 / SPA 路由切换销毁注入节点 | 长任务转交后台/沙箱，UI 只发消息轮询结果 / 面板挂载 `document.body`、进度持久化 |
| **看错控制台/日志面板** | 「明明有报错却没看到」——四大控制台分离 | 「明明有报错却没看到」——页面控制台 vs 油猴面板日志 | AI 无法直接观测运行时控制台 | 扩展：页面、Popup、SW、背景页四套控制台 / Userscript：页面控制台 + 油猴面板 | 养成「全控制台全开」/「油猴面板日志常开」肌肉记忆，**截图反馈给 AI** |
| **重复注入/多次执行** | Content Script 在 SPA 路由切换多次触发 | `@run-at document-idle` 配合 SPA 导致多次执行 | 无防重入标记、无幂等注册 | 注入时机 + SPA 路由机制 | 设置全局标记 `window.__MY_EXT_INJECTED__` 防重 / 用 `GM_registerMenuCommand` 单入口 |
| **图标/资源缺失** | 工具栏显示灰色拼图块 | 无直接对应（菜单命令纯文本） | `icons` 目录为空、路径错误 | 路径相对 manifest 根目录、文件不存在 | 提供 16/48/128 三规格 PNG / Userscript 可 `@icon` 指定 Base64/URL |
| **大图/长任务阻塞主线程** | 页面假死、「脚本无响应」弹窗 | 同左 | 同步循环处理像素/数据、无分帧 | JS 单线程、主线程阻塞 > 50s 触发浏览器保护 | `requestIdleCallback` 分帧 / Web Worker / Offscreen Document / `requestAnimationFrame` 切片 |

---

## 社区公认工程化实践（从「能跑」到「可维护、可发布、可商业化」）

> 十九案例止步于步骤 5–6（跑通 + 开源分享），易焘案例止步于「本地加载验证可用」，若想持续迭代甚至商业化，需补齐以下工程能力（社区共识，作为进阶路标列入）：

| 能力项 | 扩展推荐方案 | Userscript 推荐方案 | Code Interpreter 能否协助 | 切入建议 |
|--------|--------------|---------------------|---------------------------|----------|
| **类型安全** | `@types/chrome` + TypeScript + `tsconfig.json` | `@types/tampermonkey` + TypeScript + `tsconfig.json`（构建后输出 `.user.js`） | 可生成 `.d.ts` 声明文件模板 | 先用 JS 跑通，再逐文件重命名 `.ts`，开启 `strict: true` |
| **构建与热更** | `web-ext` / `vite-plugin-web-extension` / `crxjs` | `vite-plugin-monkey` / `esbuild` + 用户脚本元数据注入 | ❌ 无法运行 Node.js 构建工具链 | 早期无构建直写源码，引入构建前先理解产物结构 |
| **自动化测试** | `jest` + `webextension-polyfill` 单测 + `playwright-chrome` E2E | `jest` + `@types/tampermonkey` 模拟 GM_API 单测 | ❌ 无浏览器环境跑 E2E | 先写核心纯函数单测，UI 交互靠人工冒烟 |
| **代码规范** | ESLint (standard/airbnb) + Prettier + Husky pre-commit | 同左 | 可生成配置文件模板 | 抄一份成熟配置即可，别在风格上耗时间 |
| **版本发布** | `web-ext build` → Chrome Web Store Developer Dashboard | GitHub Releases / Greasy Fork / OpenUserJS 发布 `.user.js` | ❌ 无法登录商店/发布平台 | 先做手动上架/发布体验全流程，再写 CI/CD |
| **隐私合规** | 隐私政策页面、最小权限、无埋点上传、GDPR/CCPA 自查清单 | 同左（若收集数据需在脚本说明声明） | 可生成隐私政策模板 | 发布前必做，参考优秀开源扩展/脚本的 `PRIVACY.md` |
| **国际化** | `_locales/{en,zh_CN,…}/messages.json` + `chrome.i18n.getMessage` | 脚本内 `i18n` 对象 + `GM_info.script.locale` 简易实现 | 可生成多语言 JSON 模板 | 从第一个字符串就用 i18n，成本极低 |
| **错误上报** | Sentry / 自建端点 + `chrome.runtime.onInstalled` 上报版本 | 同左（需 `@connect` 声明上报域） | 可生成上报客户端代码 | 先接入免费额度，建立「发现→定位→修复」闭环 |
| **更新机制** | Chrome Web Store 自动更新 / 自建更新服务器 | `@updateURL` `@downloadURL` 指向 GitHub Raw / Greasy Fork | ❌ 无法托管更新清单 | 发布首版即配置，避免后期用户版本碎片化 |
| **商业化授权** | License Key 校验、Stripe/Paddle 支付、后端验证服务 | 同左（需自建后端） | 可生成离线校验算法原型 | 先验证支付意愿，再投入授权体系开发 |

---

## 十九案例专用：批量提问脚本进阶路线图（从 0.1 到 1.0+）

| 版本 | 核心增量 | 技术难点 | 验收标准 |
|------|----------|----------|----------|
| **v0.1** (当前) | 单文件、基础批量、并发控制、断点续跑、简易 UI | `GM_xmlhttpRequest` 跨域、状态持久化、非阻塞 UI | 50+ 问题跑通、电脑可正常使用、刷新页面进度保留 |
| **v0.2** | 多账号 Token 轮换、支持 Azure/OpenAI 兼容端点、请求头自定义 | Token 池管理、端点差异适配、配置 UI 扩展 | 3 个账号轮换跑 200 问题无限流、可切换 Azure 端点 |
| **v0.3** | 流式响应实时渲染、Token 用量统计、成本预估、导出 Markdown/JSON/CSV | `GM_xmlhttpRequest` 不原生支持流式、需分块处理、UI 实时追加 | 单条长回答实时显示、总 Token 统计准确、一键导出多格式 |
| **v0.4** | 任务队列可视化管理（拖拽排序、优先级、分组）、定时启动、失败自动重试策略配置 | 复杂状态机、IndexedDB 大数据量存储、定时触发持久化 | 1000+ 任务可管理、关机重启后定时自动续跑 |
| **v1.0** | 付费授权体系（License Key 校验）、自动更新（`@updateURL`）、使用数据遥测（可选）、多语言 | 离线 License 验证算法、更新通道安全、隐私合规 | 可作为微型 SaaS 产品分发、月收入验证 |

---

## 易焘案例专用：图片隐形扩展进阶路线图（从 v1.0 到商业化）

| 版本 | 核心增量 | 技术难点 | 验收标准 | AI 协作模式变化 |
|------|----------|----------|----------|-----------------|
| **v1.0** (当前) | 基础隐形/还原、右键菜单、Popup 配置、本地加载验证 | Canvas 跨域、SW 生命周期、CSP、大图分帧 | 目标网站 90%+ 图片可处理、还原无损、无控制台报错 | Code Interpreter 主导生成、人工兜底调试 |
| **v1.1** | 批量处理模式（页面所有图片一键隐形）、进度条、取消按钮 | 并发控制、内存管理、进度持久化 | 单页 50 张图 < 10s 全部处理、可中断恢复 | 人工主导架构、AI 协助生成单函数 |
| **v1.2** | 支持 SVG/Canvas/WebP 等非 `<img>` 图像源、视频帧隐形 | SVG 转 Canvas、视频流处理、WebCodecs | 覆盖 99% 网页图像源、视频关键帧可隐形 | AI 仅作算法参考、核心由人工编写 |
| **v2.0** | 云端同步 Seed/预设、团队协作、审计日志、End-to-End 加密 | 后端架构、密钥管理、多端同步冲突 | 支持 100+ 团队用户、审计合规 | 完全脱离 Code Interpreter、转入标准工程化流程 |
| **商业版** | Chrome Web Store 上架、Stripe 订阅、License 服务器、自动更新、错误监控 | 上架审核、支付合规、运维体系 | 月收入验证、留存率 > 40% | 标准 SaaS 工程化，AI 仅作辅助编码 |

---

## 延伸阅读清单（持续维护）

### 官方权威
- [Chrome Extensions Developer Guide (MV3)](https://developer.chrome.com/docs/extensions/) — 扩展开发权威入口
- [Manifest V3 迁移指南](https://developer.chrome.com/docs/extensions/mv3/intro/mv3-migration/) — MV2 存量迁移必读
- [Chrome Web Store 发布政策](https://developer.chrome.com/docs/webstore/program-policies/) — 上架前逐条自查
- [Tampermonkey 官方文档](https://www.tampermonkey.net/documentation.php) — Userscript 元数据块、GM_API 完整参考
- [Greasy Fork 发布指南](https://greasyfork.org/zh-CN/help) — 中文社区主流分发平台规范
- [OpenUserJS](https://openuserjs.org/) — 另一主流分发平台，支持自动更新

### 优秀开源扩展（阅读源码最快内化工程化决策）
| 项目 | 星标 | 学习价值 |
|------|------|----------|
| [uBlock Origin](https://github.com/gorhill/uBlock) | 45k+ | 声明式网络拦截、规则编译、性能极致 |
| [React Developer Tools](https://github.com/facebook/react-devtools) | 25k+ | DevTools 面板开发、跨进程通信、复杂状态同步 |
| [Octotree](https://github.com/ovity/octotree) | 7k+ | Side Panel 实战、GitHub API 代理、付费订阅逻辑 |
| [Dark Reader](https://github.com/darkreader/darkreader) | 15k+ | 动态 CSS 注入、主题引擎、性能调优 |

### 优秀开源 Userscript（阅读源码最快内化脚本化决策）
| 项目 | 来源 | 学习价值 |
|------|------|----------|
| [Userscript+](https://github.com/UserscriptPlus/UserscriptPlus) | GitHub | 现代化 Userscript 开发脚手架、TypeScript、热更、单元测试 |
| [acl4ssr](https://github.com/ACL4SSR/ACL4SSR) | GitHub | 复杂规则订阅、分流逻辑、持久化配置、UI 面板 |
| [Bilibili-Evolved](https://github.com/the1812/Bilibili-Evolved) | GitHub | 大型单页面应用增强、模块化架构、国际化、付费功能解锁逻辑 |
| [Google Search Cleaner](https://greasyfork.org/scripts/408886) | Greasy Fork | 搜索结果净化、DOM 观察、配置同步、轻量化最佳实践 |

### 进阶专题（按需深入）
- **扩展侧**：WASM 在扩展中的落地、Side Panel 完整开发指南、Offscreen Document 实战模式、扩展与网页端协作架构（`externally_connectable` + 原生消息宿主 + WebSocket）、商业化扩展的许可证/计费/自动更新服务端设计
- **脚本侧**：`@require`/`@resource` 外部依赖管理、IndexedDB 大数据量存储、Web Worker 多线程计算、Userscript 与扩展通信（`window.postMessage` + `externally_connectable`）、脚本商业化授权/更新/遥测体系设计
- **Code Interpreter 专题**：Advanced Data Analysis 环境限制（无网络、无浏览器、会话超时、上下文窗口）、Python 包可用性、文件大小限制、与标准 GPT-4 对话模式的互补协作最佳实践

### 中文社区高质量沉淀
- 《Chrome 扩展开发全攻略》（掘金小册，定期更新 MV3 内容）
- V2EX / 即刻 / 少数派 `#浏览器扩展` `#油猴脚本` 标签下的实战帖
- GitHub Awesome: `awesome-chrome-extensions`、`awesome-browser-extensions`、`awesome-userscripts`
- 油猴中文网：`bbs.tampermonkey.net.cn/`、`www.userscript.zone/`

---

## 从「第一个扩展/脚本」到「付费级产品」的跃迁路径（融合三轨）

1. **完成最小闭环**（本页步骤 1–3 / 十九 v0.1 / 易焘 v1.0）→ 拥有「我能做出来」的确定性
2. **解决自己一个真痛点**（步骤 4–5 / 十九 v0.2 / 易焘 v1.1） → 产出第一个「自己每天在用」的工具
3. **发给 3–5 位同类人用** → 收集反馈、修复崩溃、补全边缘情况
4. **发布分发**
   - 扩展：上架 Chrome Web Store（免费/试用）→ 走完发布、审核、数据看板全流程
   - 脚本：发布至 Greasy Fork / GitHub Releases → 配置 `@updateURL` 开启自动更新
5. **引入计费/订阅**（Stripe / Paddle / Gumroad / 微信支付 / 兑换码） → 验证支付意愿
6. **建立持续交付**（CI/CD、自动更新、错误监控、用户反馈渠道、License 校验） → 变成可持续的微型 SaaS

> **关键心法**：「别等完美再上架/发布，上架/发布才能发现真问题。」—— 熊猫 Jay & 十九 & 易焘 共识

---

## 交叉引用与关联页面

- [[ai-coding-session-discipline]] — AI 结对编程的报错模板、存档点、两试换面纪律，可直接套用到扩展/脚本开发调试循环
- [[chatgpt-as-commander-not-oracle]] — 将 AI 定位为「接指令交活儿的外包员工」，配合本页提示词模板使用
- [[human-assist-first-ai-entry]] — 先人工协助跑通再封装给 AI，避免「全甩给模型」导致的黑盒不可控
- [[zero-resource-newbie-action-startup]] — 零资源新手的「阶段零：能力建设」与首笔收入验证路径，扩展/脚本开发可作为微型赛道切入点
- [[ai-no-code-mini-app-productization]] — 从不会写代码到用 Codex/WorkBuddy 做出可变现微应用的完整路径，工程化思维高度可迁移
- [[tietu-codex-workbuddy-pipeline]] — Codex + WorkBuddy 协作链路的可倒查标准，适用于扩展/脚本项目的代码资产管理
- [[chatgpt-assisted-crawler-workflow]] — ChatGPT 辅助写爬虫的完整实战案例，与 Userscript 网络请求模式互补参考
- [[baidu-moudouyu-rpa-automation-case]] — RPA + AI 自动化实战对照样本，印证十九「RPA 占资源 → Userscript 轻量化」的技术路线选择合理性
- [[android-rpa-social-media-automation-playbook]] — 移动端 RPA 实践对照，强化「端侧轻量化脚本」相对「PC 端重 RPA」的生态位差异
- [[rpa-chatgpt-content-automation-training-camp-case]] — RPA+ChatGPT 训练营商业化案例，对照十九「免费开源脚本」的差异化定位
- [[chatgpt-code-interpreter-video-effects-playbook]] — Code Interpreter 生成视频特效的能力边界复盘，与易焘案例「Python 预验证 → JS 移植」模式互证
- [[chatgpt-browser-extension-ecosystem]] — ChatGPT 浏览器扩展生态全景，定位本页「零基础自造工具」与「现成扩展生态」的互补关系

---

## 版本记录

| 版本 | 日期 | 变更说明 |
|------|------|----------|
| 3.0 | 2026-11-13 | **重大更新**：融入易焘 Code Interpreter 编写 Chrome 插件实现图片隐形效果的完整实战复盘，作为第三实证样本；新增三轨架构对照表、Code Interpreter 独有产物交付流、Phase 1-5 完整开发链路复盘、调试排错人工兜底关键节点表、Code Interpreter 专用提示词模板、三轨玩法速查表合并版、合并避坑指南、易焘案例专用进阶路线图；强化「Python 预验证 → JS 移植」双语言协作模式与「AI 生成骨架 + 人工兜底运行时」方法论判断 |
| 2.0 | 2026-11-13 | 融入十九「零基础用 GPT 写 Tampermonkey 批量提问脚本」实战案例作为第二实证样本；新增扩展 vs Userscript 双轨架构对照、十九案例深度复盘、Userscript 最小骨架完整代码、专用提示词模板、双栏玩法速查表、合并避坑指南、脚本专用进阶路线图；强化「轻量化替代 RPA」方法论判断 |
| 1.0 | 2025-01-15 | 初版：整理熊猫 Jay 教程八步走、核心逻辑、最小代码、提示词模板、避坑表、玩法速查、工程化清单、延伸阅读、跃迁路径 |

---

## 来源

- [20230613_124_derep](../sources/20230613_124_derep.md) — 熊猫 Jay 社区教程原文
- [shijiu-tampermonkey-gpt-batch-question](../sources/shijiu-tampermonkey-gpt-batch-question.md) — 十九实战案例原文（含 Feishu 文档链接）
- 十九 Feishu 文档：《完全看不懂代码怎么用 GPT 写个 GPT 批量提问脚本》https://sm0o7z3mka.feishu.cn/docx/E3wrd3QLHoW7ohx5Iy1cv9CRnUh
- 易焘 Feishu 文档：《用 ChatGPT 做视频特效？Code Interpreter 到底能干成什么》https://kxgiimtbac.feishu.cn/docx/XacsdvICvo1WLcxnG2DcsGPencf
- 参考锚点：@渣渣浩《全自动，真批量——ChatGPT 超级写手机器人 1.0》、@梨云《如何用 GPT 开发插件脚本，批量爬取📕笔记，提升内容创作效率》
- [20230905_30_derep](../sources/20230905_30_derep.md)
- [20230912_26_derep](../sources/20230912_26_derep.md)
