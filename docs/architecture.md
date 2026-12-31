# 架构与数据流

本文描述 `dsh-muse-connect@0.2.2`（上游 `sizhe03/dsh-muse-connect`）如何把 Muse
接入 DeepSeek Harness（DSH），以及本地补丁改动了哪些边界。上游代码与许可证归属见
[attribution.md](attribution.md)。

## 1. 组件总览

```text
DeepSeek Harness (DSH) host
└─ 插件 dsh-muse-connect
   ├─ index.js                 注册 LLM Adapter / 安装设置路由
   ├─ src/config.js            读取 MUSE_CONNECT_HOME/provider.json 与环境变量
   ├─ src/adapter.js           LlmAdapter：listModels/resolveModel/prepareCall/stream
   ├─ src/turn.js              单次 Muse 回合；向本机桥 POST /pi/v1/turn 并读 SSE
   ├─ src/structured.js        结构化工具计划协议（JSON 数组）
   ├─ src/tool-schema.js       DSH 工具 schema → Muse 命令 schema
   ├─ src/prompt.js            组装 prompt / 历史 / 工具目录 / 工具结果
   ├─ src/thread-map.js        （本地新增）key → Muse session_id 映射持久化
   ├─ setup.js / client.js     设置页与状态 UI
   └─ run.mjs / scripts/       桥安装、启停、状态、登录运维 CLI
        │
        │ HTTP loopback: 127.0.0.1:18620（随机/本地 bridge key；默认 DPAPI 保护）
        ▼
本机 Python 桥（FastAPI：muse2api + pi-muse 集成）
   ├─ app.py / pi_native.py / pi_host.py   回合 SSE、账号池、线程宿主
   ├─ engine.py                            Muse 页面驱动、文本抓取、线程重置/复用
   ├─ cdp.py                               Chrome DevTools Protocol 极简客户端
   ├─ account_vault.py / store.py          账号文件（DPAPI）与用量/状态存储
   └─ admin.html                           本地桥管理/账号状态页
        │ CDP: 127.0.0.1:19220
        ▼
隔离 Chrome（桥自己的 --user-data-dir）
   └─ https://muse.ai/ 的网页会话（旁聊/thread）
```

Muse 桌面客户端**不是**依赖项。桥自己启动 Chrome（本机为 `--headless=new`）并维护
独立浏览器 profile；关闭桌面客户端后仍可工作，只要桥、桥的 Chrome 与登录态仍有效。

## 2. DSH 插件层

### 2.1 注册与生命周期

`index.js`（上游实现）导出 `inject = ['llm']`，在 `apply(ctx)` 中：

1. `loadConfig()` 读取 `MUSE_CONNECT_HOME/provider.json` 与环境覆盖；
2. `createMuseAdapter(config, ...)` 创建 adapter；
3. `ctx.llm.registerAdapter([config.provider], adapter)` 注册 provider（默认 `muse`）；
4. `registerSetup(ctx, config)` 注册 `/plugins/dsh-muse-connect/setup` 等设置路由；
5. `ctx.effect()` 在卸载时 release adapter 并调用 `adapter.close()`。

`cordis.patch.yml` 只有 `insert` 插件条目；包通过 DSH 的 bundle 机制进入 profile。
`package.json` 的 `dsh.client` 声明 web 客户端 UI；`setup.js` 还会注入 webServer /
connection 来提供设置/状态接口，因此 profile 需要有 web-app 或 desktop-host 提供的
web 服务层。

### 2.2 Adapter 契约

`src/adapter.js` 返回的接口与 DSH `LlmAdapter` 对齐：

| 方法 | 作用 |
| --- | --- |
| `providerInfo(provider)` | `{ id: provider, name: 'Muse（个人版）' }` |
| `providerRetryPolicy()` | `mode: normal`；`maxRetries: 0`（不自动重试模型请求） |
| `imageRequestPricing()` / `imageRequestTarget()` | 按 DSH 默认/图片尺寸处理 |
| `listModels(provider)` | 从桥 `/pi/v1/models` 读 catalog；读不到时回退 `auto/auto`（显示 `Muse（个人版） · Auto`） |
| `resolveModel(provider, model)` | 返回 `id` 严格等于入参的 DSH model 信息（context 350000、defaultMaxTokens 32768 等来自上游） |
| `prepareCall(provider, model, signal)` | 返回 `{ model, stream }` |
| `stream(opts)` | 核心：messages/tools/signal/sessionId/purpose → 文本或工具事件 |
| `close()` | 释放活动回合 |

实测 catalog（登录后）为 `selected_model=auto/auto`、`available_models=[auto/auto]`；
显示名称为 `Muse（个人版） · Auto`。上游把 `auto/auto` 同时用作兜底与真实模型 id；
代码中 `resolveModel` 要求 `id` 与传入 model 一致，模型名以真实 catalog 为准。

### 2.3 一次回合

1. DSH 调 `adapter.stream(opts)`；`opts` 包含 `messages`、可选 `tools`、`signal`、
   `sessionId`（或 `session.id`）、`purpose` 等。
2. `purpose` 非空（辅助请求，如标题/摘要）走 `streamAux`：不带工具、不写入 thread 映射，
   整轮完成后返回文本块。
