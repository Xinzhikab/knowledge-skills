# Legado with MD3 完整令牌表

> 全部数值逐项核自 HapeLee/legado-with-MD3 源码（2026-12-10，main 分支）。括号内为出处文件。
> 标注「未取到」的项在本次抽查范围内没有找到源码定义，不推算、不编造。

## 1. 主题模式 AppThemeMode（14 种，存档值 "0"–"13"）

出处：`ui/theme/AppThemeMode.kt`、`ui/theme/ThemeResolver.kt`、`ui/theme/ThemeEngine.kt`。

| 存档值 | 模式 | 说明 |
|---|---|---|
| "0" | Dynamic（默认） | 系统动态取色：API 31+ 用 `dynamicLight/DarkColorScheme`，以下回落 GR |
| "1" | GR | 内置预设配色（全量手写 ColorScheme） |
| "2" | Lemon | 同上 |
| "3" | WH | 同上；Transparent 被强制不透明时也回落到它 |
| "4" | Elink | 墨水屏预设；同时是电纸书主题判定值（`appTheme == "4"`） |
| "5" | Sora | 内置预设 |
| "6" | August | 内置预设 |
| "7" | Carlotta | 内置预设 |
| "8" | Koharu | 内置预设 |
| "9" | Yuuka | 内置预设 |
| "10" | Phoebe | 内置预设 |
| "11" | Mujika | 内置预设 |
| "12" | Custom | 用户种子色 → MaterialKolor 生成（见 §3） |
| "13" | Transparent | surface/background/容器全透明（见 §2 注） |

## 2. 内置预设配色关键色（12 套，每套浅/深各一份完整 ColorScheme）

出处：`ui/theme/colorScheme/*ColorScheme.kt`。下表只列 primary / background 两项，其余约 47 个角色逐套手写；Sora 全表见 §2.1，其余套的全表未逐项抄录（**未取到**，需要时回源码取）。

| 预设 | 浅 primary | 浅 background | 深 primary | 深 background |
|---|---|---|---|---|
| GR | #4C662B | #F9FAEF | #B1D18A | #12140E |
| Lemon | #6D5E0F | #FFF9EE | #DBC66E | #15130B |
| WH | #5C5C5C | #FAFAFA | #C7C6C6 | #141313 |
| Elink | #000000 | #FFFFFF | #FFFFFF | #000000 |
| Sora | #3B608F | #F8F9FF | #A5C9FE | #111318 |
| August | #8F4C37 | #FFF8F6 | #FFB59F | #1A110F |
| Carlotta | #8B4A62 | #FFF8F8 | #FFB0CA | #191114 |
| Koharu | #8F4A4D | #FFF8F7 | #FFB3B4 | #1A1111 |
| Yuuka | #565992 | #FBF8FF | #BFC2FF | #131318 |
| Phoebe | #6B5E10 | #FFF9EC | #D9C76F | #15130C |
| Mujika | #8E4958 | #FFF8F7 | #FFB1C0 | #191113 |
| Transparent | #000000 | #FFFFFF（α=0x00） | #FFFFFF（α=0xA0） | #000000（α=0x00） |

注：Transparent 模式由 `ThemeEngine.applyTransparentIfNeeded` 再把 surface / background / surfaceContainerLow / surfaceContainer 覆盖为 `Color.Transparent`；容器色在预设里用半透明白（0xB0FFFFFF）。

全局变换（`ThemeEngine`）：
- **AMOLED 纯黑**（`isPureBlack`，仅深色生效）：surface = #000000、background = #000000、surfaceContainerLow = #0A0A0A、surfaceContainer = #121212。

### 2.1 Sora 全表（预设配色的结构范例）

出处：`ui/theme/colorScheme/SoraColorScheme.kt`。

