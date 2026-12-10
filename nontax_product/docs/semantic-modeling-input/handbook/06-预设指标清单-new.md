> 本文件为指标设计稿：依据 `knowledge/业务课纲.md` §二（业务对象）设计基础指标，依据 `knowledge/业务课纲.md` §六（边界口径）＋ `knowledge/数据分析.md` §四（状态字段体系）/§五（边界判据表）设计衍生指标。字段级设置要求以下表为准；现行清单见 `06-预设指标清单.md`。

# 语义层建模手册 - 福建（v3）· 预设指标清单（new）

> 指标英文名与近义词唯一归属依据：环节动词全库唯一：缴款确认 `paid` → 收缴到账 `received` → 清分 `cleared` → 划拨 `transferred` → 划库缴库 `deposited` → 到账 `arrived`；裸环节问法归动作完成态指标（动作时间锚），含「到账」问法一律切到账环节指标（`fenterdate`/`freceiveddate` 锚）。

## 一、基础指标（依据业务对象）

| 基础指标 | 业务对象 | 数据集 | 度量字段 | 去重/计数键 |
|---|---|---|---|---|
| 缴款书票面金额（paybook_face_amount） | 业务对象【缴款书】票级 | 收缴清分 | `ftotalamt` | 按 `fpaycode` 去重 |
| 缴款书笔数（paybook_count） | 业务对象【缴款书】票级 | 收缴清分 | — | `COUNT(DISTINCT fpaycode)` |
| 缴款明细金额（项目金额）（paybook_detail_amount） | 业务对象【缴款书明细】明细级 | 收缴清分 | `famt` | 按 `(fpaycode, fid)` 去重 |
| 缴款明细笔数（paybook_detail_count） | 业务对象【缴款书明细】明细级 | 收缴清分 | — | `(fpaycode, fid)` 计数，可按收费项目分项 |
| 清分金额（分入金额）（paybook_clearing_amount） | 业务对象【专户代收收入明细】清分行级 | 收缴清分／专户代收 | `fimamt` | 键 `(fpaycode, fid, fcollectid)`，行级原子 |
| 缴库明细金额（treasury_deposit_amount，全量·含在途） | 业务对象【国库收入明细】缴库行级 | 国库收入 | `famt` | 三键 `(ftransno, frecrgncode, fsubcode)` 组级唯一（≡ 对齐键），行级原子 |
| 缴库明细笔数（treasury_deposit_count） | 业务对象【国库收入明细】行级 | 国库收入 | — | 三键 `(ftransno, frecrgncode, fsubcode)` 计数（课纲 §2.4「笔数＝缴库拆分行数」、§2.5「收入侧笔数按收入明细行计」） |

内部去重基座（不单独作业务金额、无近义词）：单票值 paybook_face_amount_unit、单明细值 paybook_detail_amount_unit；专户段清分基座 special_account_clearing_amount。

字段要求：

- **同名异义各表各用**：缴库宽表 `famt`（缴库拆分行金额）与缴款书宽表 `famt`（明细金额）同名异义，不得跨表混用。
- **字段白名单**：可用于建模的字段严格参考xxx-字段白名单.md。
- **专户代收唯一收入度量**：`fimamt`（`famt`/`ftotalamt`/`ftransamt` 不进）。
- **缴库行键＝三键**：`(ftransno, frecrgncode, fsubcode)`，与守恒对账 Σfimamt(组)=famt 的分组键一致。

## 二、衍生指标·环节边界（时期型，可回溯、可同比）

