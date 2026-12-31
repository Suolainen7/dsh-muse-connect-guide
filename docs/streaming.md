# 流式抓取与独立完成判定

> 本地增强之一。改的是上游 `vendor/bridge/muse2api/engine.py` 的聊天回合抓取逻辑。
> 本项修改未改 `src/adapter.js`。应用补丁前请先读 [attribution.md](attribution.md) 与
> [security.md](security.md)。

## 1. 改动前的行为

上游 `_chat_stream_turn()` 大致是：

- 以约 60ms 间隔轮询页面；用 `_POLL_CHAT_JS` 取最后一个助手气泡文本与停止按钮状态；
- 文本变化时按前缀差量 `yield delta`；
- 完成判据：`stop` 按钮消失后文本稳定约 10 个轮询（≈0.6s）即 `return`；`stop` 仍在时
  即使稳定约 90s 也会早退；
- 不校验气泡计数，也不要求真正的 ≥5s 稳定。

问题：Muse 页面会在渲染/分段刷新中暂停，过短的稳定窗口可能提前结束、截断长回复；
过早完成也会让“增量显示”与“真正完成”混在一起。

## 2. 需求与设计

需求：生成中每约 300ms 抓助手气泡 `innerText`，与上次已发送文本 diff 后发增量
`text-delta`；**完成判定独立**——停止按钮消失、文本连续稳定 ≥5 秒、气泡计数对上，
三者同时成立才发 finish；增量只显示，不判完成。

实现（`patches/vendor_bridge_muse2api_engine.py.patch`）：

### 2.1 采样与差异

- `_CHAT_POLL_INTERVAL = 0.3`：首字与生成阶段统一 300ms 轮询。
- `_poll_chat_state()`：用现有 `_POLL_CHAT_JS` 获取 `cnt`（非空助手气泡数）、`total`
  （助手气泡总数）、`txt`（最后一个非空助手气泡文本）、`stop`（停止按钮是否在）。
- `_diff_chat_text(sent, cur)` 三种结果：
  - `append`：`cur` 以已发送文本为前缀，仅发新增后缀；
  - `regress`：DOM 回退/变短（渲染重排），**不发 delta，保留最长已发送前缀，不重发旧
    文本**；
  - `rewrite`：中段被改写时，按公共前缀后尾部补发并记 warning（潜在风险见第 4 节）。

### 2.2 完成判定（与增量解耦）

在 `_chat_stream_turn()` 中维护时间锚点（`time.monotonic()`）：

1. **停止按钮消失**：本帧 `stop == false`，且记录过 `stop_gone_at`；`stop == true` 时
   **永不 finish**（原 `has_stop and stable >= 1500` 早退被移除）。
2. **文本连续稳定 ≥5s**：以 `text_anchor` 为锚；文本任何变化（包括回退/重写）都会把
   锚点推到当前时间；仅当 `now - text_anchor >= 5.0` 才满足。
3. **气泡计数对上**：实现为 `cnt_now > base_agent`（相对发送前基线确实新增了本次回复
   的助手气泡）且 `now - cnt_anchor >= 5.0`（稳定窗口内 `cnt/total` 未变化）。
   这不等同于与某个外部期望计数精确核对，属于近似判据。
4. 三者同帧成立才 `return`，由上层发 `turn_done` / adapter `finish`。
5. `sent` 为空时不判完成；原 `deadline`、`first_token_timeout`、`idle_timeout` 等
   超时预算保持不变，超时仍抛 `MuseTimeoutError`。
6. 回合结束会打一行摘要日志：字数、增量数、改写次数、文本/计数稳定时长、气泡
   前后计数、停钮消失时长、首字/总计耗时（不含正文）。

### 2.3 透传层

- `pi_host.py` / `pi_native.py` 不变：桥按 SSE `text` 增量传给插件；`text_done` 后
  走 settle/watch，`done` 后 adapter 才发 `finish`。
