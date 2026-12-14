# FlClash / prism_ui 设计令牌全表

数值核对于 2026-12-14。出处缩写：`FC/` = FlClash 仓库（main `3a20990`，版本 0.9.5），`PU/` = prism_ui 子模块（锁定提交 `cae9a43`，版本 0.1.3）。长度单位 dp，字号为逻辑像素（1pt=1dp）。未取得项在文末单列，不推算。

## 1. 颜色

### 1.1 种子色（FC/lib/common/constant.dart、FC/lib/models/config.dart）

| 项 | 值 |
|---|---|
| 默认种子 `defaultPrimaryColor` | `#007AFF`（iOS 系统蓝，注释：iOS 27 系统色但用旧版更深的蓝） |
| 预设 8 色（macOS 强调色顺序） | `#007AFF` 蓝、`#CB30E0` 紫、`#FF2D55` 粉、`#FF383C` 红、`#FF8D28` 橙、`#FFCC00` 黄、`#34C759` 绿、`#8E8E93` 灰 |
| 跟随系统 | primaryColor=null 时用系统动态种子（Android 壁纸 light/dark 双种子、桌面强调色，自研 dynamic_color 插件；取不到回落 `#007AFF`）— FC/lib/bootstrap.dart、FC/lib/providers/state/theme.dart |
| 主题模式 | system（默认）/ light / dark |
| pureBlack | 默认关 |
| sidebarBlur（桌面窗口模糊） | 默认关，原生实现参数未取得 |
| liquidGlass | none（默认）/ standard / ultra |

### 1.2 ColorStyle 生成规则（PU/lib/color.dart `seededColorScheme`）

| 风格 | HCT 变体 | primary 处理 | 中性色 |
|---|---|---|---|
| vivid（FlClash 默认） | Content | 种子原色，tone 钳制 35–60；暗色 tone+3 后钳制 50–75 | 色度上限 3.0（浅色 surface/surfaceBright 1.5） |
| tinted | Content | 同 vivid | 带种子色相，色度 = min(种子色度/6, 10) |
| soft（prism_ui 库默认） | TonalSpot | 算法生成 | 色度上限 3.0 / 1.5 |
| monochrome | Monochrome | 算法生成 | 灰阶 |

onPrimary：primary tone ≤60 用白，否则取同色板 tone 10。

### 1.3 生成常量（PU/lib/color.dart）

| 常量 | 值 | 作用 |
|---|---|---|
| `_surfaceChroma` | 3.0 | 中性表面色度上限 |
| `_paperChroma` | 1.5 | 浅色 surface/surfaceBright 色度上限 |
| `_primaryContainerChroma` | 48 | primaryContainer 色度上限（tone 浅 90 / 深 30，on 色反之） |
| `_statusContainerChroma` | 16 | success/warning 容器色度上限 |
| `_darkOnSurfaceTone` | 97 | 暗色 onSurface tone |
| `_darkCardTone` | 15 | 暗色 surfaceContainer tone |
| `_darkBlockTone` | 21 | 暗色 surfaceContainerHigh tone |
| `_darkInsetTone` | 27 | 暗色 surfaceContainerHighest tone |
| outlineVariant 色度 | 4 | — |
| `_tintDivisor` / `_maxTintChroma` | 6 / 10 | tinted 中性色度 |
| accent tone 钳制 | 浅 35–60；深 +3 后 50–75 | vivid/tinted primary |

其余角色（secondary/tertiary/error/outline/inverse 等）取 HCT DynamicScheme 对应变体的 MaterialDynamicColors 标准值。

### 1.4 状态色与特殊色（PU/lib/color.dart）

| 角色 | 种子/值 | tone（浅/深） |
|---|---|---|
| success | `#4CAF50` | 40 / 80（onSuccess 100 / 20） |
| successContainer | 同上色度≤16 | 90 / 30（on 30 / 90） |
| warning | `#FF9800` | 40 / 80（on 100 / 20） |
| warningContainer | 同上色度≤16 | 90 / 30（on 30 / 90） |
| destructive | iOS systemRed | 浅 `#FF383C` / 深 `#FF4245` |
| modalScrim = alertScrim | scrim α | 浅 0.2 / 深 0.48 |
| 延迟色（FC/lib/ui/delay_color.dart） | <0 error；<600ms success；≥600ms warning | — |
| 流量图 series2（FC dashboard/style.dart） | primary α0.45 与卡片色 alphaBlend | — |

### 1.5 纯黑与 elevated（PU/lib/color.dart、PU/lib/surface.dart）

