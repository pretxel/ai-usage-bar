<p align="center">
  <img src="public/logo.svg" width="96" height="96" alt="Token Tracker logo">
</p>

# Token Tracker

[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows-black)](https://github.com/edselserrano/token-tracker)
[![Tauri](https://img.shields.io/badge/Tauri-v2-24C8DB?logo=tauri&logoColor=white)](https://tauri.app)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Rust](https://img.shields.io/badge/Rust-backend-000000?logo=rust&logoColor=white)](https://www.rust-lang.org)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
[![Version](https://img.shields.io/badge/version-0.4.0-purple)](https://github.com/edselserrano/token-tracker)

Desktop app (Tauri v2 + React) that visualizes your local AI coding-assistant
usage — estimated spend, token breakdown, daily activity, and per-project cost —
read straight from your transcripts. A menu-bar tray shows today's estimated
cost at a glance.

![Token Tracker dashboard](docs/screenshot.png)

<sub>Screenshots use generated demo data.</sub>

## Supported sources

Reads usage from three AI coding-assistant tools, side by side:

| Source | Location | Format |
| ------ | -------- | ------ |
| **Claude Code** | `~/.claude/projects/**/*.jsonl` | JSONL transcripts |
| **Codex CLI** | `~/.codex/sessions/**/rollout-*.jsonl` | JSONL rollout files |
| **OpenCode** | `~/.local/share/opencode/opencode.db` | SQLite session DB |

No network, no telemetry. Everything is parsed locally on disk.

## What it shows

![Dashboard overview](docs/dashboard-overview.png)

- **Source filter** — All / Claude Code / Codex / OpenCode, each chip showing
  its spend.
- **Range** — All time / 30 / 15 / 7 days.
- **Estimated spend / today / avg per day / tokens / messages / sessions** —
  six headline stat cards; the tokens card shows how much was served from cache.
- **Spend by model** — horizontal bars per model (Opus 5.6, Fable 5.2, Sonnet 5.6,
  GPT-6.3 Astra, Haiku 5.5…) with inline token mini-bars showing input / output /
  cache-write / cache-read. Shows the top 8, with a toggle for the rest.
- **Token composition** and **Tokens by provider** — stacked bars comparing
  token types overall and per source.

  ![Models and token composition](docs/models-composition.png)

- **Daily activity** — bar timeline (up to 90 days), toggle cost ⇄ tokens ⇄
  breakdown, hover for per-day detail.

  ![Daily activity](docs/daily-activity.png)

- **Activity calendar** — GitHub-style contribution calendar for the last 12
  months: one column per week, one row per weekday, shaded in 5 levels by
  quartile of your active days. Hover a day for its cost or tokens.

  ![Activity calendar](docs/activity-calendar.png)

- **Top projects** — cost, messages, sessions, last-used per project (top 12).
- **Live** — a filesystem watcher refreshes the dashboard in place as
  transcripts change.
- **Tray** — today's combined estimated cost, updates live: shown in the macOS
  menu bar, or in the tray icon tooltip on Windows (left-click opens the window).

  ![Tray icon](docs/tray-preview.png)

## Prerequisites

- macOS, or Windows 10/11 x64 (uses the WebView2 runtime, preinstalled on most
  systems; the installer fetches it if missing)
- [Node.js](https://nodejs.org) 20+
- [pnpm](https://pnpm.io) (`npm install -g pnpm`)
- [Rust](https://rustup.rs) (stable)

## Install

```bash
git clone https://github.com/edselserrano/token-tracker.git
cd token-tracker
pnpm install
pnpm tauri build    # outputs .dmg / .app under src-tauri/target/release/bundle/
```

Open the `.dmg` and drag **Token Tracker** to Applications.

On Windows, `pnpm tauri build` outputs an NSIS `-setup.exe` and an `.msi` under
`src-tauri/target/release/bundle/`.

### Prebuilt releases

Pushing a `v*` tag runs `.github/workflows/release.yml`, which builds the macOS
`.dmg` and the Windows `-setup.exe` / `.msi` and attaches them to a draft GitHub
Release. The Windows builds are not code-signed, so SmartScreen shows an
"unknown publisher" warning: click **More info → Run anyway**. The NSIS
installer installs per-user and needs no admin rights.

## Develop

```bash
pnpm install
pnpm tauri dev      # run the app (Vite on :1420 + Rust backend)
pnpm tauri build    # bundled .app / .dmg
pnpm build          # frontend-only typecheck + Vite build
```

Backend unit tests (runs against your real local transcript data, not
fixtures):

```bash
cd src-tauri && cargo test report_smoke -- --nocapture
cd src-tauri && cargo test codex_only_filter
cd src-tauri && cargo test day_range_filter
```

Environment overrides:

- `CLAUDE_CONFIG_DIR` — alternate Claude config root (still looks under
  `<CLAUDE_CONFIG_DIR>/projects`)
- `CODEX_HOME` — alternate Codex home (still looks under
  `<CODEX_HOME>/sessions`)
- `XDG_DATA_HOME` — alternate XDG root for OpenCode DB

## Architecture

Everything meaningful lives in two files:

### Backend — `src-tauri/src/lib.rs`

Pipeline: walk transcript dirs → parse JSONL/SQLite → dedup → price →
aggregate. Returns a single `UsageReport` JSON blob.

```
collect_entries()   # walk dirs, parse files in parallel (rayon)
    ├── parse_claude_file()      # one Entry per assistant message with usage block
    ├── parse_codex_file()        # stateful: tracks session/model, emits per token_count event
    └── parse_opencode_db()      # reads sessions from SQLite

dedup by Entry.dedup_key         # c:{requestId}:{messageId} | x:{path}#{idx} | o:{sessionId}

pricing()                        # (input, cache_write, cache_read, output) USD per 1M tokens
    ├── claude_pricing()         # version-aware: Opus, Fable & Mythos, Sonnet, Haiku; Haiku 5.5 by prompt size
    └── openai_pricing()         # tiers + dated price changes: GPT-6.x, GPT-5.6, 5.5 … 4o, o-series

build_report() → UsageReport     # aggregates by model / day / project over the filter window
```

`start_watching()` monitors transcript dirs via `notify` (debounced 800ms) and
signals the frontend on changes. Provider summary is always computed over ALL
entries (ignoring filters) so the UI chips show stable totals.

### Frontend — `src/App.tsx` (+ `types.ts`, `format.ts`, `App.css`)

```text
App
├── Header (brand + live indicator)
└── Dashboard
    ├── ProviderTabs / RangeTabs
    ├── Stats (spend, today, avg, tokens, messages, sessions)
    ├── Spend by model (ModelBars with token mini-bars)
    ├── Token composition + Tokens by provider (stacked bars)
    ├── Daily activity (Timeline with cost/tokens/breakdown toggle)
    ├── Activity calendar (week × weekday contribution grid)
    ├── Top projects
    └── Footer (data dirs + disclaimer)
```

No chart library — all visualizations are hand-rolled CSS bars, grids, and
stacked elements.

### TypeScript types — `src/types.ts`

Must mirror the Rust structs (`#[serde(rename_all = "camelCase")]`). Adding a
field in `lib.rs` → add the matching `camelCase` field here.

## Pricing

Estimates use public list pricing (USD per 1M tokens), last checked on
2026-12-22. Pricing functions in
`src-tauri/src/lib.rs`:

- `claude_pricing(model, date, prompt_tokens)` — version-aware (Opus 5.5+ vs
  5 / 4.5+ vs legacy Opus, Fable/Mythos 5.2 vs 5.1 vs 5, Sonnet 5.5+ vs 5 vs 4.x,
  Haiku 5.5 vs 4.5 vs 3). Haiku 5.5 costs more for prompts over 100K tokens.
  Handles context-window tags such as `claude-opus-5-5[1m]`.
- `entry_cost(entry)` — applies the rates, billing Claude 1-hour cache writes at
  2x the input rate.
- `openai_pricing(model, date)` — tier-based (GPT-6.3 Astra, GPT-6.2
  Astra/Sol/Cyber, GPT-6.1 Sol/Terra, GPT-6 Astra/Sol/Luna/Cyber, GPT-5.6
  Sol/Terra/Luna/Cyber, 5.5, 5.4, 5.3 Codex, 5.2, 5.1, Pro models, 4.1, 4o,
  o-series). Price changes are dated, so older entries keep the rate in effect
  when they were logged.
- `opencode_pricing(model, date)` — extracts provider ID from
  `<providerID>/<model>` format and dispatches to the appropriate pricing
  function.

Unknown / `<synthetic>` models are counted for tokens but priced at $0. These
are **estimates**, not a billing statement.

To update pricing when rates change, edit the pricing functions in
`src-tauri/src/lib.rs`; tests validate the tables and catch regressions.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for setup, architecture notes, and
how to find work. All contributions must preserve the zero-network, zero-telemetry
guarantee.

This project follows the [Contributor Covenant](./CODE_OF_CONDUCT.md) code of
conduct.

## License

[MIT](./LICENSE)
