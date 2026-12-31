# 安装与接入

> 先读 [security.md](security.md)。以下为上游 0.2.2 的安装流程 + 本仓库本地补丁的
> 适用前提，使用占位符路径。命令和端口均来自上游 README 与本地实测，但**上游版本/
> DSH 版本变化后请以实际源码和官方说明为准**。

## 1. 前置条件

- Windows（上游仅支持 Windows）。
- DSH（实测 **0.4.0-rc.2**）；上游 0.2.2 原先声明 `engines.dsh <0.4.0-0`，本地通过
  `patches/package.json.patch` 放宽到 `<0.5.0-0`。上游可能在更新的 DSH 上另有兼容问题。
- Node.js（上游要求 `^24.22.3 || >=26.13.1`）；桥/适配器使用 Node 24 系列。
- Python 3.11–3.15（需 venv/pip；本机实测 3.12.14）。
- Chrome 或 Edge（桥通过 CDP 驱动；实测 Chrome）。
- 一个 **Muse 小号/测试账号**；登录必须由真人在隔离 Chrome 中完成。不要使用主号。
- 足够磁盘空间与**本地**数据目录（`MUSE_CONNECT_HOME` 建议脱离 OneDrive）。

## 2. 取得代码与补丁

1. 从上游获取 `sizhe03/dsh-muse-connect@0.2.2`（MIT）。上游 README/NOTICE 是主要依据。
2. 如需本仓库记录的两项增强（流式抓取、按会话复用 Muse 旁聊）及 DSH 0.4.0-rc.2
   兼容，在**副本**上审阅并应用 `patches/` 中的 6 个 unified diff。补丁来自本地最终
   状态，基于上游 0.2.2；不保证直接应用于其他版本。
3. 不要将运行时数据复制进源码树。

## 3. 安装顺序（两种路径，别混）

- **注册表/发布包路径**：先把插件装进 DSH profile（第 5 节），`run.mjs` 随插件进入
  profile 的 `node_modules` 后，再在该插件目录里装桥。插件未装时没有 `run.mjs`，
  不能先装桥。
- **link 本地副本路径**（本仓库实测）：本地已有完整插件目录，可先在该目录装桥、
  登录，再 `dsh plugin add link:<插件目录>` 装进 profile。

下面第 3.1 节按 link 本地副本写；走注册表路径的，先做第 5 节再回来装桥。

### 3.1 安装/启动桥

在插件目录运行（路径用占位符）：

```powershell
$env:MUSE_CONNECT_HOME = '<本地持久目录，例如 %LOCALAPPDATA%\dsh-muse-connect>'
node .\run.mjs bridge install --python <python.exe> `
  --url http://127.0.0.1:18620 --cdp-port 19220 --start
