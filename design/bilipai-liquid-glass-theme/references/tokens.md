# BiliPai 主题完整令牌表

> 全部数值逐项核自 jay3-yy/BiliPai 源码（2026-12-10，main 分支）。括号内为出处文件。
> 标注「计算值」的不是源码常量，是按源码公式换算的结果。

## 1. 命名种子预设 ThemeColors（25 个，索引 = 存档值）

出处：`design-tokens/.../core/theme/Color.kt`，名称表 `LocalizedThemeColorNames`。

| # | 名称 | HEX | # | 名称 | HEX |
|---|---|---|---|---|---|
| 0 | 经典蓝 | #007AFF | 13 | 暮影紫 | #673AB7 |
| 1 | 樱花粉 | #FA7298 | 14 | 靛空蓝 | #3F51B5 |
| 2 | 天空蓝 | #00A1D6 | 15 | 晴空蓝 | #2196F3 |
| 3 | 薄荷绿 | #34C759 | 16 | 极光青 | #00BCD4 |
| 4 | 梦幻紫 | #AF52DE | 17 | 海沫绿 | #009688 |
| 5 | 活力橙 | #FF5722 | 18 | 新叶绿 | #4CAF50 |
| 6 | 静谧蓝灰 | #607D8B | 19 | 日光黄 | #FFEB3B |
| 7 | 珊瑚红 | #FF6B6B | 20 | 琥珀金 | #FFC107 |
| 8 | 靛蓝 | #5856D6 | 21 | 暖阳橙 | #FF9800 |
| 9 | 翡翠青 | #00BFA5 | 22 | 可可棕 | #795548 |
| 10 | 炽焰红 | #F44336 | 23 | 雾霭蓝灰 | #607D8F |
| 11 | 绯樱粉 | #E91E63 | 24 | 晨曦粉 | #FF9CA8 |
| 12 | 星云紫 | #9C27B0 | | | |

注：索引 6 与 23 只差一位十六进制（#607D8B vs #607D8F），源码如此。

## 2. 扩展色卡预设 SeedPresetColors（19 个）

出处：`app/.../core/theme/SeedPresetColors.kt`（Material 500 色阶系）。

| 名称 | HEX | 名称 | HEX |
|---|---|---|---|
| 默认绿 | #5CB67B | 青色 | #00BCD4 |
| 粉红色 | #FF7299 | 浅蓝色 | #03A9F4 |
| 红色 | #F44336 | 蓝色 | #2196F3 |
| 橙色 | #FF9800 | 靛蓝色 | #3F51B5 |
| 琥珀色 | #FFC107 | 紫色 | #9C27B0 |
| 黄色 | #FFEB3B | 深紫色 | #673AB7 |
| 酸橙色 | #CDDC39 | 蓝灰色 | #607D8B |
| 浅绿色 | #8BC34A | 棕色 | #795548 |
| 绿色 | #4CAF50 | 灰色 | #9E9E9E |
| 蓝绿色 | #009688 | | |

## 3. 固定色板（Color.kt）

| 令牌 | HEX | 令牌 | HEX |
|---|---|---|---|
| BiliPink 品牌粉 | #FA7298 | BiliPinkDim | #E6688C |
| BiliPinkLight | #FFEBF0 | BiliPinkDark（深色模式） | #FF85A2 |
| iOSSystemBlue / iOSBlue | #007AFF | iOSPink | #FF2D55 |
| iOSYellow | #FFD60A | iOSOrange | #FF9500 |
| iOSGreen | #34C759 | iOSTeal | #5AC8FA |
| iOSPurple | #AF52DE | iOSRed | #FF3B30 |
| iOSCoral | #FF6B6B | iOSLightBlue | #64D2FF |
| BiliBackground 经典底 | #F1F2F3 | SurfaceCard | #FFFFFF |
| TextPrimary | #18191C | TextSecondary | #61666D |
| TextTertiary | #9499A0 | TextPrimaryDark | #E8E8E8 |
| TextSecondaryDark | #B0B0B0 | TextTertiaryDark | #707070 |
| DarkBackground | #0D0D0D | DarkSurface | #1A1A1A |
| DarkSurfaceVariant | #262626 | DarkSurfaceElevated | #2D2D2D |

iOS 系统灰阶（浅色）：Gray #8E8E93、Gray2 #AEAEB2、Gray3 #C7C7CC、Gray4 #D1D1D6、Gray5 #E5E5EA、Gray6 #F2F2F7。
iOS 系统灰阶（深色）：Gray #8E8E93、Gray2 #636366、Gray3 #48484A、Gray4 #3A3A3C、Gray5 #2C2C2E、Gray6 #1C1C1E。

