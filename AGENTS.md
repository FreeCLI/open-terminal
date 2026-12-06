= AGENTS

== Product

`open-terminal` is the FreeCLI **greenfield terminal host** (D). Layout modes are **first-class**:

* **Standalone** -- classic Terminal-like UI (tabs top or left); tabs + surface may share one window (Start Menu / app drawer).
* **Decoupled index** -- calling/index window holds tabs and/or thumbnail grid; live sessions in **separate OS windows**; tabs not glued to PTY chrome.
* **Other** -- future modes OK; do not over-specify.

**Session re-association:** individual sessions or whole multi-tab UIs may handshake with a subscriber UI (tabs, titles, thumb permission / producer). v0: **subscriber + separate session processes** (taskbar-visible); multiple subscribers OK; exclusive manager deferred. Spec: `shell-architecture` `session-association.adoc`; stubs in `source/openterminal/association.d`.

Near-term committed shell-host for env-refresh remains `FreeCLI/terminal` (WT fork).

== Hive paths

* This repo: `$CODE_ROOT/github.com/FreeCLI/open-terminal`
* Libs (path deps): `$CODE_ROOT/github.com/dlang-supplemental/{dew,dui,vello-d,pty-d,vt-d}`
* Spec: `$CODE_ROOT/github.com/FreeCLI/shell-architecture`

== Do not

* Treat decoupled index as the only layout mode
* Implement full association IPC / shm thumbs in the scaffold (spec + stubs only)
* Pretend a full Terminal clone ships in one pass
* Remove or block the WT fork until this host reaches env-refresh parity
* Invent a prior "window piping" dlangui codebase — it was **NOT FOUND**; use `docs/WINDOW-PIPING.adoc` + product model as the seed

== Publish

Host app stays **GitHub-only** initially (not a DUB library). Library pieces stay in dlang-supplemental.
