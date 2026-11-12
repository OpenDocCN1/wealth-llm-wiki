---
title: 零基础借助 AI 对话机器人从头构建首款浏览器扩展完整入门教程
description: 基于熊猫 Jay 社区分享的入门教程，梳理从零基础出发、借助 AI 对话机器人完成首个浏览器扩展的完整路径：小案例建立手感、核心逻辑拆解、示例代码落地、常见玩法与避坑指南、社区公认实践及延伸阅读清单。
category: agent-engineering
tags:
- 浏览器扩展
- AI辅助开发
- 零基础入门
- ChatGPT
- 副业技能
- 工具化项目
date: 2025-01-15
updated: '2026-11-13'
---

## 概览

本页面整理自熊猫 Jay 在社区发布的《零基础也能做出你的首款浏览器扩展？答案可能比你想的轻松》教程。教程面向完全没有编程基础的人群，展示如何借助 AI 对话机器人（如 ChatGPT、Claude 等）从零构建出可用的浏览器扩展，并给出完整的学习路径与实操框架。

> **核心主张**：浏览器扩展开发的门槛被高估了。只要掌握「向 AI 提问→拿到代码→在浏览器加载→验证调试」这一最小闭环，零基础也能在极短时间内跑通首个扩展，进而具备继续打磨成付费级商业产品的能力。

## 学习路径八步走

教程将入门过程拆解为八个可执行的里程碑，按依赖顺序排列：

| 步骤 | 目标 | 关键动作 | 交付物 |
|------|------|----------|--------|
| 1 | **建立手感** | 跑通一个最小可用扩展（如：页面背景变色、右键菜单复制标题） | 能在 `chrome://extensions` 加载并生效的文件夹 |
| 2 | **拆清核心逻辑** | 理解 Manifest V3 结构、Service Worker、Content Script、Popup、权限声明四大核心概念 | 能用自己的话讲清各部分职责与通信方式 |
| 3 | **落地示例代码** | 按需求让 AI 生成完整目录结构与代码，逐文件保存、修正报错 | 可运行、可阅读、可修改的完整工程 |
| 4 | **掌握常见玩法** | 覆盖：DOM 注入、网络请求拦截/修改、本地存储、右键菜单、快捷键、弹窗交互、跨域请求、定时任务 | 至少实现 2–3 个玩法的最小 Demo |
| 5 | **绕开新手坑** | Manifest 版本错配、CSP 策略、Service Worker 生命周期、跨域未声明权限、Popup 非持久化、控制台看错位置 | 一份个人避坑清单 |
| 6 | **AI 生成核心代码** | 固化提示词模板：角色设定、输入输出契约、增量修改约束、报错上下文回喂 | 可复用的提示词资产库 |
| 7 | **对齐社区实践** | 学习版本管理、自动化构建、类型安全、测试策略、发布流程、隐私合规 | 能阅读优秀开源扩展源码并理解工程化决策 |
| 8 | **延伸阅读清单** | 官方文档、优秀开源项目、进阶专题（MV3 迁移、WASM、Side Panel、Offscreen Document） | 持续更新的个人知识库入口 |

## 核心逻辑速览（Manifest V3 视角）

```mermaid
graph LR
    A[manifest.json<br/>声明入口、权限、图标] --> B[Service Worker<br/>后台事件总线、跨域代理、持久化存储]
    A --> C[Content Script<br/>注入页面 DOM、监听/修改页面行为]
    A --> D[Popup / Side Panel<br/>用户交互入口、状态展示]
    B <---> C[chrome.runtime.sendMessage<br/>chrome.tabs.sendMessage]
    B <---> D[chrome.runtime.sendMessage]
    C --> E[页面 DOM / 网络请求]
```

**四大核心组件职责速记**：