| 衍生金额指标 | 近义词 | 行集条件（字段判据） | 时间锚字段 | 度量字段与去重键 |
|---|---|---|---|---|
| 已缴款金额（paybook_paid_amount） | 已收缴／缴款确认金额 | `fstate='3'` | `fdate` | 清分金额 `fimamt` 直加 |
| 执收到账金额（paybook_received_amount） | 缴款到账／收缴到账／已到账（收缴侧）／收缴收入／执收收入／征收收入／实收／实际收入 | `fstate='3'` 且 `fisreceived=1`（数值比较） | `freceiveddate` | 清分金额 `fimamt` 直加 |
| 已清分金额（paybook_cleared_amount） | 已清分／清分完成／已分成 | `fisreceived=1` 且 `fisclear=1`（数值比较） | `fcleardate` | 清分金额 `fimamt` 直加 |
| 已划拨金额（仅专户代收）（special_account_transferred_amount） | 已划拨／已划转／划拨完成 | `fbgtstyle∈('2','3')` 且 `fistransfer='1'` 且 `fstats='9'` | `ftransdate` | 清分金额 `fimamt` 直加 |
| 已缴库金额（treasury_deposited_amount） | 已缴库／已划库／缴库金额／缴库完成 | `fstatus='9'` | `ftransdate`（缴库宽表） | 缴库明细金额 `famt` 直加 |
| 国库收入金额·缴款侧（nontax_income_treasury_segment_amount） | 国库收入（无限定词一律按本口径）／国库段收入／国库段缴款侧收入 | 缴款书宽表国库行 `fbgtstyle='1'` 且 `ftreasuryno≠''`，经三键对齐关联缴库侧 `fstatus='9'`（先在缴库侧过滤到账、后回收缴侧取数） | `fenterdate`（缴库宽表·组级锚） | 清分金额 `fimamt` 直加（金额一律用缴款侧，不用缴库侧 `famt`） |
| 全口径收入金额（nontax_income_total_amount） | 全口径收入／收入总额／非税收入／汇总收入（「收入」未加限定词一律按本口径） | 专户段：`fistransfer='1'` 且 `fisenter='1'`；国库段：`fstatus='9'` | `fenterdate`（各表） | 跨集合成（compose）：两段均取缴款侧清分金额 `fimamt` 直加＝专户代收收入金额＋国库收入金额·缴款侧；缴库侧 `famt` 仅作单集统计与对账 |

表注：

- **环节对应**：已缴款金额＝环节【缴款完成】、执收到账金额＝环节【缴款金额到账】、已清分金额＝衔接点【清分】、已划拨金额＝环节【划拨】（限专户/代收）、已缴库金额＝环节【缴库划库】（限国库）、全口径收入金额＝环节【划拨金额到账】∪环节【缴库金额到账】。
- **行集边界**遵循课纲 §6.1——已缴款、已到账、已清分不分资金去向；已划拨限专户/代收、已缴库限国库；已形成收入按去向分段。同比只挂时期型，每主时间锚至多一条。
- **度量体系**：缴款书宽表单集指标一律以清分金额 `fimamt` 直加（每行即清分记录，`fimamt` 行级原子、唯一可全表直加，数据分析 §2.1.1/§2.2）；缴库宽表单集指标以缴库明细金额 `famt` 直加（本表唯一金额层级，不联表）；仅跨集合成指标经三键回缴款侧取 `fimamt`。缴款书侧 `famt`/`ftotalamt` 去重度量从衍生层退场，仅存于基础指标。

## 三、衍生指标·点位边界（状态快照型，存量、无同比）

