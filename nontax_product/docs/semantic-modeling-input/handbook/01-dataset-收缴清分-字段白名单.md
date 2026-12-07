> 本文件手工维护（原设计手册 xlsx 导出物；2026-12 起不再维护 Excel，以本目录 md 为准）。

| 字段族 | 字段名 | 中文名称 | 语义要点 · 口径/码值 |

|---|---|---|---|

| 金额 | ftotalamt | 缴款书金额/票面金额 | 同一fpaycode内恒定、明细行上重复；求和须按fpaycode去重；缴库宽表同名ftotalamt为黑名单列，不进数据集三 |

| 金额 | famt | 缴款书明细金额 | 求和基本单位；按（fpaycode，fid）去重，同票Σfamt=ftotalamt；数据集三同名famt为缴库拆分行金额（缴库行粒度），与fimamt不得混加 |

| 金额 | fimamt | 清分明细金额 | 行级原子金额，唯一可在缴款书宽表行级直接SUM的金额；Σfimamt同一fid=famt；数据集二唯一收入度量与本字段同源同值 |

| 键 | fpaycode | 缴款书唯一码 | 一笔缴款一个码；与fpid严格1:1但取值不同；数据集二同名同义；缴库侧无实例（黑名单），经三键对齐回一取 |

| 键 | fid | 明细主键 | 定位明细必须（fpaycode，fid）联合；行键组成部分 |

| 键 | ftreasuryno | 缴库凭证号（tip缴库单号） | 三键对齐键之一：=数据集三 ftransno；仅国库行（fbgtstyle='1'）有值，专户/代收行全空 |

| 键 | ftransno | 划拨单号 | 格式 #CZ…23位；与数据集三ftransno（缴库凭证号02…18位）同名不同义、值域0交集 |

| 键 | fcollectid | 汇总单单号 | 汇总单唯一标识；行键组成部分 |

| 类型 | fbustype | 业务类型 | 1直缴/2汇缴 |

| 类型 | fpaymentchannel | 缴款渠道 |  |

| 类型 | ffundsnaturecode | 资金性质代码 | 缴款书侧，决定按哪套规则清分 |

| 类型 | ffundsnaturename | 资金性质名称 |  |

| 类型 | funits | 计量单位 | 非执收数量 |

| 类型 | fbgtstyle | 资金管理方式 | 1国库/2专户/3代收/4其他；段标识：数据集分叉字段，「一·国库」=fbgtstyle='1' |

| 类型 | fpaychannel | 执收缴款渠道 | 与数据集二、三同名同义（跨集同名字段保留） |

| 类型 | fincomesortcode | 收入类别 | 仅执收侧有，清分侧场景经关联键回取 |

| 类型 | fincomesortname | 收入类别名称 |  |

| 类型 | frecfundsnaturecode | 收入资金性质代码 | 清分后落值，fimamt非空行同步非空 |

| 类型 | frecfundsnaturename | 收入资金性质名称 | 清分后落值 |

| 单位 | fchgagencode | 执收单位编码 | 对外展示 |

| 单位 | fchgagenidcode | 执收单位识别码 | 内部唯一键；1个编码对应多个识别码，识别码→编码单射 |

| 单位 | fchgagenname | 执收单位名称 | 财政收入（非税）征收责任主体，负责项目管理、款项收取、资金上缴 |

| 单位 | faccagencode | 开票单位编码 | 对外展示 |

| 单位 | faccagenidcode | 开票单位识别码 | 内部唯一键 |

| 单位 | faccagenname | 开票单位名称 | 财政票据开具主体，负责票据申领、开具、保管与核销；问“谁开的票”用本组字段 |

| 单位 | fchgbgtagencode | 缴款书的预算单位编码 |  |

| 单位 | fchgbgtagenname | 缴款书预算单位名称 |  |

| 单位 | fchgfindeptid | 主管部门ID |  |

| 单位 | frecagenidcode | 清分后的收款单位id | 清分规则分出的收款方（收入单位/记账单位）；问“本单位收入”按此统计 |

| 账户/银行 | frecacct | 缴款书票面收款账号 |  |

| 账户/银行 | frecacctname | 缴款书票面收款账户名称 |  |

| 账户/银行 | frecbankcode | 缴款书票面收款银行编码（总行） |  |

| 账户/银行 | frecbankname | 缴款书票面收款银行名称（总行） |  |

| 账户/银行 | fpaybankcode | 缴款人缴款银行编码（总行） | 原代理银行 |

| 账户/银行 | fpaybankname | 缴款人缴款银行名称（总行） |  |

| 账户/银行 | frecaccttype | 执收侧收款账户类型 | 6国库/2专户/4汇缴/9其他 |

| 区划 | fchgrgncode | 缴款书执收区划编码 | 钱从哪个区划收进来；与收入区划不可等同 |

| 区划 | fchgrgnid | 缴款书执收区划ID |  |

| 区划 | fchgrgnname | 缴款书执收区划名称 |  |

| 区划 | frecrgncode | 清分后的收入区划编码 | fimamt非空行同步非空；三键对齐键之一：与数据集三同名同义（分入区划） |

| 区划 | frecrgnname | 清分后的收入区划名称 | fimamt非空行同步非空 |

| 项目科目 | fitemcode | 收费项目编码 | 与fitemname非严格1:1，分项统计以code为准 |

| 项目科目 | fitemidcode | 项目识别码 |  |

| 项目科目 | fitemname | 项目名称 | 与编码非严格1:1 |

| 项目科目 | fsubcode | 收入科目编码 |  |

| 项目科目 | fsubid | 收入科目Id |  |

| 项目科目 | fsubname | 收入科目名称 |  |

| 项目科目 | frecsubcode | 清分后收入科目编码 | fimamt非空行同步非空 |

| 项目科目 | frecsubname | 清分后收入科目名称 | fimamt非空行同步非空 |

| 关联票 | fcomcbillbatchcode | 关联电子票代码 |  |

| 关联票 | fcomcbillid | 关联电子票识别码 |  |

| 关联票 | fcomcbillno | 关联电子票号 |  |

| 日期 | ffilldate | 缴款书开具日期 | 开票时点；开票日期／开具时间 |

| 日期 | fdate | 缴款确认日期 | 缴款书缴款日期，缴款时间／缴款日期；国库收入数据集经fpaydate取缴款时间，与fdate同义同值。 |

| 日期 | freceiveddate | 缴款到账日期（收缴口径） | 到账时间（收缴口径）／记账时间（收缴口径）／缴款到账时间 |

| 日期 | feffdate | 缴款书有效期 | 非发生时间，不得用于时间统计； |

| 日期 | fcleardate | 清分日期（可入库口径） | 与fisclear、fimamt完全自洽，可作“已清分”判据；可入库口径；近义词：清分时间（不承接「记账／到账／入账」问法） |

| 状态 | fstate | 缴款书状态 | 1正常未缴/2已作废/3已缴款确认 |

| 状态 | fisreceived | 缴款书资金是否到账 | 银行口径 |

| 状态 | fisclear | 是否清分 | 0未清分/2清分中/1已清分 |

<!-- 数据行数: 60 -->
