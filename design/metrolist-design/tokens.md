# Metrolist 完整令牌表

> 全部数值逐项核自 MetrolistGroup/Metrolist 源码（2026-12-11，main 分支，commit 41fa0a18）。括号内为出处文件。
> 标注「未取到」的项在本次抽查范围内没有找到源码定义，不推算、不编造。

## 1. 种子色与预设

出处：`shared/.../ui/theme/CommonTheme.kt`、`shared/.../ui/settings/SettingsFeatureControls.kt`、`shared/.../settings/Settings.kt`。

| 令牌 | 值 |
|---|---|
| DefaultThemeColor（默认种子） | #6750A4 |
| ArtworkFallbackSeedColor（封面无可用色回落） | #4285F4（Google 蓝，material-color-utilities Score 官方回落色） |
| selectedThemeColor 存档默认 | 0（= 未选，parseThemeSeedColor 回落 DefaultThemeColor） |

种子预设（设置页 6 个，名称 = strings 资源 theme_color_*）：

| 名称 | HEX | 名称 | HEX |
|---|---|---|---|
| 紫 Purple | #6750A4 | 玫瑰 Rose | #8C4A60 |
| 青 Teal | #006A6A | 红 Red | #9C4146 |
| 绿 Green | #386A20 | 金 Gold | #765A00 |

预设 UI 细节：每个预设是 48 dp 圆形色卡，内画该种子现场生成方案的 primary/secondary/tertiary 三色扇（180°/90°/90° 弧）；选中态描边 3 dp onSurface、未选 1 dp outlineVariant；下方有 6 位 HEX 输入框可自定任意种子。

种子优先级（`resolveThemeSeedColor`，CommonTheme.kt）：

| 条件 | 种子 |
|---|---|
| materialYouEnabled = false | 用户自选色（selectedThemeColor） |
| 开 + songArtworkColors 开 + 封面种子 ≠ null | 封面种子 |
| 其余 | DefaultThemeColor #6750A4 |

相关设置默认值：materialYouEnabled = true、dynamicTheme = true、themePaletteStyle = DYNAMIC、themeMode = AUTO、autoPureBlack = false、uiEnhancements = true、animatedGradient = true、appFont = SYSTEM。

Android 动态取色（API 31+）：种子 = `android.R.color.system_accent1_500`（壁纸主色）；PaletteStyle 解析为 TonalSpot 时用系统方案（见 §2 OEM 修正），否则以壁纸种子走 MaterialKolor 生成。播放器恒深色方案（playerDarkColorScheme）同理用同一颗种子生成 isDark = true 的方案。

## 2. 配色生成管线

出处：`shared/.../ui/theme/CommonTheme.kt`（themeColorScheme / resolvePaletteStyle / generatedColorScheme）、`shared/.../ui/theme/ColorSchemeLegibility.kt`、`androidApp/.../ui/theme/SystemDynamicColorScheme.kt`、`androidApp/.../ui/theme/Theme.kt`。

- 引擎：MaterialKolor 6.1.0 `dynamicColorScheme(seedColor, isDark, style, contrastLevel, specVersion = SPEC_2025)`。
- 对比度：默认 0.0（内部钳制 0–1、非有限值回落 0）；Android API 34+ 时取系统 `UiModeManager.contrast`（跟随系统对比度设置实时变化）。

PaletteStyle 映射（设置枚举 ThemePaletteStyle → MaterialKolor PaletteStyle）：

| 设置值 | MaterialKolor 风格 | 备注 |
|---|---|---|
| TONAL_SPOT | TonalSpot | |
| VIBRANT | Vibrant | |
| EXPRESSIVE | Expressive | |
| RAINBOW | Rainbow | |
| FRUIT_SALAD | FruitSalad | |
| MONOCHROME | Monochrome | |
| NEUTRAL | Neutral | |
| CONTENT | Content | |
| DYNAMIC（默认） | 见下 | 智能分档 |

