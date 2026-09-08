# Lexnote iOS · 产品需求文档（PRD v2.5）

> 本文档由 grill-me 追问式梳理生成，作为 iOS 端推翻重写的需求依据。
> 创建日期：2026-07-16 · 最后更新：2026-08-22

---

## 一、产品定位

### 名字
Lexnote（Lex = 词汇/语言 + note = 笔记）

### 一句话定义
**在阅读的原处发生。**

所有学习动作——读、写、译、问——皆在阅读的原位进行，不打断阅读节奏。

### 核心价值主张
**不切换。** 用平板学习时，做题、查词、问 AI，全部在一个 App 里完成，不跳出去。

### 主要目标用户
学生（中学/大学/考研）为主，研究者和语言学习者也可用。

### 平台
iOS（iPad / iPhone），iOS 26+

---

## 二、核心理念

1. **原位发生**：所有动作在阅读的原处发生，不切换 App
2. **双模式**：阅读模式（查词、高亮）+ 笔记模式（手写），一键切换
3. **不覆盖系统**：尊重 Apple 原生交互（PencilKit、PKToolPicker、系统词典），不重新造轮子
4. **免费优先**：现阶段完全免费，用户自配 AI API Key

---

## 三、MVP 功能清单

### 第一部分：核心阅读 + 笔记闭环

#### 1. 书架
- 多级文件夹（文件夹可套文件夹，像 Finder）
- 支持"全部"/"最近"/"收藏"视图
- PDF 导入（从文件 App、iCloud Drive、AirDrop、其他 App 共享）
- 书架顶部搜索栏：搜书名 + 错题本内容
- 长按书籍卡片菜单：[打开] [重命名] [移动到] [收藏] [导出 PDF] [删除]
- 长按文件夹卡片菜单：同上（无 [打开]）
- 删除书籍：级联删除（笔迹/高亮/错题本条目一并删除，二次确认 alert）

#### 2. PDF 阅读
- 连续垂直滚动，无翻页栏
- PDFKit 原生渲染
- 双指缩放（1x–5x）
- iPad 横屏：双页显示
- 暗色模式：智能反转（UIAccessibility.isSmartInvertEnabled）
- 单击空白：隐藏/显示状态栏
- 自动抽取 PDF 内嵌目录（大纲）
- 记住每本书的阅读位置（页码），其他 UI 状态默认
- PDF 全文搜索：状态栏 [侧边栏] → 大纲 Tab → 切换到 [搜索] Tab

#### 3. 阅读/笔记模式切换
- 左上角滑块式切换按钮（像 Trae 的 Work/Code 模式切换）
- 阅读 → 笔记：单击滑块 / 双击 Pencil 笔身（可在 App 设置中开启）
- 笔记 → 阅读：单击滑块 / 双击 Pencil 笔身
- Pencil 双击行为可在 App 设置中配置：
  - 跟随系统（默认）
  - 切换模式（App 拦截事件）

#### 4. Apple Pencil 手写笔记
- PencilKit 原生笔迹
- 笔记模式下，状态栏出现"笔"图标
- 点击"笔"图标 → 打开 Apple 官方 PKToolPicker 悬浮工具栏
- 工具栏可拖动到任意位置，可缩小成一支笔
- 再次点击"笔"图标 → 关闭工具栏
- 工具栏关闭后，Pencil 仍可书写（使用上次的工具设置）
- 撤销/重做：状态栏增加两个小图标（仅笔记模式显示）
- 笔迹颜色：用 PencilKit 自带调色板（不定制）
- 笔迹层级：在 PDF 文字上层（笔迹盖住文字）
- 画布架构（v2.4 重构定案）：**每页一块 PKCanvasView**，通过 `PDFView.pageOverlayViewProvider`（iOS 16+ 官方 API）嵌入 PDFView 缩放层级，笔迹坐标绑定页面
- 手势契约：双指缩放/滚动 = PDFView 原生处理；Apple Pencil = 书写（`drawingPolicy = .pencilOnly`）；手指 = 滚动/缩放，永不误画
- 废弃并删除：全屏浮层画布 + 手动触摸转发方案（无法正确触发捏合缩放，笔迹与页面必然错位）
- 模式切换 ≈ 零成本：仅切换各页画布显隐/交互开关，无卡顿

#### 5. 笔迹存储
- 每页 PDF 独立存储 PKDrawing 数据
- SwiftData + CloudKit 自动同步
- 笔迹跨页保留，翻回仍在原处

#### 6. 插入页面
- 点击状态栏 [+] 按钮 → 进入全屏缩略图模式
- 选择插入位置（当前页之后/之前）
- 选择内容：
  - 空白纸（MVP）
  - 横线纸（MVP）
  - 其他 PDF 的页面（MVP）
  - 方格纸、点阵纸、五线谱等（后续版本）
- 插入新页到中间位置时：自动迁移后续页的笔迹/高亮/错题本条目（页码 +1）

#### 7. 侧边栏（大纲 + 缩略图）
- 点击状态栏 [侧边栏] 按钮展开
- 宽度：iPad 280pt 常驻，iPhone 全屏覆盖
- 背景：纯色（不用 glass）
- 顶部 Tab 切换（glass 胶囊分段按钮）：
  - **页面**：缩略图网格（小屏 3 列 / 大屏 5 列，虚拟加载），缩略图不显示笔迹/高亮
  - **大纲**：PDF 内嵌目录树
  - **搜索**：PDF 全文搜索
- 无大纲时显示："本文档无大纲" + [AI 生成大纲] 按钮（v2.4：转为可用——手动触发逐章摘要生成并缓存，见 14a）
- 缩略图模式支持：点击跳转、长按拖拽排序、插入、删除

---

### 第二部分：查词 + 翻译

#### 8. 阅读模式点击单词 → 翻译气泡
气泡布局：
```
word  /wɜːrd/  🔊
n. 单词，话语
[词树] [AI] [加入错题本] [高亮]

📌 take off  起飞/脱下
📌 take on  承担
```

- 第一行：单词 + 音标 + 发音按钮（点击发音）
- 第二行：释义
- 第三行：四个功能按钮（[词树] 为 v2.4 新增，点开全屏词详情页，见 10a）
- 第四行起：短语搭配（如有）
- 气泡位置：单词下方（空间不够翻到上方），不遮挡点击的词
- 关闭方式：点屏幕任意位置关闭
- 长按气泡任意位置 → 复制
- 中文 PDF：点击单词不弹翻译气泡；长按选中文字 → 弹菜单（[查词] 隐藏，[AI] [高亮] [加错题本] [复制] 显示）

#### 9. 词典数据源（B+C 混合）
1. **本地优先**：ECDICT 离线词典（5万词，含音标/释义/例句）
2. **系统兜底**：DCSCopyTextDefinition（Apple 系统词典 API）
3. **AI 补充**：本地和系统都没有 → AI 给一句话解释

#### 10. 短语识别
- 点击单词时，同时查单词和可能包含它的短语
- 气泡内显示短语搭配列表（如有）

