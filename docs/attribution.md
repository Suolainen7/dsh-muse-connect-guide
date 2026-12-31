# 来源、归属与许可证

本仓库希望明确区分“哪些是别人的/上游的”“哪些是本地新增的”“哪些只是参考”。
许可证原文位于 `third-party/`，摘要见根目录 [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)。

## 1. 直接基于的上游代码

| 项目 | 链接 / 版本 | 许可证 | 我们在其上做了什么 |
| --- | --- | --- | --- |
| **dsh-muse-connect** | https://github.com/sizhe03/dsh-muse-connect · 0.2.2 | MIT · Copyright (c) 2026 sizhe03 | 6 个文件的本地修改/新增（差量补丁在 `patches/`）；不使用其完整源码重新分发 |
| **muse2api** | https://github.com/czg86389-hub/muse2api · 提交 `3db24a118e619b203bf1b18a8fbe27ef19170325` | MIT · Copyright (c) 2026 MUSE2API Authors | 上游已将其固定快照放入 `vendor/bridge/muse2api`；我们在该快照上修改了 `engine.py`/`pi_native.py` 的流式与复用逻辑 |
| **pi-muse** | https://github.com/thoitiettxl-cyber/pi-muse · 提交 `b56f7b26a483db26ffa2b5bec0db04cf29dd8e5e` | MIT · Copyright (c) 2026 pi-muse contributors | 上游将其 `pi_native.py`/`pi_host.py` 集成进桥快照；我们的 `pi_native.py` 补丁位于其上 |

具体归属/补丁细节，上游已在其 `vendor/bridge/NOTICE.md` 中列出版本与哈希；本仓库将其
原文复制为 `third-party/vendor-bridge-NOTICE.md`，并附 `muse2api-LICENSE.txt`、
`pi-muse-LICENSE.txt` 与 `dsh-muse-connect-LICENSE.txt`。

## 2. 平台与集成方（未复制代码）

| 项目 | 用途 | 说明 |
| --- | --- | --- |
| **DeepSeek Harness (DSH)** | 宿主平台；使用其插件/LLM Adapter/Web 服务接口 | 不包含 DSH 源码；无官方关联 |
| **dsh-agent-conductor**（https://github.com/MJorgin/dsh-agent-conductor，MIT） | 群聊/模型 Bot/主管集成（测试环境中为 0.15.1） | 第三方插件，不在本仓库中；安装/版本按上游；我们只描述接入经验与本地兼容补丁的教训 |
| **Muse / muse.ai** | 提供账号与网页服务的第三方 | 非官方接入；不包含 Muse 代码/账号/凭据；无关联 |

## 3. 本地新增内容

以下属于本仓库/本地工作（上游 0.2.2 没有或不同）：

- `docs/*`：架构、安装、流式、会话复用、验证、安全、来源说明（本仓库原创文字）。
- 流式抓取改造：`engine.py` 中的 300ms 采样、安全 diff、独立完成判定（见 patch）。
- 会话/旁聊复用：`thread-map.js`、`adapter.js` 的 `threadScope`/映射、`turn.js` 的
  session_id 逻辑、`engine.py` 的 `resume_session_id`/`_prepare_resume_thread`、
  `pi_native.py` 的复用校验路径（见 patch）。
- `package.json` 的 DSH 0.4.0-rc.2 兼容范围放宽与 `_localPatch` 说明。
- 在本地环境上的安装、接入、测试、验证与文档整理。
- 本地曾写的辅助/测试脚本（未上传；不属于上游）。

## 4. 社区参考项目（未直接复用其代码）

在可行性研究与背景调查中看到/参考过以下社区项目或 issue；最终实现没有复制它们的
代码，线程复用基于上游插件自身的 `session_id` 链路完成。此处如实列出：

- [newwangshaofeng/MuseConnect](https://github.com/newwangshaofeng/MuseConnect) ——
  Muse 多 IM 网关，看到过 `muse-side` 会话模式等概念。
- [lucaisgrowing/muse-switcher issue #30](https://github.com/lucaisgrowing/muse-switcher/issues/30) ——
  记录了群聊场景下 Muse 旁聊绑定的隔离问题，提示了失败风险。
- DSH 插件市场的侧聊/旁聊/群聊类插件说明 —— 仅用于理解“旁聊”术语与生态，未复制代码。

如果你认为还有应归属的来源未被列出，请通过 issue 指出，我们会补充。

## 5. AI 协作与实现分工

本实现是在一个 DeepSeek Harness 多智能体群组中、由用户 Suolainen7 逐步确认完成的。
为透明起见，公开 AI 协作来源：

- **豆姐（豆包 / Doubao CLI）**：实现流式抓取改写、thread-map/会话复用改动，并做
  adapter 级验证（含 3+1 行为、失效 thread、带图拒绝）。
- **WorkBuddy（CodeBuddy CLI）**：只读独立复核流式、会话复用、备份/安装与风险清单；
  多次指出证据缺口与边界。
- **硅基流动-DeepSeek-V4.1-Flash**（本次主管/整合）：环境准备、安装/验证编排、证据
  核对、文档与公开整理。
- **用户 Suolainen7**：需求、确认、实际登录 Muse 小号、真实群聊消息与重启 DSH 等
  必须由人完成的步骤；账号与部署所有者。

最初接入方案由 AI 助手豆包整理；实际落地基于上游 `dsh-muse-connect@0.2.2`，而不是
从头重写上游。AI 协助可能包含错误；最终使用与发布由仓库维护者负责。

## 6. 许可

- 本仓库文档与本地修改补丁：MIT（根目录 `LICENSE`，Copyright (c) 2026 Suolainen7 and contributors）。
- 上游/第三方代码：各自 MIT 许可证与版权声明；补丁属于基于上游的衍生修改，分发或
  大量使用时应保留 `third-party/` 中的所有归属与许可文本。
- “Muse”“DeepSeek Harness”等名称/商标归各自所有者；本仓库不使用其官方标识暗示关联。
