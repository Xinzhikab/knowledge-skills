---
name: bilipai-liquid-glass-theme
description: |
  BiliPai（jay3-yy/BiliPai，第三方 B 站安卓客户端）主题设计系统蒸馏：当需要在自己的 App（松果 SONG fork、轻数等）里套用「种子色生成整套配色 + iOS 风液态玻璃」时使用。包含真实源码提取的设计令牌（25 个命名种子色、HCT 色调阶梯、22 种配色风格、液态玻璃三段材质配方的全部数值）、Compose + Miuix Backdrop + Haze 的玻璃实现要点、可读性模式与场景开关、向 Compose / Flutter 映射的套用指南。只做设计规范，不含 .bpskin 皮肤包格式。数值均来自源码逐项核对；未取到的数值明确标注缺失、绝不推算。
metadata:
  source.repo: jay3-yy/BiliPai
  source.license: GPL-3.0
  distilled: 2026-12-10
---

# BiliPai 液态玻璃主题 — 设计规范

## 概述

BiliPai 的主题系统是三层叠起来的，套用时按层取用，不要整包照搬：

1. **配色层**：一个种子色 → HCT 色彩空间 → 按「色调（tone）阶梯表」生成完整 Material 3 ColorScheme。引擎是 MaterialKolor（`material-kolor-material3 6.0.0-beta01`），扩展风格表移植自 flex_seed_scheme 5.0.1（BSD-3-Clause）。
2. **桥接层**：同一套语义色同时喂给 Material 3 与 Miuix 两套组件库（`MiuixMaterialBridge` 逐角色映射），所以 MD3 控件和 Miuix 控件颜色永远一致。玻璃开关不改变这套色板，只改表面材质。
3. **材质层（液态玻璃）**：基于 Miuix 的 `Backdrop` 模糊体系（`drawBackdrop` + `blur` + `colorControls` 提饱和 + `lens` 边缘折射/色散），不是逐像素抄 iOS，而是用一个 0–1 的连续「材质进度 progress」在通透↔磨砂之间插值出全部玻璃参数。Haze 2.0.1 在 app 模块有声明依赖，但本次抽查到的玻璃主链（底栏 Dock、弹窗、侧栏、值控件）走的是 Miuix Backdrop；另有一条 API 33+ 的 `RuntimeShader` 全宽玻璃路径（见实现要点）。

依赖版本（源码 `gradle/libs.versions.toml` 与 `app/build.gradle.kts` 实测）：Kotlin 2.4.21、Compose BOM 2026.09.00、AGP 9.3.2、Miuix 0.9.5-rc01（miuix-ui / miuix-preference / miuix-blur / miuix-material / miuix-squircle / miuix-icons）、Haze 2.0.1（haze / haze-blur / haze-blur-materials）、MaterialKolor 6.0.0-beta01。

## 设计令牌速览

完整令牌表在 [references/tokens.md](references/tokens.md)，这里是必须先知道的核心数。

### 颜色体系

- **默认种子色**：`#007AFF`（iOS 系统蓝，索引 0「经典蓝」）。
- **命名种子预设共 25 个**（`ThemeColors`，索引即存档值、顺序不可变）：经典蓝 `#007AFF`、樱花粉 `#FA7298`（= B 站品牌粉 BiliPink）、天空蓝 `#00A1D6`、薄荷绿 `#34C759`、梦幻紫 `#AF52DE`、活力橙 `#FF5722`、静谧蓝灰 `#607D8B`、珊瑚红 `#FF6B6B`、靛蓝 `#5856D6`、翡翠青 `#00BFA5`，其余 15 个为 Material 色卡色（全表见 tokens.md）。
- **扩展色卡预设另有 19 个**（`SeedPresetColors`，Material 500 色阶：默认绿 `#5CB67B` 起，含粉 `#FF7299`…注意与品牌粉 `#FA7298` 不是同一个值）。
- **种子来源三种**：预设/自定义 HEX、跟随系统壁纸（Android 12+ dynamic color）、壁纸种子重调（wallpaper retoned）。自定义 HEX 默认值 `#007AFF`。
- **固定色板**：品牌粉 BiliPink `#FA7298` / 深粉 `#E6688C` / 浅粉 `#FFEBF0` / 深色模式亮粉 `#FF85A2`；浅色文字 `#18191C` / `#61666D` / `#9499A0`，深色文字 `#E8E8E8` / `#B0B0B0` / `#707070`；深色表面阶梯 `#0D0D0D`（背景）→ `#1A1A1A`（表面）→ `#262626`（变体）→ `#2D2D2D`（抬高）；另有一整套 iOS 系统灰阶（浅/深各 6 级，全表见 tokens.md）。
- **AMOLED 纯黑变体**：背景/表面纯黑 `#000000`，容器阶梯 `#050505 / #090909 / #121212 / #1A1A1A`，描边 `#262626 / #1A1A1A`。普通深色（非 AMOLED）的 Miuix 画布是 `#121212`。

