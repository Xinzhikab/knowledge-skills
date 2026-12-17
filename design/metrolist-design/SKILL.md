---
name: metrolist-design
description: |
---
# Metrolist 设计系统 — 设计规范

## 概述

Metrolist 现在是 Kotlin Multiplatform 项目：设计系统主体在 `shared` 模块的 commonMain，Android / Desktop / iOS 三端共用同一套主题代码，androidApp 只是宿主并补上 Android 专属的系统动态取色与系统对比度接入。设计语言可以拆成三层：

1. **配色层**：一个种子色 → MaterialKolor（`material-kolor-material3 6.1.0`）以 **SPEC_2025** 生成完整 M3 ColorScheme。种子有三路来源：用户自选色（6 预设 + 自定义 HEX）、系统壁纸（Android 动态取色）、当前歌曲封面取色。生成后有一道**可读性校验门**：不达标就回落默认种子重生成，不让用户把界面配到看不清。
2. **主题外壳**：`MaterialExpressiveTheme`（M3 Expressive）+ `MotionScheme.expressive()`；主题切换时整套 ColorScheme 逐角色 lerp 动画过渡（服从系统减少动态效果设置）。另有一份**永远深色**的播放器专用 ColorScheme 与主方案并行下发，播放器在浅色主题下也是暗的。
3. **表现层**：大圆角形状体系（M3 形状槽位整体比官方默认大一号）、双档缩略图圆角（「UI 增强」开关切换新旧两套值）、M3 Expressive 多边形形状（Cookie 等）做的封面变形动画、三种风格的迷你播放器（Vintage / Modern / Expressive，默认 Expressive）。

依赖版本（源码 `gradle/libs.versions.toml` 实测）：Kotlin 2.5.0、AGP 9.5.3；shared 侧 JetBrains Compose 1.13.0，androidApp 侧 AndroidX Compose 1.14.0-alpha02 / material3 1.6.0-alpha02；MaterialKolor 6.1.0。许可证 GPL-3.0。数值核对于 2026-12-11 的 main 分支（commit 41fa0a18）。

## 设计令牌速览

完整令牌表在 [references/tokens.md](references/tokens.md)，这里是必须先知道的核心数。

### 颜色体系

- **默认种子色**：`#6750A4`（MD3 基线紫，`DefaultThemeColor`；存档值 0 = 未选，回落到它）。
- **种子预设共 6 个**（设置页色板，每项用该种子现场生成一份方案画成三色扇形预览）：紫 `#6750A4`、青 `#006A6A`、绿 `#386A20`、玫瑰 `#8C4A60`、红 `#9C4146`、金 `#765A00`；外加自定义 HEX 输入（6 位）。
- **种子优先级**（`resolveThemeSeedColor`）：Material You 关 → 用户自选色；开 + 歌曲封面取色开 + 已取到封面种子 → 封面种子；其余 → 默认种子。Android 上开启动态取色（API 31+）时种子换成壁纸色 `system_accent1_500`：当 PaletteStyle 解析结果为 TonalSpot 时直接用系统 `dynamicColorScheme`（带 OEM 角色修正，见实现要点），否则拿壁纸种子走 MaterialKolor 生成。
- **封面取色**：封面图采样到 ≤128×128、滤掉 alpha < 128 的像素、按精确色建直方图，用 material-color-utilities 的 `Score.score` 选 1 个种子色；无可用色时回落 **Google 蓝 `#4285F4`**。Android 播放器另有一条 QuantizerCelebi 量化管线（`PlayerColorExtractor`，调色板缓存上限 32 条）。
- **PaletteStyle 共 9 种**（设置存档 `ThemePaletteStyle`，默认 **DYNAMIC**）：TonalSpot、Vibrant、Expressive、Rainbow、FruitSalad、Monochrome、Neutral、Content、DYNAMIC。其中 DYNAMIC 是「智能分档」：种子来自封面时按种子 HCT 色度选风格——色度 < 24 → Neutral、24–48 → TonalSpot、≥ 48 → Vibrant，回落蓝 `#4285F4` 时强制 Monochrome；种子不来自封面时 = TonalSpot。
- **生成参数**：MaterialKolor `dynamicColorScheme(seed, isDark, style, contrastLevel, specVersion = SPEC_2025)`；对比度默认 0，Android 上 API 34+ 时读系统 `UiModeManager.contrast`（钳制 0–1）传入。
- **可读性门**（`ColorSchemeLegibility`）：文字对比下限 **4.0**、控件对比下限 **2.5**（源码注释明说是在 WCAG 阈值周围留了取整/对比度档位余量，不要当成 4.5 标准抄）；校验 onSurface/surface、onBackground/background、onPrimary/primary、容器组等 6 组文字对 + 2 组控件对，并校验明暗方向与目标一致。生成方案不达标且种子 ≠ 默认种子 → 用默认种子同风格重生成；系统动态方案不达标 → 回落 MaterialKolor 生成方案。
- **纯黑（AMOLED）**：`pureBlack()` 把 surface / background / surfaceDim / surfaceBright / surfaceContainer 五档 / surfaceVariant 全部覆盖为 `#000000`，其余角色不动。触发方式：主题模式 `ThemeMode.PURE_BLACK`，或 AUTO + `autoPureBlack`（默认关）。主题模式共 4 种：LIGHT / DARK / AUTO（默认）/ PURE_BLACK。
- **播放器渐变**（`getGradientColors`，由强调色 HSV 派生 4 站）：(色相, 饱和 ≥0.7, 明度 0.4) → (色相+30°, 饱和 0.4–0.6, 明度 0.2) → (色相−30°, 饱和 0.3–0.5, 明度 0.1) → 纯黑。
- 另有一份手写绿色系兜底方案（shared `Theme.kt` 的简单 `MetrolistTheme` 重载，浅 primary `#1B5E20` / 背景 `#F1F8E9`，深 primary `#81C784` / 背景 `#101010` / surface `#121212`），只出现在非 Android 宿主/预览路径，**不是** Android 端实际生效的方案，套用时别拿错。

