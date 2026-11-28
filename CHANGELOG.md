# Changelog

All notable changes to **openEggle** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