底栏单项可选色板（7 色）：蓝 #007AFF、橙 #FF9500、青 #5AC8FA、粉 #FF2D55、红 #FF3B30、绿 #34C759、紫 #AF52DE；未选中 = iOSSystemGray #8E8E93。默认分配：首页蓝、动态橙、历史青、我的粉、收藏红、直播绿、稍后看紫。

## 4. iOS 风格手工方案（Theme.kt，非种子生成路径）

由种子色以 alpha 派生容器的老管线，数值可直接借鉴：

| 角色 | 浅色 | 深色 | AMOLED 深色 |
|---|---|---|---|
| primaryContainer | primary α0.15 | primary α0.30 | primary α0.32 |
| secondary | primary α0.80 | primary α0.85 | primary α0.90 |
| secondaryContainer | primary α0.10 | primary α0.20 | primary α0.22 |
| onSecondaryContainer | primary α1.0 | primary α0.90 | primary α1.0 |
| background | iOSSystemGray6 #F2F2F7 | #0D0D0D | #000000 |
| surface | #FFFFFF | DarkSurface #1A1A1A | #000000 |
| surfaceVariant | Gray5 #E5E5EA | #262626 | #050505 |
| surfaceContainer | Gray5 #E5E5EA | #2D2D2D | #090909 |
| outline / outlineVariant | Gray3 / Gray4 | Gray3Dark / Gray4Dark | #262626 / #1A1A1A |

Miuix 对齐版（createMiuixAlignedColorScheme）深色非 AMOLED：background #0D0D0D、surface #121212、onSurface #F2F2F2、surfaceVariant #242424、onSurfaceVariant #98989D、surfaceContainer #242424、High #2C2C2E、Highest #383838、outline #48484A、outlineVariant #3A3A3C。浅色：background #F7F7F7、surface 白、onSurface #111111、surfaceVariant #F0F0F0、onSurfaceVariant #6C6C70、surfaceContainer #F2F2F7、High #E8E8E8、Highest #E5E5EA、outline #D1D1D6、outlineVariant #E5E5EA。
AMOLED 覆盖（applyAmoledSurfaceOverrides）：surfaceContainerLowest #000000、Low #050505、Container #090909、High #121212、Highest #1A1A1A、surfaceBright #0D0D0D。
Miuix 桥接细节：windowDimming 黑 α 深色 0.6 / 浅色 0.3；sliderBackground = primary α0.2 合成于 surface；禁用态一律用「α 后合成到 surface 上的不透明色」表达（primary α0.38、onPrimary α0.38/0.6、onSurface α0.38、outlineVariant α0.5、surfaceContainerHigh α0.6）。
选中态容器（AppSurfaceTokens.resolveSelectionContainer）：accent α0.14；原生 Miuix 非玻璃时先合成到页面底色成不透明色，MD3/玻璃保留透明。

## 5. SeedTones 基准表（浅色默认 / 深色覆盖）

出处：`app/.../core/theme/SeedTones.kt`（移植 flex_seed_scheme 5.0.1）。未列入深色覆盖的字段与浅色相同。

| 字段 | 浅色 | 深色 |
|---|---|---|
| primaryTone / onPrimaryTone | 40 / 100 | 80 / 20 |
| primaryContainerTone / onPrimaryContainerTone | 90 / 10 | 30 / 90 |
| primaryFixed / FixedDim / onFixed / onFixedVariant | 90 / 80 / 10 / 30 | 同 |
| secondary 组 | 同 primary 组 | 同 primary 组 |
| tertiary 组 | 同 primary 组 | 同 primary 组 |
| error 组 | 同 primary 组 | 同 primary 组 |
| surfaceTone | 98 | 6 |
| surfaceDimTone / surfaceBrightTone | 87 / 98 | 6 / 24 |
| surfaceContainerLowestTone | 100 | 4 |
| surfaceContainerLowTone | 96 | 10 |
| surfaceContainerTone | 94 | 12 |
| surfaceContainerHighTone | 92 | 17 |
| surfaceContainerHighestTone | 90 | 22 |
| onSurfaceTone / onSurfaceVariantTone | 10 / 30 | 90 / 80 |
| inverseSurfaceTone / onInverseSurfaceTone | 20 / 95 | 90 / 20 |
| inversePrimaryTone | 80 | 40 |
| surfaceTintTone | 40 | 80 |
| outlineTone / outlineVariantTone | 50 / 80 | 60 / 30 |
| shadowTone / scrimTone | 0 / 0 | 0 / 0 |
| neutralChroma / neutralVariantChroma | 6.0 / 8.0 | 同 |
| useCam16 | true | true |