#### 10a. 单词树（v2.4 新增）
- 入口：翻译气泡内 [词树] 按钮 → 打开全屏词详情页；气泡保持轻量，树形内容全部放详情页
- 第一版维度：
  - **构词树**：词根词缀分解（inspect = in- 进入 + spect 看）+ 同根词连树（respect / prospect / retrospect）
  - **词族变形**：派生词形（decide → decision / decisively，ECDICT exchange 数据）+ 近形易混词（adapt / adopt / adept）
  - **语义网**：同义词 / 反义词 / 英英释义 / 近义辨析
  - **考纲标注**：中考 / 高考 / 四六级 / 考研（ECDICT 自带，随释义直接进气泡）
  - 暂不做：搭配、书内出现位置
- 数据源三层降级链（生成结果**按词缓存**，查过的词永久离线可复看）：
  1. 离线词库（ECDICT：释义 / 词形 / 考纲）
  2. 系统 Foundation Models（iOS 26 内置本地模型，免费、离线、零下载）生成
  3. 用户自配云 AI 生成
- 不内置、不提供下载开源大模型（4B 级模型 2~4GB 装后下载、耗电、违反零依赖策略）

#### 10b. 长按选句 → 翻译 + 按需语法分析（v2.4 新增）
- 长按选中句子 → 弹句子气泡：
  - 上半：整句翻译（即时，走词典/在线翻译）
  - 下半：默认收起的 [语法分析] 区块，**点开才生成**（走单词树同款三层降级链，生成后缓存）
- 语法分析呈现：要点列表（句子主干 / 从句类型 / 特殊结构），不做逐词成分染色（本地小模型易标错）
- [加入生词本] → 难句卡片：正面 = 句子原文，背面 = 译文 + 语法要点，进错题本 [句子] 子 Tab；复习时先看句、翻面看解析（MistakeItem 新增 `grammarNotes` 字段）

#### 11. 点击单词自动高亮 + 加入错题本
- 点击单词 → 弹出翻译气泡
- 气泡内点击 [高亮] → 弹出颜色选择（4 色：黄/绿/蓝/粉）→ 单词持续高亮
- 气泡内点击 [加入错题本] → 单词加入当前书的错题本（单词类）

#### 12. 高亮跨模式保留
- 阅读模式下加的高亮，切换到笔记模式后仍可见
- 笔记模式下不能修改高亮（只能加笔迹）
- 阅读模式下不能手写（要手写切到笔记模式）
- 取消高亮：点已高亮的词 → 弹气泡 → 点 [取消高亮]

---

### 第三部分：AI 对话

#### 13. 状态栏 AI 按钮（三种触发方式）

**方式一：画圈框选提问（v2.4 更新）**
- 点 AI 按钮 → 屏幕出现提示横框"点按提问 · 长按画圈框选"
- 长按并画圈 → 自动取圈的外接矩形 → 半透明高亮框 + 四角可拖微调
- 框下方同时显示输入框：可打字自定义问题；不打字直接发送 = 默认指令"请解答框内题目，给出解题步骤"
- 发送（区域截图 + 问题）→ 进入 AI 对话窗

**方式二：直接提问（v2.4 更新）**
- 点 AI 按钮 → 提示横框出现
- 手指点一下屏幕（不滑动）→ 顶部滑出通知栏式小弹窗（底部带输入框）
- 输入问题 → 发送（和当前内容无关）→ 进入 AI 对话窗

**方式三：选中文字后弹菜单**
- 阅读模式下，长按选中文字
- 右上角弹出菜单条：[查词] [高亮] [AI] [加错题本] [复制]
- 点击 [AI] → 选中文字作为上下文 → 弹出对话窗 → 输入问题 → 发送

#### 14. AI 对话窗
- 底部弹起的对话面板（像豆包/ChatGPT App）
- 支持多轮对话，保留上下文
- **对话历史**：每本书独立保存，关闭对话窗后再打开仍在
- 顶部 [清空] 按钮：清空当前书的对话历史
- 翻译气泡内 [AI] 按钮 → 预填问题"请详细解释单词的含义、用法、同义词、语法、例句"
- AI 对话窗 和 错题本 [AI 提问] Tab 是同一份数据，两个查看入口

#### 14a. 书内容引用与 Agent 化档位（v2.4 定案）
- 本版做**引用式问答**：发送问题时自动附带上下文——当前页 / 当前章节文本 + 选区文字 / 框选截图，一次请求完成，不做多步工具调用
- **AI 大纲**（侧边栏 [AI 生成大纲] 按钮转为可用）：手动触发、逐章摘要生成、结果缓存进本书；数据源云 AI 优先，降级系统 Foundation Models
- 全书 RAG（切块 / 向量索引 / 检索增强）放二期，待引用式验证真实需求后启动

#### 15. AI 服务商配置
- 设置页提供 API Key 输入
- 支持多模型：OpenAI / Claude / 豆包 / 通义 / 智谱
- 引导教程：教用户如何获取 API Key
- 请求从 App 直接发到 AI 服务商，不经服务器

---

### 第四部分：便签纸

#### 16. 便签纸（新增 MVP）
- 状态栏 [便签纸] 按钮（阅读和笔记模式都显示）
- 点击 [便签纸] → 进入"添加便签"模式 → 点击页面任意位置 → 该位置出现一张黄色便签纸
- 默认尺寸：180x180pt
- 内容：手写（PencilKit）/ 打字（UITextView）都支持
- 便签纸可拖拽移动，可双指缩放
- 长按便签纸 → [删除] 菜单
- 阅读模式下点 [便签纸] 后默认弹软键盘打字，要手写自动切到笔记模式
- 暗色模式：便签纸变深黄褐色（#3D3326）+ 白字
- 所有便签纸自动存到错题本 [便签纸] Tab

---

### 第五部分：错题本 + 复习

#### 17. 错题本（每本书独立）
- 每本书有独立错题本（错题本是当前书的"标注记录收集箱"）
- 状态栏 [错题本] 入口 → 显示当前书的错题本
- 顶部 Tab：[全部] [错题] [AI 提问] [便签纸]
- **[全部]**：当前书所有记录混合显示，按时间倒序
- **[错题]**：再细分子 Tab [单词] [句子] [错题]
- **[AI 提问]**：当前书所有 AI 对话记录（与 AI 对话窗同一份数据）
- **[便签纸]**：当前书所有便签纸记录
- 按文件内容自动显示分区：
  - 英文文件 → 显示所有 Tab
  - 数学文件 → [错题] Tab 子 Tab 只显示 [错题]

#### 18. 错题本卡片交互
- **左滑**：[删除]
- **右滑**：[已掌握]
- **卡片底部**：[跳转原文] 按钮（所有 Tab 的卡片都有）
- **长按卡片菜单**：[复制] [编辑] [取消掌握]（已掌握的卡片才有 [取消掌握]）
- **跳转原文行为**：关闭错题本 → 跳转到原文页 → 高亮闪烁 2 秒定位

#### 19. 错题本内容
- 单词：单词 + 音标 + 释义 + 原文位置
- 句子：句子原文 + 原文位置
- 错题：截图/文字 + 原文位置
- AI 提问：对话内容 + 原文位置
- 便签纸：便签内容 + 原文位置