| 组件 | 生命周期 | 能做什么 | 不能做什么 |
|------|----------|----------|------------|
| **Service Worker** | 事件驱动、空闲自动休眠 | 跨域请求、定时器、存储、扩展级事件监听、Badge 更新 | 直接操作页面 DOM、访问 `window`/`document` |
| **Content Script** | 随页面加载/卸载 | 读写页面 DOM、注入样式/脚本、拦截页面内事件 | 直接调用扩展 API（需通过消息转发） |
| **Popup** | 点击打开、失焦即销毁 | 交互 UI、触发后台任务、展示即时状态 | 长时间运行任务、后台持久化 |
| **Side Panel** | 用户固定后常驻 | 类 Popup 但可持久化、适合长表单/列表 | 移动端不可用（截至 2024） |

## 示例代码最小闭环（手把手可复现）

> 以下结构为教程推荐的「第一个扩展」标准目录，照抄即可跑通。

```
my-first-extension/
├── manifest.json          # 声明文件（MV3）
├── background.js          # Service Worker
├── content.js             # Content Script
├── popup.html             # 弹窗结构
├── popup.js               # 弹窗逻辑
├── popup.css              # 弹窗样式
└── icons/
    ├── icon16.png
    ├── icon48.png
    └── icon128.png
```

**manifest.json 关键字段模板**：

```json
{
  "manifest_version": 3,
  "name": "My First Extension",
  "version": "0.1.0",
  "description": "零基础+AI 跑通的第一个扩展",
  "icons": { "16": "icons/icon16.png", "48": "icons/icon48.png", "128": "icons/icon128.png" },
  "action": { "default_popup": "popup.html", "default_title": "点我" },
  "background": { "service_worker": "background.js", "type": "module" },
  "content_scripts": [{
    "matches": ["<all_urls>"],
    "js": ["content.js"],
    "run_at": "document_idle"
  }],
  "permissions": ["storage", "activeTab", "scripting"],
  "host_permissions": ["<all_urls>"]
}
```

**background.js 最小骨架**：

```javascript
// background.js
chrome.runtime.onInstalled.addListener(() => {
  console.log('[Ext] Installed');
  chrome.storage.local.set({ counter: 0 });
});

chrome.runtime.onMessage.addListener((msg, sender, sendResponse) => {
  if (msg.type === 'INC') {
    chrome.storage.local.get('counter', ({ counter = 0 }) => {
      const next = counter + 1;
      chrome.storage.local.set({ counter: next });
      sendResponse({ counter: next });
    });
    return true; // 异步回调必须返回 true
  }
});
```

**content.js 最小骨架**：

```javascript
// content.js
console.log('[Content] Injected');

// 示例：监听来自 Popup 的指令，修改页面背景
chrome.runtime.onMessage.addListener((msg, sender, sendResponse) => {
  if (msg.type === 'TOGGLE_BG') {
    document.body.style.backgroundColor = document.body.style.backgroundColor === 'lightyellow' ? '' : 'lightyellow';
    sendResponse({ ok: true });
  }
});
```

**popup.html + popup.js 交互闭环**：

```html
<!-- popup.html -->
<!DOCTYPE html>
<html>
<head><meta charset="utf-8"><link rel="stylesheet" href="popup.css"></head>
<body>
  <button id="btn">切换背景色</button>
  <div id="counter">计数: 0</div>
  <script src="popup.js"></script>
</body>
</html>
```

```javascript
// popup.js
const btn = document.getElementById('btn');
const counterEl = document.getElementById('counter');

btn.addEventListener('click', () => {
  // 1. 通知 content script 改背景
  chrome.tabs.query({ active: true, currentWindow: true }, ([tab]) => {
    chrome.tabs.sendMessage(tab.id, { type: 'TOGGLE_BG' });
  });
  // 2. 通知 background 计数+1
  chrome.runtime.sendMessage({ type: 'INC' }, (resp) => {
    if (resp?.counter !== undefined) counterEl.textContent = `计数: ${resp.counter}`;
  });
});

// 初始化读取计数
chrome.runtime.sendMessage({ type: 'GET' }, (resp) => {
  if (resp?.counter !== undefined) counterEl.textContent = `计数: ${resp.counter}`;
});
```