- pureBlack（仅暗色）：surface / surfaceDim / surfaceContainerLowest = `#000000`；surfaceContainerLow / Container / High / Highest / surfaceBright 按原 surface 的 tone 差整体下移（`shiftTone(-surface.tone)`），保持层级差。
- elevated（暗色 sheet 用）：surface := surfaceContainer，容器各档上移一档，surfaceContainerHighest 再按与 High 的 tone 差上抬；浅色不变。FlClash 仅给 darkTheme 传 elevatedColorScheme。

### 1.6 表面层级 SurfaceLevel（PU/lib/surface.dart）

| 档位 | 浅色 | 深色 |
|---|---|---|
| page | surfaceContainer | surface |
| card | surfaceBright | surfaceContainer |
| block | surfaceContainer | surfaceContainerHigh |
| inset | surfaceContainerHighest | surfaceContainerHighest |
| floating（浮动面） | card | block |
| chromeSurface | surfaceContainerHighest | surfaceContainerLow |

焦点环：primary 色 2dp，standsOff 时外扩 1dp 间隙。

### 1.7 不透明度阶梯（PU/lib/color.dart ColorExtension）

opacity80 / 60 / 50 / 38 / 30 / 15 / 12 / 10 / 0（alpha 同名数值）。

## 2. 液态玻璃（PU/lib/liquid_glass.dart、PU/shaders/liquid_glass.frag）

实现：自定义 fragment shader + 背景捕获；非 BackdropFilter。standard 档降级：去掉色散，haze>0 时合并为单一 blur=hazeBlur。ultra 为完整效果。玻璃出现动画 `scale(t)`：tint α、contrast、blur、haze、refraction、saturation（1→目标）、brightness、rim、endShade、dispersion、rimBlur、hairline 随 t 缩放，bevel/rimWidth/hazeBlur 不变（弯折成形而非淡入）。

### 2.1 LiquidGlassStyle 参数与默认值

| 参数 | 默认 | 语义 |
|---|---|---|
| tint | 必填 | 玻璃染色（带 alpha） |
| contrast | 0 | 背景与 tint 明暗差大时 tint 自动增厚（负值反向） |
| blur | 2.5 | 主模糊 sigma（dp） |
| haze | 0 | 背景经 hazeBlur 的份额 |
| hazeBlur | 0 | 第二层模糊 sigma |
| refraction | 60 | 折射深度（负 = 凸透镜向外弯） |
| bevel | 20 | 斜面宽度 |
| saturation | 1.5 | 背景饱和度倍率 |
| brightness | 1 | 背景亮度倍率 |
| rim | 0.6 | 边缘高光强度 |
| rimWidth | 1.3 | 高光宽度 |
| rimTail | 0 | 高光尾巴份额（shader kRimTail=4.5dp） |
| rimFocus | 0 | 0=Tab 栏式两端变暗，1=控件式 |
| rimAdded | 0 | 高光以加光而非 screen 的份额 |
| endShade | 0 | 透镜圆端变暗（shader kEndShade=3.0） |
| dispersion | 0 | 色散：RGB 通道沿边缘分离距离 dp |
| rimBlur | 0 | 边缘附加模糊 |
| hairline | 0 | 边缘发丝线强度（线宽 kLine=0.67dp） |
| hairlineSide | null（=hairline） | 侧边发丝线强度 |

shader 常量：kLine 0.67、kLineCap 0.298、kCornerGap 0.03、kPartReach 10、kPartHold 7、kRimTail 4.5、kSteadyFrost 8、kFrostReach ≈2.078。辉光：入 120ms / 出 360ms，扩散 3dp。暗色玻璃 tint 基色 = surfaceContainer tone+7（`_darkGlassTintOverCard`）；banner 暗色 tint = surfaceContainer tone+18 α0.42，自定义 fill α0.8。glassFillOf（无玻璃时的填充）：深色白 α0.13 / 浅色黑 α0.13。

### 2.2 九种预设全参数（未列 = 默认值）

**regular**（常规玻璃：顶栏按钮等）
- 浅：tint `#FDFDFD` α0.54（0x8A）、contrast 0.4、saturation 2.08、rim 0.28、rimWidth 1.2、rimTail 0.17、rimFocus 1、rimAdded 0.38、hairline 0.25、hairlineSide 0.75
- 深：tint 卡片色+7 α0.62、contrast −0.4、saturation 2.84、rim 0.28、rimWidth 1.2、rimTail 0.17、rimFocus 1、rimAdded 0.38、hairlineSide 0.75