DYNAMIC 分档（`dynamicArtworkPaletteStyle`，仅种子来自封面时）：种子 == 回落蓝 #4285F4 → Monochrome；HCT chroma < 24 → Neutral；24 ≤ chroma < 48 → TonalSpot；chroma ≥ 48 → Vibrant。种子不来自封面时 DYNAMIC = TonalSpot（`shouldUseSystemDynamicColors` 也据此判定）。

可读性门（ColorSchemeLegibility.kt，常量 MIN_TEXT_CONTRAST = 4.0、MIN_CONTROL_CONTRAST = 2.5）：

- 前置：参与校验的 12 个角色必须全部不透明且分量有限；且 (surface 亮度 < onSurface 亮度) 必须与目标 isDark 一致。
- 文字对（≥ 4.0）：onSurface/surface、onBackground/background、onSurface/surfaceContainerHighest、onPrimary/primary、onPrimaryContainer/primaryContainer、onSecondaryContainer/secondaryContainer。
- 控件对（≥ 2.5）：onSurfaceVariant/surface、primary/surface。
- 回落链：生成方案不达标且种子 ≠ 默认种子 → 默认种子同风格重生成并打日志；系统动态方案不达标 → 回落生成方案（`orIfIllegible`）。

系统动态方案的 OEM 修正（SystemDynamicColorScheme.kt）：

- 三星 + API 34+：不用系统角色（注释：可能过期），改取 tonal palette 五色（system_accent1/2/3_500、system_neutral1/2_500）+ 系统对比度，用 MaterialKolor 以 primary 直填方式按 SPEC_2025 重新生成。
- 其他 OEM + API 34+：在 Compose dynamicLight/DarkColorScheme 基础上，逐个按资源名 `system_<role>_light/dark` 读系统角色覆盖（primary、on*、container 组、surface 组、outline、error 组等约 30 个角色，读不到的保留 Compose 值），surfaceTint 强制 = primary；覆盖后再过一遍可读性门，不过回落原 Compose 方案。
- API < 34：直接用 Compose 动态方案。

封面取种（CommonTheme.kt `selectArtworkSeedColor` + androidApp `PlayerColorExtractor.kt`）：

- shared 路：位图采样到 ≤128×128，过滤 alpha < 128 的像素，按精确 ARGB 建计数直方图，`Score.score(colors, fallback = #4285F4)` 取第 1 名；空图回落 DefaultThemeColor、无不透明像素回落 #4285F4。
- Android 播放器路：QuantizerCelebi 量化（PlayerColorExtractor，LRU 缓存 32 条调色板），产物供播放器渐变/着色使用。
- 封面亮度判定（`isArtworkBright`）：不透明像素的感知亮度 (R×299 + G×587 + B×114)/1000 平均 ≥ 160 判为亮封面。

纯黑变换（`ColorScheme.pureBlack()`）：surface、background、surfaceDim、surfaceBright、surfaceContainerLowest、surfaceContainerLow、surfaceContainer、surfaceContainerHigh、surfaceContainerHighest、surfaceVariant 共 10 个角色全部 = #000000，其余角色保留生成值。触发：ThemeMode.PURE_BLACK，或 AUTO 且 autoPureBlack = true（`Settings.isPureBlackTheme`）。

播放器渐变（`getGradientColors`，CommonTheme.kt）：输入强调色转 HSV → 站点1 (h, max(s, 0.7), 0.4)、站点2 ((h+30) mod 360, s 钳 0.4–0.6, 0.2)、站点3 ((h−30) mod 360, s 钳 0.3–0.5, 0.1)、站点4 纯黑。

手写兜底方案（shared `Theme.kt` 简单重载，非 Android 生效路径，仅备录）：浅 — primary #1B5E20 / onPrimary 白 / secondary #388E3C / background #F1F8E9 / onBackground #212121 / surface 白 / error #B00020；深 — primary #81C784 / onPrimary 黑 / secondary #A5D6A7 / background #101010 / onBackground #EFEFEF / surface #121212 / onSurface #EFEFEF / error #CF6679 / onError 黑。

