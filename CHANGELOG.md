# Changelog

All notable changes to **openEggle** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.3] - 2026-12-01

<!-- lang:zh -->
### 导航切换零抖动与同帧流畅过渡
- **消除切页垂直抖动与泛白闪烁**：切换侧栏视图时不再出现主画布跳动或短暂泛白，页面内容保持稳定贴合。
- **侧栏原地微缩淡入与同帧同步**：侧栏选中态改为原生原地微缩淡入高亮，与顶栏、主画布同帧联动，告别切换时的视觉错拍。
- **异步计数防串读与检查器平滑折收**：快速连续切换分类或合集时不再出现条目计数串读，文件夹检查器展开与收起过程更为顺滑。

### 顶部工具栏零横跳与 Satin 动效精修
- **标题与搜索框固定锚点**：锁定顶栏标题区与搜索框水平基准位，任意视图间切换时搜索框保持零横向位移，标题与条目计数支持原地平滑过渡。
- **右侧双槽纯淡入淡出与空间治理顶栏统一**：将右侧上下文操作与常驻工具解耦为独立槽位，仅以纯淡入淡出柔和切换，同时将空间治理视图纳入统一的顶栏视觉规范。
- **品类筛选液态连续滑块**：顶部品类筛选栏接入 Satin 液态连续滑块，选中项切换连贯跟手。
<!-- /lang:zh -->

<!-- lang:en -->
### Jitter-Free Navigation & Synchronized View Transitions
- **Zero Canvas Bounce & White-Flash Elimination**: Switching views from the sidebar no longer causes vertical canvas jumps or brief white flashes, keeping every transition grounded and steady.
- **In-Place Sidebar Fade Highlight & Same-Frame Sync**: Sidebar selection now uses a subtle in-place scale-and-fade highlight synchronized on the same frame as the toolbar and main canvas, removing visual lag between panes.
- **Race-Free Async Counts & Smooth Inspector Collapse**: Rapidly switching categories or folders no longer mixes up item counts from previous views, and the folder inspector now collapses smoothly.

### Stable Toolbar Anchors & Satin Motion Polish
- **Locked Title & Search Anchors**: Anchored the toolbar title slot and search box so the search bar never shifts horizontally across views, while view titles and counts transition smoothly in place.
- **Pure-Fade Right Action Slots & Unified Governance Toolbar**: Separated contextual actions from persistent tools into dedicated pure-fade slots and unified the storage governance view under the same toolbar layout.
- **Liquid Continuous Category Filter Slider**: Upgraded the category filter bar with a Satin liquid continuous sliding indicator for fluid selection tracking.
<!-- /lang:en -->

## [0.3.2] - 2026-12-01

<!-- lang:zh -->
### 原生高刷滚动与触控板手感升级
- **60Hz / 120Hz ProMotion 自适应帧率驱动**：接入系统原生显示刷新帧钟，交互与滚动期间自动匹配屏幕最高刷新率（支持 120Hz ProMotion 与外接显示器跨屏即时切换），画面静止 250ms 后自动回落省电。
- **macOS 触控板全相位跟手过冲与临界阻尼回弹**：完整承接触控板按压、惯性滑行与中断接管相位，到达列表顶部或底部边界时呈现原生橡皮筋过冲与无振荡临界阻尼回弹；离散滚轮同步升级为基于真实帧间隔的平滑减速曲线。

### GPU 零开销渐隐与画廊渲染优化
- **纯 GPU 解析垂直边缘渐隐**：文本与卡片预览的边缘渐隐改由 Metal、Direct3D 11 与 OpenGL 着色器直接解析计算，消除滚动时每帧 CPU 遮罩光栅化与纹理上传开销，同时在浅色与深色主题下保持无白边过渡。
- **卡片裁剪修复与代码卡单块合并渲染**：移除静止卡片上导致离屏裁剪失效的过渡状态传染，并将代码卡片多行文本合并为单块渲染，显著减少长画廊滚动时的绘制批次。
- **VSync 原生合批刷新**：将异步图片解码与分页加载后的界面刷新接入系统下一帧垂直同步回调，告别固定周期定时器唤醒，画面帧节奏更稳、静态功耗更低。
<!-- /lang:zh -->