#### 20. 复习模式
- 复习入口在状态栏
- 点 [复习] → 弹文件选择页（当前书/选文件夹/全部）→ 选完进入复习模式
- 复习模式用户可选（在设置页或开屏页设置）：
  - **闪卡式**：左右滑动翻页，右滑 = 已掌握，左滑 = 跳过（下次还复习），复习完弹总结页
  - **纯列表滚动**：按时间倒序，上下滚动翻看
- 每条卡片显示内容 + 原文出处 + [跳转原文] 按钮（跳转后高亮闪烁 2 秒）

#### 20a. FSRS 间隔复习调度（v2.5 新增）
- 每条错题本条目内置 FSRS 记忆状态：稳定性 S、难度 D、复习次数 reps、遗忘次数 lapses、状态（New/Learning/Review/Relearning）、上次/下次复习时间
- 复习时按「忘记 / 困难 / 良好 / 简单」四档评分，FSRSService 计算下次到期时间
- `isDueForReview` 判定到期条目；复习队列默认只出到期项
- 「已掌握」= 高稳定性归档，退出调度队列（保留 [取消掌握] 回滚）

#### 20b. 学习激励系统（v2.5 新增）
- **无感打卡**：阅读器内前台时长自动累计，切后台/离开即暂停落库；当天达门槛（用户自设，默认 10 分钟）即续命连续天数
- **连续天数熄灭规则**：未达标当晚 24 点才熄灭（当日补救仍有效）
- **火苗里程碑**：3/7/14/30/60/100 天触发全屏庆祝，每档只庆祝一次
- 配套视图：每日签到弹窗 / 热力图面板 / 旅程侧边卡 / 里程碑庆祝页（Gamification 组件组）
- 励志语录库（MotivationQuotes）随机展示

---

### 第六部分：设置

#### 21. 设置页结构（完整）
- **[AI 配置]**：API Key 输入（支持多服务商）/ 模型选择 / 引导教程
- **[Apple Pencil]**：双击行为（跟随系统 / 切换模式）
- **[显示]**：主题（跟随系统 / 亮 / 暗） / PDF 暗色反色（开关）
- **[阅读]**：默认高亮颜色（黄/绿/蓝/粉）/ 默认复习模式（闪卡 / 列表）
- **[同步]**：CloudKit 同步（开关）/ 最后同步时间 / [手动同步] 按钮
- **[关于]**：版本号 / 反馈 / 隐私协议

---

## 四、状态栏设计

### 状态栏布局（从左到右）
```
[模式切换] | [侧边栏] [+] | [笔*] [AI] [便签纸] [错题本] [复习]
```

- *笔图标只在笔记模式下显示
- 阅读模式下：`[模式切换] | [侧边栏] [+] | [AI] [便签纸] [错题本] [复习]`
- 笔记模式下：`[模式切换] [笔] | [侧边栏] [+] | [AI] [便签纸] [错题本] [复习]`
- 模块之间用小竖线 `|` 分隔
- 整条状态栏用 glass 背景，按钮是纯图标

### iPhone 竖屏适配
- 状态栏窄放不下所有按钮 → 折叠到右侧 [···] 菜单
- iPhone 竖屏显示：`[模式切换] | [侧边栏] [AI] [···]`
- [···] 菜单内含：[笔*] [+] [便签纸] [错题本] [复习]
- iPad 横屏 / iPhone 横屏：完整显示所有按钮

### 状态栏行为
- 状态栏常驻浮动在顶部
- Liquid Glass 半透明，透出底层 PDF
- 单击 PDF 空白处 → 隐藏/显示状态栏
- 选中状态用 accent 色高亮

### 视觉风格
- iOS 26 Liquid Glass（液态玻璃）
- 状态栏整体提供 glass 背景，按钮是纯图标

---

## 五、技术架构

### 5.1 整体架构

- **MVVM + SwiftData + XcodeGen**
- 分层：View → ViewModel → Service
- `@Observable` 宏（iOS 17+ 观察模式）
- Swift 5.0（规避 Swift 6 并发检查问题）
- `SWIFT_STRICT_CONCURRENCY: minimal`
- iOS 26.0 deployment target（Liquid Glass 需要）
- 代码用 `if #available(iOS 26, *)` 预留未来降级到 iOS 18 的可能

### 5.2 项目管理

- **XcodeGen**：继续用 `project.yml` 声明式管理
- **第三方库管理**：Swift Package Manager（SPM）
- **第三方库策略**：MVP 全部用 Apple 官方框架，零第三方依赖
  - PDFKit（PDF 阅读）
  - PencilKit（手写笔记）
  - SwiftData + CloudKit（数据存储同步）
  - SwiftUI + Liquid Glass（UI）
  - URLSession（AI API 调用）
  - 系统框架（词典查询）

### 5.3 目录结构

```
ios/LexnoteApp/
├── App/                          # App 入口
│   └── LexnoteApp.swift          # @main，SwiftData 容器初始化
├── Models/                       # SwiftData 数据模型（@Model）
│   ├── Folder.swift              # 文件夹（多级）
│   ├── Book.swift                # 书籍
│   ├── Annotation.swift          # 统一标注模型（高亮/笔迹）
│   ├── StickyNote.swift          # 便签纸
│   └── MistakeItem.swift         # 错题本条目（单词/句子/错题）
├── ViewModels/                   # 逻辑层（@Observable）
│   ├── BookshelfViewModel.swift  # 书架逻辑
│   ├── ReaderViewModel.swift     # 阅读器逻辑
│   ├── MistakeBookViewModel.swift # 错题本逻辑
│   └── ReviewViewModel.swift     # 复习逻辑
├── Views/                        # 界面层（SwiftUI View）
│   ├── Bookshelf/                # 书架相关
│   │   ├── BookshelfView.swift   # 主书架页
│   │   └── BookCard.swift         # 书籍卡片
│   ├── Reader/                   # 阅读器相关
│   │   ├── ReaderView.swift       # 阅读主视图
│   │   ├── ReaderTopBar.swift     # 状态栏
│   │   ├── SidebarView.swift      # 侧边栏（大纲/缩略图/搜索）
│   │   ├── TranslationBubble.swift # 翻译气泡
│   │   ├── StickyNoteView.swift    # 便签纸视图
│   │   └── ThumbnailGrid.swift    # 缩略图网格
│   ├── MistakeBook/              # 错题本相关
│   │   ├── MistakeBookView.swift  # 错题本主视图
│   │   └── MistakeCard.swift      # 错题卡片
│   ├── Review/                   # 复习相关
│   │   ├── ReviewView.swift       # 复习主视图
│   │   └── ReviewCard.swift       # 复习卡片
│   ├── AI/                       # AI 对话相关
│   │   ├── AIChatView.swift       # AI 对话窗
│   │   └── AIRegionSelector.swift # 框选截图
│   ├── Settings/                 # 设置页
│   │   └── SettingsView.swift     # 设置主视图
│   └── Components/               # 可复用组件
│       ├── LiquidGlassButton.swift # 玻璃风格按钮
│       ├── GlassSegmentedPicker.swift # 分段控制器
│       ├── Toast.swift            # 顶部 Toast 提示
│       ├── EmptyStateView.swift   # 空状态（插画+文案）
│       └── PageInsertSheet.swift   # 插入页面选择器
├── Services/                     # 服务层
│   ├── PDFService.swift          # PDF 加载/大纲/页面插入/缩略图/搜索
│   ├── PencilService.swift      # PencilKit 笔迹存储/双击监听
│   ├── DictionaryService.swift   # 本地+系统+AI 三层查词
│   ├── AIService.swift           # AI 对话/截图发送
│   ├── ImportService.swift      # PDF 文件导入
│   ├── HighlightService.swift   # 高亮管理（跨模式保留）
│   ├── StickyNoteService.swift  # 便签纸增删改查
│   └── MistakeBookService.swift  # 错题本增删改查/跨书查询
├── Theme/                        # 设计令牌
│   └── LexUI.swift               # 颜色/字体/间距
└── Utilities/                    # 扩展和辅助
    ├── URL+Documents.swift       # 文件路径扩展
    └── Error+Localization.swift  # 错误本地化
```