浅色：primary #3B608F / onPrimary #FFFFFF / primaryContainer #D4E3FF / onPrimaryContainer #214876 / secondary #545F71 / onSecondary #FFFFFF / secondaryContainer #D8E3F8 / onSecondaryContainer #3D4758 / tertiary #6D5677 / onTertiary #FFFFFF / tertiaryContainer #F6D9FF / onTertiaryContainer #543F5E / error #BA1A1A / onError #FFFFFF / errorContainer #FFDAD6 / onErrorContainer #93000A / background #F8F9FF / onBackground #191C20 / surface #F8F9FF / onSurface #191C20 / surfaceVariant #DFE2EB / onSurfaceVariant #43474E / outline #73777F / outlineVariant #C3C6CF / scrim #000000 / inverseSurface #2E3035 / inverseOnSurface #F0F0F7 / inversePrimary #A5C9FE / primaryFixed #D4E3FF / onPrimaryFixed #001C38 / primaryFixedDim #A5C9FE / onPrimaryFixedVariant #214876 / secondaryFixed #D8E3F8 / onSecondaryFixed #111C2B / secondaryFixedDim #BCC7DC / onSecondaryFixedVariant #3D4758 / tertiaryFixed #F6D9FF / onTertiaryFixed #271731 / tertiaryFixedDim #D9BDE3 / onTertiaryFixedVariant #543F5E / surfaceDim #D9DAE0 / surfaceBright #F8F9FF / surfaceContainerLowest #FFFFFF / surfaceContainerLow #F2F3FA / surfaceContainer #EDEDF4 / surfaceContainerHigh #E7E8EE / surfaceContainerHighest #E1E2E9。

深色：primary #A5C9FE / onPrimary #00315D / primaryContainer #214876 / onPrimaryContainer #D4E3FF / secondary #BCC7DC / onSecondary #263141 / secondaryContainer #3D4758 / onSecondaryContainer #D8E3F8 / tertiary #D9BDE3 / onTertiary #3D2946 / tertiaryContainer #543F5E / onTertiaryContainer #F6D9FF / error #FFB4AB / onError #690005 / errorContainer #93000A / onErrorContainer #FFDAD6 / background #111318 / onBackground #E1E2E9 / surface #111318 / onSurface #E1E2E9 / surfaceVariant #43474E / onSurfaceVariant #C3C6CF / outline #8D9199 / outlineVariant #43474E / scrim #000000 / inverseSurface #E1E2E9 / inverseOnSurface #2E3035 / inversePrimary #3B608F / Fixed 组与浅色相同 / surfaceDim #111318 / surfaceBright #37393E / surfaceContainerLowest #0C0E13 / surfaceContainerLow #191C20 / surfaceContainer #1D2024 / surfaceContainerHigh #282A2F / surfaceContainerHighest #32353A。

## 3. 自定义种子色生成（Custom 模式）

出处：`ui/theme/CustomColorScheme.kt`、`ui/theme/ThemeResolver.kt`、`ui/theme/AppTheme.kt`。

- 引擎：MaterialKolor `dynamicColorScheme(seed, isDark, isAmoled=false, style, contrastLevel, specVersion)`。
- 种子来源：日间 `customPrimary` / 夜间 `customNightPrimary` 分开存；未设置时回落到旧 View 主题的 `primaryColor`。
- PaletteStyle 共 9 种（默认 `tonalSpot`）：tonalSpot、neutral、vibrant、expressive、rainbow、fruitSalad、monochrome、fidelity、content。Material 侧与 Miuix 侧用同一字符串映射到各自的 PaletteStyle 枚举，保证两引擎风格一致。
- ColorSpec：`materialVersion == "material3Expressive"` → SPEC_2025（「Expressive (2025)」），否则 SPEC_2021（「Material 3 (2021)」）。Miuix 侧仅 tonalSpot / neutral / vibrant / expressive 支持 Spec2025，其余回落 Spec2021。
- 对比度：`customContrast` 字符串 → MaterialKolor `Contrast` 枚举的 value（Double），默认 "Default"。
- 深度个性化（`enableDeepPersonalization`）时可直接指定 6 个颜色（primary / secondary / background / primaryText / secondaryText / labelContainer，日/夜各一套），经 `generateColorScheme(UserColorPalette)` 生成；各字段未设时的回落值即 MD3 基线：primary #6750A4、secondary #625B71、background #FEF7FF、primaryText #1C1B1F、secondaryText #49454F、labelContainer #F7F2FA。
- 封面取色：`ImageSeedColorExtractor` 用 MaterialKolor 的 `QuantizerCelebi` 量化 + `Score.score(…, 1, fallback, true)` 取 1 个种子色；书籍详情页可跟随封面色（`bookInfoFollowCoverColor` 默认 true）。

## 4. 字阶（Miuix TextStyles → M3 Typography 映射）

出处：`ui/theme/Typography.kt`（字号为该文件注释与 Miuix 0.9.5 TextStyles 定义）。

