# 参数化指标（D-PARAM）

> **来源**: <https://dosi.datus.ai/zh/parameterized-metrics/>
> **抓取日期**: 2026-12-11
> **说明**: Dosi 官方文档《参数化指标》页面的本地 Markdown 存档。内容未做改写，仅调整排版（标题层级、表格、代码块还原；规则中的错误码与标识符加代码格式）。原页面"查询时绑定"一节为 CLI / REST·MCP / Python 标签页，存档收录了提取到的 CLI 与 REST/MCP 两个变体。"¶"为原页标题符号，已去除。

revenue_1m_avg、revenue_3m_avg、revenue_6m_avg 其实是同一个指标问了三遍。按宽度各建一个，数量会不断膨胀：每加一种宽度就多一个指标要定义、要评审、要和兄弟指标保持一致；看板上写着"移动平均"，读的人还得先弄清是哪一个。

参数化指标把宽度本身声明成带类型的查询时参数。指标只有一个 moving_avg，宽度由查询决定：

> 这个参考示例需要先定义 sales 数据集（包含主时间字段、region 和 amount）、amount_total = SUM(sales.amount) 指标，以及下文的 moving_avg 指标。2024 年 11 月至 2025 年 4 月，east 区域每月合计依次为 10、20、30、40、50、60。这里的 model.yaml 和 sales.duckdb 是示意输入，不是发布包附带的文件。需要完整可运行的入门流程，请先看第一条指标查询。

```bash
$ dosi --model model.yaml query --metrics amount_total,moving_avg \
    --group-by metric_time:month --where "sales.region = 'east'" \
    --order metric_time__month --param n=1,3,6 --execute --db sales.duckdb
metric_time__month amount_total moving_avg__n_1 moving_avg__n_3 moving_avg__n_6
2024-11-01 00:00:00 10 10 10 10
2024-12-01 00:00:00 20 20 15 15
2025-01-01 00:00:00 30 30 20 20
2025-02-01 00:00:00 40 40 30 25
2025-03-01 00:00:00 50 50 40 30
2025-04-01 00:00:00 60 60 50 35
6 rows
```

参数填的是指标声明里一个带类型的洞，不是 SQL 文本。参数带类型和取值域，所以模型对该参数允许的每一个取值都成立；绑定既跨不出取值域，也无从往编译出的 SQL 里注入任何东西。取值域就是治理边界：它规定这个指标允许是哪些口径。

本页是该功能的参考文档，也是 D-PARAM 扩展键 params 的规范：哪些位置可以参数化、怎么声明、怎么绑定、边界在哪。它所在的 DATUS 条目，以及所有键共用的 v / requires 规则，见信封一节。

## 参数可以改变什么

参数只能填下面这七个洞，此外没有别的位置：

| 槽位 | 控制什么 | 声明位置 | 类型 |
|---|---|---|---|
| `rolling.periods` | 滚动窗口的宽度 | type: rolling 下的 window.periods | int，取值域 ≥ 1 |
| `frame.preceding` | 通用窗框向前看多少个桶 | window.frame.preceding | int，取值域 ≥ 0 |
| `offset.count` | 对比向前推多少个周期 | window.offset.count（对象写法；`"1 month"` 糖不接受参数） | int，取值域 ≥ 1 |
| `rank.buckets` | ntile 的分桶数 | window.rank.buckets | int，取值域 ≥ 1 |
| `value.n` | nth_value 读第几个位置 | window.value.n | int，取值域 ≥ 1 |
| `filter.literal` | 派生过滤指标谓词里的字面量 | type: filter 的 derive 的 where | int、float 或 string |
| `field.literal` | 字段表达式里的字面量 | 字段自己的 params（见下） | int、float 或 string |

五个窗口槽位都是计数，只接受整数，且取值域必须声明一个不低于槽位自身下限的下界。filter.literal 和 field.literal 三种类型都可以（`region = :r`、`amount > :t`、`datediff_pay < :n`）。当它单独构成 IN 的值列表时（`color IN (:colors)`），还可以取一组值，也就是多选参数。