### 色调阶梯（配色生成的核心）

种子色进 HCT 后，每个语义角色取固定 tone（0–100 即 HCT 明度）。基准表（浅色 / 深色）：

| 角色组 | 浅色 tone | 深色 tone |
|---|---|---|
| primary / secondary / tertiary / error | 40 | 80 |
| on*（对应文字） | 100 | 20 |
| *Container | 90 | 30 |
| on*Container | 10 | 90 |
| *Fixed / *FixedDim | 90 / 80 | 同浅色（90 / 80） |
| surface | 98 | 6 |
| surfaceDim / surfaceBright | 87 / 98 | 6 / 24 |
| surfaceContainerLowest→Highest | 100 / 96 / 94 / 92 / 90 | 4 / 10 / 12 / 17 / 22 |
| onSurface / onSurfaceVariant | 10 / 30 | 90 / 80 |
| inverseSurface / onInverseSurface | 20 / 95 | 90 / 20 |
| inversePrimary | 80 | 40 |
| outline / outlineVariant | 50 / 80 | 60 / 30 |
| surfaceTint | 40 | 80 |
| shadow / scrim | 0 / 0 | 0 / 0 |

色度（chroma）默认：中性色 6.0、中性变体 8.0、主色下限默认 48（flex_seed_scheme 规则）；error 固定色相 25°、色度 84；tertiary 默认主色相 +60°。生成后强制过一遍文字对比度修正：前景/背景对比度下限 **4.5**（WCAG AA，`ACCESSIBLE_TEXT_MIN_CONTRAST = 4.5f`），不达标就把前景向黑/白极值逐步插值（32 步）到达标。

**配色风格共 22 种**（`SeedPaletteStyle`）：Standard（旧管线）+ 9 种 MCU 动态风格（TonalSpot 默认、Fidelity、Monochrome、Neutral、Vibrant、Expressive、Content、Rainbow、FruitSalad，走 MaterialKolor 原生 Scheme，SPEC_2025 优先）+ 12 种固定色调表风格（Material、Material3Legacy、Soft、Vivid、VividSurfaces、HighContrast、UltraContrast、Jolly、VividBackground、OneHue、CandyPop、Chroma，各自改写色度/tone，差异表见 tokens.md）。对比度另有 MaterialKolor `Contrast` 档（Default 默认）。

**液态强调色对齐**（玻璃开 + 自定义种子时）：primary/secondary/tertiary 全部统一为用户选的强调色；container = surface 与强调色按 0.18 混合；fixed = 白与强调色 0.18 混合、fixedDim = 0.32 混合；on* 全部走 4.5 对比度求解。中性表面、状态色、身份徽章色不跟着变。

### 液态玻璃令牌（核心）

玻璃材质由一个连续量 **progress ∈ [0,1]** 驱动（存档默认值 0.5），三段命名：

| 段 | progress 区间 | 默认 strength（段内位置） |
|---|---|---|
| CLEAR 通透 | < 0.34 | 0.42 |
| BALANCED 平衡 | 0.34 – 0.68 | 0.52 |
| FROSTED 磨砂 | ≥ 0.68 | 0.62 |

全部玻璃参数按 progress 做**三点插值**（0 / 0.5 / 1 三锚点，前后半程分别线性）：

| 参数 | 通透端(0) | 中点(0.5) | 磨砂端(1) | 经典磨砂预设 |
|---|---|---|---|---|
| 背景模糊半径 | 0 dp | 4 dp | 10 dp | 20 / 30 / 40 dp |
| 表面底色 alpha | 0.40 | 0.40 | 0.54 | 0.32 / 0.38 / 0.50 |
| 白色叠加 alpha | 0.04 | 0.04 | 0.14 | 0 |
| 饱和度（vibrancy） | 1.5 | 1.5 | 1.24 | 1.15 |
| 折射高度 / 折射量（lens） | 24 dp / 24 dp | 24 / 24 | 8 / 8 | 0 / 0 |
| 指示器染色 alpha | 0.20 | 0.28 | 0.38 | 同左 |

要点：通透端是「零模糊 + 高饱和 + 强折射」的真·水晶玻璃，不是把磨砂调淡；磨砂端模糊封顶 10 dp 是**性能取舍**（避免落入 Miuix 4× 模糊级联的高成本带），经典磨砂预设才用 20–40 dp 重模糊 + 厚底色换 iOS 18 奶感。

