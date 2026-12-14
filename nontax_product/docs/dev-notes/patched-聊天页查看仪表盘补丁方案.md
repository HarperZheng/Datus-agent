# patched-聊天页查看仪表盘补丁方案

> 状态：**已实施 v2，浏览器强刷后生效**（2026-12-09）。
> **v2 修订（关键）**：宿主桥接上下文必须为**完整形状**——组件包内多处消息渲染组件以"上下文存在即调用"的方式消费十几个能力（`showSqlResult`、`openFile`、`closeFileDiff`、`openLLMConnectionManager`、`getFileContent` 等，经可选链调用）。v1 只注册 `openArtifact` 一个方法，导致会话恢复时其余调用抛 `TypeError`、React 整树卸载、页面白屏。v2 将全部已枚举能力注册为空操作桩（与"无宿主"时代码守卫跳过的行为严格等价），仅 `openArtifact` 为真实能力；桩返回值与消费点兼容（列表类返回空数组、探测类返回未定义）。
> 验证：无头浏览器全真复现——会话恢复 90 秒无任何报错、消息节点正常渲染（168 个）；查看器页竞态已修复（数据就绪后再加载渲染组件），已进入组件渲染阶段。**注意**：更新补丁文件后浏览器需强制刷新（Ctrl+F5）以替换缓存的旧组件包；后端无需重启（静态目录按请求读取磁盘）。
> 关联背景：网页会话（`datus --web`）生成仪表盘后，聊天界面点击「查看仪表盘」提示「无法打开该产物 —— 当前环境暂不支持」。

## 一、问题与根因

### 现象

在 `http://<服务器IP>:8501` 聊天界面中，点击消息里的「查看仪表盘」卡片，弹出提示，无法打开产物。

### 根因链（两个独立缺陷叠加）

1. **前端组件包未导出扩展点**：聊天界面由公共包源加载的组件包 `@datus/web-chatbot@2.0.0` 渲染（约 4.7 兆压缩成品，仓库内无源码）。包内点击产物卡片的逻辑会检查宿主页面是否注册了 `openArtifact` 能力（产物查看器桥接），未注册则弹上述提示。该能力的注册方法（`setContext`）在包内只有定义、无调用方，且上下文类未导出——扩展点预留了，但公开包里没有把门打开；
2. **网页模式不编译独立页面**：API/网关引导把 `compile_visual_html` 置为假（源码 `datus/api/services/chat_task_manager.py:572`，注释明确"故意不做成配置项"），因此网页会话生成的仪表盘只有模板与视图文件，没有可直接打开的 `index.html`。

产物本身完好（清单、查询模板、视图、推荐建议齐全），后端详情接口正常。

### 已排除的方向

- **启动参数**：核对了 `datus --web` 全部启动参数，没有任何参数能启用编译或查看器（编译开关为入口代码硬编码）；
- **换包/升级**：npm 上 `@datus` 组织仅四个前端包（聊天组件、独立查看器、产物运行时钩子、旧版报告渲染器），最新版即 2.0.0，旧版 1.1.4 同样不导出上下文；
- **纯运行时注入**：上下文类被闭包锁死，页面外部（含脚本注入）够不到；包内无消息类对外控制接口。

## 二、方案总览

利用后端现成的 `--chatbot-dist` 开关：让后端从本地目录加载聊天组件包（替代在线拉取），并在该目录内完成两件事——给组件成品补上 `openArtifact` 注册；放一个自写的查看器页作为能力的落点。

```
现状：  点「查看仪表盘」→ 检查 openArtifact → 无 → 弹「暂不支持」
目标：  点「查看仪表盘」→ 检查 openArtifact → 有（补丁注册）→ 打开查看器页 → 渲染仪表盘
```

