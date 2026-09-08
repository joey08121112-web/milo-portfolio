# Gaganote 全景深度拆解（逆向工程版）

> 拆解日期：2026-08-26 ｜ 分析目标：为 Lexnote（iOS 阅读/笔记双模式）复刻其底层设计提供工程依据
> 方法：**不是纯推测**——解剖了 Mac App Store 版安装包（v1.3.1）、读取了其真实本地 SQLite 表结构、15 张真机/宣传图、App Store 官方元数据。
> 标注约定：【实证】= 二进制/数据库/截图直接证据；【推断】= 基于证据的合理还原。

---

## 0. 产品基本盘

| 项目 | 事实 | 来源 |
|---|---|---|
| 名称 | Gaganote（App Store 标题「Gaganote:手写笔记、PDF、AI辅导」） | 【实证】App Store |
| 出品方 | 印象笔记 Yinxiang (Shanghai) Digital Technology（Evernote 中国运营方） | 【实证】开发者信息 |
| 内部代号 | **DaVinci**（bundle id `com.yinxiang.davincinote`，本地目录 `davinci/`，核心库 `Davinci.framework`） | 【实证】二进制 |
| 版本/体积 | v1.3.1（2026-07-18 更新），首发 2026-02-13，约 195MB，iOS 16+ | 【实证】 |
| 上架范围 | 国区/港区/日区等，**无美区**；免费 + VIP 订阅（笔记数量付费墙、AI 服务、录音转写单独收费） | 【实证】 |
| 端形态 | iPhone/iPad 通用 + Mac（iOS App on Apple Silicon），主打「原生云同步」多端 | 【实证】 |
| 系统扩展 | GagaShareExtension（分享导入）+ GagaActionExtension | 【实证】 |

**最重要的一个发现：它是三语言混合架构**——Swift(UI) 壳 + **Rust 手写/文档引擎** + **Kotlin Multiplatform 账号层** + H5 混合 AI 层。这个选型本身就是它全部能力与全部包袱的根源。

---

## 1. 信息架构与对象层级（IA & Data Hierarchy）

### 1.1 组织模型：容器层级【实证：真实 SQLite Schema】

```
Account（按用户 ID 分库：Documents/gaganote.yinxiang.com/<uid>/davinci/<uid>.db）
└─ Folder 树（folders，parent_guid 自嵌套）
   └─ Note（notes，parent_guid → Folder 或「未分类」）
      ├─ Page[]（note_pages，固定宽高、orientation、size_type）
      │    ├─ 页内容 blob（笔迹，content_hash 内容寻址的独立文件）
      │    ├─ page_resources ──→ resource（图片/音频/PDF 附件，多对多）
      │    ├─ ref_pdf_guid + ref_pdf_page_index（PDF 页锚定）
      │    └─ 缩略图/纹理（thumb_hash、page_texture_state，派生缓存）
      └─ notes_extended_attributes（key-value blob 扩展位）
```

真实业务表共 9 张（外加 Diesel 迁移表，2024-06 → 2026-05 共 12 次迁移，约每季度一次结构演进）：

| 表 | 职责 | 关键字段与设计意图 |
|---|---|---|
| `notes` | 笔记元数据 | `guid` 主键；`parent_guid` 归属文件夹；`is_dirty/sync_time/error_code` 同步状态；`cover_hash` 封面；`title_pinyin` **拼音搜索列**；`order_index / order_index_in_all_notes / order_index_in_un_class` **三套分数排序**；`stroke_data_version` 笔迹格式版本；`layer_data_hash/size` 图层数据；`share_stroke_data_hash` 协作/分享笔迹；软删 `is_delete` |
| `note_pages` | 页 | 固定 `width/height`（页本位，非无限画布）；`content_hash/content_size` 页笔迹寻址；`thumb_hash/stroke_thumb_hash` 双缩略图（纸面+笔迹分离）；`configuration` JSON（模板配置）；`ref_pdf_guid + ref_pdf_page_index` **PDF 锚定** |
| `resource` | 附件 | `mime/resource_type/width/height/duration`；`data_hash` 内容寻址；`pdf_origin_hash` 记录 PDF 原件指纹 |
| `page_resources` | 页↔附件 多对多 | 带复合索引 `(note_guid, page_guid, resource_guid)` |
| `folders` | 文件夹树 | `parent_guid` 自嵌套；`tree_order_index`；`note_count` 冗余计数；`is_expanded` 记住展开态；`title_pinyin` |
| `page_pdf_relations` | 页→PDF 页映射 | 主键 `(note_guid, page_guid)`，值 `(pdf_guid, pdf_page_index)` |
| `notes_extended_attributes` | 元数据扩展位 | `key + BLOB value`，避免频繁改主表结构（12 次迁移仍需要逃生门） |
| `history_recover_records` | 版本历史恢复 | `original_guid → new_note_guid`，恢复=生成新笔记引用旧 content_hash |
| `favorite_tool` / `page_texture_state` | 常用工具预设 / 页纹理重绘标记 | 小表，纯体验优化 |

