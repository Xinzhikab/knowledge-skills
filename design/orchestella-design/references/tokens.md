# Orchestella Studio 完整令牌表

> 全部数值逐项核自 Nyzeep/Orchestella-Studio 源码（2026-12-14，main 分支，commit 8c1313f）。括号内为出处文件，路径相对 `app/src/main/java/io/github/nyzeep/orchestella/`。
> 标注「未取得」的项在本次抽查范围内没有找到源码定义，不推算、不编造。

## 0. 两套目录的关系

| 目录 | 角色 |
|---|---|
| `ui/design/tokens/` | 数值单一数据源（UI-01）：OeShape、OeSpacing、OeType、OeMotion/OeEase、OeFonts |
| `ui/oe3/tokens/` | Oe3Shapes/Oe3Spacing/Oe3Typography/Oe3Motion 为转发别名（legacy entry point，数值不变）；Oe3Colors、Oe3Glass、Oe3Sizes 为 oe3 独有定义 |
| `ui/oe3/glass/`、`components/`、`icons/`、`theme/`、`motion/` | 玻璃实现、组件、图标、主题装配、动效系统 |
| `ui/design/components/` | 滑杆、对话框宿主、终端铬件、旧 View 样式桥 |
| `ui/theme/` | ThemeCatalog（42 预设）、ThemeStore、ThemeColors、AppTheme |
| `orchestella_flutter/` | Flutter 版（prism_ui 0.1.3），数值未取得，未纳入本表 |

## 1. 主题目录与默认

出处：`ui/theme/ThemeCatalog.kt`、`ui/theme/ThemeStore.kt`、`ui/theme/AppTheme.kt`。

| 项 | 值 |
|---|---|
| 预设总数 | 42（明暗成对，familyId 配对） |
| 默认 | 看板娘 family（mascot-light / mascot-dark）+ Mode.SYSTEM 跟随系统 |
| 模式 | SYSTEM / LIGHT / DARK（FIXED 为旧版兼容，无在售预设使用） |
| 系统动态取色 | 无（未见 dynamicColor/wallpaper 取色；壁纸仅作背景图 + 表面不透明度） |
| 自定义 | 自定义主题槽（custom / CustomThemeSlot 前缀）、自定义强调色、自定义文字色、壁纸背景、纯黑开关、卡片圆角偏好 8–24dp、玻璃强度档、字号缩放 85%–130%、正文字体 system/mono 二选 |
| 每预设色槽 | background、surface、surfaceTranslucent（E6 alpha）、primary、accent、text、textDim、glow、terminalBackground、terminalForeground、ansi[16] |

预设名单（id）：mascot-light/dark（看板娘 · 淡紫工控）、constructivist-workstation(-light)（构成主义工控 · 红）、constructivist-cobalt(-light)（钴蓝张力 · 蓝）、constructivist-amber(-light)（镉黄警示 · 黄）、moonshot-dark/light（暗面深空/昼面晨曦）、claude-dark/light（岩板碳黑/温暖浅沙）、absolutely(-light)、catppuccin / catppuccin-latte、everforest(-light)、github(-light)、gruvbox(-light)、linear(-light)、notion(-light)、one(-light)、proof(-light)、raycast(-light)、rose-pine / rose-pine-dawn、solarized(-light)、vercel(-light)、vscode-plus(-light)、xcode(-light)。

除旗舰外各预设完整色值未逐项收录（ThemeCatalog.kt 内逐行可查）。

### 旗舰：看板娘 · 淡紫工控（mascot family）

| 色槽 | mascot-light | mascot-dark |
|---|---|---|
| background | #FFFFFF | #0E0C12 |
| surface | #F6F4F8 | #1A1620 |
| surfaceTranslucent | #E6F6F4F8 | #E61A1620 |
| primary | #5B4B78 | #9B87C4 |
| accent | #675775 | #B9A6DC |
| text | #1A1720 | #EFEAF5 |
| textDim | #5A5266 | #A79FB5 |
| glow | #675775 | #B9A6DC |
| terminalBackground | #1C1A20 | #0B0910 |
| terminalForeground | #FDF1DB | #EFEAF5 |

亮版 ANSI 16（黑红绿黄蓝品青白 + 亮八色）：#38314A #CC7070 #839C7C #CDA870 #7B8FC2 #B47BBC #78A9B0 #D0C7D6 / #A89DA1 #DD9C94 #ACB99C #DDC194 #A7B0CA #CDA3C7 #A5C1BF #DFD5D8（注释称在 #1C1A20 终端底上逐色 ≥4.5:1，最低 5.02）。
暗版 ANSI 16：#2A2433 #D98A8E #8FBF9A #D9BC8A #8FA8D9 #C093D9 #8FC4C9 #D9D2E0 / #857B90 #E8A0A4 #A3CFAE #E8CFA0 #A3BDE8 #D0AEE8 #A3D6DA #F2EFF5。

