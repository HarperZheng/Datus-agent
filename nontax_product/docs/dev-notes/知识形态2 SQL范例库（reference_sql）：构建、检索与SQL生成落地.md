# 知识形态2 SQL范例库（reference_sql）：构建、检索与SQL生成落地

> 目标效果：让 Agent 在**生成 SQL 时站在历史资产上写** —— 用户提出取数需求后，先检索库中
> 相似的历史 SQL 作为范例，复用其中的表选择、过滤口径与方言写法，再生成新 SQL。
>
> 与 platform-doc 共用同一套向量检索机制（embedding + LanceDB + 语义检索工具），
> 差别在入库对象：platform-doc 存**制度条文**，告诉 Agent"按什么口径写"；
> reference_sql 存**SQL 范例**，告诉 Agent"怎么写"。两者互补，实践中常挂同一节点。

---

## 1. reference_sql 是什么、目的是什么

### 1.1 它是什么、存在哪

Datus 内置的 **SQL 范例知识库**：把带注释的 SQL 查询文件，经
`解析 → LLM 摘要 → 主题分类 → embedding → 向量入库` 管道，转成可按业务意图语义检索的
知识条目。

**存储位置**（项目内三处，职责各一）：

- 条目本体：`.datus/data/{project}/datus_db/reference_sql.lance` —— 向量表，一行 = 一条 SQL 范例
- 分类树：`.datus/data/{project}/datus_db/subject_tree.db` —— `subject_nodes` 邻接表，一节点 = 一个主题分类
- 摘要承载：`subject/sql_summaries/*.yaml` —— 摘要与分类的可读源，与向量表双向同步

**条目结构**（一行记录的字段）：

- `name`：条目名，如"9月各预算科目收入金额汇总"
- `sql`：SELECT 语句原文
- `comment`：源文件中的 `--` 注释
- `summary`：建库时 LLM 生成的业务描述
- `search_text`：被向量化的文本
- `subject_path`：指向分类树的主题路径，如 `["非税收入","征收","金额类"]`
- `tags`：标签；`id`：SQL 文本 MD5

**组织与形态**：

- 分类树按 `domain/layer1/layer2` 三级组织，`--subject_tree` 预定义建树，省略则学习模式自动建类
- 入库条目只收 SELECT 语句，DDL/DML 被过滤
- 方言支持 MySQL / Hive / Spark SQL，参数占位符 `#p#`、`:p`、`@p`、`${p}`
- 数据按 `--datasource` 隔离
- `provenance.enabled` 时，SQL 注释中的 `@source_*` 指令写入旁车文件 `knowledge_provenance.json`

### 1.2 目的

- **原生目的**：解决 SQL 资产散落、相似需求重复写、业务意图与 SQL 对不上号的问题 ——
  用自然语言搜出相似历史查询
- **本项目目的**：沉淀非税收入业务的取数 SQL（预算科目、征管明细、划转台账等），
  让 gen_sql / ask_metrics 在生成新查询前先对标库内范例，口径写法与表选择与历史保持一致

### 1.3 与其他知识载体的分工

| 载体 | 放什么 | 特点 |
|---|---|---|
| platform-doc（见同目录姊妹篇） | 自由格式制度文档 | 查口径依据 |
| **reference_sql** | **带注释的 SELECT 查询** | **查"怎么写"，few-shot 范例** |
| `subject/` 语义模型与 metrics | 结构化指标 | 参与指标计算 |

---

## 2. 构建篇

### 2.1 输入：带注释的 SQL 文件目录

每个文件由 "注释 + SELECT 语句" 交替构成，分号切分，一个文件可含多条查询：

```sql
-- 9月各预算科目收入金额汇总（按金额降序）
-- 口径：fbgtstyle IN ('2','3') 为直接收入；fbgtstyle='1' 需划转台账入账匹配
SELECT
    p.fsubcode AS `预算科目编码`,
    p.fsubname AS `预算科目名称`,
    round(sum(p.fimamt), 2) AS `收入金额`
FROM fne_paybook_full_high AS p
WHERE ...
GROUP BY p.fsubcode, p.fsubname
ORDER BY `收入金额` DESC;
```

注释写法决定检索质量：**首行写业务问题，后续行写口径说明**（官方样例
`datus/sample_data/california_schools/reference_sql/` 即此模板）。

### 2.2 建库命令（两条路径）

**路径一：原始 SQL 文件（标准路径，逐条 LLM 摘要）**

```bash
datus-agent bootstrap-kb \
    --datasource <your_datasource> \
    --components reference_sql \
    --sql_dir /path/to/sql/queries \
    --kb_update_strategy overwrite
```

**路径二：已有摘要 YAML（零 LLM，快速重建）**

```bash
datus-agent bootstrap-kb \
    --datasource <your_datasource> \
    --components reference_sql \
    --from_summaries \
    --kb_update_strategy overwrite
```

原样重建已提交的 `subject/sql_summaries/*.yaml`（可用 `--summaries_dir` 换目录）。
摘要 YAML 来自 SQL 总结/语义建模工作流 —— 适合频繁重建索引而无需重付 LLM 成本的场景。

