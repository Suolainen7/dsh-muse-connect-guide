# 本地补丁（基于上游 dsh-muse-connect 0.2.2）

这些 unified diff 由上游 `sizhe03/dsh-muse-connect@0.2.2` 与本地最终修改状态对比
生成，供参考/审阅/复现。它们**不是**上游官方发布，也不保证适用于其他上游版本或
DSH 版本。应用前请读 [../docs/security.md](../docs/security.md) 与
[../docs/attribution.md](../docs/attribution.md)。

## 文件清单

| 补丁 | 对应文件 | 说明 |
| --- | --- | --- |
| `package.json.patch` | `package.json` | `engines.dsh` 与 peer `@deepseek-ai/dsh` 放宽到 `<0.5.0-0`（DSH 0.4.0-rc.2 兼容）+ `_localPatch` 说明 |
| `src_adapter.js.patch` | `src/adapter.js` | `threadScope`、映射读写、带图拒绝、onSession 绑定/不一致审计 |
| `src_turn.js.patch` | `src/turn.js` | `threadSessionId`、回合 `session_id`、sid 校验与 thread 错误文案 |
| `src_thread-map.js.patch` | `src/thread-map.js`（新增） | key → Muse session_id 映射的持久化实现 |
| `vendor_bridge_muse2api_engine.py.patch` | `vendor/bridge/muse2api/engine.py` | 流式抓取重写 + `resume_session_id` / 复用 thread 校验 |
| `vendor_bridge_muse2api_pi_native.py.patch` | `vendor/bridge/muse2api/pi_native.py` | `resume_session_id` 透传、`/thread/{sid}` 导航与路径校验 |

没有修改上游 `app.py`、`pi_host.py`、`setup.js`、`run.mjs` 等文件；`engine.py` 的补丁
同时包含流式抓取与 thread-reuse 两部分，不能单独只应用其中一项（除非自行拆分）。
`src/thread-map.js` 为全新文件，补丁使用 `/dev/null` → `b/src/thread-map.js`。

## 生成方式

用 Python `difflib.unified_diff` 对上游 0.2.2 的对应文件与本地最终文件做统一 diff，
保留原有换行；本地最终状态包括：

1. DSH 0.4.0-rc.2 的 `engines`/peer 范围放宽；
2. 流式抓取与独立完成判定（`engine.py`）；
3. 会话/旁聊复用（`engine.py`、`pi_native.py`、`src/adapter.js`、`src/turn.js`、
   新增 `src/thread-map.js`）。

## 应用建议

1. 准备一份上游 0.2.2 的**干净副本**（保留其 `LICENSE`、`vendor/bridge/NOTICE.md` 等
   归属文件），备份。
2. 按需审阅后在副本上应用补丁；有 git 时可在副本根目录尝试 `git apply --check`
   （未在本仓库中验证于所有平台/工具）；也可手动对照补丁修改。
3. 如果只需 DSH 0.4.0-rc.2 兼容而不需要两项增强，可只考虑 `package.json` 的版本范围
   放宽，跳过其他补丁；但请自行评估上游兼容性。
4. 同步 Python 桥改动到实际 `MUSE_CONNECT_HOME\bridge\muse2api\` 并重启桥；JS 改动需
   重启 DSH。不要将 `provider.json`、`accounts.json`、`thread-map.json`、日志等运行时
   数据提交到仓库。
5. 上游/第三方代码许可与版权见 `third-party/` 与 `THIRD_PARTY_NOTICES.md`。补丁是
   基于 MIT 上游的衍生修改；使用/再分发时保留所有上游归属。

## 未包含

- 上游完整源码（请从上游获取）；
- 本地测试脚本、原始 JSON、bridge 日志、账号/cookie/映射；
- 本地对 `dsh-agent-conductor` 等其他插件或 Windows 环境的修改。

## 已知问题/注意

- `package.json.patch` 中的 `_localPatch` 仅说明本地放宽版本范围，不是上游策略。
- 流式抓取的证据缺口、工具模式下不流式、气泡计数近似判据等见 `docs/streaming.md`。
- 复用回合不会递增 `thread-map.json` 的 `hits`（审计日志只记录首次绑定），详见
  `docs/thread-reuse.md`；映射功能不受影响。
- 应用补丁后建议先跑纯文本 probe、单工具 structured、2 步工具链、流式长回复、同 key
  3+1 会话复用测试；准备回滚。
