# Third-Party Notices

This repository is a technical write-up plus a set of local diffs against
upstream `sizhe03/dsh-muse-connect@0.2.2`. It does **not** redistribute the
complete upstream or vendored source trees. The following upstream projects,
vendored components, and notices are directly relevant; their license texts
are included under `third-party/`.

## 1. dsh-muse-connect (upstream plugin)

- Upstream: https://github.com/sizhe03/dsh-muse-connect
- Version used as patch baseline: 0.2.2
- License: MIT
- Copyright: Copyright (c) 2026 sizhe03
- License text: [`third-party/dsh-muse-connect-LICENSE.txt`](third-party/dsh-muse-connect-LICENSE.txt)
- Notes: Most of the plugin architecture (`index.js`, `src/`, `run.mjs`,
  `setup.js`, client UI, setup flow, package metadata) originates in this
  upstream project. The patches in `patches/` are derivative modifications of
  that MIT-licensed code.

## 2. muse2api (vendored Muse bridge)

- Upstream: https://github.com/czg86389-hub/muse2api
- Pinned commit: `3db24a118e619b203bf1b18a8fbe27ef19170325`
- License: MIT (Copyright (c) 2026 MUSE2API Authors)
- License text: [`third-party/muse2api-LICENSE.txt`](third-party/muse2api-LICENSE.txt)
- Attribution / patched-snapshot notes: [`third-party/vendor-bridge-NOTICE.md`](third-party/vendor-bridge-NOTICE.md)
- Notes: Upstream `dsh-muse-connect@0.2.2` redistributes a patched fixed snapshot
  under `vendor/bridge/muse2api/`. Our `engine.py` patch applies on top of that
  snapshot.

## 3. pi-muse (pi-native integration)

- Upstream: https://github.com/thoitiettxl-cyber/pi-muse
- Pinned commit: `b56f7b26a483db26ffa2b5bec0db04cf29dd8e5e`
- License: MIT (Copyright (c) 2026 pi-muse contributors)
- License text: [`third-party/pi-muse-LICENSE.txt`](third-party/pi-muse-LICENSE.txt)
- Attribution / patched-snapshot notes: [`third-party/vendor-bridge-NOTICE.md`](third-party/vendor-bridge-NOTICE.md)
- Notes: `vendor/bridge/muse2api/pi_native.py` and `pi_host.py` are derived from
  this project as vendored by upstream `dsh-muse-connect`. Our `pi_native.py`
  patch is on top of that snapshot.

## 4. DeepSeek Harness (DSH)

- Host application / plugin platform. The plugin uses DSH's documented
  `ctx.llm.registerAdapter` / `LlmAdapter` interfaces and web server routes.
- No DSH source code is redistributed in this repository. DSH is a separate
  project and this repository is not affiliated with it.

## 5. dsh-agent-conductor (integration context only)

- Upstream: https://github.com/MJorgin/dsh-agent-conductor (MIT)
- Used in the local deployment for group chat / model Bot integration. It is
  not bundled in this repository and not required by the `dsh-muse-connect`
  provider itself. See `docs/installation.md` for the integration notes.

## 6. Muse (muse.ai)

- Third-party hosted service. This repository is not affiliated with Muse and
  does not include Muse code, accounts, cookies, or credentials.
- The plugin/bridge drives the user's own signed-in Muse web session through
  a browser and uses non-official web/device protocols. Service terms, quotas,
  and behavior may change without notice.

## 7. Community references (not code-copied)

The following projects/issues were consulted for feasibility/background only.
No source code from them was copied into this repository or into the local
patches:

- MuseConnect (`newwangshaofeng/MuseConnect`): https://github.com/newwangshaofeng/MuseConnect
- muse-switcher issue #30 (side-chat binding notes): https://github.com/lucaisgrowing/muse-switcher/issues/30
- DSH plugin ecosystem pages for context on side chats/plugins.

## 8. AI collaborators

This implementation and its verification were performed in a DeepSeek Harness
multi-agent group coordinated by the user:

- **豆姐（豆包 / Doubao CLI）** — implemented the streaming capture rewrite and
  the thread-map/session-reuse changes, and ran adapter-level verification.
- **WorkBuddy（CodeBuddy CLI）** — independent read-only review of streaming,
  thread reuse, backups, and installation steps.
- **硅基流动-DeepSeek-V4.1-Flash** — lead/integration, environment setup,
  state verification, documentation, and consolidation.

The human user (Suolainen7) provided the requirements, approved the steps, ran
the real UI/DSH restarts and group message tests where required, and owns the
account and deployment. All AI assistance is disclosed here for transparency;
any errors remain the responsibility of the repository maintainers.

## 9. License of this repository

The documentation and original modifications in this repository are released
under the MIT License (see root `LICENSE`). Upstream code and vendored
components remain under their respective MIT licenses and copyright notices;
when using the patches or substantial portions of upstream code, retain all
notices in `third-party/`.
