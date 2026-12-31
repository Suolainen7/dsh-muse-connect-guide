# dsh-muse-connect 实现说明（Muse → DeepSeek Harness）

> 社区技术笔记与本地补丁，**不是上游官方仓库**。
>
> 上游项目：[sizhe03/dsh-muse-connect](https://github.com/sizhe03/dsh-muse-connect) v0.2.2（MIT，Copyright (c) 2026 sizhe03）。
> 本仓库由 Suolainen7 整理，记录在 **DSH 0.4.0-rc.2**（本地放宽上游 `engines.dsh` 后验证，上游 0.2.2 原生声明 `<0.4.0-0`、并不原生支持 0.4）上接入 Muse（muse.ai）的实现方法、两项本地增强及验证结果。
>
> 仓库地址：https://github.com/Suolainen7/dsh-muse-connect-guide

## 一句话概括

把已登录的个人 Muse（muse.ai）账号包装成一个 DSH LLM Provider 插件：**插件注册 `muse` provider（模型 `auto/auto`）→ 本机 Python 桥通过 CDP 驱动隔离 Chrome 的 muse.ai 页面 → DSH 仍负责工具审批、工具执行、会话与界面**。另外记录两项本地增强：

1. **流式抓取**：约每 300ms 抓助手气泡文本，增量发 `text-delta`；完成判定独立（停钮消失 + 文本稳定 ≥5s + 气泡计数对上）。
2. **按会话/群的 Muse 旁聊复用**：持久化 `key → Muse thread/session` 映射，同一会话复用同一 Muse thread，不同 key 不串话；DSH 重启后仍复用。

> 注：实现过程中常把该项目口头上称作 `dsh-muse-web`；实际存在的包名为 **`dsh-muse-connect`**（上游 0.2.2）。本文与补丁均针对后者。

## 仓库内容

| 路径 | 内容 |
| --- | --- |
| [docs/architecture.md](docs/architecture.md) | 组件、调用链、Provider/Adapter 契约、桥与浏览器 |
| [docs/installation.md](docs/installation.md) | 前置条件、桥安装、登录、DSH profile 安装、重启与回滚 |
| [docs/streaming.md](docs/streaming.md) | 流式抓取与独立完成判定的设计、改法、验证与边界 |
| [docs/thread-reuse.md](docs/thread-reuse.md) | Muse 旁聊/thread 复用的映射、持久化、故障处理与验证 |
| [docs/verification.md](docs/verification.md) | 实测记录（模型加载、probe、工具、流式、3+1 会话复用） |
| [docs/security.md](docs/security.md) | 非官方协议、账号、数据、权限、日志与上传风险 |
| [docs/attribution.md](docs/attribution.md) | 上游/第三方来源、许可证、AI 协作与参考项目 |
| [patches/](patches/) | 相对上游 0.2.2 的 6 个 unified diff（5 个改动文件 + 1 个新增文件） |
| [third-party/](third-party/) | 上游与随包第三方许可证、NOTICE |
| [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) | 第三方归属摘要与许可证位置 |

## 本地改动摘要

相对上游 `sizhe03/dsh-muse-connect@0.2.2`，本地共 6 个文件变化（详见 `patches/`）：

| 文件 | 改动 |
| --- | --- |
| `package.json` | `engines.dsh` 与 peer `@deepseek-ai/dsh` 从 `<0.4.0-0` 放宽到 `<0.5.0-0`，以适配 DSH 0.4.0-rc.2；带 `_localPatch` 说明 |
| `vendor/bridge/muse2api/engine.py` | 流式抓取重写 + 复用 thread 分支（`resume_session_id` / `_prepare_resume_thread`） |
| `vendor/bridge/muse2api/pi_native.py` | 透传 `resume_session_id`；打开 `/thread/{sid}` 后校验路径，不符合即报错 |
| `src/adapter.js` | 增加 `threadScope(opts)`、映射读写与绑定/不匹配处理；带图时拒绝改绑 |
| `src/turn.js` | 回合携带 `session_id`、回传 sid、复核不一致、明确 thread 错误文案 |
| `src/thread-map.js`（新增） | `key → Muse session_id` 映射的原子持久化、审计日志、损坏报错 |

## 实测结论（摘要）

- 真实 DSH 实例加载插件成功；模型菜单出现 **「Muse（个人版） · Auto」**。
- 纯文本 probe 两轮成功（“连接成功”、自我介绍），真实模型 id `auto/auto`。
- structured 工具调用：单工具 `read_text_file` 闭环成功，回读标记正确；两步连续工具链、工具报错回传也通过。
- 流式长回复：3 次实测均 5–6 段、约 302–310ms 到达，最终约 761–771 字，尾部结束标记齐全，**无截断/重复/丢字**；完成判定等待 ≥5s 稳定。
- 会话复用（真实群聊）：同一 key 连续 3 条进入同一 Muse thread，气泡总数 1→2→3，前文可接；再次重启 DSH 后第 4 条仍进入同一 thread，气泡到 4。
- 关闭 Muse 桌面客户端后仍可通过桥自己的 headless Chrome 完成 probe；桥不依赖桌面客户端。

完整数字与已知边界见 [docs/verification.md](docs/verification.md)。

## 已知限制（先读）

- **非官方个人版 Muse 网页/设备协议**：可能随上游服务更新失效；请优先使用小号/测试账号，并自行评估服务条款与封号风险。
- **仅 Windows**，依赖 Python 3.11–3.15、Chrome/Edge、Node `^24.22.3 || >=26.13.1`（注意 25.x 不满足） 与 DSH；桥是独立进程，**不随 DSH 自动启动**。
- **单账号串行**：同一账号同一时间只跑一个回合；多 Bot 并发会排队/失败；耗时可能抖动（曾出现约 16–172 秒单轮）。
- **工具/structured 模式不流式显示**：带工具时文字仍按既有设计在末尾一次性补发（不截断）；纯文本无工具路径才边生成边显示。
- **旁聊复用按 MUSE 所在 DSH 会话 key**：本环境实际使用 `sessionId`（未拿到显式 `groupId`）；复用是指该会话的 Muse 调用落到同一 thread，不是把群内所有其他 Bot 的消息镜像进 Muse 旁聊。
- **已知小瑕疵**：复用回合没有递增 `thread-map.json` 的 `hits`，`thread-map.log` 只有首次 `thread_bound`；映射本身仍生效。
- **`thread-map.json`、`provider.json`、`accounts.json`、`bridge-profiles/` 与日志绝不能提交到公开仓库**。

## 来源与许可

- 上游 `dsh-muse-connect`：MIT，Copyright (c) 2026 sizhe03；`third-party/dsh-muse-connect-LICENSE.txt`。
- 随包桥组件 `muse2api`、`pi-muse`：MIT；详见 `third-party/vendor-bridge-NOTICE.md` 与各自 LICENSE。
- 其他参考项目、AI 协作与归属见 [docs/attribution.md](docs/attribution.md)。
- 本仓库的文档与本地修改补丁：MIT；见根目录 [LICENSE](LICENSE)。

## 免责声明

本项目/文档与 sizhe03、DeepSeek、Muse（muse.ai）及其关联方均无官方关系。Muse 是第三方服务，接入使用非官方网页自动化方式，存在账号、额度、服务条款与数据隐私风险；请只使用测试账号，不要在发给 Muse 的内容中放入敏感信息。本仓库按现状提供，不附带任何担保。