**高级预设 5 个**（`LiquidGlassAdvancedPreset`，参数 = 渐进模糊半径/范围/曲线、可读性保护、色散、内容形变，均为 0–1）：

| 预设 | 渐进模糊 | 可读性 | 色散 | 形变 | 锁定 progress |
|---|---|---|---|---|---|
| 清晰 READABLE | 0.40 / 1.00 / 0.55 | 0.62 | 0.56 | 0.45 | 0.1756 |
| 均衡 BALANCED（默认） | 0.40 / 1.00 / 0.55 | 0.62 | 0.56 | 0.45 | 0.5 |
| 棱镜 PRISM | 0.80 / 0.90 / 0.65 | 0.72 | 0.96 | 1.00 | — |
| 经典磨砂 CLASSIC_FROSTED | 0.55 / 1.00 / 0.50 | 0.65 | 0 | 0 | 0.85 |
| 自定 CUSTOM | 用户值 | 用户值 | 用户值 | 用户值 | — |

派生规则（照抄即可复现）：

- 渐进模糊实际半径 = 设置值 × 40 dp；结束位置 = 0.25 + 范围 × 0.75；曲线指数 = 0.35 + 设置值 × 1.65；起始位置用常量 `BILIPAI_PROGRESSIVE_TOP_BLUR_START_FRACTION`（**其定义值本次未取到，缺失**）。
- 可读性保护：scrim alpha = 可读性权重 × 设置值 × 0.34；权重本身也是三点插值（锚点 1.0 / 0.6 / 0.25，通透端最强）。例：默认设置 0.62、progress 中点时权重 0.6，scrim ≈ 0.6 × 0.62 × 0.34 ≈ 0.13。
- 色散拆分（对齐 Miuix 上游）：壳层 24 dp 主体默认**无色散**；运动指示器色散 = min(控制值 / 0.56, 1) × 0.5；控制值超过 0.56 的部分才溢出到壳层（同样封顶 0.5）。指示器 lens 的参考配方：折射高度 10 dp、折射量 14 dp、色散 0.5（源自 HyperIsland LiquidGlassNavigationBar 照搬值）。
- 内容形变 scale：设置值 0.45 = 1×，以下线性到 0、以上线性到 1.8×。
- 滚动耦合折射：progress 低端为 1、高端为 0（通透端才有滚动折射）。

**玻璃几何与高光**（`AppGlassTokens`，玻璃渲染线专用）：

- 圆角：卡片 20 dp、突出卡片/悬浮 22 dp、对话框/底部 Sheet 28 dp、紧凑（Chip/Field）14 dp、媒体封面 14 dp、微件 8 dp、标签/胶囊全圆（50%）。形状用 Miuix squircle 连续曲率（`MiuixContainerShape`），不是普通圆角。
- 高光描边：宽 **0.7 dp**，竖向渐变白：浅色 顶部 α0.72 → 底部 α0.16；深色 顶部 α0.24 → 底部 α0.08。
- 卡片边线色：深色 白 α0.12 / 浅色 黑 α0.06；中性胶囊填充：深色 白 α0.13 / 浅色 黑 α0.065。
- 列表行：最小高 48 dp、水平内边距 16 dp、垂直 11 dp；对话框内边距 20 dp、操作按钮高 44 dp、按钮间距 10 dp。

**弹窗/侧栏玻璃表面 alpha**（按场景分档，深色 / 浅色）：交互面板 0.24 / 0.68、媒体背景 0.36 / 0.72、默认 0.63 / 0.70；低模糊预算（弱机）直接 0.96 近不透明兜底。主题磨砂弹窗色：浅色 = surfaceBright α0.55；深色 = surfaceContainer 的 HCT tone +7 后 α0.63。侧栏固定模糊 24 dp（低预算为 0）、折射取 tuning 值的一半、描边 0.7 dp（深色 白 α0.12 / 浅色 黑 α0.14）。通用磨砂防穿透 scrim 基准 alpha = 0.65（`FrostedScrimAlpha`）。

**iOS 26 底栏预设的内圈辉光**：半径 5 dp，alpha 随滚动 0.09 → 0.16。底栏材质滚动动画时长：滚动中 140 ms、停稳 420 ms。

### 圆角与间距（非玻璃路径共用）