其余内容都在建模时定死。在指标 expression、没有 params 的字段、查询的 where_sql 或任何其他扩展键里引用参数一律报错，不会悄悄渲染成字面量。**维度、粒度、聚合函数、方言都不能参数化。**

## 声明参数

参数声明在指标上，写进 DATUS 扩展条目的 params 列表，和它要填的 window 或 derive 载荷并列。窗口槽位用 `{"param": "<名字>"}` 引用，过滤谓词里用 `:<名字>`。

```yaml
metrics:
  # A rolling width as a parameter: `moving_avg` at n=3 is the classic
  # 3-month moving average; n=[1,3,6] is three columns in one query.
  - name: moving_avg
    description: n-month rolling average (n is a query-time parameter)
    expression:
      sql: "SUM(sales.amount)"
    nonportable_extensions:
      - vendor_name: DATUS
        data:
          {"v": "1.5",
           "params": [{"name": "n", "type": "int", "default": 3, "min": 1, "max": 12,
                       "description": "trailing window width in buckets of the queried grain"}],
           "window": {"type": "rolling", "function": "avg", "periods": {"param": "n"}}}

  # A filter literal as a parameter. The authored expression is the default
  # (n = 7) instantiation — the two must agree.
  - name: paid_within_n
    description: Payments within the first n days after registration
    expression:
      sql: "SUM(CASE WHEN base.datediff_pay < 7 THEN base.sum_pay_amount END)"
    nonportable_extensions:
      - vendor_name: DATUS
        data:
          {"v": "1.5",
           "params": [{"name": "n", "type": "int", "default": 7,
                       "allowed": [1, 3, 7, 14, 30, 60, 90, 180],
                       "description": "days since registration, exclusive upper bound"}],
           "derive": {"type": "filter", "base": "pay_total", "where": "datediff_pay < :n"}}
```

params 的每一项包含：

| 字段 | 必填 | 含义 |
|---|---|---|
| `name` | 是 | `[a-z][a-z0-9_]*`，在指标内唯一；查询按这个名字绑定 |
| `type` | 是 | int、float 或 string |
| `default` | 是 | 查询没绑定时用的值，必须落在取值域内 |
| `multiple` | 否 | 为 true 时，取值是一组非空的 type 类型值（多选参数） |
| `allowed` | 二选一 | 合法值的显式清单 |
| `min` / `max` | 二选一 | 闭区间，两端各自可省 |
| `max_items` | 否 | 配合 multiple，一组最多几个值 |
| `description` | 否 | 会出现在目录里；写给将来读它的 Agent 看 |

allowed 和 min/max 互斥。string 参数不接受 min/max。任何类型的参数都可以完全不写取值域，比如按列的存储格式书写的日期、模型无法穷举的编码，这时仍能编译，但会给出 `datus_param_unbounded` 警告。不设取值域的字符串参数依然按带引号的字面量绑定，不会当作 SQL 文本拼进去：它放宽的是查询能问什么，而不是能注入什么。能列出取值时，仍然优先写 allowed。声明了却没有任何槽位引用的参数给出 `datus_param_unused` 警告。

一个参数可以填多个槽位，一个谓词里也可以有多个参数（`datediff_pay < :n AND platid = :plat`）。只由参数构成的谓词（`:n < 7`）会被拒绝——过滤条件仍然必须作用在列上。

声明了参数但查询时没绑定的指标，行为和不带参数的指标完全一致，连生成的 SQL 都一样：编译后的模型按每个参数的默认值实例化。对 filter 槽位，作者写的 expression 必须就是默认值下的那个写法（上面的 `< 7`），D-DERIVE 的等价检查把两者绑在一起。绑定一个值，会重新物化出与手写字面量完全相同的度量 —— n = 30 的 paid_within_n 与手写的 `SUM(CASE WHEN datediff_pay < 30 …)` 共用基础 CTE 里的同一列。