### 5.4 数据模型设计

#### Folder（文件夹）
```swift
@Model
class Folder {
    var id: UUID
    var name: String
    var parentFolder: Folder?      // 父文件夹（多级）
    var subfolders: [Folder]      // 子文件夹
    var books: [Book]              // 文件夹里的书
    var createdAt: Date
    var sortOrder: Int
}
```

#### Book（书籍）
```swift
@Model
class Book {
    var id: UUID
    var title: String
    var fileURL: URL               // PDF 文件路径（Documents 目录）
    var folder: Folder?            // 所属文件夹
    var currentPage: Int           // 当前页码
    var totalPages: Int            // 总页数
    var lastReadAt: Date?           // 最近阅读时间（用于排序）
    var createdAt: Date
    var annotations: [Annotation]  // 所有标注（高亮/笔迹）
    var stickyNotes: [StickyNote]  // 所有便签纸
    var mistakes: [MistakeItem]     // 本书错题本（单词/句子/错题）
    var aiConversations: [AIConversation]  // AI 对话历史
}
```

#### Annotation（统一标注模型）
```swift
@Model
class Annotation {
    var id: UUID
    var book: Book?
    var pageNumber: Int            // 哪一页
    var type: AnnotationType        // 类型
    var colorIndex: Int             // 颜色索引（0:黄 1:绿 2:蓝 3:粉）
    var drawingData: Data?          // PKDrawing 序列化数据（笔迹用）
    var wordRange: String?          // 高亮的文字范围
    var createdAt: Date
}

enum AnnotationType {
    case highlight                  // 高亮
    case drawing                    // 手写笔迹
    // 后续扩展：case image
}
```

#### StickyNote（便签纸）
```swift
@Model
class StickyNote {
    var id: UUID
    var book: Book?
    var pageNumber: Int            // 哪一页
    var positionX: Double          // 便签纸在页上的 x 坐标
    var positionY: Double          // 便签纸在页上的 y 坐标
    var width: Double               // 便签纸宽度（可缩放）
    var height: Double             // 便签纸高度（可缩放）
    var textContent: String?       // 打字内容
    var drawingData: Data?         // 手写内容（PKDrawing）
    var createdAt: Date
}
```

#### MistakeItem（错题本条目）
```swift
@Model
class MistakeItem {
    var id: UUID
    var book: Book?                // 所属书（每本书独立错题本）
    var type: MistakeType          // 类型
    var content: String             // 内容（单词/句子/题目）
    var translation: String?        // 翻译/答案
    var grammarNotes: String?       // 语法要点（难句卡片背面，v2.4）
    var pageNumber: Int?            // 原文页码
    var wordRange: String?          // 原文位置
    var createdAt: Date
    var isResolved: Bool            // 是否已掌握
}

enum MistakeType {
    case word                        // 单词
    case sentence                    // 句子
    case problem                     // 错题
}
```

#### AIConversation（AI 对话历史）
```swift
@Model
class AIConversation {
    var id: UUID
    var book: Book?                // 所属书（每本书独立对话历史）
    var messages: [AIMessage]      // 对话消息列表
    var createdAt: Date
    var lastActiveAt: Date
}

@Model
class AIMessage {
    var id: UUID
    var conversation: AIConversation?
    var role: AIRole                // user / assistant
    var content: String             // 文本内容
    var imageData: Data?            // 截图（如有）
    var pageNumber: Int?           // 提问时的页码（用于跳转原文）
    var wordRange: String?         // 提问时的文字位置
    var createdAt: Date
}

enum AIRole {
    case user
    case assistant
}
```

### 5.5 Service 层职责

| Service | 职责 | 关键方法 |
|---------|------|---------|
| PDFService | PDF 加载/大纲/页面插入/缩略图/全文搜索 | `loadDocument(url)` / `getOutline(doc)` / `insertPage(after:content:)` / `getThumbnail(page:size:)` / `searchText(doc:query:)` |
| PencilService | PencilKit 笔迹存储/读取/双击监听 | `saveDrawing(_:bookId:page:)` / `loadDrawing(bookId:page:)` / `setupPencilInteraction(onTap:)` |
| DictionaryService | 本地+系统+AI 三层查词 | `lookup(word:)` / `getPhrases(word:)` / `playPronunciation(word:)` |
| AIService | AI 对话/截图发送/多轮上下文 | `sendMessage(text:image:context:)` / `getHistory(bookId:)` / `clearHistory(bookId:)` |
| ImportService | PDF 文件导入 Documents 目录 | `importPDF(from:folder:)` / `copyToDocuments(url:)` |
| HighlightService | 高亮管理（跨模式保留） | `addHighlight(word:page:color:)` / `removeHighlight(word:)` / `getHighlights(page:)` |
| StickyNoteService | 便签纸增删改查 | `add(book:page:position:)` / `update(id:text:drawing:)` / `delete(id:)` / `getByBook(bookId:)` |
| MistakeBookService | 错题本增删改查/跨书查询 | `add(book:type:content:)` / `getByBook(bookId:)` / `getByFolders(folderIds:)` / `markResolved(id:)` |
| ECDICTOfflineDatabase | ECDICT 离线词典（SQLite + NSCache + 词态还原，柯林斯星级/牛津/考纲标签） | `lookup(word:)` |
| Lemmatizer | 屈折词变体还原（running→run、went→go） | `lemma(of:)` |
| AIGenerationService | 生成引擎 + GenerationCache 缓存读写/失效 | `generateText(prompt:)` / `cachedPayload(...)` / `storePayload(...)` |
| WordTreeService | 单词树生成与解析（§10a 三层链） | `loadTree(for:context:)` |
| GrammarService / SentenceTranslationService | 句子翻译六级流水线 + 按需语法分析（§10b） | `translation(sentence:smart:)` / `grammarPoints(sentence:)` |
| AppleTranslationService / OnlineMTService / LocalTranslationService | 苹果系统离线翻译 / 有道·谷歌在线机翻竞速 / 本地句型重构与离线语法兜底 | 各自 `translate(...)` |
| FSRSService | FSRS-4.5 间隔复习调度（S/D/reps/lapses 状态机） | `schedule(item:rating:)` / `applyReview(item:rating:context:)` |
| StudyTrackingService | 无感打卡/连续天数/火苗里程碑 | `startSession()` / `pauseAndFlush(context:)` |
| PDFExportService | 书籍导出 PDF（书架长按菜单 [导出 PDF]） | `export(book:)` |