主题模式枚举（SettingEnums.kt）：ThemeMode = LIGHT / DARK / AUTO（默认）/ PURE_BLACK。

## 3. 字阶（MetrolistTypography）

出处：`shared/.../ui/theme/Typography.kt`。字体族 = 按语言区域的系统字体（`localeAwareSystemFontFamily`）；字号/行高/字距同 M3 官方值，字重为项目自定（display/headline Bold、title SemiBold、label Medium）。

| 角色 | 字号 | 行高 | 字距 | 字重 |
|---|---|---|---|---|
| displayLarge | 57 | 64 | −0.25 | Bold |
| displayMedium | 45 | 52 | 0 | Bold |
| displaySmall | 36 | 44 | 0 | Bold |
| headlineLarge | 32 | 40 | 0 | Bold |
| headlineMedium | 28 | 36 | 0 | Bold |
| headlineSmall | 24 | 32 | 0 | Bold |
| titleLarge | 22 | 28 | 0 | SemiBold |
| titleMedium | 16 | 24 | 0.15 | SemiBold |
| titleSmall | 14 | 20 | 0.1 | SemiBold |
| bodyLarge | 16 | 24 | 0.5 | Normal |
| bodyMedium | 14 | 20 | 0.25 | Normal |
| bodySmall | 12 | 16 | 0.4 | Normal |
| labelLarge | 14 | 20 | 0.1 | Medium |
| labelMedium | 12 | 16 | 0.5 | Medium |
| labelSmall | 11 | 16 | 0.5 | Medium |

（单位 sp。）

字体选项（FontOption，Settings.kt / SettingEnums.kt）：SYSTEM（默认）/ INTER / GOOGLE_SANS / MAPLE_MONO / CUSTOM（用户导入字体文件；Android 另有 QuickFontManager 的快捷字体 id 通路，`getAppTypography` 把解析出的 FontFamily 覆写到全字阶）。

密度（AppearanceDensity.kt + DensityScale）：

| 项 | 值 |
|---|---|
| DensityScale 档位 | MASSIVE 2.00 / HUGE 1.75 / EXTRA_LARGE 1.50 / LARGE 1.25 / SLIGHTLY_LARGE 1.15 / NATIVE 1.00（默认）/ SLIGHTLY_COMPACT 0.85 / COMPACT 0.75 / VERY_COMPACT 0.65 / ULTRA_COMPACT 0.55 |
| 横屏放大 | 最小边 ≥840 → ×1.15；≥720 → ×1.10；≥600 → ×1.05（enableLandscapeScaling 时） |
| 小屏缩小 | scale = 可用宽 / 360（COMPACT_BASELINE_DP），钳制下限 0.85（MIN_SMALL_SCREEN_SCALE）、上限 1 |
| 文字补偿 | fontScale = 系统 fontScale / smallScreenScale；sp→dp 换算除以 smallScreenScale（布局缩、字不缩） |

## 4. 形状

出处：`shared/.../ui/theme/Shapes.kt`、`shared/.../ui/design/expressive/theme/ExpressiveMiniPlayerShape.kt`、`shared/.../ui/components/ThumbnailOverlays.kt`。

M3 槽位（MetrolistShapes，全 RoundedCornerShape）：

| 槽位 | 值 | MD3 官方默认（对照） |
|---|---|---|
| extraSmall | 16 dp | 4 |
| small | 20 dp | 8 |
| medium | 24 dp | 12 |
| large | 28 dp | 16 |
| extraLarge | 32 dp | 28 |

组件形状（ComponentShapes）：