**存储布局**（内容与元数据分离，git 式内容寻址）【实证】：

```
davinci/
├─ <uid>.db                    ← SQLite 元数据（WAL 模式）
├─ notes/<guid前2位>/<guid次2位>/<guid>/   ← 每本笔记一个目录（GUID 前缀分片）
│    └─ 页内容/缩略图/音频 等文件
└─ cache/content-v2/sha256/    ← 内容寻址缓存（按 hash 命中，多页共享同一资源不重复存储）
```

### 1.2 对象关系：单向树 + 页级锚定，**没有双链**

- 组织关系是**严格单向嵌套**：Folder → Note → Page → 内容。没有标签、没有网状双链、没有块引用——它刻意不做 Notion/ Obsidian 式知识图谱。
- 唯一的"跨对象关系"是 **Page → PDF 页锚定**（`page_pdf_relations`）：批注与原 PDF 页绑定，这是阅读场景的关系，不是知识网络的关系。
- 产品逻辑：目标用户（学生/考研）的心智模型是"本子、页、书"，不是"卡片和链接"。**页本位**让打印、导出 PDF、翻页笔都自然成立。

### 1.3 交互深度：核心记录路径仅 2 级【实证：真机截图 + 类名】

| 任务 | 路径 | 层级 |
|---|---|---|
| 打开即回书架 | 冷启 → 全部笔记 | 0 |
| 新建手写笔记 | 「+新建」→ 选纸张模板 → 画布 | 2 |
| 快捷笔记（闪念） | 书架快捷入口直达画布（自动套默认模板） | 1 |
| 导入 PDF 批注 | 导入 → 文件选择器 → 进度条（PDFImportProgressViewController + 大小限制弹窗）→ 画布 | 2 |
| 切换文档 | 顶栏**多标签**（GNMultiTabViewController，浏览器式标签+chevron 下拉） | 0（不回书架） |
| 呼出 AI | 画布 ✦ → 侧栏；或划词/圈选 → 就地弹层 | 1 / 0 |

要点：**用多标签把"多文档切换"从 2 级压到 0 级**，用快捷笔记把"闪念记录"压到 1 级——路径深度是它 IA 的核心投入。

---

## 2. 软件功能与能力矩阵

### 2.1 核心基础功能【实证：类名/字符串/截图】

