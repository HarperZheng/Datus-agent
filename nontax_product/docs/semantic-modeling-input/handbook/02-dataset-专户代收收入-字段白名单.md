> 本文件手工维护（原设计手册 xlsx 导出物；2026-12 起不再维护 Excel，以本目录 md 为准）。

| 字段族 | 字段名 | 中文名称 | 语义要点 · 口径/码值 |

|---|---|---|---|

| 金额 | fimamt | 清分明细金额（收入金额） | 行级原子金额，SUM直接加总、不需要去重；本数据集唯一收入度量（famt/ftotalamt/ftransamt不进）；与数据集一fimamt同源同值 |

| 键 | fpaycode | 缴款书唯一码 | 行键组成部分；数据集二⊂数据集一（行级子集），经行键直连数据集一同一物理行 |

| 键 | fid | 明细主键 | 行键组成部分；与fpaycode联用定位明细 |

| 键 | fcollectid | 汇总单单号 | 行键组成部分（fpaycode, fid, fcollectid） |

| 键 | ftransno | 划拨单号 | 格式 #CZ…23位；资金划出方向单据号；与数据集三ftransno（缴库凭证号02…18位）同名不同义、值域0交集，不得混用 |

| 类型 | fbgtstyle | 资金管理方式（段标识） | 行段过滤条件之一：'2'专户/'3'代收（本数据集行段=fbgtstyle IN ('2','3') AND fisclear='1'） |

| 类型 | frecfundsnaturecode | 收入资金性质代码 | 清分后落值：财政专户管理资金/社会保险基金预算资金等；分入本级专户收入按此分项 |

| 类型 | frecfundsnaturename | 收入资金性质名称 | 清分后落值 |

| 类型 | fbustype | 业务类型 | 1直缴/2汇缴 |

| 类型 | fpaychannel | 执收缴款渠道 | 与数据集一、三同名同义（跨集同名字段保留） |

| 类型 | fpaymentchannel | 缴款渠道 |  |

| 类型 | funits | 计量单位 | 非执收数量 |

| 单位 | frecagenidcode | 收入单位（记账单位） |  |

| 单位 | fchgagencode | 执收单位编码 |  |

| 单位 | fchgagenname | 执收单位名称 | 财政收入（非税）征收责任主体 |

| 单位 | fchgbgtagencode | 预算单位编码 |  |

| 单位 | fchgbgtagenname | 预算单位名称 |  |

| 单位 | fchgfindeptid | 主管部门ID |  |

| 区划 | frecrgncode | 收入区划编码（清分后） |  |

| 区划 | frecrgnname | 收入区划名称（清分后） |  |

| 区划 | fchgrgncode | 执收区划编码 | 钱从哪个区划收进来；与收入区划不可等同 |

| 区划 | fchgrgnname | 执收区划名称 |  |

| 项目科目 | fitemcode | 收费项目编码 | 与fitemname非严格1:1，分项统计以code为准 |

| 项目科目 | fitemidcode | 项目识别码 |  |

| 项目科目 | fitemname | 项目名称 | 与编码非严格1:1 |

| 项目科目 | fsubcode | 收入科目编码 |  |

| 项目科目 | fsubname | 收入科目名称 |  |

| 收入类别 | fincomesortcode | 收入类别编码 |  |

| 收入类别 | fincomesortname | 收入类别名称 |  |

| 账户/银行 | ftransrecacct | 划拨收款账号 | 划拨收款账户组（专户/代收收款方），6字段成组使用 |

| 账户/银行 | ftransrecacctname | 划拨收款账户名称 |  |

| 账户/银行 | ftransrecaccttype | 划拨收款账户类型 |  |

| 账户/银行 | ftransrecacctidcode | 划拨收款账户识别码 |  |

| 账户/银行 | ftransrecbankcode | 划拨收款银行编码 |  |

| 账户/银行 | ftransrecbankname | 划拨收款银行名称 |  |

| 日期 | fdate | 缴款确认日期 | 缴款日期口径，与收缴清分数据集同名同口径；国库收入数据集经fpaydate取缴款时间，与fdate同义同值；近义词：缴款时间／缴款日期 |

| 日期 | freceiveddate | 缴款到账日期（收缴口径） | 收入日期·到账口径；近义词：到账时间（收缴口径）／记账时间（收缴口径）／缴款到账时间 |

| 日期 | fcleardate | 清分日期（可入库口径） | 可入库口径；行段已限定fisclear='1'，与fdate构成业务时间线；近义词：清分时间（不承接「记账／到账／入账」问法） |

| 日期 | ftransdate | 划转日期 | 划拨时点；近义词：划拨时间／划转时间 |

| 日期 | fenterdate | 划拨到账日期（专户代收口径） | 本行资金到账时点；收入主时间轴；近义词：到账时间（专户代收口径）／记账时间（专户代收口径）／划拨到账时间 |

| 状态 | fistransfer | 是否划转 | 发起口径判据，空串=未划转（无'0'取值） |

| 状态 | fstats | 划拨状态 | 1划转已发/7划转失败/9划转成功 |

| 状态 | fisenter | 划拨到账 | fisenter='1'⇒fstats='9' |

| 不收：ftreasuryno（专户/代收不经缴库，无值）；frecacct 组（票面口径留在数据集一）；fchgagen 之外的票侧字段；famt/ftotalamt/ftransamt（票级/汇总级重复金额）。 | 不收：ftreasuryno（专户/代收不经缴库，无值）；frecacct 组（票面口径留在数据集一）；fchgagen 之外的票侧字段；famt/ftotalamt/ftransamt（票级/汇总级重复金额）。 | 不收：ftreasuryno（专户/代收不经缴库，无值）；frecacct 组（票面口径留在数据集一）；fchgagen 之外的票侧字段；famt/ftotalamt/ftransamt（票级/汇总级重复金额）。 | 不收：ftreasuryno（专户/代收不经缴库，无值）；frecacct 组（票面口径留在数据集一）；fchgagen 之外的票侧字段；famt/ftotalamt/ftransamt（票级/汇总级重复金额）。 |

<!-- 数据行数: 44 -->
