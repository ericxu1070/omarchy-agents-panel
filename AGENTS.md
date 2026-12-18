# AGENTS.md

Fork of Omarchy's Agents bar panel (`omarchy.agents`, id `exu23.agents`,
"My Agents"): a QML bar widget plus a shared Python module for usage
collectors. MIT; Omarchy's original code is copyright David Heinemeier Hansson.

## Layout

- `Panel.qml`: bar button and popup (sections, meters, hero line, add-account flow, icon lookup by provider id).
- `Main.qml`: discovers and watches usage records, runs `omarchy-agent-usage-update`, merges synced snapshots across devices.
- `Agent.qml`: per-record file watcher.
- `Pricing.js`: the one table of API list prices behind the weekly cost estimate.
- `collectors.py`: shared plumbing for Omarchy's `omarchy-agent-usage-<id>` collectors (record shape, scan caches, limits cache, session readers).
- `manifest.json`: plugin manifest and settings schema. `i18n/en.json`: strings.
- `assets/<id>.svg` (+ `<id>-light.svg`): provider marks, resolved by provider id.
- `docs/agent-usage-collectors.md`: the record contract, written from this repo's code.

## Build, test, run

There is no build step and no test suite in this repo. Checks that exist:

- `python3 -m py_compile collectors.py` to syntax-check the Python module.
- Install by cloning into `~/.config/omarchy/plugins/exu23.agents`, then enable "My Agents" in the bar (see README). Verify QML changes by reloading the widget in a live Omarchy shell.

Usage data comes from Omarchy's own `omarchy-agent-usage-update`, which is not in this repo. Records live in `~/.local/state/omarchy/agents/usage/<id>.json`.

## Conventions

- Adding an agent needs no QML change: a collector that prints a conforming record gets a section. An `assets/<id>.svg` is optional.
- The README below its `---` line is the upstream README; keep fork additions above it.
- Keep `recentDays[].messageCount` semantics (tokens) and snapshot field names as they are: mixed-version machines merge through them.

## Do not

- Do not edit the installed plugin copy under `~/.config/omarchy/plugins/`; work in a clone.
- Do not hand-edit `LICENSE` copyright lines or add a provider id to `manifest.json` without a matching collector.
- Do not put credentials or usage records in the repo.