| M3 角色 | Miuix 来源 | 字号 |
|---|---|---|
| displayLarge / headlineLarge | title1 | 32 sp |
| displayMedium / headlineMedium | title2 | 24 sp |
| displaySmall / headlineSmall | title3 | 20 sp |
| titleLarge | title4 | 18 sp |
| titleMedium | headline2 | 16 sp |
| titleSmall | subtitle | 14 sp（Bold） |
| bodyLarge | paragraph | 17 sp |
| bodyMedium | body1 | 16 sp |
| bodySmall | body2 改字号 | 12 sp |
| labelLarge | footnote1 改字号 | 14 sp |
| labelMedium | footnote1 | 13 sp |
| labelSmall | footnote2 | 11 sp |

- 行高：Miuix 侧只有 paragraph 自带 1.2 em；其余角色借 M3 对应角色的「行高/字号」比值以 em 形式套用（`withMaterialLineHeights`），保证换字体/缩放后比例不变。
- `LegadoTypography` 在每个角色外加一个 `*Emphasized` 变体 = 原样式字重改 Medium。
- 全局字体缩放：设置值 ÷10 得倍率（如 10 → 1.0），合法区间 0.8–1.6，越界回落系统值；通过覆盖 `LocalDensity`（Density(density, fontScale)）实现；弹窗是独立窗口，必须在弹窗内再套一层 `ProvideAppDensity` 才会跟随（`ui/theme/AppDensity.kt`）。
- 水平边距随引擎变：Miuix 引擎 12 dp、Material 引擎 16 dp（`adaptiveHorizontalPadding`）。

## 5. 形状与容器（ThemeSettings 默认值）

出处：`domain/model/settings/ThemeSettings.kt`。

| 令牌 | 默认值 |
|---|---|
| baseCardCornerRadius（基础卡片圆角，可覆盖开关） | 16 dp |
| baseCardBorderWidth | 1 dp |
| containerOpacity | 100（%） |
| topBarOpacity / bottomBarOpacity | 100 / 100（%） |
| glassCardBackgroundOpacity | 100（%） |
| itemDividerWidth / itemDividerLength | 1 dp / 80 dp |

注：项目没有集中的 M3 `Shapes` 阶梯定义（**未取到**），圆角散落在各组件与引擎（Miuix / COUI 自带形状体系）及上面的设置项里。

## 6. 玻璃 / 模糊令牌

出处：`domain/model/settings/ThemeSettings.kt`、`ui/theme/HazeStyle.kt`、`ui/theme/hazeStyle/HazeLegado.kt`、`ui/theme/MiuixBarEffects.kt`、`ui/widget/components/GlassDefaults.kt`、`ui/widget/components/topbar/TopBarLiquidGlass.kt`。

全局开关与默认值：

| 令牌 | 默认值 | 说明 |
|---|---|---|
| enableBlur | false | 总开关（Material 引擎 Haze / 阅读菜单） |
| enableProgressiveBlur | false | 渐进模糊开关 |
| topBarBlurRadius | 24（dp） | 顶栏模糊半径 |
| topBarBlurAlpha | 73（%） | 顶栏模糊染色不透明度 |
| bottomBarBlurRadius | 8（dp） | 底栏模糊半径 |
| bottomBarBlurAlpha | 40（%） | 底栏染色不透明度 |
| bottomBarLensRadius | 24 dp | 底栏折射半径 |
| mochiTopBarLiquidGlass | true | Mochi 引擎顶栏液态玻璃 |
| colorTemperature（护眼色温） | 50 | 护眼模式，定时默认 22:00–07:00 |

Material 引擎（Haze 2.0.1）：
- `HazeLegado` 默认 blurRadius = 24 dp；染色按容器亮度二选一：luminance ≥ 0.5 用 lightAlpha，否则 darkAlpha。
- ultraThin：lightAlpha = (topBarBlurAlpha/100) × 0.35/0.73，darkAlpha = (topBarBlurAlpha/100) × 0.55/0.8（以默认 73% 代入 ≈ 浅 0.35 / 深 0.55）。
- ultraThinPlus：两档 alpha 均为 0（纯模糊无染色）；regular：两档都等于 topBarBlurAlpha/100。
- 渐进模糊：`HazeProgressive.verticalGradient(startIntensity = 1f, endIntensity = 0f)`。
- `GlassDefaults`：DefaultBlurAlpha = 0.36、ThickBlurAlpha = 0.72；玻璃激活时容器色 alpha 被替换为 blurAlpha，未激活用原色。

