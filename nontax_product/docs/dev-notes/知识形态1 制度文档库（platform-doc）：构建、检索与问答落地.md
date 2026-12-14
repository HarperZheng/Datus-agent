# 知识形态1 制度文档库（platform-doc）：构建、检索与问答落地

> 目标效果：让 Agent 在**问答和 SQL 生成时"有据可查"** —— 引用的是我们自己的真实业务制度
> （财务、HR……），而不是模型的通用知识或编造的规则。
>
> 结论先行：Datus 的 `platform-doc` 机制虽然是"平台方言手册"出身，但机器层面就是一个
> **以任意名字为键的通用文档向量库**。把它挪用为业务知识手册引擎，构建侧一条命令即可，
> 使用侧的关键工作是把"LLM 自主触发"变成"指令约束的确定性触发"。

---

## 1. platform-doc 是什么、目的是什么

### 1.1 它是什么

Datus 内置的**文档知识库机制**：把一批文档（`.md/.html/.rst/.txt`）经
`Fetch → Parse → Clean → Chunk → Embed → Store` 管道，转换成带向量索引和全文索引的
LanceDB 文档块库。基本特征：

- **以名字为键**：`--platform <name>` 就是一个库的键（校验仅为 `^[A-Za-z0-9_\-]+$`，
  `store.py:433`），一个名字一个库，多库并存互不干扰
- **按项目隔离**：库挂在当前项目命名空间下，跟随项目
- **支持版本**：`--version` 区分新旧版，可并存、可按版本检索
- **存原文**：入库的是原文切块 + 向量 + 元数据（标题层级、路径、关键词），不改写、
  不摘要，可溯源
- 机制本身与"数据库平台"**无任何耦合** —— "platform" 只是键名，源自它内置的使用场景

### 1.2 目的

- **原生目的**（Datus 内置场景）：把 Snowflake、StarRocks 等平台官方文档建库，让 Agent
  在生成 SQL 前核对方言语法和特性，避免"通用 SQL 知识套错方言"
- **本项目目的**（本说明的用法）：承载**财务、HR 等业务制度手册**，让 Agent 在问答和
  SQL 生成时**有据可查** —— 引用真实条文（可溯源到章节层级和版本）、SQL 中的阈值与
  口径取制度值，从而消灭"业务规则幻觉"

### 1.3 与结构化知识库的分工

| 载体 | 放什么 | 特点 |
|---|---|---|
| `subject/`（semantic_models、sql_summaries）与 metrics 体系 | 结构化知识 | 参与指标计算、语义建模 |
| platform-doc | 自由格式参考文档（手册、制度、规范） | 零建模、一条命令入库，供问答与 SQL 生成前查证 |

> 注意：检索时系统**不会自动路由**到对应库 —— `platform` 参数由 LLM 填写，属"软关联"，
> 需要靠指令约束保证确定性（见 §4）。

---

## 2. 构建篇

### 2.1 一条命令建库（财务示例）

```bash
datus-agent platform-doc \
    --platform finance \
    --source ./docs/finance-handbook \
    --source-type local \
    --version 2026-edition \
    --update-strategy overwrite
```

参数说明：

| 参数 | 本例取值 | 说明 |
|---|---|---|
| `--platform` | `finance` | 库名/命名空间，**起语义化的名字**，LLM 靠它判断查哪个库 |
| `--source` | `./docs/finance-handbook` | 本地目录（也支持 `github` / `website`） |
| `--version` | `2026-edition` | 复用为手册"版本/年度"标签；不传则自动探测 |
| `--update-strategy` | `overwrite` | `check`=只查状态，`overwrite`=重建 |

多业务域各建各的，互不干扰：`finance`、`hr`、`procurement`……同一套机制、同一个工具入口。

### 2.2 执行后文档变成了什么

管道（入口 `datus/storage/document/doc_init.py:201` `init_platform_docs`）：

```text
本地 .md 文件
  → FetchedDocument（原文 + doc_path + version）
  → ParsedDocument（按标题解析成层级章节树）
  → 语义分块（1024 字符软上限；段落/代码块可到 2048；<256 自动合并）
  → PlatformDocChunk（datus/storage/document/schemas.py:127，最终存储单元）
  → embedding（chunk_text → 向量）
  → LanceDB 表 "document"（项目命名空间 docstore__finance，store.py:444）
```