### 5.6 ViewModel 划分

| ViewModel | 对应 View | 职责 |
|-----------|-----------|------|
| BookshelfViewModel | BookshelfView | 文件夹导航/书籍列表/导入/排序/搜索/删除级联 |
| ReaderViewModel | ReaderView | 模式切换/PDF 渲染/查词/AI/高亮/便签纸/状态恢复 |
| MistakeBookViewModel | MistakeBookView | 按书查看错题本/Tab 切换/分类显示/跳转原文 |
| ReviewViewModel | ReviewView | 选文件/合并错题/闪卡 or 列表模式/跳转原文 |

### 5.7 持久化

- **SwiftData + CloudKit**
- 数据模型用 `@Model` 宏
- CloudKit 自动同步，零服务器
- 同步冲突策略：last-write-wins（最后修改者赢）
- 未登录 iCloud 时：弹 alert 提示"数据不会同步，是否去设置？" → 用户选择后继续本地使用
- 同步状态显示在设置页 [同步] 分组（最后同步时间 / 是否有错误）
- 设置页提供 [手动同步] 按钮
- PDF 文件存 Documents 目录，不存数据库
- 笔迹（PKDrawing）序列化为 `Data` 存数据库

### 5.8 AI 接入

- 用户自配 API Key（现阶段）
- 请求从 App 直接发到 AI 服务商
- 支持多服务商（OpenAI / Claude / 豆包 / 通义 / 智谱）
- 设置页提供 API Key 配置 + 引导教程
- 对话历史按书存储（AIConversation 模型）
- AI 对话窗 和 错题本 [AI 提问] Tab 共享同一份数据
- 未来可加订阅制（提供内置 Key 给不懂技术的用户）

### 5.8a 翻译流水线（v2.5 定案）

句子翻译六级降级（SentenceTranslationService 统一编排，结果全部按句缓存进 GenerationCache）：
1. 本地缓存回显（自动过滤历史脏数据：占位文案/编码乱码）
2. 苹果系统离线翻译（iOS 26 Translation 框架 + 离线语言包；设置可选「离线优先」则提前到 AI 之前）
3. 云端大模型 AI 翻译（智能润色 / 严格直译两档 prompt）
4. 在线神经机器翻译竞速（有道 / 谷歌 / MyMemory）
5. 苹果系统离线翻译（未启用离线优先时的兜底）
6. 本地句型结构重构（完全离线的最后防线）

语法分析两级：云 AI 成分拆解法（要点列表 JSON）→ 本地规则语法分析器兜底。
所有生成内容带真实来源标注（GenerationSource：本地词典/端侧模型/云端 AI/在线翻译/离线翻译/离线兜底），展示层如实显示。

### 5.9 词典

- 本地 ECDICT 离线词典：SQLite 打包进 App（5.9 万词 / 7.2MB），含音标/释义/例句/柯林斯星级/牛津核心/考纲标签（zk/gk/cet4/cet6/ky/toefl/ielts/gre）/词形变换
- Lemmatizer 词态还原：查不到原词先还原词元再查（running→run、went→go），气泡显示「原型」徽章
- 系统 DCSCopyTextDefinition 兜底
- AI 补充（本地和系统都没有时）
- 短语搭配查询（点击单词列出高频短语）

### 5.10 PencilKit

- 使用 Apple 官方 PKToolPicker（不自建工具栏）
- 状态栏笔图标控制工具栏显隐
- 撤销/重做按钮在状态栏（仅笔记模式显示）
- UIPencilInteraction 监听双击笔身
- PKDrawing 按页存储（每页一个 Data）
- 笔迹层级在 PDF 文字上层
- 笔迹颜色用 PencilKit 自带调色板
- App 设置页提供双击行为配置（跟随系统 / 切换模式）
- 画布载体（v2.4）：`PDFPageOverlayViewProvider` 每页一块 PKCanvasView，随页面缩放/滚动自动变换，笔迹坐标即页面坐标
- 生命周期：`pdfView(_:willDisplay:overlayView:forPage:)` 加载该页笔迹，`willEndDisplaying` 保存

### 5.11 商业化

- 现阶段完全免费
- 用户自配 AI Key
- 未来加订阅制（提供内置 Key 给不懂技术的用户）
- 订阅制需要后端，先做纯客户端，后端以后再搭

### 5.12 测试策略

- MVP 对核心 Service 写单元测试（Swift Testing）
- 覆盖的 Service：DictionaryService / AIService / MistakeBookService / PencilService / HighlightService / StickyNoteService
- 覆盖率目标：≥ 60%
- 不做 UI 测试（后续版本补）

---

## 六、MVP 范围

### 第一批做（MVP）
1. 书架（多级文件夹 + 长按菜单 + 搜索 + 级联删除）
2. PDF 导入和阅读（双指缩放 / 双页 / 暗色反色 / 单击隐藏状态栏 / 全文搜索）
3. 阅读/笔记模式切换
4. Apple Pencil 手写笔记（含撤销/重做）
5. 笔迹按页存储 + CloudKit 同步
6. 插入页面（空白/横线/其他 PDF 页面，自动迁移笔迹）
7. 侧边栏（大纲 / 缩略图 / 搜索，无大纲时预留 AI 按钮）
8. 点击单词翻译气泡（单词+音标+发音+释义+短语，下方位置，点别处关闭）
9. 词典（本地+系统+AI 混合）
10. 高亮（4 色）+ 自动加入错题本
11. 高亮跨模式保留
12. 便签纸（手写/打字 / 拖拽 / 缩放 / 暗色变深黄）
13. AI 对话（框选截图 / 直接提问 / 选中文字提问）
14. AI 多模型配置 + 引导教程
15. AI 对话历史按书存储
16. 错题本（每书独立，4 个 Tab：全部/错题/AI 提问/便签纸，错题再分子 Tab）
17. 错题本卡片交互（左滑删除/右滑已掌握/跳转原文闪烁定位/长按菜单）
18. 复习模式（闪卡 / 列表，用户可选）
19. 设置页（AI/Pencil/显示/阅读/同步/关于）
20. 首次启动（空书架 + 顶部黄色提示条）
21. 空状态（插画 + 引导文案）
22. 错误提示（顶部 Toast）
23. 状态恢复（只恢复页码）
24. App 图标 + 启动屏
25. 中英双语 + App Store 上架
26. CloudKit 未登录提示 + 同步状态显示
27. 注册 PDF 打开方式（从其他 App 共享导入）
28. 单词树：构词树 + 词族变形 + 语义网 + 考纲标注，三层链生成 + 按词缓存，气泡 [词树] → 全屏词详情页（v2.4）
29. 长按选句：翻译 + 按需语法分析（要点列表），难句卡片存译文 + 语法要点（v2.4）
30. AI 引用式上下文：提问自动附带当前页/章文本 + 选区/截图（v2.4）
31. AI 大纲：无内嵌目录的书手动触发逐章摘要生成 + 缓存（v2.4）
32. 手写画布重构：每页一块 PKCanvasView（PDFPageOverlayViewProvider），双指缩放/滚动原生生效（v2.4）
33. FSRS 间隔复习调度（忘记/困难/良好/简单四档评分，到期队列）（v2.5）
34. 学习激励系统：无感打卡 + 连续天数 + 火苗里程碑庆祝 + 热力图（v2.5）
35. 句子翻译六级流水线（苹果离线翻译/在线机翻竞速/AI 润色/本地兜底，全链路缓存）（v2.5）
36. ECDICT 离线词典打包（5.9 万词 SQLite）+ 词态还原 + 柯林斯/牛津/考纲徽章（v2.5）
37. 长按选整句手势 + 按住拖动精修选区（系统编辑菜单拦截）（v2.5）
38. AI 快捷提问条（点按提问 → 点击位置弹出小输入卡 → 进对话窗发送）（v2.5）
39. 数学公式渲染（AI 解答中的 Markdown/公式排版）（v2.5）

