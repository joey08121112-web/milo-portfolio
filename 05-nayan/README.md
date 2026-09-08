# 纳言 NaYan

> 跨 AI 工具的会话建议收集器——从 5 个 AI 编码代理中一键提取好建议到统一待办。

## 产品简介

纳言（NaYan）是一个 Tauri 2 桌面应用，解决一个真实痛点：**同时使用多个 AI 编码代理时，好建议分散在不同会话里，手动复制极易遗忘**。

支持的 AI 工具：Claude Code · Codex · ZCode · OpenCode · DeepSeek Harness · 以及 15 个 AI 聊天网站（通过浏览器扩展）。

## 核心功能

- **全局快捷键捕获**：Carbon FFI 实现的全局热键，任意应用中一键捕获
- **AX 无障碍文本读取**：通过 macOS Accessibility API 读取当前 AI 对话文本
- **OCR 回退**：对 AX 失效的应用（如 ZCode/Electron）回退到 Vision 框架 OCR
- **浏览器扩展**：Chrome MV3 扩展 v0.2.0，Box-select 框选捕获（Cmd+Shift+Y），支持 15 个 AI 站点
- **三栏工作区**：毛玻璃侧边栏（项目树）+ 卡片流 + 详情面板
- **本地 SQLite 存储**：rusqlite 驱动，数据完全本地

## 技术栈

| 层级 | 技术 |
|------|------|
| 框架 | Tauri 2 |
| 后端 | Rust + rusqlite |
| 前端 | HTML / CSS / JS |
| 热键 | Carbon RegisterEventHotKey（FFI） |
| 文本捕获 | macOS Accessibility API + Vision 框架 OCR |
| 浏览器扩展 | Chrome MV3 + content script + Shadow DOM |
| MCP 服务器 | Node.js（7 个工具） |

## 数据源（本地可解析）

| 工具 | 数据位置 | 格式 |
|------|----------|------|
| Claude Code | `~/.claude/projects/<slug>/*.jsonl` | JSONL |
| Codex | `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl` | JSONL |
| OpenCode | `~/.local/share/opencode/opencode.db` | SQLite |
| ZCode | `~/.zcode/` | 目录结构 |

## 关键技术突破

### 1. macOS 26 全局热键失效
发现 `tauri-plugin-global-shortcut` 在 macOS 26 上失效。解决方案：直接 Carbon FFI（`RegisterEventHotKey`），在 Rust 中通过 `carbon_hotkeys.rs` 实现。

### 2. AX 文本捕获 + OCR 回退
通过 `ax_capture.rs` 实现 Accessibility API 文本读取。对 ZCode/Electron 等 AX 失效的应用，回退到 Vision 框架进行 OCR 识别。

### 3. 浏览器扩展 Box-select
受 WisPal Chrome 扩展逆向工程启发（CRX 解包分析了 anchor 系统 v2 schema），实现了：
- content script + Shadow DOM 隔离
- TreeWalker 文本块收集
- 双阈值命中检测
- 120ms cloneNode 防止虚拟列表回收

## 构建产物

- **macOS App**：`NaYan.app`（8.5MB，aarch64）
- **DMG 安装包**：33MB
- **Chrome 扩展**：开发者模式加载 `extension/` 目录即可

## 目录结构

```
05-nayan/
├── README.md
├── docs/
│   ├── WisPal深度拆解.html          # WisPal 逆向工程分析
│   ├── 调研与开发路线.md             # 完整调研 + 路线图
│   └── 原生化路线-替换Hammerspoon.md # 原生化方案
├── extension/                       # Chrome 扩展 v0.2.0
│   ├── manifest.json
│   ├── background.js
│   ├── content/
│   │   └── box-select.js            # 核心框选逻辑（33.7KB）
│   └── README.md
├── site/
│   ├── index-v3.html                # 产品官网 v3（含 scrollytelling）
│   └── icon.png
└── screenshots/                     # 待补充
```

## 📸 待补充截图

> - [ ] App 主界面截图（三栏工作区）
> - [ ] 全局快捷键捕获演示录屏
> - [ ] 浏览器扩展 Box-select 演示录屏
> - [ ] Chrome 扩展安装截图