<!-- lang:en -->
### Native High-Refresh Scrolling & Trackpad Feel
- **60Hz / 120Hz ProMotion Adaptive Frame Pacing**: Driven by the native display refresh clock so scrolling and interactions automatically match the display's full refresh rate (including 120Hz ProMotion and seamless multi-monitor transitions), then step down to save power after 250ms of idle time.
- **Full-Phase macOS Trackpad Rubber-Banding & Critically Damped Bounce**: Tracks every touch, momentum, and finger-catch phase for native elastic overscroll at list edges with smooth, oscillation-free critically damped spring return; discrete scroll wheels now use frame-delta-based smooth deceleration.

### Zero-Overhead GPU Fade & Gallery Rendering Optimizations
- **Analytic GPU Vertical Edge Fade**: Moved text and card preview edge fading directly into Metal, Direct3D 11, and OpenGL shaders, eliminating per-frame CPU clip-mask rasterization and texture uploads during scrolling while keeping light and dark edges crisp.
- **Off-Screen Culling Fix & Single-Block Code Card Rendering**: Stopped idle card hover transitions from disabling off-screen culling across cards and merged code card syntax previews into a single text block to sharply reduce draw overhead on long galleries.
- **Native VSync Coalesced Repaints**: Switched post-decode and pagination repaints from fixed-interval timers to native next-frame VSync callbacks for steadier frame pacing and lower idle power draw.
<!-- /lang:en -->

## [0.3.1] - 2026-11-30

<!-- lang:zh -->
### 十万级素材库滚动与画廊架构重构
- **双向游标分页与有界页缓存**：面向十万级素材库重构列表加载链路，引入严格全序双向游标分页、有界驻留页缓存与流式紧凑几何元数据索引，大幅降低大库深滚与跳转时的内存占用和查询延迟。
- **不可变几何快照与 O(log N) 视口虚拟化**：瀑布流与列表改用不可变几何快照驱动，基于每列二分查找提取当前可见项，配合固定画廊总高占位与宽度变更顶部锚定，滚动定位与缩放重排更稳定。
- **不可变卡片视图模型与代码高亮缓存**：将卡片排版元数据、微缩表格及语法高亮结果预计算并缓存，结合零分配动效插值，显著降低高速滚动时的单帧重绘开销。
- **视口优先级解码队列与每帧合批刷新**：缩略图与文本片段按「当前可见 > 预读 > 屏外」优先级调度并受像素字节预算约束，异步完成通知按单帧合批触发，屏外加载不再引起多余重绘。

### 看图器与跨页多选可靠性加固
- **看图器全库连续翻页**：大图看图器改由当前查询下的完整有序图片索引驱动，支持跨越整个素材库连续翻页、首尾跳转与胶片条邻域按需加载，不再受局部加载窗口截断。
- **跨页多选与批量操作安全加固**：跨页全选、取消选择及批量导出、复制、删除统一基于冻结选区快照与数据库边界执行，避免页缓存淘汰造成批量漏项，并防止后台新增素材被误删或清空选择后误触发删除。
<!-- /lang:zh -->

