# Kabmo wiki

Kabmo is the web console and diagnostic workbench for
[Oh-My-Pi](https://github.com/can1357/oh-my-pi) (`omp`) agent sessions: it reads omp's own session
JSONL, project registry, config and subagent transcripts, folds them into one live view, and writes
back through omp's RPC mode.

```bash
bun add -g @kabmo-labs/kabmo
kabmo serve
```

This wiki is the long form. [`README.md`](https://github.com/kabmo-labs/kabmo#readme) is the tour,
[`AGENTS.md`](https://github.com/kabmo-labs/kabmo/blob/main/AGENTS.md) is the short binding contract
for contributors and agents, and the pages here carry the detail — including the measured bug
history behind each rule, which is the part that stops it being undone.

## Using Kabmo

| Page | What it covers |
|---|---|
| [Installation, CLI and running instances](Installation) | install, update, every CLI command and flag, tray, login entry, ports and multiple instances |
| [Configuration](Configuration) | environment variables, the SQLite state, `MOCK` vs real data |
| [Security](Security) | opt-in password, sessions, TLS, origin checks, the login screen |
| [Connect, tunnels and pairing](Connect-and-Tunnels) | Tailscale Serve, named Cloudflare tunnels, QR pairing, per-device tokens, route order |

## How it is built

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | the source tree, the invariants, and where to read next |
| [Runtime and toolchain](Runtime-and-Toolchain) | Bun-only rules, which `node:*` imports stay, toolchain commands |
| [App shell and layout](App-Shell-and-Layout) | sidebar, pending sessions, headers, context ring, composer, editor |
| [Chat stream and tools](Chat-Stream-and-Tools) | timeline, transports, tool cards, injected entries, dictation, transcript store |
| [omp engine and settings](Omp-Engine-and-Settings) | generated settings schema, model roles and presets, standby processes, self-update |
| [Plugins, skills and automation](Plugins-Skills-and-Automation) | plugin registry, skills discovery and watching, BTW, scheduled tasks, waiting prompts, PTY terminal |
| [Desktop integration](Desktop-Integration) | tray and login entry, documents opened from the OS |
| [Workspace panels](Workspace-Panels) | shared repo scope, source control, worktrees, search, the panel kit |
| [Providers](Providers) | provider settings, models, dialects, usage, web icons and marks |
| [Harnesses](Harnesses) | the agents behind a chat: ACP vs RPC, the model-dropdown tab, the sidebar mark, probed capabilities |
| [Tool panels](Tool-Panels) | command runner, ask dialog, approval gate, todo, wiki |

## Shipping it

| Page | What it covers |
|---|---|
| [Build, test and release internals](Build-Test-and-Release) | the dev loop, dev assets, fonts, the browser E2E layer, the route contract |
| [Releases and workflows](Releases-and-Workflows) | commit types, changelog policy, package releases, shell releases, the review bot |
| [Codebase rules](Codebase-Rules) | the 350-line ceiling, folder and import conventions, verification gates, layout math |

## History

| Page | What it covers |
|---|---|
| [Milestones](Milestones) | every planned, shipped and declined piece of work, numbered, with what still owes |

## Conventions used on these pages

- Every claim is either verified or marked as inference; a rule usually names the bug it prevents
  and how it was measured. Treat the measurement as the reason, not decoration.
- File paths are repository-relative. Line counts and versions refer to the state when the page was
  written; check the code when they matter.
