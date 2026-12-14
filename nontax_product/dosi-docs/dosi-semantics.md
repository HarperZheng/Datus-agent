# 语义契约

> **来源**: <https://dosi.datus.ai/zh/semantics/>
> **抓取日期**: 2026-12-11
> **说明**: Dosi 官方文档《语义契约》页面的本地 Markdown 存档。内容未做改写，仅调整排版（规则编号加粗、错误码与标识符加代码格式）；"¶"为原页标题符号，已去除。

LOD 的概念见理解 LOD，声明、计权和组合限制见 LOD 编写参考；本页定义共用的查询语义。

Apache Ossie（原 OSI）核心规范刻意把执行语义留作隐含：指标就是一个名字加一段裸 SQL 字符串，关系就是一份列映射，字段可以声明逻辑类型和是否作为时间维度。
本文档是 Dosi 如何填补这些空白的规范性契约。它与引擎一同版本化；**这里的行为变更即破坏性变更**。

规则以 `S-<area>-<n>` 编号，便于在 issue 和测试中引用。

字段和指标均支持 Ossie 核心规范的可选 datatype：String、Integer、Decimal、Float、Boolean、Date、Time、DateTime、DateTimeTz、Opaque，大小写必须一致。它描述表达式结果的类型，不一定是源列类型。类型未知时省略；已知类型不在标准枚举内时使用 Opaque。Decimal 不指定精度和小数位数；DateTime 不含时区，DateTimeTz 通过偏移量或时区信息确定一个时刻。
该声明不会自动添加类型转换、改变指标分类或设置输出显示格式，两种引擎模式都支持。

Dosi 计算聚合参数的类型时，可以复用同一数据集里直接读取物理列的字段声明。例如，数据集 r 的字段 qty 直接读取物理列 raw_qty 并声明为 Integer，另一个字段定义为 next = raw_qty + 1，那么 SUM(r.next) 的类型也是 Integer。声明互相冲突，或标识符的引号可能指向不同的列时，这个物理列的类型保持未定。

**目录**

