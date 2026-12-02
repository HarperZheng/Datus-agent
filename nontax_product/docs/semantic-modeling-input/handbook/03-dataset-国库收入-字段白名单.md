> 本文件手工维护（原设计手册 xlsx 导出物；2026-12 起不再维护 Excel，以本目录 md 为准）。

| 字段族 | 字段名 | 中文名称 | 语义要点 · 口径/码值 |

|---|---|---|---|

| 金额 | famt | 缴库拆分行金额（收入金额·缴库口径） | 行级原子金额，SUM直接加总；与fimamt（清分明细行粒度）不得混加；对齐组内可含多个项目，famt不可按项目拆分 |

| 键 | ftransno | 缴库凭证号 | 行键组成部分、三键对齐键之一（02…18位）；=数据集一ftreasuryno |

| 键 | forder | 凭证内行序号 | 行键组成部分；行键(ftransno,forder)≡(ftransno,frecrgncode,fsubcode)，三键全局唯一 |

| 键 | fid | 缴库宽表行主键 | 行级唯一；ClickHouse无DDL唯一约束，属数据分析结论、非DDL声明 |

| 类型 | fishandtrans | 缴库模式 |  |

| 类型 | ftreatype | 缴库类型 | 0实时/1批量/2人工 |

| 类型 | fsublevel | 预算级次代码 | 1中央/2省/3市/4县/5乡 |

| 类型 | fsublevelname | 预算级次名称 |  |

| 类型 | fpaychannel | 执收缴款渠道 | 与数据集一二同名同义（跨集同名字段保留） |

| 单位 | ftaxorgcode | 征收机关代码 |  |

| 单位 | ftaxpayercode | 财政主体编码 | 原列名“纳税人编码”（税收口径命名，实为财政主体） |

| 单位 | ftaxpayername | 财政局名称 | 原列名“纳税人名称” |

| 区划 | frecrgncode | 分入区划编码 | 三键对齐键之一；=数据集一frecrgncode（同名同义：清分后收入区划） |

| 区划 | fchgrgncode | 执收区划编码 | 缴库宽表无执收区划名称列；执收区划名称经对齐键回数据集一取 |

| 项目科目 | fsubcode | 缴库科目编码 | 三键对齐键之一；=数据集一fsubcode（同名同义：收入科目=预算科目）；fitem族缴库宽表无，项目维度经对齐键回数据集一取 |

| 项目科目 | fsubname | 缴库科目名称 |  |

| 账户/银行-收款 | frecacct | 缴库收款账户账号 | 缴库收款账户组（国库收款方），10字段成组使用 |

| 账户/银行-收款 | frecacctname | 缴库收款账户名称 |  |

| 账户/银行-收款 | frecaccttype | 缴库收款账户类型 | 前置报文码域，与数据集一frecaccttype的6国库/2专户/4汇缴/9不同码表 |

| 账户/银行-收款 | frecacctidcode | 缴库收款账户证件号 |  |

| 账户/银行-收款 | frecbankcode | 缴库收款银行代码 |  |

| 账户/银行-收款 | frecbankname | 缴库收款银行名称 |  |

| 账户/银行-收款 | frecbankno | 缴库收款账号 |  |

| 账户/银行-收款 | frecorgcode | 缴库收款国库代码 |  |

| 账户/银行-收款 | frecorgname | 缴库收款国库名称 |  |

| 账户/银行-收款 | frecbankopenname | 缴库收款开户行名称 | 国家金库××库 |

| 账户/银行-付款 | fbankcode | 缴库付款方银行代码 |  |

| 账户/银行-付款 | fbankname | 缴库付款方银行名称 |  |

| 账户/银行-付款 | fpayacct | 缴库付款方账户账号 | 缴库付款方账户组，9字段成组使用 |

| 账户/银行-付款 | fpayacctname | 缴库付款方账户名称 |  |

| 账户/银行-付款 | fpayaccttype | 缴库付款方账户类型 |  |

| 账户/银行-付款 | fpayacctidcode | 缴库付款方账户证件号 |  |

| 账户/银行-付款 | fpaybankno | 缴库付款方账号 |  |

| 账户/银行-付款 | fpaybankopenname | 缴库付款方开户行名称 |  |

| 账户/银行-付款 | fpaybankopenno | 缴库付款方联行号 |  |

| 日期 | fpaydate | 缴款书缴款时间 | 缴款书缴款时间，与收缴清分、专户代收数据集fdate同义同值（同为缴款书缴款日期口径）；缴库环节时间用ftransdate（划库日期）/fenterdate（缴库到账日期）；近义词：缴款时间／缴款日期 |

| 日期 | ftransdate | 划库日期 | 划库过程时间轴；收入统计锚 fenterdate（缴库到账日期）；近义词：划库时间 |

| 日期 | fenterdate | 缴库到账日期（国库口径） | 缴库口径主时间轴；缴库资金到账时点（入库到账）；空值是未到账行；近义词：到账时间（国库口径）／记账时间（国库口径）／缴库到账时间／入库时间 |

| 状态 | fstatus | 缴库状态 | '9'划库成功/'2'未完成 |

| 状态 | fenterstatus | 到账状态 | 与fstatus一一对应（'9'↔'1'、'2'↔'0'） |

| 状态 | fincomestatus | 收入状态 | 0未写收入/1已写国库收入 |

<!-- 数据行数: 41 -->