| 令牌 | 值 |
|---|---|
| CardShape | 20 dp |
| BottomSheetShape | 顶部两角 32 dp |
| MenuExteriorShape | 28 dp |
| MenuGroupShape | 20 dp |
| MenuItemShape | 8 dp |
| SearchExteriorCornerRadius | 24 dp |
| SearchItemCornerRadius | 6 dp |

缩略图双档（`uiEnhanced(legacy, enhanced)`，Settings.uiEnhancements 默认 true = 增强档）：

| 令牌 | 旧档 | 增强档 |
|---|---|---|
| SmallThumbnailShape | 4 dp | 8 dp |
| ThumbnailShape | 6 dp | 12 dp |
| AlbumArtShape | 16 dp | 32 dp |
| gridCellShape（基值 ThumbnailCornerRadius = 4 dp） | 4 dp | 12 dp |
| gridCellInset | 1 dp | 4 dp |

Expressive 形状：

- `ExpressiveMiniPlayerShape`：自研平滑圆角（squircle 式），四角半径 + smoothnessPercent（默认 60，钳 0–1），用三次贝塞尔拼圆角（移植自第三方 "Expressive" 项目，文件头有注）。
- 当前歌曲封面：`MaterialShapes.Cookie9Sided.toPolygonShape()`；切换到当前歌曲时与原圆角之间用 graphics `Morph` 按 motionScheme.defaultSpatialSpec 进度变形。
- 同仓用到的其他 MaterialShapes：Cookie4Sided / Cookie6Sided / Cookie7Sided / Cookie12Sided / Clover8Leaf / Sunny / Puffy / Bun / SoftBurst / Circle（Morph 端点）。

分组菜单形状在 `ui/menu/GroupedMenuItemShapes.kt`、静态播放器按钮形状在 `ui/components/StaticPlayerButtonShapes.kt`，本次未逐项抄录（**未取到**）。

## 5. 间距与尺寸常量

出处：`shared/.../ui/theme/MdSpacing.kt`、`shared/.../constants/Dimensions.kt`、`shared/.../ui/navigation/FloatingNavigationBar.kt`。

间距阶梯（MdSpacing）：xxs 4 / xs 8 / sm 16 / md 24 / lg 32 / xl 48 dp。

| 令牌 | 值 | 令牌 | 值 |
|---|---|---|---|
| MiniPlayerHeight（Vintage） | 64 dp | ListItemHeight | 64 dp |
| ModernMiniPlayerHeight | 66 dp | ListThumbnailSize | 48 dp |
| ModernMiniPlayerHorizontalPadding | 12 dp | GridThumbnailHeight | 128 dp |
| ModernMiniPlayerBottomSpacing | 6 dp | SmallGridThumbnailHeight | 104 dp |
| QueuePeekHeight | 64 dp | GridTileSpacing | 6 dp |
| GridRowSpacing | 12 dp | GridScreenPadding | 16 dp |
| CarouselItemSize | 115 dp | CarouselItemSpacing | 5 dp |
| CarouselItemCornerRadius | 12 dp | SpeedDialTargetItemSize | 160 dp |
| GridCaptionSafeSpace | 8 dp | WideNavigationRailCollapsedWidth | 96 dp |
| WideNavigationRailExpandedWidth | 220 dp | ThumbnailCornerRadius（基值） | 4 dp |

网格列数（speedDialLayout）：目标项宽 = 160 × (缩略图高/128)，BIG 档最少 3 列、其余最少 4 列；行数按列数 ≥6 → 1 行、≥4 → 2 行、否则 3 行。SectionGridCells 最少 2 列。

浮动导航条（FloatingNavigationBar.kt）：条高 64 dp、CircleShape（全圆）、阴影 6 dp；条容器内边距 横 16 / 纵 8；条内 Row 横向内边距 8、项间距 4；普通项高 48 dp（全圆，横向内边距 16、图标后间距 8）；独立项（separateItem）为 64 dp 圆形。

## 6. 迷你播放器（三型）