求解器规则（SeedColorScheme.kt）：primary 色度 = max(primaryMinChroma ?: 48, primaryChroma ?: 种子色度)；secondary 同理（下限默认 0）；tertiary 色相 = 主色相 + (tertiaryHueRotation ?: 60°)；error = 色相 25°、色度 max(下限 ?: 0, errorChroma ?: 84)；neutral/neutralVariant 用主色相 + 表内色度。色相/色度默认取 CAM16（useCam16=false 时取 HCT）。

## 6. 固定表风格的色度与关键 tone 改写（相对基准表）

出处同上 `SeedTones.forStyle`。未列字段 = 基准表。chroma 记法：P/S/T = primary/secondary/tertiary。

| 风格 | 色度改写（深=浅同时） | 关键 tone 改写 |
|---|---|---|
| Material | P 36（下限 36）、S 16、T 24；useCam16=false | 无 |
| Material3Legacy | P 48（下限 48）、S 16、T 24；neutral 4 | surface：浅 99 / 深 10 |
| Soft | P 30（下限 0）、S 14、T 20 | 无 |
| Vivid | P 下限 50 | 浅：primary 30、surfaceTint 30；深：onPrimary 10、primaryContainer 20 |
| VividSurfaces | P 下限 50；neutral 5、neutralVariant 10 | 浅：primary 30、on* 98、onSurfaceVariant 20、inverseSurface 30、surfaceTint 30；深：on* 10、primaryContainer 20、onSurfaceVariant 95、inverseSurface 95 |
| HighContrast | P/S/T 下限 65/55/55 | 浅：primary/tertiary 30、tertiary/error Container 95、surface 99、surfaceTint 30；深：on* 10、*Container 20、surface 4、onSurface 96、Lowest 0、Low 6 |
| UltraContrast | P/S/T 下限 60/70/65；neutral 3、neutralVariant 6 | 浅：surface 100、onSurface 0、primary 20、outline 40/70；深：surface 2、onSurface 99、primary 90、on* 2、on*Container 98、outline 80/50 |
| Jolly | T 40；P/S 下限 55/40；neutral 6、neutralVariant 10 | 浅：primary 30、on* 99、secondary 50、secondaryContainer 95、surfaceTint 30；深：secondary 90、*Container 中 secondary 20 |
| VividBackground | P 下限 50；neutral 5、neutralVariant 10 | 同 VividSurfaces，另：浅 surface 100；深 surface 5 |
| OneHue | S 26、T 36、T 色相旋转 0°；P 下限 55 | 浅：secondaryContainer 95、tertiary 30、tertiaryContainer 80；深：tertiary 90、tertiaryContainer 40、onTertiaryContainer 95 |
| CandyPop | P/S/T 下限 60/44/50；neutral 2、neutralVariant 4 | 浅：surface 100、onSurface 6、primaryContainer 80、secondary 60、tertiary 50；深：primary 80、onPrimary 12、primaryContainer 40、secondary 70、tertiary 87、surfaceTint 95 |
| Chroma | P/S/T 下限 0；neutral 浅 2 / 深 3，neutralVariant 浅 4 / 深 6 | 骨架同 CandyPop；深色 surface 4、Lowest 2、Low 6 |

动态风格（MaterialKolor 原生 Scheme，contrastLevel=0，SPEC_2025 时走完整 2025 管线）：TonalSpot、Fidelity、Monochrome、Neutral、Vibrant、Expressive、Content、Rainbow、FruitSalad。

## 7. 液态玻璃 tuning 全表

出处：`app/.../feature/home/components/LiquidGlassTuning.kt`、`core/store/SettingsModels.kt`。
三点插值 midpointLerp(锚0, 锚0.5, 锚1, progress)：前半程在 [0, 0.5] 插前两锚、后半程插后两锚。

