# Livelier: work

The work list for this repository, in [Tasklines](https://github.com/curtcox/todo/blob/v0.2.0/docs/formats/tasklines.md):
the only record of what is done and what is left. [todo/master_plan.md](todo/master_plan.md) holds the
design and the implementation record. Agents: see "Work tracking" in [AGENTS.md](AGENTS.md).

The v1 implementation was recorded on 2026-10-29 and is deployed at https://curtcox.github.io/livelier/.
The v2 ideas in the master plan's "Risks and open items" are not planned.

- @curt Owner can:decide,review,release,secrets,ops,legal
- @claude Coding agent can:js,css,html,tests,docs
- @hashbin hashbin.org, in ../hashbin.org
- @fragmentkit Fragment Kit, in ../Tools-for-pages-with-state-in-URL-fragments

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
  - [x] Register the HashBin app with the return URL in the master plan ^hashbin-register needs:ops who:curt #external done:2026-12-31
    Owner 2026-12-31 (asked in session): tick it. HashBin /api/publish/app confirms app_f044e0da-520a-4196-81f5-041c78f43c02 for https://livelier.hashbin.page/.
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
- [x] Generate the CSP in `index.html` and `gallery.html` from `fragment-kit.config.json` ^csp-from-config done:2026-12-31
  §3.2.1. It hard-codes `https://ai.hashbin.page` and the content hosts.
  Done 2026-12-31: scripts/csp.mjs writes both policies from scripts/csp.json and the hosts in fragment-kit.config.json; `npm run check` refuses a stale page. gallery.html had no policy and now has one.

## Diagnostics

- [x] Fragment Kit releases "Report a problem" (its ^diag-kit) ^diag-ready who:fragmentkit #external done:2026-12-27
  Fragment Kit v0.12.0 is released (2026-12-23) with it
  Finished in Tools-for-pages-with-state-in-URL-fragments as ^diag-kit on 2026-12-23 (tasklines audit --fix)
- [x] "Report a problem": send a diagnostic log through SubEtha ^diagnostics needs:tests who:claude after:diag-ready done:2026-12-23
  Owner decisions 2026-12-22. An app sends a log only when the person agrees: they press "Report a problem", or accept the offer made after an error. They see exactly what will be sent first. Tokens, keys and message contents are always removed. Reports are encrypted on the sender's device; only the topic's owner, and agents the owner gives a read-only key, can read them. Everyone can report, signed in or not. An unpaid user can send 5 reports an hour and 20 a day from one device; a report sent in parts counts once.
  Take it from the pinned Fragment Kit release, set this app's topic in its configuration (none in a fork until its owner sets one), and record this app's own steps and errors. Leave out the document unless the person adds it. Test that reporting works signed out, that planted secrets are removed, and that nothing is sent without agreement. Disclose it where the app says what it sends.
  Claimed with --force: ^diag-ready is external and stays open here, but Fragment Kit v0.12.0 is released
  Fragment Kit v0.12.0's report with this app's steps and errors; docs/problem-reports.md says what is sent. In Chromium: unit 36/36, contracts 84 passed (problem reports ran on desktop and phone), and tests/browser/problem-reports.cjs opens a sealed report sent signed out and finds no script, world, name, key or address in it. Off until the owner makes a topic (subetha reports init @you/livelier-reports) and sets feedback.problemReports in fragment-kit.config.json.
  Now on Fragment Kit v0.12.1: an error's message is left out of a report when the open document cannot be read.
