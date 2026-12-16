# Livelier: work

The work list for this repository, in [Tasklines](https://github.com/curtcox/todo/blob/v0.1.0/docs/formats/tasklines.md):
the only record of what is done and what is left. [todo/master_plan.md](todo/master_plan.md) holds the
design and the implementation record. Agents: see "Work tracking" in [AGENTS.md](AGENTS.md).

The v1 implementation was recorded on 2026-10-29 and is deployed at https://curtcox.github.io/livelier/.
The v2 ideas in the master plan's "Risks and open items" are not planned.

- @curt Owner can:decide,review,release,secrets,ops,legal
- @claude Coding agent can:js,css,html,tests,docs
- @hashbin hashbin.org, in ../hashbin.org

## Phases

From the master plan's "Phases". All were done by the implementation record of 2026-10-29.

- [x] Spike: de-risk the sandboxed frame ^spike
- [x] Skeleton and deploy ^skeleton
- [x] Kernel core ^kernel
- [x] Compiler and scripting ^compiler
- [x] Tools ^tools
- [x] Program model and shell ^shell
- [x] Sharing ^sharing
- [/] HashBin ^hashbin
  Built: SDK v0.4.0, store and panel, `#cid` auto-load, the Publish redirect. The public client ID is still empty, so saving is not enabled.
  - [ ] Register the HashBin app with the return URL in the master plan ^hashbin-register needs:ops who:curt #external
  - [ ] Fill in the client ID and enable saving ^client-id after:hashbin-register
- [x] Mobile ^mobile
- [x] Gallery and docs ^gallery
- [x] Offline/PWA ^offline
- [x] Tests, CI and docs ^tests-docs

## Ecosystem principles

One task per declared deviation's plan (AGENTS.md, "Deviations"). When a task is done, remove
its deviation from AGENTS.md in the same commit.

- [ ] Reject unknown classes and properties visibly when loading a world, or keep this as a permanent deviation ^unknown-state needs:js
  §7.2. `kernel/serializer.js` loads an unknown class as `Morph` and drops unknown properties with a warning.
  Owner 2026-12-16 (asked in session): reject visibly: refuse to load, and name the unknown class or property
- [ ] Generate the CSP in `index.html` and `gallery.html` from `fragment-kit.config.json` ^csp-from-config
  §3.2.1. It hard-codes `https://ai.hashbin.page` and the content hosts.