- `src/adapter.js` 未改：非 structured（`planId == null`，例如无工具纯文本）时
  `append(ev.delta)` 实时产生 `text-delta`；structured/tool 模式仍会抑制流式文本，
  见第 4 节。
- `engine.chat_stream()` 在纯文本循环中调用；本项改动随桥进程生效（**只需重启桥**）。

## 3. 验证结果（本地实测）

三次长回复（真实 adapter → 桥 → muse.ai，未带工具），要求分段输出并以 END 标记结尾：

| 回合 | 首个 delta（adapter 侧） | 增量数 / 各段字数 | 间隔 | 末次 delta | finish | 拼接字数 | 结尾标记 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 长 #1 | 22.67s | 5 段：301/148/173/89/59 | 303–304ms | 23.88s | 35.83s | 770 | 完整 |
| 长 #2 | 21.69s | 5 段：265/88/168/129/111 | 306–310ms | 22.92s | 34.94s | 761 | 完整 |
| 长 #3 | 18.30s | 6 段：248/74/157/156/114/22 | 302–306ms | 19.82s | 31.73s | 771 | 完整 |

- 桥日志自记的“文本 N 字”与 adapter 拼接长度相等（770/761/771），无重复、无丢字；
  结束标记在文末（距文末仅换行/收尾），**无截断**。
- 停止按钮消失、文本稳定（约 5.2–5.3s）、计数稳定（约 6.4–6.7s）三者满足后才结束；
  原先 0.6s / 90s 早退已删除。
- 短回复（4 字）与单工具 structured 回归通过：工具回合 step1 无文本 delta、发出
  `read_text_file` → `finish{tool-calls}`；step2 仅末尾文本 → `finish{stop}`。

## 4. 已知边界与复核意见

WorkBuddy 独立复核给出 **CONDITIONAL PASS**，要点：

- **“边生成边显示”是分块增量**：实测增量集中到达（约 302–310ms 一段），Muse 页面本身
  成块刷新，不是逐字打字机；且每轮末次 delta 到 finish 约 12s（5s 稳定 + 既有 settle
  约 6s），观感是“说完后约 12 秒才标记完成”。
- **带工具/structured 模式不流式**：`adapter.js` 在 `planId` 存在时丢弃 `text` 增量，
  最终答案在 `parsePlan` 后一次补发；不截断但不能边生成边看。纯文本无工具路径才流式。
- **“气泡计数对上”是近似判据**：代码只验证“新气泡出现 + 计数连续 5s 不变”；且没有
  显式要求“曾见 stop=true”，若页面从不渲染停止按钮，停钮条件可能退化（本轮日志有
  stop 出现/消失的间接证据）。
- **采样失败帧**会把 `cnt/total` 归零并可能当作 `stop=false`，实际后果是延长等待而非
  提前完成（但报告措辞曾写“跳过该帧”，不完全准确）。
- **rewrite 分支**：DOM 回退后再出现不同文本时，当前实现按公共前缀之外补发，理论上
  可能重复/错序少量内容；本轮 0 次触发，属于未充分验证的边界。
- **证据缺口**：长回复 #1/#2 的原始 JSON 被覆盖（仅保留 #3 的原始数据）；探测脚本
  读 bridge 日志时路径写错，导致 JSON 中 `bridgeLogKey` 为空（实际日志另行人工读取，
  内容对得上）。这些不影响核心结论，但证据完整性有限。
- 两步工具链、中止回归在流式改动后未复测（在后续会话复用改动前后分别做过其他回归）。
- 桥不随 DSH 自启；机器重启/桥退出后需手动启动。

## 5. 回滚

恢复 `vendor/bridge/muse2api/engine.py` 与安装副本到备份版本，重启桥；`adapter.js`
未在本项改动，无需重启 DSH。本仓库 `patches/` 中 `engine.py` 的最终 diff 同时包含
本项与后续 thread-reuse 的改动；如需单独回滚，请使用你自己的改前备份。