**派生指标继承成员的参数**：若 `ltv = paid_within_n / new_user_cnt`，则 ltv 自己不声明也接受 n。建立在这类指标上的 filter 也一样：在 ltv 上按 `platid = 1` 过滤的指标同样接受 n，绑定会作用到条件折进的那个聚合（n = 30 时是 `datediff_pay < 30 AND platid = 1`）。

## 多选参数

有些筛选条件判断的是"属于每次查询挑出的那些值之一"：商品可能的颜色、报表点名的商品编号。这类条件用一个取值为一组值的参数来表达。声明时写 `multiple: true`，并让它单独构成 IN 的值列表：

```yaml
- name: items_in_colors
  description: Item versions in one of the picked colours
  expression:
    sql: "COUNT(CASE WHEN item.i_color IN ('blanched', 'burnished', 'slate') THEN 1 END)"
  nonportable_extensions:
    - vendor_name: DATUS
      data:
        {"v": "1.13",
         "params": [{"name": "colors", "type": "string", "multiple": true,
                     "default": ["slate", "blanched", "burnished"],
                     "allowed": ["almond", "antique", "blanched", "burnished", "navy", "red", "slate"],
                     "max_items": 20,
                     "description": "colours an item version may have"}],
         "derive": {"type": "filter", "base": "item_count", "where": "item.i_color IN (:colors)"}}
```

声明遵守以下规则：

- `:colors` 每次出现都必须单独构成 IN 的值列表：`x IN (:colors)` 或 `x NOT IN (:colors)`。写成 `x = :colors`、`x IN (:colors, 'navy')` 或放进窗口槽位都会报错。
- allowed、min、max 对每个元素分别检查。max_items 限制一组的大小。一组最多 1000 个值，这是 Oracle 能接受的最长 IN 列表。
- default 是非空数组。每一组值都会排序、去重，所以同一组值总是生成同样的 SQL。作者写的 expression 要按这个顺序列出默认值（上例是 `'blanched', 'burnished', 'slate'`）；顺序不对时，`derive_expression_mismatch` 会写出它期望的列表。
- 对应的洞是 filter.literal 和 field.literal。多选参数可以用在过滤指标、基于它的 compose 以及这两者上的 filter，字段自己的参数、固定粒度字段的 base，以及派生子类型的 concept_params 上。

数组是什么意思，由声明决定。对普通参数，`[a, b]` 是两列；对 multiple 参数，它是一组值。所以要一组一列，需要再套一层数组：

| 参数种类 | 一列 | 每组一列 |
|---|---|---|
| 普通参数 | `{"n": 3}` | `{"n": [1, 3]}` |
| multiple: true | `{"colors": ["slate", "navy"]}`：属于其中任一个的行。单独一个 `"slate"` 按 `["slate"]` 处理 | `{"colors": [["slate"], ["navy", "red"]]}` |

命令行上，一个 `--param` 就是一个数组：`--param colors=slate,navy` 是一组值，每重复一次 `--param colors=…` 就多一组（`--param colors=slate --param colors=navy,red` 是两列）。普通参数重复写会报错。

一组值的列名后缀，是排序后各元素的标识用 `_` 连起来：`items_in_colors__colors_navy_slate`。只要有一个元素自己的标识带 `_`（如 us_east，或把 1.5 写成 1_5），或是哈希形式的标识，整组就改用一个哈希标识，否则 `{us_east}` 和 `{us, east}` 会撞名。无论哪种情况，`outputs[].params` 都以数组记录这组值。

以下情况报 `param_out_of_domain`：空的一组、元素超出取值域、元素多于 max_items、同一组值在列表里出现两次、给普通参数传嵌套数组。同一个名字，如果查询用到的一个指标把它声明为一组值，另一个指标或查询读到的固定字段的 base 把它声明为单个值，也会被拒绝，因为同一个数组在两边意思不同。