### 暂不做（后续版本）
- 录音
- 插入图片（作为独立标注）
- EPUB 支持
- 订阅制 + 后端
- 多设备同步营销（CloudKit 已支持，但不强调）
- 全书 RAG（切块/向量索引/检索增强，二期待引用式验证需求，v2.4 定）
- 内置/下载开源大模型（4B 级 2~4GB，违反零依赖策略，v2.4 定）
- 单词树场景网（搭配、书内出现位置，v2.4 定）
- 语法逐词成分染色（本地小模型易标错，v2.4 定）
- 纸张模板扩展（方格纸、点阵纸、五线谱、草稿纸等）
- 用户反馈入口（MVP 用邮件）
- iPad Stage Manager 优化
- PencilHover 悬停预览

---

## 七、UI 设计规范

### 整体视觉
- **明暗双主题**：跟随系统明暗模式（设置页可强制切换）
- **主色**：系统蓝（`Color.accentColor` / `.blue`）
- **Liquid Glass**：iOS 26 原生玻璃效果，用于操作型界面

### Liquid Glass 使用原则

**核心原则：内容阅读型用纯色，交互操作型用 glass。**

| 组件 | 样式 | 理由 |
|------|------|------|
| 状态栏（整条） | glass 背景 | 操作型 |
| 分段按钮（阅读/笔记、页面/大纲、Tab 切换） | glass 胶囊 | 操作型 |
| AI 对话窗 | glass 半透明 | 交互型 |
| 顶部 Toast 提示 | glass 背景 | 操作型 |
| 侧边栏面板 | 纯色背景 | 导航型 |
| 翻译气泡 | 纯白卡片 + 圆角 + 阴影 | 阅读型 |
| 错题本卡片 | 纯白卡片 + 圆角 + 细边框 | 阅读型 |
| 复习列表卡片 | 纯白卡片 + 圆角 + 细边框 | 阅读型 |
| 便签纸 | 黄色（明色）/ 深黄褐（暗色）+ 圆角 + 阴影 | 阅读型 |

### 参考对象
- **Apple Music 底部播放控制栏**：状态栏 glass 背景 + 纯图标按钮 + glass 胶囊分段
- **Apple Books / GoodNotes**：阅读区纯净，状态栏浮动

---

### 书架页布局

#### 整体结构（NavigationSplitView 三栏自适应）
- **iPad**：侧边栏常驻或可缩回 + 主区域
- **iPhone 横屏**：两栏（侧边栏可缩回）
- **iPhone 竖屏**：全屏导航（侧边栏隐藏，hamburger 按钮呼出）

#### 侧边栏
- **收藏**：用户收藏的文件夹快捷入口
- **最近阅读**：最近读过的书
- **全部文稿**：默认入口
- **文件夹快捷方式**：用户添加的常用文件夹

#### 主区域顶部工具条（Liquid Glass）
```
[筛选: 全部/文件夹/文件 ▾]  [搜索]  [+]  [视图+排序 ▾]
```

- **筛选按钮**（二级菜单）：
  - 全部显示
  - 只看文件夹
  - 只看文件

- **搜索按钮**：展开顶部搜索栏 → 搜书名 / 错题本内容

- **新建按钮**（`+`）：新建文件夹 / 导入文件

- **视图+排序按钮**（二级菜单）：
  - 选取项目
  - ────
  - 网格视图
  - 列表视图
  - ────
  - 按创建日期
  - 按修改日期
  - 按名称
  - 按类型

- 书列表默认按最近阅读时间排序

#### PDF 导入流程
- 点 [+] → [导入文件] → 文件选择器 → 选完复制到当前文件夹
- 导入进度：顶部 Toast "正在导入《书名》（30%）..."
- 同名文件：自动加后缀 _2、_3

---

### 阅读页布局

#### 状态栏布局
```
[阅读|笔记] | [侧边栏] [+] | [笔*] [AI] [便签纸] [错题本] [复习]
```

- 模块之间用小竖线 `|` 分隔
- 第一组：模式切换（glass 胶囊分段按钮）
- 第二组：页面操作（侧边栏 / 插入页）
- 第三组：功能（笔 / AI / 便签纸 / 错题本 / 复习）
- *笔图标只在笔记模式显示
- 整条状态栏用 glass 背景，按钮是纯图标

#### 状态栏行为
- 状态栏常驻浮动在顶部
- Liquid Glass 半透明，透出底层 PDF
- 单击 PDF 空白 → 隐藏/显示状态栏

#### 翻译气泡样式

```
┌─────────────────────────┐
│ word  /wɜːrd/  🔊       │  ← 单词 + 音标 + 发音
│ n. 单词，话语            │  ← 释义
│                          │
│ 📌 take off  起飞/脱下   │  ← 短语搭配（如有）
│ 📌 take on  承担         │
│                          │
│ [AI] [加入错题本] [高亮] │  ← 功能按钮
└─────────────────────────┘
```

- 纯白卡片 + 圆角 + 阴影
- 出现在单词下方（空间不够翻上方）
- 点屏幕任意位置关闭
- 长按气泡 → 复制

#### 便签纸样式
- 默认尺寸 180x180pt
- 黄色背景（明色 #FFE066 / 暗色 #3D3326 + 白字）
- 圆角 + 阴影
- 可拖拽 / 可双指缩放
- 长按 → [删除] 菜单

#### AI 对话窗样式
- 底部弹起的对话面板
- Liquid Glass 半透明背景
- 支持多轮对话
- 输入框 + 发送按钮
- 顶部 [清空] 按钮

---

### 错题本卡片样式

- 纯白卡片 + 圆角 + 细边框
- 每条错题显示：
  - 类型图标（单词/句子/错题/AI 提问/便签纸）
  - 内容
  - 原文出处（书名 + 页码）
  - [跳转原文] 按钮（卡片底部）
- 左滑 → [删除]
- 右滑 → [已掌握]
- 长按 → [复制] [编辑] [取消掌握] 菜单

---

## 八、交互流程图

