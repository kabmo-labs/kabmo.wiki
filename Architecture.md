# Architecture

```text
src/
├─ client/    Preact UI — zero React packages
│  ├─ components/   layout, workspace, settings, mobile, common
│  ├─ hooks/        chat, workspace, ui, browser, models, settings
│  ├─ data/         mock datasets, samples, themes, model + agent catalogs
│  └─ tailwind.css  theme tokens (--theme-ink, --theme-paper, …)
├─ server/    Bun-only — Elysia routes, SQLite, omp RPC bridge, fs/git/terminal
│  ├─ routes/       one plugin per domain, mounted in routes/index.ts
│  ├─ lib/          omp session/subagent/config, panels, wiki, updates, lifecycle
│  └─ plugins/      SSR shell, static assets, compression, dev assets
├─ shared/    Imported by both — types, chat timeline folding, pure helpers
└─ cli/       kabmo command (plain ESM, runs under Bun)

packages/
├─ kabmo-sdk/   the panel-plugin contract (types, backend API, slots)
└─ kabmo-ui/    the Preact kit a plugin builds against

marketplace/plugins/
├─ command-runner/  a repository's commands, 18 sources across 15 toolchains
├─ stats/           CPU and RAM of the whole omp stack
└─ session-info/    active workspace and a note per session
```

One process serves everything: Elysia owns the API, the agent event stream is a WebSocket route on
the same listener (SSE as fallback), and Bun bundles and serves the client from that same listener.

## Non-obvious invariants worth reading before you edit

- **`src/shared/**` must never import a `node:` builtin or `bun:sqlite`** — it also runs in the
  browser. Server-only helpers belong in `src/server/lib/**`.
- **Route modules keep the ported Remix shape** (`loader` for GET, `action` for mutations) so status
  codes stay identical; `action` owns method dispatch and returns its own `405`.
- **Every internal import uses the `@/` alias**, folders mirror component names in kebab-case, and
  every `.ts`/`.tsx` file stays under 350 lines.
- **Every right-panel view is a plugin**, including the eleven Kabmo ships: one catalog merges
  the built-ins and the installed ones, so a view cannot be a table in one layout and a fetch in the
  other.
- **Nothing about a subsystem is designed twice.** A rule stated at one call site and restated at
  another drifts silently; the wiki pages record which rules exist and why, measured.

## Where to read next

| Topic | Page |
|---|---|
| Bun-only runtime, `node:*` vs Bun APIs, toolchain commands | [Runtime and toolchain](Runtime-and-Toolchain) |
| Layout, sidebar, headers, composer, editor | [App shell and layout](App-Shell-and-Layout) |
| Chat timeline, transports, tool cards, injected entries | [Chat stream and tools](Chat-Stream-and-Tools) |
| omp settings, model roles, standby processes, updates | [omp engine and settings](Omp-Engine-and-Settings) |
| Panel plugins, skills, BTW, scheduled tasks, PTY terminal | [Plugins, skills and automation](Plugins-Skills-and-Automation) |
| Tray, login entry, OS document handling | [Desktop integration](Desktop-Integration) |
| Repo scope, source control, worktrees, search | [Workspace panels](Workspace-Panels) |
| Provider settings, dialects, usage, marks | [Providers](Providers) |
| Command runner, ask dialog, approval gate, todo, wiki | [Tool panels](Tool-Panels) |
| Build loop, dev assets, browser E2E | [Build, test and release internals](Build-Test-and-Release) |
| Commits, releases, package publishing, bot | [Releases and workflows](Releases-and-Workflows) |
| File/folder/import rules and verification gates | [Codebase rules](Codebase-Rules) |