| 能力 | 实现 | 工程证据 |
|---|---|---|
| 编辑器基座 | **完全自研**：不用 PencilKit、不用 PDFKit、不用系统文字排版 | 主二进制与引擎库均未链接 PDFKit/PencilKit；链接 Metal/MetalKit |
| 笔迹引擎 | Rust：贝塞尔采样（`YxBezierPath`）→ 笔迹轮廓（`YXStrokePath`）→ 分块扫描（`YxPathScanner`，chunk 化）→ **R-tree 空间索引**（`YXCanvasItemQuickCollection`，日志含 `rtree_insert` 耗时）→ Metal 增量渲染（`BufferPool`） | Davinci.framework |
| 笔工具 | 钢笔/圆珠笔/马克笔/橡皮/**压感橡皮**（`DavinciPressureEraserCompute`）/套索（`LassoType/LassoFilter/AutoDeselect`）/**形状识别**（`ShapeRecognizer` 带置信分） | 类名 |
| 纸张模板 | 基本/康奈尔/错题本模板/横竖 A4 PNG + PDF 模板包（`PackagedPdfTemplateArtifactCache`）；封面模板；换方向警告"内容不可见"；新页跟随上页模板 | 内置资源 `a4_heng_note_*.png` + 本地化串 |
| 图层系统 | 完整：建/删/合并/移动/清理/选区移入图层，约 15 个 `Document*Layer*Operation` 命令类；`layer_data_hash` 随同步 | YXCanvas |
| 检索 | 标题拼音搜索（`title_pinyin` 列）；页预览搜索（`PagePreviewSearchTextView`）；OCR 服务（`YXFoundation.OcrService`）【推断：手写内容识别走云端】 | Schema + 类名 |
| 同步 | 见 §2.2 杀手级 #1 | — |
| 导入导出 | 导入：PDF（进度+大小限制）、图片（HXPhotoPicker）、分享/Action 扩展；导出：标准 PDF/**可编辑 PDF**/高清图片（`DavinciExporter`，Skia 出图） | v1.3.1 更新日志 + 类名 |
| 版本历史 | 服务端版本列表 `/v1/listNoteVersion` + 本地 `history_recover_records`，"恢复历史版本"= 以旧内容生成新笔记 | 字符串 + Schema |
| 录音 | 录音 + **Rust 音频降噪**（`DavinciAudioDenoise`）+ 回放列表 + `max_time_interval`（**笔迹↔音频时间轴关联**，点笔迹跳录音的理论基础）+ **录音转写**（链接 Speech.framework，VIP 付费项） | 类名/框架链接 |

### 2.2 杀手级特色（3 个）及其产品逻辑

**① 原生云同步（它敢放进 App 名字里的能力）**
- 表现：多端秒级同步、无第三方网盘、断网可写。宣传图 iPhone/iPad 同页同笔迹。
- 工程【实证】：每行都有 `is_dirty / sync_time / is_content_dirty / error_code`；内容按 `content_hash` 寻址上传下载（`Download note page stroke/pdf/thumbnail/resource/cover` 日志串）；**Lamport 逻辑时钟**（`LamportClock`、`CanvasProto.Page.lamportTimestamp`）给分布式事件定序；`SyncState/SyncEvent/SyncEventObserver` 事件驱动；按 `note_version` 增量拉取。
- 产品逻辑：**同步不是功能，是默认基础设施**。印象笔记把 15 年云同步基建直接复用给新 App——这是独立开发者最难复刻的部分，也是它敢叫板 GoodNotes（同步弱）的资本。

**② PDF 混合批注（阅读/笔记一体的实现方式）**
- 表现：大 PDF 秒开、页上直接写、圈重点、阅读模式（「+」面板入口）；「全部/笔记/PDF」在书架级就分类型。
- 工程【实证】：**PDFium 渲染**（Rust `pdfium-render` crate）+ Skia 合成，不用 PDFKit；PDF 作为 `resource` 存原件（`pdf_origin_hash`），笔记页通过 `ref_pdf_guid + pdf_page_index` **锚定** PDF 页——"PDF 批注"在数据层就是"以 PDF 页为纸的手写页"。
- 产品逻辑：把"读"和"记"统一成同一个画布对象，双模式切换只是 UI 态，不是两套数据。这正对 Lexnote 的双模式设计，且验证了**锚定式（而非覆盖式）**的模型更干净。

**③ AI 混合侧栏（H5 路线）**
- 表现：侧栏双 tab「对话/总结」；划词弹「AI | 复制」即问；圈选图表"解释图片"；全文问答；录音转写。AI 需绑定手机号（合规）。
- 工程【实证】：`AISideBarViewController/AIWebViewManager/AISessionManager/AIBridgeHandler` + `HybridPackages`（可热更的 H5 包）+ `HybridBridgeManager` JS 桥；本地无任何 LLM/CoreML 库【实证：未链接 CoreML/Vision】。
- 产品逻辑：AI 迭代快、模型路由在服务端，H5 壳让 AI 功能**不发版就能改**；代价是体验天花板（见 §5.2）。手写内容进 AI 的路径依赖 OCR（`OcrService`）。

### 2.3 支撑与边缘功能