| 参数 | 说明 |
|---|---|
| `--datasource` | 目标数据源（方言与隔离依据） |
| `--sql_dir` | 路径一的必备输入 |
| `--kb_update_strategy` | `overwrite` 全量重建 / `incremental` 增量 |
| `--subject_tree`（可选） | 预定义分类，逗号分隔；省略则学习模式自动建类 |
| `--validate-only`（可选） | 仅校验格式后退出 |
| `--pool_size`（可选） | 并发线程数，默认 4 |

### 2.3 执行后 SQL 变成了什么

```text
.sql 文件
  → 解析：按分号切出 (注释, SQL) 对；剥离 @source_* 指令
  → LLM 摘要（SqlSummaryAgenticNode）：生成业务描述与标签
  → 主题分类：subject tree 定位
  → 向量入库：LanceDB reference_sql 表（.datus/data/{project}/datus_db/reference_sql.lance）
  → 溯源（可选）：@source_* 指令 → knowledge_provenance.json 旁车行
```

每条记录的关键字段：`id`（SQL 文本 MD5）、`sql`、`summary`、`tags`、`subject_path`；
旁车行字段：`artifact_type: "reference_sql"`、`artifact_id`、`source_id`、
`source_context_id`、`source_type`、`source_metadata`。

---

## 3. 使用篇：生成 SQL 前如何检索范例

### 3.1 工具注册

节点配置 `context_search_tools.*`（`gen_sql` 默认携带）后，启动时检查库内数据量，
注册三个工具：

| 工具 | 参数 | 用途 |
|---|---|---|
| `search_reference_sql` | `query_text`、`subject_path`、`top_n` | **主入口**：按业务意图语义搜历史 SQL |
| `get_reference_sql` | `subject_path` + `name` | 按精确路径与名称取单条 |
| `list_subject_tree` | — | 浏览主题树（含 reference_sql 分类节点） |

### 3.2 检索链路

```text
用户："统计 9 月各预算科目的收入金额"
   │
   ▼
gen_sql 节点 LLM 发起：
   search_reference_sql(query_text="按预算科目汇总收入金额 排序", top_n=3)
   │
   ▼
query_text → embedding → 向量近邻 + subject_path 过滤
   │
   ▼
返回 top_n 条：{name, sql, summary, tags}（provenance 开启时含来源字段）
   │
   ▼
LLM 以命中条目为 few-shot 范例：
   复用表选择、口径条件（fisclear='1'、toDate(nullIf(...))）、方言函数
   按新需求改时间/科目 → 生成新 SQL
```

---

## 4. 落地方式：攒语料 + 建库 + 挂工具

1. **攒语料**：把业务认可的取数 SQL 沉淀到
   `nontax_product/docs/semantic-modeling-input/evidence/reference-sql/`
   （目录已建），按 §2.1 格式补注释 —— 首行业务问题、次行口径说明
2. **建库**：跑 §2.2 路径一；此后每次语料更新用 `--from_summaries` 或重跑路径一
3. **挂工具**：目标节点（gen_sql / 自定义子代理）的 `tools:` 含 `context_search_tools.*`
4. **验证**：启动日志确认 `search_reference_sql` 已挂；CLI 实测一次检索，
   确认命中条目的 `summary` 与 `sql` 符合预期

---

## 5. 端到端示例

**构建**：

```bash
datus-agent bootstrap-kb \
    --datasource fujian1127 \
    --components reference_sql \
    --sql_dir ./nontax_product/docs/semantic-modeling-input/evidence/reference-sql \
    --kb_update_strategy overwrite
```

**使用**：

```text
用户：查 10 月各预算科目的收入金额，口径同 9 月报表。

Agent:
  search_reference_sql(query_text="预算科目 收入金额 汇总 排序", top_n=3)
  → 命中："9月各预算科目收入金额汇总"，sql="SELECT p.fsubcode ... fbgtstyle IN ('2','3') ..."
    summary="直接收入与划转入账两条口径合并汇总"

  → 复用口径与表结构，改时间条件为 10 月 → 生成新 SQL
  → 回答中可注明"口径参照库内范例：<name>"
```

---

## 6. 边界与注意事项

1. **注释即语义**：检索匹配依赖注释与 LLM 摘要；裸 SQL（无注释）入库后召回质量打折，
   沉淀时补齐注释
2. **溯源按需开启**：SQL 注释加 `@source_id/@source_context_id/@source_type/@source_metadata`
   指令即可在 `knowledge_provenance.json` 留痕（入库前指令被剥离，主表保持干净）；
   省略指令则旁车行跳过、主表照常入库
3. **SELECT 限定**：DDL/DML 会被过滤；建表、插入类经验放其他载体
4. **与 platform-doc 的配合**：`ask_metrics_finance` 类子代理同时挂
   `context_search_tools.*`（查范例）与 `platform_doc_tools.*`（查口径），
   "怎么写"与"按什么口径写"一次对齐
5. **重建成本**：路径一每条 SQL 调一次 LLM；语料量大时先 `--validate-only` 校验，
   或用 `--from_summaries` 承接已生成的摘要
