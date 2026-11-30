# Datus Agent 可编辑部署步骤（含数据库连接测试）

> **适用环境**：Ubuntu 20.04+（glibc 2.28+，满足内置引擎 wheel 要求），x86_64/aarch64。
> **占位符**：`<path>`（部署父目录）、`<你的fork地址>`、`<数据源名>`、`<db_type>`。
> **部署完成标准**：`uv run datus --help` 正常执行 + 目标数据库连通测试通过。
> **范围说明**：运行托管（systemd 等）不在本清单内，部署完成后按需另定。

## 方案要点

| 决策 | 说明 |
|---|---|
| 可编辑安装 | `uv sync` 以 editable 模式安装源码，`git pull` 后代码改动即时生效，无需重装 |
| 全局 uv | 独立于 conda/python，各项目 `.venv` 互相隔离，无污染 |
| 分支部署 | 开发不能基于 main 分支，统一在 `separate_treasury_dataset` 分支进行 |
| 跳过 dev 组 | 服务器执行 `uv sync --no-dev`，不装 pytest/ruff/mypy 等开发工具 |

## 1. 全局安装 uv

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc && uv --version
```

## 2. 新建二开分支 separate_treasury_dataset

```bash
cd <path>/Datus-agent
git checkout -b separate_treasury_dataset
git push -u origin separate_treasury_dataset
```

## 3. 运行时目录项目化

把全局运行时根从 `~/.datus` 调整到项目内。

```bash
cd <path>/Datus-agent

# 首次：从仓库模板创建项目配置（conf/agent.yml 已被 .gitignore 忽略，不会提交）
cp conf/agent.yml.example conf/agent.yml
```

在项目配置 `<path>/Datus-agent/conf/agent.yml` 中加入：

```yaml
agent:
  home: <path>/Datus-agent/.datus
```

生效后 sessions / data / workspace / cache 等运行时目录全部落在 `<path>/Datus-agent/.datus/` 下，与项目级覆盖配置（`.datus/config.yml`）、技能、日志同处一目录——Datus 在这台机器上的全部状态收敛进项目目录。

**.gitignore**：仓库自带的 `.gitignore` 已包含 `.datus/`（克隆后即生效），确认 fork 中保留了该行；若被删除则补回：

```bash
grep -q '^\.datus/$' .gitignore || echo '.datus/' >> .gitignore
```

## 4. 可编辑安装

```bash
# 显式固定 Python 3.12（项目要求 >=3.12，且部分 C 扩展依赖对新版本无预编译
# wheel，源码编译会因缺系统头文件失败——3.14 实测翻车；3.12 全部免编译）
uv python install 3.12
uv sync --no-dev -p 3.12

# 验证 editable 生效：输出应指向 <path>/Datus-agent/datus/...
uv run python -c "import datus; print(datus.__file__)"
uv run datus --help
```

## 5. 配置LLM 

配置文件在**项目内**：`<path>/Datus-agent/conf/agent.yml`（已在步骤 3 从模板创建；已被 `.gitignore` 忽略，各服务器独立、不会提交）。

编辑 `conf/agent.yml`，在 `agent:` 下写入 `models` 段（与步骤 3 的 `home` 同级；自部署端点不在 `conf/providers.yml` 清单内，走 `models` 自定义段）：

```yaml
agent:
  models:
    glm:
      type: openai
      base_url: http://112.49.22.42:18304/v1
      api_key: dummy
      model: GLM-5.3-Flash
```

激活该模型——在项目根 `.datus/config.yml` 中把 target 指向该自定义条目：

```bash
mkdir -p .datus && cat > .datus/config.yml <<'EOF'
target:
  custom: glm
EOF
```

## 6. 数据库连接测试

### 写入数据源配置

数据源直接写进项目配置 `<path>/Datus-agent/conf/agent.yml` 的 `services` 段，不走向导、不写脚本：

```yaml
services:
  datasources:
    fujian1127:
      type: clickhouse
      host: 172.18.165.150
      port: 8123
      username: fujian1127
      password: "${CLICKHOUSE_PASSWORD}"   # 实际值放环境变量（见下），勿明文写入仓库
      database: fujian
```

> 注意：此环境数据源名（`fujian1127`）与库名（`fujian`）**不同名**，`--datasource` 用前者，SQL 里表名前缀用后者（如 `fujian.fne_paybook_full_high`）。

> ClickHouse 不是内置连接器，需先安装适配器插件。用 `uv add`（同时写入 `pyproject.toml` + `uv.lock`，后续 `uv sync` 不会移除；**不要用 `uv pip install`**，下次 sync 会被清掉）：
>
> ```bash
> # --no-sync 先只登记依赖不安装，再由 uv sync --no-dev 统一安装，
> # 避免裸 uv add 顺带装回 dev 组工具（pytest/ruff/mypy 等）
> uv add --no-sync datus-clickhouse
> uv sync --no-dev
> ```

### 直接测试

```bash
cd <path>/Datus-agent
uv run datus-agent check-db --datasource fujian1127
```

项目内置的连通性检查子命令：加载 `agent.yml` → 初始化 Agent → 对目标数据源执行 `test_connection`，成功输出 `Database connection test successful`，失败按输出排查地址/端口/凭据/防火墙。该命令会完整初始化 Agent，等于顺带验证了整份配置（含 LLM provider）。

- 密码环境变量注入：交互 shell 用 `set -a; source /etc/datus.env; set +a`（或写进 `~/.bashrc`）；systemd 场景由 `EnvironmentFile` 自动注入
- 冒烟（可选）：`uv run datus` 进 REPL 提问一条 SQL，LLM 与数据库两端同时验证
- 当前环境为 **ClickHouse 25**（172.18.165.150 实测 25.5.1.1106），无历史版本兼容问题；但元数据查询依赖的 `information_schema` / `system.parts` 需要账号有 SELECT 权限，`check-db` 连通通过不代表元数据链路通，见文末「附录：ClickHouse 25 权限要求」

## 7. 日常更新

```bash
cd <path>/Datus-agent
git pull origin separate_treasury_dataset
uv sync --no-dev            # 仅 uv.lock 变化时才真正装东西；--no-dev 保持不装 dev 组工具
# 更新后建议重跑步骤 6 的连接测试
```

## 8. 启动步骤

### 启动 Web 界面

```bash
cd <path>/Datus-agent
uv run datus --web --datasource fujian1127 --host 0.0.0.0
```

- 数据源密码已写在 `conf/agent.yml` 中，无需额外环境变量，直接启动即可
- 启动成功标志：日志出现 `Uvicorn running on http://0.0.0.0:8501`
- 默认端口 **8501**；`--host 0.0.0.0` 允许局域网其他机器通过服务器 IP 访问——**不加这个参数只能本机访问**（默认绑 127.0.0.1）
- 临时后台运行：`nohup uv run datus --web --datasource fujian1127 --host 0.0.0.0 &` 或放进 tmux；systemd 常驻按"范围说明"另定

