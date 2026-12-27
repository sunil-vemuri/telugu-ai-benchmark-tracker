# Telugu AI Benchmark Tracker

A periodically-refreshed tracker of how well AI/LLM systems (Claude, GPT, Gemini, and others) handle Telugu, built to support the companion [Telugu Books Catalog](https://github.com/sunil-vemuri/telugu-books-catalog) project's goal of expanding and improving Telugu-language resources for AI training and evaluation.

## Contents

- **`ledger.json`** — the historical system of record. Append-only: each entry is a single dated data point (a benchmark score, or a relevant product milestone) with its source, scope, and confidence noted. Past entries are never edited or deleted on refresh, so this file's history *is* the trend line.
- **`REPORT.md`** — a generated executive summary built from the ledger: current state, known gaps, and (from the second edition onward) what changed since the last refresh.

## Why this exists

Telugu is consistently under-measured in AI benchmarking: most published results report an Indic-language aggregate rather than isolating Telugu, and none of the benchmarks surveyed so far test classical/literary/devotional-register Telugu (Puranas, Shatakalu, Keerthanas) — the exact content the Telugu Books Catalog curates. This tracker exists to:

1. Keep a running, sourced record of what's actually known about Telugu performance across AI products and published benchmarks.
2. Make the gaps explicit (no Telugu-isolated Claude result, no classical-register benchmark, etc.) rather than letting them go unnoticed.
3. Build toward a point where there's enough signal to justify a targeted benchmark drawing on the Telugu Books Catalog's own grounded, CC BY 4.0-licensed bilingual descriptions.

## Refresh cadence

Refreshed automatically on a monthly schedule. Each refresh re-runs targeted research, appends any new or changed data points to `ledger.json`, and regenerates `REPORT.md`.

## License

MIT for the tracker tooling/structure. Data points are factual summaries of third-party published research — see each entry's `source_url` in `ledger.json` for the original work being cited.