有两种选择没有对应的绑定。"什么都不选等于全部"就是基础指标本身，直接查基础指标。NULL 选不到，因为 IN 永远不匹配 NULL；确实需要时，作者在谓词里显式写 `OR x IS NULL`。

## 字段上的参数

### 字段自己的参数

自 1.12 起，Field 可以声明自己的 params，填它表达式里的 `:name` 洞 —— field.literal 槽位。字段按默认值编译，所以不带 params 的查询读到的就是一个普通字段；绑定了该字段所声明名字的查询，无论字段出现在哪里 —— group-by、过滤、select 投影、指标的度量 —— 读到的都是按该值算出的字段，响应在 bindings 下以 `{dataset, field, params}` 回显。

```yaml
- name: big_customer
  datatype: Boolean
  expression: {sql: "COALESCE(customer_margin >= :margin_min, FALSE)"}
  nonportable_extensions:
    - vendor_name: DATUS
      data: {"v": "1.12", "is_dimension": true,
             "params": [{"name": "margin_min", "type": "float", "default": 5000, "min": 0}]}
```

规则：每个洞都必须有声明，否则字段被丢弃（`field_dropped_needs_params`；基础模式不读声明，所以这也是它的降级路径）；声明了却没有洞的名字告警（`datus_param_unused`）；细节层次字段不声明参数（它的参数是 base 的，见下）。字段是一列，所以字段的参数只绑一个值，多选参数则绑一组值 —— 它们的列表是 `param_out_of_domain`，指标读该字段时亦然。

度量读到参数化字段的指标继承该字段的参数：describe_metric 列出它们，绑定后的输出列名带上绑定（`big_count__margin_min_7000`）。由参数化字段算出的字段按默认值读它 —— 绑定作用于查询点名的那个字段。

### 固定粒度字段的 base

细节层次字段的参数写在基础筛选指标上。查询读取该字段时绑定参数，字段 base 只接受单值（多选参数接受一组值）；独立窗口使用不同参数名。默认表达式必须与默认参数一致。完整规则见 LOD 独立窗口与参数。

聚合读取细节层次字段（直接读，或者经读它的字段读）的指标，继承这个字段 base 的参数，和读带参数成员的指标一样：绑定了非默认值时，按读取结果的规则给列名加后缀；outputs 列出这些参数，默认值也列。给指标自己的参数绑定值列表时，每一列都带上它那个值的后缀，默认值那一列也带，后面再接字段参数中绑定了非默认值的那些。比如 m 声明了 floor（默认 10），聚合一个固定字段，字段的 base 声明了 days：`"params": {"floor": [10, 20], "days": 7}` 得到 `m__floor_10__days_7` 和 `m__floor_20__days_7`。只按这个字段分组或筛选的指标不继承。

它读到的两个固定字段的 base，或者某个 base 和指标自己，用同一个参数名却声明了不同的类型、默认值或取值范围时，查询报 `invalid_datus_extension`，和派生指标的成员这样声明时一样，消息点名这两处声明：

```text
metric 'both': parameter "days" is declared as int default 30 on metric "recent30"
and as int default 7 on metric "recent7"; a metric inherits its members' parameters,
so one name must mean one thing (type, default AND domain)
```

`dosi list dimensions`、`GET /v1/dimensions` 和 MCP 的 list_dimensions 在这个字段的行上，以及读了它的字段的行上，用 params 列出这些参数，每个参数的 declared_on 是声明它的指标。

### 派生子类型的阈值

派生子类型的 derived_by 规则可以带 `:name` 占位符。它们的声明写在 mapping 文档上 —— 本体侧唯一的 nonportable_extensions 槽，因为上游 Concept schema 不接受额外键 —— 键为 concept_params，按概念分组，每组是一个普通的 params 数组：