| 项 | 说明 |
|---|---|
| 仓库代码改动 | **零**（所有文件都在新建的本地目录内） |
| `dashboards/` 产物 | 不动，仍以接口数据形态被消费 |
| 后端接口 | 不动，全部复用现成接口 |
| 本地目录 | `Datus-agent/node_modules/@datus/web-chatbot/`（与官方 npm 安装形态同名同结构，须加入 `.gitignore`） |

本地目录采用**官方包名与官方安装结构**：作用域包名 `@datus/web-chatbot`、包内容（`dist/`、`templates/`、`package.json`）布局与官方发布一致、版本 2.0.0 记录在包内 `package.json`——整份目录就是一份"官方包的本地副本 + 两处私有修改"，区别只在两处修改（`openArtifact` 注册补丁、自写查看器页）。

## 三、实施步骤

### 步骤一：下载组件包到本地目录（与官方同名同结构）

目标目录：`/data/workspaces/Datus-agent/node_modules/@datus/web-chatbot/`

按官方 npm 安装形态落盘——作用域包名 `@datus`、包名 `web-chatbot`、包内容布局与官方发布完全一致：

```
Datus-agent/
└── node_modules/
    └── @datus/
        └── web-chatbot/          ← 官方包名，版本 2.0.0 记录在包内 package.json
            ├── dist/             ← 后端 --chatbot-dist 指向这里
            │   ├── datus-chatbot.umd.js   ← 官方成品，步骤二在此打补丁
            │   ├── datus-chatbot.css
            │   └── *.mjs         ← 官方按需分包，保持相对路径结构
            ├── templates/
            └── package.json      ← 官方元信息，确认 "version": "2.0.0"
```

```bash
cd /data/workspaces/Datus-agent
mkdir -p node_modules/@datus/web-chatbot/dist
BASE="https://unpkg.com/@datus/web-chatbot@2.0.0"
# 官方包内容，按官方相对路径落盘
curl -sL "$BASE/dist/datus-chatbot.umd.js" -o node_modules/@datus/web-chatbot/dist/datus-chatbot.umd.js
curl -sL "$BASE/dist/datus-chatbot.css"    -o node_modules/@datus/web-chatbot/dist/datus-chatbot.css
curl -sL "$BASE/package.json"              -o node_modules/@datus/web-chatbot/package.json
# dist/ 下其余按需分包（chart-renderer / 语言高亮等 .mjs）与 templates/ 一并按原路径下载
```

后端校验条件：`--chatbot-dist` 指向的目录（即 `dist/`）内必须存在 `datus-chatbot.css` 与 `datus-chatbot.umd.js`（源码 `datus/cli/web/chatbot.py`），整个 `dist/` 目录会被静态服务到 `/chatbot-assets/` 路径。

### 步骤二：给组件成品打补丁（注册 openArtifact）

改动文件：`node_modules/@datus/web-chatbot/dist/datus-chatbot.umd.js`（官方成品的本地副本）。

注入点：该文件内 `initChatbot` 函数体（压缩后锚点：`initChatbot=e=>{const{el:A,requestOrigin:t,...`），在启动引导调用之后注入：

```javascript
// 仅当宿主未注册过该能力时补齐（不影响未来官方实现）
if (!(Gt.context && Gt.context.openArtifact)) {
  Gt.setContext({
    openArtifact: function (a) {
      window.open(
        '/chatbot-assets/viewer.html?kind=' + a.kind + '&slug=' + a.slug,
        '_blank'
      );
    }
  });
}
```

要点：

- `Gt`（内部上下文类）在包的模块作用域内，从包外够不到、从包内可直接访问——这是补丁必须落在成品文件内的原因；
- 注入后用浏览器控制台验证：点击产物卡片不再弹提示，而是新开查看器页。

### 步骤三：自写查看器页 viewer.html

放入官方包的 `dist/` 内（`node_modules/@datus/web-chatbot/dist/viewer.html`），随 `/chatbot-assets/` 一并静态服务——查看器页因此也在 8501 域名下。这是本地副本相对官方包的第二处私有修改（新增文件，官方 `dist/` 内没有该文件）。