<!-- lang:en -->
### 100k+ Library Scrolling & Gallery Architecture Overhaul
- **Bidirectional Cursor Pagination & Bounded Page Cache**: Reworked gallery data loading with strict total-order bidirectional cursor pagination, bounded LRU resident pages, and streaming compact geometry metadata to keep memory usage and deep-scroll latency low across 100k+ libraries.
- **Immutable Geometry Snapshots & O(log N) Viewport Virtualization**: Driven by immutable layout snapshots with per-column binary search for visible-item extraction, fixed total canvas height, and top-anchor preservation on resize for jitter-free scrolling and relayout.
- **Immutable Card View Models & Syntax Highlight Cache**: Precomputed card layout view models, compact table previews, and cached syntax highlighting alongside allocation-free motion interpolation to cut per-frame redraw overhead during fast scrolling.
- **Viewport-Prioritized Decode Queue & Per-Frame Coalesced Invalidation**: Scheduled thumbnail and text snippet decoding with visible-first priority under a pixel-byte budget, coalescing async completions once per frame with zero redundant repaints for off-screen work.

### Lightbox & Cross-Page Multi-Selection Hardening
- **Full-Library Continuous Lightbox Navigation**: Powered the lightbox with the complete ordered image index for the active query, enabling continuous stepping, Home/End jumps, and bounded filmstrip neighborhood loading across the entire library.
- **Cross-Page Multi-Selection & Batch Operation Safety**: Backed cross-page select-all, batch export, batch copy, and deletion with frozen selection snapshots and database boundaries so LRU page eviction never drops selected items and background inserts or empty selections can never be deleted by mistake.
<!-- /lang:en -->

## [0.3.0] - 2026-11-30

<!-- lang:zh -->
### 视觉精修与专业预览
- **全盘界面减法与一致性精修**：梳理主画廊、侧栏、属性检查器、空间治理与设置抽屉的排版密度和层级关系，清理多余装饰、重复文案与弱语义边框，窄窗口下顶栏面包屑可自动收缩以避免挤压操作区。
- **混合画廊与透明/长图展示优化**：优化图片、文档、代码与音视频混排时的卡片比例与留白，为带透明通道的图片补充细密棋盘格底衬，并改进超长图在画廊中的截断预览与比例呈现。
- **看图器体验升级**：大图看图器支持透明棋盘格底衬、1:1 原始像素切换与触控板双指平滑平移，底部缩略图胶片条在切换图片时自动居中定位当前项。
- **代码高亮缓存与视频快捷键**：为源码卡片及预览内置语法高亮结果缓存以降低滚动重绘开销；视频播放器补齐常用播放控制与复制快捷键。

### 万级资产性能与检索升级
- **万级资产毫秒级首屏加载**：重构大库列表查询与异步缩略图/文本片段加载路径，万级资产库冷启与切栏首屏响应缩至毫秒级，滚动过程流畅不卡顿。
- **FTS5 Trigram 全列无损搜索**：升级全文检索索引至 FTS5 Trigram，覆盖标题、正文、文件名、标签、来源路径与备注等全字段，中英文短词与任意子串均可稳定命中。

### 采集、导出与可靠性加固
- **多选批量复制与原子防覆盖导出**：支持多选资产一键批量复制，批量导出采用原子落盘与冲突自动顺延命名，避免并发导出互相覆盖已有文件。
- **JPEG EXIF 方向自动摆正**：导入、缩略图生成与轻图压缩统一识别并校正 JPEG EXIF 旋转标记，消除手机照片侧倒或倒置问题。
- **全局静默快采与防自回环**：改进全局快捷键后台静默快采剪贴板的响应与提示，引入 3 秒剪贴板自回环防护窗口，避免应用刚复制出的资产被重复入库。
- **并发安全与发行链路加固**：修复媒体位图缓存、标签队列与详情保存中的并发读写隐患；升级四平台发行流水线，引入两阶段产物暂存、构建产物隔离与严格验签门禁，确保发布资产干净无杂文件。
<!-- /lang:zh -->

