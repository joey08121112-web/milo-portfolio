# 实验室 v2：Gaganote 复刻计划（2026-08-30）

> 目标：把「Lexnote实验室」从极简原型升级为 **Gaganote 最常用功能的复刻版**。
> 边界：复刻**功能与交互设计**（功能思路不受版权保护）；不反编译搬运其代码、不用其美术资源与商标。它的自研件用系统框架 + 开源库替代——**它自己也是这么干的**（实拍其包内三方件：Alamofire/FMDB/Lottie/SDWebImage/SnapKit/SwiftProtobuf，全是 MIT/Apache 系开源）。

---

## 一、实测它的分包（你 Mac 上的 v1.3.1，com.yinxiang.davincinote）

```
Gaganote.app（iPad App 跑在 Mac 上的形态）
├─ YXCanvas.framework      Swift 画布层（~225 类）：交互/文档命令/工具
├─ Davinci.framework       Rust 引擎（FFI）：持久化/笔迹几何/PDF/同步
│   ├─ YxBezierPath        贝塞尔采样
│   ├─ YXPathScanner       笔迹分块扫描
│   ├─ YXStrokeCache       笔迹缓存
│   ├─ YXCanvasItemQuickCollection   R-tree 空间索引
│   └─ YXPDFDocument       PDFium 渲染封装
├─ YXFoundation / YXThemeManager
├─ 三方件（全开源）：FMDB(SQLite) Alamofire Lottie SDWebImage SnapKit SwiftProtobuf Sentry
└─ PlugIns：GagaActionExtension / GagaShareExtension（分享出口）
```

**我们的对应分包**（同一分层思想，Swift 原生栈实现）：

```
LexnoteLab/
├─ LabApp.swift
├─ Library/   书架：BookshelfView / DocumentStore        ← 对应书架级「全部/笔记/PDF」
├─ Shell/     多标签壳：TabbedShellView / OpenedDocumentStore ← 对应 GNMultiTab（打开的书驻留不重载）
├─ Canvas/    画布：PageCanvasView / ToolPickerHost / GestureRouter ← 对应 YXCanvas
├─ Engine/    纯逻辑无 UI：PageDocument / LabPersistence / ThumbRenderer / InkExporter ← 对应 Davinci
└─ Reading/   阅读切页：ReadWorldView
```

## 二、自研件 → 开源/系统替代映射

| Gaganote 自研 | 复刻替代 | 说明 |
|---|---|---|
| Rust 笔迹引擎 + Metal 增量渲染 | **PencilKit**（系统） | 苹果原生渲染管线，延迟/压感开箱即用；符合"原生组件"红线 |
| PDFium 渲染 | **PDFKit**（系统） | 主程序同款，省掉 PDFium 的字体/加密/内存坑 |
| Skia 合成 | **Core Graphics**（系统） | 合成导出用 |
| R-tree 空间索引 | PencilKit 内部 hit-test + 按页索引 | MVP 无需自建空间索引 |
| 钢笔速度滑杆（手感口碑） | ⚠️ PencilKit 不暴露该参数 | 如实标注差距；InkSpike 自研实验做后备 |
| Lamport 云同步 | **不做**（单机版） | 出圈 |
| 形状识别 / 手写转文本 | **不做**（二期后评估） | 出圈 |
| FMDB(SQLite) | 先 JSON+文件（沿用 v1）；结构按表化设计，迁移留门 | 实验室数据量小 |

## 三、复刻功能清单（按"最常用"裁剪，证据=25 条版本日志 + 官网 + 真机 schema）

**第一期：骨架 + 书写（预计 3~4 个工作段）**
1. 书架 lite：导入 PDF / 新建空白笔记本 /「全部」列表 + 封面缩略
2. **多标签壳**：打开的书驻留、chevron 下拉切换、× 关闭（它"路径深度 2 级"的关键，schema 实证）
3. 页式画布：钢笔/马克笔/橡皮/套索（PKToolPicker 原生套件）、双指缩放平移、撤销重做
4. 「以 PDF 页为纸」数据模型 v2：页 = 纸（PDF 快照/模板）+ 笔迹层（沿用 v1，升级持久化分文件）
5. 双击笔切换工具（UIPencilInteraction 原生）

**第二期：Gaganote 特色面（预计 3~4 个工作段）**
6. 图层面板 lite：背景纸 / 笔迹 / 高亮 三组显隐
7. 阅读模式切页（v1 已有）+「+」面板入口（圈选 AI 留占位）
8. 导出：当前页 PNG / 整本 PDF（Core Graphics 合成）
9. 主题跟随系统浅/深；笔夹防误触（pencilOnly 已定）
10. 分享出口 lite：系统分享面板（对应它的两个 Extension 的最常用面）

**明确不做**：账号/云同步、AI 划词、形状识别、手写转文本、音频降噪、Widget/分享扩展。

## 四、里程碑与验收

| 里程碑 | 内容 | 验收标准（你真机裁判） |
|---|---|---|
| M1 骨架 | 书架+多标签+打开书写 | 打开 226 页书 ≤3 秒；切换标签不重载 |
| M2 书写 | 全工具+缩放+撤销 | 和 Gaganote 并排写：第一笔响应/快速书写/贴掌/双指四项对比 |
| M3 特色 | 图层+阅读+导出 | 阅读切页顺滑；导出图清晰 |
| M4 打磨 | 主题+分享 | 深色模式无违和 |

## 五、风险与红线

1. **手感差距**：它的"钢笔速度滑杆"来自自研引擎，PencilKit 复刻版达不到同参数——四项对比实验里如实记录，差距明显时再议 InkSpike 转正
2. **PencilKit 双指缩放与书写的系统仲裁**是历史坑区，复刻时沿用主程序已验证的手势配置
3. 实验室 v1 现有数据格式将再次升级（测试数据重置，可接受）
4. 复刻过程**不碰主 Lexnote 一行代码**