**加载验证步骤**：

1. 打开 `chrome://extensions` → 开启右上角「开发者模式」
2. 点击「加载已解压的扩展程序」→ 选择 `my-first-extension` 文件夹
3. 任意页面点击工具栏图标 → 弹窗出现 → 点击按钮 → 页面背景变黄、计数 +1 → 成功

## AI 协作提示词模板（可直接拿走）

教程沉淀的三套高频提示词，覆盖「新建→改错→加特性」全链路。

### 角色设定与项目初始化

```markdown
你是一位资深浏览器扩展工程师，精通 Manifest V3、TypeScript、Webpack/Vite 构建、Chrome Extension API。
任务：帮我从零生成一个完整的扩展工程骨架。
需求：{在此用自然语言描述核心功能，如：点击图标弹窗显示当前页面标题、URL，并提供一键复制按钮}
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

### 报错上下文回喂（五要素模板，参考 [[ai-coding-session-discipline]]）

```markdown
## 报错上下文（请一次性贴全）
1. **现象**：点击扩展图标无反应 / 控制台红字 / 功能不生效
2. **复现步骤**：最小步骤（如：刷新页面→点击图标→打开 Popup 控制台）
3. **完整报错堆栈**：`chrome-extension://xxx/popup.js:12 Uncaught TypeError...`
4. **当前相关代码**：贴出 manifest.json、background.js、popup.js 完整内容
5. **环境**：Chrome 版本、操作系统、是否开启开发者模式
```

### 增量新增特性（单变量原则）

```markdown
在现有工程基础上新增功能：{如：右键菜单「复制为 Markdown 链接」}
约束：
- 仅修改/新增必要文件，其余文件保持不动
- 新增权限在 manifest 中显式声明并解释理由
- 遵循现有代码风格、命名约定、错误处理模式
- 给出修改后的完整文件内容，并标注变更行
```

## 常见玩法速查表（从教程与社区实践归纳）

| 玩法 | 核心 API | 典型场景 | 难点提示 |
|------|----------|----------|----------|
| **DOM 注入/改造** | `document.createElement`、`MutationObserver` | 页面去广告、自定义样式、插入按钮 | SPA 路由切换导致脚本失效 → 用 `run_at: document_idle` + `MutationObserver` 守护 |
| **网络请求拦截/修改** | `chrome.webRequest` (MV2) / `chrome.declarativeNetRequest` (MV3) | 重定向、屏蔽追踪、注入 Header | MV3 规则上限 3 万条、需静态声明、动态更新需 `updateDynamicRules` |
| **跨域代理** | `fetch` 在 Service Worker 中 + `host_permissions` | 调用无 CORS 的第三方 API | SW 休眠导致首次请求超时 → 预热或用 `offscreen document` |
| **本地持久化** | `chrome.storage.local/sync/session` | 用户偏好、缓存、离线队列 | `storage.sync` 单项 8KB、总 100KB、写入频率限制 |
| **右键菜单** | `chrome.contextMenus.create` | 选中文字翻译、搜索、生成二维码 | 需 `contextMenus` 权限、仅在用户右键时创建以减少噪音 |
| **键盘快捷键** | `chrome.commands` + `manifest.json` 声明 | 全局/页面级触发核心动作 | 建议提供可自定义界面、避免与浏览器/系统冲突 |
| **Side Panel** | `chrome.sidePanel.setPanelBehavior` + `open` | 替代 Popup 的长驻交互面板 | 仅桌面端、需用户主动固定、入口在工具栏右侧 |
| **Offscreen Document** | `chrome.offscreen.createDocument` | 音频播放、WASM、长时间计算、DOM 解析 | 生命周期自管、需在 manifest 声明 `offscreen` 理由 |

## 新手高频坑位与对策（避坑指南）

| 坑位 | 现象 | 根因 | 对策 |
|------|------|------|------|
| **Manifest 版本写错** | 加载报错「Manifest version must be 3」 | 复制了 MV2 模板 | 强制 `manifest_version: 3`，参考官方迁移指南 |
| **CSP 违规** | Popup/Options 页内联脚本报错 `Refused to execute inline script` | MV3 禁止内联脚本、eval、new Function | 所有 JS 外联、构建产物禁用 `eval`、必要时配置 `content_security_policy` |
| **Service Worker 休眠丢状态** | 变量重置、定时器不跑、首次请求慢 | SW 无事件 30s 自动终止 | 状态全靠 `chrome.storage`，定时器用 `chrome.alarms`，跨域代理预热或迁移到 Offscreen |
| **权限未声明就调用 API** | `Unchecked runtime.lastError: Cannot access host` | `host_permissions` 缺失或过窄 | 最小化声明，`<all_urls>` 仅作兜底，上架前精确到域名 |
| **Popup 关闭导致异步中断** | `sendResponse` 无效、Promise 未兑现 | Popup 隐藏即销毁上下文 | 长任务转交 SW/Offscreen，Popup 只发消息轮询结果 |
| **看错控制台** | 「明明有报错却没看到」 | 分别有：页面控制台、Popup 控制台、SW 控制台（Service Worker 链接）、背景页控制台 | 养成「四个控制台全开」肌肉记忆 |
| **Content Script 重复注入** | 同一页面执行多次、变量冲突 | `run_at` 时机 + SPA 路由触发多次 `document_idle` | 设置全局标记 `window.__MY_EXT_INJECTED__` 防重、或用 `chrome.scripting.executeScript` 手动控制 |
| **图标资源缺失** | 工具栏显示灰色拼图块 | `icons` 字段路径错误或文件不存在 | 提供 16/48/128 三规格 PNG，路径相对 manifest 根目录 |

## 社区公认工程化实践（从「能跑」到「可维护、可发布」）

教程指出：跑通第一个扩展只是起点，若想持续迭代甚至商业化，需补齐以下工程能力（社区共识，非教程原创，但作为进阶路标列入）：

| 能力项 | 推荐方案 | 切入建议 |
|--------|----------|----------|
| **类型安全** | `@types/chrome` + TypeScript + `tsconfig.json` | 先用 JS 跑通，再逐文件重命名 `.ts`，开启 `strict: true` |
| **构建与热更** | `web-ext` / `vite-plugin-web-extension` / `crxjs` | 早期无构建直写源码，引入构建前先理解产物结构 |
| **自动化测试** | `jest` + `webextension-polyfill` 单测 + `playwright-chrome` E2E | 先写核心纯函数单测，UI 交互靠人工冒烟 |
| **代码规范** | ESLint (standard/airbnb) + Prettier + Husky pre-commit | 抄一份成熟配置即可，别在风格上耗时间 |
| **版本发布** | `web-ext build --overwrite-dest` → Chrome Web Store Developer Dashboard | 先做手动上架体验全流程，再写 CI/CD |
| **隐私合规** | 隐私政策页面、最小权限、无埋点上传、GDPR/CCPA 自查清单 | 上架前必做，参考优秀开源扩展的 `PRIVACY.md` |
| **国际化** | `_locales/{en,zh_CN,…}/messages.json` + `chrome.i18n.getMessage` | 从第一个字符串就用 i18n，成本极低 |
| **错误上报** | Sentry / 自建端点 + `chrome.runtime.onInstalled` 上报版本 | 先接入免费额度，建立「发现→定位→修复」闭环 |

## 延伸阅读清单（持续维护）

### 官方权威
- [Chrome Extensions Developer Guide (MV3)](https://developer.chrome.com/docs/extensions/) — 权威入口，按「开发→测试→发布」三阶段阅读
- [Manifest V3 迁移指南](https://developer.chrome.com/docs/extensions/mv3/intro/mv3-migration/) — MV2 存量迁移必读
- [Chrome Web Store 发布政策](https://developer.chrome.com/docs/webstore/program-policies/) — 上架前逐条自查

### 优秀开源扩展（阅读源码最快内化工程化决策）
| 项目 | 星标 | 学习价值 |
|------|------|----------|
| [uBlock Origin](https://github.com/gorhill/uBlock) | 45k+ | 声明式网络拦截、规则编译、性能极致 |
| [React Developer Tools](https://github.com/facebook/react-devtools) | 25k+ | DevTools 面板开发、跨进程通信、复杂状态同步 |
| [Octotree](https://github.com/ovity/octotree) | 7k+ | Side Panel 实战、GitHub API 代理、付费订阅逻辑 |
| [Dark Reader](https://github.com/darkreader/darkreader) | 15k+ | 动态 CSS 注入、主题引擎、性能调优 |
| [Tampermonkey](https://www.tampermonkey.net/) | — | 用户脚本引擎实现、沙箱隔离、兼容性处理 |

### 进阶专题（按需深入）
- **WASM 在扩展中的落地**：将核心算法（加密、压缩、OCR）编译为 WASM，在 Offscreen Document 运行
- **Side Panel 完整开发指南**：从 `side_panel.setOptions` 到响应式布局、键盘无障碍
- **Offscreen Document 实战模式**：音频录制、视频截帧、长计算、第三方库沙箱
- **扩展与网页端协作架构**：`externally_connectable` + 原生消息宿主 + WebSocket 长连接
- **商业化扩展的许可证、计费、自动更新服务端设计**

### 中文社区高质量沉淀
- 《Chrome 扩展开发全攻略》（掘金小册，定期更新 MV3 内容）
- V2EX / 即刻 / 少数派 #浏览器扩展 标签下的实战帖
- GitHub Awesome: `awesome-chrome-extensions`、`awesome-browser-extensions`

## 从「第一个扩展」到「付费级产品」的跃迁路径

教程文末给出的心理建设与行动地图：

1. **完成最小闭环**（本页步骤 1–3）→ 拥有「我能做出来」的确定性
2. **解决自己一个真痛点**（步骤 4–5）→ 产出第一个「自己每天在用」的工具
3. **发给 3–5 位同类人用** → 收集反馈、修复崩溃、补全边缘情况
4. **上架 Chrome Web Store**（免费/试用） → 走完发布、审核、数据看板全流程
5. **引入计费/订阅**（Stripe / Paddle / Gumroad / 微信支付） → 验证支付意愿
6. **建立持续交付**（CI/CD、自动更新、错误监控、用户反馈渠道） → 变成可持续的微型 SaaS

> **关键心法**：「别等完美再上架，上架才能发现真问题。」—— 教程作者原话

## 交叉引用与关联页面

- [[ai-coding-session-discipline]] — AI 结对编程的报错模板、存档点、两试换面纪律，可直接套用到扩展开发调试循环
- [[chatgpt-as-commander-not-oracle]] — 将 AI 定位为「接指令交活儿的外包员工」，配合本页提示词模板使用
- [[human-assist-first-ai-entry]] — 先人工协助跑通再封装给 AI，避免「全甩给模型」导致的黑盒不可控
- [[zero-resource-newbie-action-startup]] — 零资源新手的「阶段零：能力建设」与首笔收入验证路径，扩展开发可作为微型赛道切入点
- [[ai-no-code-mini-app-productization]] — 从不会写代码到用 Codex/WorkBuddy 做出可变现微应用的完整路径，工程化思维高度可迁移
- [[tietu-codex-workbuddy-pipeline]] — Codex + WorkBuddy 协作链路的可倒查标准，适用于扩展项目的代码资产管理

## 版本记录

| 版本 | 日期 | 变更说明 |
|------|------|----------|
| 1.0 | 2025-01-15 | 初版：整理教程八步走、核心逻辑、最小代码、提示词模板、避坑表、玩法速查、工程化清单、延伸阅读、跃迁路径 |

## 来源

- [20230613_124_derep](../sources/20230613_124_derep.md)