**pill**（导航 Dock 胶囊）
- 浅：tint `#F4F4F4` α0.58（0x93）、contrast 0.4、blur 0、haze 0.72、hazeBlur 15.6、saturation 2.1、hairline 0.35
- 深：tint 卡片色+7 α0.48、contrast −0.4、blur 0、haze 0.72、hazeBlur 15.6、saturation 1.925、rim 0.35

**banner**（iOS 27 通知横幅）：blur 0、haze 0.72、hazeBlur 15.6、saturation 浅 2.1 / 深 1.925、rim 组同 regular；tint 浅 `#F9F9F9` α0.53（0x86）、深 surfaceContainer tone+18 α0.42；自定义 fill α0.8。

**menu**（菜单/弹窗卡，更厚；rim 另走 LiquidGlassRim）
- 浅：tint surfaceBright α0.55、blur 12、saturation 2、brightness 1.1、rim 0
- 深：tint 卡片色+7 α0.63、contrast −0.53、blur 12、saturation 1.75、brightness 1.8、rim 0

**editMenu**（iOS 27 编辑菜单，更清透）
- 浅：tint `#FFFFFF` α0.52（0x85）、blur 0、haze 0.71、hazeBlur 15.6、saturation 1.97、brightness 0.98、rim 0.28、rimWidth 1.2、rimTail 0.17、rimFocus 1、rimAdded 0.38、hairline 0.25、hairlineSide 0.75
- 深：tint `#454545` α0.52（0x85）、contrast −0.33、blur 0、haze 0.71、hazeBlur 15.6、saturation 1.8、brightness 1.55、rim 组同浅、hairlineSide 0.75

**alert** = menu + blur 16。

**tinted**（彩色玻璃）：tint 指定色 α0.82、saturation 1.2、rim 深 0.14 / 浅 0.2、rimWidth 1.2、rimTail 0.17、rimFocus 1、rimAdded 0.38、hairline 深 0 / 浅 0.34、hairlineSide 深 0.73 / 浅 0.5。

**lens**（选中透镜本体）：tint 透明、blur 0、refraction −4.3、bevel 5.5、saturation 1、brightness 深 1.33 / 浅 1、rim 深 0.3 / 浅 0.6、rimWidth 1.1、endShade 0.045、dispersion 6.5、rimBlur 1.5、hairline 0.42。

**lensContent**（透镜下内容折射层）：tint 透明、blur 0、refraction 14、bevel 11.2、saturation 1、brightness 深 1.33 / 浅 1、rim 0、dispersion 3.6、rimBlur 2.5。

### 2.3 LiquidGlassRim（菜单/alert 边缘光，PU/lib/liquid_glass.dart）

| 预设 | side | corner | flat | shine |
|---|---|---|---|---|
| alert 深 | 0.75 | 0.1 | 0.03 | 0.22 |
| alert 浅 | 0.35 | 0.22 | 0.12 | 0.16 |
| menu 深 | 0.27 | 0.1 | 0.02 | 0.22 |
| menu 浅 | 0.25 | 0.15 | 0.09 | 0.16 |

### 2.4 阴影

| 场景 | 值（出处） |
|---|---|
| 菜单/alert menuShadows | 单层 shadow α0.118（深色 ×1.5）、blur 29、offset y8（PU liquid_glass.dart） |
| Dock dockShadows | α0.08 blur24 y8 + α0.04 blur3 y1，深色强度 ×3（PU navigation_dock.dart） |
| 透镜 _lensShadows | α0.055×lift（深色 ×3）、blur 5、y8 |
| 仪表盘卡 e1 浅 | 黑 α0x0D y0.5 cssBlur1；α0x0A y2 cssBlur6；α0x17 y12 cssBlur32 spread−6 |
| 仪表盘卡 e1 深 | α0x80 y1 cssBlur2；α0x8C y10 cssBlur28 spread−6 |
| 仪表盘卡 e2 浅 | α0x0F y1 cssBlur3；α0x14 y10 cssBlur24；α0x38 y32 cssBlur64 spread−12 |
| 仪表盘卡 e2 深 | α0x80 y2 cssBlur6；α0xB3 y32 cssBlur64 spread−12 |

仪表盘阴影为 CSS 值换算：Flutter blurRadius = (cssBlur/2 − 0.5)/0.57735（cssBlur≤1 时 0）（FC dashboard/style.dart）。

## 3. 字阶（PU/lib/typography.dart）

iOS Dynamic Type 默认档 + display/pageTitle 自创两档。字距 0。常规 w400、强调 w600（下表注 w700 者强调为 w700；headline 常态 w600）。