Miuix 引擎（miuix-blur / miuix-glass）：
- 顶栏恒为渐进纹理模糊（HyperOS 4 模式下不受 enableBlur 控制）：`progressiveTextureBlur`，`ProgressiveBlur.Top.copy(curve = 2.2f)`；fixedStyle 时半径固定 24f，否则用 topBarBlurRadius；染色 = surface 色 alpha = topBarBlurAlpha%。
- 顶栏背景随滚动淡出：alpha = clamp(-contentOffset / 48dp, 0, 1)。
- 底栏：`drawBackdrop` + blur(bottomBarBlurRadius) 或 progressiveBlur(ProgressiveBlur.Bottom)，表面染色 alpha = bottomBarBlurAlpha%。
- 胶囊玻璃 `miuixCapsuleGlass`：圆角 50%（全圆胶囊），blur 默认 12 dp、lens 默认 8 dp，折射用自写 RuntimeShader `LegadoCapsuleLens`，边缘描边用 Miuix `GlassEdgeStrokes`（按深浅色选 SmallLight/SmallDark）。

Kyant backdrop（顶栏液态玻璃按钮，API 33+）：
- 效果链：vibrancy() + blur(12 dp) + lens(24 dp, 24 dp)；容器色 = surface α 0.5；阴影 radius 12 dp、黑 α 0.04；`Highlight.Default`。
- 交互形变：按压 progress 驱动 scale = 1 + (4dp/height)·progress，拖拽偏移经 `tanh(0.05·offset/maxOffset)` 阻尼后平移，并按拖拽方向角做各向异性缩放（上限 4dp/height）。

平台门槛：玻璃/模糊依赖 RuntimeShader，`isBlurSupported` = API 33+；COUI 引擎要求 API 34+。

## 7. 阅读页样式系统（ReadBookConfig.Config 默认值）

出处：`help/config/ReadBookConfig.kt` 的 `Config` 数据类。单位：字号 sp，其余间距为 legado 内部单位（与 dp 同值写入排版引擎）。

### 7.1 正文排版

| 参数 | 默认 | 可调范围（出处：`ui/book/read/sheet/TypographyTabs.kt` 等） |
|---|---|---|
| textSize 正文字号 | 20 sp | 本次未定位到正文字号滑杆范围（**未取到**） |
| textBold 字重 | 500 | 0=常规 / 1=粗 / 2=细（旧码），或 100–900 可变字重 |
| letterSpacing 字间距 | 0.1 | 滑杆映射 −0.5 … 0.5（(v−50)/100） |
| lineSpacingExtra 行距 | 12 | 滑杆 0–20，显示值 (v−10)/10 |
| paragraphSpacing 段距 | 2 | 滑杆 0–20，显示值 v/10 |
| paragraphIndent 段首缩进 | "　　"（2 个全角空格） | 滑杆 0–4 个全角空格 |
| textItalic / textShadow | false / false | 阴影：radius 16、dx 1、dy 1、色 #3E3D3B |
| underline 下划线 | false | underlinePadding 10、underlineHeight 1、色同文字色 |
| dottedLine 虚线 | false | dottedBase 6、dottedRatio 6 |

### 7.2 标题

| 参数 | 默认 | 范围 |
|---|---|---|
| titleMode | 0（0 左 / 1 中 / 2 隐藏） | — |
| titleSize | 4（相对正文字号偏移） | 相对模式 0–60；绝对模式 1–60 sp |
| titleBold | 500 | 同正文字重 |
| titleLineSpacingExtra | 12 | — |
| titleTopSpacing / titleBottomSpacing | 0 / 0 | — |
| titleSegScaling 分段缩放 | 1.0 | — |
| titleSegDistance 分段起始字 | 4 | — |

### 7.3 边距（padding）

| 区域 | 左 | 右 | 上 | 下 | 滑杆上限 |
|---|---|---|---|---|---|
| 正文 | 16 | 16 | 6 | 6 | 200 |
| 页眉 | 16 | 16 | 0 | 0 | （同正文组） |
| 页脚 | 16 | 16 | 6 | 6 | （同正文组） |

页眉/页脚字号默认 12 sp（滑杆 0–100）；showHeaderLine 默认 false、showFooterLine 默认 true。

### 7.4 颜色（三套：日 / 夜 / 墨水屏）

| 角色 | 日 | 夜 | EInk |
|---|---|---|---|
| 背景 bgStr | #EEEEEE | #000000 | #FFFFFF |
| 文字 textColor | #3E3D3B | #ADADAD | #000000 |
| 强调 textAccentColor | #834E00 | #FE4D55 | #000000 |
| 菜单背景 menuBgColor | #EEEFE3 | #BFCBAD | — |
| 菜单强调 menuAcColor | #EEEFE3 | #586249 | — |