| 参数 | 默认配方 (0 / 0.5 / 1) | 经典磨砂 (0 / 0.5 / 1) |
|---|---|---|
| backdropBlurRadius (dp) | 0 / 4 / 10 | 20 / 30 / 40 |
| surfaceAlpha | 0.40 / 0.40 / 0.54 | 0.32 / 0.38 / 0.50 |
| whiteOverlayAlpha | 0.04 / 0.04 / 0.14 | 0 / 0 / 0 |
| saturation | 1.50 / 1.50 / 1.24 | 1.15（恒定） |
| refractionAmount (dp) | 24 / 24 / 8 | 0 |
| refractionHeight (dp) | 24 / 24 / 8 | 0 |
| indicatorTintAlpha | 0.20 / 0.28 / 0.38 | 同左 |
| scrollCoupledRefraction | 1 → 0（锚 1/0/0） | 0 |
| fixedResolutionBlur | false | true |

其他派生量：

- strength ↔ progress：段区间 CLEAR [0, 0.32]、BALANCED [0.34, 0.66]、FROSTED [0.68, 1]（注意与模式判定阈值 0.34/0.68 之间有 0.02 的旧版迁移缝）。
- progressiveBlurRadius = 设置值(0–1) × 40 dp（默认设置 0.40 → 16 dp）；progressiveBlurEndFraction = 0.25 + 范围 × 0.75（默认范围 1.0 → 1.0）；progressiveBlurCurve = 0.35 + 设置 × 1.65（默认 0.55 → 1.2575）；progressiveBlurStartFraction = 常量 `BILIPAI_PROGRESSIVE_TOP_BLUR_START_FRACTION`（**定义未取到**）。
- contentReadabilityBoost = readabilityWeight × 可读性设置；readabilityWeight = midpointLerp(1, 0.6, 0.25, progress)；contentReadabilityScrimAlpha = boost × 0.34。
- 色散：UPSTREAM_BALANCED_CHROMATIC_CONTROL = 0.56；UPSTREAM_INDICATOR_CHROMATIC_ABERRATION = 0.5；indicator = clamp(控制/0.56, 0, 1) × 0.5 × indicatorChromaticBoost(1)；shell = 控制 > 0.56 时 ((控制−0.56)/(1−0.56)) × 0.5，否则 0。
- contentDistortionScale：BALANCED_CONTENT_DISTORTION = 0.45 → 1×；MAX = 1.8×；公式见 SKILL.md。
- SukiSU 风格 = progress 0.5 的 tuning；旧风格映射：IOS26 → CLEAR、CLASSIC → BALANCED、SUKISU → BALANCED。
- 底栏容器色 alpha = tuning.surfaceAlpha（resolveBottomBarGlassMaterialContainerColor，上游平衡材质基准即 surface α0.40）。
- 底栏滚动材质动画：140 ms（滚动中）/ 420 ms（静止）（resolveBottomBarMaterialScrollAnimationDurationMillis）。
- iOS26 底栏内圈辉光：radius 5 dp、alpha = lerp(0.09, 0.16, scrollLift)。
- 弹窗表面（AppGlassSurfaceMaterial）：resolveAppGlassSurfaceColor alpha — lowBlurBudget 0.96；interactivePanel 深 0.24 / 浅 0.68；mediaBackdrop 深 0.36 / 浅 0.72；默认 深 0.63 / 浅 0.70。主题磨砂弹窗：浅 = surfaceBright α0.55；深 = HCT(surfaceContainer, tone+7) α0.63。侧栏：blur 24 dp（低预算 0）、lens = tuning 折射 × 0.5、border 0.7 dp（深 白 α0.12 / 浅 黑 α0.14）、colorControls(brightness 0, saturation 1)。
- FrostedScrimAlpha = 0.65（AppSurfaceTokens，磨砂防穿透基准）。
- Vibrancy 实现（liquid/Vibrancy.kt）：colorControls(brightness=0, contrast=1, saturation=clamp(值, 0, 2))，默认 1.5。
- InnerShadow 默认（liquid/InnerShadow.kt）：radius 24 dp、offset (0, radius)、color = OpticalContrastPalette.Shadow α0.15。
- 全宽 RuntimeShader 玻璃（FullBarLiquidGlassModifier.kt，API 33+）：refractIntensity 默认 0.2；scrollProgress = scroll_offset × 0.008；waveX = sin(x×0.025 + sp) × 0.6；waveY = cos(y×0.015 + sp×0.5) × 0.8；wave = waveX×waveY + sin(sp×0.3) × 0.4；offset = (wave×0.4, wave×1.2) × (intensity × 50)；aberration = intensity × 0.35，偏移 (aberration×4.0, aberration×1.5)；IGN 抖动 ±0.5/255。

## 8. 玻璃几何令牌（AppGlassTokens.kt）