- 付费墙：`PaywallLimits/NoteCountPaywallBannerManager`（免费笔记数量限制 banner）、`PurchaseManager`（StoreKit 2）、VIP 徽章；「已购会员权益、AI 服务与录音转写数据不支持恢复」的续费条款。
- 账号：微信/Apple/邮箱/手机验证码四路登录（KMP 层 `YxarcCoreAuthApi`），账号注销清云数据提示。
- 多语言 zh-Hans/zh-Hant/en；主题系统 `YXThemeManager`；新手引导（`HandwritingNewUserGuideViewController`、浮层引导）；诊断日志导出；Sentry 崩溃上报 + Countly/LightningTracker 埋点 + IDFA 归因。
- 快捷笔记默认模板设置；书架拖拽排序（`GlobalDragStateManager`）；废纸篓与恢复。

---

## 3. 软件系统分层与模块包规划

### 3.1 分层架构图【实证框架边界，推断层内细节】

```
┌─────────────────────────────────────────────────────────────┐
│ App Shell（主二进制 5.8MB，Swift UIKit + SwiftUI 岛屿）          │
│ 书架/多标签/设置/付费墙/账号 UI/路由 Router/Toast(MijickPopups)   │
├─────────────────────────────────────────────────────────────┤
│ Canvas UI 层  YXCanvas.framework（Swift，~225 类，Metal 渲染）   │
│ 笔工具/套索/缩放/图层面板/选区菜单/录音 UI/AI 侧栏壳/导出 UI        │
│ Document*Operation 命令层（~35 个：页/层/内容/音频的增删移+撤销）  │
├─────────────────────────────────────────────────────────────┤
│ 引擎层  Davinci.framework（Rust 核心 + Swift FFI 壳仅 24 类）    │
│ Diesel/SQLite 持久化 │ 笔迹几何+R-tree │ 形状识别 │ 压感橡皮      │
│ PDFium PDF 渲染 │ Skia 绘图/导出 │ Lamport 同步客户端 │ 音频降噪  │
│ tokio 异步运行时（跨平台：同一引擎可给 Android/桌面复用）           │
├─────────────────────────────────────────────────────────────┤
│ 基础设施层                                                     │
│ YXFoundation（Apollo HTTP 客户端/OcrService/KV 存储/LRU 缓存）   │
│ YxarcCore（Kotlin Multiplatform：账号认证 API，与安卓共享）        │
│ Hybrid 容器（WebKit + HybridPackages 热更 H5：AI 侧栏/运营页）    │
├─────────────────────────────────────────────────────────────┤
│ 云服务【推断】印象笔记后端：版本列表/内容 blob 对象存储/OCR/       │
│ AI 模型路由（对话/总结/转写）/账号体系                            │
└─────────────────────────────────────────────────────────────┘
依赖流向：Shell → YXCanvas → Davinci → (libsqlite3 / pdfium / skia 静态库)
        Shell → YxarcCore(账号) ；YXCanvas → Hybrid H5(AI) ；全层 → YXFoundation
三方件：Alamofire · FMDB · SwiftProtobuf · SSZipArchive · SDWebImage · Lottie · Sentry
```

### 3.2 模块包清单

| 模块 | 语言 | 职责边界 | 代表类/符号 |
|---|---|---|---|
| Gaganote（App Shell） | Swift/UIKit | 组装、书架、多标签、账号 UI、付费、路由、埋点 | `GNMultiTabViewModel` `HomepageViewModel` `PaywallManager` `Router` |
| YXCanvas | Swift | 画布交互与文档命令层，Metal 渲染，AI/录音 UI 壳 | `CanvasViewController` `DrawingPen/MarkerPen/EraserPen` `DocumentAppendStrokeOperation` `LayerPanel*` `ExportCoordinator` `EngineAudioRecorder` |
| Davinci | **Rust**+FFI | 数据持久化、笔迹几何与索引、PDF 渲染、导出、同步客户端、降噪 | `DaVinciPersistence` `YxPathScanner` `YxpdfDocument` `DavinciSyncClient` `LamportClock` `ShapeRecognizer` `DavinciAudioDenoise` |
| YxarcCore | **Kotlin/Native** | 账号/认证/用户 API（跨端共享） | `YxarcCoreAuthApi` `YxarcCoreApiManager` |
| YXFoundation | Swift | HTTP 客户端（Apollo）、OCR、KV 存储、重试/超时 | `ApolloHTTPClient` `OcrService` `DBKeyValueStore` |
| Hybrid | Swift+H5 | AI 与运营页容器、JS 桥、H5 包热更 | `AIWebViewManager` `HybridBridgeManager` `HybridPackages` |
| 扩展 | Swift | 分享导入、Action 处理 | `GagaShareExtension.ShareViewController` |