页面职责：

1. 从地址栏读取 `kind` 与 `slug` 参数；
2. 调用现成接口取产物数据：`GET /api/v1/dashboard/detail?slug=<代号>`（报告为 `/api/v1/report/detail`）；
3. 加载官方查看器组件包 `@datus/web-artifact-render`（公共包源，版本锁定）；
4. 调 `DatusArtifact.initDashboard` 渲染，查询端点指向同源 `/api/v1/dashboard/query`。

启动契约来自仓库内编译页模板的公开写法（`datus/agent/node/visual_artifact/templates/dashboard_index.html`）：加载组件后调 `DatusArtifact.initDashboard({ rootId, dataScriptId, queryEndpoint })`。数据载荷与详情接口的线格式官方已声明对齐（`datus/api/models/dashboard_models.py` 注释："Mirrors the wire shape consumed by the @datus/web-artifact-render"）；实施时以"编译页内联载荷"与"详情接口返回"逐字段比对为准，SaaS 外壳既有用法（`splitArtifactFiles(detail.files)`）可作参照。

### 步骤四：带开关重启服务（运维执行）

```bash
cd /data/workspaces/Datus-agent
uv run datus --web --datasource fujian1127 --host 0.0.0.0 \
     --chatbot-dist node_modules/@datus/web-chatbot/dist
```

### 步骤五：收尾

`.gitignore` 增加一行：`node_modules/`（约 5 兆官方包本地副本不进版本库；仓库此前没有前端依赖，新增该条目无副作用）。

## 四、验证清单

| # | 验证项 | 预期 |
|---|---|---|
| 1 | 聊天页正常加载 | 界面与在线加载版本一致（脚本、样式均来自本地） |
| 2 | 点「查看仪表盘」卡片 | 不再弹「暂不支持」，新标签页打开查看器页 |
| 3 | 查看器页渲染 | KPI 卡、图表、筛选器正常显示 |
| 4 | 切换筛选器 | 查询发往 `/api/v1/dashboard/query` 并正常回填 |
| 5 | 报告产物卡片 | 同一入口可打开（kind=report） |
| 6 | 8501 后端日志 | 无新增错误 |

## 五、约束与风险

1. **升级敏感**：补丁锚定 2.0.0 压缩成品；组件包出新版后需重新下载、重打补丁。固定用本地包反而行为确定；
2. **外网依赖**：查看器页的渲染组件仍从公共包源加载，浏览器需可访问外网（与现状一致）；离线需求可另行用 `--report-dist` 思路落地本地组件目录；
3. **形态取舍**：查看器以新标签页打开为稳妥版；聊天页内侧边面板（SaaS 形态）工程量大得多，不纳入本方案；
4. **产物卡片只在生成回合实时出现，不随历史重放**（2026-12-09 实证）：卡片由节点完成动作经 SSE 实时转换（`datus/api/services/action_sse_converter.py:515` 起，校验 `artifact_kind`/slug/app_jsx_path 后生成 `type:"artifact"` 消息），**不持久化**——旧会话 225 条历史消息中零卡片，刷新/重开后不再显示，与补丁无关。随时可用的替代入口：`/chatbot-assets/viewer.html?kind=dashboard&slug=<代号>`；或在该会话发起一次会产出卡片的编辑/完成回合；
5. **正轨归宿**：本方案本质是替项目方接上"预留但未落地"的扩展点。做稳后建议提炼为增强类需求提交官方——诉求三点：组件包导出上下文注册入口（或 `initChatbot` 增加查看器参数）；`datus --web` 宿主页实现该桥接；产物卡片持久化到历史并在会话重放时还原（当前刷新即失去入口）。

## 六、回退方式

- 去掉 `--chatbot-dist` 参数重启即回到在线加载的原始行为；
- 删除 `node_modules/@datus/` 整个目录即可（该目录是纯本地副本，仓库无其他残留；`.gitignore` 条目可留可删）。