| 衍生金额指标 | 近义词 | 指标条件 | 时间锚字段（归因用） | 度量字段与去重键 |
|---|---|---|---|---|
| 缴款书应缴未缴金额（paybook_unpaid_amount） | 应缴未缴金额 | `ffilldate≠''` 且 `fstate='1'` 且  `feffdate＞当前日期` | `ffilldate`（圈期） | 清分金额 `fimamt` 直加、缴款书笔数，按业务类型分项 |
| 缴款书过期未缴款金额（paybook_expired_unpaid_amount） | 过期未缴款金额／开票未缴款（狭义） | `ffilldate≠''` 且 `fstate='1'` 且 `NOT(feffdate＞当前日期)` 且 `feffdate≠''` | `ffilldate` | 同上 |
| 缴款书作废金额（paybook_void_amount） | 作废存量金额／作废书金额 | `ffilldate≠''` 且 `fstate='2'` | `ffilldate`（圈期） | 同上 |
| 缴款书已缴未到账金额（paybook_paid_not_received_amount） | 已缴未到账金额 | `fstate='3'` 且 `fisreceived≠1`（数值比较）| `fdate` | 清分金额 `fimamt` 直加、缴款书笔数 |
| 缴款书已到账未清分金额（paybook_received_uncleared_amount） | 已到账未清分金额／缴款待清分金额 | `fstate='3'` 且 `fisreceived=1` 且 `fisclear=0` | `freceiveddate` | 清分金额 `fimamt` 直加 |
| 缴款书清分中金额（paybook_clearing_in_progress_amount） | 清分中金额（上者子集，细分用、不与其他指标并列） | `fstate='3'` 且 `fisreceived=1` 且 `fisclear=2` | `freceiveddate` | 同上 |
| 专户划转成功未到账金额（special_account_transfer_pending_amount） | 划转成功未到账金额 | `fbgtstyle∈('2','3')` 且 `fisclear=1` 且 `fistransfer='1'` 且 `fisenter='0'` 且 `fstats='9'` | `ftransdate` | 同上 |
| 专户划转失败金额（special_account_transfer_failed_amount） | 划转失败金额 | `fbgtstyle∈('2','3')` 且 `fisclear=1` 且 `fistransfer='1'` 且 `fisenter='0'` 且 `fstats='7'` | —（无锚） | 同上；异常单列 |
| 专户代收收入金额（special_account_income_amount） | 专户收入／代收收入／专户代收划转到账金额 | `fbgtstyle∈('2','3')` 且 `fisclear=1` 且 `fistransfer='1'` 且 `fisenter='1'` | `fenterdate` | 同上（专户/代收完成态，即点位【划拨到账完成】的金额） |
| 缴库未完成金额（treasury_deposit_incomplete_amount） | 缴库未完成／缴库在途 | `fstatus≠'9'`（含未划库、已划库未到账） | `ftransdate`（划库后行有值；未划库行无） | 缴库明细金额 `famt` 直加、缴库明细笔数 |
| 缴库到账金额（treasury_arrived_amount） | 缴库到账／国库入账／入库金额 | `fstatus='9'`（≡`fenterstatus='1'`，二者取一） | `fenterdate` | 同上（国库完成态，即点位【缴库完成】的金额） |

表注：

- **点位对应**：各指标与《数据分析》§5.2 点位一一对应——专户代收收入金额＝点位【划拨到账完成】的金额、缴库到账金额＝点位【缴库完成】的金额；专户划转成功未到账／划转失败＝点位【已划拨未到账】按 `fstats` 的互斥细分（失败片异常单列）；点位【完成清分未汇总】【完成汇总未划拨】及划转处理中状态未单设指标，判据见《数据分析》§5.2。裸「国库收入」问法归 §二 国库收入金额·缴款侧（nontax_income_treasury_segment_amount），本表缴库到账金额只承接「缴库到账／国库入账」问法。
- **互斥**：指标条件任意两行合取为空（证明骨架见 `knowledge/数据分析.md` §5.2 表注）。
- **无同比**：存量不可回溯，时间锚仅作归因、不作时期圈定。
- **完成态指标与时期问法**：专户代收收入金额、缴库到账金额的行集按 `fenterdate` 落区间即时期统计（本年/本期，可同比），不限区间即累计存量（快照，不可回溯）——同一判据两种形态，时期版在环节边界/同比处承载。
- **度量体系**：缴款书宽表单集指标一律以清分金额 `fimamt` 直加；缴库宽表单集指标（国库两条）以缴库明细金额 `famt` 直加，不联表。
- **数据边界与前提不变式**：未清分行（`fisclear=0/2`）与未缴款/作废行（`fstate='1'/'2'`）当前不落缴款书宽表——实测（2026-12-08，fujian1127）全量 4,718,152 行均为 `fstate='3'` 且 `fisclear=1`，故应缴未缴、过期未缴款、作废存量、已缴未到账、已到账未清分、清分中六点位为空集，判据保留、度量按清分金额预置。**若未来未缴款/未清分行落表，其 `fimamt` 无值（与 `fisclear` 完全同步），届时这六条度量须回退明细金额 `famt` 去重；例外是 `fstate='1'` 且 `fisclear=1` 的脏行——其 `fimamt` 有值，按未缴款两点位新判据（不再含 `fisclear≠1`）正常计入。**前提依赖自检不变式（当前有脏行）：`fstate='3'` 且 `fimamt` 零/空应为 0 行（现 4 行）——前提一破，统一度量会漏计；`fstate='1'` 且 `fisclear=1` 应为 0 行（现 1 行）——脏行按未缴款判据计入两点位之一（视其 `feffdate` 归属），以自检监控规模。

