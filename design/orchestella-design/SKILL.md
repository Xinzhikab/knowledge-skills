---
name: orchestella-design
description: |
  Orchestella Studio（Nyzeep/Orchestella-Studio，安卓免 Root Linux 运行环境，Kotlin/Java + Jetpack Compose，GPL-3.0）UI 设计语言蒸馏：当需要给工具/终端/虚拟机类 App 套用「手写主题目录 + CIE L* 色调阶梯 + 浮动铬件液态玻璃」设计、做多套明暗成对的开发者主题（含终端 ANSI 16 色联动）、纯黑模式、分组列表大圆角卡片、悬浮胶囊导航，或复刻其终端界面配色（Dracula 兜底 + 主题覆盖）时使用。包含真实源码提取的设计令牌（旗舰看板娘淡紫工控明暗对、42 个主题预设、色调阶梯步长、字阶、圆角阶梯、间距、玻璃三档参数、弹簧动效、组件尺寸、图标线宽）、oe3 与 design/tokens 两套的关系、向 Compose / Flutter 映射的套用指南。只做设计规范，不含虚拟机/终端功能。数值均来自源码逐项核对；未取到的明确标注缺失、绝不推算。
metadata:
  source.repo: Nyzeep/Orchestella-Studio
  source.license: GPL-3.0
  distilled: 2026-12-14
---

# Orchestella Studio 设计系统 — 设计规范

## 概述

Orchestella Studio 是安卓免 Root 跑 Linux 的移动工作站，UI 是手写设计系统，不走 Material You 动态取色、也不用种子色生成：**42 个手写主题预设**（明暗成对成 family），每个预设自带 UI 色板 + 终端 ANSI 16 色，切换主题时终端配色跟着换。设计语言拆三层：

1. **配色层**：预设只存 8 个色槽（background / surface / surfaceTranslucent / primary / accent / text / textDim / glow）+ 终端底色/前景 + ANSI 16 色；运行时由 `Oe3Colors` 用 **CIE L\* 感知明度阶梯**派生五档表面（background → surface → surfaceRaised → surfaceHigh，另有 surfaceFloating 专供悬浮导航），文字色过 **4.5:1 可读性门**（`ThemeColors.readable`）自动修正。结构层级靠色调阶梯，**不用描边、不用阴影**（卡片注释明说 no outline and no depth effect）。
2. **材质层**：液态玻璃**只许用在悬浮铬件**（底部悬浮导航坞、顶栏、弹层、玻璃页签），内容平面永远是实色色调面。玻璃三档 None / Standard / Ultra，带 AGSL 边缘折射（API 33+）、噪点纹理、顶部高光 rim，低版本回落近实色。
3. **表现层**：大圆角阶梯（8/12/16/20/24 + 对话框 32）、分组列表「外框圆角、行内方角」、悬浮胶囊导航（选中 pill 弹簧滑动 + 拉伸形变）、按压缩放 0.95–0.985 的弹簧反馈、编辑模式抖动。终端是独立视觉域：JetBrains Mono NL 等宽、Dracula 兜底色板、主题覆盖 ANSI。

数值核对于 2026-12-14 的 main 分支（commit 8c1313f）。许可证 GPL-3.0。仓库另有 `orchestella_flutter/`（Flutter + prism_ui 0.1.3 液态玻璃组件包），与原生 Compose 版并行；本 skill 提取的是原生 `app/` 侧设计系统，Flutter 侧数值未取得、未纳入。

## oe3 与 design/ 两套的关系

不是新旧两套并行，而是**同一次重构（UI-01）的分工**：

- `ui/design/tokens/` 是**数值单一数据源**：圆角（OeShape）、间距（OeSpacing）、字阶（OeType）、动效（OeMotion/OeEase）、字体（OeFonts）全在这里定义。
- `ui/oe3/` 是**组件与材质实现层**：oe3/tokens 里同名对象（Oe3Shapes / Oe3Spacing / Oe3Typography / Oe3Motion）只是转发别名，注释明说 legacy entry point、数值不变；oe3 独有的是颜色派生（Oe3Colors）、玻璃（Oe3Glass + glass/）、组件（components/）、图标（icons/）、主题装配（theme/Oe3Theme）。
- `ui/design/components/` 只剩少量件：滑杆（OeSlider）、对话框宿主、终端铬件、旧 View 样式桥。
- `ui/theme/` 是主题数据层：ThemeCatalog（42 预设）、ThemeStore（模式/持久化）、ThemeColors（对比度/混色工具）、AppTheme（运行时主题类型）。

套用时记住：抄数值看 design/tokens + oe3/tokens/Oe3Colors、Oe3Glass、Oe3Sizes；抄组件行为看 oe3/components 与 shell/nav。