### 字阶

字号/行高/字距就是 M3 官方 Typography 数值，但**字重整体加重**：display 与 headline 全部 Bold、title 全部 SemiBold、body Normal、label Medium。字体默认跟随系统（按语言区域选系统字体族），可切换 Inter / Google Sans / Maple Mono / 自定义字体文件（`FontOption`，默认 SYSTEM）。

| 角色 | 字号 / 行高 / 字距 | 字重 |
|---|---|---|
| display L / M / S | 57/64/−0.25 · 45/52/0 · 36/44/0 | Bold |
| headline L / M / S | 32/40/0 · 28/36/0 · 24/32/0 | Bold |
| title L / M / S | 22/28/0 · 16/24/0.15 · 14/20/0.1 | SemiBold |
| body L / M / S | 16/24/0.5 · 14/20/0.25 · 12/16/0.4 | Normal |
| label L / M / S | 14/20/0.1 · 12/16/0.5 · 11/16/0.5 | Medium |

（单位 sp；全表与出处见 tokens.md §3。）

**密度缩放**：用户密度档 `DensityScale` 共 10 档（0.55 / 0.65 / 0.75 / 0.85 / 1.0 默认 / 1.15 / 1.25 / 1.50 / 1.75 / 2.00）；横屏按最小边宽自动放大（≥600 → ×1.05、≥720 → ×1.1、≥840 → ×1.15）；小屏按可用宽/360 缩小（下限 0.85），且 fontScale 做反向补偿让文字不跟着缩（`AppearanceDensity`）。

### 形状（大圆角是它的签名）

- **M3 形状槽位**（`MetrolistShapes`，全是普通 RoundedCornerShape）：extraSmall **16** / small **20** / medium **24** / large **28** / extraLarge **32** dp——整体比 MD3 官方默认（4/8/12/16/28）大一圈，套用时这是第一眼的辨识度来源。
- **组件形状**（`ComponentShapes`）：卡片 20、底部 Sheet 顶角 32、菜单外框 28 / 菜单分组 20 / 菜单项 8、搜索框外框半径 24 / 搜索项 6。
- **缩略图圆角双档**（`uiEnhancements` 开关，默认开 = 增强档）：小缩略图 4 → 8、列表缩略图 6 → 12、专辑封面 16 → 32、网格单元 4（`ThumbnailCornerRadius`）→ 12、网格内衬 1 → 4 dp。
- **Expressive 多边形**：当前播放歌曲的封面用 `MaterialShapes.Cookie9Sided`（9 边饼干形），与普通圆角之间用 `Morph` 做形状变形过渡；同族还用到 Cookie4/6/7/12、Clover8Leaf、Sunny、Puffy、Bun。Expressive 迷你播放器的容器用自研平滑圆角 Shape（`ExpressiveMiniPlayerShape`，smoothness 默认 60%，是 squircle 式连续曲率）。

### 间距与尺寸

- **间距阶梯**（`MdSpacing`）：xxs 4 / xs 8 / sm 16 / md 24 / lg 32 / xl 48 dp。
- **列表/网格**：列表行高 64、列表缩略图 48、网格缩略图 128（小档 104）、网格间距 6、网格行距 12、页面水平边距 16、轮播项 115（间距 5、圆角 12）、SpeedDial 目标项宽 160 dp。
- **导航**：宽屏导航栏折叠 96 / 展开 220 dp；浮动导航条高 64（全圆胶囊、阴影 6）、条内项高 48、条外边距 横 16 / 纵 8。