<!-- lang:en -->
### Visual Polish & Pro Preview
- **UI Subtraction & Visual Consistency**: Refined layout density and visual hierarchy across the gallery, sidebar, inspector, storage governance, and settings drawer; removed redundant borders and visual noise, with adaptive breadcrumb contraction on narrow windows.
- **Mixed Gallery, Transparency & Long-Image Display**: Improved proportions for mixed image, document, code, and media cards; added subtle checkerboard backing for transparent images and cleaner cropping for tall screenshots.
- **Lightbox Upgrades**: Added transparency checkerboard backdrop, 1:1 native pixel zoom, two-finger trackpad panning, and auto-centering filmstrip thumbnails as you step through images.
- **Syntax Highlight Caching & Video Shortcuts**: Cached syntax-highlighted code tokens to keep scrolling crisp and added playback/copy keyboard shortcuts in the video previewer.

### Scale Performance & Search
- **Millisecond Initial Load for 10k+ Assets**: Reworked list loading and async thumbnail/snippet pipelines so libraries with tens of thousands of assets render initial frames in milliseconds without scroll hitching.
- **Lossless Full-Column FTS5 Trigram Search**: Upgraded search indexing to FTS5 trigram across titles, content, filenames, tags, source paths, and notes for reliable CJK and substring recall.

### Capture, Export & Reliability
- **Multi-Select Batch Copy & Atomic Non-Overwriting Export**: Added multi-selection batch copy and atomic batch export with collision-safe naming so concurrent exports never clobber existing files.
- **Automatic JPEG EXIF Orientation**: Normalized JPEG EXIF orientation during ingest, thumbnailing, and lightweight compression so portrait photos always appear upright.
- **Silent Global Quick Capture & 3-Second Loopback Guard**: Streamlined background clipboard capture with a 3-second self-loopback guard to prevent assets copied out of openEggle from being re-ingested.
- **Concurrency Safety & Release Pipeline Hardening**: Hardened bitmap caching, tag queues, and detail saves under concurrent access; upgraded the four-platform release pipeline with two-stage artifact staging, build-intermediate isolation, and strict signature verification.
<!-- /lang:en -->

## [0.2.1] - 2026-11-30

<!-- lang:zh -->
### 界面与工作台改进
- **双主题画廊与拟物文件夹工作台**：重塑浅色瓷白与深色丝绒石墨双主题画廊，统一全局单一颜色/边框 Token 并清理冗余灰底、厚边框与分隔线；新增拟物立体文件夹主空间、拖起即现拟物收纳坞与立体折角文件卡片，优化卡片右上角操作与状态徽标防重叠。
- **三栏属性检查器与全格式预览**：新增右侧属性检查器（含真实主色板提取与多选批量操作栏）、大库视口虚拟化、GeoJSON 矢量缩略图以及全格式源码应用内语法高亮预览。
- **系统托盘驻留优化**：关闭主窗口时按偏好隐藏 macOS Dock 与 Windows/Linux 任务栏图标、仅保留状态栏驻留，并为 Windows 补齐彩色托盘图标。

### 速取浮窗与核心交互修复
- **速取浮窗窗口生命周期重构**：将速取浮窗改为每代创建全新隐藏窗口并在 `OnReadyToShow` 回调后显示，关闭或取消时销毁旧窗以减少首帧白边、缩放残帧与旧状态残留；同步补强浅/深背景玻璃材质与文字对比度、冷态双按取消、失焦防重入守卫与查询代号防乱序覆写。
- **属性编辑、标签与核心交互修复**：右侧检查器改用每字段独立递增版本号裁决异步保存回执，防止退格恢复旧值或切换资产时被落后回执覆写；标签增删改走按资产有序串行队列，避免快速连删后已删标签复活；修复主列表切换筛选时过时刷新倒写选区、排序字段与方向持久化、音量取消静音误跳 50%、搜索框中文 IME 组合输入被快捷键打断，以及空间治理中已上锁资产被误计入可释放体积的问题。