bgAlpha 默认 100（滑杆 0–100）；背景类型 bgType 0=纯色 / 1=assets 图 / 2=外部图（三套各一份）。

### 7.5 页眉页脚提示位（tip）默认布局

页眉：左 = 时间、中 = 无、右 = 电量；页脚：左 = 章节标题、中 = 无、右 = 页码/总页数。

### 7.6 内置阅读预设（assets/defaultData/readConfig.json）

| 预设 | 背景（日） | 文字（日） | 背景（夜） | 文字（夜） |
|---|---|---|---|---|
| 微信读书 | #FFC0EDC6 | #0B0B0B | #000000 | #ADADAD |
| 预设1 | #FFFFFF | #000000 | #000000 | #FFFFFF |
| 预设2 | #DDC090 | #3E3422 | #3C3F43 | #DCDFE1 |
| 预设3 | #C2D8AA | #596C44 | #3C3F43 | #88C16F |
| 预设4 | #DBB8E2 | #68516C | #3C3F43 | #F6AEAE |
| 预设5 | #ABCEE0 | #3D4C54 | #3C3F43 | #90BFF5 |

「微信读书」预设的排版覆盖值：textSize 24、lineSpacingExtra 10、paragraphSpacing 6、letterSpacing 0、正文 padding 左右 22 / 上 5 / 下 4、页眉 padding 上 10 / 左 19 / 右 16、页脚 padding 下 10 / 左 13 / 右 17、页眉页脚分隔线都显示。内置预设共 5 份钉死在列表头部（`READ_STYLE_PRESET_COUNT = 5`，不可删/不可拖）。

### 7.7 阅读菜单材质（ReadBookConfig 钳制范围）

出处：`help/config/ReadBookConfig.kt` 的 coerceIn。

| 参数 | 范围 |
|---|---|
| readMenuBottomCornerRadius 底栏圆角 | 0–32 |
| readMenuBlurRadius 模糊半径 | 0–32 |
| readMenuBlurAlpha 模糊不透明度 | 0–100 |
| readMenuLensRadius 折射半径 | 0–48 dp |
| readMenuBorderWidth 边框宽 | 0–4 |
| readMenuIconItemsPerRow 每行图标数 | 2–8 |
| readMenuIconRowCount 行数 | 1–2 |
| 翻页动画 pageAnim / pageAnimEInk | 默认 0 / 4（编号制，pageAnimSpeed 默认 2） |

## 8. 旧 View 主题预设（assets/defaultData/themeConfig.json）

老页面（lib/theme 的 ThemeStore 体系）用的四色主题，与 Compose 侧并行存在：

| 主题 | primary | accent | background | bottomBackground | 夜间 |
|---|---|---|---|---|---|
| 默认 | #795548 | #E53935 | #F5F5F5 | #EEEEEE | 否 |
| 典雅蓝 | #03A9F4 | #AD1457 | #F5F5F5 | #EEEEEE | 否 |
| 黑白 | #303030 | #E0E0E0 | #424242 | #424242 | 是 |
| A屏黑 | #000000 | #FFFFFF | #000000 | #000000 | 是 |

## 9. 依赖版本（gradle/libs.versions.toml + app/build.gradle.kts 实测）

| 依赖 | 版本 |
|---|---|
| Kotlin | 2.4.21 |
| AGP | 9.5.3 |
| Compose BOM | 2026.09.00 |
| material3（Compose） | 1.5.0-beta01 |
| material（View，com.google.android.material） | 1.14.0 |
| MaterialKolor（material-kolor-material3） | 6.0.0 |
| Haze（haze / haze-blur） | 2.0.1 |
| Miuix | 0.9.5-rc05-3c31e236eb92-SNAPSHOT（modules/miuix 以 includeBuild vendored 源码引入；用到 miuix-ui / miuix-preference / miuix-blur / miuix-glass / miuix-core / miuix-icons-symbol） |
| Mochi（mochi-compose / mochi-ios） | 0.4.0-legado.6e76e36ebac6（项目 fork） |
| COUI（coui-material3 / coui-icons） | 0.1.0-legado.25b4e6cc326a（项目 fork） |
| Kyant backdrop / capsule | 2.0.1 / 2.1.3 |
| OxygenX（oxygenx-material3 等） | 0.0.2-local.10 |
| Navigation3 / NavigationEvent | 1.2.0 / 1.2.0 |
| Compose 编译期 train | 1.13.0-beta01 |