出处：`shared/.../ui/components/MiniPlayer.kt`、`shared/.../ui/design/expressive/components/ExpressiveMiniPlayer.kt`、`shared/.../constants/Dimensions.kt`、`shared/.../settings/Settings.kt`（miniPlayerType 默认 EXPRESSIVE；枚举 MODERN / VINTAGE / EXPRESSIVE）。

| 参数 | VINTAGE | MODERN | EXPRESSIVE |
|---|---|---|---|
| 高 | 64 dp | 66 dp（且 ≥ 16sp+14sp 文字行 + 2 + 16 推导值） | 64 dp |
| 圆角 | 16 dp | 高/2（全胶囊） | 32 dp + 平滑 60% |
| 阴影 | （未在抽查行内出现，**未取到**） | 8 dp | 3 dp |
| 外边距 | 无（贴边，内容横向 padding 12） | 横 12 dp、底距 6 dp | 内容内边距 左 10 / 右 12 dp |
| 封面 | 38 dp 圆形（视频歌曲 6 dp 圆角矩形）；队列行变体 44 dp、圆角 4 dp | 48 dp，带进度环（环尺寸同封面，描边 3 dp，环轨 RoundRect 圆角 6 dp） | 44 dp；带进度环时封面 38 dp + 环 54 dp |
| 背景 | 方案色 | 封面模糊图（artworkBlur 24 dp） | 方案色 |
| 底部进度条 | 3 dp 高，贴底 | —（进度在环上） | —（进度在环上，可关：showExpressiveMiniPlayerProgress 默认 false） |
| 滑动切歌阈值 | 80 dp × 灵敏度系数 | 同左 | — |

Expressive 型补充：封面形状 = Cookie9Sided（expressiveMiniPlayerCookieArtwork 默认 true），可旋转（expressiveMiniPlayerShapeMotion 默认 true，旋转角由 rememberArtworkShapeRotation 驱动）；控制区高度 48 dp、按钮间距 8 dp、控制区最大宽受限（controlsMaxWidth，运行时量，**未取到**固定值）；上/下/播放/歌单/订阅/喜欢按钮各有独立显隐设置（默认：上/播放/下 = 显示，歌单/订阅/喜欢 = 隐藏）。

## 7. 全屏播放器与歌词页

出处：`shared/.../ui/player/PlayerLayout.kt`、`shared/.../ui/player/PlayerArtworkBackground.kt`、`shared/.../ui/player/PlayerProgressSlider.kt`、`shared/.../ui/components/lyrics/LyricsView.kt`、`Lines.kt`、`shared/.../settings/Settings.kt`。

全屏播放器布局（PlayerLayout.kt，portrait/landscape 共用逻辑）：

| 参数 | 值 |
|---|---|
| 主播放按钮 | 104 dp（紧凑高 < 720 dp 时 64 dp） |
| 主播放图标 | 84 dp（紧凑 48 dp） |
| 顶部按钮 | 48 dp |
| 连接按钮组（PlayerConnectedButtonGroup） | 高 48 dp（窄屏 40）、按钮宽 56（窄 48）、图标 24（窄 20） |
| 底部控制行 | 高 56 dp（紧凑 48）、触达 48（窄 40） |
| 横屏内边距 | 横 28 dp / 纵 20 dp（LandscapePlayerHorizontal/VerticalPadding） |
| 横屏区块间距 | 28 dp（紧凑 12 dp） |
| 内容最大宽 | 760 dp（歌词可见且非窄屏时 = drawerWidth，运行时量，**未取到**） |
| 内容横向内边距 | 窄屏 0 / 否则 32 dp |
| 竖屏最小高（MinPortraitPlayerHeight） | 420 dp |
| 平板 chrome 高 | 574 dp / 紧凑 460 dp |
| 标题区圆角小图 | 10 dp 圆角、纵向 padding 4 dp（PlayerLayout 内联值） |

播放器背景（PlayerArtworkBackground.kt）：