### 全链路数据安全、可靠性与发行加固
- **数据安全门禁（D1–D4）与回收站一致性**：
  - 有损轻图压缩与外部文件清理引入持久化留存摘要 `stored_digests.json` 校验，并按授权目录与实时 SHA-256 重验后再安全移入系统废纸篓。
  - 永久删除、清空回收站与撤销入库引入跨进程文件锁、分批预写清理意图队列与开库自动续跑清理，单批次撤销按独立键隔离并同步驱逐缩略图、大图、片段缓存与速取状态；详情正文与元数据保存接入不可变版本文件与单事务 CAS 乐观锁原子更新。
  - 对象存储卸载改为写边界条件原子认领与失败回滚，单飞下载与透明缓存命中强制校验实体摘要并引入跨进程读租约；常驻本地回迁增加文件版本核验，防止下载旧版途中并发保存新版时旧字节覆盖新文件。
- **后台索引、目录防环与剪贴板隐私保护**：后台离线视觉索引改用可取消上下文与 `WaitGroup` 退出收敛（确保退出时先停索引再关库），满载溢出时按游标补扫并准确识别损坏图终态；多级文件夹移动改为单 SQL 递归防环校验；剪贴板采集在读取前执行两道敏感格式（如密码管理器机密标记）拦截。
- **在线更新与双仓发行链路加固**：修复更新检测将「已有正式发布但缺失当前平台更新清单（404）」误判为「已是最新」的问题，完善 SemVer 预发布数值比较（如 `rc.10 > rc.2`）并修复检查/安装防重入竞态；公开同步脚本改为基于冻结 Git 提交的显式逐路径白名单导出，发布脚本与工作流补齐版本一致性、防覆写已发布 Release、禁用公开工作流 Go 缓存与 `vcs.modified=false` 产物校验。
<!-- /lang:zh -->

<!-- lang:en -->
### UI & Workspace Updates
- **Dual-Theme Gallery & Skeuomorphic Folder Workbench**: Refined light and dark gallery surfaces with a single source of truth for surface/border tokens, removed redundant gray fills and dividers, introduced the unified folder workspace with a drag-to-reveal folder dock and folded-corner file cards, and fixed card action/badge overlaps.
- **Inspector Panel & Full-Format Preview**: Added the right-hand inspector with palette extraction and multi-selection batch actions, viewport virtualization for large libraries, offline GeoJSON vector thumbnails, and in-app syntax highlighting for source files.
- **Tray Residency Polish**: Hiding the main window to the system tray now hides macOS Dock and Windows/Linux taskbar entries accordingly, with a color tray icon on Windows.

### Quick Panel & Core Interaction Fixes
- **Per-Generation Quick Panel Lifecycle**: Recreated the Quick Panel as a fresh hidden window per open and revealed it on `OnReadyToShow`, destroying previous instances on hide/cancel to reduce white-frame flashes and stale frames; improved light/dark glass contrast, double-toggle cancellation, blur reentrancy guards, and query-sequence staleness filtering.
- **Inspector, Tags, Sorting & Governance Consistency**: Added per-field draft version acknowledgments in the inspector to prevent late save acks from overwriting newer edits; serialized per-asset tag mutations to stop deleted tags from reappearing; fixed stale list reloads overwriting active filters/selection, sort field & direction persistence, low-volume unmute jumps, IME composition shortcut conflicts, and locked assets being counted toward reclaimable space in Storage Governance.

### Data Safety, Reliability & Release Pipeline Hardening
- **Data Integrity (D1–D4) & Trash Cleanup**:
  - Persisted stored entity digests (`stored_digests.json`) for compressed-image retention verification and enforced root-scope + live SHA-256 re-verification before moving external duplicates to the OS Trash.
  - Added cross-process file locks and a write-ahead cleanup queue with batched Trash emptying and startup recovery, isolated per-batch ingest undo with full in-memory cache (`thumb`/`full`/`snippet`) and Quick Panel invalidation, and wired detail saving to immutable versioned files with single-transaction CAS optimistic locking.
  - Guarded cloud offload with SQL write-boundary claims and rollback, enforced digest verification and cross-process read leases on transparent object caches, and protected local pinning against concurrent content updates so older bytes never overwrite newer revisions.
