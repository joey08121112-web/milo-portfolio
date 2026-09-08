# Lexnote

> 「阅读时，一切就地发生」——PDF 阅读、手写笔记、AI 对话、智能复习，不离开 App。

## 产品简介

Lexnote 是一款面向考研 / 学习场景的 **iOS + Android 双端手写笔记 App**，iPad 为主力端。

### 核心功能

- **PDF 阅读**：PDFKit 原生渲染，支持目录跳转、搜索、缩放
- **手写墨迹**：PencilKit 集成，经历 6 轮手写引擎优化，支持第三方触控笔
- **AI 对话**：SSE 流式输出，圈选即问（Circle-to-Ask），支持 Apple Foundation Models 设备端 3B 模型（零 API Key）+ 云端 fallback
- **FSRS 间隔重复**：基于 FSRS 算法的智能复习系统
- **离线词典**：捆绑 ECDICT 5.9 万词库（7.2MB），长按查词
- **录音笔记**：音频录制 + AI 笔记生成
- **错题本**：自动收集易错知识点
- **一键备份**：整本书打包 zip（PDF + 批注 + 便签 + 错题 + 录音）

## 技术栈

| 层级 | iOS | Android |
|------|-----|---------|
| 语言 | Swift | Kotlin |
| UI | SwiftUI + PencilKit | Jetpack Compose |
| 数据 | SwiftData + CloudKit（规划中） | Room |
| PDF | PDFKit | 内置 Viewer |
| AI | Foundation Models (iOS 26) + OpenAI 兼容 API | 同左 |
| 构建 | Xcode + XcodeGen | Gradle |

## 开发数据

- **63 次 git 提交**（2026-08-21 ~ 2026-09-05）
- **40 份 ZCode 会话记忆**记录每个技术决策
- **12 份技术文档**（PRD / 竞品拆解 / 架构调研 / 性能审计）
- **AI 工具**：ZCode（多 Agent 并行）+ Claude Code + Codex + TRAE

## 核心技术难题

### 1. 手写引擎（6 轮迭代）

最初自研了复杂的触摸拦截层（StylusKind 双模式、hitTest 手指拒绝门、FingerCancelGesture、PalmRejectionGesture），导致真机卡顿。

**突破**：逆向分析 BBnotes 二进制——发现 29MB 的 BBnotes 纯用 PencilKit，无 Metal、无自研引擎。最终「动物园退休」：删除全部自定义触摸拦截，最小化 PencilKit 集成达到同等体验。

### 2. 性能审计（12 处修复）

- 录音电平 23Hz 发布 → 全视图重绘
- 6 处全表 SwiftData 扫描 → 谓词下推
- AI 流式 SSE 分片 → 80ms 批量合并
- 页面保存 → 0.6s 防抖

### 3. 内存溢出

226 页 PDF 导致系统杀进程（code 9）。TabView 预构建所有子视图 → 仅物化当前页 + NSCache 限制 + 缩略图懒加载。

### 4. iOS 26 SDK 适配

记录 15 个 SDK 变更陷阱，详见 `docs/功能变更明细-2026-08-22.md`。

## 目录结构

```
01-lexnote/
├── README.md
├── docs/                    # 技术文档
│   ├── PRD-Lexnote-iOS-v2.md              # 产品需求文档 v2.5（51KB）
│   ├── ROADMAP.md                         # 优先级路线图
│   ├── Lexnote-TRAE开发完整流程.md         # TRAE 开发全流程记录
│   ├── 功能变更明细-2026-08-22.md          # 功能 changelog
│   ├── 人月神话项目体检报告.md              # 项目健康审计
│   ├── 优雅降级矩阵.md                    # 19 绿 / 14 黄 / 0 红
│   ├── 自研墨迹引擎-Phase0-立项简报.md      # 自研引擎评估
│   ├── NotebookLM学习AI调研.md            # AI 学习空间调研
│   ├── 笔记模式主导重构调研.md              # 笔记模式架构调研
│   ├── gaganote-全景深度拆解.md            # Gaganote 逆向分析
│   ├── gaga-style-spec.md                 # Gaganote UI 规范
│   ├── 实验室复刻Gaganote计划.md           # Lab 复刻计划
│   └── 冀作登字-2026-G-00087627.pdf       # 软件著作权证书
├── icons/                   # App 图标方案（4 套）
│   ├── A-highlight.png      # ✅ 最终选中方案
│   ├── B-lettermark.png
│   ├── C-pen-paper.png
│   └── D-ai-spark.png
├── screenshots/             # 产品截图 + TRAE 大赛参赛截图
│   ├── lex-01.png
│   ├── lex-02-reader.png
│   ├── screenshot-bookshelf.png   # TRAE 大赛提交
│   ├── screenshot-reader.png      # TRAE 大赛提交
│   ├── screenshot-english.png     # TRAE 大赛提交
│   └── screenshot-notemode.png    # TRAE 大赛提交
└── video/
    └── lexnote_anim_recording.mp4  # 功能演示录屏（40MB，Git LFS）
```

## 荣誉

**抖音 TRAE 创造力大赛** Top 2000 / 3 万+ 人参赛 / 前 7%，官方授予「AI 先锋探索者」称号。

## 📸 待补充截图

> 以下截图/录屏需要手动补充到 `screenshots/` 和 `video/` 目录：
>
> - [ ] iPad 真机运行截图（书架 + 阅读器 + 手写 + AI 对话）
> - [ ] 手写笔迹效果对比截图
> - [ ] FSRS 复习界面截图
> - [ ] 功能演示录屏（建议 30~60 秒）