### 3.3 数据流实例：「一笔书写的一生」

```
落笔 → StrokeGestureRecognizer → DrawingPen(宽度/速度/压感属性)
 → YxBezierPath 采样 → YXStrokePath(轮廓带宽度变化) → PathScanner 分块
 → R-tree 空间索引插入(YXCanvasItemQuickCollection) → Metal 增量重绘(仅脏区)
 → DocumentAppendStrokeOperation 入命令栈(可撤销)
 → DaVinciPersistence 更新页内容 blob(content_hash 重算, is_dirty=1, is_content_dirty=1)
 → 发 SyncEvent(NoteChanged) → DaVinciSyncClient 按 note_version+lamportTimestamp 上传
```

---

## 4. 复刻与落地建议（对 Lexnote 的 MVP）

> Lexnote 现状：SwiftUI + PDFKit + PencilKit + SwiftData，已有阅读/笔记双模式、圈选 AI 气泡、错题本+FSRS、便签、录音。**结论先行：学它的数据模型和分层思想，不复刻它的技术栈。**

### 4.1 黄金 20%（优先复刻的 3 个模块）

**① 同步就绪的数据模型（最高优先，直接抄 Schema 作业）**
不管今年上不上云，把本地模型改成"同步就绪"，版本历史/一键备份/多端都建立在其上：
- 每个实体补齐：`guid`(UUID) 主键、`create_time/update_time/sync_time`、`is_dirty`、软删 `is_delete`、`content_hash`（内容寻址）；
- 排序用**分数索引** `order_index: Double`（拖拽排序只改一条记录，不用整表重编号）；
- PDF 批注关系照抄 `ref_pdf_guid + ref_pdf_page_index` 锚定模型（Lexnote 的阅读模式数据层可以统一成"以 PDF 页为纸的笔记页"）；
- 留 `extended_attributes` KV 扩展位，避免每次加功能都迁移表。
- 大内容（笔迹/录音/快照）**出库成文件、库里只存 hash+size**——SwiftData 只管元数据，大对象走内容寻址文件目录。这是它大 PDF 秒开和增量同步的共同前提。

**② 多标签文档容器 + 顶栏信息架构**
`GNMultiTab` 模式（浏览器式标签、chevron 下拉列表、× 关闭）是它"路径深度 2 级"的关键。Lexnote 的 Gaga 风格顶栏已画了标签样式，下一步把它做成真容器（打开过的书驻留、切换不重载 PDF）。工程上等价于一个 `OpenedDocumentStore`（数组+当前索引）+ PDFPageView 复用池。

**③ AI 侧栏「对话/总结」双 tab + 划词即问**
Lexnote 已有圈选气泡（BBnotes 路线）；Gaganote 验证了另一组高频刚需：**对整本笔记/PDF 的"总结"** 和 **划词即问**（选中文本 → 「AI|复制」小条）。在现有 AI 面板加"总结本文档"入口 + 阅读模式选区菜单加"问 AI"，成本低、复用现有后端。

### 4.2 隐形暗坑预警