node .\run.mjs bridge status
```

- `bridge install` 会复制随包桥源码、创建 venv、安装固定哈希的 Python 依赖、写入安装
  清单与 DPAPI 保护的桥配置。首次需要网络或 pip 缓存。
- 默认 loopback：桥 18620、CDP 19220；端口应空闲。
- 桥是独立后台进程，**不会随 DSH 自动启动**。DSH 重启后桥通常仍在；机器重启/桥崩溃
  后需手动：

```powershell
$env:MUSE_CONNECT_HOME = '<同上>'
node .\run.mjs bridge start
```

- 不要同时运行两个使用同一账号/同一 `MUSE_CONNECT_HOME` 的桥；不要与其他
  `dsh-muse-media` 等插件混用同一账号数据目录（上游 README 亦提醒）。

## 4. 登录 Muse 小号

桥运行时，在插件目录另开终端（保持同一 `MUSE_CONNECT_HOME`）：

```powershell
node .\scripts\login.mjs --timeout 300
```

- 脚本打开**隔离 Chrome** 到 muse.ai；由你在窗口中手动登录小号。
- 脚本只读取所需 cookie（`hatch_sess` 等）导入桥 `/admin/accounts`，随后关闭浏览器；
  cookie 值不打印；桥以 DPAPI 保护账号文件。
- 登录完成后确认：

```powershell
node .\run.mjs status
```

应显示已配置 bridge、bridge 可用；`bridge status` 中 `accounts` 为 1（或你的账号数）。
若桥显示 `accounts=0`，不要继续建 Bot。登录态过期/被挤掉时需重新登录。

## 5. 安装到 DSH profile

**先备份**目标 profile 的 `package.json`、`pnpm-lock.yaml`、`cordis.patch.yml`，以及
共享群库（如使用 conductor）的 `conductor-native.json` / `conductor-crew.json`。不要
同时开两个使用同一群库的 DSH 实例。

- 本地实测安装方式（link 本地副本）：

```powershell
dsh plugin --profile <profile> add link:<你的插件目录>
```

- 也可按上游说明从发布包/registry 安装；上游 0.2.2 的 `engines.dsh` 限制会拒绝
  DSH 0.4.0-rc.2，需先按本仓库补丁放宽或在 DSH 允许的版本上使用。
- profile 的 `dsh.profile.bundles` 应包含所需内建层（至少 base、web-app；桌面端还需
  desktop-host / 现有桌面层）与 `dsh-muse-connect`。不要用 `dsh plugin add` 去安装
  `@deepseek-ai/dsh-web-app` 这类内建 bundle；按 profile 已有 bundles 顺序处理。
- 若为桌面 profile，插件 `dsh.client.platform='web'` 可随 desktop-host + web-app 加载；
  是否需要调整 bundle 取决于你的 profile。
- 修改 profile 后**完全退出并重启 DSH**；Python 桥改动只需重启桥，**adapter.js /
  thread-map.js 等 JS 改动需要重启 DSH** 才生效。

## 6. 验证模型与接入 conductor（可选）

1. 打开 DSH 模型下拉/设置，确认出现 **「Muse（个人版） · Auto」**（provider=`muse`，
   模型 id=`auto/auto`）。
2. 用一小段纯文本对话测试（如“只回复：连接成功”）。
3. 若用 `dsh-agent-conductor` 做群聊/主管（第三方，MIT）：
   - 新建一个 **模型 Bot**（不是 CLI Bot）；provider 选 `muse`，模型选
     `Muse（个人版） · Auto`（`auto/auto`）。
   - conductor 要求群主管是模型 Bot 且模型在 catalog 中；每群上限 8 个 Bot。
   - 实测环境：MUSE 已作为模型 Bot 加入群并正常回复；是否将其设为 lead 取决于群设置。
   - 该集成不属于本仓库的 `dsh-muse-connect` 插件代码；conductor 的版本/安装按上游。
4. 本机实测中，`dsh-agent-conductor` 升级/重装曾覆盖自己做的本地兼容补丁；如你也对
   其他插件打本地补丁，安装插件前应备份、安装后核对哈希。

## 7. 更新、启停与回滚

- **改 Python 桥代码**：同步到 `%MUSE_CONNECT_HOME%\bridge\muse2api\`，先 `bridge stop`
  再 `bridge start`（确认没有进行中的 Muse 回合），桥日志确认 healthy、accounts=1。
- **改 adapter/turn/thread-map 等 JS**：需要重启 DSH；仅重启桥不够。
- **改前备份**被改文件（本仓库的本地补丁备份路径不在公开仓库中；按你的环境自建）。
- **回滚**：先恢复到插件源文件与已安装桥副本，再按上述顺序重启桥/DSH；回滚 `package.json`
  等依赖变更需同步更新 profile 依赖/锁文件。若仅移除 thread 绑定，可删除
  `thread-map.json` 中的该 key（先确认无进行中回合）。
- 桥不随 DSH 自启；需要长期使用时，请自行安排桥的启动（本仓库不提供守护进程服务）。

## 8. 运行期操作注意

- 只使用小号；不要在发给 Muse 的 prompt/文件里放敏感信息、生产凭据或客户资料。
- 单账号串行：不要并发多个 Bot 同时打同一账号；遇到 `account_busy` 时等待或重试，
  不要手动重发已执行的工具。
- 首次使用 thread 复用：第一条真实群消息会创建 `thread-map.json`；确认日志里的 key
  不是 `default`。具体检查方法见 [thread-reuse.md](thread-reuse.md) 与
  [verification.md](verification.md)。
- 图像回合在已绑定 thread 时会被本地补丁明确拒绝（桥只接受新线程的图片输入），
  不会静默另开旁聊。
