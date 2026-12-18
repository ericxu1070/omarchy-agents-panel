# Agent usage collector contract

Upstream Omarchy's copy of this document is not shipped in this repo. This
page is written only from what this repo's code does: `collectors.py` (the
producer side) and `Main.qml`, `Panel.qml`, `Agent.qml` (the consumer side).
Where the code does not say, this page does not either.

## How a record reaches the panel

- `omarchy-agent-usage-update` runs one `omarchy-agent-usage-<id>` collector
  per agent (command line built in `Main.qml`, `updateCommand`). It takes
  `--force` (reuse nothing), `--limits-only` (fresh limits, scan may be
  reused), repeated `--except <id>` (skip a disabled agent), and optional
  agent ids to restrict the run.
- A collector prints one JSON record on stdout, nothing else. Diagnostics go
  to stderr (`warn()` in `collectors.py`). `emit()` prints the record and
  turns non-finite numbers into 0.
- Each record is stored as `~/.local/state/omarchy/agents/usage/<id>.json`.
  `Main.qml` lists `*.json` in that directory and `Agent.qml` watches each
  file, so any record that lands there is shown, whoever wrote it.
- Shared plumbing lives in `collectors.py` (scan caches, `Stats`,
  `LimitsCache`, `base_record`, `emit`, `account_entry`).

## Record shape

`base_record(agent_id, name, **overrides)` builds the full record. Fields:

| Field | Meaning |
|---|---|
| `schemaVersion` | `1` |
| `id`, `name` | Provider id (also the file name stem and the `assets/<id>.svg` lookup) and display name |
| `updatedAt` | ISO 8601 UTC time |
| `ready` | An otherwise empty record with `ready: false` is skipped (`providerHasData` in `Main.qml`); any record with limits, accounts, a balance, or stats shows regardless. `ready: true` plus a `tierLabel` shows the agent before any numbers arrive |
| `hasLocalStats`, `hasPromptStats` | Whether the stats below are real local history, and whether prompt counts are known |
| `tierLabel` | Plan name |
| `usageStatusText`, `authHelpText` | Why limits are not current, and what to do (shown as the info mark tooltip) |
| `limits` | List of limit windows, see below |
| `limitsStale`, `limitsFetchedAt` | Limits are the last known ones; when they were measured (epoch ms, 0 if never) |
| `retryAdvised` | Optional. `true` asks the panel to retry the limits probe soon (`Main.qml`) |
| `accounts` | Optional list built with `account_entry()`: `id`, `label`, `email`, `plan`, `active`, `primary`, `limits`, `stale`, `fetchedAt`, `usageStatusText`, `authHelpText`, `retryAdvised`, plus collector-specific extras |
| `accountSwitch` | Optional `{mode, threshold}`; the panel defaults to `{mode: "manual", threshold: 95}` |
| `resetCredits` | Optional, read as-is by the panel |
| `balance` | Optional prepaid ledger: `remaining` (required, >= 0), `funded`, `spent`, `currency` (default `USD`), `estimated` (bool) |
| `scope` | Optional; written into sync snapshots, default `"device"` |

Limit window (each entry of `limits`): `label`, optional `title`, `percent`
(a 0 to 1 fraction in the panel's rendering; entries without `percent >= 0`
are dropped), and `resetsAt` (ISO time, or `""`). `open_limits()` reports a
window whose reset has passed as `percent: 0`, `resetsAt: ""`.

Stats fields (from `empty_stats()` and `Stats.snapshot()`, always present):
`todayPrompts`, `todaySessions`, `todayTotalTokens`, `todayTokensByModel`
(`{model: tokens}`), `recentDays` (7 entries of `{date, messageCount}`, where
`messageCount` holds tokens despite the name), `totalPrompts`,
`totalSessions`, `activeDays`, `activeDates` (sorted `YYYY-MM-DD`), and
`modelUsage` (`{model: {inputTokens, outputTokens, cacheReadInputTokens,
cacheCreationInputTokens}}`, the input to `Pricing.js`).

## Provider ids

`manifest.json` enables these ids by default: `claude`, `codex`, `grok`,
`kimi`, `cursor`, `grokbot`, `copilot`, `muse`, `agy`, `kimchi`, `hermes`,
`devin`, `vibe`, `qwen`, `opencode`, `zai`, `ollama`, `minimax`,
`openrouter`, `deepseek`, `fireworks`, `synthetic`, `local`. The collectors
themselves (`omarchy-agent-usage-<id>`) are part of Omarchy, not this repo;
`README.md` lists what each reads.

## Icons

The panel resolves a mark by provider id: `assets/<id>.svg`, preceded by
`assets/<id>-light.svg` on a light surface (`iconCandidatesForProvider` in
`Panel.qml`). With no file, the bar glyph is used.
