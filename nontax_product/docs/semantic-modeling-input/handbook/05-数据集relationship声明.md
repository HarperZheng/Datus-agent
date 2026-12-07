# 数据集 relationship 声明

> 手工维护。上游=数据集一（收缴清分全量）；二为一的行级子集；三经三键对齐回一。同名字段判定另见《04-跨集同名字段》。

## relationship 清单（落 yml）

| relationship | 方向 | 基数 | 字段对 | 性质 | 上下游说明 |
|---|---|---|---|---|---|
| paybook_treasury_alignment | 收缴清分 → 国库收入 | many_to_one | (ftreasuryno, frecrgncode, fsubcode) = (ftransno, frecrgncode, fsubcode) | 行级外键 join | 基数依据：三键在国库收入侧全局唯一，组级一对一、行级多对一。上游收缴清分供收缴侧维度（项目/单位/资金性质/收入类别），下游国库收入供缴库侧事实（缴库日期/入库到账/缴库状态/收款国库/预算级次/征收机关）。引擎自多侧（收缴清分）逐行关联一侧（国库收入），金额不扇出；关联查询金额一律用收缴清分侧 fimamt；组级对账恒等式 Σfimamt(组)=famt。下游用途：05#21 国库段先在国库收入侧过滤到账，经本边回收缴清分取明细（先过滤、后回取） |
| income_amount_enterdate_axis | 专户代收收入 ↔ 国库收入 | many_to_many | fenterdate = fenterdate | D-CONFORM 时间轴同一性声明 | 声明专户代收收入侧（划拨到账）与国库收入侧（缴库到账·组级）同一根收入到账时间轴，供 05#22 同比（pop 基准=05#21 compose）整体位移一年。永不逐行 join、金额不扇出，不声明逐行业务配对；删除 05#21/#22 时同步删除本边 |
| income_amount_dimension_axis | 收缴清分 ↔ 专户代收收入 | many_to_many | 19 对同名业务维度（见下表） | D-CONFORM 维度合流声明 | 供 05#21 按收缴侧任意维度切片（引擎 compose 分组要求维度合流，同名≠合流）。物理依据：专户代收收入⊂收缴清分，同一物理行、各列对逐行恒等，多列共边零风险；漏列→对应维度切片复发 unconformed_dimension。删除 05#21/#22 时同步删除本边；扩列仅限双方白名单同名业务维度，在边内加列对、不新建边 |

## income_amount_dimension_axis 列对（收缴清分 = 专户代收收入）

| 维度类 | 字段对 |
|---|---|
| 收入单位 | frecagenidcode |
| 执收单位 | fchgagencode / fchgagenname |
| 预算单位 | fchgbgtagencode / fchgbgtagenname |
| 主管部门 | fchgfindeptid |
| 执收区划 | fchgrgncode / fchgrgnname |
| 收入区划 | frecrgncode / frecrgnname |
| 项目 | fitemcode / fitemname |
| 科目 | fsubcode / fsubname |
| 收入类别 | fincomesortcode / fincomesortname |
| 业务类型 | fbustype |
| 渠道 | fpaychannel / fpaymentchannel |

每列对是独立合流类，可独立切片互不干扰。

## 隐含行级关系（不建 relationship）

| 关系 | 键 | 说明 |
|---|---|---|
| 专户代收收入 ⊂ 收缴清分 | 行键 (fpaycode, fid, fcollectid) 逐行相等 | 同一物理行，无需 JOIN；跨集查询直接各取各段 |
| 专户代收收入 ↔ 国库收入 | 无 | 专户/代收不经缴库，ftreasuryno 全空，无对齐关系 |
| 收缴清分 ↔ 国库收入 孤儿 | 国库收入中三键无对应收缴清分国库行段的组 | 指标总额不含宽表外孤儿组；对账式：指标总额＋孤儿=SUM(国库收入.famt) |

任务书红线 7「不建 JOIN relationship」指行级配对边；两条 D-CONFORM 一致性边为维度/时间轴同一性声明，不逐行 join、金额不扇出，不受该条限制。