### 核心闭环：读 → 写 → 查 → 问 → 标 → 签

```
导入 PDF
  ↓
书架（多级文件夹）
  ↓
打开 PDF → 阅读模式
  ↓
┌─────────────────────────────────┐
│  阅读模式                        │
│  ├── 点击单词 → 翻译气泡         │
│  │   ├── [发音]                 │
│  │   ├── [AI] → 对话窗          │
│  │   ├── [加入错题本] → 单词类   │
│  │   └── [高亮] → 4 色选择      │
│  ├── 长按选中文字 → 菜单条       │
│  │   ├── [查词]                 │
│  │   ├── [高亮]                 │
│  │   ├── [AI] → 对话窗          │
│  │   ├── [加错题本] → 句子类     │
│  │   └── [复制]                 │
│  ├── [AI 按钮] → 框选/直接问    │
│  │   ├── 滑动 → 截图 → 对话窗   │
│  │   └── 点击 → 直接对话窗      │
│  └── [便签纸] → 添加便签        │
│      └── 手写/打字 → 存错题本   │
└─────────────────────────────────┘
  ↓
切换到笔记模式（滑块 / Pencil 双击）
  ↓
┌─────────────────────────────────┐
│  笔记模式                        │
│  ├── Pencil 手写笔迹            │
│  ├── [笔图标] → PKToolPicker    │
│  ├── [撤销] [重做]              │
│  ├── 高亮仍可见（不可修改）     │
│  └── [AI] [便签纸] [错题本] [复习] 可用  │
└─────────────────────────────────┘
  ↓
错题本（状态栏入口）
  ├── [全部] Tab：所有记录混合显示
  ├── [错题] Tab → [单词] [句子] [错题] 子 Tab
  ├── [AI 提问] Tab：所有 AI 对话记录
  └── [便签纸] Tab：所有便签纸
  ↓
复习（状态栏入口）→ 选文件 → 闪卡 / 列表
```

---

## 九、用户首次体验与状态恢复

### 首次启动
- 打开 App → 空书架（无任何书）
- 顶部黄色提示条："点这里看新手教程"
- 提示条可关闭（点右侧 X）
- 点提示条 → 弹出引导教程（教用户怎么导入 PDF、配 API Key、用 AI）

### 空状态设计
- **书架空**：中间插画（打开的书 + 箭头）+ "导入第一本 PDF" 按钮
- **错题本空**："读完一本书后，这里会出现你的单词本/错题本"
- **复习空**："选中要复习的书后开始"
- **AI 对话窗空**："有问题就问，AI 会帮你解答"

### 错误提示
- 统一用顶部 Toast 轻提示（3 秒后自动消失）
- 错误不阻塞用户操作
- 示例：
  - "查不到这个词，试试 AI"
  - "网络连不上，已重试 3 次"
  - "AI 请求失败，请检查 API Key"
  - "CloudKit 同步失败，将在下次自动重试"

### 状态恢复
- 退出 App 后重开：自动恢复到上次的书籍 + 上次页码
- 其他 UI 状态不恢复（默认阅读模式 / 关闭对话窗 / 关闭侧边栏）

---

## 十、跨端适配与本地化

### iPad / iPhone 适配
- **iPad 横屏**：状态栏完整显示 / 阅读页双页 / 侧边栏常驻 280pt
- **iPad 竖屏**：状态栏完整显示 / 阅读页单页 / 侧边栏可缩回
- **iPhone 横屏**：状态栏完整显示 / 阅读页单页 / 侧边栏可缩回
- **iPhone 竖屏**：状态栏折叠到「···」菜单 / 阅读页单页 / 侧边栏全屏覆盖

### iOS 版本兼容
- Deployment target：iOS 26.0
- 代码用 `if #available(iOS 26, *)` 写 Liquid Glass 调用
- 未来如果覆盖用户面太窄，可降低到 iOS 18（需用 .ultraThinMaterial 替代 Liquid Glass）

### 本地化
- 界面支持中文 + 英文双语（Localizable.strings）
- 用户系统语言自动切换
- 词典数据本身：英文→中文，中文用户无需切语言

### App Store 上架
- 现阶段免费上架
- 隐私协议内容：
  - "App 不收集任何用户数据"
  - "AI API Key 由用户自行配置，App 直接将请求发送到用户指定的 AI 服务商，不经任何中间服务器"
  - "对话历史仅存储在本地和用户的 iCloud，App 开发者无法访问"
- 反馈渠道：MVP 阶段用邮件（设置页 [关于] → [反馈]）

---

## 十一、性能基线

### 支持规模
- 单本 PDF 最大页数：2000 页
- 单本书笔迹条数：2000 条
- 单本书错题本条数：5000 条
- 单本书便签纸：500 张
- 单本书 AI 对话历史：10000 条消息

### 性能优化策略
- 缩略图网格虚拟加载（LazyVGrid，只渲染可见项）
- PDFKit 的 PDFView 用 `usePageViewController(false)` + 垂直滚动
- 笔迹/高亮按需加载（进入某页才加载该页的笔迹）
- 错题本列表分页加载（每页 50 条）
- AI 对话历史分页加载（每页 30 条）

### 性能验证（v2.4）
- 里程碑节点用真机自动化（仓库 ios-real-device-automation skill）实测：大书滚动帧率 / 模式切换耗时 / 导入耗时
- 验收目标：阅读↔笔记切换无感知（<100ms，画布重构后天然达成）、2000 页书滚动无卡顿、笔记模式手势零冲突

---

## 十二、App 形象

### App 图标
- 深蓝底（#0A2540 或系统蓝 .blue 深色变体）
- 白色"Lex"手写体（或一只简约白色钢笔尖）
- 圆角方形（iOS 26 默认图标样式）

### 启动屏（Launch Screen）
- 纯色背景（深蓝）
- 居中 Logo
- 1 秒后淡出，进入书架
- iOS 26 默认启动屏样式

---

## 十三、数据模型概览

### 核心模型
```
Book（书籍）
├── id: UUID
├── title: String
├── fileURL: URL（PDF 文件路径）
├── folder: Folder?（所属文件夹）
├── currentPage: Int
├── totalPages: Int
├── lastReadAt: Date?
├── annotations: [Annotation]（高亮 + 笔迹）
├── stickyNotes: [StickyNote]（便签纸）
├── mistakes: [MistakeItem]（错题本）
└── aiConversations: [AIConversation]（AI 对话历史）

Folder（文件夹）
├── id: UUID
├── name: String
├── parent: Folder?（父文件夹，支持多级）
└── children: [Folder] + [Book]

Annotation（笔记/高亮）
├── id: UUID
├── book: Book
├── pageNumber: Int
├── type: enum { drawing, highlight }
├── colorIndex: Int（0:黄 1:绿 2:蓝 3:粉）
├── drawingData: Data?（PKDrawing 序列化）
└── wordRange: String?（高亮的单词）

StickyNote（便签纸）
├── id: UUID
├── book: Book
├── pageNumber: Int
├── position: (x, y)
├── size: (width, height)
├── textContent: String?（打字内容）
└── drawingData: Data?（手写内容）

MistakeItem（错题本条目）
├── id: UUID
├── book: Book
├── type: enum { word, sentence, problem }
├── content: String
├── translation: String?（单词的释义）
├── grammarNotes: String?（句子的语法要点，v2.4）
├── pageNumber: Int?
├── wordRange: String?
├── isResolved: Bool
└── createdAt: Date

AIConversation（AI 对话历史）
├── id: UUID
├── book: Book
├── messages: [AIMessage]
└── lastActiveAt: Date

AIMessage（单条 AI 消息）
├── id: UUID
├── conversation: AIConversation
├── role: enum { user, assistant }
├── content: String
├── imageData: Data?（截图）
├── pageNumber: Int?（用于跳转原文）
└── createdAt: Date
```

