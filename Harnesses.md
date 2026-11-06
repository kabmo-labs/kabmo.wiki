# Harnesses

Kabmo can run a chat on more than omp. The agent behind a session is its
**harness**, and it is a first-class idea: it appears in the composer's model
dropdown as a tab, beside the session name in the sidebar, and as a section in
Settings.

The full measured design — every capability per agent, the frame mapper, the
data model, the build order — lives in [`docs/milestones/M17-harnesses-design.md`](https://github.com/kabmo-labs/kabmo/blob/main/docs/milestones/M17-harnesses-design.md)
and [`docs/milestones/M16-harnesses-research.md`](https://github.com/kabmo-labs/kabmo/blob/main/docs/milestones/M16-harnesses-research.md).
This page is the map of how the shipped code is arranged, and why.

---

## The transport split

| Harness | Transport | Why |
|---|---|---|
| `omp` | RPC `--mode rpc-ui` (unchanged) | the DEFAULT. The only path that reports todos, subagents, host tools, stats and compaction |
| `omp-acp` | ACP over stdio (`omp acp`) | a second tab for the same agent: it proves the adapter against a known agent, and gives a slimmer surface |
| `opencode` | ACP over stdio (`opencode acp`) | the 1.x CLI: measured 102 models |
| ~~`opencode2`~~ | — | **retired.** The 2.x preview is now a 47-byte shim that `exec`s `opencode`: measured on this machine, both report `v2.2.5` and the shim's body is `exec "$(dirname "$0")/opencode" "$@"`. One binary means one tab, not two. |
| `command-code` | ACP over stdio (`cmd acp`) | Command Code's own agent. Measured: 0.77 s handshake, 43 ms `session/new`, **96 models · 4 thought levels**, `list`/`resume`/`close` advertised. Needs `cmd login`; todos are off until `cmd mods enable todos -g` |
| `antigravity` | ACP over stdio (`agy acp`) | Google's agent, **replacing the retired `gemini`**. Sign in once with `agy` (or `agy acp --login`); one process serves one project |
| every other | ACP over stdio | measured: all of them ship it, so one adapter covers them all |

**`gemini` is gone; `antigravity` holds its slot.** Google deprecated Gemini CLI
in favour of Antigravity CLI, and the two are one product line's ancestor and
successor — listing both would offer a dead agent beside its replacement and
split one Google account across two tabs. The harness COUNT did not grow: exactly
one Google adapter is advertised, asserted by `catalog.test.ts`.

**`omp` over RPC is the default and is not a CHOICE**, so `catalog.ts` marks it
`builtIn: true`. Three surfaces read that flag:

- Settings → Harnesses leaves it out (there is nothing to install or configure);
- the composer's tab strip never treats it as blocked — see below;
- `/api/harness` REFUSES to probe it, and reports `builtIn`, so no probe record
  can ever exist for it.

It stays in the CATALOG — a session row still has to name the transport that ran
it — and it stays in the tab strip, which names the list on screen.

**A probe must never mark the default harness blocked.** Before the guard, a
`?probe=omp-rpc` produced the only answer `probeHarness` has for a harness with
no launch line — `capabilities.blocked: "No launch command is configured for this
harness"` — cached it for 30 minutes, and the tab strip reads `blocked` as both a
⚠ AND `disabled`. Measured: the `omp` tab rendered `omp⚠` with
`disabled="true"`, so the harness every session actually runs on could not be
selected. The flag is now honoured in the route (no probe record, and probing it
answers `400 builtin_not_probeable`) AND in the client
(`harnessBlockedReason` returns null for a built-in, so a cache written by an
older build cannot resurrect the mark).

The RPC path is untouched. Adding harnesses did not generalise omp's RPC mode
into an abstraction; the ACP adapter is a second driver behind the same
per-session seam.

## Where the code lives

| Concern | Module |
|---|---|
| the catalog (ids, labels, glyphs, transport) | `src/shared/lib/harness/catalog.ts` |
| brand colours for the marks | `src/shared/lib/harness/brand-color.ts` |
| the mark itself | `src/client/components/common/harness-glyph/` |
| which models a tab shows | `src/client/components/workspace/model-dropdown/harness-models.ts` |
| the tab strip | `src/client/components/workspace/model-dropdown/HarnessTabs.tsx` |
| the picker's measured size | `src/client/components/workspace/model-dropdown/popover-metrics.ts` |
| the phone placement | `src/client/components/workspace/model-dropdown/Fullscreen.tsx` |
| launch table + session spawn | `src/server/lib/harness/launch.ts`, `spawn.server.ts` |
| capability model | `src/server/lib/harness/capabilities.ts` |
| the ACP client | `src/server/lib/harness/acp/` |
| discovery + probe route | `src/server/routes/harness/root.ts` |
| Settings → Harnesses | `src/client/components/settings/categories/HarnessSettings.tsx` |

---

## The rules that took a bug to learn

### The active tab decides the model list — never a merge

`omp`'s list is Kabmo's `/api/models` (omp's registry, with favorites, recents
and provider plates), returned **untouched**. Every other harness **replaces**
it with its own `configOptions[model]`. A merge would offer rows the active
agent cannot run, which fail at the first prompt; and an unprobed harness
reports `unprobed` rather than showing omp's list as a stand-in.

Measured sizes: `omp` 221, `omp (ACP)` 221, `claude` **5** (`default`, `opus`,
`claude-fable-5[1m]`, `sonnet`, `haiku`), `opencode` 102, `dsh` 1.

Pinned by `harness-models.test.ts` (the merge is refused, the omp list survives
identically, an unprobed harness yields `unprobed`).

### The popover is sized by measurement, not a constant

`popover-metrics.ts` computes the box from the trigger's own rect, the space
above it, and the visual viewport. A constant width is what makes a picker look
right at 1440px and clip at 900px. `popover-metrics.test.ts` pins the cases that
matter: a short window shrinks the height before the width, a narrow panel
shrinks the width, and the box never exceeds the trigger's panel.

### On a phone the picker is FULL SCREEN; a desktop keeps the popover

`fullscreen-picker.ts` decides. The shell's own `isMobile` verdict wins when the
picker is given one (`App.tsx` already answered it from the user agent, the
pointer and a landscape-phone height test); otherwise it reads
`(pointer: coarse)` first and width second — a 900px touch window is still a
phone surface, a 600px mouse window is still a desktop.

`Fullscreen.tsx` renders the SAME card content as a `100dvh` overlay and
**portals to `<body>`**, for the reason the composer rule states: the composer
card can become a containing block for `position: fixed` through
`backdrop-filter`, `transform` or `contain: layout`.

The sheet that came first is gone, and the measurements are why: on a 390x844
phone an `86dvh` sheet showed ~7 model rows and left 344px of dead canvas above
it; the full screen shows ~18. The full screen also drops the popover's
keyboard-hint footer (`↑ ↓ navigate`, `Tab switch agent`) — a phone has no
keyboard to press them on.

### The click-outside guard is DISABLED in the full-screen placement

This is the bug that made a phone picker look broken. A portalled overlay is
outside the picker's `containerRef` by construction, so an armed
`useOnClickOutside` sees the press that was meant to trigger a row as an outside
press and closes the picker on `mousedown` — before `click` reaches the row.
`useOnClickOutside(ref, handler, enabled)` now takes an `enabled` flag and the
picker passes `!fullscreen`.

Pinned by `on-click-outside.test.ts` (armed closes on an outside press and
ignores an inside one; disabled listens to neither pointer type) and
`placement.test.tsx` (the frame portals to `<body>`, not into the composer).

### The popover measures from its ANCHOR to the composer's right EDGE

`popover-metrics.ts` takes `anchorLeft` (the trigger's left edge, where the card
starts) and `containerRight` (the composer card's right edge, read from
`[data-composer-style]`), with a `ResizeObserver` on both elements.

Two earlier forms were wrong, each in a different direction:

| Budget | Failure, measured |
|---|---|
| the TRIGGER's width | a 259px chip inside a 712px composer produced a **275px** card; every model name rendered `Agn…` |
| the PANEL's width | a **437px** card hung **29px** past a 421px composer — the card starts 13px inside the panel and that overhang was never subtracted |

Desktop caps: **512 x 460**. The width went 384 → 512 because the row (two
marks, the name, a context figure, a thinking chip, a star) cut the name at 384;
measured `scrollWidth 139 / clientWidth 0`. The height went to 620 and came
back to 460 — at 620 the card stood ~14 rows tall on a 1200px window and read as
a panel over the conversation rather than a menu beside it.

Two older measured bugs the pure arithmetic also pins:

- The popover's measured `width` was applied to the card inside the phone frame,
  so a 390px frame held a 292px card and every name truncated to `A.`.
- `vh` sizing put the last row under the browser chrome; `dvh` plus
  `env(safe-area-inset-*)` does not.

### The harness mark is gated at the CALL SITE, not inside the glyph

`HarnessGlyph` returns `null` for an unknown harness — but the wrapper span that
owns the 6px gap (`mr-1.5`) stays behind, shifting every pre-harness and MOCK
row's title right by 6px while the page still looks plausible. So each row
writes `{harness && (<span…>)}`, in all three layouts: `SessionItem` (classic),
`common/session-row` (modern), and `mobile-session-sidebar/SessionRow`.

The mark reads its id from `harness_sessions`, the table a spawn writes and
`sidebar-data.server.ts` reads. Before it existed the field was filled from
`DEFAULT_HARNESS_ID` for EVERY row, so the mark said `omp` for a chat that ran on
`opencode2` — decoration, not information. Two consequences of that table:

- an ACP chat is now LISTED at all. Its agent writes no session file, so omp's
  JSONL discovery cannot see it: the chat existed in the registry and in no list,
  and disappeared from the sidebar when its tab closed. `acp-rows.server.ts`
  builds those rows from the record, filed by resolving each chat's own cwd to a
  project root — the same resolution the scan applies.
- the merged list is sorted as ONE sequence. Appending the ACP rows after omp's
  already-sorted bucket put a chat just spawned below 240 older ones, behind
  "Show more" (measured).

An omp row is persisted too (its resume id lives there), which is why the ACP
listing filters `harness <> 'omp-rpc'`; without it one chat would draw two rows.
The client's placeholder id (`__new__<uuid>`) is never persisted: it is an alias
in the live registry, not a session, and storing it listed the chat twice.

The mark sits **between the leading slot and the name**, at 12px compact / 13px
touch. Measured geometry in a running build, all three layouts:
slot `x=12`, gap `x=28`, mark `x=36`, title `x=54`.

Pinned by `harness-mark.test.tsx` — including the spacer assertion, which is the
one the text-only test missed.

### About names the agents, and links to their pages

About used to answer "which product am I running?" for two products. It now runs
a chat on a dozen agents, so the card carries an **Agents** strip: one row per
harness, its real state (`ready` / `needs setup` / `not installed` / `not probed`
from `harness/status.ts`), and a link to that harness's settings page.

- the rows come from the SAME shared `useHarnesses()` store the composer's tab
  strip and Settings read, so a probe made anywhere appears here with no reload;
- a row is a LINK, never an editor — editing lives on the harness's own page, and
  About is where you learn which page to open;
- the built-in transport gets no row: nothing to install or probe, so listing it
  would inflate the count with the one entry nobody decides about.

Layout: the sheet went from `max-w-[340px]` in one column — which could not hold
the strip at all — to **720px, two panes at `md`** (agents on the wide side,
updates and links on a 260px column), scrolling as ONE page so the close control
never sits over a pane still moving. Measured on a 390x844 phone: 358px wide,
743px tall, two 151px columns, scrollable.

Two columns also fixed a truncation: three cells inside a ~380px pane cut
`command-code` to `command-c…`, and no label truncates at two.

Pinned by `HarnessStrip.test.tsx` — the real state per row, the binary named in a
missing-install title, no row and no count for the built-in transport, and a row
opening `harness:<id>` while the footer opens `harness-index`.

### The settings menu draws the vendor's mark, not a lucide shape

Every harness page in the Settings drawer carries the agent's OWN logo
(`HarnessGlyph`, 14px), because the rest of the app already identifies an agent by
its mark — a session row, the composer's tab strip, a model row — and a generic
`Waypoints` glyph beside the word "claude" asked the reader to learn a second
vocabulary for the same fact.

Two exceptions, both deliberate:

- **the overview keeps a lucide glyph.** It is not an agent, so a brand mark would
  claim it were one.
- **the mark sits in a FIXED-WIDTH slot** (`w-[14px]`). The marks have different
  viewBoxes — omp is 64x64, the rest 24x24 — so an unstyled inline svg makes every
  label beside it shift. Measured: with the slot, labels in the HARNESSES group
  and the rest of the menu all land at the same `x`.

Pinned by `settings/harness-icons.test.tsx`: every harness row draws a branded
svg, the overview draws none, the generic glyph is GONE (not merely accompanied),
`opencode` and `opencode2` share one vendor key, and the slot is what holds the
column.

### The tab strip's mark is larger, and has its own size

`HARNESS_GLYPH_SIZE` is `{ compact: 12, touch: 13, tab: 14 }`. The tab gets its
own entry rather than reusing `touch`: reusing it would mean growing the sidebar
silently shrinks the composer's tabs, and the two are not the same kind of
surface — a session row is a dense list, the tab strip is a primary control with
three to five visible tabs.

It is larger than the label's nominal size on purpose. Every mark is drawn inside
a 24px viewBox with padding (omp's is 64x64), so equal pixel numbers are not equal
ink — a 12px glyph beside 12px text reads smaller than the text. Measured after
the change: 14px glyph, `text-xs` (12px) label, 28px tab, 33px strip.

### Brand chroma rides the icon-paint rule

The mark's colour comes from `HARNESS_BRAND_COLORS`, painted through the fourth
family in the one `color:` rule:
`svg.lucide, svg[data-provider], svg[data-file-brand], svg[data-harness]`.
`legiblePair` derives the dark variant from the brand's own hex, so a harness
with no published colour stays ink instead of inventing a hue.

### The catalog is ONE store, shared by the picker and the settings page

`use-harnesses.ts` holds module state, not per-call `useState`. Two surfaces
read `/api/harness` at once — the composer's tab strip and Settings → Harnesses —
and with one state each, a probe lived in whichever instance ran it: pressing
**Check status** on `opencode2` wrote the 96 models into the SETTINGS copy while
the picker still said "This harness has not reported its models yet". Measured
in a browser: probe in Settings, open the picker, **0 rows**; reload the page,
96 rows — the answer only looked fresh because the server had cached it and the
reload re-read the cache. `probe()` now pushes to every subscriber.

Pinned by `use-harnesses.test.ts`: two mounts share ONE catalog read, a probe
from one is visible from the other with no reload, a late mount still sees the
catalog, and a failed read reports instead of claiming "none installed".

### About: ONE table, not a grid plus a version table

The card draws a single table — one row per harness carrying its STATE, its
running VERSION and the one ACTION that moves it. It used to draw the same
fourteen agents twice (a status grid, then a version table below it), which is why
it had grown to 760x920 and why a reader asking "is this working, and is it
current?" read the same names twice for two halves of one question. Measured
after the merge: **680x640**, one list, three aligned columns, no name truncated.

Column widths are the design, and they were wrong first: a 9rem action column left
the NAME column narrow enough to cut `command-code` and `deepseek-harness` while
their action cells had room to spare. The name takes the slack (it is what a
reader scans) and the widest installer command ellipsizes with its full text in
`title`.

Two measurement traps, both hit here:

- a **stale stylesheet**. `bun run build` wrote the new utilities, the server
  served the old sheet, and `getComputedStyle` reported the arbitrary
  `grid-cols-[...]` as one 350px track. Restart the server after a build before
  trusting a layout measurement.
- **measure the row, not its container.** The first probe read the outer
  two-pane grid (`grid-cols-[1fr_260px]`) and reported the merge as broken.

### The About card's final shape

Desktop: a wide two-column card that never scrolls — **880x718** measured, three
columns per row pair, the harness list in TWO columns.
The tally and `Open Settings → Harnesses` sit on the heading's row at the right
edge (both are ABOUT the section), and the strip under the list is one stacked
column: update controls, then the links in ONE centred row under them.

Phone: the whole screen, one column, and it scrolls — a 390px viewport has no room
for a table beside anything.

Three layout mistakes were measured and undone on the way here:

- a **right rail** for the update controls squeezed each row's three cells into
  280px while the rail held two short blocks — the content paid for the sidebar;
- a **two-column bottom strip** put "check for updates" beside the links, making a
  reader pick a column for a control that has nothing to do with them;
- a **`border-t` on the wrapper** doubled `UpdateSection`'s own `border-y`, two
  rules 16px apart reading as a mistake;
- a **`md:w-auto`** card, which is sized by its CONTENT: shrinking the action column
  to an icon collapsed the whole dialog. The width is now fixed (`md:w-[880px]`) and
  the action column keeps its own track, so the card cannot be resized by a change
  inside a row.

The state mark sits **beside the name**, inline. Two earlier shapes were wrong, and
both looked plausible in the markup:

- as a trailing child of the row it claimed a column of its own, so every agent
  name lost ~14px to a 6px dot;
- `absolute right-0` inside the `flex-1` wrapper anchored it to the **column's**
  edge, which put it beside the VERSION cell — it read as a marker on the version.

`inline-flex max-w-full` hugging the text is what makes it a mark on the name, and
it still truncates.

**Column widths are taken from what each cell must SHOW.** Both earlier guesses
starved the version: the action column held `7rem` for a single icon, and the
version held `4rem` — 64px cannot show a `current → latest` pair, so the number
truncated while the action cell sat mostly empty. The tracks are now
`minmax(0,1fr) 7.5rem 1.75rem`, measured as **239 / 120 / 28 px**: the pair reads
`0.100.0 → 0.101.0` in full, the button gets one 24px square, and the name keeps
the slack.

The action cell is an **icon, only when a newer version exists**. A permanent
"Update" label claims work that does not exist, and a copy chip for every vendor
command turned the column into prose — so the label moved to `aria-label`/`title`
and the row goes quiet otherwise. The glyph is `lucide-download`: the press
installs something, and `ArrowUpRight` read as "open this elsewhere".

### Two reported defects, and what each one actually was

**"I updated, but the Update button is still there."** The versions store skipped
its own reload: `loadVersions(false)` returned early when `loaded` was already
true, so the refresh an update asks for did nothing. `refresh()` is now a DISTINCT
operation from `reload(force)`:

- `refresh` re-reads the rows — an update already knows the number it installed;
- `reload(true)` also bypasses the server's registry cache, which costs one
  request per `npm` harness and belongs to the explicit **Check** button.

Measured after a real install: the row's `Update` disappeared and its version went
to `—`, because a successful install also FORGETS the probe (the running adapter
is still the previous process).

**"An Update button appears where there is no newer version."** Two causes, both
fixed by removing a claim Kabmo cannot support:

- the `self` branch drew an unconditional **Update** button, so a CLI that was
  already current still offered one. Kabmo cannot even READ a self-updating CLI's
  latest version (it lives with the vendor, not in a registry we query), so the row
  offers the vendor's command instead;
- `opencode2` was pointed at the `opencode-ai` package, whose 1.19.5 was compared
  against the preview binary's `v0.0.0-beta-18743`. Measured: `opencode2` is a
  SEPARATE binary on its own beta line, so that comparison was fabricated on every
  refresh. It now reads `own` with no package and no action.

**"Harnesses I never installed show an Update."** The versions route reported
`kind`, `command` and `latest` for every harness in the CATALOG, not for the ones
on this machine. A row now carries `installed` (the launch command resolves), and
an absent harness gets `kind: null`, `latest: null`, `command: null` and a note
that says "Not installed on this machine — nothing to update". Measured on this
install: six catalog entries have no action at all now.

### About: the update path each agent owns

The card now carries **Versions** below the two panes: one row per harness —
running version, and the action that moves it. Three kinds, and the kind decides
what the row may say:

| Kind | Meaning | Row shows |
|---|---|---|
| `npm` | published on npm; the number IS the install target | `current → latest` + a **download** icon |
| `self` | the CLI updates itself (`opencode upgrade`, `cmd update`) | the **command**, copyable — Kabmo must not install behind the vendor's launcher |
| `own` | a vendor installer owns it (`agy`, `cursor-agent`) | the command; the route REFUSES to run it |

**A row shows the CLI's version, and the adapter's beside it.** `claude --version`
answers `2.1.318 (Claude Code)` while the ACP adapter answers `0.101.0` — two real
numbers for two real things. Reporting only the adapter read as "why is my 2.x
showing 0.100?", so the row leads with the CLI's number (read from its own
`--version`, cached 10 minutes) and states `adapter 0.100.0 → 0.101.0` underneath.

Two shapes were wrong first, both from adding a FOURTH grid child: the row shifted
one track and the action button fell onto its own line. The adapter note belongs
inside the version cell.

**The arrow may only point between the SAME number line.** With the CLI's 2.1.318
leading, the package in `latest` is the ADAPTER's — `2.1.318 → 0.101.0` is a
fabricated comparison. The pair is shown on the adapter's own line instead.

**The package must be the one the probe reports.** The first table pointed
`claude` at `@anthropic-ai/claude-code` while the probe reports
`@agentclientprotocol/claude-agent-acp` — measured as "0.100.0 → 2.1.318" with an
Update button, a comparison across two unrelated number lines. Numbers that look
comparable but are not are worse than a dash.

### An adapter is TWO installs, and one press moves only the halves that are behind

`claude` is not one package: it is the npm ACP adapter
(`@agentclientprotocol/claude-agent-acp`, the number `initialize` reports) sitting
on top of the `claude` CLI (its own `--version`, its own `claude update`). The two
move independently — measured on this machine: adapter `0.100.0` under CLI
`2.1.318` — so the route reports them separately and the update decides per part:

- `agent` — the adapter's probe version and its package's latest;
- `cli` — the CLI's `--version` and the latest of its own npm package, which the
  facts table names (`cli.pkg`). Without that package the CLI line can only report
  what is installed, because Kabmo has no registry number to compare — and the
  planner then never plans it. Only `claude` carries both (`claude update` plus
  `@anthropic-ai/claude-code`); `codex` and `pi` name no CLI updater, so their CLI
  line is report-only.

`planHarnessUpdate` (`src/shared/lib/harness/update-plan.ts`) is the decision, kept
pure so it can be tested without spawning:

| State | Commands run |
|---|---|
| both behind | `npm install -g <adapter>@<latest>` then `claude update` |
| only the CLI behind | `claude update` |
| only the adapter behind | the npm install alone |
| neither | nothing — the answer is "already up to date" |

The first shape ran BOTH unconditionally, which reinstalled an adapter that was
already current and reported "updated to 0.101.0" about a version that never
moved. A part whose latest version Kabmo cannot read is never planned: it cannot
claim the part is behind. A row with no probe still plans the adapter install — a
press there means "make this install current" — and the outcome says plainly that
nothing could be compared instead of claiming it is current.

`updateAvailable` on the row is the UNION of the parts, so the button appears when
either half can move; the accessible name names each part and its target
(`Update claude to adapter 0.102.0 + Claude Code 2.1.400`), because one press
running two installs must not read as one. The action icon is a **download**
(`lucide-download`); it used to be `ArrowUpRight`, which reads as "open this
elsewhere" next to a version number.

After a successful run the cached probe AND the cached CLI `--version` are
forgotten (`forgetProbe`, `forgetCliVersion`), or the row keeps quoting the
pre-update number for the rest of the ten-minute TTL.

**A dash is a real answer.** `updateAvailable` needs BOTH numbers; one missing
shows `—` with the reason, never "up to date". A row with no probe has no running
version, and claiming otherwise would be fabricating a fact.

An install FORGETS the probe (`forgetProbe`): measured after a real
`npm install -g`, the row still read `0.100.0` while npm had `0.101.0` on disk,
because the running adapter was the previous process. The message says so —
"check its status to read the new version".

Routes: `GET /api/harness/versions?force=1` (one registry read per `npm` harness,
cached 10 min) and `POST /api/harness/update`. Both are registered as their OWN
static paths, never under a `/api/harness/:id` parameter route.

Layout, measured: the table is three columns and at 260px the label collapsed to
nothing while installer commands ran past the card — so it sits at the card's
FULL width below the panes, scrolls inside its own section, and the card grew to
`min(92vh, 980px)` / 760px wide. `max-w` utilities silently did not apply on a
stale build for one round of checks; the class was present in the stylesheet and
the browser had an older sheet — restart the server after `bun run build` before
trusting a layout measurement.

### A probe is stored on DISK, not only in memory

`harness_probes` (one row per harness) holds each probe; the `Map` on
`globalThis` is only the fast layer in front of it.

Memory alone was a reported bug: press **Check status**, watch the card turn
`ready`, restart Kabmo — or let `bun --hot` reload during development, which is
every edit — and every harness read `not probed` again. A probe is a fact about the
**installed binary**, not about the process that asked, so the record belongs on
disk. The spawn had the same symptom one layer down: it resolves a harness's
configured default model against the probed model list, and after a restart that
list was empty, so the default silently fell through to the agent's own
preference.

`probedAt` still governs freshness: a row older than `PROBE_TTL_MS` (30 min) is
read as ABSENT, because an update may have replaced the binary the probe
described. `forgetProbe` clears both layers, which is what a changed launch
command or env does — those are what a probe measured.

Pinned by `probe-cache.server.test.ts`, whose cases empty the memory map to
simulate a restart (the only thing a restart changes): the record survives, the
catalog is read back in one call, the spawn still finds its models, `forgetProbe`
really deletes, a stale row is absent, and a re-probe replaces rather than piles
up.

### Probing spawns an agent, so it never happens on a page load

`GET /api/harness` answers from the cache (30 min TTL, on `globalThis` for the
`bun --hot` reason); `?probe=<id>` spawns exactly one. The settings page has an
explicit **Check status** button, which is also what makes the capability rows
honest: they render FROM the probe, never from a hardcoded table.

---

### One settings PAGE per harness

The sidebar's HARNESSES group holds an overview (`harness-index`) followed by one
entry per agent. Ids are DYNAMIC — `harness:claude`, from
`shared/lib/harness/menu.ts` — not twelve more members of the
`SettingsCategoryId` union: the catalog decides which agents exist, and a union
member per adapter would need a build-time edit for every agent added at runtime.
The union accepts `` `harness:${string}` `` for that reason.

A single-harness page renders the SAME card the overview draws, with
`HarnessSettings only={id}`. A second renderer for one agent is how the two views
start disagreeing about what that agent can do. The overview keeps what a
per-agent page cannot show: the status tally and the install hint for an agent
that is not installed at all.

The built-in transport (`omp` over RPC) gets no page — nothing to install, probe
or configure, so its only content would be "this is built in".

Pinned by `menu.test.ts`: the id round-trip, the overview first, no page for the
built-in transport, and — the one that catches a page existing but being
unreachable — every menu entry present in `SETTINGS_CATEGORIES`.

### Providers: WHERE each agent keeps them, measured

`shared/lib/harness/provider-facts.ts` is the table, and it is MEASURED against
each vendor's own reference and, where possible, the installed binary:

| Harness | File | Pointer | Format |
|---|---|---|---|
| omp / omp-acp | `~/.omp/agent/models.yml` | `providers` | YAML |
| opencode **and** opencode2 | `$XDG_CONFIG_HOME/opencode/opencode.json` | `provider` | JSON |
| codex | `~/.codex/config.toml` | `model_providers` | TOML |
| pi | `~/.pi/agent/models.json` | `providers` | JSON |
| kimi | `~/.kimi-code/config.toml` (kimi-code; `KIMI_CODE_HOME` moves it) | `providers` + `models` | TOML |
| qwen | `~/.qwen/settings.json` | `modelProviders` | JSON (array per protocol) |
| command-code | `~/.commandcode/providers.json` | `providers` | agent-managed, read-only |
| minimax | `mcode`'s own BYOK store | — | agent-managed, read-only |
| claude / antigravity | environment | — | `ANTHROPIC_BASE_URL` / `GOOGLE_GEMINI_BASE_URL` |

The first version of this table GUESSED and was wrong three times, which is why
the corrections are pinned by `provider-facts.test.ts`:

- **`opencode2` reads the same `opencode.json` as 1.x** — verified by writing a
  provider and watching both binaries list it. That entry is now GONE rather than
  merged: the preview became a shim for `opencode`, so there is one binary and one
  tab.
- **codex HAS a registry** (`[model_providers.<id>]`), so calling it "no registry"
  sent the reader to the wrong page.
- **pi, kimi and qwen each have one**, in three different formats.

Two formats store a VARIABLE NAME, never the secret: codex's `env_key` and qwen's
`envKey`. The form says so, and the writer never puts a key in those files.

**A dialect the target cannot speak is REFUSED.** codex has OpenAI's two wire
formats only, so importing an Anthropic endpoint throws with the reason instead of
writing `wire_api = "chat"` at a gateway that never agreed to that protocol —
measured on a real import, where the mislabelled entry would have failed the first
request.

`provider-write.server.ts` is one writer per FORMAT, dispatched by the same table.
Every format merges rather than rewrites (these files hold plugins, agents, MCP,
approval policy), refuses an unparseable file untouched, keeps a stored credential
and the user's own dialect on update, and writes 0600 because the file can hold a
key.

**Under `bun test`, a write outside `KABMO_TEST_HOME` is refused.** That guard
exists because a verification run of this feature wrote into the developer's real
`~/.codex/config.toml`, `~/.pi/agent/models.json`, `~/.kimi/config.toml`,
`~/.qwen/settings.json` and `~/.omp/agent/models.yml` — a script with `HOME`
reassigned was fine, while a real server started for a browser check was not. The
damage was reverted by removing exactly the injected entries; the guard is at the
one place that writes.

### Add and import a provider per harness

Two actions on one landing path (`routes/harness/import-action.ts` → `applyProvider`):

| Action | Where the endpoint comes from | Where the key comes from |
|---|---|---|
| **import** | another agent's registry row | the SOURCE file, read in the request that writes |
| **add** | typed into the card | typed into the card |

Everything after that is shared, so "copy" and "type" cannot drift:

1. **The endpoint is PROBED first** (`provider-probe.server.ts`) — one unauthenticated request per protocol. An empty JSON body is enough because every one of these APIs rejects a body it cannot parse before it looks at a credential: `/v1/messages` → 400 `invalid Anthropic request JSON`, `/v1/chat/completions` → 400 `invalid JSON: missing field model`, `/v1/responses` → 400, `/v1beta/models` → 200 list. 404/405 and an HTML error page mean the route is absent. Measured on `kenari.id`: chat + responses + anthropic answer, the Gemini listing is a 404 HTML page.
2. **The protocol is chosen from the measurement, not the declaration.** Measured: omp's `models.yml` calls `kenari` `openai-completions`, and the same host answers Anthropic Messages — which is the whole reason "import kenari from omp into Claude Code" works and writing its declared dialect there would fail every request.
3. **A protocol neither side has is REFUSED by name**, including what the endpoint answered. A probe that reached the host is EVIDENCE: when it answers nothing the target speaks, the answer is no — an earlier version fell back to "the target has only one protocol, so use it" and would have written a Chat gateway into Responses-only codex.
4. **The write lands where that agent reads it**: the registry (with its own dialect spelling) or, for an `environment` harness, the vendor variables at the **host root** — measured, `ANTHROPIC_BASE_URL=https://kenari.id/v1` made Claude Code request `/v1/v1/messages` and answer an empty turn.

**CUSTOM only, in both directions.** `shared/lib/models/provider/vendors.ts` is the census (omp 18.3.0's `KnownProvider` plus each agent's reserved ids), the list filters with it and the writer refuses anyway: copying `anthropic` into codex writes an override of codex's OWN built-in provider instead of adding a gateway.

**Per-provider credential variable names.** codex's `env_key` and qwen's `envKey` hold a NAME. A fixed `OPENAI_API_KEY` meant two providers added to qwen both wrote it, so the second silently re-pointed the first at a different key; the name is now derived from the provider id (`KENARI_ID_API_KEY`) and the value is written into the harness env (or qwen's `env` block) — measured: two gateways, two names, two values.

**A provider with no models SAYS so.** Measured: omp serves zero rows from an entry with no `models` and no `discovery`, and prints no warning. The write answers with a note instead of a bare success, and the form's hint says empty ids are only for an endpoint override.

**The display name survives.** omp keys a provider by slug and prints the slug, so a card read `ui-gateway` after the form said "UI Gateway". The entry now carries `name` (accepted by omp), and both the harness reader and omp's own native reader prefer it.

**The card lists what the agent already holds** (`configured`, custom only). Without it an add that wrote correctly and one that silently wrote nothing rendered the same card; it is re-read from the server after a write, because the file is the only proof.

### Which CONFIGURATION fields a harness gets, measured

The card used to draw the same six fields for every agent, and two of them were
lies on most of them. The probe the card already reads answers it:

| Harness | `probe.models` values | Providers | Fields shown |
|---|---|---|---|
| `omp-acp` | `kenari/agnes-2-5-flash:free`, … (221) | `kenari`, `kenari-jatis`, `aihub-brisnets-jatis` | launch, Provider, model, thinking, mode, env |
| `claude` | `default`, `opus`, `sonnet`, `haiku`, `claude-fable-5[1m]` (5) | **none** | launch, model, env |
| `codex` (unauthenticated) | none published | none | launch, model, env |

`shared/lib/harness/config-fields.ts` is the rule, pure and probe-injected:

- **The Provider field exists only where the agent publishes `provider/model`
  selectors.** `claude` publishes bare names, so its picker could never populate
  and its model list never narrowed by it. A provider already STORED keeps the
  field visible even with no probe — hiding a value the config holds is how a form
  silently rewrites it.
- **Thinking and mode appear only when the probe published a ladder.** The old
  free-text fallback invited a value the agent rejects, and "Empty leaves the agent
  on its own effort" was shown on agents that have no such selector at all.
- **The Environment box speaks the agent's OWN variables.** Claude Code gets
  `ANTHROPIC_BASE_URL` / `ANTHROPIC_AUTH_TOKEN` / `ANTHROPIC_MODEL`; Antigravity
  gets `GOOGLE_GEMINI_BASE_URL` / `GEMINI_API_KEY`. It used to hint
  `GEMINI_API_KEY` on a Claude Code card — an instruction that cannot work. A
  registry harness says where its providers actually live
  (`.codex/config.toml`), and `cursor` says the launch line is the whole surface.
- **The launch hint names that agent's own install line**, and the model
  placeholder is `provider/model` only where selectors are the shape.

Verified in the browser at 1440: `claude` renders launch / model / env with the
ANTHROPIC names and no provider picker; `omp-acp` (probed, 221 models) renders
launch / Provider (`commandcode`) / model / thinking ("7 levels") / mode
("2 modes") / env, plus its registry panel.

### Per-harness config: provider, defaults, launch line, env

Each ACP card carries a form (`harness-settings/ConfigForm.tsx`) with six fields,
all optional — empty means the build's table, stated in the field's own hint
rather than implied:

| Field | What it is actually for |
|---|---|
| Launch command | The binary is not on PATH, or needs a wrapper that signs in first. Quoted paths survive (`/Users/me/My Tools/agy acp`) |
| Provider | Which of the agent's providers a new chat starts on. ACP publishes each model as `provider/model`, so this is a FILTER over that list |
| Default model / thinking / mode | The selectors a spawn writes after `session/new`, so the first prompt does not run on whatever the agent prefers |
| Environment | `KEY=VALUE` lines. **This is the provider/credential switch an ACP agent actually honours** (`GEMINI_API_KEY`, `GOOGLE_GEMINI_BASE_URL`, `CODEX_PATH`) |

Storage is one `app_settings` key per harness (`omp_harness_config:<id>`), not a
blob: a blob would let two instances writing different harnesses clobber each
other, the same defect `session_ui_state` avoids by keying on the session. Saving
an all-empty form DELETES the row, so a reset leaves nothing stale behind.

**A default model only applies if the agent still lists it.** `resolveDefaultModel`
matches against what the probe published, so a model the agent dropped falls
through to the provider's first model rather than being written and failing the
first prompt. `command` and `env` overrides are what make this a real provider
setting: there is no Kabmo-side model routing for an ACP agent.

**Only a changed `command` or `env` invalidates the cached probe.**
`probeInvalidatedBy` is the single rule, used by the route and its test. The first
version dropped the probe on EVERY save, which collapsed the provider/model
pickers back into free-text fields the moment a default was stored — measured:
probe `command-code` (96 models, dropdown populated), press Save, dropdowns gone.

## Settings → Harnesses, in its own sidebar group

The page is one section per harness: the mark, the transport, the probed
version, and the capability rows it actually published.

### A card states the REAL status, never a bare `blocked`

`shared/lib/harness/status.ts` derives one of five states from facts the card
already has, and the chip, the sentence under it and the disabled-reason on the
button all read that single derivation:

| State | Chip | Says |
|---|---|---|
| `ready` (probed) | `ready` | `claude answered as version 0.100.0.` |
| `ready` (built-in) | `built in` | `Kabmo runs this transport itself — nothing to install or probe.` |
| `not-installed` | `not installed` | `cursor: `cursor-agent` was not found on PATH, so it cannot be launched.` + the install line |
| `needs-setup` | `needs setup` | the AGENT's own refusal, quoted (`Authentication required: …`) |
| `unprobed` | `not probed` | `… has not answered yet — press Check status …` |

The word `blocked` covered four of those at once while the fix differed in every
one of them: install a package, run a login, press a button, do nothing. Two
details are load-bearing and each was a wrong instruction before:

- **the sentence names the BINARY, not the harness id** — `minimax` is launched by
  `mcode` and `cursor` by `cursor-agent`, so "minimax is not installed" sends the
  reader looking for a package that does not exist;
- **the install line belongs to `not-installed` only** — telling a signed-out
  agent to install a package it already has is a wrong instruction.

Precedence is stated, not implied: a missing binary outranks a stale refusal (there
is nothing to authenticate against with no binary on disk), and a refusal outranks
"not probed" (something did answer). The state also drives SHAPE, not only colour:
a filled dot, a slashed package, a warning circle or an empty ring, so a reader who
cannot separate two low-contrast tones still sees a difference.

Pinned by `status.test.ts` — every state's words, the binary-name rule, the
precedence, and the shipped defect as an assertion: no state may render the bare
word `blocked`. What it deliberately
does **not** do is duplicate omp's own settings — Providers, Models, Agent and
Behavior stay omp-specific, and two write paths to one config file is the defect.

The sidebar files it under **HARNESSES**, a group of its own rather than a member
of OMP. omp's group is one engine's own config (engine state, providers, agents,
behavior, commands, MCP); this group holds OTHER agents entirely — a different
transport, a different config file, one section per agent. Filed under OMP, the
drawer read as "omp settings" followed by seven pages that are not omp.

`SETTINGS_SECTIONS` (`src/shared/lib/settings/sections.ts`) is the ONE list of
groups, imported by both the `section` type and the render loop. It used to be
written twice — the union and an array beside the drawer — so a group added to
one and forgotten in the other rendered nothing under it: no error, no empty
state, just every category filed there missing from the settings drawer.

Pinned by `settings/groups.test.tsx`: every category's group is drawn, the
headings equal the declared order (one per non-empty group), and every declared
category label is reachable — a count, because the bug this prevents dropped a
whole group and a spot check on one category would have passed.

---

## What is not built yet

- `session/list` import: discovering chats an agent already holds from its own
  store. The table that makes the sidebar possible is in place.
- `session/load` reattach for a harness session after a Kabmo restart.
- `harness_events` persistence — needed by `dsh`, which has no `loadSession`.
- The discover dialog with a count preview.
- Hosting an agent's terminal auth flow in Kabmo's own PTY.