### 访问与验证（三步，从浅到深）

1. 浏览器打开 `http://<服务器IP>:8501`
2. 界面的库表目录应显示 `fujian1127` 的表清单——元数据链路 OK（依赖附录中的 `information_schema` / `system.parts` 授权）
3. 聊天框输入自然语言问题，如：

   > 统计 fab_item 表有多少行，并给我前 5 条数据看看

   返回行数和数据即全链路验证通过（GLM 生成 SQL → ClickHouse 真实执行）

### 注意

1. `--host 0.0.0.0` 意味着**局域网内任何人可访问**（当前无认证）——内网临时验证没问题，长期运行需收敛绑定地址或加网关层鉴权
2. 若浏览器打不开但服务已启动，检查服务器防火墙是否放行 8501 端口

## 运行方式（部署之外，按需选择）

| 用途 | 方式 |
|---|---|
| 交互式 CLI | 直接 `uv run datus` |
| API/MCP 常驻后台 | systemd / tmux / supervisor 任选（另定） |
| 开发调试 | 终端随用随启 |

## 注意事项

1. **永远通过 `uv run <cmd>` 调用命令**：若机器上有 `~/.local/bin/datus` shim（一键脚本装的发布版），裸敲 `datus` 会运行发布版代码而非二开源码；拿不准就 `which datus` 检查。
2. **部署目录路径务必一致**（同为 `<path>/Datus-agent`），便于脚本化运维。
3. **首次 `uv sync` 需要联网**；之后 `uv run` 优先使用本地 `.venv`，如需严格离线可设 `UV_OFFLINE=1`。

## 附录：已知 Bug 与权限要求

### 历史 Bug（ClickHouse 23.3，172.18.166.126 / fujian1105 实测，2026-11-25）

以下三个问题仅在 **CH 23.3** 出现，≥23.5 不受影响；随数据源切换到 CH 25 已不复现，配套的 `datus/compat/` 兼容层代码也已移除。记录留档备查（如遇旧环境可查 git 历史）。

- **Bug 1：`/tables` 元数据查询报 UNKNOWN_TABLE** —— `datus-clickhouse` 的元数据 SQL 有三处不被 23.3 接受（`information_schema` 大小写、`TABLE_SCHEMA` 列名大小写、`table_type` 是 Enum8 不能与字符串比较）。曾以 `datus/compat/clickhouse_233.py` 挂在 `DBManager._build_conn` 版本门控修复
- **Bug 2：query_metrics 报 Code 115 UNKNOWN_SETTING（`session_timezone`）** —— dosi-engine 执行 SQL 前硬编码追加 `SETTINGS session_timezone = 'UTC'`，该设置 23.5 才引入；dry run 测不出（编译产物不含该设置，执行阶段注入）。曾以进程内 HTTP 反代 `datus/compat/clickhouse_233_proxy.py` 挂在 `dosi/engine.py::_runtime_connections` 修复（剥设置、改写 dateTrunc 等）
- **Bug 4：dry-run 路径 dateTrunc 报 Code 36** —— `semantic_tools.py` 的 `_warehouse_dry_run_provider` 走 Python 直连，把裸 `dateTrunc('MONTH', parseDateTime(...))` 发给 23.3 被拒

### ClickHouse 25 权限要求（172.18.165.150 / fujian1127 实测，2026-11-30）

该服务器用 `users.xml` 静态管理用户（SQL `GRANT` 报 `ACCESS_STORAGE_READONLY`）。`system.tables`/`system.columns` 默认可读，但 `information_schema.*` 和 `system.parts` **需显式授权**，否则 `check-db` 通过但 `/tables` 等元数据查询报 `Code: 497 ACCESS_DENIED`。修复：在 users.xml 的 `<fujian1127>` 节点内加 `<grants>`（旧式 `<allow_databases>` 不能与 `<grants>` 混用，需整体替换）：

```xml
<grants>
    <query>GRANT ALL ON fujian.* TO fujian1127</query>          <!-- 按需可收紧为 SELECT -->
    <query>GRANT SELECT ON information_schema.* TO fujian1127</query>
    <query>GRANT SELECT ON system.parts TO fujian1127</query>
</grants>
```

保存自动热加载；改前备份（XML 写错不影响热加载但会害将来重启）。验证：`uv run datus-agent check-db --datasource fujian1127` + REPL `/tables` 应列出 `fujian` 库的表。

