---
name: legado-md3-design
description: |
  Legado with MD3（HapeLee/legado-with-MD3，开源「阅读 3.0」的 Material Design 3 重构版）设计系统蒸馏：当需要给老牌 View 项目渐进迁移 Compose/MD3、做多引擎（Material / Miuix / Mochi / COUI / Oxygen）可切换主题、MD3 动态取色，或设计阅读类 App 的排版样式系统（字号/行距/段距/边距/日夜墨三套配色全部可配置）时使用。包含真实源码提取的设计令牌（14 种主题模式、12 套内置手写 ColorScheme、MaterialKolor 9 种 PaletteStyle、字阶映射、玻璃/模糊参数、阅读页 Config 全部默认值与可调范围）、五引擎主题架构与渐进迁移做法、向其他 Android/Flutter 项目映射的套用指南。只做设计规范，不含书源/功能内容。数值均来自源码逐项核对；未取到的明确标注缺失、绝不推算。
metadata:
  source.repo: HapeLee/legado-with-MD3
  source.upstream: gedoor/legado
  source.license: GPL-3.0
  distilled: 2026-12-10
---

# Legado with MD3 设计系统 — 设计规范

## 概述

这个分支的设计系统有三条主线，套用时按需取用：

1. **多引擎主题架构**：同一份 `ColorScheme` + 同一份设置，喂给 5 套可切换的 Compose 渲染引擎（Material / Miuix / Mochi / Coui / Oxygen）。引擎只换组件长相，不换配色语义——这是它在老 View 项目里渐进迁移 Compose 的核心手法（见实现要点）。
2. **三路配色来源**：系统动态取色（Dynamic）、12 套全量手写的内置 ColorScheme 预设、用户种子色经 MaterialKolor 生成（Custom），外加一个全透明模式（Transparent）给背景图玩法让路。
3. **阅读页样式系统**：独立于 App 主题的一套排版配置（`ReadBookConfig.Config`），字号/字重/字距/行距/段距/缩进/边距/日夜墨三套颜色全部数据化，一份配置 = 一个可导入导出的 JSON 预设。

依赖版本（源码实测）：Kotlin 2.4.21、AGP 9.5.3、Compose BOM 2026.09.00、material3 1.5.0-beta01、MaterialKolor 6.0.0、Haze 2.0.1、Miuix 0.9.5-rc05（vendored 源码）、Mochi 0.4.0-legado fork、COUI 0.1.0-legado fork、Kyant backdrop 2.0.1 / capsule 2.1.3、Navigation3 + NavigationEvent 1.2.0。全表见 [references/tokens.md](references/tokens.md) §9。

## 设计令牌速览

完整令牌表在 [references/tokens.md](references/tokens.md)，这里是必须先知道的核心数。

### 主题模式与配色

- **主题模式共 14 种**（存档值 "0"–"13"，默认 "0" Dynamic）：Dynamic、GR、Lemon、WH、Elink、Sora、August、Carlotta、Koharu、Yuuka、Phoebe、Mujika、Custom、Transparent。
- **Dynamic**：API 31+ 用系统 `dynamicLight/DarkColorScheme`，以下回落 GR 预设。
- **12 套内置预设**是每套浅/深各约 49 个角色全量手写的 ColorScheme（不是种子生成的）。关键色速览：GR 浅 primary #4C662B / 背景 #F9FAEF；Sora 浅 primary #3B608F / 背景 #F8F9FF、深 primary #A5C9FE / 背景 #111318；Elink 纯黑白（浅 #000 on #FFF、深反转）；Transparent 背景 α=0。12 套关键色表 + Sora 全表见 tokens.md §2。
- **Custom 生成管线**：种子色（日/夜分开存）→ MaterialKolor `dynamicColorScheme`，PaletteStyle 9 种（默认 tonalSpot）、ColorSpec 两代（SPEC_2021 默认；设置 material3Expressive 时 SPEC_2025）、对比度走 MaterialKolor `Contrast` 枚举（默认 Default）。
- **AMOLED 纯黑变换**：深色+纯黑开关时 surface/background 压成 #000000，surfaceContainerLow #0A0A0A、surfaceContainer #121212。
- **封面取色**：书籍封面经 MaterialKolor 的 QuantizerCelebi 量化 + Score 选出 1 个种子色，详情页可跟随封面配色。

### 字阶