每条 chunk 的关键字段：

| 字段 | 示例值 | 用途 |
|---|---|---|
| `chunk_id` | md5(`报销.md:3:2026-edition`) | 去重主键 |
| `chunk_text` | "二线城市住宿上限 450 元/晚…" | **被向量化的正文** |
| `hierarchy` | `"财务制度 > 报销管理 > 差旅费"` | 展示 + `get_document` 的路径匹配键 |
| `titles` / `nav_path` | `["财务制度","报销管理"]` | 导航树构建 |
| `version` | `2026-edition` | 版本过滤；新旧版可并存 |
| `keywords` | `["报销","差旅","住宿"]` | 辅助检索 + FTS 全文索引 |

要点：

- **没有摘要、没有改写** —— 存的就是原文切块 + 向量 + 元数据，可溯源
- 物理位置在**当前项目命名空间**下，天然跟随项目（财务项目建财务库，HR 项目建 HR 库）
- 建了向量索引和 `chunk_text`/`keywords` 的 FTS 索引（`store.py:382` `create_indices`）
- 制度修订后重跑命令换 `--version` 即可，`list_versions` 可查历史版本

---

## 3. 使用篇：用户问题如何"有据可查"

### 3.1 注册时（会话/节点初始化，第 1 层关联）

- 节点配置了 `platform_doc_tools`（`gen_sql_agentic_node.py:296`、chat 节点等）→ 启动时
  检查 `list_indexed_platforms()` → 发现已建库 → 把三个工具的 function schema 暴露给 LLM
- prompt 中 `has_platform_doc_tools=True`，告知 LLM 可查文档
- LLM 看到的只是普通参数 `platform: str` —— 它**不知道 finance 是什么**，只知道"可以按平台查文档"

### 3.2 运行时（LLM 自主调用，第 2 层关联）

以问题 *"差旅住宿费报销上限是多少？"* 为例，完整链路：

```text
用户问题
   │
   ▼
Agent 节点（chat / gen_sql）
   │  LLM 看到工具列表，决定先查制度
   ▼
LLM 发起调用（platform 由 LLM 根据上下文/指令填）:
   search_document(platform="finance", keywords=["差旅住宿费报销上限"], top_n=3)
   │
   ▼
PlatformDocSearchTool.search_document          ← datus/tools/func_tool/platform_doc_search.py:202
   │
   ▼
SearchTool.search_document                     ← datus/tools/search_tools/search_tool.py:392
   │  version 未传 → 自动解析最新版 "2026-edition"
   ▼
document_store("finance")                      ← datus/storage/document/store.py:414
   │  打开 LanceDB（docstore__finance 命名空间）
   ▼
store.search_docs()                            ← store.py:181
   │  keywords → embedding → 向量近邻检索（+FTS）
   ▼
返回 top_n 条 chunk:
   {chunk_text: "二线城市住宿上限 450 元/晚...",
    hierarchy: "财务制度 > 报销管理 > 差旅费",
    version: "2026-edition"}
   │
   ▼
LLM 把检索到的条文放进上下文
   → 生成回答，或写进 SQL（如 WHERE amount <= 450）
```

### 3.3 三个工具的分工

| 时机 | LLM 的动作 | 效果 |
|---|---|---|
| 不确定手册结构 | `list_document_nav(platform="finance")` | 拿到导航树，知道有哪些章节（**建议第一个调用**） |
| 明确要某章节 | `get_document(platform="finance", titles=["报销管理","差旅费"])` | 按 `hierarchy` 精确取全文块；多文档需多次调用 |
| 只有模糊概念 | `search_document(platform="finance", keywords=[...])` | 向量语义检索，按关键词分组返回 |

推荐调用顺序：`list_document_nav` → `get_document` → `search_document`。

---

## 4. 落地方式：在 agent.agentic_nodes 新增子代理

文档检索由 LLM 在对话中触发：LLM 看到节点挂载的文档工具后，按上下文填写 `platform`
参数（例如 `finance`）并发起调用。要让 LLM 在涉及财务制度的问题上**每次都发起检索、
且 `platform` 每次填对**，做法是把查证规则写进节点配置 —— 落地方式为**新增一个子代理**：
复用内置 `ask_metrics` 节点类，挂上 `platform_doc_tools.*`，并用 `rules:` 写死查证规则。

