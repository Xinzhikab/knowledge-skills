---
name: flclash-liquid-glass
description: |
  FlClash（chen08209/FlClash，Flutter 多平台 Clash 代理客户端）+ 其自研 UI 库 prism_ui（chen08209/prism_ui，FlClash 的 git 子模块）的设计系统蒸馏：当需要给 Flutter App 套用「iOS 27 式液态玻璃」（自定义 GLSL shader 做折射/斜面/色散/边缘高光，而非简单 BackdropFilter 模糊）、单种子色 HCT 生成整套配色（含 vivid/tinted/soft/monochrome 四种 ColorStyle 与纯黑模式）、iOS Dynamic Type 字阶、超椭圆（squircle）大圆角、悬浮玻璃导航 Dock（果冻弹簧 + 透镜选中态）、iOS 式开关（玻璃透镜 thumb）时使用。包含真实源码提取的设计令牌（默认种子色与 8 个 iOS 系统色预设、四种配色风格的生成规则、9 种液态玻璃预设的全部参数、字阶、圆角阶梯、表面层级、阴影、导航 Dock 与开关的全部关键尺寸与弹簧参数）。只做设计规范，不含代理/内核功能。数值均来自源码逐项核对；未取到的明确标注缺失、绝不推算。
metadata:
  source.repo: chen08209/FlClash + chen08209/prism_ui（子模块）
  source.license: GPL-3.0
  distilled: 2026-12-14
---

# FlClash / prism_ui 液态玻璃 — 设计规范

## 概述

FlClash 的 UI 不用 Flutter Material 组件，而是整套跑在自研库 **prism_ui**（pubspec 自述："A distinctive iOS-style UI library for Flutter, with liquid glass, fluid motion and rich color themes built from a single color"，版本 0.1.3）上。FlClash 主仓库只提供种子色、设置项与业务页面，设计系统本体（配色生成、玻璃、字阶、形状、动效、组件）全在 prism_ui。设计语言可以拆成三层：

1. **配色层**：一个种子色 → 内置 HCT（Material Color Utilities 的 Dart 移植，在 prism_ui `lib/hct/`）生成完整 ColorScheme，角色名与 M3 一致但数值被改过（中性色色度压到极低、暗色卡片 tone 固定、primary 在 vivid/tinted 下尽量保留种子原色）。四种 `ColorStyle`：vivid（默认）/ tinted / soft / monochrome。另有纯黑（pureBlack）变换与暗色 elevated 方案（sheet 抬升一档表面）。
2. **玻璃层**：液态玻璃是**自定义 fragment shader**（`shaders/liquid_glass.frag`，591 行 GLSL）+ 背景捕获（backdrop capture）管线，不是 BackdropFilter。shader 做斜面折射（bevel/refraction）、边缘高光（rim）、色散（dispersion，RGB 通道沿边缘分离）、双层模糊（blur + haze）、按背景明暗自适应增厚 tint（contrast）。三档开关：关 / standard / ultra，standard 降级为「无色散 + haze 并入单一模糊」。
3. **表现层**：iOS 27 式界面——Dynamic Type 字阶、超椭圆大圆角（RoundedSuperellipseBorder 全局默认形状）、悬浮胶囊导航 Dock（选中态是会折射的玻璃透镜、拖动带果冻形变）、iOS 式开关（按住 thumb 变玻璃透镜）、分组列表大圆角 26。

许可证 GPL-3.0（两仓库一致）。数值核对于 2026-12-14：FlClash main `3a20990`（版本 0.9.5），prism_ui 子模块锁定提交 `cae9a43`。

## 设计令牌速览

完整令牌表在 [references/tokens.md](references/tokens.md)，这里是必须先知道的核心数。

### 颜色体系