## 四、同比指标（只挂时期型，每主时间锚至多一条）

| 同比指标 | 近义词 | 基准指标 | 主时间锚（同比窗口） | 行集条件（同基准） |
|---|---|---|---|---|
| 已缴款金额同比（paybook_paid_amount_yoy） | 征收进度同比／征收同比／收缴进度同比／已收缴同比 | 已缴款金额（paybook_paid_amount） | `fdate`（缴款确认日期） | `fstate='3'` |
| 执收到账金额同比（paybook_received_amount_yoy） | 收缴收入同比／执收收入同比／征收收入同比／缴款到账同比／收缴到账同比 | 执收到账金额（paybook_received_amount） | `freceiveddate`（缴款到账日期） | `fstate='3'` 且 `fisreceived=1` |
| 已划拨金额同比（special_account_transferred_amount_yoy） | 已划拨同比／已划转同比／划拨完成同比 | 已划拨金额（special_account_transferred_amount） | `ftransdate`（缴款书宽表·划拨日期） | 专户段判据 |
| 已缴库金额同比（treasury_deposited_amount_yoy） | 已缴库同比／已划库同比 | 已缴库金额（treasury_deposited_amount） | `ftransdate`（缴库宽表·划库日期） | `fstatus='9'` |
| 专户代收收入金额同比（special_account_income_amount_yoy） | 划拨到账同比／专户收入同比／代收收入同比 | 专户代收收入金额（special_account_income_amount；快照指标；同比窗口＝同判据按 `fenterdate` 落区间） | `fenterdate`（缴款书宽表·划拨到账日期） | `fisenter='1'` |
| 国库收入同比（nontax_income_treasury_segment_amount_yoy） | 国库收入同比／国库段收入同比／缴库到账同比 | 国库收入金额·缴款侧（nontax_income_treasury_segment_amount；同比窗口＝同判据按 `fenterdate` 落区间） | `fenterdate`（缴库宽表·缴库到账日期） | `fstatus='9'`（国库段经三键组级对齐回缴款侧取 `fimamt`） |
| 全口径收入金额同比（nontax_income_total_amount_yoy） | 收入同比／非税收入同比／收入总额同比／全口径收入同比（「收入」未加限定词默认本口径） | 全口径收入金额（nontax_income_total_amount） | `fenterdate`（各表，专户＝划拨到账／国库＝缴库到账） | 专户段：`fistransfer='1'` 且 `fisenter='1'`；国库段：`fstatus='9'`（国库段经三键组级对齐回缴款侧取 `fimamt`），两段各自加总 |

## 五、判据书写规则（数据分析 §4.2/§4.4/§5.2 表注，落指标时强制）

1. **数值型字段数值比较**：`fisreceived`、`fisclear` 为 `Nullable(UInt32)`——未到账写 `fisreceived≠1`、未清分写 `fisclear≠1`，禁写字符串比较（`'1'`）。
2. **字符串型字段判空串**：未划拨＝`fistransfer=''`；已划拨未到账＝`fisenter='0'`（不用空串）。
3. **空值语义**：`feffdate=''` 视同未过期（归应缴未缴，保守少报）；`fenterdate` 为空 ⟺ `fisenter='0'`。
4. **动态条件不入固化谓词**：`feffdate＞当前日期` 是问数时的动态过滤，固化谓词只落状态位与段限定。
5. **门控字段**：`fistransfer`/`fstats`/`fisenter` 仅在 `fbgtstyle∈('2','3')` 段有意义（国库行恒空串），判"已划拨"只能用 `fistransfer`，不得用 `fbgtstyle` 反推。
6. **镜像字段取一**：缴库宽表 `fstatus` 与 `fenterstatus` 一一镜像（`'9'↔'1'`、`'2'↔'0'`），判据只取其一，不设重复判据。
7. **双轨字段**：收入语境的区划/单位/资金性质/科目一律取清分后侧（`frecrgncode`、`frecagenidcode`、`frecfundsnaturecode`、`frecsubcode`），与执收侧字段不可混用。