1. [表达式](#1-表达式)
2. [指标推断](#2-指标推断)
3. [度量（合成产生）](#3-度量合成产生)
4. [列 → 数据集归属](#4-列--数据集归属)
5. [连接](#5-连接)
6. [扇出保护与分支归属](#6-扇出保护与分支归属)
7. [维度、粒度、时间](#7-维度粒度时间)
8. [过滤条件](#8-过滤条件)
9. [数据集](#9-数据集)
10. [字段引用与显式路径](#10-字段引用与显式路径)
11. [明细查询（投影平面）](#11-明细查询投影平面)
12. [错误](#12-错误)
13. [排序](#13-排序)
14. [窗口和细节层次](#14-窗口和细节层次)
15. [结果值](#15-结果值)

## 1. 表达式

**S-EXPR-1** 表达式依次取 `expression.sql`、`OSSIE_SQL_2026` 条目、查询所连数据库方言的条目、`ANSI_SQL` 条目，两种模式相同。别的数据库方言的条目在这个数据库上既不读取，也不转写：在别的数据库上读到这样的表达式，报 `no_sql_dialect`。带这种字段的模型照常加载，只有在别的数据库上读到它的查询报错。MDX/TABLEAU/MAQL 条目会被忽略；只有非 SQL 条目的表达式，对指标来说是编译错误，对字段来说是警告。

**S-EXPR-2** 表达式片段按单个标量表达式解析。除此以外的一切（多个投影项、尾随别名、语句）都是解析错误（这同时也是注入防线：用户文本在引擎的任何地方都不会通过字符串拼接进入 SQL）。`ANSI_SQL` 和厂商条目先按条目自己的方言解析检查，再按作者写的原文发出（S-EXPR-6）。

**S-EXPR-3** Ossie 把表达式里的方言条目列表叫作 `nonportable_dialects`，原来的名字是 `dialects`。Dosi 两个名字都读，规则相同：写了列表就至少要有一个条目，`sql` 和列表至少写一个。同一个表达式两个名字都写，模型加载失败，只保留 `nonportable_dialects` 即可。加载不会改写文件里的键名；Dosi 自己写出的模型文本（比如 `dosi workload check` 建议补充的内容）仍然用 `dialects`。`dosi validate --osi-basic` 调用的上游校验器读的是文件原文，改名之后的 Apache Ossie checkout 只认 `nonportable_dialects`，要通过它的校验就改用新名字（见上游校验）。

**S-EXPR-4** `expression.sql` 条目按 Apache Ossie SQL 读。`::` 类型转换、`INTERVAL`、空的 `IN ()`、聚合括号里的子句（`ORDER BY`、`IGNORE NULLS`、`LIMIT`）报 `unparseable_expression`，消息给出 Ossie 的写法。字段这样写会让模型加载失败；指标这样写只有这个指标失败。D-PARAM 的 `:name` 占位按值读。比 Apache Ossie SQL 多一处：`LIKE`、`ILIKE` 可以带 `ESCAPE` 转义字符，`code LIKE 'A!_%' ESCAPE '!'` 匹配以 `A_` 开头的编码。Dosi 不认识的函数原样交给数据库，窗口函数也一样：`INSTR` 照写 `INSTR`，PostgreSQL 没有这个函数。别的 SQL 的聚合（`ARRAY_AGG`、`ANY_VALUE`），以及带 `DISTINCT` 或 `FILTER` 的 Dosi 不认识的函数，报 `unsupported_aggregate`。

查询的 `where_sql`、`context_filter`，Ossie 查询的 `filter`，以及 DATUS 扩展里的表达式（derive 的 `expr`、`where`，字段的 `lod.expr`）也这样读。Apache Ossie SQL 没有的写法在读入时就失败，消息给出 Ossie 的写法：`::` 类型转换、`INTERVAL`、`x IS TRUE`（改写成 `x = TRUE`）、子查询、聚合括号里的子句。查询里报 `unsupported_filter`，DATUS 扩展里报 `invalid_datus_extension`。名字里有 ASCII 字母、数字、`_` 以外的字符时要加双引号：`"新品收入" > 0`。`CAST` 的类型名按 Apache Ossie 的类型读（`CAST(x AS INTEGER)` 是 64 位）。`validate_ossie_expression` 按读 Ossie 查询 filter 的方式检查，`ESCAPE` 也接受。

字段可以用窗口函数定义。窗口在字段所在数据集的全部行上算，先于查询的条件、时间范围和关联。编译这样的模型会给出警告 `window_field_reads_all_rows`：读这个字段的查询要读整张源表。

- **S-EXPR-5** `expression.sql` 条目里，Apache Ossie 要求的标量函数在每个数据库上都是同一个意思：取日期和时间的部分（`YEAR` 到 `SECOND`、`EXTRACT`、`DATE_PART`，其中 `WEEK` 是 ISO 周，`DAYOFWEEK` 周一为 1），按查询时区取值的 `CURRENT_DATE`、`CURRENT_TIMESTAMP`、`CURRENT_TIME`，读 ISO 文本的 `TO_DATE`、`TO_TIMESTAMP`，周从周开始的 `DATE_TRUNC('unit', x)`，以及 `CONCAT`、`LEFT`、`RIGHT`、`SPLIT_PART`、`LTRIM`、`RTRIM`、`CONTAINS`、`STARTSWITH`、`ENDSWITH`、`REGEXP_LIKE`、`REPLACE`、`TRUNC`、`SIGN`、`LOG10`、`IF`、`IFF`、`NVL2`、`ZEROIFNULL`、`NULLIFZERO`、`TRY_CAST`，以及 Apache Ossie 没有定义、由 Dosi 自己定义的两个函数：`REPEAT(s, n)`，把 s 重复 n 次（n 小于等于 0 时得空串）；`MASK_EMAIL(s)`，取邮箱地址的第一个字符接 `***@***`（整个值不是一个邮箱地址时得 NULL）。其中有些和数据库自己的同名函数结果不同：`SUBSTRING` 按 SQL:2003 算（`SUBSTRING('abcdef', 0, 3)` 得 `ab`，起点在第一个字符之前时不从末尾倒数，长度为负报错）；`LIKE` 区分大小写；`TRIM`、`LTRIM`、`RTRIM` 去掉 ASCII 的六种空白字符，不只是空格；`CAST(x AS INTEGER)` 是 64 位整数，`CAST(x AS FLOAT)` 是 8 字节浮点；数据库没有 `TRY_CAST` 时，报 `dialect_unsupported_feature`，不写成 `CAST`。
- **S-EXPR-6** `ANSI_SQL` 条目和厂商条目按作者写的原文发给数据库，读到它的每个数据库都一样：不翻译，S-EXPR-5 和 S-METRIC-4 的规则不作用在它上面。`a || b` 在 MySQL 上是 MySQL 的意思，PostgreSQL 上 `CAST(x AS FLOAT)` 是双精度，DuckDB 上的 `DAYOFWEEK` 周日是 0；写法数据库不认的，由数据库报错。Dosi 写进原文的只有替换列的内容：带表名的列、指标点名的字段、参数的值。字段的条目只能读本数据集的列。指标的条目必须是单个聚合调用，如 `SUM(…)`、`COUNT(DISTINCT …)`：聚合由 Dosi 写，括号里的参数照原文，不转换类型，整数列的 AVG 就是数据库自己算的平均；聚合按条目方言里的名字认，PostgreSQL 和 DuckDB 条目里的 `STDDEV`、`VARIANCE` 就是 `STDDEV_SAMP`、`VAR_SAMP`。`COUNT(*)` 数 DATUS dataset 键指定的数据集的行。建在这种指标上的过滤、细节层次、窗口和组合照常可用。不是单个聚合调用的指标条目（`SUM(a) / SUM(b)`、`COALESCE(SUM(x), 0)`、`FILTER`、`WITHIN GROUP`），以及读了别的数据集的列的字段，报 `unparseable_expression`，字段在查询读到它时才报；这些要改写成 `expression.sql`。Datus 模式下，带 derive 或 window.base 的指标、带 lod 的字段，条目只是 basic 模式的替代写法，不发出。

## 2. 指标推断

**S-METRIC-1** 指标表达式必须至少包含一次聚合调用。支持的聚合：`SUM`、`COUNT`、`COUNT(DISTINCT x)`、`AVG`、`MIN`、`MAX`，统计聚合 `STDDEV_POP`、`STDDEV_SAMP`、`VAR_POP`、`VAR_SAMP`、`CORR`、`COVAR_POP`、`COVAR_SAMP`、`MEDIAN`，以及 `PERCENTILE_CONT(p) / PERCENTILE_DISC(p) WITHIN GROUP (ORDER BY x)`。其它任何聚合函数都是 `unsupported_aggregate`。`expression.sql` 条目，以及 PostgreSQL、DuckDB 条目里的 `STDDEV`、`VARIANCE` 是样本统计量。样本统计量的值少于两个时得 NULL；`CORR` 的任一列没有变化时也得 NULL。归因可以把这些聚合按指标公式拆；按分组拆时，中位数、百分位和两列统计量会被拒绝。聚合可以带 `FILTER (WHERE …)`：`SUM(x) FILTER (WHERE p)` 只聚合 p 成立的行。

**S-METRIC-2** 分类作用在剥掉括号后的根节点上：

- 单次聚合调用 → **aggregate（聚合型）** 指标；
- agg / agg（两侧都是裸聚合）→ **ratio（比率型）**；
- 其余一切 → **expression（表达式型）**；每棵聚合子树成为一个度量，外围的算术运算照写的保留（包括 `NULLIF`、`CASE` 等）。注意 `SUM(a)/NULLIF(SUM(b),0)` 是表达式型而不是比率型。

**S-METRIC-3** 在指标表达式中被拒绝的写法，均以结构化错误给出：窗口函数（`window_in_metric`）、子查询（`subquery_in_metric`）、嵌套聚合（`nested_aggregate`）、任何聚合之外的列引用（`bare_column_in_metric`）、不作用于任何列的聚合（`SUM(1)` → `bare_column_in_metric`）、多列的 `COUNT(DISTINCT a, b)`，以及对其它指标的引用 —— **指标引用只存在于 DATUS 的 derive 扩展键里**（docs/datus-extensions.md#d-derive），绝不出现在表达式 SQL 中；派生指标的 expression 始终是一份自包含的展开形式。

**S-METRIC-4** 除法从不做整数除法，平均值保留 double 的位数。声明成 Integer、Decimal 的值，以及模型没声明类型的值，求平均得 double；被除数是这种值的除法也得 double。数据库自己对整数或小数求平均、做除法时保留的位数比 double 少的，Dosi 先把值转成 double 再算；Dosi 实测过数据库对两者都保留 double 位数的，不做转换。平均值和商在某个数据库上转不转换，见这个数据库的连接器页面。有效数字超过 15 位左右时，double 比数据库的小数少几位末位。

## 3. 度量（合成产生）

**S-MEASURE-1** 每一次不同的聚合调用都会成为一个名为 `{dataset}_{stem}_{suffix}` 的度量：stem 是聚合参数经渲染并净化后的结果（小写化；任何文字的字母和数字都保留，其余连续段 → `_`，所以 `新品` 和 `老品` 得到不同的名字）；suffix 是 `sum`、`count`、`count_distinct`、`average`、`min`、`max`；`COUNT(*)` → `{dataset}_rows_count`。

**S-MEASURE-2** 度量按签名去重（数据集 + 聚合种类 + 是否 distinct + 归一化后的参数），在同一个指标内和跨指标之间都生效。两个不同的聚合若净化后仍得到同一个名字（比如一个是 `+` 一个是 `-`），绝不会被合并：它们各自改名为 `{dataset}_{stem}_{suffix}_{tag}`，tag 是签名算出的 8 位十六进制，在所有出现的地方都一样。显式名字（D-MEASURE）不会被加 tag，和显式名字撞上仍然报 `measure_name_collision`。

## 4. 列 → 数据集归属

**S-ATTR-1** `dataset.column` 精确解析；限定符必须是数据集名，而列必须是它已声明的字段之一。指标和过滤条件里的列引用的是字段（字段自身也可以是表达式），而不是物理列。

**S-ATTR-2** 裸列名当且仅当恰好有一个数据集声明了同名字段时才能解析；零个 → `unknown_column`，多个 → `ambiguous_column`（并附候选项）。

**S-ATTR-3** 一次聚合内部的所有列必须属于同一个数据集（否则 `cross_dataset_aggregate`）。

**S-ATTR-3′** 唯一的例外：在 `CASE WHEN <guard> THEN <arg> END`（一个 WHEN、没有 ELSE —— D-DERIVE filter 写出的形态）里，聚合归属于 arg 所在的数据集，而 guard 可以读一个该数据集经唯一多对一路径可达的其他数据集 —— 维度侧的标志守卫事实侧的度量（`SUM(CASE WHEN customers.premier_customer THEN orders.margin END)`）。守卫列在编译后的度量里保持限定名，在每一行事实旁被关联（读细节层次时则被广播），永不改变粒度。这个形态可以嵌套：对已带守卫的指标再做 filter，折叠出 `CASE WHEN <p> THEN CASE WHEN <g> THEN <arg> END END`，等同于 `<p> AND <g>`，各层守卫合起来仍只能读那一个数据集。arg 所在数据集到不了的守卫、两个守卫数据集、带 ELSE、或其他任何混用仍是 `cross_dataset_aggregate`；带这种守卫的细节层次 base 是 `not_implemented`。filter 指标的条件读了它的聚合够不到的列时报 `filter_unreadable`，点名这一列。

**S-ATTR-4** `COUNT(*)` 归属到该指标其它度量所在的那个唯一数据集，或者归属到模型里唯一的数据集；否则 `count_star_needs_dataset`。`COUNT(*) FILTER (WHERE …)` 数条件读到的那个数据集的行，条件不读任何列时照上面的规则。basic 模式下，用 `COUNT(*)` 数行的模型级指标（带不带 FILTER 都一样）报 `count_star_needs_dataset`，只有一个数据集的模型也一样：Apache Ossie 没有规定这种聚合数的是哪个数据集的行。

## 5. 连接

**S-JOIN-1** 关系是唯一的 JOIN 来源。边严格按多→一的方向走（from → to），因此沿路径行走绝不会让起点的行数翻倍。JOIN 条件是该关系各列对的等值条件 AND 起来，默认是 LEFT JOIN（多端的孤儿行会存活下来，落进 NULL 维度桶）。关系可以通过 Datus 的 `join_type` 扩展声明为 INNER（丢弃孤儿行，归因语义；docs/datus-extensions.md#d-join）。

**S-JOIN-2** 目标数据集可达，当且仅当恰好存在一条简单路径（按边计：并行的关系算作不同路径）。零条路径 → `no_join_path`；多条 → `ambiguous_join_path`，并把每条候选路径都列清楚。路径最长 6 跳。

**S-JOIN-3** 自关系与成环的行走绝不跟进。

**S-JOIN-4** 声明了 `cardinality: many_to_many` 的关系（Datus D-CONFORM，docs/datus-extensions.md#d-conform）不是连接边：连接图在任一方向都不会沿它行走，把它写进关系路径是 `invalid_relationship_path`。它的列对声明的是同一个维度在两个数据集上的两种拼写 —— 所有这类列对的传递闭包构成一个一致性类 —— 由 S-FAN-7 消费。

## 6. 扇出保护与分支归属

正确性的核心。术语：度量的**归属数据集**（home）指其列所在的数据集；一次查询的**必需集合**（required set）是被 group-by 维度和过滤条件引用到的每个数据集。

**S-FAN-1** 度量的**候选计算基**（candidate evaluation base）：那些同时能到达（S-JOIN-2）该度量归属数据集和整个必需集合的数据集。对重复敏感的聚合（SUM、AVG、COUNT）还被额外限制在各自的归属数据集上：在已经扇出的 JOIN 上计算它们会导致重复计数。COUNT DISTINCT、MIN、MAX 还可以在任何能到达其归属数据集的数据集上计算。

**S-FAN-2** 只要归属数据集本身是候选基，度量就在归属数据集上计算。聚合所写的数据集就是它的行集，所以 `COUNT(DISTINCT dim.k)` 统计的是分组内 dim 的全部实体，无论它单独出现还是与事实表度量组成比率：一个定义只出一个数，与查询里还有什么无关。只有归属数据集到不了必需集合的度量才会移动：把 `SUM(fact.x) / COUNT(DISTINCT dim.k)` 按一个只有 fact 能到达的维度分组时，计数在事实表的 JOIN 之上计算，统计的是事实表观察到的实体，因为没有别的基能服务这个分组。若希望无论怎样分组都统计观察到的实体，改在事实表的外键上聚合：`COUNT(DISTINCT fact.dim_fk)` 归属事实表，永远不会移动。time range 或 metric_time 会把事实表的时间列加入必需集合，所以带时间范围的比率里，维度计数同样跟着事实表走。要移动的度量能移到的数据集不止一个时，跟着条件所在的数据集、或者同一个指标里别的聚合已经用的数据集走；两者都定不下来时报 `ambiguous_join_path`，并列出候选数据集。basic 模式下，只有移动度量才能回答的查询报 `requires_datus_mode`，因为只有 Datus 模式会移动度量：时间范围钉在指标的数据集够不到的列上，或者某个聚合的数据集够不到 metric_time。Datus 模式也回答不了时，报 Datus 模式下的那个错误，比如 `fan_out_risk`。

**S-FAN-3** 落在不同基上的度量各自在独立分支里、按各自基的粒度聚合。各分支按 group-by 列合并：任何一个分支有的分组都是结果里的一行；没有 group-by 键时结果只有一行。

**S-FAN-4** 对重复敏感的度量，若其归属数据集没有任何候选基，而某个数据集能同时到达它的归属数据集和全部 group-by，则是 `fan_out_risk` 错误，并附带重试提示：这时度量只能跨一个会发散的 join 计算，换成对重复不敏感的聚合就能算。没有任何数据集能同时到达两者时，说明两边之间没有关系相连，换什么聚合都没用，不论哪种聚合都报 `no_join_path`。**引擎绝不会悄悄发出一条会重复计数的查询。**

**S-FAN-5** 分组键为 NULL 的行是一个组，凡是按组匹配的地方都这样：几个分支的 NULL 组合并成一行，期间对比能找到 NULL 组自己的上一期，细节层次键为 NULL 的行读在键为 NULL 的那些行上算出的值（见 LOD 参考）。NULL 键在结果里仍是 NULL，`category IS NULL` 这样的条件照常可用。空串和 NULL 是两个组。

**S-FAN-6** 查询的其余部分带来某个分组，而某个指标在这个分组里没有行时（分支里没有这个分组、time_ranges 下某一期没有、平移读到的那个桶没有），各个聚合取没有行时的值，再算表达式：计数读 0，单独出现或在比率、表达式里都一样；SUM、AVG、MIN、MAX 和统计量读 NULL。按地区分组时，`COUNT(orders.id) / COUNT(visits.id)` 在只有访问、没有订单的地区是 0，在只有订单、没有访问的地区是 NULL（除数为零）。指标上的 Datus `fill_nulls_with` 是它取值的一部分，在别的指标读它的地方也一样，对任何种类的指标都适用（docs/datus-extensions.md#d-fill）。补值只在某个分组里这个指标完全没有行时才显示：复合指标里一边没有行的计数在那里仍读 0，所以 `logins + payments` 在有登录、没有付款的那天显示登录数，不显示补值。

**S-FAN-7** 一致性解析按分支进行。若某个 group-by 维度、WHERE 列或时间范围列所在的数据集，分支的基沿多→一的边到不了，它就解析成其一致性类（S-JOIN-4）里位于该基上的那个成员 —— 或者基能到达的唯一那个成员 —— 并按查询的输出名投影，于是各分支仍然按同一列合并（S-FAN-3）。当各事实表的主时间维度构成一个类时，metric_time 也这样解析：每个分支按自己的日期列过滤和分组。粒度截断作用在解析后的列上，并受该列自己的 D-GRAIN 下限约束。只有配对列会这样解析；未配对的列照旧是 `unconformed_dimension` / `no_join_path`。没有一致性类的模型不受影响。

## 7. 维度、粒度、时间

**S-TIME-1** group-by 项写作 `dataset.field` 或唯一的裸字段名；输出列名为 `{field}`，或者在应用了查询时粒度后为 `{field}__{grain}`。输出名重复是错误。

**S-TIME-2** 粒度（day、week、month、quarter、year）只能作用于 `is_time` 实际取值为 true 的字段，把值截到所在日、周、月、季度或年的开始；每个数据库上周都从周一开始。显式 `dimension.is_time` 优先；未声明时，Date、Time、DateTime、DateTimeTz 默认为 true，即使整个 dimension 块都省略也是如此。其他类型或未声明类型时默认为 false。审计时间戳可用 `is_time: false` 排除。此规则在两种模式下都生效。接受 Time 元数据并不代表支持时分秒范围或日以下粒度；当前时间查询仍要求字段值包含日期。

**S-TIME-3** 时间范围是 ISO 日期上左闭右开的 `[start, end)`，在聚合之前编译成 `field >= DATE start AND field < DATE end`，作用对象依次为：显式点名的那个时间维度，否则是 group-by 里唯一的时间项（metric_time 算作一项），否则 —— 在完全没有时间项时 —— 是每个指标各自的主时间维度（S-TIME-5）。只有当 group-by 里同时存在多个时间项时，才仍然需要显式点名（`time_range_needs_dimension`）。

**S-TIME-4** Ossie 核心不携带粒度元数据；原生粒度就是字段表达式产出的那个粒度，除非该字段通过 Datus 的 `time_granularity` 扩展声明了一个（docs/datus-extensions.md#d-grain）—— 那时请求一个严格更细的粒度会是 `grain_too_fine` 错误。核心 datatype 声明逻辑类型，但不描述字符串或整数日期的编码（`'20260101'`、`202601`）。这类字段需要通过 Datus 的 `time` 扩展（docs/datus-extensions.md#d-format）声明存储布局；仅有 String 或 Integer 无法确定解析方式。未声明 time_granularity 时，编码还会提供原生粒度。`datatype: Date` 的时间字段无需 Datus 声明就具有日粒度。窗口指标（同环比／滚动／累计）是消费 S-TIME-5 时间轴的 Datus D-WINDOW 扩展 —— 见 window-extension.md；时间轴表（time spine）在上游仍处于提案阶段。

**S-TIME-5** 每个指标都可以有一个主（聚合）时间维度，其解析顺序为：指标级的 Datus `time_dimension`（docs/datus-extensions.md#d-time），否则取该指标所涉数据集中唯一的那个主时间 —— 一个数据集的主时间是它显式的 time_dimension 扩展，否则是它唯一的 is_time 字段（最后这条推断不读取任何扩展，在基础模式下同样适用）。保留的查询名 `metric_time` 表示按它分组／过滤：在多分支计划中，每个分支都在共享的输出名（`metric_time` / `metric_time__{grain}`）之下代入自己的主时间列，各分支再按这个名字合并，于是彼此无关的事实表会各自对齐到自己的业务时间轴上。无法解析出主时间的指标，按 metric_time 分组时报 `no_primary_time_dimension`；数据集有几个时间字段又一个都没声明时报 `time_axis_ambiguous`，并列出这些字段；只有时间范围时，它读全部数据，结果里会说明（S-FILTER-2）。数据集各有自己主时间的指标（比如跨两张事实表的 compose），按 metric_time 分组时和把成员并排列出一样：每个分支落在自己数据集的时间轴上，按共享的名字对齐。基于它的窗口指标需要一条时间轴，把两张事实表的日期配对（D-CONFORM）就有了。同一底表上的两个指标主时间不同（比如 compose 用一致性维度的月份，成员用自己事实表的月份），每条时间轴会在这张底表上各开一个分支，各自按自己的轴过滤、分组，再像其他分支一样按分组键合并：每个指标的结果都和单独查询时一样，代价是每多一条轴就多扫一次这张底表。模型中一个字面名为 `metric_time` 的字段会被这个保留名遮蔽 —— 请用 `dataset.metric_time` 来限定它。

查询可以只写维度、不写指标。结果是这些维度取值的不同组合，在沿多对一够得到全部维度的那一个数据集上读；没有这样的数据集，或者不止一个，查询报错并说明是哪种情况。没有指标时 metric_time 没有意义：按它分组，或者时间范围要落在它上，报 `no_primary_time_dimension`。

## 8. 过滤条件

**S-FILTER-1** `--where`（`where_sql`）是标量布尔 SQL。它按顶层 AND 拆成若干子条件，每个子条件放到能求值它的位置上。依据是这个位置上有哪些列，而不是猜测意图：

- 引用了所选指标的子条件筛选结果行：所有指标、窗口层级和 compose 都算完之后，order_by / limit 之前生效，所以「高于 X 的分组里取前 10」就是字面意思。子条件也可以用结果里的列名指向指标列：绑定列（`moving_avg__n_3`，见参数化指标），或者 time_ranges 下某一期的列 `{metric}__{tag}`；
- 在窗口查询里，只引用分组维度的子条件也筛选结果，保留下来的行保持全体参与计算时得到的名次、分区行数和权重；
- 其余子条件（引用了未参与分组的字段，或按粒度分组的时间字段）在聚合之前筛选输入行，在每一个分支里都生效。列按 S-ATTR 规则解析；过滤条件涉及的数据集会像维度一样 JOIN 进每个分支。分支里带有固定粒度汇总时（D-LOD），这类子条件是维度筛选：在汇总算好之后应用，从不约束汇总本身。

非窗口查询里，分组维度上的条件仍留在输入端：对分组键先筛后聚合和先聚合后筛，得到的行和值完全相同，而放在输入端能裁剪扫描。引用优先按字段解析，所以即使某个指标与字段同名，已有的条件也不会换位置。

**S-FILTER-2** `context_filter` 是行级 SQL，永远筛选输入，也就是窗口排名、计数、加权所用的人群。同一个条件在两处回答的是不同的问题：`where_sql: "market = 'North'"` 看的是华北在所有市场里的名次，`context_filter: "market = 'North'"` 是只让华北参与排名。时间范围（time_range / time_ranges）也在这个位置；窗口需要回看时会放宽扫描范围，算完窗口再裁回请求的边界，所以它是计算窗口，不是展示范围。这两者都是固定粒度汇总的上下文，汇总就在它们筛过的行上计算，所以都不能引用 LOD 的值（`unsupported_filter`）。

上下文层进入查询的每一个组成部分：每个聚合指标的分支，以及指标、维度、条件读到的每一个固定粒度汇总。每个部分在自己的来源表上解读它：

- 时间范围是这次查询的统计期。每个部分把它落在自己数据集的主时间上（S-TIME-5）：基于另一张表的汇总，按那张表自己的日期取统计期，而不是宿主表的日期。数据集没有时间字段的部分（快照表、映射表）读全部数据，并给出告警 `time_axis_missing`；有多个时间字段又没声明的部分被拒绝（`time_axis_ambiguous`，请声明它的 time_dimension）。钉在某一列上的时间范围（time_range.dimension）落在这一列上，只要这个部分读得到它：在自己的数据集上、经多对一关联可达、或者是一致性配对的另一端。读不到时，如果被钉的列正是它所在数据集的主时间（这时它表示统计期，而不是某一张表的日期），这个部分就在自己的时间字段上取统计期；否则跳过。
- context_filter 的每个子条件，按同样三种方式，作用于能读到它全部列的每一个部分。读不到的部分跳过这个子条件，并给出告警 `context_skipped`；没有任何部分读得到的子条件被拒绝（`context_unreadable`）。

where_sql 不属于上下文层：它筛选各分支的行，从不进入固定粒度汇总（S-FILTER-1）。这和 Tableau 的运算顺序一致：统计期和 context_filter 相当于上下文筛选器，FIXED 细节层次在它筛过的行上计算；where_sql 相当于维度筛选器，FIXED 不受它影响。所以，不该跟着统计期走的 fixed 值（比如客户全部历史中的首次下单），把查询的日期写在 where_sql 里、用主表自己的日期，而不是写在 time_range 里：日期只挑选指标计数的行，所有汇总都不受限制。声明了存储格式的时间字段（D-FORMAT）不能写在 where_sql 里比较；模型里有按原样读存储列的字段时，改用那个字段，并按存储的写法给日期（`'20240101'`）。

**S-FILTER-3** 被拒绝的写法：子查询、窗口函数和绑定参数（`unsupported_filter`）；内联聚合（`aggregate_in_where`，应声明为指标再按名引用）；查询没有选择的指标（`result_filter_metric_not_selected`）；一个子条件同时引用指标和未分组的字段（`result_filter_unprojected`，它没有可放的位置，请把字段加入分组，或拆成两个子条件）。

**S-FILTER-4** 对大多数指标，三个位置算出的数相同。只有当一个值依赖它所在分组以外的行时才有区别，这个值可以在指标本身，也可以在它依赖的任何部分（compose 成员、窗口的 base、filter 的 base、表达式读到的 fixed 字段）：

| 部分 | 各位置的作用 |
|---|---|
| fixed 指标或字段 | time_range 和 context_filter 会缩小它，where_sql 不会；针对 fixed 值本身的条件放 where_sql |
| include、exclude 粒度 | 三个位置都会缩小它 |
| 期间偏移（上月、同比） | 日期放 time_range，扫描会为回看往前扩；放 where_sql 会截掉回看，比较值为空 |
| 每期重新累计的窗框（月初至今） | 同期间偏移 |
| 不重置、按时间排序的窗框，或按时间取第一个、第 n 个值 | 三个位置结果相同，前几期只读到范围内的数据 |
| 依赖参与人群的值：排名、分桶、按值排序的窗框、整分区计数 | where_sql 条件字段参与分组时，值在全体中计算；context_filter 在子集内计算 |

**S-FILTER-5** 条件不会被悄悄丢掉。每一次编译、执行的结果都带 warnings，每一条有 `code`、`message` 和它涉及的部分 `part`（分支用它计算的指标名表示，汇总用它的 fixed 字段表示）：`context_skipped`（某个部分读不到 context_filter 的一个子条件，或读不到被钉住的时间列）、`time_axis_missing`（某个部分的数据集没有时间字段，统计期不作用于它）、`empty_time_window`（固定粒度汇总的统计期和同一列上的 context_filter 条件没有交集，一天都不剩）。先 dry run 核对这些，再看数字。

explain 会显示每个位置：结果行上的条件是计划顶上的 `Filter{Result}`，输入行上的条件是读它的聚合下面的 `Filter`。

## 9. 数据集

**S-DATA-1** 含有空白字符的 source 视为内联查询，按派生表读；否则视为表引用，按 `.` 切分成最多 catalog.schema.table 三段。标识符加引号尚不支持。内联查询按作者写的原文发给数据库，写法、注释和换行都照留，只去掉查询前后的分号。数据库的连接器页面没有确认能在派生表里跑 WITH 的，查询最外层 WITH 的定义换个名字挪到整条语句前面，更深一层的 WITH 报 `not_implemented`。

**S-DATA-2** 查询不会把一个数据集和它自己连接，每个数据集只沿一条路径读（S-VIA-5）。

## 10. 字段引用与显式路径

两个查询平面用同一段代码解析字段引用。

**S-VIA-1** 引用有三种写法：`field`、`dataset.field`、`relationship[.relationship…].field`。首段先按数据集名匹配，所以模型里若有关系与数据集同名，原有引用仍解析到数据集——新增这种写法不会改变任何既有引用的含义。

**S-VIA-2** 关系前缀引用逐条边点名自己的连接路径。这些边必须首尾相接（每条边从上一条抵达的数据集出发）、不得重复访问某个数据集，并受图本身的 6 跳上限约束。否则报 `unknown_relationship` / `invalid_relationship_path`。三段及以上的引用，首段既不是数据集也不是关系时同样报 `unknown_relationship`，条件、分组和投影里都一样，指标查询和明细查询也一样。候选是路径能起步的关系：明细查询是从 from 出发的关系，指标查询是全部关系。

**S-VIA-3** 指标查询的分支基础数据集在解析之后才确定，所以命名路径会把它钉死：基础数据集必须是路径首条边的 from。两条命名路径起点不一致是错误；起点无法承载该查询的度量同样是错误。

**S-VIA-4** 过滤条件接受全部三种写法，路径长度不限。三段及以上的引用不是 SQL 意义上的列——它按结构体字段访问解析——所以计划器把它和普通列分开解析。过滤条件里的每一个引用都必须对着模型解析成功，否则整条过滤被拒绝；没有任何引用能未经校验地进入生成的 SQL。条件里的列、时间范围的 dimension 没写路径，而查询在别处点名了到这个数据集的关系路径时，沿这条路径读。

**S-VIA-5** 一次查询抵达每个数据集只走一条路径。会经两条路径到达同一个数据集的查询报 `not_implemented`，明细查询和指标查询一样，绝不返回两列悄悄读同一批行的值。报错点名这个数据集和两条路径，候选就是这两条路径。

## 11. 明细查询（投影平面）

**S-SELECT-1** `from` 固定结果粒度：一行输出对应该数据集的一行。其余数据集只沿多→一的边抵达（S-JOIN-1），所以路径上没有任何连接能让根的行数变多。只能逆向抵达的数据集报 `detail_fanout`，其 `suggested_retry` 给出能在更细粒度上回答该问题的根。

**S-SELECT-2** 必需集合 = 投影、过滤列、时间范围点到的全部数据集。它们都会被连接；只有投影成为输出列。

**S-SELECT-3** 输出列名 = 引用去掉 from 前缀、其余每个 `.` 换成 `__`，施加粒度时再接 `__{grain}`。根字段保持裸名，其余带上路径。两个字段产生同一列名报 `duplicate_output_name`。

**S-SELECT-4** 明细查询只投影行级字段。投影里出现指标名报 `metric_in_detail_query`；where 里出现聚合报 `aggregate_in_where`（S-FILTER-2）。

**S-SELECT-5** 不写 dimension 时，时间范围落到根数据集的主时间维度（D-TIME）；没有则落到投影里唯一的时间字段；再没有就报 `time_range_needs_dimension`。

**S-SELECT-6** 排序键必须是已投影的输出列（`unknown_order_key`），NULL 的位置按 S-ORDER-2。limit 默认 100，执行查询的接口面都截到 10000；在 Python、REST、MCP 上只编译时，更大的 limit 按请求写。行总是按同一个顺序排：先按查询写的排序键，再依次按每个输出列，有没有 distinct 都一样，所以截断在每个数据库上留下的行相同。类型是 Opaque 的列（JSON、数组）不参与补齐，只在这种列上不同的行先后不定。

**S-SELECT-7** context_filter 在 from 的行读得到时筛这些行，还落到查询读到的、读得到它的每个 fixed 汇总上，包括另一个汇总的 base 再读到的汇总。行读不到、汇总读得到的条件，在行上跳过（`context_skipped`），照常落到那个汇总上。只有行和所有汇总都读不到时才报错：落在 from 只能逆着关系方向到达的数据集上报 `detail_fanout`，和投影读到那里一样，提示改用哪个数据集作 from；from 完全到不了的报 `context_unreadable`。

**S-SELECT-8** 明细查询在 Datus 模式下运行。basic 模式下的明细查询报 `requires_datus_mode`。

## 12. 错误

**S-ERR-1** 每个编译／查询错误都带有一个稳定的 snake_case `code`、一条给人看的 `message`、涉及到的名字、当一个错误引用存在备选时给出的 `candidates`，以及当某种改写能成功时给出的 `suggested_retry`。`--format json` 会输出完整结构。错误文本不是稳定 API；错误码才是。

**S-ERR-2** 目标数据库表达不了的构造报 `dialect_unsupported_feature`，点名写不出的是什么，不会写成数据库不认的形式。每个数据库的连接器页面列出在那里会报错的构造。

### 暂不支持的查询

下面这些查询报 `not_implemented`（另写了错误码的除外），什么也不执行：

- 几种窗口写法，列在窗口指标里；
- 细节层次套在 compose 上，而声明了不同补值（fill_nulls_with）的成员、或者一个有补值一个没有的成员读同一个计数；
- exclude 或 fixed 套在 compose 上，而带补值的成员要按新粒度重算几个聚合，其中有一个是计数；
- 查询读到一个既读 LOD 值、又含窗口函数的计算字段，不论读在哪里；
- 读关联数据集上 LOD 字段的明细查询，报错点名应该改作根的数据集（见 LOD 参考）；
- 经两条关系路径到达同一个数据集的查询（S-VIA-5）；
- 已弃用的 attribute 工具（`dosi attribute`、`POST /v1/query/attribute`、`Engine.attribute`），请改用 attribute-metrics 和 attribute-dimensions；
- Snowflake、Inceptor 上的任何查询；
- MongoDB 上的任何查询，报 `dialect_unsupported_feature`；
- Spark Thrift Server 连接（`server_type: spark`，见 Hive）上的查询：能编译，执行时报 config。

## 13. 排序

**S-ORDER-1** 指标查询的排序键是一个指标或一个分组项，可以写输出列名，也可以照查询里的写法；也可以用结果里的列名指向指标列：绑定列（`moving_avg__n_3`）或者某一期的列（`moving_avg__n_3__jan`）。明细查询的排序键是已投影的列（S-SELECT-6）。其他名字报 `unknown_order_key`。`desc: true` 表示降序。

**S-ORDER-2** 不论升序还是降序，NULL 都排在最后，每个数仓都一样。在排序键上写 `nulls: first` 则排在最前；CLI 上写 `--order "-revenue nulls first"`。各数仓自己的默认并不一致，Dosi 在需要的地方写明位置，所以即使排序键对一部分行是 NULL，limit 在每个数仓上留下的也是同一批行。字符串排序键是例外：字符串比较、分组和极值都采用数据库的排序规则，不同数据库对大小写、重音和尾随空格的处理可能影响分组结果，也可能影响 limit 保留哪些行。结果本身按字符串键排序时，在 PostgreSQL、GaussDB、DuckDB、MySQL、TiDB、SQL Server 上不论排序规则都按码点排；其他数仓按它自己对文本的排序。模型省略 order.nulls 时，窗口的排序同样不跟数仓默认走：NULL 当作最大的值，升序排在最后，降序排在最前。

## 14. 窗口和细节层次

**S-WIN-1** 按时间排序的窗口只在基础指标有数据的分桶上计算，自己不带来行：n 个分桶的窗框往回看 n 个日历桶，取其中有数据的；平移读的是正好平移到的那个桶，那里没有行时读基础指标在没有行时的值。规则见窗口指标。

**S-LOD-1** 细节层次在基础指标一行都没有的分组上，固定字段在没有行的对象上，读基础指标在没有行时读到的值：声明了 fill_nulls_with 就读补值，否则计数读 0，其他读 NULL。对固定字段来说，键为 NULL 的行自成一组（S-FAN-5）。指标按某个数据集上的固定字段分组或筛选，而指标的行沿多对一够不到这个数据集时，报 `lod_host_unreachable`。规则见 LOD 编写参考。

## 15. 结果值

在连接器页面写明的数仓上，结果值按输出列的逻辑类型返回，不跟着驱动的类型走：

- 布尔值就是布尔值，不管数仓用什么形式存它。
- 按天及更粗粒度分的时间桶是日期（2023-12-01，不带零点时间）。时间和日期时间最多保留六位小数秒，末尾的零不输出。
- 带时区的时间戳是 UTC 下的时刻，带偏移量（2024-01-05 13:45:30.5+00:00）。
- 精确小数保留小数位：JSON 里是小数文本（`"1690.00"`），Python 里是 `decimal.Decimal`，Arrow 里目前是字符串列。浮点列总是浮点数。
- 列的类型装不下的值报 driver 错误，不做猜测；Integer 列的值超出 64 位范围时报 `integer_overflow`。