## 设计令牌速览

完整令牌表在 [references/tokens.md](references/tokens.md)，这里是必须先知道的核心数。

### 颜色体系

- **没有种子色**：42 个手写预设，明暗成对（familyId 配对），含旗舰「看板娘 · 淡紫工控」、Constructivist 工控三色（红/钴蓝/镉黄）、Moonshot、Claude、Absolutely 及 15 套开发者主题（Catppuccin、GitHub、Linear、Raycast、Rose Pine、Vercel、VS Code Plus、Xcode、Gruvbox、Everforest、Notion、One、Proof、Solarized 等）。**默认 = 看板娘 family + 跟随系统明暗**；另有纯黑覆盖、自定义主题槽、自定义强调色/文字色、壁纸背景 + 表面不透明度。无系统动态取色。
- **旗舰看板娘 · 淡紫工控**（产品脸面，明暗是两套独立设计、非反色）：
  - 亮：background `#FFFFFF`、surface `#F6F4F8`、primary `#5B4B78`、accent/glow `#675775`、text `#1A1720`、textDim `#5A5266`；终端底 `#1C1A20`（亮主题终端也是深的）、前景 `#FDF1DB`。
  - 暗：background `#0E0C12`、surface `#1A1620`、primary `#9B87C4`、accent/glow `#B9A6DC`、text `#EFEAF5`、textDim `#A79FB5`；终端底 `#0B0910`。
- **色调阶梯派生**（CIE L\* 步长）：暗色页明度钳制 ≤12，卡片 +9、控件块再 +6、内嵌再 +6；亮色以 surface 为准，页 −4、块 −4、内嵌 −8、悬浮坞 −3。primaryContainer = surface 向 primary 混 22%（暗）/ 14%（亮）。divider = onSurface 14% alpha。error 用 M3 基线红（暗 `#FFB4AB` / 亮 `#BA1A1A`）。
- **纯黑（AMOLED）**：background `#000000`、surface `#0B0B0C`、raised `#131315`、high `#1C1C1F`、floating `#1A1A1C`，仅暗色时生效。
- **可读性门**：文字色对最低对比面校验 ≥4.5，不达标向黑/白方向混色修正；onPrimary 按实测对比在黑白间选。

### 字阶

9 个语义角色，非 M3 字阶（M3 Typography 只是桥接映射）。正文默认系统字体，可切等宽（Theme Studio）；Mono 角色恒为 **JetBrains Mono NL v2.304**（无连字版，保终端逐格对齐）。应用内字号缩放 85%–130%，系统 fontScale 不削减。

| 角色 | 字号/行高 | 字重 |
|---|---|---|
| Brand | 24/30 | SemiBold |
| PageTitle | 30/36 | SemiBold |
| Section | 17/22 | Medium |
| Body / BodyStrong | 14/20 | Normal / SemiBold |
| Caption | 12/16 | Normal |
| NavLabel | 10/14.5 | Medium |
| Mono / Meta | 13/18 | Normal |

（单位 sp；无字距定义，未取得即按 0 处理是套用方决定，源码未写。）

### 形状与间距

- **圆角阶梯**：xs 8 / sm 12 / md 16 / lg 20 / xl 24（卡片）/ alert 32（对话框）dp；pill = 50% 真胶囊。分组列表：外框 xl 24、行内 0。卡片圆角可被用户偏好覆盖（Theme Studio 8–24dp）。
- **间距阶梯**：4/8/12/16/20/24/32；页边距 20、卡片内边距 20、行高 56、行水平内边距 16、图标-文字距 16、分区上 24 下 8、网格距 8、内容底部预留 83（悬浮导航 62 + 边距 21）。
- **组件尺寸**：顶栏 72、悬浮导航高 62 / 侧边距 21 / 底边距 21 / 内边距 4 / 选中 pill 54（横向溢出每侧 4）、导航图标 24、最小触控 48、按钮视觉高 44（触控 48）、chip 32、分割线 0.75 粗 / 左缩进 56 / 右 14。

### 玻璃材质（只许悬浮铬件）

| 档 | tint alpha | 模糊半径 |
|---|---|---|
| None | 1.0（实色） | 0 |
| Standard | 0.72 | 16dp |
| Ultra | 0.55 | 28dp |

tint 色 = surfaceFloating；回落（API<31/无 RenderEffect）96% alpha 近实色。装饰参数：rim 宽 1.25dp、顶部高光渐变高 1dp 峰值 alpha 0.28、噪点 alpha 峰值 0.02（96×96 确定性纹理）、折射带宽 12dp / 位移 3dp / 高光增益 0.42（AGSL，API 33+）、滚动边缘模糊 12dp。饱和度提升参数未取得（源码未见 saturation 令牌）。