---

## 十四、开发优先级

### Phase 1：基础骨架
- 项目搭建（XcodeGen + MVVM + SwiftData）
- 书架 + 文件夹 + 长按菜单 + 搜索
- PDF 导入和阅读（双指缩放 / 双页 / 暗色反色 / 全文搜索）
- 设置页骨架

### Phase 2：双模式 + 笔记
- 阅读/笔记模式切换
- 画布架构重构（v2.4 最优先）：PDFPageOverlayViewProvider 每页画布，删除触摸转发代码，双指缩放/滚动原生生效
- PencilKit 手写
- 笔迹存储
- 撤销/重做
- 插入页面（含自动迁移笔迹）
- 侧边栏（大纲 / 缩略图 / 搜索）

### Phase 3：查词 + 翻译 + 高亮
- 翻译气泡（位置、关闭、中文 PDF 处理）
- 词典（本地+系统）
- 短语识别
- 单词树（v2.4）：三层链生成 + 按词缓存 + 全屏词详情页
- 长按选句（v2.4）：翻译 + 按需语法分析 + 难句卡片
- 高亮（4 色 + 跨模式保留）

### Phase 4：AI 对话
- AI 按钮 + 框选/直接问
- 画圈套选交互（v2.4）：外接矩形 + 四角微调 + 框下输入框 + 默认解题指令
- 引用式上下文（v2.4）：当前页/章文本自动附带
- AI 大纲（v2.4）：手动生成 + 缓存
- 对话窗
- 选中文字菜单
- API Key 配置
- 对话历史按书存储
- 跳转原文闪烁

### Phase 5：便签纸 + 错题本 + 复习
- 便签纸（手写/打字 / 拖拽 / 缩放 / 暗色变深黄）
- 错题本（每书独立，4 个 Tab + 错题子 Tab）
- 错题本卡片交互（左滑/右滑/长按）
- 复习模式（闪卡 / 列表，用户可选）

### Phase 6：打磨
- 设置页完整化
- 引导教程
- CloudKit 同步 + 未登录提示
- Liquid Glass 视觉
- 首次启动 + 空状态 + Toast 提示
- App 图标 + 启动屏
- 中英双语
- App Store 上架准备

---

## 十五、文档变更记录

| 版本 | 日期 | 变更 |
|------|------|------|
| v2.0 | 2026-07-16 | 初版，由 grill-me 追问式梳理生成 |
| v2.1 | 2026-07-16 | 新增第七章 UI 设计规范（Liquid Glass 使用原则、书架/阅读页/状态栏/侧边栏布局）；后续版本补充 AI 生成大纲、纸张模板扩展 |
| v2.2 | 2026-07-16 | 扩展第五章为技术架构（目录结构、数据模型设计、Service 层职责、ViewModel 划分）；确认 XcodeGen + SPM + 零第三方依赖策略 |
| v2.3 | 2026-07-18 | grill-me 第二轮梳理 37 个新决策：便签纸提前到 MVP（新增 StickyNoteService、StickyNote 模型）、错题本扩展为 4 Tab（全部/错题/AI 提问/便签纸）、新增 AIConversation 模型（AI 历史按书存）、状态栏布局更新（加 [便签纸] 按钮）、设置页完整化（6 分组）、首次启动/空状态/Toast 错误提示规范、PDF 阅读 4 项细节（缩放/双页/反色/单击隐藏状态栏）、书架长按菜单 6 项、删除书籍级联、错题本卡片交互（左滑/右滑/长按）、复习模式可选闪卡/列表、翻译气泡位置（下方+点别处关闭）、高亮 4 色、PencilKit 撤销/重做按钮、CloudKit 未登录提示 + last-write-wins、App 图标 + 启动屏、注册 PDF 打开方式、PDF 全文搜索、跨端适配（iPhone 折叠菜单 / iOS 26 降级预留）、中英双语 + App Store 上架、性能基线（2000 页 / 2000 笔迹 / 5000 错题）、测试策略（核心 Service 单测 ≥60%）、状态恢复（只恢复页码）、插入页自动迁移笔迹、暗色便签纸变深黄 |
| v2.4 | 2026-08-16 | grill-me 第三轮梳理 12 个新决策：①单词树（构词树+词族变形+语义网+考纲标注；三层链：离线词库→系统 Foundation Models→云 AI，按词缓存；气泡 [词树] 按钮进全屏词详情页；不做搭配/书内出现位置）②长按选句（翻译即时+语法分析按需点开生成并缓存；要点列表不逐词染色；难句卡片背面存译文+语法要点，MistakeItem 新增 grammarNotes）③手写画布架构重构（废弃全屏浮层+触摸转发，改 PDFPageOverlayViewProvider 每页一块 PKCanvasView，双指缩放/滚动原生、笔迹坐标绑页面、手指永不误画）④AI 问答交互（待命态：点屏幕=通知栏式弹窗直接问；长按画圈=外接矩形+四角微调+框下输入框，不打字默认"解答框内题目"）⑤AI Agent 化档位（本版引用式：自动附当前页/章+选区/截图；AI 大纲转 MVP 手动生成+缓存；全书 RAG 放二期）⑥性能预防性验收（真机自动化实测，模式切换 <100ms） |
| v2.5 | 2026-08-22 | 实现回写（代码先行、文档补账）：①FSRS-4.5 间隔复习调度落地（MistakeItem 增 S/D/reps/lapses/state/到期时间字段，FSRSService 四档评分调度，「已掌握」=高稳定性归档）②学习激励系统（StudyTrackingService 无感打卡、连续天数当晚 24 点熄灭规则、3/7/14/30/60/100 火苗里程碑一次性庆祝、热力图/签到弹窗/旅程卡视图组）③句子翻译六级流水线定案（缓存过滤脏数据→苹果离线→云 AI 润色/直译→有道·谷歌·MyMemory 竞速→苹果离线兜底→本地句型重构，全链路按句缓存）④GenerationSource 来源枚举补齐（在线翻译/离线翻译/离线兜底），展示层如实标注⑤ECDICT 离线词典打包落地（5.9 万词/7.2MB SQLite + Lemmatizer 词态还原 + 柯林斯星级/牛津核心/考纲标签徽章）⑥长按选整句手势 + 按住拖动精修（拦截系统编辑菜单）⑦AI 快捷提问条（§13 方式二落地）、数学 Markdown 渲染、PDFExportService 导出。ios/ 目录纳入 git 版本控制 |