- **Offline Indexer, Folder Cycle Guard & Clipboard Privacy**: Made the background vision indexer cancel cleanly and wait for exit before closing the library on quit, added bounded overflow cursor backfill and corrupt-image terminal handling, enforced single-SQL cycle detection on folder moves, and added two-stage sensitive clipboard format checks before reading payloads.
- **Updater & Release Pipeline Hardening**: Distinguished missing platform update manifests (404 on an existing release) from repositories with no published releases, fixed numeric SemVer prerelease comparison (`rc.10 > rc.2`), prevented concurrent update check/install reentrancy races, and hardened public sync and release workflows with explicit frozen-commit path whitelists, non-draft release overwrite guards, disabled public workflow Go caches, and `vcs.modified=false` verification.
<!-- /lang:en -->

## [0.2.0] - 2026-11-28

<!-- lang:zh -->
### 全新在线更新体验
- **侧栏右下角连贯微动效入口**：检测到新版本后，在侧栏底部「设置」右侧轻盈点亮极简更新图标；鼠标悬停平滑展开为圆润胶囊药丸，移开自然收拢，左侧布局零跳动。
- **国际化渲染 Markdown 更新弹窗**：点击更新入口弹出居中详情窗口，自动按系统语言精准解析并原生渲染对应语言的更新日志（告别原始 Markdown 符号与多语混排），支持**忽略此版本**、**稍后再说**与**立即更新**。
- **后台无感下载与矢量环形进度**：点击更新后弹窗内丝滑切换下载进度条，支持随时切入后台下载；侧栏右下角无缝变形为原生 GPU 矢量环形进度图标，悬停展开为带底部 2px 进度细线的实时胶囊按钮，签名校验就绪后平滑切为翡翠绿**重启更新**入口。

### 全品类资产管理与极速预览
- **全格式文件支持与莫兰迪圆角图标**：全面扩展至图片、视频、音频、PDF/Office 文档、文本与任意二进制文件，重塑全品类无缺角莫兰迪圆角徽章体系，视觉辨识度与统一感大幅提升。
- **智能代码高亮与 Markdown 双态预览**：内置零依赖 18 种编程语言自动识别与浅/深双主题语法高亮（涵盖画廊卡片、详情抽屉与全局速取浮窗）；Markdown 资源支持「渲染预览 / 原始内容」一键丝滑切换。
- **空间治理与系统目录冗余扫描**：新增重复副本、相似图片与外部目录冗余扫描治理中心，支持一键校验收纳并安全移入系统废纸篓，目录扫描配备从空态一镜到底切入的 60fps 放大镜巡检动画。

### AI 检索、存储治理与极简减法打磨
- **本地离线视觉索引与内置 MCP Server**：支持 100% 本机硬件加速 OCR 与视觉特征检索，内置标准本地 MCP Server 供 AI 助手安全检索资源；MCP 配置代码块支持悬停右上角浮现极简复制图标。
- **可选对象存储分层与智能轻图**：支持按需接入 S3 兼容对象存储实现冷热分层与透明复用，新增基于本机硬件加速的图片智能轻图压缩（保留原图无损可回溯）。
- **全局视觉减法与交互精修**：清扫全仓辅助图标冗余边框与默认灰圆底，精简设置页多余静态口号，为检查更新图标加入悬停预转、60fps 顺时针旋转与停稳弹性对勾反馈。
<!-- /lang:zh -->