| 暗坑 | Gaganote 的代价 | Lexnote 对策 |
|---|---|---|
| 三语言栈（Swift+Rust+Kotlin） | 引擎强但维护/招聘成本巨大，UI 想用 SwiftUI 新特性被 FFI 拖住 | **不要复刻**。Swift 全栈 + 苹果原生（PDFKit/PencilKit）升级免费跟 iOS 走；要学的是"引擎与 UI 分层"的纪律 |
| PDFium 自渲染 | 字体嵌入、表单、加密 PDF、内存都要自己扛（它连缩略图都要自建 `page_texture_state` 重绘机制） | Lexnote 用 PDFKit 是优势不是妥协；性能优化做在分页加载与快照缓存上 |
| Lamport 时钟只保偏序 | 同一页双端并发编辑仍是"最后写入赢"，细粒度合并（笔画级 CRDT）它也没做——同步冲突的 UX 兜底靠版本历史恢复 | 复刻同步模型时同样止步于"页级 LWW + 版本历史"，不要一上来做 CRDT |
| H5 AI 侧栏 | 冷启动慢、手势与原生画布割裂、离线全不可用、手机号绑定劝退 | Lexnote 原生气泡路线正好是差异化；但"总结长文档"这类重活仍应放服务端 |
| 大 PDF 内存 | 它靠"页内容 blob + sha256 内容寻址缓存 + 纹理按需重绘"解决 | Lexnote 整书快照/全量渲染路径要审计，向"按页懒加载+派生缓存"靠拢 |
| 免费额度付费墙 | 笔记数量限制 banner 是差评高发点（App Store 差评模式与 GoodNotes 同款） | 定价策略想清楚再上墙 |

### 4.3 差异化机会（Gaganote 的短板 = Lexnote 的打法）

1. **教育闭环它基本没有**：只有"错题本"纸模板；没有错题收集-复习调度-AI 出相似题的闭环。Lexnote 的错题本 + FSRS + 单词树是代差优势，应继续加深（AI 气泡结果一键存错题）。
2. **原生 AI 体验**：它的 H5 侧栏 vs Lexnote 的原生气泡（就地圈选、流式、可拖拽）——把"AI 出现在书写的地方"做到它做不到的流畅度。
3. **苹果原生组件红利**：PencilKit 免费获得随手写/压感系统级优化；SwiftUI 新容器（iOS 26 Liquid Glass）它因 UIKit+FFI 包袱跟进慢。
4. **垂直定位**：它做"通用学习笔记"（手帐/生物/线代宣传图），Lexnote 钉死"英语精读 + 考研"场景，词汇/长难句/真题工作流是它没有的叙事。

---

## 5. 可直接抄的 Schema 作业（精简版）

```sql
-- 元数据表（SQLite，WAL 模式；SwiftData 可映射同构模型）
notes(guid PK, parent_guid, title, title_pinyin, cover_hash,
      create_time, update_time, sync_time, is_dirty, is_delete,
      order_index REAL, stroke_data_version, layer_data_hash, extension/*KV JSON*/)
note_pages(guid PK, note_guid IDX, width, height, orientation, size_type,
      configuration/*模板 JSON*/, content_hash, content_size,
      thumb_hash, ref_pdf_guid, ref_pdf_page_index,
      is_content_dirty, sync_time, is_delete)
resource(guid PK, note_guid IDX, mime, resource_type,
      data_hash, data_size, width, height, duration, pdf_origin_hash)
page_resources(note_guid, page_guid, resource_guid, PK(note_guid,page_guid,resource_guid))
folders(guid PK, parent_guid, title, title_pinyin, tree_order_index,
      note_count, is_expanded, is_delete)
page_pdf_relations(note_guid, page_guid, pdf_guid, pdf_page_index, PK(note_guid,page_guid))
-- 大内容不出库：<dataRoot>/notes/<guid前2>/<guid次2>/<note_guid>/ 下按 content_hash 存文件
-- 缓存：<dataRoot>/cache/content-v2/sha256/<hash>（多页共享资源零冗余）
```

---

## 6. 后续可深挖的三个追问入口

- **数据模型再深一层**：可进一步还原 `CanvasProto.Page` 的 protobuf 全字段（已确认含 `lamportTimestamp/deletedResources/Size/Rect`）与图层二进制格式。
- **模块依赖映射到 Lexnote 技术栈**：可输出"若用 Swift/SwiftData 重写其 Davinci 引擎"的 Package 划分清单（LexnoteCore/Storage/SyncInk/PDFEngine…）。
- **交互状态机**：可拆「阅读模式⇄笔记模式」切换或笔盘展开/收起的事件流（Gaga 面板已在 Lexnote 落地，可对照补状态机）。

---
*证据存档：App 包 `/Applications/Gaganote.app`（v1.3.1）；数据库 schema 快照与类名清单见本次会话记录；界面证据 `docs/gaga-ref/`（11 张宣传图 + 4 张真机图）。*