### 标志性组件

- **迷你播放器三型**（`MiniPlayerType`，默认 EXPRESSIVE）：
  - **VINTAGE**：高 64、圆角 16、封面 38（圆形，视频歌曲 6 dp 圆角）、底部进度条 3 dp。
  - **MODERN**：高 66（且不小于文字行高推导值）、**全胶囊**圆角（高/2）、水平外边距 12、底距 6、封面 48 带 3 dp 进度环（环轨圆角 6）、阴影 8、背景是封面 24 dp 模糊图。
  - **EXPRESSIVE**：高 64、圆角 32 + 60% 平滑圆角、阴影 3、封面 44（带进度环时 38 + 54 dp 环）、封面可用 Cookie9Sided 并可旋转（形状动效开关默认开）、内容内边距 左 10 / 右 12、控制区高 48、按钮间距 8。
- **全屏播放器**：播放/暂停主按钮 104 dp（紧凑高 64）、主图标 84（紧凑 48）；顶部按钮 48；底部控制行高 56（紧凑 48）；连接按钮组高 48、按钮宽 56、图标 24（窄屏 40/48/20）；横屏内边距 横 28 / 纵 20、区块间距 28（紧凑 12）；内容最大宽 760（歌词打开时改为抽屉宽）；竖屏最小高 420；平板 chrome 高 574 / 紧凑 460。
- **播放器背景**：封面大模糊——播放器 150 dp 模糊半径、歌词可见时 180 dp，scrim α 0.3（待加载 0.5）；全屏模糊幕布另一路 scrim α 0.12。进度条用**原生 M3 Slider**（仓库规约：默认播放器进度条只许传配色，不许改 thumb/track 尺寸），水平内边距 4 dp。
- **歌词页**：字号默认 **36 sp**（设置可调，另有倍率）、行距倍率 **1.3**；行间距 16 dp；顶部渐隐 130 dp / 底部 160 dp；非当前行文字 α 0.55、翻译行 当前 0.7 / 非当前 0.5、次要文本 α 0.7；边缘渐进模糊最大 8 dp；当前行逐字（卡拉 OK 式）高亮由 Lines.kt 的分段动画驱动。

### 动效

- 全局 `MotionScheme.expressive()`（M3 Expressive 官方动效方案）；配色切换 = 整表逐角色 lerp + `defaultEffectsSpec()` 驱动，系统开启减少动态/时长缩放为 0 时直接跳变。
- 封面形状 Morph（圆角 ↔ Cookie9Sided）走 `defaultSpatialSpec()`；Expressive 封面旋转、迷你播放器展开等空间动效同走 motionScheme 的 spatial spec。具体弹簧数值在 material3 库内，**仓库源码里没有自有弹簧常量（未取得，不要编）**。

## 实现要点

### 种子色 → 配色流程（Compose）

1. 定种子：优先级 自选色 / 壁纸种子 / 封面种子（见速览）；封面种子用 Score 量化选取（采样 ≤128×128、alpha 过滤、精确色直方图），或 Android 播放器管线的 QuantizerCelebi。
2. 定风格：用户选的 PaletteStyle；DYNAMIC 时按封面种子色度分档（<24 Neutral / <48 TonalSpot / ≥48 Vibrant / 回落蓝 Monochrome）。
3. 生成：MaterialKolor `dynamicColorScheme(seed, isDark, style, contrast, SPEC_2025)`。Android 动态取色且风格为 TonalSpot 时改用系统方案，但要做两处 OEM 修正：① 三星（API 34+）系统角色会过期，改用系统 tonal palette（accent1/2/3_500 + neutral1/2_500）重新生成；② 其他 OEM 在 API 34+ 逐个按名读 `system_*_light/dark` 角色覆盖 Compose 动态方案的缺漏。
4. 校验：`isLegible` 不过 → 默认种子重生成（系统方案不过 → 回落生成方案）。这一步是它配色「永远能看」的原因，套用时务必保留。
5. 后处理：深色 + 纯黑开关 → `pureBlack()` 覆盖表面阶梯为纯黑；同时用同一颗种子生成一份恒深色方案挂到 `LocalPlayerDarkThemeColorScheme` 给播放器。
6. 上壳：`MaterialExpressiveTheme(colorScheme = animateColorScheme(...), typography, shapes = MetrolistShapes, motionScheme = MotionScheme.expressive())`。

### 其他值得抄的做法

