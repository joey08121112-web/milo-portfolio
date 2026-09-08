# 自研墨迹渲染引擎 · Phase 0 立项简报

> 交接文档 · 2026-08-26 · 由 Lexnote 手写链路两天的真机调试结论沉淀而来
> 用法：在新对话窗口对本 AI 说「读取 docs/自研墨迹引擎-Phase0-立项简报.md，开始执行 Phase 0」即可无缝接手。

---

## 一、为什么走到自研这条路（决策链，勿重复试错）

目标问题：PDF 上手写，**放大后墨迹发虚 + 落笔时已有字迹亚像素抖动**。

当前书写基于 PencilKit（PKCanvasView 按 PDFPageOverlayViewProvider 挂载到每页）。两天真机调试已实证以下结论，**新会话不要再走这些弯路**：

| # | 已证伪路线 | 实测结果 |
|---|---|---|
| 1 | contentScaleFactor 倍率补偿（含缩放中实时刷新） | PencilKit 的 Metal 渲染不理会 UIView.contentScaleFactor，放大依旧发虚；纯耗内存 |
| 2 | 缩放结束 drawing 自赋值强制重绘 | 模糊无改善；且误挂在 pan 手势上导致每次滚动全量重渲染所有字迹页 = 全局严重卡顿 |
| 3 | 触摸派发回调里动态切换手势 isEnabled | 与系统手势仲裁器重入相撞 →「System gesture gate timed out」→ 全输入瘫痪。任何动态开关手势的方案都禁止 |
| 4 | 静态标志位（如 isPenStrokeActive）驱动拦截手势 | 笔画被系统取消时 ended/cancelled 不送达，标志永久卡死 → 吞掉所有手指触摸 |

**平台边界结论**：PencilKit 渲染层不接受外部精度调整。竞品 BBNotes 的"清晰"本质是产品取舍——它把最大缩放锁死在适配屏幕，墨迹永远不被拉伸。本项目已采用同款策略（ReaderPDFView.noteZoomLocked），但"放大书写清晰"仍无解 → 这就是自研的动机。

## 二、硬件与运行时事实（影响算法设计）

- 用户笔：第三方圆盘头电容笔，**走苹果笔协议**（UITouch.type = .pencil，radius ≈ 0.2，**force 恒 1.00 假压感**）→ 压感调制无意义，宽度恒定即可
- 手指触摸：type = .direct，radius 31~62pt，force 0
- 设备走「Apple Pencil」档（drawingPolicy=.pencilOnly）：画布原生拒收手指/手掌墨水；滚动 pan 只认 .direct；iPadOS 有系统级笔优先防掌
- 系统：iOS 26 SDK / Xcode 26；SwiftData 存储；项目可编译验证：`ios/build.sh`（EXIT_CODE=0 即通过）
- 已知系统噪音（勿当 App bug 排查）：handwritingd 反复断连、System gesture gate 偶发超时、PKEditMenu 尝试失败、Suspect normalizing stroke order——均来自 PencilKit/系统内部

## 三、目标与非目标

**目标**
1. 任意缩放倍率下墨迹锐利（1:1 像素渲染，永不拉伸）
2. 书写跟手不抖（平滑 + 预测触点低延迟管线）
3. 兼容现有数据：老用户 PKDrawing 笔记无损迁移
4. 复用现有集成面：继续以 PDFPageOverlayViewProvider 方式挂页、保留判笔路由经验

**非目标**
- 不做压感粗细（硬件假压感）、不做墨水纹理特效、不追 BBNotes 全部功能
- 不替换 PDFKit 阅读层（只换墨迹层）

## 四、技术方案（六模块）

### 架构总览
```
UITouch → 触摸捕获层(①) → 平滑/预测管线(③) → 湿层 Metal 实时渲染(④)
                                              ↓ 抬笔
           页坐标模型(②) ←──────────── 干层位图缓存(④，按当前缩放重光栅化)
                  ↓
            存储迁移层(⑥)：自有格式 ↔ PKDrawing 互转
```
**清晰度的关键**：画布 bounds = 当前屏幕实际显示尺寸（不再是页面 pt 尺寸），页面坐标 ↔ 画布坐标用 zoomScale 映射。墨迹永远 1:1 物理像素，缩放变化时干层重画一次即锐利。