```yaml
nonportable_extensions:
  - vendor_name: DATUS
    data: {"v": "1.12", "concept_params": {"PremierCustomer": [
      {"name": "margin_min", "type": "float", "default": 3000, "min": 0},
      {"name": "orders_min", "type": "int", "default": 6, "min": 1}]}}
```

Lowering 把它们声明到子类型的标志列上，从此就是字段参数：对 `select --from PremierCustomer`、`--group-by PremierCustomer` 或读该标志的指标加 `--param margin_min=4000`，就是一次不改文件的 what-if。占位符与声明必须一一对应（`ontology_subtype_params`）。基础模式像忽略每个 DATUS 键一样忽略 concept_params：带占位符的规则被记为 unmapped（`derived_by_needs_params`）—— 可描述、不可查询 —— 字面量规则在两种模式下都可用。

## 查询时绑定

绑定按查询生效，按参数名匹配，作用于本次查询中所有声明了该名字的指标——直接声明的，以及通过派生成员继承的。

**CLI**

```bash
dosi --model model.yaml query --metrics moving_avg \
  --group-by metric_time:month --param n=6
```

`--param` 可重复（`--param n=6 --param k=4`）。用逗号分隔即为列表；字符串值本身含逗号时加引号（`--param city=NYC,"Paris, FR"` 是两个值）。

**REST / MCP**

```json
{"metrics": ["amount_total", "moving_avg"],
 "group_by": [{"field": "metric_time", "grain": "month"}],
 "params": {"n": 6}} // one binding
```

```json
{"metrics": ["moving_avg"],
 "group_by": [{"field": "metric_time", "grain": "month"}],
 "params": {"n": [1, 3, 6]}} // a list: one column per value
```

- **没绑定的参数取声明的默认值。** 什么都不绑定永远合法，含义就是"模型里定义的那个指标"。
- **列表把指标展开成每个值一列。** 两个列表取笛卡尔积，先声明的参数在外层。展开后每次查询最多 64 个指标列，time_ranges 的期间数不计在内。对多选参数，一个数组是一组值，数组的数组才按每组一列展开。
- **类型严格。** int 参数拒绝 7.5 和 `"7"`。唯一的隐式转换是 float 参数接受 JSON 整数。

## 读取结果

绑定为默认值时，列名就是指标名 moving_avg；绑定为非默认值时，列名是 `{metric}__{param}_{value}`：

```text
moving_avg__n_6          # n = 6
ltv__n_30                # 继承来的参数
rate__t_1_5              # float 1.5
region_share__r_o_neil   # 字符串会被净化
by_channel__c_h0898d4b7  # ……除非净化会丢掉这个值
```

多个参数按声明顺序依次追加；只要有一个参数绑定了列表，所有列都带后缀，包括取默认值的那一列。这条规则的作用是：两个看板不可能用同一个指标名展示不同宽度的结果。

最后一行是唯一的例外。净化器只保留 ASCII 字母数字，所以它分不开一个全中文的 allowed 列表 —— 每个取值都会拼出同一个后缀，us-east 挨着 us_east 也一样。这类取值改用不透明 token：`h` 加上该值的哈希，跨查询稳定，取值域里其他值怎么改也不影响它。词根在域内唯一的取值仍然保留词根，所以可读的 ASCII 取值域命名与从前完全一致。编译一个带不透明取值域的模型会给出 `datus_param_opaque_token` 警告并列出对应关系；CLI 会在结果表格下面打一行图例，而下面讲的 outputs 始终带着真实取值：

```bash
$ dosi --model model.yaml query --metrics by_channel --group-by t.day \
    --param c=自营,经销 --execute --db repair.duckdb
day by_channel__c_h06048f43 by_channel__c_h0898d4b7
2026-01-01 100 50
by_channel__c_h06048f43 = c="自营"
by_channel__c_h0898d4b7 = c="经销"
```