- **UI 增强双档圆角**：新旧两套圆角值用一个布尔开关 `uiEnhanced(legacy, enhanced)` 切换，迁移期用户可退回旧观感；做设计语言升级时这是低风险切法。
- **密度与字体解耦**：小屏缩放时 density 缩、fontScale 反向补偿，布局变紧凑但字号不变，避免小屏机文字糊成一团。
- **迷你播放器三型共存**：三种迷你播放器不是皮肤而是三套独立组件，靠设置枚举切换；标志性强但维护成本高，抄时建议只取一型（Expressive）做满。
- 仓库自己的规约（AGENTS.md）：默认播放器进度条必须用原生 M3 Slider，只许改配色——复刻观感时别在进度条上自绘。

## 套用指南

### 到 Compose 项目

1. 先落令牌：种子预设 6 色、PaletteStyle 9 种与 DYNAMIC 分档表、纯黑覆盖表、字阶表、MetrolistShapes 与 ComponentShapes、MdSpacing 与 Dimensions 常量，照 tokens.md 建常量对象。
2. 配色管线直接引 MaterialKolor 6.x（SPEC_2025），把可读性门（4.0/2.5 两档阈值 + 6+2 组校验对 + 默认种子回落）一起搬，这是它区别于「裸 fromSeed」的核心。
3. 播放器：单独生成恒深色方案给播放器子树；背景模糊半径 150/180 dp 是 GPU 大开销项，弱机要留降级（降半径或切静态渐变 `getGradientColors`）。
4. 形状：先把 M3 槽位整体换成 16/20/24/28/32，再逐组件对 ComponentShapes；Cookie 变形只用在「当前播放」一个点位上，多了就廉价。

### 到 Flutter 项目

- 配色：`ColorScheme.fromSeed(seedColor: ...)` 的算法与 MaterialKolor SPEC_2025 不逐色一致；要精确就手写 HCT 生成或把 tokens.md 的管线规则（风格分档、纯黑覆盖、可读性回落）在 Dart 侧照逻辑复刻，种子与预设色值可直接搬。
- 形状：Flutter `RoundedRectangleBorder`/`ShapeBorder` 照抄圆角数值即可；Cookie9Sided 等多边形用 `CustomClipper` 或 material_symbols 的多边形近似，Morph 过渡用 `ShapeBorder.lerp` 自定义实现，成本高，可降级为圆角↔全圆切换。
- 模糊背景：`BackdropFilter(ImageFilter.blur(sigma = 半径换算))`，150 dp 级别模糊在移动端务必配合降采样（先把封面缩到小图再模糊），否则帧率翻车。
- 字阶：字号/行高/字距数值与平台无关，整表搬；字重映射 Bold=700、SemiBold=600、Medium=500。

## 来源与许可

- 来源仓库：**MetrolistGroup/Metrolist**，许可证 **GPL-3.0**。本 skill 是对其**设计数值与做法的提炼记录**（设计令牌、参数表、实现思路），不是代码复制。
- **套用设计数值 ≠ 复制代码**：色值、圆角、字号、alpha 这类设计参数属于外观设计事实，写进自己的实现里一般不构成代码层面的抄袭；但若把 Metrolist 的 Kotlin 源码成段搬进自己的项目并分发，GPL-3.0 的传染性会要求你的项目同样以 GPL-3.0 开源（轻数本身是 GPL-3.0 分支、问题不大；闭源项目务必只取数值与思路、自行实现）。
- 上游再来源：MaterialKolor / material-color-utilities（Apache-2.0，含 QuantizerCelebi 与 Score）、Material 3 Expressive（Apache-2.0）。Expressive 迷你播放器源码头注其设计移植自第三方 "Expressive" 项目（仓库内有 THIRD_PARTY 说明），引用该组件形态时留意其出处。
- 本 skill 数值核对于 2026-12-11 的仓库 main 分支（41fa0a18）；Metrolist 迭代很快（已 KMP 化），复用前建议对关键文件（CommonTheme.kt、Shapes.kt、Dimensions.kt）再核一遍。

## 已知缺口

- M3 Expressive `MotionScheme.expressive()` 的具体弹簧参数（stiffness/damping）在 material3 库内部，仓库源码没有自有动效常量表，本次未取得（也无法从仓库取得）。
- 歌词逐字高亮的分段时长/缓动细节在 Lines.kt 的动画状态机里（alphaMs/scaleMs 由行数据驱动），未逐项抄录；歌词页已取到的是字号/行距/间距/alpha/渐隐/模糊等静态参数。
- Desktop / iOS 宿主的主题差异（DesktopTheme.kt、IosTheme.kt、IosFontManager）未纳入本次范围；本规范以 shared + Android 宿主为准，Android 端实际生效路径已核全。
- 导航自适应（手机底栏/平板导航栏/宽屏 rail 的断点切换细则）在 AdaptiveNavigationScaffold 与 MetrolistApp 里，只取了浮动导航条与 rail 的尺寸常量，断点数值未取得。
- 播放器横屏双栏布局的抽屉宽度（drawerWidth）为运行时布局量，无固定常量，未取得。