### 模块要点
| # | 模块 | 核心内容 |
|---|---|---|
| ① | 触摸捕获 | UIView 重写 touches*；`event.coalescedTouches` 取全采样；`predictedTouches` 走湿层即时渲染、真实点到达后回替 |
| ② | 笔迹模型 | `Stroke { points: [(x,y,t)], color, width }`；笔画数组即文档；UndoManager 集成 |
| ③ | 平滑管线 | 一手欧元滤波器（自适应去抖）→ Catmull-Rom 样条插点 → 变宽度描边（圆头圆拐角） |
| ④ | 渲染引擎 | 湿层：MTKView 逐段画三角带；干层：抬笔后把湿层内容烘进位图缓存；缩放/翻页触发干层按新倍率重光栅化 |
| ⑤ | PDF 集成 | 沿用 Coordinator.activeCanvases 缓存池模式；zoomScale KVO/手势钩子 → 干层重画 |
| ⑥ | 存储迁移 | `PKDrawing → [OwnStroke]` 解码器（PKStroke path 点可遍历）；双向转换保底导出 |

## 五、Phase 0 可行性尖刺规格（先做这个，2 周）

**唯一要回答的问题：自研渲染在放大 3x 下的清晰度+流畅度，是否显著优于 PencilKit？**

范围（严格限定，禁止扩散）：
1. 单页 demo view：手指/笔写线（无需判笔路由，直接全接收）
2. 一手欧元滤波 + Catmull-Rom + 圆头描边（CoreGraphics 即可，Metal 可后置）
3. 画布尺寸=屏幕尺寸 × 当前 zoomScale 映射，捏合缩放实时重映射
4. 左右分屏对照：上半 PencilKit 同步画同样轨迹，下半自研——肉眼+截图对比

验收标准：
- 放大 3x 下自研线条边缘明显更实（截图对比）
- 快速画圈无明显折线感、延迟 ≤ PencilKit
- 单帧绘制耗时 < 8ms（iPhone XR 级设备）

**产出**：对比截图 ×2 + 一页纸结论（GO / NO-GO / 有条件GO）。

### 进阶选项 · Phase 0+「单页合并渲染原型」（2026-08-26 新增）

背景追问：「我们不能像 BBnotes/Gaganote 那样合并渲染吗？」——能，但等于把 App 地基从
「PDF 阅读器」换成「画布应用」：需接管 PDF 页面渲染（PDFPage.draw）、自有滚动缩放、
并重建文字选择体系（点词查词/划句问AI 全依赖 PDFKit selection），单人业余合计 6~12 个月。

折中验证法：不转全 App，只做**一页**的合并渲染原型——
1. `PDFPage.draw(with:to:)` 把纸面画进自绘视图（含纸面纹理底色）
2. 自研墨迹层画在同一渲染树（Phase 0 的管线直接复用）
3. 自带捏合缩放（zoom 变化 → 纸与墨同一倍率重光栅化）
4. 与现有「PDFKit+悬浮画布」同内容左右分屏对比

判定：若合并渲染的手感优势是质变级 → 全面立项才有底气；若差距不大 → 留在现架构，
省下半年弯路。周期：在 Phase 0 基础上 +1~2 周。

## 六、可复用资产（都在本仓库）

- 判笔/路由全套经验：`StylusAwareCanvas.swift`、`StylusGestureRecognizers.swift`（苹果笔协议识别、pan 只认 .direct 等）
- 挂页模式：`ReaderPDFContainer.swift` 的 PDFPageOverlayViewProvider + activeCanvases 缓存池
- 编译验证：`ios/build.sh`
- 踩坑史全文：`.workbuddy/iOS笔记模式修复记录.md`、本文档第一节

## 七、风险清单

1. 低延迟手感调参必须真机迭代（AI 无法代劳的部分）——预留每周调参时间
2. 老 iPad 性能：干层位图内存需按页 LRU 管理
3. PKDrawing 迁移若有解析失败的笔画：降级为该页快照图，勿丢用户数据
4. 工程周期挤压考研复习（408）——建议固定每日时段，Phase 0 结论出来再决定全面立项

## 八、给 AI 协作者的工作指引

- 每轮只实现一个模块，实现前先输出设计要点让用户确认
- 所有代码改动跑通 `ios/build.sh` 再交付
- 平滑参数（滤波截止频率等）给出默认值+调节说明，标注"需真机手感校准"
- 禁止引入第 1 节表格里的任何已证伪路线