| 令牌 | 值 |
|---|---|
| CardCornerRadius | 20 dp |
| ProminentCard / Floating（containerShape） | 22 dp |
| DialogCornerRadius / SheetCornerRadius | 28 dp（Sheet 仅顶部两角） |
| CompactCornerRadius（Chip / Field） | 14 dp |
| MediaCover | 14 dp |
| Micro | 8 dp |
| Tag / Pill | RoundedCornerShape(50)（全圆） |
| SpecularBorderWidth | 0.7 dp |
| specularBorderBrush | 竖向渐变白：浅色 0.72 → 0.16；深色 0.24 → 0.08 |
| cardRimColor | 深 白 α0.12 / 浅 黑 α0.06 |
| neutralPillFill | 深 白 α0.13 / 浅 黑 α0.065 |
| ListRowMinHeight / H-Padding / V-Padding | 48 / 16 / 11 dp |
| DialogPadding / ActionHeight / ActionSpacing | 20 / 44 / 10 dp |
| 形状 | MiuixContainerShape(radius)（squircle 连续曲率） |

非玻璃形状（AppShapeTokens.kt / Shape.kt）：baseCornerDp — Micro 1.5、Tag 4、Chip 6、Field 10、Card 12、MediaCover 12、ProminentCard 20、Dialog 14、Sheet 20、Floating 28、Pill 0（chrome 直给）；MaterialCornerRadiusScale 0.9、MiuixCornerRadiusScale 1.15；MD3 Shapes 4/8/12/16/28 dp；MiuixAlignedShapes 8/12/16/20/28 dp；OutlineWidth 1 dp。
间距（AppSpacingTokens.kt）：0 / 2 / 4 / 8 / 12 / 16（PageHorizontal）/ 24 / 32 / 48 dp。

## 9. 动效令牌

出处：`core/ui/motion/GlassMorphSpringSpec.kt`、`core/theme/IOSModifiers.kt`。
弹簧模型：`stiffness = (2π / response)²`，FloatSpringSpec(dampingRatio, stiffness)。

| 名称 | dampingRatio | response (s) | stiffness（计算值） |
|---|---|---|---|
| Expand | 0.76 | 0.38 | ≈273 |
| Return | 0.76 | 0.36 | ≈305 |
| DockCollapseX | 0.74 | 0.36 | ≈305 |
| DockCollapseY | 0.76 | 0.43 | ≈214 |
| DockExpandX | 0.86 | 0.34 | ≈342 |
| DockExpandY | 0.78 | 0.30 | ≈439 |

按压：iosCard scale 0.96（阴影减半、HapticType.MEDIUM）、iosPressScale 0.95；spring(DampingRatioMediumBouncy, StiffnessMedium)。
GlassMotionStyle：STANDARD(0) / ELASTIC(1)；Dock 默认 STANDARD、Popup 默认 ELASTIC（LiquidGlassSettingsStore）。
GlassPopupPalette：DOCK(0) 原有底色 / THEME_FROSTED(1) 主题磨砂，默认 DOCK。
ProgressiveBlurRenderer：设置项存在（observeProgressiveBlurRenderer），枚举值未展开读取。
可读性模式 LiquidGlassReadabilityMode：STABLE(0) 稳定内容色（默认）/ ADAPTIVE(1) 自动适配。
玻璃场景位（AppLiquidGlassSettings.kt）：BOTTOM_DOCK 1、HOME_TOP_BAR 2、HOME_SEARCH 4、COMMENT_BAR 8、OTHER_COMPONENTS 16、PLAYER_CONTROLS 32、MENUS_DIALOGS 64、NOW_PLAYING 128（disabledMask 语义，0 = 全开）。

## 10. 主题入口默认值（Theme.kt PureBiliBiliTheme）

themeColorIndex 默认 0；md3CustomColorHex 默认 "#007AFF"；colorStyle 默认 PaletteStyle.TonalSpot；colorSpec 默认 SPEC_2025；colorContrast 默认 Contrast.Default；seedPaletteStyle 默认 Standard；liquidGlassEnabled 默认 true；uiStyle 默认 MATERIAL3；深色判定 luminance < 0.5；壁纸重读节流 10,000 ms；壁纸落定延迟 200 ms。
文字对比下限 ACCESSIBLE_TEXT_MIN_CONTRAST = 4.5（design-system ThemeContrastPolicy.kt）；液态强调色对齐的插值步数 32 步（LiquidAccentColorScheme.kt：container = lerp(surface, accent, 0.18)、fixed = lerp(白, accent, 0.18)、fixedDim = lerp(白, accent, 0.32)）。