### 4.1 配置示例：`ask_metrics_finance`

```yaml
agent:
  agentic_nodes:
    # 原 ask_metrics 保持原样
    ask_metrics:
      max_turns: 200

    # 新增：带财务手册查证能力的指标问答子代理
    ask_metrics_finance:
      node_type: ask_metrics          # 复用内置 AskMetricsAgenticNode，零代码改动
      system_prompt: ask_metrics      # 显式指定以复用内置 prompt 模板（模板按 system_prompt or 节点名 查找）
      model: glm                      # 可选；省略则继承当前 provider/model
      max_turns: 200
      agent_description: "指标问答；涉及财务制度、报销标准时先查 finance 手册"  # 供主代理路由委派
      tools:
        # tools 按清单完整装配：默认指标工具与 platform-doc 三件套一并列出
        - context_search_tools.search_metrics
        - semantic_tools.list_metrics
        - semantic_tools.get_metric
        - semantic_tools.get_dataset
        - semantic_tools.query_metrics
        - semantic_tools.attribute_metrics
        - semantic_tools.attribute_dimensions
        - context_search_tools.list_subject_tree
        - platform_doc_tools.*
      rules:                          # 逐条拼进系统提示，prompt 模板文件保持原样
        - "涉及财务制度、报销标准、科目口径时，先调用 search_document(platform='finance', keywords=[<问题关键词>]) 查证，再取数或回答。"
        - "回答须注明依据来源（制度章节和版本）；SQL 中的阈值与口径统一取检索结果中的制度值。"
        - "检索无结果时，向用户说明'制度库未找到'，并仅基于已检索到的内容回答。"
```

### 4.2 委派与创建方式

- 主代理（chat）通过 `task()` 工具委派子代理；chat 的 `subagents:` 字段声明可委派范围，
  默认 `"*"` 即全部可委派子代理，使用白名单时写入 `ask_metrics_finance`
- 也可用统一 TUI 的 `/agent` 或 `/subagent` 向导交互式创建（`docs/configuration/agent.md:445`）

### 4.3 验证与扩展

1. **启动验证**：查看日志 `AskMetricsAgenticNode tools: [...]`，确认 `list_document_nav` /
   `get_document` / `search_document` 已挂上，再实测一次委派调用
2. **策略层适配**：节点静态挂载路径直接支持 `platform_doc_tools`（`_ensure_tool_instance`
   有专门分支，`ask_metrics_agentic_node.py:305`）。权限提示、能力发现等策略层流程按
   `SUBAGENT_POLICIES` 白名单装配 —— 在 `SUBAGENT_POLICIES["ask_metrics"]` 中追加
   `platform_doc_tools.*` 条目即可全量启用
3. **多业务域扩展**：照同一模式新增 `ask_metrics_hr`（`platform` 填 `hr`）等；手册建库见 §2

---

## 5. 端到端示例

**构建**：

```bash
datus-agent platform-doc \
    --platform finance \
    --source ./docs/finance-handbook \
    --source-type local \
    --version 2026-edition \
    --update-strategy overwrite
```

**使用**：

```text
用户：帮我查 6 月份差旅住宿费超标的报销单，上限按现行制度。

Agent:
  search_document(platform="finance", keywords=["差旅 住宿费 报销上限"], top_n=3)
  → 命中：hierarchy="财务制度 > 报销管理 > 差旅费"，version="2026-edition"
    chunk_text="二线城市住宿上限 450 元/晚，需 3 日内提交发票…"

  → 回答中引用该条文；
  → SQL：WHERE t.amount > 450   -- 450 来自制度库检索，非模型记忆
```

---

## 6. 边界与注意事项

1. **prompt 语境偏 SQL**：内置节点提示把工具描述为"platform documentation"，业务手册场景
   需靠 §4.1 的 `rules:` 配置补充说明
2. **与结构化 KB 的选择**：需要参与指标计算、语义建模的口径放 `subject/`；制度、规范等
   自由文档放 platform-doc
3. **CLI 快捷验证**：`datus-cli` 内输入 `!sd` / `!search_document` 可交互式验证检索效果，
   建库后先用它抽查分块与召回质量
4. **GitHub 源注意限流**：设 `GITHUB_TOKEN`；website 源用 `--include-patterns/--exclude-patterns`
   控制 crawling 范围（`--paths` 仅对 github/local 生效）
