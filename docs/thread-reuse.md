# 按会话/群的 Muse 旁聊复用与持久化

> 本地增强之二。目标：同一群/会话后续消息复用同一个 Muse thread（旁聊），不同群
> 不串话，DSH 重启后仍复用。本项同时改了桥（Python）和插件（JS），两边的生效条件
> 不同。归属与许可见 [attribution.md](attribution.md)。

## 1. 先确认可复用标识（门禁）

没有可复用标识时不应猜接口硬改。实测确认：

- 桥的 SSE `session` 事件与 `done` 事件含 Muse 的 `session_id`；adapter 的
  `MuseTurn` 会收到该值。
- 桥 `/pi/v1/turn` 接受 `session_id`；`pi_native.py` 的 `RealOps.open()` 在存在
  `host.session` 时会导航到 `https://muse.ai/thread/{sid}`。
- 实验：第 1 轮不带 `session_id` 新建 thread（得到 sid，可记住暗号）；第 2 轮带同一
  sid 发送，桥日志 `page_open session_id=<sid>`、页面气泡数增加，回答正确复述第 1 轮
  暗号。**`session_id` 是可复用的 thread 标识**。
- 关键坑：`engine.chat_stream()` 原来无条件调用 `reset_thread(for_chat=True)`；当
  气泡 ≥24 或存在附件/停止按钮时会跳 `/thread/new`，复用时会静默换线程。补丁在
  复用分支完全绕过这段逻辑。

## 2. 映射设计

### 2.1 文件

- 映射：`%MUSE_CONNECT_HOME%\thread-map.json`（由 `src/thread-map.js` 读写）
- 审计：`%MUSE_CONNECT_HOME%\thread-map.log`
- 仅保存 thread id 与时间/计数/来源；不保存凭证、消息正文或账号信息。

示例（占位符）：

```json
{
  "schema": "dsh-muse-connect/thread-map/v1",
  "updatedAt": "<ISO time>",
  "threads": {
    "session:<stable-dsh-session-id>": {
      "sessionId": "<muse-thread-session-id>",
      "updatedAt": "<ISO time>",
      "hits": 1,
      "source": "sessionId"
    }
  }
}
```

### 2.2 key 选择（`threadScope(opts)`）

优先显式 `groupId`：

- `opts.groupId`
- `opts.session.groupId`
- `opts.group.groupId`
- `opts.group.id`

有则用 `group:<id>`；否则用稳定会话 ID：

- `opts.sessionId` 或 `opts.session.id` → `session:<id>`

记录 `source`（`groupId` / `sessionId`）供核对。**本机真实 DSH 环境里没有拿到 groupId，
实际落盘 key 为 `session:<Bot 在该群的 DSH 会话 id>`**；这不是 `default`，并且在
同一群内稳定。`default` 只会在两者都缺失时出现——本地验收中未出现；若出现，应停下
排查，不能当成功。

### 2.3 持久化实现（`src/thread-map.js`）

- 读：`lookupThread(home, key)`；文件不存在返回空映射；JSON 损坏抛
  `MUSE_THREAD_MAP_INVALID`，**不静默重建/清空**。
- 写：`rememberThread(home, key, sessionId, {source})`；临时文件 + rename 原子替换；
  权限 0600；保留其他 key；最多 200 条（按 `updatedAt` 保留最近）；`hits` 在相同 sid
  时 +1（首次为 1）；写 `thread-map.log` 审计（`thread_bound` / `thread_reused` 等）。
- `forgetThread` 供人工重建某群旁聊；本仓库未提供 UI/CLI 自动化，需按审计/配置手动处理。

## 3. 回合流程

1. `adapter.stream(opts)`：`threadScope(opts)` → key；`lookupThread` 得 `mappedSession`。
2. 若存在 `mappedSession`：
   - `MuseTurn` 带 `threadSessionId`；`start()` 在**纯文本**回合把
     `body.session_id = mappedSession` 发到 `/pi/v1/turn`。
   - 桥 `pi_turn` 用该 session id 创建/查找 `ThreadHost`；
     `RealOps.open()` 导航到 `/thread/{sid}` 并校验 `location.pathname` 确实为
     `/thread/{sid}`；不符则报错（不发任何内容）。
   - `engine.chat_stream(resume_session_id=mappedSession)` 走
     `_prepare_resume_thread()`：校验页面停在目标 thread、无残留停止按钮、只清理
     无关弹窗；**不执行 `reset_thread` / 不跳 `/thread/new`**；否则报
     `thread_mismatch` / `thread_busy`。
3. 新回合（无映射）：桥新建 thread；SSE `session` 事件返回 sid；adapter 的
   `onSession` 捕获后写映射（同 key/Sid 时递增 `hits`）。`done` 前若请求的 sid 与
   实际返回不一致，抛 `MUSE_THREAD_MISMATCH`。