token 只由「取值本身 + 它声明的取值域」决定，所以查询绑了哪几个值、allowed 有没有重排、有没有新增取值，都不会让它改变。没有 allowed 的 string 参数没有别的取值可以比较，token 只能靠取值本身保证互不相同：取值本身就是它的词根（如 v1、us_east）时，直接用它命名列；其余取值（如 us-east、自营、o'neil）一律用 16 位的不透明 token。这种情况没有编译期警告，因为查询绑定之前，取值域是未知的。

绑定后的列名最长 63 字节，这是 PostgreSQL、GaussDB 和 DWS 的标识符上限，超出部分会被它们悄悄截掉。两个日期参数就会超过：每个日期都是 16 位的 token。所以会超长的绑定改用一个 token 代表整组绑定：`h` 加上完整列名哈希的 16 位十六进制（cur_start 和 cur_end 一起绑定时是 `revenue_cur__h5e1698108f4d9c01`）。指标名本身超过 44 字节时，会截短到给 token 留出位置。这个上限对所有数据库都一样，同一个查询在哪个数据库上列名都相同。

在 time_ranges 下，每一列还要接上期间的 tag，即 `{column}__{tag}`（`moving_avg__n_6__jan`）。tag 接在按上面规则截短后的绑定列名后面，所以某一期的列名可能超过 63 字节；outputs 里是完整的列名。

响应里同时给出机器可读的 outputs——每个指标列一条，说明它来自哪个指标、由哪些参数产生，默认值也一并列出：

```bash
$ dosi --model model.yaml query --metrics amount_total,moving_avg \
    --group-by metric_time:month --param n=3,6 --format json --execute --db sales.duckdb
```

```json
{
  "dialect": "duckdb",
  "sql": "WITH base AS (…) SELECT … AVG(sales_amount_sum) OVER (ORDER BY metric_time__month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS moving_avg__n_3, … AS moving_avg__n_6 FROM base",
  "outputs": [
    {"column": "amount_total", "metric": "amount_total"},
    {"column": "moving_avg__n_3", "metric": "moving_avg", "params": {"n": 3}},
    {"column": "moving_avg__n_6", "metric": "moving_avg", "params": {"n": 6}}
  ],
  …
}
```

CLI 的 JSON 输出、REST 与 MCP 的查询响应、Python 结果字典、explain 都带 outputs；走 Arrow 时同样的信息放在字段元数据里（`dosi.metric`、`dosi.params`）。**读它，不要去解析列名。**

排序上有一个直接后果：排序键指的是一个指标、一个 group-by 项，或者结果里绑定列的列名。指标名在该指标仅有一列时能解析，带后缀也一样（`--param n=6 --order -moving_avg` 就是按 `moving_avg__n_6` 排序）。绑定了列表则指标名没有可解析的对象，查询被 `unknown_order_key` 拒绝；这时写其中一列的列名，或者只绑你想排序的那一个值，报错的 suggested_retry 给的就是这个片段：

```text
$ dosi ... --param n=1,3 --order -moving_avg
error: UnknownOrderKey: metric "moving_avg" is bound to 2 columns; an order key
 names a metric or a group-by item, not one of the bound columns
 candidates: {"n": 1}, {"n": 3}
 hint: bind a single value, then order by the metric name: "params": {"n": 1}
```

where_sql 条件也一样：绑定了列表时，写指标名报 `unsupported_filter`，因为它对应好几列。绑定列自己的列名能挑出其中一列，排序键和条件里都一样：`--param n=1,3 --order -moving_avg__n_3`，或者 `moving_avg__n_3 > 20`。

## 查看指标接受哪些参数

`dosi list metrics --format json` 和 `GET /v1/metrics` 都带上每个指标的 params——声明内容加上它所填的槽位；参数继承自成员时还有 declared_on：

```bash
$ dosi --model model.yaml list metrics --format json
```

```json
{
  "name": "moving_avg",
  "params": [
    {"name": "n", "type": "int", "default": 3, "min": 1, "max": 12,
     "description": "trailing window width in buckets of the queried grain",
     "slots": ["rolling.periods"]}
  ],
  …
}
```