亮主题通用 ANSI 兜底（lightAnsi 默认参数）：#24292F #CF222E #1A7F37 #9A6700 #0969DA #8250DF #1B7C83 #6E7781 / #57606A #A40E26 #116329 #633C01 #0550AE #6639BA #0E5C63 #24292F。

## 2. 颜色派生（Oe3Colors）

出处：`ui/oe3/tokens/Oe3Colors.kt`、`ui/theme/ThemeColors.kt`。

语义角色：background、surface、surfaceRaised、surfaceHigh、surfaceFloating、onSurface、onSurfaceVariant、divider、primary、primaryContainer、onPrimary、accent、error、onError、errorContainer、onErrorContainer。除 divider（14% alpha）外全不透明。

CIE L\* 色调阶梯步长：

| 参数 | 值 |
|---|---|
| 暗色页明度上限 DARK_PAGE_TONE_LIMIT | L\* ≤ 12 |
| 暗色卡片步长 DARK_CARD_TONE_STEP | +9 |
| 暗色控件步长 DARK_CONTROL_TONE_STEP | +6（raised = 卡+6，high = 卡+12，floating = raised） |
| 亮色页步长 LIGHT_PAGE_TONE_STEP | 页 = surface −4 |
| 亮色控件步长 LIGHT_CONTROL_TONE_STEP | raised = surface −4，high = surface −8 |
| 亮色坞步长 LIGHT_DOCK_TONE_STEP | floating = surface −3 |
| 自定义槽 | 页/卡用作者原色，raised/high 按 ±6（暗）/∓4（亮）阶梯，越界反向 |
| primaryContainer 混色 | surface → primary 混 22%（暗）/ 14%（亮） |
| divider alpha | 36/255 ≈ 14%，色 = onSurface |
| 导航选中 pill（暗） | background → primary 混 14%，且明度 ≤ floating −4；亮色直接用 surfaceHigh |
| error | 暗 #FFB4AB / 亮 #BA1A1A（M3 基线） |
| errorContainer / onErrorContainer | 暗 #8C1D18 / #F9DEDC；亮 #F9DEDC / #410E0B |

纯黑覆盖（仅暗色 + pureBlack 开）：background #000000、surface #0B0B0C、surfaceRaised #131315、surfaceHigh #1C1C1F、surfaceFloating #1A1A1C。

可读性门（ThemeColors.readable）：文字色对最低对比面（目录预设取 surfaceHigh、自定义取 surface）校验对比 ≥4.5，不达标向黑/白端混色二分修正；onColor 按实测对比在纯黑/纯白间选。禁用态约 4:1（注释值）。

withTone 实现：按目标 L\* 反推相对亮度，向黑/白端二分混色 12 次取最接近者（保色相方向、非 HCT）。

## 3. 字阶与字体

出处：`ui/design/tokens/Type.kt`、`ui/design/tokens/OeFonts.kt`、NOTICE-jetbrains-mono.md。

| 角色 | 字号 sp | 行高 sp | 字重 | 字体 |
|---|---|---|---|---|
| Brand | 24 | 30 | SemiBold | 正文族 |
| PageTitle | 30 | 36 | SemiBold | 正文族 |
| Section | 17 | 22 | Medium | 正文族 |
| Body | 14 | 20 | Normal | 正文族 |
| BodyStrong | 14 | 20 | SemiBold | 正文族 |
| Caption | 12 | 16 | Normal | 正文族 |
| NavLabel | 10 | 14.5 | Medium | 正文族 |
| Mono | 13 | 18 | Normal | JetBrains Mono NL |
| Meta | 13 | 18 | Normal | 正文族 |

- 正文字体：默认 FontFamily.Default（系统），Theme Studio 可切等宽（system/mono）；Mono 角色恒等宽。
- JetBrains Mono NL v2.304（SIL OFL-1.1），4 个静态字重 TTF（Regular/Italic/Bold/BoldItalic），无连字、advance 600 units/em。
- 字距 letterSpacing：未取得（源码未定义）。
- 字号缩放：应用内 0.85–1.30，乘系统 fontScale，只施加一次（改 LocalDensity.fontScale）；系统因子不削减。
- M3 Typography 桥接：displaySmall=Brand、headlineMedium=PageTitle、titleMedium=Section、titleSmall=BodyStrong、bodyLarge/bodyMedium=Body、bodySmall/labelMedium=Caption、labelSmall=NavLabel。