- **默认种子色**：`#007AFF`（iOS 系统蓝，`defaultPrimaryColor`；注释明说取「iOS 27 系统色但用旧版更深的蓝」）。
- **种子预设共 8 个**（按 macOS 强调色顺序）：蓝 `#007AFF`、紫 `#CB30E0`、粉 `#FF2D55`、红 `#FF383C`、橙 `#FF8D28`、黄 `#FFCC00`、绿 `#34C759`、灰 `#8E8E93`；外加自定义取色与「跟随系统」（primaryColor = null 时用系统动态种子：Android 壁纸色 / 桌面强调色，经自研 dynamic_color 插件取，取不到回落 `#007AFF`）。
- **四种 ColorStyle**（设置默认 **vivid**）：vivid 与 tinted 走 HCT Content 变体、soft 走 TonalSpot、monochrome 走 Monochrome。区别在中性色与 primary 处理：
  - **vivid**：primary 尽量 = 种子原色（tone 钳制在 35–60，暗色先 +3 再钳制 50–75）；中性表面色度压到 3.0（浅色 surface/bright 更低，1.5，近乎纸白）。
  - **tinted**：同 vivid，但中性色带种子色相，色度 = min(种子色度/6, 10)。
  - **soft**：标准 TonalSpot，primary 由算法生成不保留原色。
  - **monochrome**：全灰阶。
- **关键生成参数**：primaryContainer 色度上限 48（tone 浅 90 / 深 30）；暗色 onSurface tone 97（比 M3 更亮）；暗色表面 tone 固定三档——卡片 surfaceContainer 15、block surfaceContainerHigh 21、inset surfaceContainerHighest 27；outlineVariant 色度压到 4。状态色：success 种子 `#4CAF50`、warning `#FF9800`，容器色度上限 16。破坏性操作色 = iOS systemRed（浅 `#FF383C` / 深 `#FF4245`）；弹窗 scrim α 浅 0.2 / 深 0.48。
- **纯黑模式**：surface/surfaceDim/lowest 全黑，其余容器档按 surface 的 tone 差整体下移（保持层级差，不是全压黑）。
- **表面层级**（`SurfaceLevel` 四档 page/card/block/inset）：浅色 page=surfaceContainer、card=surfaceBright、block=surfaceContainer、inset=surfaceContainerHighest；深色 page=surface、card=surfaceContainer、block=surfaceContainerHigh、inset=surfaceContainerHighest。暗色 sheet 用 elevated 方案（整体抬一档）。
- **延迟色**（代理节点）：<0ms error、<600ms success、≥600ms warning。

### 液态玻璃（签名）

`LiquidGlassStyle` 共 18 个参数，9 种预设。默认参数：blur 2.5、refraction 60、bevel 20、saturation 1.5、brightness 1、rim 0.6、rimWidth 1.3（长度单位 dp，shader 对小窗格自动等比缩小 bevel/refraction）。最常用的三档：

| 预设 | 用途 | tint | blur / haze | saturation | rim |
|---|---|---|---|---|---|
| regular 浅 | 顶栏按钮等常规玻璃 | `#FDFDFD` α0.54 | 2.5 / — | 2.08 | 0.28 |
| regular 深 | 同上暗色 | 卡片色 tone+7，α0.62 | 2.5 / — | 2.84 | 0.28 |
| pill 浅 | 导航 Dock 胶囊 | `#F4F4F4` α0.58 | 0 / haze 0.72 @15.6 | 2.1 | 0.35（hairline） |
| pill 深 | 同上暗色 | 卡片色 tone+7，α0.48 | 0 / haze 0.72 @15.6 | 1.925 | 0.35 |
| menu 浅/深 | 菜单、弹窗卡片（更厚） | α0.55 / α0.63 | 12 / — | 2.0 / 1.75 | 0（另走 LiquidGlassRim） |

其余预设：banner（通知横幅）、editMenu（更清透）、alert（= menu + blur 16）、tinted（彩色玻璃，tint α0.82、saturation 1.2）、lens / lensContent（选中透镜，tint 透明、refraction −4.3 / +14、色散 6.5 / 3.6）。全部参数表见 tokens.md §2。

要点：**饱和度普遍 ~2**（远高于 BiliPai 的 1.5），玻璃靠高饱和 + 折射出「液态」感，模糊反而克制（pill 档 blur=0，只靠 haze 双层模糊）；contrast ±0.4 让 tint 随背景明暗自动增厚保可读性；边缘有 0.67dp 发丝线（hairline）与 rim 高光。玻璃默认**关**（`LiquidGlassMode.none`），用户在主题设置里开 standard/ultra；只作用于导航 Dock 与顶栏按钮等 chrome 层，内容卡片是实色。