面向 Agent，MCP 的 list_metrics 只列出参数名，describe_metric 给出完整声明，另外还多给一个 `param_schema`：params 这个映射的 JSON Schema，allowed 渲染成 enum，min/max 渲染成 minimum/maximum。多选参数的条目带 `"multiple": true` 和 max_items，它的 schema 第一个分支就是一组值：元素 schema 的数组，带 minItems 和 maxItems。Agent 先读 schema，再在其中绑定。

引擎本身支不支持参数，看 `dosi info --format json` 和 `GET /v1/capabilities` 里 DATUS 扩展注册表的 params 键（`"since": "1.5"`）。

## 限制与边界

- **只有上面七个槽位。** 粒度、维度、聚合函数、方言都不能参数化。
- **每次查询一套绑定。** params 作用于本次查询中所有声明了该名字的指标，没有按指标覆盖的写法；共用同一个参数名的两个指标只能问同一个值。
- **展开后每次查询最多 64 个指标列**（`param_expansion_too_large`）。
- **归因每个参数只接受单值。** `dosi attribute-metrics --param n=30` 可以，多选参数的一组值（`--param colors=slate,navy`）也可以；一个参数绑定多个值会被拒绝（`param_out_of_domain`），因为一次拆分只解释一种绑定。见 attribution.md。
- **基础模式忽略参数。** `--osi-basic` 下 D-WINDOW 与 D-DERIVE 载体本身就被忽略，所有槽位取声明的默认值，查询时的 params 按 `unknown_metric_param` 拒绝。
- **旧引擎。** 低于 DATUS 1.5 的引擎会在结构上拒绝窗口槽位里的 `{"param": …}`（那里的字段是整数），并在版本门禁处拒绝 `"v": "1.5"` 的信封。对 filter 里的 `:name` 来说，后者才是要紧的那道保护，否则 1.4 引擎会把 bind 标记原样渲染进 SQL。但 1.4 的服务端容忍请求里的未知字段：它会静默丢掉客户端的 params，按默认值作答；现在的服务端遇到查询没有定义的键会报 `unknown_query_key`。远程绑定前先查 `GET /v1/capabilities`（或 `dosi info`）。低于 1.13 的引擎会把 multiple 当作声明里的未知字段拒绝，并在版本门禁处拒绝 `"v": "1.13"` 的信封。

## 错误

每个拒绝都是结构化的，会指出涉及的指标，并带一个可以原样重发的 suggested_retry。完整清单见 errors.md。

| 错误码 | 触发条件 |
|---|---|
| `unknown_metric_param` | 本次查询没有任何指标声明这个参数名；candidates 列出确实声明了的名字 |
| `param_out_of_domain` | 值的类型不对或超出取值域——空列表、重复值列表、只允许单值处却给了列表、空的或超过上限的一组值、给普通参数传嵌套数组，以及同一个名字在一个指标上是一组值、在另一个指标上是单个值，也归这一类 |
| `param_expansion_too_large` | 列表展开后超过 64 个指标列 |

```bash
$ dosi --model model.yaml query --metrics moving_avg --group-by metric_time:month --param n=0 --format json
```

```json
{
  "code": "param_out_of_domain",
  "message": "parameter \"n\" must be in [1, 12] (declared on metric \"moving_avg\")",
  "metrics": ["moving_avg"],
  "suggested_retry": "\"params\": {\"n\": 3}"
}
```

## 另请参阅

- **Datus 扩展** —— 所有 DATUS 键共用的信封，以及其他扩展；各个 params 载体在哪个版本发布，见扩展版本。
- **window-extension.md** —— 五个整数参数所填槽位背后的窗口族；其中的快速上手是窗口指标本身的使用指南。
- **cli.md · rest-api.md · mcp.md** —— `--param` / params 各个接口面。
