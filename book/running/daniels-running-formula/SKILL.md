---
name: daniels-running-formula
description: |
  《丹尼尔斯经典跑步训练法》蒸馏技能：当需要用 VDOT 为跑者定标五种训练配速、设计 E/M/T/I/R 单课、编排周计划与四阶段赛季、用心率辅助定强度、处理状态伤病与停跑恢复、制定比赛配速战术时使用。全部规则来自原书正文并经三重验证；涉及图片页未核对的表格数值时会明确标注缺口、绝不推算。营养处方、医学诊疗、其他训练体系的规则不在本技能范围。
metadata:
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.variant: single
  cangjie.bundle-id: bundle.daniels-running-formula
  cangjie.capability-count: 90
  cangjie.entrypoint-count: 1
---
# 丹尼尔斯经典跑步训练法 — 全书能力入口

## 触发与不触发

**适用**：与本书能力域相关的咨询与任务（见下方路由表的意图列）。
**不适用**：
- 营养与减脂饮食处方（原书基本空白，不以本书名义给饮食方案）
- 伤病的医学诊断与治疗（书中只有停训/就医红线与交叉训练选择）
- 其他训练体系的规则（如挪威双阈值）或用外部数据替换本书数值
- 图片页未核对表格的具体数值（表 5-1/5-2 非用户行、表 15-1/15-2 全表、图 6-2 全表、各计划周表）

## 核心原则（常驻速览，概览类问题读到这里即可回答）

1. 每次训练必须先回答「这次训练的目的是什么」，目的对应 E/M/T/I/R 之一的生理靶点
2. 强度由当前比赛表现定标（VDOT），不用旧 PB、不用期望成绩；VDOT 每 3 周最多上调一次
3. 每种强度都有单课剂量上限，上限是天花板而不是要达成的目标
4. 两个方案拿不准时选压力更小的那个；适应发生在恢复期，先排恢复再排压力
5. 同一压力保持 4~6 周再加码，需要加压时一次只改一个变量
6. 心率定强度而非定配速；最大心率必须实测，禁用年龄公式

## 能力路由（先读本表，按意图加载 1 张能力卡）