<!-- lang:en -->
### Refined Auto-Update Experience
- **Fluid Sidebar Corner Update Pill**: Quietly reveals a minimalist update icon beside Settings when a new release arrives; smoothly expands into a rounded status pill on hover and collapses cleanly on leave with zero layout shift.
- **Localized Rendered Markdown Release Notes**: Opens a centered update dialog with native Markdown rendering automatically matched to your system language (no raw Markdown syntax or mixed languages), supporting **Skip This Version**, **Later**, and **Update Now**.
- **Background Downloads & Live Vector Progress Ring**: Transitions smoothly into an inline progress bar and supports hiding to the background at any time. The sidebar corner icon seamlessly morphs into a live GPU vector progress ring, expanding on hover into a real-time percentage capsule before turning emerald green for one-click **Restart & Update**.

### Universal Asset Library & Instant Preview
- **All-Format Asset Support & Morandi File Badges**: Expanded beyond images and text to video, audio, PDF/Office documents, and arbitrary files, paired with a unified rounded Morandi badge design across light and dark themes.
- **Zero-Dependency Syntax Highlighting & Dual Markdown Mode**: Automatic detection across 18 programming languages with dual-theme syntax highlighting in gallery cards, detail drawers, and the Quick Panel; Markdown assets switch effortlessly between rendered preview and raw source.
- **Storage Governance & Redundant Copy Scanner**: Detect exact duplicates, visually similar photos, and redundant files across local folders with one-click verified ingestion and safe Trash cleanup, featuring a continuous 60fps magnifier patrol animation.

### Offline AI Search, Storage Tiering & Minimalist Polish
- **100% Offline Vision Indexing & Built-in MCP Server**: Hardware-accelerated local OCR and visual search plus a local standard MCP Server for AI tools, complete with hover-reveal copy action on the MCP config snippet.
- **Optional S3 Cold/Hot Tiering & Smart Image Optimization**: Opt-in S3-compatible object storage sync alongside hardware-accelerated lightweight image optimization while preserving lossless originals.
- **Global Visual Subtraction & Micro-Motion Polish**: Removed border clutter from secondary icon buttons, streamlined Settings headers, and added hover pre-rotation, 60fps spin, and bouncy completion checkmark feedback for manual update checks.
<!-- /lang:en -->

## [0.1.0] - 2026-11-27

### Added
- **原生 GPU 零 CGO 架构**：基于 MyGo v0.10.0 与 Satin 设计系统构建，零 WebView、零 CGO，支持 macOS / Windows / Linux 极速冷启动。
- **极速粘贴与拖放入库**：支持截图、图片文件、纯文本、Markdown、代码与链接自动识别落盘，内置 SHA-256 精确去重与原子写入。
- **悬停极速复制**：鼠标移至任意图片或文字卡片（支持瀑布流、规整网格、紧凑列表）无需先点击选中，直接按 `Ctrl+C` / `⌘C` 即可复制到剪贴板；按 `Ctrl+Shift+C` / `⌘⇧C` 复制原图绝对路径。
- **多视图布局与 FLIP 动效**：支持瀑布流（`⌘1`）、规整网格（`⌘2`）、紧凑列表（`⌘3`）丝滑切换，侧栏高斯半透明毛玻璃与开合丝滑重排。
- **树形合集与全文检索**：支持无限级嵌套树形文件夹、拖拽/右键移动层级、防环校验、面包屑路径与 SQLite FTS5 全文检索。
- **沉浸看图器与详情抽屉**：支持双击缩放、拖拽平移、旋转还原、缩略图胶片条、Markdown 预览与标签编辑。
- **Satin 物理微动效体系**：全套原生抽屉滑入滑出、弹窗缩放/标题栏拖拽/防误关轻顶、分段控件与 Tabs 双沿液态拉伸、输入框聚焦光环生长与报错轻抖、底部液态 Toast 弹入退场。
- **系统状态栏常驻与全局快采**：支持关闭窗口常驻状态栏、`⌘⇧V` 全局后台快采剪贴板。
- **在线签名更新**：内置 Ed25519 签名验证与 bsdiff 增量在线更新，支持启动自动静默检查、实时下载进度与一键重启更新。