| 角色 | 字号/行高 | 备注 |
|---|---|---|
| display | 40/44 | 强调 w700，仪表盘大数字 |
| largeTitle | 34/41 | 强调 w700 |
| title1 | 28/34 | 强调 w700 |
| pageTitle | 24/30 | 常态 w600、强调 w700，顶栏标题 |
| title2 | 22/28 | 强调 w700 |
| title3 | 20/25 | — |
| headline | 17/22 | 常态 w600 |
| body | 17/22 | — |
| callout | 16/21 | — |
| subheadline | 15/20 | — |
| footnote | 13/18 | — |
| caption1 | 12/16 | — |
| caption2 | 11/13 | — |

字体：默认系统字体（可切换系统字体族，FC theme 设置）；等宽内置 JetBrains Mono；emoji 内置 Twemoji（FC/lib/ui/fonts.dart）。文字缩放 0.8–1.4（FC/lib/common/constant.dart）。

## 4. 形状（PU/lib/shape.dart、FC dashboard/style.dart）

全局形状 `RoundedSuperellipseBorder`（超椭圆/squircle）。

| 阶梯 AppCorner | 值 |
|---|---|
| xs / sm / md / lg / xl / xxl | 4 / 8 / 16 / 20 / 24 / 28 |
| listGroup（分组列表区块） | 26 |
| alert | 34 |
| full（胶囊） | 1000 |
| 输入框 | md 16 |

仪表盘专用（DashboardCorner，超出阶梯）：卡片桌面 32 / 移动 34；block 20 / 移动 22；tab 16；tableHeader 12；badge 14。AppCorner.fit：按最短边/3 向下取阶梯档。

## 5. 组件尺寸

### 5.1 导航 Dock（PU/lib/navigation_dock.dart）

| 项 | 值 |
|---|---|
| 条高 / 内边距 / 距屏边 | 62 / 4 / 21 |
| 图标 / 标签字号行高 / 图标-标签距 | 28 / 10·12 / 1 |
| 单项最大宽 / 最小格 | 86 / 54 |
| 按压膨胀 | 1/8，上限 16 |
| 透镜生长 / 放大 | 8 / 0.16 |
| 果冻形变 | stretch 0.2、squash 0.15、aspect 1.4、speed 3、brake 25 |
| 玻璃样式 | pill；选中透镜 lens + lensContent |
| 辉光 | reach 28、growth 3、peak α0.06、wash 0.7 |

### 5.2 开关（PU/lib/switch.dart）

轨道 52×32、thumb 24、按压拉伸 34×22、玻璃透镜态 thumb 40（heldStretch 10,−2）、轨道两侧留白 4；切换 300ms、按压 150ms、tap 抬升 200ms。玻璃开启时抬起的 thumb 变透明透镜（alpha 随 lift 降到 0），关闭时 thumb 向白色 lerp。

### 5.3 仪表盘卡片（FC dashboard/widgets/card.dart、style.dart）

内边距：标准 横22/纵20、紧凑 20/16、移动 20/18。底色 SurfaceLevel.card，阴影 e1。流量采样长度 30（trafficSampleLength）。

## 6. 动效（PU/lib/motion.dart、navigation_dock.dart、page_transition.dart）

| 场景 | 参数 |
|---|---|
| dropletSpring（液滴） | mass 1、stiffness 165、dampingRatio 0.8 |
| Dock track | duration 120ms（withDurationAndBounce） |
| Dock press | stiffness 311、ratio 0.593 |
| Dock follow | stiffness 1024、ratio 0.9 |
| Dock lift | 250ms |
| Dock travel | 400ms、bounce 0.15 |
| Dock jelly | stiffness 100、ratio 0.4 |
| Dock settle | 500ms、bounce 0.32 |
| Dock hover | 260ms、bounce 0.18 |
| Dock fade / glowIn / glowOut | 200 / 100 / 500ms |
| 玻璃辉光 | 入 120ms / 出 360ms |
| 页面转场 | 300ms |
| Tab 淡入淡出 | 220ms easeInOut |
| 主题切换 | 整套 ColorScheme 交叉淡化（ThemeCrossFade） |

## 7. 未取得

- prism_ui `.agents/` 设计文档（surfaces.md、architecture.md 等，源码注释引用）不在公开仓库，决策原文未取得。
- liquid_glass.frag 591 行光学模型（斜面剖面、辉光分布、shine 带）只取了常量与 uniform 语义，未逐行蒸馏。
- 流量图曲线绘制参数（线宽、填充渐变、平滑方式）未逐项提取；仅 series2 配色与采样长度 30 已取。
- sidebarBlur 桌面窗口 vibrancy 原生参数未取得。
- 搜索框玻璃（FC scaffold_search.dart 的 BackdropFilter sigma）未纳入——属 FlClash 业务层非设计系统预设。