- 容器基础圆角（`AppShapeTokens.baseCornerDp`）：Micro 1.5、Tag 4、Chip 6、Field 10、Card 12、MediaCover 12、ProminentCard 20、Dialog 14、Sheet 20、Floating 28、Pill 由 chrome 令牌直给。主题缩放：Material 路径 ×0.9、Miuix 路径 ×1.15。
- MD3 形状槽位：4 / 8 / 12 / 16 / 28 dp；Miuix 对齐形状：8 / 12 / 16 / 20 / 28 dp。
- 间距 4 dp 阶梯：0 / 2 / 4 / 8 / 12 / 16（= 页面水平边距）/ 24 / 32 / 48 dp。
- 普通描边宽 1 dp（`OutlineWidth`）。

### 动效

- **玻璃形变弹簧**（`GlassMorphSprings`，参数 = 阻尼比 / 响应秒，刚度由公式 `k = (2π / response)²` 换算）：展开 Expand 0.76 / 0.38 s（k≈273）、回收 Return 0.76 / 0.36 s（k≈305）；底栏分轴：收起 X 0.74 / 0.36 s、收起 Y 0.76 / 0.43 s（k≈214）、展开 X 0.86 / 0.34 s（k≈342）、展开 Y 0.78 / 0.30 s（k≈439）。k 为按公式计算值，非源码常量。
- **玻璃动效风格两档**：标准 STANDARD / 弹性 ELASTIC；Dock 默认标准、弹窗默认弹性。
- **iOS 按压反馈**：卡片按压缩放 0.96、通用按压缩放 0.95，弹簧 `DampingRatioMediumBouncy` + `StiffnessMedium`，按压时阴影减半，配中强度触觉反馈（iOS "Tock" 感）。

## 实现要点

### 种子色 → 配色流程（Compose）

1. 取种子：预设索引 / 自定义 HEX / 系统壁纸（`dynamicLight/DarkColorScheme` 或壁纸种子重调）。
2. 生成：Standard 走 MaterialKolor `dynamicColorScheme(seed, isDark, style=TonalSpot, spec=SPEC_2025, contrast)`；动态风格走 MaterialKolor 原生 Scheme 类（Hct 输入、contrastLevel=0）；固定表风格走自研求解器——CAM16 取色相/色度（Material 风格例外用 HCT 且关 CAM16），各调色板按 SeedTones 表取 tone，error 固定 25°/84，tertiary 色相 +60°（或风格表指定旋转角）。
3. 后处理：`enforceSeedTextContrast` 把所有 on* 角色校到与背景对比度 ≥ 4.5；AMOLED 时覆盖表面阶梯为纯黑系；`surfaceTint` 保持透明（防止 tonal elevation 把未调和的种子色染进弹窗/菜单——这是它踩过的坑，注释里写明了）。
4. 桥接：Material ColorScheme 与 Miuix Colors 互相映射成同一套语义色（accent 取生成色、画布取 Miuix 原生或桥接色），两套组件库同吃。主题切换有整树配色过渡动画（逐帧插值端点色板），且服从系统「减少动态效果」。

### 玻璃渲染链（Miuix Backdrop）

一个玻璃壳的标准效果链（`drawBackdrop`）：

```
blur(半径) → colorControls(brightness=0, contrast=1, saturation=vibrancy) → lens(折射高度, 折射量, 色散)
表面绘制：drawRect(底色@surfaceAlpha)
描边：0.7dp 高光渐变（specularBorderBrush）
```

- **嵌套规则**：用 CompositionLocal 记录最近一层玻璃壳；子壳继承父壳的 backdrop，**不重复磨砂、不重复折射**（只有最外层壳拥有形变权 `ownsDeformation`），否则嵌套玻璃会糊成双倍模糊。
- **可读性采样**：ADAPTIVE 模式下采样背景亮度动态补 scrim；STABLE 模式用固定内容色（默认模式 STABLE）。采样只在壳层做，子控件不逐帧采样。
- **性能护栏**：低模糊预算设备 → 模糊关、底色 alpha 拉到 0.96、lens 关；模糊半径刻意封顶（平衡配方 ≤10 dp）避开多级级联；壁纸配色重读有 10 s 节流、壁纸变更落定延迟 200 ms。
- **全宽玻璃的另一条路**：`liquidGlassBackground` 用 AGSL `RuntimeShader`（API 33+）对下层内容做滚动波浪折射：默认 `refractIntensity = 0.2`，偏移 = 波形 × intensity × 50，色散偏移 = intensity × 0.35 × (4.0, 1.5)，末端加 IGN 抖动防色带。适合整条横幅，不适合小控件。
- **场景开关**：玻璃按 8 个场景位掩码独立开关——底栏 Dock、首页顶栏、首页搜索框、评论输入栏、页面与通用控件、播放器控件、菜单与弹窗、悬浮播放条。套用时建议照抄这个粒度，别做全局一刀切。
- **弹窗配色两套**：Dock 原有底色 / 主题磨砂（THEME_FROSTED），见上文 alpha 表。

