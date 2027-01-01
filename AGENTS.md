# Pi Web - Development Notes

## Quick Start

```bash
npm run dev   # port 30141
```

本机 Windows 启动和停止入口见 [Pi Web 开始菜单快捷方式](scripts/windows/pi-web/README.md#本机开始菜单快捷方式)。

Typecheck: `node_modules/.bin/tsc --noEmit` · Lint: `npm run lint`

- **Next.js 16** differs from what you may remember: read an API's guide in `node_modules/next/dist/docs/` before using it.

**Running the suite on a machine that also runs pi**: a test process that inherits the
runner's environment fails tests that have nothing to do with the code.
`PI_SUBAGENTS_PI_CODING_AGENT_PACKAGE_ROOT` and `PI_PACKAGE_DIR` point at the
*globally* installed `pi`, so `lib/pi-sdk-internals.ts` reports "not the package Pi Web
resolves" and about 58 MCP tests fail; `PI_MODEL` / `PI_PROVIDER` make subagent
integration tests spawn children against a model with no key. Strip them
(114 failures became 67 with this alone):

```bash
env -u PI_SUBAGENTS_PI_CODING_AGENT_PACKAGE_ROOT -u PI_PACKAGE_DIR -u JITI_ALIAS \
    -u PI_MODEL -u PI_PROVIDER -u PI_REASONING_LEVEL -u PI_SESSION_FILE -u PI_SESSION_ID \
    -u PI_CODEMODE_MAX_WORKERS -u PI_WEB_PASSWORD \
    npm test
```

On Windows about 45 tests fail regardless: no symlink privilege (`EPERM`), POSIX
file modes are a no-op, `node-pty` starts no PTY, and some expectations hard-code
POSIX paths. They pass on Linux.

**Never run `next build` during dev**: it pollutes `.next/` and breaks `npm run dev`.

**After a merge that removes a route, delete `.next/dev` before building.** `next dev`
writes `.next/dev/types/validator.ts`, tsconfig includes `.next/dev/types/**/*.ts`, and a
validator left from before the route was deleted fails the build's type check with
`TS2307: Cannot find module '.../route.js'` while the source is clean. `next build` never
writes that folder, and a running `next start` does not read it, so removing it is safe.

**A code change is not delivered until it is built, and building is the agent's job.**
The Windows launcher serves the production build (`next start`), so the running app keeps
reporting the version baked into `.next` — a stale `BUILD_ID` shows the previous release's
`web v…` / `pi v…` in the header while the checkout is already newer. After a change passes
typecheck, lint and its tests, build it and say so in the report:

```bash
NODE_OPTIONS=--max-old-space-size=14336 npm run build
```

The user restarts the launcher; they never build. The launcher itself rebuilds when the
checkout is newer than `.next/BUILD_ID` (`nobuild` skips that), so a missed build costs a
slow start rather than a wrong version — build anyway, so the restart is instant. Two limits: not while a dev server holds
`.next/dev/lock` (the launcher refuses then too — stop it first), and a build writes into
`.next`, so a `next start` running beside it serves a broken app until that restart.

### Dev server troubleshooting

- First run `lsof -nP -iTCP:30141 -sTCP:LISTEN` and reuse a healthy Pi Web process. A second `next dev` on another port is no workaround: both contend for `.next/dev/lock`.
- A browser-only `Module ... factory is not available` overlay usually means that tab has a stale Turbopack/HMR graph, not a broken server or source. Use the browser's explicit reload, then compare the server log and a direct HTTP/API request.
- Restart only when the failure reproduces from a fresh page and the server-side checks fail too: stop that exact dev process gracefully, move `.next` into a `mktemp -d` backup, restart with `npm run dev`.
- Never fall back to `next dev --webpack`: the dev graph can fail on `undici` imports such as `node:console`. Development uses Turbopack.
- `next dev` may append a generated `BEGIN:nextjs-agent-rules` block to `AGENTS.md`. It is tooling output: check `git status` and keep it out of unrelated commits.

### Upgrading pi

The published pi-web ships no lockfile, so its dependencies resolve afresh on install, and pi up to 1.2.0 linked its own packages with `^` ranges. Install every `@earendil-works/*` package the tree holds, the SDK's own dependencies included (`pi-codemode`, `pi-mcp`, `pi-telemetry`, …), with `npm install --save-exact`, so npm reuses those exact versions for the SDK's ranges. `lib/pi-packages.test.mjs` fails on any pi package that is not pinned that way.

## Project conventions

- **Before delivering a change or opening a pull request**: `npm test`, `node_modules/.bin/tsc --noEmit` and `npm run lint` (the three CI also runs). Run the browser regressions too when a change can affect interaction: `npm run test:e2e` (needs Chromium; its dev-lock check applies only in the default `dev` mode) and `npm run test:terminal` (needs Chromium and always refuses a checkout with an active dev server) — see [e2e/README.md](e2e/README.md).
- **A test sits next to the code it covers**, same folder, `.mjs` (`lib/patch.ts` → `lib/patch.test.mjs`). The `test` script globs `app/**`, `components/**`, `hooks/**`, `lib/**` and `public/**`; tests in a new top-level folder need that pattern added.
- **Every new or changed piece of user-visible UI text** goes into all three locale packages (`lib/i18n/messages/en.ts`, `zh-CN.ts`, `zh-TW.ts`); how keys, namespaces and interpolation work is in [docs/i18n.md](docs/i18n.md).
- **Avoid new runtime dependencies; if one is unavoidable, say why** — see [CONTRIBUTING.md](CONTRIBUTING.md).
- **New or changed UI styling uses the theme tokens in `app/globals.css`; no new colors.** The rest of the UI rules are in [CONTRIBUTING.md](CONTRIBUTING.md#ui-rules).
- **A cross-module contract or a hard-to-reverse choice gets a numbered ADR** in `docs/adr/`; per-area traps go in the matching note under `docs/agents/` and the note links the ADR number.
- **This checkout is a fork**: `origin` is the personal fork, `upstream` is `agegr/pi-web`. Push to `origin` when a fork branch is cleared for publishing; divergence from upstream is tracked in [docs/fork-status.zh-CN.md](docs/fork-status.zh-CN.md).

---

## Principles

- **`demo/` is frozen** since November 2026: it has its own copies of the UI files, no longer synced with the app. Leave it alone unless a task is about the demo itself.
- **`site/` is the home page**: static files, plus a scene in `site/scene/` with its own build. `.github/workflows/site-pages.yml` publishes it, with the demo under `demo/`.
- **Product scope**: a light web wrapper around pi, not an IDE or a platform of its own. Before adding a feature, check the out-of-scope list in [CONTRIBUTING.md](CONTRIBUTING.md).
- **Extension compatibility**: extensions written for the pi CLI must behave the same here. Fix display problems in the web client; never add pi-web-only options or fields to the extension API (`ctx.ui.*` options, `extension_ui_request`). Web cards are the one exception ([CONTRIBUTING.md](CONTRIBUTING.md), [ADR 0008](docs/adr/0008-web-plugins.md)). pi's TUI (`node_modules/@earendil-works/pi-tui`) is the reference for what an extension asking for something means.
- **Bug fixes**: fix a bug at its cause, reasoning from first principles and established best practice. Do not patch over the symptom.
- **Performance**: cost follows what changed, not how much there is. Sessions reach thousands of steps, with dozens of projects and runs at once. Before adding work to an event, a poll or a render, ask:
  - Does one more message or row recompute or re-render the old ones?
  - Does one change send the whole list or text again?
  - Does it run while the page is hidden, the panel is closed or nobody listens, without needing to?
  - Is the same file or response read twice?
  - What stops it at 100 times the size: a cap, a page, an expiry?

  Measure before and after, on a production build with long sessions. Where data is small or the action rare, just recompute: a cache or a delta can disagree with its source.
- **UI copy**: avoid unnecessary secondary labels and descriptions. Let the layout do the explaining.

Held by checks rather than prose: old Safari (`app/build-targets.test.mjs`, the lookbehind rule in `eslint.config.mjs`), pinned pi packages (`lib/pi-packages.test.mjs`), status colors (`app/status-color-contrast.test.mjs`), the site's download links (`site/site.test.mjs`), and the source paths these notes name (`lib/agent-docs.test.mjs`).

---
## Topic Notes

Design decisions and traps live in `docs/agents/`, one note per area; the reasons behind the larger ones in `docs/adr/`. Before changing a file, search the notes for its name without folder or extension (for a route, its area, such as `api/files`) and read the sections that name it:

```bash
grep -n "session-reader" docs/agents/*.md | cut -c1-200
```

No section does not mean no rule. When only a note's `Files:` line names the file, read that note's headings; with no hit at all (some lists use globs, and some files are in none), pick the note by topic below and read its headings. Read a whole note when you rework its area. Add new notes to the area's file, not here.

- [sessions.md](docs/agents/sessions.md): AgentSession lifecycle, `!` commands, fork and branching, session file reads and rewrites, SSE reconnect and running state, history caches, the browser's one connection for event streams, the Debug panel.
- [chat-transcript.md](docs/agents/chat-transcript.md): the chat transcript's rendering (messages, tool cards and their SSE events, Markdown, code, math, diagrams, notices, streaming, turn grouping, row performance) and the composer's focus and auto-grow.
- [session-sidebar.md](docs/agents/session-sidebar.md): the session sidebar (project groups, pins, archive, rows, toolbar and layouts), session search, the new-session bar, `#` session mentions, a session or folder that is gone.
- [tools.md](docs/agents/tools.md): tool presets and Chat only, exact system prompts, tool exposure, the codemode / tool-search / mcp built-ins, the read-only MCP policy, the Code mode and PowerShell switches.
- [mcp-runtime.md](docs/agents/mcp-runtime.md): the per-session MCP host and `/mcp` in the composer.
- [mcp-settings.md](docs/agents/mcp-settings.md): Settings › MCP: reads that run nothing, masking, row states and notices, the Code mode choice, trust, every `mcp.json` write and undo.
- [mcp-test-sign-in.md](docs/agents/mcp-test-sign-in.md): Settings › MCP Test and OAuth sign-in / sign-out.
- [mcp-add.md](docs/agents/mcp-add.md): Settings › MCP add pane and the paste importer.
- [models.md](docs/agents/models.md): default model and reasoning level, the first-run providers and the default after a sign-in, provider catalogs and credentials, `enabledModels`, the models.json editor.
- [files-and-access.md](docs/agents/files-and-access.md): the `/api/files` allow-list (the security boundary), worktrees and project grouping, the file tree, new folder / rename / move / delete, in-place text editing (ADR 0009), uploads and chat drops, file previews, web password throttling.
- [settings-ui.md](docs/agents/settings-ui.md): General settings, the Plugins and Skills routes, sidebar group switches, the shared `SettingsUi` blocks. Also before adding a settings section or add pane.
- [side-sessions.md](docs/agents/side-sessions.md): side chats (ADR 0007): the fork copy, the tool allow-list, the hidden boundary message, the shared tab, usage.
- [subagents.md](docs/agents/subagents.md): the built-in subagent setting, profiles, run status, completion notifications, the subagent tab, the Agents strip.
- [web-plugins.md](docs/agents/web-plugins.md): web cards for extension tools and commands (ADR 0008): registration and claims on the session's event bus, the card's root and module, the sandboxed frame, the fallback, a command card's placement and its right-panel tab.
- [client-platform.md](docs/agents/client-platform.md): global shortcuts, the top bar's panels, motion, the mobile keyboard, viewport and swipe, the sidebar's open state, the terminal, sound and notifications, parts loaded when first opened, the launcher.

---

## Old Safari (iOS 16.2)

- `/` renders entirely on the client, so one script chunk the browser cannot parse is a blank page. Next 16 targets Safari 16.4+; the `browserslist` in `package.json` lowers Safari and iOS to 16.2 so SWC turns class `static {}` blocks into private static fields. That covers Next's client runtime; other node_modules keep their syntax unless listed in `transpilePackages` (mermaid and `@mermaid-js/parser` are, for their lazy diagram chunks). Keep the other browserslist entries at Next's defaults.
- Never write a RegExp lookbehind (`(?<=`, `(?<!`) in client code: SWC cannot downlevel it and Safari parses it only from 16.4. `lib/markdown.ts` emulates its leading lookbehinds with `replaceNotPrecededBy()`. A lookbehind built at runtime (`new RegExp("(?<=…)")` in `try`) fails only when run; that is how `lib/gfm-autolink-email-loader.cjs` fixes `mdast-util-gfm-autolink-literal`'s email regex. The loader is registered for webpack and Turbopack in `next.config.ts` and fails the build if that regex changes upstream.

## Pi Session File Format

Location: `~/.pi/agent/sessions/<encoded-cwd>/<timestamp>_<uuid>.jsonl`

```jsonl
{"type":"session","version":3,"id":"<uuid>","timestamp":"...","cwd":"/path","parentSession":"/abs/path/to/parent.jsonl"}
{"type":"model_change","id":"<8hex>","parentId":null,"provider":"zenmux","modelId":"claude-sonnet-4-6","timestamp":"..."}
{"type":"message","id":"<8hex>","parentId":"<8hex>","message":{"role":"user","content":"..."}}
{"type":"message","id":"<8hex>","parentId":"<8hex>","message":{"role":"assistant","content":[...],...}}
{"type":"message","id":"<8hex>","parentId":"<8hex>","message":{"role":"toolResult","toolCallId":"...","content":[...]}}
{"type":"compaction","id":"<8hex>","parentId":"<8hex>","summary":"...","firstKeptEntryId":"<8hex>","tokensBefore":N}
{"type":"session_info","id":"...","parentId":"...","name":"user-defined name"}
```

No section does not mean no rule. When only a note's `Files:` line names the file, read that note's headings; with no hit at all (some lists use globs, and some files are in none), pick the note by topic below and read its headings. Read a whole note when you rework its area. Add new notes to the area's file, not here.

## CSS Variables (`app/globals.css`)

```
--bg --bg-panel --bg-hover --bg-selected --border
--text --text-muted --text-dim
--accent --user-bg --tool-bg
--danger --warning --success
--font-mono
```

Status text, icon strokes and borders use `--danger` / `--warning` / `--success` (Tailwind: `text-danger`, …), never a literal red, amber or green: each theme's value is readable on its background, and on a diff line's tint over it. A background under white text keeps its own color, since a light token there would not read. `app/status-color-contrast.test.mjs` checks both: the contrast per theme, and that no component sets a status color literally.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