| 用户意图 | 先读 | 补读/备注 |
|---|---|---|
| 把海平面配速换算成高海拔训练配速；判断高海拔 R 课是否需要降速 | references/capabilities/altitude-pace-adjustment.md | references/capabilities/altitude-race-timing.md |
| 制定高海拔比赛出发策略；决定高海拔驻训后回海平面比赛的返程时机 | references/capabilities/altitude-race-timing.md | references/capabilities/altitude-pace-adjustment.md |
| 决定两堂 Q 课隔天还是连排；为两日赛制提前适应；比赛次日再排质量课的判断 | references/capabilities/back-to-back-quality.md | references/capabilities/q-day-week-layout.md |
| 无器械时照单做自重循环训练；查询循环各组剂量与频率；测个人剂量基线（1 分钟最大值之半） | references/capabilities/bodyweight-circuit.md | references/capabilities/supplemental-training-rules.md |
| 设定训练比赛呼吸节奏；比赛前半程呼吸自检；判断是否出发过快 | references/capabilities/breathing-rhythm-default.md | references/capabilities/breathing-self-check.md、references/capabilities/conservative-start.md |
| 无设备自检训练强度；LSD中确认是否轻松；判断门槛跑是否过头 | references/capabilities/breathing-self-check.md | references/capabilities/breathing-rhythm-default.md |
| 步频数据判读；跑姿冲击问题排查；步频测量与纠正 | references/capabilities/cadence-180.md | references/capabilities/foot-strike-by-symptom.md、references/capabilities/strides-spec.md |
| 裁决上限按次还是按周算；纠正把上限当目标量的排课；审计课表单课是否超限 | references/capabilities/cap-interpretation.md | references/capabilities/i-volume-cap.md、references/capabilities/r-volume-cap.md、references/capabilities/combo-session-reduction.md、references/capabilities/marathon-cycle-doses.md |
| 定组合课各强度段的量；合并两堂质量课时折减；审计组合课是否叠加过量 | references/capabilities/combo-session-reduction.md | references/capabilities/cap-interpretation.md |
| 越野或大场面比赛定出发策略；纠正前快后崩的比赛模式；团体计分赛计算名次账 | references/capabilities/conservative-start.md | references/capabilities/two-thirds-checkpoint.md、references/capabilities/mile-lap-strategy.md、references/capabilities/crest-acceleration.md、references/capabilities/warmup-experiment.md、references/capabilities/cross-country-checklist.md、references/capabilities/breathing-rhythm-default.md |
| 含坡比赛定坡道战术；找比赛中最划算的超越时机 | references/capabilities/crest-acceleration.md | references/capabilities/conservative-start.md |
| 审计越野赛季一周课表；核对越野赛前安排是否合规 | references/capabilities/cross-country-checklist.md | references/capabilities/conservative-start.md、references/capabilities/race-counts-as-i.md |
| 伤病停跑期替代训练选择；交叉训练项目验收；骨折与脚踝伤的运动安排 | references/capabilities/cross-training-by-injury.md | references/capabilities/layoff-classification.md |
| 建立每日状态记录；状态起伏原因排查；伤病诱因回溯 | references/capabilities/daily-stress-score.md | references/capabilities/morning-hr-warning.md、references/capabilities/no-training-when-sick.md |
| 给快慢不同跑者排等压力课；比较不同强度训练量；按分钟计量训练 | references/capabilities/duration-based-load.md | references/capabilities/r-recovery-rule.md、references/capabilities/training-points.md |
| 定轻松跑心率带与配速区间；复核轻松跑是否超强度 | references/capabilities/e-intensity-range.md | references/capabilities/t-intensity-range.md、references/capabilities/hr-intensity-not-pace.md、references/capabilities/long-run-caps.md、references/capabilities/hrmax-field-test.md |
| 判断短轻松跑是否值得跑；核对定速跑时长上限；驳回用质量课顶替 E 日补量 | references/capabilities/e-run-duration.md | references/capabilities/long-run-caps.md、references/capabilities/weekly-mileage-assembly.md |
| 赛前最后一周定最后一次质量课；减量周保课与砍课决策；赛前想练间歇时核对处方 | references/capabilities/final-q-prescription.md | references/capabilities/t-session-design.md、references/capabilities/marathon-taper-checklist.md |
| 着地方式排障；小腿胫骨不适处理；跑姿调整决策 | references/capabilities/foot-strike-by-symptom.md | references/capabilities/cadence-180.md |
| 规划四阶段赛季；安排强度引入顺序；为目标比赛倒推阶段 | references/capabilities/four-phase-season.md | references/capabilities/q-day-week-layout.md、references/capabilities/phase-skip-eligibility.md、references/capabilities/season-week-trimming.md、references/capabilities/runner-profile-checklist.md |
| 停跑数周后排恢复期逐周跑量；伤愈复出制定回量阶梯；判断复出某周跑量是否超标 | references/capabilities/graded-return-plan.md | references/capabilities/return-vdot-calc.md、references/capabilities/layoff-classification.md、references/capabilities/restart-after-long-layoff.md |
| 无控速条件时执行 H 艰苦跑；把 H 课折算记入 I 总量 | references/capabilities/h-hard-run.md | references/capabilities/i-session-design.md |
| 判断半马是否需要能量补给；按个人流失率制定半马补水计划 | references/capabilities/half-marathon-fueling.md | references/capabilities/half-marathon-pace.md |
| 备战半马定目标配速与完赛时间；用 T 配速反推半马成绩；互查 T 与 M 配速是否自洽 | references/capabilities/half-marathon-pace.md | references/capabilities/t-intensity-range.md、references/capabilities/half-marathon-fueling.md |
| 判断现在能否加压；拦下每周递进式计划；识别真正的加压信号 | references/capabilities/hold-stress-period.md | references/capabilities/mileage-progression.md、references/capabilities/one-variable-rule.md |
| 热天决定守心率还是守配速；处理心率漂移；环境恶劣时执行强度课 | references/capabilities/hr-intensity-not-pace.md | references/capabilities/hrmax-field-test.md、references/capabilities/e-intensity-range.md |
| 实测最大心率；质疑年龄公式心率带；新建心率带前定标 | references/capabilities/hrmax-field-test.md | references/capabilities/hr-intensity-not-pace.md、references/capabilities/e-intensity-range.md |
| 为短回合间歇定恢复时间；判断间歇恢复是否过长 | references/capabilities/i-recovery-rule.md | references/capabilities/i-session-design.md |
| 设计间歇课回合规格；判断快慢交替算不算 I 课 | references/capabilities/i-session-design.md | references/capabilities/i-volume-cap.md、references/capabilities/i-recovery-rule.md、references/capabilities/h-hard-run.md、references/capabilities/step-count-intervals.md、references/capabilities/ladder-session-test.md、references/capabilities/t-session-design.md、references/capabilities/rep-distance-limits.md、references/capabilities/cap-interpretation.md |
| 计算单次间歇课总量上限；核对间歇组数是否超限 | references/capabilities/i-volume-cap.md | references/capabilities/i-session-design.md、references/capabilities/race-counts-as-i.md、references/capabilities/cap-interpretation.md |
| 无比赛成绩时估计 1.6 km 能力；设计阶梯递减高强度课；复核当前能力锚点 | references/capabilities/ladder-session-test.md | references/capabilities/i-session-design.md |
| 停跑后回归调度；休整分类判断；赛季休整与伤停应对分流 | references/capabilities/layoff-classification.md | references/capabilities/no-training-when-sick.md、references/capabilities/cross-training-by-injury.md、references/capabilities/layoff-vdot-loss.md、references/capabilities/graded-return-plan.md、references/capabilities/planned-break-length.md |
| 查询停跑一段时间后体能掉了多少；判断停跑期交叉训练能保住多少体能；为复出定标取 FVDOT 系数 | references/capabilities/layoff-vdot-loss.md | references/capabilities/return-vdot-calc.md、references/capabilities/graded-return-plan.md |
| 训练方案二选一裁决；恶劣天气调整当日课表；状态低迷时降级决策；赛前减压判断 | references/capabilities/lesser-stress-choice.md | references/capabilities/stress-response-principle.md、references/capabilities/stress-window.md、references/capabilities/q-leftover-feeling.md |
| 计算 LSD 最长距离与时长；判断 64 km 门槛两侧的占比口径；新手起步期选用 60 分钟变体 | references/capabilities/long-run-caps.md | references/capabilities/e-intensity-range.md、references/capabilities/e-run-duration.md、references/capabilities/mileage-progression.md、references/capabilities/weekly-mileage-assembly.md |
| 由 10 km 成绩估马拉松配速；临时核对 M 配速量级 | references/capabilities/m-pace-estimate.md | references/capabilities/vdot-calibration.md、references/capabilities/m-run-caps.md |
| 计算单次 M 跑最大量；核对低跑量时哪道闸先生效；辨别 30% 变体能否照搬 | references/capabilities/m-run-caps.md | references/capabilities/m-pace-estimate.md、references/capabilities/cap-interpretation.md |
| 为 2Q 计划定起始训练 VDOT；安排 2Q 计划的 VDOT 递增节奏 | references/capabilities/marathon-2q-vdot.md | references/capabilities/marathon-plan-selection.md |
| 查马拉松周期各强度上限；排马拉松周期课表；I与R混合课剂量 | references/capabilities/marathon-cycle-doses.md | references/capabilities/cap-interpretation.md |
| 无 VDOT 时由马拉松目标配速推 T/I/R；把目标完赛配速换算成训练配速 | references/capabilities/marathon-pace-chain.md | references/capabilities/marathon-plan-selection.md、references/capabilities/six-second-rule.md |
| 为备战马拉松者选择计划方法；按剩余周数与 Q 承受力过滤马拉松计划 | references/capabilities/marathon-plan-selection.md | references/capabilities/plan-selection.md、references/capabilities/marathon-2q-vdot.md、references/capabilities/marathon-pace-chain.md |
| 安排马拉松赛前 3 周减量；核对赛前删减项与末次 T 时机 | references/capabilities/marathon-taper-checklist.md | references/capabilities/final-q-prescription.md |
| 1500 米或 1.6 公里比赛定圈速表；纠正中距离第二圈大掉速 | references/capabilities/mile-lap-strategy.md | references/capabilities/conservative-start.md |
| 无比赛成绩时估算配速；800 m 计划内推 R/I/T/FR 配速 | references/capabilities/mile-pace-chain-800m.md | references/capabilities/six-second-rule.md、references/capabilities/runner-type-800m.md |
| 计算下一次可加的周跑量；按出勤次数重算加量步幅；纠正每周递增跑量的计划 | references/capabilities/mileage-progression.md | references/capabilities/hold-stress-period.md、references/capabilities/one-variable-rule.md、references/capabilities/long-run-caps.md、references/capabilities/peak-mileage-band.md |
| 晨起静息心率异常处置；判断今天能否上强度；监测恢复状态 | references/capabilities/morning-hr-warning.md | references/capabilities/daily-stress-score.md |
| 生病受伤时的训练裁决；停训决策；恢复后不补课确认 | references/capabilities/no-training-when-sick.md | references/capabilities/layoff-classification.md、references/capabilities/daily-stress-score.md |
| 平台期进阶决策；新课表改动审查；训练效果归因复盘 | references/capabilities/one-variable-rule.md | references/capabilities/hold-stress-period.md、references/capabilities/mileage-progression.md |
| 计算各周跑量目标；解读计划中的 0.8P；设定最高周跑量 | references/capabilities/peak-mileage-band.md | references/capabilities/mileage-progression.md |
| 判断能否跳过阶段一；确定训练入口阶段；半马计划入口分流 | references/capabilities/phase-skip-eligibility.md | references/capabilities/four-phase-season.md、references/capabilities/plan-selection.md |
| 为跑者选择丹尼尔斯计划等级；判断计划太易或太难时升降级；停跑后确定重入等级 | references/capabilities/plan-selection.md | references/capabilities/white-plan-first-race.md、references/capabilities/phase-skip-eligibility.md、references/capabilities/marathon-plan-selection.md、references/capabilities/runner-profile-checklist.md |
| 赛季后休整定长；计划休整安排；休整期体重管理提醒 | references/capabilities/planned-break-length.md | references/capabilities/layoff-classification.md |
| 比赛后算休息与轻松日天数；排赛后一周课表；判断何时恢复质量训练 | references/capabilities/post-race-easy-days.md | references/capabilities/race-week-cuts.md |
| 提速资格审查；拒绝凭体感升 VDOT；安排测验取证 | references/capabilities/prove-in-race.md | references/capabilities/vdot-increase-limit.md |
| 排 Q 日周计划；加减 Q 课判断；1500 米周编排 | references/capabilities/q-day-progression.md | references/capabilities/q-day-week-layout.md |
| 编排一周 Q/E 日分布；坏周时决定保哪堂课；比赛周把比赛嵌入周结构；审计现行课表结构 | references/capabilities/q-day-week-layout.md | references/capabilities/weekly-mileage-assembly.md、references/capabilities/back-to-back-quality.md、references/capabilities/q-day-progression.md、references/capabilities/race-week-cuts.md、references/capabilities/four-phase-season.md、references/capabilities/strides-spec.md |
| 课后判断 Q 课剂量是否越界；决定下一堂 Q 课降量或取消 | references/capabilities/q-leftover-feeling.md | references/capabilities/lesser-stress-choice.md |
| 定 R 课组间恢复时长；排查 R 课后程掉速原因；纠正缩短间歇加码的做法 | references/capabilities/r-recovery-rule.md | references/capabilities/r-volume-cap.md、references/capabilities/duration-based-load.md |
| 计划内由 R 配速推 I 配速；判断阶段内 R 提速幅度与时点 | references/capabilities/r-to-i-plan-conversion.md | references/capabilities/six-second-rule.md |
| 计算单次 R 课最大量；审计 R 课单是否超量；定 R 回合距离与组数 | references/capabilities/r-volume-cap.md | references/capabilities/r-recovery-rule.md、references/capabilities/cap-interpretation.md |
| 判断比赛周是否保留间歇课；比赛负荷入账；阶段三比赛周排课 | references/capabilities/race-counts-as-i.md | references/capabilities/race-week-cuts.md、references/capabilities/i-volume-cap.md、references/capabilities/cross-country-checklist.md |
| 安排重要比赛周课表；赛前删课与减量；锦标赛周计划 | references/capabilities/race-week-cuts.md | references/capabilities/q-day-week-layout.md、references/capabilities/race-counts-as-i.md、references/capabilities/post-race-easy-days.md |
| 判断间歇或重复回合距离能否用；把距离课改成时间课 | references/capabilities/rep-distance-limits.md | references/capabilities/i-session-design.md、references/capabilities/vdot-calibration.md |
| 停跑一个多月后问重新跑多少；长停跑重启的简版处方 | references/capabilities/restart-after-long-layoff.md | references/capabilities/graded-return-plan.md |
| 停跑且体重变化后计算恢复 VDOT；复出前重建训练配速定标；确认增重对复出配速的影响 | references/capabilities/return-vdot-calc.md | references/capabilities/layoff-vdot-loss.md、references/capabilities/graded-return-plan.md、references/capabilities/weight-loss-vo2max-trap.md |
| 为新跑者建档采集计划输入；检查排计划前缺哪些关键信息 | references/capabilities/runner-profile-checklist.md | references/capabilities/plan-selection.md、references/capabilities/four-phase-season.md |
| 为 800 米跑者分型并选配速表；解释速度型跑者 I/T 课完不成的原因 | references/capabilities/runner-type-800m.md | references/capabilities/mile-pace-chain-800m.md |
| 赛季周数不足时砍周；压缩训练季；伤病回归后重排赛季 | references/capabilities/season-week-trimming.md | references/capabilities/four-phase-season.md |
| 审计一堂课有没有必要；设计单堂训练课；砍课换课时做裁决 | references/capabilities/session-purpose-check.md | references/capabilities/specificity-principle.md |
| 无表时速算 R/I/T 配速；由 1.6 km 成绩推训练配速 | references/capabilities/six-second-rule.md | references/capabilities/vdot-calibration.md、references/capabilities/r-to-i-plan-conversion.md、references/capabilities/mile-pace-chain-800m.md |
| 判断训练是否练对系统；选择训练强度类型；解释练了却没进步 | references/capabilities/specificity-principle.md | references/capabilities/session-purpose-check.md |
| 无设备时执行步数金字塔间歇；给水平参差者布置等时间压力变速课 | references/capabilities/step-count-intervals.md | references/capabilities/i-session-design.md |
| 解释训练与恢复的因果；安排质量课间隔；回答为什么需要休息日 | references/capabilities/stress-response-principle.md | references/capabilities/lesser-stress-choice.md |
| 判断总负荷是否过量；连续加量后的风险评估；备赛冲刺期出窗管理 | references/capabilities/stress-window.md | references/capabilities/lesser-stress-choice.md |
| 确认跨步跑组数与时长；校验加速跑环节是否合规；纠正把 ST 跑成冲刺 | references/capabilities/strides-spec.md | references/capabilities/q-day-week-layout.md、references/capabilities/cadence-180.md |
| 给课表新增辅助训练时定适应期；下坡跑的正确坡度与动作；判断力量训练对跑步的收益定位 | references/capabilities/supplemental-training-rules.md | references/capabilities/bodyweight-circuit.md |
| 定门槛跑配速与心率参考带；复核 T 跑是否强度上飘 | references/capabilities/t-intensity-range.md | references/capabilities/e-intensity-range.md、references/capabilities/t-session-design.md、references/capabilities/half-marathon-pace.md |
| 校准 T 配速是否正确；判断门槛跑是否跑快了；无手表时定门槛强度 | references/capabilities/t-self-check-question.md | references/capabilities/t-session-design.md |
| 设计门槛课并选形态；核对巡航间歇恢复比例与总量 | references/capabilities/t-session-design.md | references/capabilities/t-intensity-range.md、references/capabilities/t-self-check-question.md、references/capabilities/i-session-design.md、references/capabilities/final-q-prescription.md、references/capabilities/cap-interpretation.md |
| 大风起伏天改时间制训练；按分钟排训练计划；练凭感觉控强度 | references/capabilities/time-based-plan.md | references/capabilities/t-session-design.md、references/capabilities/i-session-design.md |
| 把一周训练折算成总压力分数；跨季比较同一强度累计并定递增目标；给训练日志加负荷记账口径 | references/capabilities/training-points.md | references/capabilities/duration-based-load.md |
| 把户外配速目标换算成跑步机设置；校准跑步机训练强度 | references/capabilities/treadmill-incline.md | references/capabilities/e-intensity-range.md |
| 比赛定发力与自检节点；首场比赛制定执行计划；复盘定位崩盘起始点 | references/capabilities/two-thirds-checkpoint.md | references/capabilities/conservative-start.md |
| 用比赛成绩定训练配速；查 VDOT 并生成配速表；重定课表配速锚点 | references/capabilities/vdot-calibration.md | references/capabilities/vvo2max-model.md、references/capabilities/six-second-rule.md、references/capabilities/e-intensity-range.md、references/capabilities/t-intensity-range.md、references/capabilities/m-pace-estimate.md、references/capabilities/vdot-increase-limit.md、references/capabilities/rep-distance-limits.md |
| 判断能否上调 VDOT；拒绝过早提速定标 | references/capabilities/vdot-increase-limit.md | references/capabilities/prove-in-race.md、references/capabilities/vdot-calibration.md |
| 解释摄氧量与成绩的关系；选择提速主攻方向；解读手表 VO2max 估值 | references/capabilities/vvo2max-model.md | references/capabilities/vdot-calibration.md |
| 找到适合自己的赛前热身量；赛前心理准备方法；冷热天比赛的热身着装调整 | references/capabilities/warmup-experiment.md | references/capabilities/conservative-start.md |
| 把周跑量拆成逐日安排；算 E 日各跑多少；留全休日又不丢周总量 | references/capabilities/weekly-mileage-assembly.md | references/capabilities/long-run-caps.md、references/capabilities/q-day-week-layout.md、references/capabilities/e-run-duration.md |
| 判断减重是否真能提高相对 VO2max；减脂期表现不佳时按序排查原因 | references/capabilities/weight-loss-vo2max-trap.md | references/capabilities/return-vdot-calc.md |
| 安排白色计划的周频率与单日时长；为初跑者选首场比赛并定开赛规则 | references/capabilities/white-plan-first-race.md | references/capabilities/plan-selection.md |

**非能力类查询**：
- 书名/作者/章节/整书概览 → references/overview.md
- 术语解释 → references/glossary.md
- 决策规则速查（不需要原文依据时） → references/cheatsheet.md
- 完整意图与关键词索引（本表未覆盖的意图先查这里） → references/capability-index.md

## 加载规则

- 每次任务先读本文件，再按路由表加载 **1** 张能力卡；任务明确跨域时最多加载 2 张。
- 概览/书名类问题不加载能力卡，用「核心原则」与 overview.md 回答。
- 路由表与 capability-index.md 都无法命中的意图，明确告知超出本书范围，不要硬套。

## 边界与判停

- 任务需要的数值落在图片页未核对范围时，停下并标注缺口，不得插值或推算
- 跑者生病或受伤时，先执行停训规则，不排训练课
- 只有公式估算的最大心率时，心率带结论必须标注前提，不得冒充实测口径