## 4. 圆角与间距

出处：`ui/design/tokens/Shape.kt`、`ui/design/tokens/Spacing.kt`、`ui/oe3/tokens/Oe3Sizes.kt`。

圆角阶梯（dp）：xs 8 / sm 12 / md 16 / lg 20 / xl 24 / alert 32；groupedOuter = xl、groupedInner = 0；pill = RoundedCornerShape(50%)。内嵌圆角 = 外圆角 − 内缩（下限 0）。卡片默认 xl，可被用户偏好 8–24 覆盖。

间距（dp）：xxs 4 / xs 8 / sm 12 / md 16 / lg 20 / xl 24 / xxl 32；pageInset 20、contentBottom 83、cardPadding 20、rowHeight 56、rowHorizontal 16、iconTextGap 16、sectionTop 24、sectionBottom 8、gridGap 8。

组件尺寸（dp）：

| 项 | 值 |
|---|---|
| topBar | 72 |
| navBar 高 / 侧边距 / 底边距 / 内边距 | 62 / 21 / 21 / 4 |
| navPill 高 / 横向溢出 | 54 / 总 8（每侧 4） |
| navIcon / 图标-标签距 | 24 / 2 |
| icon | 24 |
| minTouchTarget | 48（WCAG 2.5.5） |
| interactiveVisual（按钮视觉高） | 44 |
| sectionActionVisual | 36（触控仍 48） |
| button / chip | 48 / 32 |
| cardMinWidth | 64 |
| divider 粗 / 左缩进 / 右缩进 | 0.75 / 56 / 14 |
| navBottomInset | max(21, 系统底栏 + 8) |

## 5. 玻璃材质

出处：`ui/oe3/tokens/Oe3Glass.kt`、`ui/oe3/glass/GlassStyle.kt`、`ui/oe3/glass/Oe3GlassSurface.kt`。

原则：玻璃只许悬浮铬件（floating chrome）；材质角色 ContentPlane / ControlChrome / EmphasizedOverlay 与用户强度档正交。

| 档 | tint | tintAlpha | blurRadius | fallback |
|---|---|---|---|---|
| None | surfaceFloating | 1.0 | 0dp | 同 tint |
| Standard | surfaceFloating | 0.72 | 16dp | 96% alpha（245/255） |
| Ultra | surfaceFloating | 0.55 | 28dp | 96% alpha |

装饰参数：rimWidth 1.25dp；rim 高光渐变高 1dp、峰值 alpha 0.28（L0）；rim 高光 alpha 暗 0.26 / 亮 0.64，rim 阴影 alpha 暗 0.18 / 亮 0.10；噪点 alpha 峰值 0.02，96×96 确定性黑白纹理平铺；折射带宽 12dp、位移 3dp、高光增益 0.42（AGSL 边缘折射，API 33+，失败回落 L1 模糊）；滚动边缘模糊 12dp；scrim 高 24dp、顶部 alpha 0.7；surfaceAlpha 0.96。
饱和度提升参数：未取得。

## 6. 动效

出处：`ui/design/tokens/Motion.kt`、`ui/oe3/tokens/Oe3Motion.kt`。

时长（ms）：micro 120 / short 200 / medium 320 / long 480；navSelection 400、press 250、pageFade 220、pageSlide 300、cardEnter 300、dialog 250、themeTween 300、previewDockSwitch 180、pagePush 300、pageFadeExit 90 / pageFadeEnter 210 / 间隔 110（fade-through 总 320）、editWiggle 周期 3600（旋转 0.7°、位移 1.25dp、相位步 600）、editReorderSettle 260、glowCycle 4000（滑杆辉光扫掠）。

弹簧：

| 弹簧 | 阻尼 | 刚度 |
|---|---|---|
| Press | 0.85 | StiffnessMedium |
| Pill（导航选中） | 0.85 | StiffnessMediumLow |
| LensTravel | 0.85 | 未取得具体值（LENS_TRAVEL_STIFFNESS 常量未抽） |
| Settle（效果类） | 1.0 | StiffnessMediumLow |
| Expressive / SheetSettle / HeroMorph | 0.9 | 700 |
| PagePush | 0.9 | 700，初速因子 6；下层缩放 0.92、压暗 0.10、视差 −0.12 |