### 字阶

iOS Dynamic Type 默认档（1pt = 1dp），加自创 display（仪表盘大数字）与 pageTitle（顶栏标题）两档。字重：常规 w400、强调 w600，display/largeTitle/title1/title2 强调 w700，headline 常态即 w600。字距全 0。字体默认跟随系统（可换系统字体族），等宽场景用内置 JetBrains Mono，emoji 用内置 Twemoji。文字缩放范围 0.8–1.4。

| 角色 | 字号/行高 | 角色 | 字号/行高 |
|---|---|---|---|
| display | 40/44 | headline / body | 17/22 |
| largeTitle | 34/41 | callout | 16/21 |
| title1 | 28/34 | subheadline | 15/20 |
| pageTitle | 24/30 | footnote | 13/18 |
| title2 | 22/28 | caption1 | 12/16 |
| title3 | 20/25 | caption2 | 11/13 |

### 形状（超椭圆大圆角）

全局形状是 `RoundedSuperellipseBorder`（squircle 连续曲率），不是普通圆角。圆角阶梯 `AppCorner`：xs 4 / sm 8 / md 16 / lg 20 / xl 24 / xxl 28；分组列表区块 **26**（iOS 27 inset grouped list）、alert **34**、full 1000（胶囊）。仪表盘卡片更大：桌面 32 / 移动 34，卡内 block 20（移动 22）。输入框圆角 md 16。

### 间距与尺寸

- **导航 Dock**：高 62、内边距 4、距屏边 21、图标 28、标签 10/12、单项最大宽 86 / 最小格 54；阴影双层（α0.08 blur24 y8 + α0.04 blur3 y1，深色强度 ×3）。
- **开关**：轨道 52×32（M3 尺寸）、thumb 24（按住拉伸到 34×22、玻璃透镜态 40）、切换 300ms。
- **仪表盘卡片**：内边距标准 横22/纵20、紧凑 20/16、移动 20/18；阴影 e1/e2 两档三层 CSS 式阴影（数值见 tokens.md §6）。
- 菜单/弹窗阴影：单层 α0.118（深色 ×1.5）blur 29、y 8。

### 动效

弹簧驱动为主（`SpringDescription`），不用固定曲线：Dock 按压 stiffness 311 / dampingRatio 0.593、跟随 1024 / 0.9、果冻形变 100 / 0.4、落定 500ms bounce 0.32、行进 400ms bounce 0.15；玻璃辉光入 120ms / 出 360ms；页面转场 300ms；Tab 淡入淡出 220ms easeInOut；主题切换整套配色交叉淡化。玻璃出现是「弯折成形」而非淡入（`scale(t)` 同步缩放 refraction/saturation/rim）。

## 与 BiliPai 液态玻璃的区别

BiliPai 是 Compose + Miuix Backdrop（模糊+tint+饱和的材质模拟，balanced 档 blur 4dp / tint α0.40 / saturation 1.5 / refraction 24dp），FlClash/prism_ui 是 Flutter 自定义 GLSL shader（真斜面折射 + 色散 + 边缘高光 + 背景自适应 tint，pill 档 blur 0 / haze 15.6 / saturation ~2.1）——前者是「毛玻璃」，后者是「透镜玻璃」，且 prism_ui 玻璃只上 chrome 层、默认关闭。

## 套用指南

- **Flutter 项目**：prism_ui 是独立 pub 包（git 依赖即可），直接用 `PrismApp` + `LiquidGlassScope` + `NavigationDock`；种子色给一个 iOS 系统色、ColorStyle 选 vivid 即得 FlClash 观感。注意 GPL-3.0。
- **复刻参数**：玻璃三要素顺序——先 tint α 与饱和度 ~2，再折射/bevel，最后 rim/hairline；只做 BackdropFilter 时用 pill 档数值（blur≈16、tint α0.55、saturation 2.1）最接近。
- **配色**：中性色色度压到 ≤3 是「干净」感的来源；暗色卡片 tone 15/21/27 三档固定值可直接抄。
- **形状**：Flutter 用 `RoundedSuperellipseBorder`，Compose 用 squircle 形状（smoothness ~60%）对齐；圆角数值按 AppCorner 阶梯，卡片 26–34。