3. 正常回合：
   - 本地新增的 `threadScope(opts)`确定映射 key；读 `thread-map.json` 得到已绑定
     的 Muse `session_id`（thread id）。
   - `buildMusePrompt()` 把 system/历史/当前用户消息/工具目录（或结构化计划指令）拼成
     一次 Muse prompt。
   - 结构化模式（默认 `toolTransport: structured`）且存在工具时生成随机 `planId`，
     并在 prompt 中要求 Muse 每一步只输出一个 JSON 数组：
     `["call","<planId>","<tool>",{...}]` 或 `["answer","<planId>","<text>"]`。
   - `MuseTurn.start()` POST 到 `http://127.0.0.1:18620/pi/v1/turn`（或 `/images`），
     带 `client_id`、超时、可选 `session_id`（本地新增）与工具节点信息。
   - 桥返回 SSE：`session`（带 Muse session_id）、`text` 增量、`activity`、`tool`、
     `done`、`error` 等。
   - Adapter 把事件转换为 DSH 的 `block-start` / `text-delta` / `block-end` /
     `tool-call-delta` / `finish` 等。工具调用以 `finish.reason.kind='tool-calls'`
     结束，由 DSH 审批/执行；工具结果作为 `role:'tool'` 消息回到同一 `sessionId` 的
     下一次 `stream`，触发下一步。
   - 若 Muse 返回 `["call",...]`，adapter 校验 `planId`、工具名、参数必填/类型后生成
     `tool-call` 块（id 前缀 `dsh-`）；解析失败直接抛错，不伪装成已调用。`preventReplay`
     会阻止完全相同的上一操作重复执行。
4. `finish{kind:'stop'}` 仅在桥确认回合完成、文本/结构化答案就绪后发出。

## 3. 桥层

- **安装**：`run.mjs bridge install` 随包部署 `vendor/bridge/muse2api` 到
  `%MUSE_CONNECT_HOME%\bridge\muse2api`，创建隔离 Python venv 并安装固定哈希 wheel；
  写入 `bridge/install.json`（版本/提交/哈希，不含密钥）；初始化 `provider.json`、
  `.env`（桥密钥 DPAPI/环境变量保护）。
- **进程**：`run.mjs bridge start` 在后台启动 `uvicorn app:app`，PID 写 `bridge.pid`，
  日志追加 `bridge.log`。桥是独立进程，**不跟 DSH 生命周期**；DSH 重启后仍在，反之
  桥停止时需手动 `bridge start`。
- **账号**：`scripts/login.mjs` 打开隔离 Chrome profile，由真人在 muse.ai 登录小号；
  脚本只提取所需 cookie（`hatch_sess`）并 POST 到桥 `/admin/accounts`，由桥以
  Windows DPAPI 加密写入 `accounts.json`；不打印 cookie 值。`one-tap` 续签/保活在
  桥内实现，依赖账号和网页会话。
- **浏览器**：`engine.py` 使用本机 Chrome/Edge（默认探测系统路径，或
  `MUSE2API_CHROMIUM` 指定），`--remote-debugging-port=<cdpPort>`（默认 19220），
  `--user-data-dir=<MUSE_CONNECT_HOME>\bridge-profiles\...`。桥驱动页面加载、
  输入、发送、抓取助手气泡并判定完成。
- **HTTP**：桥是 loopback 服务，主要由插件调用（`/pi/v1/turn`、`/pi/v1/models`、
  `/pi/v1/thread/*`、`/admin/*`）。桥密钥默认由 DPAPI 保护，不写入仓库或日志。

## 4. 网页抓取层

- 选择器来自上游 `engine.py`：`textarea` 输入框、`[data-testid="hatch-composer-send-button"]`
  发送、`[data-testid="hatch-composer-stop-button"]` / `aria-label` Stop/停止、
  `div[class*="hatch-chat-groupable-bubble"]` 内的 `hatch-agent-bubble-bg` 助手气泡、
  `chat-user-bubble` 用户气泡、`hatch_sess` 登录 cookie。
- 发送前用 React 原生 setter / `Input.insertText` 设值并派发 input/change；发送后轮询
  页面 DOM。**文本流式抓取与完成判定**的本地改造见 [streaming.md](streaming.md)。
- **thread（旁聊）**：Muse 的 `session_id` 就是可复用 thread 标识；桥可在打开页面后
  导航到 `/thread/{sid}`。原实现会无条件 `reset_thread(for_chat=True)`（>24 气泡等
  条件下跳 `/thread/new`），会静默换线程；本地补丁的复用分支绕开它，详见
  [thread-reuse.md](thread-reuse.md)。

## 5. 持久化与边界

| 数据 | 位置（本地） | 是否应公开 |
| --- | --- | --- |
| 桥配置/密钥 | `%MUSE_CONNECT_HOME%\provider.json` | 否（密钥/DPAPI 数据） |
| 账号 cookie | `...\bridge\muse2api\data\accounts.json` | 否（DPAPI 密文） |
| Muse thread 映射 | `%MUSE_CONNECT_HOME%\thread-map.json` | 否（含 session id/使用痕迹） |
| 审计日志 | `...\thread-map.log`、`bridge.log`、`bridge.pid` | 否（可含使用记录） |
| 浏览器 profile | `...\bridge-profiles\` | 否（登录态） |
| 安装清单 | `...\bridge\install.json` | 一般可（不含密钥；仍需检查） |

本仓库**不包含**上述任何运行时数据。设置/登录/桥启动由用户本地完成。