曲线（CubicBezier）：standard (0.2, 0, 0, 1)、decelerate (0, 0, 0, 1)、easeInOut (0.4, 0, 0.2, 1)、easeOutCubic (0.215, 0.61, 0.355, 1)、emphasizedDecelerate (0.05, 0.7, 0.1, 1)、standardAccelerate (0.3, 0, 1, 1)、emphasizedAccelerate (0.3, 0, 0.8, 0.15)。

按压与入场：控件按压缩放 0.95、导航 pill 0.96、滑杆 thumb 0.92、卡片 0.985 + 10% 墨罩（首帧罩 0.85 即时反馈）；卡片入场缩放 0.96 起；对话框入场缩放 0.88 / alpha 0.5 起；导航 pill 滑动横向拉伸 ≤1.04。
减少动态效果：全部时长 0、导航/推入弹簧撤除（null）、卡片入场缩放 1.0、编辑抖动停。

## 7. 组件规格

出处：`ui/oe3/components/`、`ui/shell/nav/Oe3NavBar.kt`、`ui/oe3/icons/Oe3IconStyle.kt`。

- 卡片 Oe3Card：单色调面（surface）、圆角默认 xl 24（用户偏好 8–24 可覆盖）、无描边无阴影、内边距 20；标题在卡内首行；按压墨罩 + 0.985 缩放；可点卡单一无障碍节点。
- 分组列表 OeListGroup：xl 外框裁切、行方角、行高 56、分割线 0.75 左缩进 56 右 14。
- Chip Oe3Chip：sm 12 圆角；选中 primaryContainer/primary，未选 surfaceHigh/onSurfaceVariant；高 32。
- 按钮 Oe3Button：视觉高 44（触控 48），按压缩放 0.95，带 sheen 高光（纯黑/减少动态时关）；对话框按钮用 Compact 尺寸。
- 悬浮导航 Oe3NavBar：胶囊坞高 62、侧/底边距 21、内边距 4、玻璃材质（surfaceFloating tint）；选中 pill 54 高、每侧溢出 4、暗色下沉填充（见 §2）、弹簧滑动 + 拉伸 ≤1.04、按压缩放 0.96；图标 24 + NavLabel 10sp，距 2；坞下有手绘软影（参数未抽）。
- 玻璃页签 Oe3GlassTabs、行 Oe3Rows、反馈 Oe3Feedback、返回钮 Oe3BackButton、运行时徽标 Oe3RuntimeIdentityBadge：细节未逐项抽，遵循上述令牌。
- 图标：24dp 网格、viewport 24、线宽 1.75、Round cap/join、单色 tint、无自有颜色；发行版品牌图标为 simple-icons 16.38.0 填充路径（同网格同 tint，逐图标许可见 NOTICE-icons.md）。
- 滑杆 OeSlider（design/components）：辉光扫掠周期 4000ms、thumb 按压缩放 0.92；轨道/辉光几何细节未抽。

## 8. 终端视觉

出处：`DraculaPalette.java`、`ui/design/components/TerminalChrome.kt`、`ui/screens/theme/TerminalPalette.kt`。

- 终端面独立于页面：terminalBackground / terminalForeground 随主题，亮主题终端仍为深色面。
- Dracula 兜底色板：background #282A36、foreground #F8F8F2、selection #44475A、comment #6272A4；ANSI 16：#21222C #FF5555 #50FA7B #F1FA8C #BD93F9 #FF79C6 #8BE9FD #F8F8F2 / #6272A4 #FF6E6E #69FF94 #FFFFA5 #D6ACFF #FF92DF #A4FFFF #FFFFFF；辉光三色紫 #BD93F9 / 青 #8BE9FD / 粉 #FF79C6。
- 主题覆盖：选中预设后 ANSI 16 + 前景/背景整体替换 Dracula（setPaletteOverride）。
- 256 色：16–231 为 6×6×6 色立方（步阶 0/95/135/175/215/255），232–255 灰阶（8 + n×10）。
- 粗体默认色向终端背景柔化 25%（softenForeground）。
- 字体 JetBrains Mono NL（见 §3）；终端字号/行高/光标样式：未取得。

## 9. 未取得项汇总

Flutter 侧（prism_ui 0.1.3）令牌；玻璃饱和度参数；letterSpacing；导航坞软影参数；LensTravel 刚度具体值；滑杆轨道几何；终端字号/光标规格；42 预设中非旗舰预设的完整色值；Oe3GlassTabs/Oe3Rows/Oe3Feedback 等组件的内部数值细节。