| 参数 | 值 |
|---|---|
| 封面模糊半径（播放器） | 150 dp |
| 封面模糊半径（歌词可见） | 180 dp |
| BlurredArtworkBackground scrim | α 0.3（pending 时 0.5） |
| 全屏模糊幕布 scrim（BLURRED_ARTWORK_SCRIM_ALPHA） | 0.12 |
| 视频遮罩黑层 | α 0.2（其中一路） |

进度条（PlayerProgressSlider.kt）：Compose M3 `Slider`（仓库 AGENTS.md 规约：默认播放器进度条必须用原生 Slider，只许经 `colors` 传播放器配色，禁止改 thumb/track 尺寸）；容器横向 padding 4 dp。

歌词页（LyricsView.kt / Lines.kt / Settings.kt）：

| 参数 | 值 |
|---|---|
| 歌词字号（lyricsTextSize 设置） | 默认 36 sp（× textSizeMultiplier，播放器内倍率默认 1.0） |
| 行距倍率（lyricsLineSpacing） | 默认 1.3（lineHeight = 字号 × 1.3） |
| 行间距（LYRICS_ITEM_GAP_DP） | 16 dp |
| 顶部渐隐（LYRICS_FADE_TOP_DP） | 130 dp |
| 底部渐隐（LYRICS_FADE_BOTTOM_DP） | 160 dp |
| 边缘渐进模糊最大半径（LYRICS_PROGRESSIVE_BLUR_MAX_DP） | 8 dp |
| 保活区基值（LYRICS_KEEP_ALIVE_ZONE_BASE_DP） | 350 dp |
| 非当前行文字 alpha | 0.55（Lines.kt） |
| 翻译行 alpha | 当前 0.7 / 非当前 0.5 |
| 次要文本（译者/罗马音等）alpha | 主色 × 0.7（secondaryTextColor）；行内次级色再 × 0.8 |
| 选中行高亮底 | primary α 0.2 |
| 歌词行淡入 | tween 250 ms（入）/ 200 ms（补齐） |

## 8. 动效

出处：`shared/.../ui/theme/ColorSchemeMotion.kt`、`CommonTheme.kt`、`androidApp/.../ui/theme/Theme.kt`。

- MotionScheme：`MotionScheme.expressive()`（MaterialExpressiveTheme 传入），全 App 统一。
- 配色过渡（animateColorScheme）：新旧 ColorScheme 全部约 50 个角色逐个 `lerp`，Animatable 0→1 由 `motionScheme.defaultEffectsSpec()` 驱动；MotionDurationScale = 0 或系统减少动态（rememberReducedMotion）时禁用动画、直接呈现目标方案。
- 形状 Morph（当前歌曲封面）：`defaultSpatialSpec()`；ReducedMotion 时 snap。
- 具体弹簧 stiffness/damping 数值在 material3 1.6.0-alpha02 库的 MotionScheme 实现内，仓库源码无自有常量（**未取到**，且不在仓库可取得范围）。

## 9. 依赖版本（gradle/libs.versions.toml 实测）

| 依赖 | 版本 |
|---|---|
| Kotlin | 2.5.0 |
| AGP | 9.5.3 |
| Compose Multiplatform（org.jetbrains.compose，shared/desktop） | 1.13.0 |
| AndroidX Compose animation/foundation/material-ripple/runtime/ui | 1.14.0-alpha02 |
| AndroidX material3（androidApp） | 1.6.0-alpha02 |
| JetBrains material3（shared commonMain 实际引用） | 1.13.0（composeMaterial3） |
| MaterialKolor（material-kolor-material3） | 6.1.0 |
| kotlinx-coroutines | 1.11.0 |
| kotlinx-serialization | 1.13.0 |

注：shared 模块经 JetBrains Compose 1.13.0 引用 material3 1.13.0，androidApp 另引 AndroidX material3 1.6.0-alpha02；两处版本并存是 KMP 工程的现状，照录不做调和。