## 套用指南

### 到 Compose 项目（松果 SONG fork 等）

1. 先落令牌：把 tokens.md 的种子表、tone 基准表、玻璃三点插值表做成常量对象；配色生成直接引 MaterialKolor（或复用系统 dynamic color 只取强调色 + 固定表风格求解器）。
2. 玻璃组件只做一个入口：`GlassSurface(progress, tuning)` 内部封装 drawBackdrop 效果链 + 高光描边 + 嵌套继承规则，业务层只传 progress 和场景。
3. 顺序不能反：先定 progress 三锚点配方，再调高级预设；可读性 scrim 必须与底色 alpha 一起调，单调透明度必翻车（文字压不住背景）。
4. 弱机兜底（低模糊预算 → 近不透明）从第一天就留开关。

### 到 Flutter 项目（轻数等）

- 没有 HCT 现成管线时：用 `HSLColor`/手写 HCT 近似只生成 primary 族 + 中性族（色度 6/8 的低饱和灰）即可得到八成像；tone 表照抄（tone ≈ HCT 明度，可近似为相对亮度档位，视觉差主要在饱和色上，可接受时注明是近似）。
- 玻璃：`BackdropFilter(ImageFilter.blur(sigmaX/Y = 半径换算))` + 饱和度用 `ColorFilter.matrix`（饱和度矩阵，vibrancy 1.5 / 1.24 / 1.15 三档）+ 底色 `Color.withOpacity(surfaceAlpha)` + 0.7 逻辑像素高光渐变描边（`Container` border 或 CustomPaint 竖向渐变）。Flutter 没有现成的边缘折射 lens——用边缘内阴影/高光带近似，或直接把折射项置 0（通透端观感损失最大，磨砂端几乎无感）。用户既有偏好是 Soft Frosted Glass / Minimal Acrylic（低透明度白玻璃、细灰分割线、极轻阴影），与本规范的浅色磨砂端（底色 α0.54–0.70 + 高光描边）方向一致，映射时优先取浅色 + BALANCED 段。
- 圆角：Flutter 用 `BorderRadius` 普通圆角近似 squircle，或用 `smooth_corner` 类包；数值照抄 AppGlassTokens 表。
- 弹簧：Flutter `SpringSimulation` 的 mass=1 时，stiffness/damping 由本规范的 (阻尼比, 响应) 换算：k = (2π/T)²、c = 2ζ√k。

## 来源与许可

- 来源仓库：**jay3-yy/BiliPai**，许可证 **GPL-3.0**。本 skill 是对其**设计数值与做法的提炼记录**（设计令牌、参数表、实现思路），不是代码复制。
- **套用设计数值 ≠ 复制代码**：颜色值、tone 表、alpha、半径这类设计参数属于外观设计事实，写进自己的实现里一般不构成代码层面的抄袭；但若把 BiliPai 的 Kotlin 源码成段搬进自己的项目并分发，GPL-3.0 的传染性会要求你的项目同样以 GPL-3.0 开源（轻数本身是 GPL-3.0 的 OpenNutriTracker 分支、问题不大；闭源项目务必只取数值与思路、自行实现）。
- 上游再来源：flex_seed_scheme 5.0.1（BSD-3-Clause，SeedTones/SeedPaletteStyle 的出处，BiliPai 仓库内附其 LICENSE）、MaterialKolor / material-color-utilities（Apache-2.0）、Miuix（含 Kyant 的 lens/backdrop 实现，Apache-2.0）、Haze（Apache-2.0）。引用这些库时保留各自许可声明。
- 本 skill 数值核对于 2026-12-10 的仓库 main 分支；BiliPai 更新极快，复用前建议对关键文件（LiquidGlassTuning.kt、AppGlassTokens.kt、SeedTones.kt）再核一遍。

## 已知缺口

- `BILIPAI_PROGRESSIVE_TOP_BLUR_START_FRACTION`（渐进模糊起始位置）的定义文件未取到，只知它被用作默认值；渐进模糊的结束位置/曲线/半径公式已完整取到。
- Haze 在 app 模块的实际调用点未逐一核查（玻璃主链已确认走 Miuix Backdrop；Haze 可能用于个别页面或旧路径）。
- Type.kt（字阶）与 AppTextStyles 未纳入本次范围；需要排版令牌时另行提取。