### 动效

- 时长阶梯：micro 120 / short 200 / medium 320 / long 480ms；语义值：导航选中 400、按压 250、页面淡入 220、页面滑动 300、卡片入场 300（缩放 0.96 起）、对话框 250（缩放 0.88 / alpha 0.5 起）、主题切换 300、页面推入 300、淡入淡出过渡 90 出 + 110 间隔 + 210 入。
- 弹簧：空间弹簧阻尼 0.85（轻微受控回弹），刚度分档 Press=Medium、Pill/Settle=MediumLow、Expressive/Push 阻尼 0.9 刚度 700；效果弹簧阻尼 1.0 无回弹。
- 按压缩放：控件 0.95、导航 pill 0.96、滑杆 thumb 0.92、卡片 0.985 + 10% 墨色罩。导航 pill 滑动时横向拉伸 ≤1.04。
- 曲线：standard (0.2,0,0,1)、decelerate (0,0,0,1)、easeInOut (0.4,0,0.2,1)、easeOutCubic (0.215,0.61,0.355,1)、emphasizedDecelerate (0.05,0.7,0.1,1)、emphasizedAccelerate (0.3,0,0.8,0.15)。
- 减少动态效果：全部时长归 0、弹簧撤除、入场缩放 1.0，状态直接落位。

### 组件要点

- **卡片**：单色调面、24dp 圆角（可被用户偏好改）、无描边无阴影、内边距 20；标题住在卡片内第一行，不做卡外分区标签；可点卡是一个无障碍节点。
- **分组列表**：一个 xl 圆角裁切容器、行方角、行高 56、分割线 0.75dp 左缩进 56（对齐文字）。
- **Chip**：sm 12 圆角；选中 primaryContainer 底 + primary 字，未选 surfaceHigh 底 + onSurfaceVariant 字。
- **悬浮导航**：胶囊坞（62 高、两侧各 21 边距、悬浮于内容上），选中 pill 54 高、暗色下沉式填充（background 向 primary 混 14% 且明度低于坞面 4 档）、弹簧滑动带拉伸，图标 24 + 10sp 标签。
- **图标**：24dp 网格、线宽 1.75（viewport 单位）、圆头圆角描边、单色 tint；发行版品牌图标为填充轮廓（simple-icons 路径），同网格同 tint 规则。
- **终端**：独立深色面（terminalBackground 与页面底分离）、JetBrains Mono NL、ANSI 16 随主题、Dracula 兜底（底 `#282A36`、前景 `#F8F8F2`、紫 `#BD93F9`、粉 `#FF79C6`、青 `#8BE9FD`、绿 `#50FA7B`）；粗体默认色向背景柔化 25% 防刺眼。

## 与已有设计语言的区别（一句话）

- **vs BiliPai 液态玻璃**：BiliPai 是单一种子色 HCT 生成 + 玻璃铺满导航/卡片；Orchestella 是 42 套手写主题目录（终端配色联动）+ 玻璃严格只给悬浮铬件、内容面靠 CIE L\* 色调阶梯分层。
- **vs Metrolist**：Metrolist 是种子/封面取色驱动整机配色 + M3 Expressive；Orchestella 无取色生成，主题是策展目录，辨识度来自看板娘淡紫工控、终端美学与悬浮胶囊坞。

## 套用指南

- **Compose**：照抄令牌对象即可——OeShape/OeSpacing/OeType/OeMotion 数值、Oe3Colors 阶梯派生逻辑（CIE L\* 步长 + 4.5 可读性门）、Oe3Glass 三档；玻璃实现需自备 backdrop 模糊（API 31+ RenderEffect）+ AGSL 折射（API 33+），低版本用 96% 回落。
- **Flutter**：仓库自带 `orchestella_flutter/` 用 prism_ui 0.1.3 提供液态玻璃与导航坞，可作现成参考；令牌数值按 tokens.md 映射，色调阶梯派生需自写（CIE L\* 换算 + 二分混色）。
- **只借气质时**：抓住三件套——淡紫工控明暗对、色调阶梯无描边分层、悬浮胶囊坞 + 弹簧 pill；终端场景再加 JetBrains Mono NL + Dracula/主题 ANSI 联动。

## 未取得项

Flutter 侧（prism_ui）令牌数值、玻璃饱和度参数、字距（letterSpacing）定义、阴影令牌（设计上刻意无阴影，导航坞有手绘软影但参数未抽）、42 预设中除旗舰外各预设的完整色值（在 ThemeCatalog.kt 逐行可查，本 skill 只收旗舰对 + 目录名单）。
