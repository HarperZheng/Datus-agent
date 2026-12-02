# Dosi 语义建模参考文档清单

> 以下文档均在 Datus-agent 仓库内，中文版文件名以 `.zh.md` 结尾（同目录有对应英文版）。
> 阅读顺序即序号顺序。

1. **项目专属材料**（`nontax_product/docs/semantic-modeling-input/`，最优先阅读，建模范围与口径以此为准）：
   - **`handbook/`（00–06，手工维护）** —— 建模合同（agent 消费入口）：`00-建模规则与数据集全景`、`01/02/03-dataset-*-字段白名单`、`04-跨集同名与对齐`、`05-预设指标清单`（含「口径标签」列）、`06-黑名单字段`。
   - **`knowledge/业务课纲.md`** —— 纯业务知识层：业务过程链（链条/环节/衔接点）、统计口径定义（唯一出处）、问法路由与双答登记、边界点位、场景覆盖。
   - **`knowledge/数据分析.md`** —— 唯一数据层知识出处：粒度与度量结论、状态字段体系、日期链、双轨字段对照、口径落点表（口径→字段）、数据质量与自检。
   - **`evidence/`** —— 证据层：`ddl/`（SHOW CREATE TABLE 原文，键声明唯一依据）、`reference-sql/`（每指标参考 SQL，数值验收用）。
   - **`任务书与验收单.md`** —— 指挥层不变量：环境锚点、终态验收单（DoD）、硬约束红线、分批原则。

2. **`docs/subagent/semantic_modeling.zh.md`** —— 核心工作流：`semantic_modeling` 子代理如何建模。定义四类对象（Dataset / Field / Relationship / Metric）、如何提供来源（表名 / SQL / 需求文档）、如何校验（`validate_semantic` / `query_metrics` / `verify_semantic_outputs`）。建模实操就是在聊天里驱动这个子代理完成。

3. **`docs/getting_started/contextual_data_engineering.zh.md`** —— 端到端实战教程：从建库到"通过校验的 Dosi YAML 写入 `subject/semantic_models/`"的完整流程。

4. **`docs/knowledge_base/semantic_model.zh.md`** —— 语义模型结构：模型 / dataset / field / relationship / metric 各自的作用。模型文件存放路径为 `subject/semantic_models/<datasource>/<模型名>.yml`（本项目即 `subject/semantic_models/fujian1127/`）。

5. **`docs/knowledge_base/metrics.zh.md`** —— 指标定义规范：name、expression、三级 subject_path 分类、时间维度、窗口行为等字段。

6. **`docs/semantic/dosi_engine.zh.md`** —— Dosi 引擎机制：模型文件如何被发现、每个模型文件一个引擎实例、文件变化自动刷新、大盘指标查询的编译逻辑。

7. **`docs/subagent/ask_metrics.zh.md`** —— 建模完成后的"问数"：`ask_metrics` 子代理如何做指标问答。

8. **`docs/subagent/ontology_analyst.zh.md`** —— （可选）Apache Ossie ontology 映射文档，多个数据源需要共享业务概念时才需要。

9. **`docs/subagent/gen_dashboard.zh.md`** —— （可选）建模完成后生成看板。

## 实操提示

- 建模不需要手写 YAML：在 Web 界面（`http://<服务器IP>:8501`）里让 `semantic_modeling` 子代理对照上面第 1 项材料和 fujian 库的真实表结构建模，产出自动落到 `subject/semantic_models/fujian1127/` 并同步 Knowledge Base。
- 建模时喂给 semantic_modeling 的材料用 `semantic-modeling-input/handbook/` 的 md（按数据集批次：00 规则 + 对应白名单 + 05 指标清单）；判据与口径争议按需读 `semantic-modeling-input/knowledge/`。
- 环境：ClickHouse 25（172.18.165.150），建模后 `query_metrics` 执行校验链路正常。