## 未取得

- prism_ui `.agents/` 设计文档（surfaces.md、architecture.md，源码注释多处引用）不在公开仓库内，设计决策原文未取得。
- 玻璃 shader 内部光学模型细节（斜面剖面函数、辉光分布）只提取了常量与 uniform 语义，未逐行蒸馏 591 行 GLSL。
- 流量图表：仪表盘 traffic 组件的曲线绘制参数未逐项提取（只有 series2 = primary α0.45 与卡片色混合、采样长度 30 两项）。
- 桌面端侧边栏模糊（sidebarBlur，窗口级 vibrancy）为原生实现，参数未取得。

## 构件实战踩坑（服务器状态构件，2026-12-13~14）

用本设计做 WebView 构件时用户实际碰到的问题，共 12 个。以后用本 skill 做带后台刷新的构件，先对照这张表自检，不要等用户报。

| # | 问题 | 状态 |
|---|---|---|
| 1 | 顶部胶囊和刷新按钮被 App 头部挡住、顶部大片空白 | 已交付修复 |
| 2 | 「系统」行文字被截断 | 已交付修复 |
| 3 | 点刷新没用——后台取数被去重、复用了旧任务，数据时间不变 | 已交付修复 |
| 4 | 网络速率一长串小数、没单位 | 已交付修复 |
| 5 | 改版后概览三格百分比/可用容量截断 | 已交付修复，待真机确认 |
| 6 | 云服务器卡探测 80 端口显示未连通（该端口无服务） | 已改探 443 |
| 7 | VPS 流量额度卡显示旧数据不更新 | 外部拉取偶发超时，点「探测」重试 |
| 8 | 莫名白屏刷新——后台刷新失败一次，整页被换成空白错误页 | 修了三轮，用户报过「还是会白屏」 |
| 9 | 刷新时弹提示行/横幅；用户要静默刷新、只更新数字 | 已按静默改，待验收 |
| 10 | 莫名拉回最上面 | v18 已交付修复，待复测 |
| 11 | 内网穿透服务控制做成了新页面；用户要 Docker 页点开容器里控制 | v20 已改对 |
| 12 | 正常滑动突然跳一大截 | v21 修错方向、用户复测仍跳；v22 按真因修复已交付，待真机确认。详见 references/记错本.md |

### 根因与规矩

- 8、9、10、12 是同一条线：**后台刷新跟用户手里的页面抢控制权**。逐个堵症状会反复翻车，必须按根因设计刷新机制。
- 静默刷新规矩：先显示已有数据，后台拉新数据**原地更新数字**；不白屏、不闪屏、不弹提示行/横幅；刷新失败安静保留旧数据。
- 滑动中数据更新不得改变滚动位置和可见内容位置；不重建整个列表 DOM，如必须重建，保持各区块高度稳定并恢复 scrollTop 且不产生跳动。排查点：卡片高度突变、内容重排、滚动锚定（overflow-anchor）与 WebView 的相互作用、图表/图片异步加载撑高、列表排序或数量变化。
- 切页后不要留延迟滚顶定时器；WebView 重载要恢复滚动位置；按钮点击后自动失焦，避免焦点滚动。
- 手动刷新必须真正重新取数，不能被任务去重吞掉；刷新后数据时间要变，失败要能看出原因（但不白屏）。
- 顶部 chrome 要给 App 头部留安全区，不能被挡；长文本换行不截断；三格指标（百分比+可用容量）在真机宽度下完整显示。
- 数字格式化：速率带单位、小数位克制；探测类状态先确认探测的端口/协议真的有服务在听。
- 新功能放进已有的详情层级（如点开容器），不要擅自新开页面；结构改动先问用户。
- 「已交付修复」不等于用户验收；真机行为（滑动、白屏）只能由用户真机确认，报告时分清已验证与待验收。