4. 错误处理：
   - 桥返回 `state_unknown` / `thread_mismatch` / `thread_unavailable` / `thread_busy`：
     适配器不静默新开 thread，报 `MUSE_THREAD_UNAVAILABLE` / `MUSE_THREAD_BUSY`
     等明确错误，映射不改。
   - 已绑定 thread + 带图消息：直接拒绝（`MUSE_THREAD_IMAGES_UNSUPPORTED`），因为桥
     图片输入只接受新 thread；不自动换会话。
   - 若旧 thread 在 Muse 失效：实测约 6.9s 内失败，本轮不发送、不新建/不改绑。

## 4. 验证结果（本地实测）

### 4.1 Adapter 级（真实 adapter → 桥 → Muse，独立 Node 进程）

| 次序 | key | 结果 |
| --- | --- | --- |
| 1 | test-group-A | 新建 thread；气泡 0→1；回答“好的” |
| 2 | test-group-A | **复用同一 thread**；气泡 1→2；正确复述暗号 |
| 3 | test-group-A | **复用同一 thread**；气泡 2→3；仍答对 |
| — | test-group-B | 独立 thread；不串线（传输层 sid/气泡为判据） |
| 4 | test-group-A（桥重启后） | **复用同一 thread**；气泡 3→4；仍答对 |

每轮独立 node 进程从磁盘加载映射，等价于 adapter 进程重启；桥重启后第 4 条仍复用，
说明映射不依赖桥内存。失效 thread 报错、带图拒绝两种失败分支也通过。

注意：不能用“B 能否答出暗号”判断隔离——Muse 账号自身可能跨会话记忆（实测 B 也能
答出暗号）；应使用传输层证据（同一 key 同一 sid、不同 key 不同 sid、气泡计数、
映射 hits/审计）。

### 4.2 真实群聊验收（用户实际发送）

- 首次（DSH 重启后）：在测试群中由用户 @<Bot名> 连发 3 条短消息，Bot 回复；
  - 映射 key：`session:<Bot 在该群的 DSH 会话 id>`（source=`sessionId`，**非 default**）；
  - 3 轮桥日志 `page_open`/`turn_done` 均为**同一 Muse sid**；第 2、3 轮日志出现
    “复用 Muse thread … 跳过 /thread/new”；
  - 旁聊内助手气泡总数：**1 → 2 → 3**；
  - 第 2 轮日志中的“气泡 0→2”只是页面刚加载时基线采到 0，最终总数为 2；以总数/最终
    计数为准。
  - 对话上下文连续（先记住 123，再记住 333，最后复述）。
- 跨重启：再次完全退出并重开 DSH 后，用户发第 4 条；桥日志仍为同一 sid、命中复用，
  气泡总数 **3 → 4**。映射从磁盘加载，复用成功。
- 已知小瑕疵：`thread-map.json` 的 `hits` 在复用回合仍为 1，`thread-map.log` 只有
  首次 `thread_bound`，没有后续 `thread_reused` 记录。复用逻辑本身正常；原因是
  `onSession` 在复用回合未触发写回（或未调用 `rememberThread`）。如需审计计数，
  后续可改为在每次成功复用开始时也调用 `rememberThread`（需改 adapter 并重启 DSH）。

## 5. 边界与未验证项

- **粒度**：映射按 MUSE 的 DSH 会话（群成员会话；若 MUSE 作为 lead 则是群会话）绑定；
  本环境未获得显式 `groupId`，所以实际是 `session:<...>`。不同群是否总是分配不同
  成员会话由 conductor 决定；本机只做了 adapter 级不同 key 隔离与一个真实群验收，
  **未做两个真实群的交叉实测**。
- **不是全群镜像**：本实现让同一 DSH 会话的 Muse 调用复用同一 Muse thread；该 thread
  里能看到的是经 DSH 传过来的 prompt 历史（含 conductor 提供的群上下文），不是把群内
  所有其他 Bot 的每条消息自动镜像进 Muse 旁聊。
- **structured/tool 回合的复用**：`turn.js` 的 `session_id` 条件只排除带图回合，
  理论上 structured 回合也会带；但多步工具回合在同一 thread 的复用未单独实测。
- 旧 thread 被删除/失效时会明确报错；需人工删除映射后重发才能重建。
- **long history**：Muse 页面气泡 ≥24 的旧重置路径被复用分支绕过；未在超长会话中
  实测其稳定性与上下文沉淀。
- 桥不随 DSH 自启；映射文件是本地数据，不应公开或提交到 Git。
- `thread-match` 的 `done` 校验是事后校验；`pi_native.open` 与 engine 的双重路径校验
  是实际兜底。
- 并发：单账号串行；同 key 同时两请求仍受 `thread_busy` 保护；多 DSH 实例同时写映射
  无跨进程锁（低概率丢更新）。

## 6. 回滚与运维

- 修改备份（本地）：改前的 `engine.py`、`pi_native.py`（vendor + 已安装副本）、
  `src/adapter.js`、`src/turn.js` 原文件；`src/thread-map.js` 为新增文件可删除。
- 回滚步骤：恢复文件 → 同步安装副本 → 重启桥（Python）→ 重启 DSH（JS）→ 删除
  `thread-map.json`/`thread-map.log`（若需清空绑定）。
- 只清空某群绑定：删除映射文件中对应 key（先确认无进行中回合）；Muse 原 thread 仍
  留在 Muse 侧。
