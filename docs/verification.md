# 验证记录

本文汇总本地实际验证结果，便于复现与核对。**不包含**账号、cookie、密钥、实际
Muse thread/session ID、机器路径或用户消息原文。测试使用的 Muse 小号由账号所有者
亲自登录，真实群聊消息也由所有者发送。

## 1. 测试环境

| 项 | 值 |
| --- | --- |
| 操作系统 | Windows |
| DSH | 0.4.0-rc.2（插件 `engines.dsh` 由补丁放宽到 `<0.5.0-0`） |
| conductor | dsh-agent-conductor 0.15.1（第三方，MIT） |
| 插件 | dsh-muse-connect 0.2.2（上游基线）+ 本地补丁 |
| 桥 | 内置 muse2api / pi-muse 快照，bridge 1.6.17；MUSE_CONNECT_HOME 独立目录 |
| Node / Python | Node 24.22.3 系列 / Python 3.12.x（DSH 运行时） |
| 浏览器 | 本机 Chrome（桥用 `--headless=new` 独立 profile） |
| Muse | 个人版小号，Chrome 隔离 profile 手动登录；桌面客户端不在依赖中 |
| 模型 | provider=`muse`，model=`auto/auto`；显示 `Muse（个人版） · Auto` |

## 2. 逐步结果

### 2.1 安装与模型加载

- 上游 0.2.2 原声明 `engines.dsh <0.4.0-0`，在 DSH 0.4.0-rc.2 上被拒绝；仅放宽
  `engines.dsh` 与 peer 范围到 `<0.5.0-0` 后安装成功（代码未改）。
- 进入隔离 DSH profile 并通过 `--dump-config` 确认 `dsh-muse-connect` 注册；真实
  DSH Web 服务启动后，插件设置路由 `/plugins/dsh-muse-connect/setup` 返回 200；
  模型菜单实际显示「Muse（个人版） · Auto」。
- 关闭/重启 DSH 时桥不随之自动启动；桥的常驻/重启需人工安排。
- 在 Muse 桌面客户端**全部退出**的情况下，桥自有 headless Chrome 仍可完成 probe。

### 2.2 登录与纯文本 probe

- 通过 `scripts/login.mjs` 打开隔离 Chrome，由用户本人登录 Muse 小号；桥状态
  `accounts=1`、`healthy=true`。
- 真实 adapter → 桥 → muse.ai 的两轮问答成功：
  - “只回复：连接成功” → `连接成功`（约 55 秒，含冷页面启动）；
  - “用一句话介绍你自己…” → 正常介绍（约 21 秒）。
- 登录后 catalog：`selected_model=auto/auto`、`available_models=[auto/auto]`。
- Muse 桌面客户端退出后，adapter 复测：“只回复：客户端退出仍可用” → 正确回复（约
  24 秒），桥与隔离 Chrome 未重启。

### 2.3 结构化工具调用

- 单工具：提供 `read_text_file` schema，提示词不含测试标记；Muse 按结构化协议发出
  合法 `tool-call`（`finish{kind:'tool-calls'}`，无文本块）；脚本真实读取文件，
  117 字符结果回传后，Muse 的最终回答逐字包含文件内随机标记；`finish{stop}`。
- 两步连续工具链：先读文件 A 再读文件 B，两轮 tool-call 顺序正确（A→B），最终回答
  同时含两个标记；总耗时约 107 秒；未触发重复调用阻断。
- 工具报错：读取不存在文件时，脚本返回 `tool` 结果（`isError`）；Muse 未重复调用、
  未编造标记，如实说明 `ENOENT`。
- 中止：流式生成约 20s、收到约 968 字符时中断；stream 约 4ms 退出，桥确认释放租约；
  随后 probe “只回复：恢复成功” 约 16 秒返回。
  - 注：桥日志的取消回执显示服务端并非硬取消（`cancelled:false`），只是停止向 DSH
    送流并回收页面/租约；不能确认上游生成被硬终止，也不保证节省 token/额度。
- 已知抖动：某轮页面就绪出现约 130s 延迟（工具报错场景总耗时约 172s，仍成功）；
  单步超时预算建议 ≥180s。每轮之间有约 6s 账号释放等待（单账号串行）。

### 2.4 流式抓取

- 3 次约 500–800 字长回复：5–6 个增量/轮，间隔约 302–310ms；拼接总字数
  770 / 761 / 771；末尾 END 标记完整；桥自记字数与拼接长度一致；**无截断/重复/丢字**。
- 文本稳定约 5.2–5.3s、计数稳定约 6.4–6.7s 后完成；停止按钮消失→finish 约
  4.9–5.5s（另有既有 settle 约 6s，末次 delta→finish 约 12s）。
- 短回复与 structured 工具回归通过。已知边界见 [streaming.md](streaming.md)。

### 2.5 会话/旁聊复用

**Adapter 级（真实 adapter → 桥 → Muse；隔离映射目录）：**

- 同一 key 连续 3 条：同一 Muse thread，气泡 1→2→3，暗号上下文可续。
- 不同 key B：独立新建 thread（不同 sid），传输层无串线。
- 桥重启后同 key 第 4 条：仍复用同一 thread，气泡 3→4。
- 旧 thread 失效：约 6.9s 内明确失败，不发送、不新建、不改绑；带图回合拒绝换会话。
- 用独立 node 进程从磁盘加载映射，等价于 adapter 进程重启。

**真实群聊（用户手动发送）：**

- 重启 DSH 后，在群中 @<Bot名> 连发 3 条短消息；映射首次写入：
  `thread-map.json` 的 key 为 `session:<MUSE 在该群的 DSH 会话 id>`（非 `default`，
  `source=sessionId`）。
- 桥日志 3 轮均为同一 Muse sid；第 2、3 轮出现 `复用 Muse thread … 跳过 /thread/new`
  记录；助手气泡总数 1→2→3；上下文连贯（123/333 复述正确）。
- 再次完全退出并重开 DSH 后，用户发第 4 条：桥日志仍复用同一 sid，气泡总数 3→4。
- 已知小瑕疵：复用回合不递增 `hits`，`thread-map.log` 只有首次 `thread_bound`；
  映射本身仍生效。详细说明与修复建议见 [thread-reuse.md](thread-reuse.md)。

## 3. 未完成/未充分验证

- 两个真实群之间的交叉隔离（仅 adapter 级不同 key 验证）。
- structured/多步工具回合在同一 thread 下的复用行为与长历史沉淀。
- 超长会话（气泡数 ≥24）的复用分支稳定性；虽然代码绕过旧重置逻辑。
- 同 key 并发、`thread_busy` 边界、`MUSE_THREAD_MISMATCH` 事后校验的实际触发。
- `preventReplay` 在真实模型重复请求下的触发。
- 多账号并发；长期运行/风控/额度耗尽/登录轮换的完整覆盖。
- 桥自启/守护；桥进程被会话清理后的自动恢复（本地由管理员手动重启）。
- 流式改动的 #1/#2 原始 JSON 未保存，只剩 #3 原始数据；探测脚本日志路径笔误
  导致空字段（不影响结论，但证据完整性有限）。
- 当前没有把“群内其他 Bot 的全部消息自动镜像进同一 Muse 旁聊”作为能力交付；
  见 [thread-reuse.md](thread-reuse.md) 的粒度说明。

## 4. 公开说明

本仓库只保留验证摘要与通用方法；测试脚本、原始 JSON、桥日志、映射、账号数据与
浏览器 profile 均未上传。复现时请在你自己的隔离环境/测试目录进行，使用测试账号。
