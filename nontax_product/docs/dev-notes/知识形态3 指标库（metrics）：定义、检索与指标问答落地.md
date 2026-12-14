# 知识形态3 指标库（metrics）：定义、检索与指标问答落地

> 目标效果：让用户**用业务问题直接取数** —— "上个月各科室非税收入是多少"不需要写
> SQL，Agent 检索指标库找到已定义好的指标，交给语义引擎执行，返回结果数据。
>
> 与 platform-doc、reference_sql 共用同一套向量检索机制（embedding + LanceDB +
> subject tree 过滤），差别在架构层级：指标定义在语义模型 YAML，向量库存的是
> **发现投影**，执行由 Dosi 引擎完成。检索解决"找到指标"，执行解决"算出数"。

---

## 1. metrics 指标库是什么、目的是什么

### 1.1 它是什么

指标的**可检索目录**：语义模型中定义的每个指标（名称、业务描述、表达式、维度、
主题路径）被投影进 LanceDB 向量库，供自然语言发现。一个指标定义包含：

- 数据源内唯一的 `name`；业务 `description` 与 `ai_context.instructions`
- 聚合/比率/算术 `expression`；所用 dataset 与业务时间
- 三级 `subject_path`（发现用）；可选 `unit`/`format`；可选窗口行为
  （滚动、累计、同比环比）

三个角色各司其职：

| 角色 | 载体 | 职责 |
|---|---|---|
| 定义 | OSI YAML（语义模型） | 表达式、时间行为、描述的唯一权威源 |
| 发现 | metrics 向量库（本篇主角） | 指标名/描述/主题路径的检索索引 |
| 执行 | Dosi 引擎 | `query_metrics` 编译并运行，返回数据 |

### 1.2 目的

- **原生目的**：给业务计算一个稳定名字，用户按业务问题提问即可取数，聚合逻辑一次定义、处处复用
- **本项目目的**：非税收入指标（征收金额、入库金额、退付金额、科目维度分布等）在
  建模期定义完成后，由 ask_metrics 子代理对外提供"问数即答"的快路径

### 1.3 与其他知识载体的分工

| 载体 | 放什么 | 特点 |
|---|---|---|
| metrics（本篇） | **可执行的业务计算** | 检索 → 定义 → 引擎执行，直接出数 |
| reference_sql（姊妹篇） | 历史 SQL 范例 | 查"怎么写"，few-shot |
| platform-doc（姊妹篇） | 制度文档 | 查"按什么口径写" |

---

## 2. 构建篇

### 2.1 入库来源：语义建模，按 YAML 投影

指标目录跟随语义模型：**建模期产出 OSI YAML（`subject/semantic_models/`），指标随之
投影进 metrics 向量库**。存量成功案例引导的批量构建走完整语义建模流程
（`init_success_story_metrics_async` 路由至 `semantic_modeling`，`metric_init.py:27`）。

日常新增/修改单个指标 = 更新语义模型 YAML → 指标投影同步（向量库与 YAML 双写一致，
删除/改名/移动主题路径均有同步逻辑，`store.py:408-514`）。

### 2.2 构建要点

| 要点 | 说明 |
|---|---|
| 指标名数据源内唯一 | 名字即身份；移动 subject_path 改分类、不改身份 |
| `description` 决定召回 | 向量化字段就是它 —— 写清业务含义与口径，检索才准 |
| `subject_path` 三级分类 | 与 reference_sql 同款主题树；`list_subject_tree` 里统一呈现 |
| 数据源隔离 | KB 按 datasource 过滤读取（`MetricRAG` 构造时解析 datasource_id） |

---

## 3. 使用篇：从业务问题到结果数据

### 3.1 工具注册

`ask_metrics` 子代理默认携带完整指标工具集（`ASK_METRICS_DEFAULT_TOOLS`）；
自定义子代理按需挂 `semantic_tools.*`：

| 工具 | 用途 |
|---|---|
| `search_metrics` | **发现入口**：自然语言搜指标（精确名匹配 + 向量检索合并） |
| `list_metrics` | 分页浏览指标目录（按主题路径分组） |
| `get_metric` | 读单个指标定义（表达式、维度、时间行为） |
| `get_dataset` | 读指标所属数据集的字段/关系 |
| `attribute_metrics` / `attribute_dimensions` | 查指标与维度属性的绑定关系 |
| `query_metrics` | **执行**：指标名+维度+时间+筛选 → Dosi 编译运行 → 结果数据 |

### 3.2 检索与执行链路

```text
用户："9 月各预算科目的征收金额是多少？"
   │
   ▼
主代理识别为指标问题 → 委派 ask_metrics 子代理
   │
   ▼
① 发现：search_metrics(query_text="预算科目 征收金额", top_n=5)
   │    精确名匹配 + 向量检索 → 合并去重 → 命中指标 征收金额
   ▼
② 读懂定义：get_metric → 表达式、可用维度（含预算科目）、业务时间字段
   │    get_dataset / attribute_dimensions 补齐维度取值约束
   ▼
③ 执行：query_metrics(metric=..., dimensions=[预算科目],
   │    time_range=2026-09) → Dosi 编译为查询并运行
   ▼
④ 返回结果数据 → 子代理组织回答（含口径说明，可引 platform-doc 制度条文）
```

---

## 4. 落地方式：建模期定义 + 子代理承接

1. **定义**：建模会话中把业务计算固化为指标（OSI YAML），description 按 §2.2 写全口径
2. **承接**：`ask_metrics`（或仿照 `ask_metrics_finance` 的自定义变体）默认已带全套
   指标工具，主代理按问题类型自动委派
3. **组合**：查证类问题（"上限是多少"）在子代理 `rules:` 中指向 platform-doc；
   取数类问题走本篇的发现 → 执行链路
4. **验证**：`list_metrics` 能翻页看到新指标；`query_metrics` 干跑（dry_run）确认
   编译通过；CLI 直接提问做端到端抽查

---

## 5. 端到端示例

**定义（建模期，OSI YAML 节选）**：

```yaml
metric:
  name: 征收金额
  description: 统计周期内已入账的征收金额合计；直接收入按 fbgtstyle IN ('2','3') 口径
  expression: SUM(fimamt)
  dataset: fne_paybook_full_high
  subject_path: [非税收入, 征收, 金额类]
```

**使用**：

```text
用户：2026 年 9 月各预算科目的征收金额。

ask_metrics:
  search_metrics("预算科目 征收金额") → 命中 征收金额
  get_metric → 确认维度含预算科目、业务时间字段 fenterdate
  query_metrics(dimensions=[预算科目], time=2026-09) → Dosi 执行 → 明细数据
  → 回答："9 月各预算科目征收金额如下…（口径：已入账，含直接收入与划转入账）"
```

---

## 6. 边界与注意事项

1. **description 即召回**：向量化字段是 description，口径写在 YAML 描述里，检索质量
   由建模期文案决定
2. **定义与投影的从属**：metrics 库是 YAML 的投影 —— 修改指标回到语义模型改 YAML，
   投影自动跟随；直接改向量库条目会被下次同步覆盖
3. **执行走引擎**：query_metrics 由 Dosi 编译执行，返回的是数据；指标库本身存表达式
   而非 SQL，SQL 文本层面的范例沉淀归 reference_sql
4. **溯源旁车**：`provenance.enabled` 时检索结果合并 `source_id` 等字段
   （metric 侧读取链路已就绪，写入随语义建模产物）
5. **三篇的配合**：问数（本篇）→ 口径出处（platform-doc）→ 无指标可依时对标历史写法
   （reference_sql），`ask_metrics_finance` 类子代理三组工具齐挂即全覆盖