字阶不是 M3 原生的，而是 **Miuix TextStyles 映射进 M3 Typography**：display/headline = 32 / 24 / 20 sp，title = 18 / 16 / 14(Bold) sp，body = 17 / 16 / 12 sp，label = 14 / 13 / 11 sp。行高借 M3 各角色的行高比（em）套回 Miuix 字号；每个角色另有字重 Medium 的 `*Emphasized` 变体。全局字体缩放 = 设置值 ÷10（合法 0.8–1.6），靠覆盖 LocalDensity 生效。映射全表见 tokens.md §4。

### 形状

基础卡片圆角默认 **16 dp**（用户可覆盖）、卡片边框默认 1 dp。项目没有集中的 M3 Shapes 阶梯（未取到），圆角主要由各引擎自带体系与设置项决定。

### 玻璃 / 模糊

- 全局默认：模糊总开关关、顶栏模糊半径 **24 dp** / 染色 α **73%**、底栏 **8 dp / 40%**、底栏折射半径 24 dp（`ThemeSettings`）。
- Material 引擎走 Haze：默认半径 24 dp，ultraThin 染色按亮度分档（浅色面 ≈ α 0.35、深色面 ≈ α 0.55，以默认 73% 代入），渐进模糊竖向 1→0 渐变。
- Miuix 引擎走 miuix-blur 的渐进纹理模糊（Top 曲线 2.2），顶栏背景随滚动在 48 dp 内淡出；胶囊玻璃 blur 12 dp + lens 8 dp + 自写 RuntimeShader 折射。
- Kyant backdrop 顶栏玻璃：vibrancy + blur 12 dp + lens 24 dp，容器 surface α 0.5，按压/拖拽有 tanh 阻尼的弹性形变。
- 门槛：所有玻璃依赖 RuntimeShader，需 API 33+；COUI 引擎需 API 34+。全表见 tokens.md §6。

### 阅读页样式（核心默认值）

正文字号 **20 sp**、字重 500、字距 0.1、行距 12、段距 2、段首缩进 2 个全角空格、正文边距 左右 16 / 上下 6；标题字号为相对正文偏移 +4；日间 背景 #EEEEEE / 文字 #3E3D3B / 强调 #834E00，夜间 #000000 / #ADADAD / #FE4D55，墨水屏 #FFFFFF / #000000。内置 6 份预设（微信读书 + 预设 1–5）。默认值与可调范围全表见 tokens.md §7。

## 实现要点

### 渐进迁移：一个入口、五引擎、老页面不动

- 全 App 只有一个主题入口 `AppTheme(configuration)`：先解析出唯一的 `ColorScheme` 与 `LegadoThemeMode`（含 seedColor、paletteStyle、composeEngine 等），再按引擎分发到不同 Wrapper（MiuixThemeWrapper / MaterialThemeWrapper / Mochi / Coui / Oxygen 的 Provide*Theme）。**配色只算一份**，引擎切换不重算颜色，迁移期新老页面共用同一套语义色。
- 老 View 页面继续走上游 legado 的 `lib/theme` 体系（ThemeStore + 一批 Theme* 前缀的自定义 View + themeConfig.json 四色主题），Compose 页面走新体系，两套靠同一批设置项（主色等）对齐，而不是强行合并——这是大型老项目迁移时最省事的切法：新页面先行，老页面原地不动，逐页替换。
- 两个防重组细节值得抄：① 主题模式先把 System 归一化成明确的深/浅再放进 `staticCompositionLocalOf`，避免「跟随系统」与「深色」在系统深色下产生不相等对象触发全树重组；② 内容用 `movableContentOf` 抱住，切主题不丢状态。
- 电纸书模式是一个横切开关：开启后全局禁掉 Ripple/Indication（NoIndication + LocalRippleConfiguration = null），并切到 Elink 配色与独立的翻页动画编号。

### 动态取色：三路合流

- Dynamic 路：直接用框架的 dynamicColorScheme，低版本回落内置预设（不要自己造轮子补低版本取色）。
- Custom 路：MaterialKolor 生成；日/夜种子分开存是关键——夜间直接用日间种子生成深色方案往往过艳，分开存让用户能给夜间选一个压暗的种子。
- 同一个 paletteStyle 字符串同时映射到 MaterialKolor 与 Miuix 两套枚举（`ThemeResolver` 里两张 map 并排），保证换引擎不换风格；SPEC_2025 只对 tonalSpot/neutral/vibrant/expressive 开放，其余风格强制 SPEC_2021，避免两引擎行为分叉。
- 深度个性化（6 色直填）是给高级用户的逃生口：primary/secondary/background/双文字色/labelContainer 直填后走另一条 `generateColorScheme(UserColorPalette)`，未填字段回落 MD3 基线色（#6750A4 等）。

