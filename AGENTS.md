# Livelier contracts

Read todo/master_plan.md for product scope and decisions, and TASKS.md for the work left (see Work tracking). Use plain JavaScript, no production build step, no server runtime, and original kernel code. Do not copy a Lively implementation. Keep third-party notices and immutable HashBin SDK files intact.

## Execution boundary

- The shell must never eval user strings, call Function, import user code, or mount world HTML. Only kernel/compiler.js and the trusted frame bootstrap evaluate strings.
- The world iframe has exactly sandbox="allow-scripts". Never add allow-same-origin, popup, navigation, form, modal, download, or storage permissions.
- Bootstrap source is pinned by the shell CSP hash. Regenerate with npm run offline after edits. Kernel source enters only through the one-shot parent handshake and its transferred MessageChannel.
- Treat all frame messages, console text, snapshots, and exports as untrusted data. Bound their size, validate shape, use textContent for text, and rasterize SVG only through an image.
- The inherited CSP needs unsafe-eval for the frame’s compiler. This is not permission for evaluation in shell code.
- User code is Acorn-instrumented at every entry point: main, workspace, inspector, scripts, converters. Keep loop and catch guards, line mapping, and async support working together.
- Cache Storage is shared with sibling apps. Verify pinned hashes before serving or trusting cached assets. Cache names start livelier-.

## Model and persistence

Keep model/compiler/serializer/undo files independent of DOM. World snapshots are deterministic JSON; preserve IDs and property ordering. Never include tool windows or unkept scripted morphs. Main reruns remove their morphs, steps, managed timers, and bindings. Saved world edits survive reruns. Keep in world flattens custom class methods. Unknown classes/properties warn and degrade. Do not change the envelope without versioning/migration.

Never silently replace a local draft from a link, sample, CID, or file. Request a snapshot before saving, sharing, exporting a document, or reloading for offline updates. Preserve source and world across approved/cancelled HashBin redirects. Store no HashBin credentials on this origin. Public HashBin client ID is app_f044e0da-520a-4196-81f5-041c78f43c02; its only return URL is https://livelier.hashbin.page/.

## Work and checks

Run npm test and npm run check. For execution, interaction, persistence, security, or UI changes run the relevant Playwright browser suite, using BROWSER=chromium/firefox/webkit. Do not label an unrun browser as passing. CI is a three-engine matrix; the shared Pages deploy is gated on it and has no build step.

After updating docs, samples, or shipped assets run the relevant generators, ending with npm run offline. Keep catalog documents, examples JSON, preview SVGs, fingerprints, and Markdown/HTML guides synchronized. Tests verify SDK SRI hashes, CSP pin, offline coverage, and shell evaluation rules.

Commit Fragment Kit pin changes directly on `main` in small commits, and push when authorized by the task. Preserve lowercase curtcox/livelier and the canonical HashBin return URL https://livelier.hashbin.page/. GitHub Pages must use GitHub Actions.

## URL identity and draft recovery

Explicit program, source, example and CID URLs always load their document, independent of browser drafts. Never gate URL loading on a replacement confirmation. The bare homepage opens the default document. Preserve local drafts separately with LocalDrafts and offer Resume saved work. Opening or running a URL must not overwrite saved work; edits retain the previous draft for recovery. Keep stale-load guards and execution isolation.

## Fragment Kit

Shared contracts live in `vendor/fragment-kit-v0.12.1/docs/contracts.md`. Keep exact pinned runtime bytes immutable; workflows use the immutable `v2` reference. The production document adapter preserves the deterministic world and kernel version. The original kernel and execution boundary remain app-owned. Request fresh world snapshots before save/share/export; reject a stale response and keep Publish in the subsequent confirmation click. Keep `livelier:draft`, history, session markers and the existing app-prefixed Publish transaction namespace. Keep the registered client ID in index.html. Keep the legacy writer until all consumers read v1. `npm run gallery:world` regenerates original SVGs; the shared renderer exports covers. Check both renderers, regenerate docs after Markdown and offline hashes after shipped changes, and run unit/static/contracts plus real-kernel browser tests in Chromium, Firefox and WebKit. Report only browsers actually run.

## Work tracking

Work is tracked in [TASKS.md](TASKS.md), a
[Tasklines](https://github.com/curtcox/todo/blob/v0.2.0/docs/formats/tasklines.md) list:
the only record of what is done, in progress and left.
Plans in `todo/` hold the design; their tasks link to them.
Run the command line as `npx tasklines` (below as `tl`).
Use it instead of editing the list by hand when it can make the change: its edits are read back and refused if anything else would change.

1. At the start, `tl next --who claude` lists what you can do (a hook prints it).
   `tl show REF` explains a task.
2. Before working on a listed task, claim it: `tl start REF --who claude`. Commit
   the claim on its own.
3. Add a note for the next session only when there is something it needs:
   `tl note REF "…"`, one line.
4. Finish with evidence, in the commit with the work: `tl done REF --note "…"`.
   Or give it back with a reason: `tl release REF --who claude --note "…"`. Name
   the task's `^id` in the commit message.
5. New work found along the way: `tl add "Title" [fields]`, with `after:` or
   `needs:` if it waits on something. Don't start it unless asked.

- When the owner answers a decision task in a session, tick it and quote the answer. "Not now"
  is an answer too: `tl defer REF --until DATE`, or `--after NAME` for what it waits for.
- `[/]` means someone is working on it now. When work stops, release it and say what is left.
- Put notes in single quotes, or the shell replaces `$` and backquotes.
- Never tick a task assigned to someone else, or tagged `#external`; add a note
  instead. Tasks needing secrets, dashboards, payment or legal decisions are
  `who:curt`: prepare what can be prepared in code, then say what is left.
- Never use `--force` to get past a refusal without saying why in a note.
- Steps within one session stay in the session's own todo list, not here.
- Never put secrets in the list. Name what is needed: `needs:"npm token"`.
- CI runs `tl check --strict`, so the list must stay free of warnings.

## Ecosystem principles

This repository is part of the 256t ecosystem and follows
[PRINCIPLES.md](https://github.com/curtcox/Tools-for-pages-with-state-in-URL-fragments/blob/main/PRINCIPLES.md).
Where these instructions and the principles disagree, the principles win unless a deviation below
says otherwise. Do not add an undeclared deviation: if a task needs one, ask the owner, and record
it here once approved (PRINCIPLES.md §13).

### Deviations

From the first audit against the default branch on 2026-12-09. Each entry is backed by evidence in
this repository; rules not yet checked are listed separately. Remove an entry when it is fixed.

- **§7.2 and AGENTS.md "Unknown classes/properties warn and degrade."** The world loader strips
  unsupported state instead of rejecting it: an unknown class loads as `Morph`, and unknown
  properties are dropped with only a warning (`kernel/serializer.js`). Plan: owner to decide whether
  to reject them visibly or keep this as a permanent deviation. Task: `^unknown-state`.
- **§3.2.1** The CSP in `index.html` (and `gallery.html`) hard-codes `https://ai.hashbin.page` and the
  content hosts, so a fork that configures other hosts in `fragment-kit.config.json` must edit HTML.
  Plan: generate the CSP from the config. Task: `^csp-from-config`.

Not yet audited: §5.3, §5.5, §6.2, §6.3, §7.1, §10.1, §11.