### 阅读页样式系统：配置即数据

- 排版参数全部收进一个 `Config` 数据类并序列化为 `readConfig.json`（数组，一份预设一条），导入/导出/分享都是搬 JSON；内置预设钉死在列表头部 5 份（不可删、不可拖），用户预设排在其后。
- 三套环境变体（日/夜/EInk）是同一参数的三份值（bgStr / bgStrNight / bgStrEInk …），切换环境 = 换一份取值，不做颜色反算——阅读场景下「设计师给定的夜色」比「算法反转的日色」可靠。
- 行距/段距在 UI 滑杆上是整数档位（0–20），显示时换算成倍率（行距 (v−10)/10、段距 v/10），存档存整数：滑杆无浮点漂移，老版本存档也能无损读。
- 标题字号双模式：相对模式存「相对正文的偏移」（默认 +4），绝对模式存 sp 值，并有 null 表示旧存档自动识别的兼容逻辑——排版类 App 做存档兼容的标准姿势。
- 阅读菜单的材质参数（圆角 0–32、模糊半径 0–32、折射 0–48、边框 0–4）全部在读取时 `coerceIn` 钳制，导入别人的配置也不会把 UI 撑坏。

### 动效与手势

- 导航用 Navigation3 1.2.0 + NavigationEvent 1.2.0，预测性返回走官方 navigationevent-compose（代码注释特别提到要保住 1.2 系列里「已分离输入的预测式返回崩溃修复」，别随手降版）。
- 共享元素只做书籍封面一处，但键做了命名空间规范：`cover:shelf:<source>:<bookUrl>` 与 `cover:detail:<bookUrl>`（可再加 `:request:<id>`），杜绝跨层级锚点污染——共享元素出问题多半是键冲突，这套命名法可以直接借。
- 玻璃的交互形变（Kyant 路径）：按压进度驱动等比放大（4dp/高），拖拽偏移先过 tanh 阻尼再平移，并按拖拽方向分解到 X/Y 做各向异性缩放，松手即弹回——液态玻璃的「果冻感」主要来自这一段 layerBlock，而不是模糊本身。

## 套用指南

**映射到其他 Android（Compose）项目**
1. 先抄架构再抄数值：单入口 AppTheme → 一份 ColorScheme → 多 Wrapper 分发；老页面多、想换设计语言时，这套比「全量换 Compose」现实得多。
2. 配色三路（系统动态 / 手写预设 / 种子生成）至少留两路：手写预设保证品牌一致性，种子生成给用户个性化；日/夜种子分开存。
3. 字阶若用第三方组件库（如 Miuix），照 §4 的做法做一张「组件库字阶 → M3 角色」映射表，并借 M3 行高比补齐行高，别让两套字阶在同一屏打架。
4. 阅读/长文本类页面直接借 §7 的 Config 结构：参数整数化存档、三套环境值、预设钉死头部、导入钳制。

**映射到 Flutter 项目**
1. ColorScheme 的约 49 个角色与 Flutter `ColorScheme` 角色基本一一对应，§2 的预设表可整表搬运（Sora 全表可作起点）；种子生成对应 `ColorScheme.fromSeed`，但其算法与 MaterialKolor 的 SPEC_2025 有差异，生成结果不会逐色一致，品牌色请用手写预设锁定。
2. 字体缩放对应 `MediaQuery.textScaler` 的自定义覆盖；阅读页参数（字号/行距/段距/缩进/三套配色）与平台无关，可直接按 §7 建一个配置模型 + JSON 预设。
3. 玻璃效果 Flutter 侧用 `BackdropFilter(ImageFilter.blur)` + 染色层复刻 §6 的半径/α 值；折射（lens）与 RuntimeShader 胶囊折射没有现成对应，降级为纯模糊即可，观感损失主要在边缘高光。

## 来源与许可

- 来源仓库：HapeLee/legado-with-MD3（上游 gedoor/legado），两者均为 **GPL-3.0**。本 skill 只蒸馏设计令牌数值与架构做法（事实性数据与思想不受版权保护），**套用数值 ≠ 复制代码**：把本文的色值、参数、结构用到自己的项目里没有许可问题；但若直接复制其 Kotlin 源码进闭源/其他许可的项目，产物会被 GPL-3.0 传染，需要自行评估。
- 数值核对日期 2026-12-10（main 分支）；未取到项：集中的 M3 Shapes 阶梯（项目内不存在）、正文字号滑杆的 UI 范围、其余 11 套预设的完整角色表（只取了关键色，需要时回源码 `ui/theme/colorScheme/` 取）。
