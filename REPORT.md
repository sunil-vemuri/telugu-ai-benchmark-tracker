# State of Telugu in AI Systems — Executive Summary

**Edition:** 1 (baseline) · **Report date:** 2026-12-26

## TL;DR

- Telugu is consistently measured as "covered but behind English" everywhere it appears in the literature — there is no benchmark surveyed where Telugu (or the Indic-language aggregate it's reported within) matches English performance.
- Most published numbers are **Indic-language aggregates**, not Telugu-specific. Only one benchmark found so far — **HinTel-AlignBench** (Nov 2025) — isolates Telugu directly, reporting a **5.5-point accuracy gap vs. English** on vision-language tasks.
- On the aggregates that do exist: GPT-4o leads MILU (72% accuracy across 11 Indic languages); Gemini edges out GPT-4o specifically on Telugu↔English translation quality in one 2025 study.
- **No public Telugu-specific benchmark result exists for any Claude model.** Anthropic's only Telugu-related news found is a product feature (voice mode/dictation added Telugu, Dec 2026) — not a language-quality evaluation.
- **No benchmark tests classical/literary/devotional Telugu** (Puranas, Shatakalu, Keerthanas) — every benchmark surveyed uses modern/conversational/exam-style/news-register text. This is the gap most directly relevant to the Telugu Books Catalog project.

## Current performance snapshot

| Benchmark | Scope | Model(s) | Result | Telugu-isolated? |
|---|---|---|---|---|
| MILU | 11 Indic languages, 8 domains | GPT-4o | 72% accuracy | No (aggregate) |
| HinTel-AlignBench | Hindi + Telugu, vision-language | Various VLMs (GPT-4.1, Gemini 2.5 Flash, ...) | −5.5 pts vs. English (Telugu); −8.3 pts (Hindi) | **Yes** |
| Telugu↔English translation study | Telugu-English pair | Gemini vs. GPT-4o | Gemini ranked highest; GPT-4o close second | Yes |
| IndicParam | Low-resource Indic languages (Telugu inclusion unconfirmed) | Gemini-2.5 / GPT-5 / Claude-4.5\* / DeepSeek-3.2 | 54.9% / 44.9% / 42.0% / 41.6% | Unconfirmed |
| Claude (any model) | — | — | No public result found | — |

\* The "Claude-4.5" entry in IndicParam appears to reference a Haiku-class model rather than Claude's flagship — unverified, flagged for next cycle. See `ledger.json` for full detail, caveats, and sources on every row above.

## Historical trend

*This is the first edition — no prior snapshots exist yet.* Starting next cycle, this section will show what changed since the last refresh (new model results, revised scores, newly published benchmarks) rather than restating the full snapshot each time.

## Known gaps / what's NOT measured

1. No publicly available Telugu-isolated benchmark result for any Claude model.
2. No benchmark covers classical/literary/devotional-register Telugu — the exact content domain of the Telugu Books Catalog (Puranas, Mahabharata, Bhagavatam, Shatakalu, Keerthanas, etc.).
3. Cross-benchmark numbers are not directly comparable — different task types, scoring methods, and model versions. Treat comparisons across rows above as directional, not a single "Telugu leaderboard."

## Benchmarks being tracked

| Benchmark | Task type | Telugu coverage |
|---|---|---|
| [MILU](https://github.com/AI4Bharat/MILU) | Multi-domain exam-style MCQ | Yes, aggregate only |
| [IndicGenBench](https://arxiv.org/abs/2404.16816) | Generative: QA, summarization, translation | Yes, aggregate only |
| [IndicXTREME](https://arxiv.org/abs/2212.05409) | Classic NLU: NLI, sentiment, NER | Yes, aggregate only |
| [BELEBELE](https://github.com/facebookresearch/belebele) | Reading comprehension MCQ | Yes, aggregate only |
| [FLORES-200 / FLORES+](https://github.com/facebookresearch/flores) | Machine translation (BLEU/chrF) | Yes, aggregate only |
| [HinTel-AlignBench](https://arxiv.org/abs/2511.15183) | Vision-language QA | **Yes, Telugu-isolated** |
| [Indic LLM Arena](https://www.analyticsvidhya.com/blog/2025/11/indic-llm-arena/) | Crowdsourced human-preference arena | Unconfirmed detail |

## Methodology & caveats

- This report is produced via periodic web research, not first-party reproduction of each benchmark — numbers are as reported by their original authors/papers, linked at the source.
- `ledger.json` is append-only: past entries are never edited or deleted on refresh, so it is itself the historical record this report summarizes. Every entry carries a `confidence` note where the data has known limitations (aggregate-vs-isolated, unconfirmed scope, etc.).
- Where a reported number's exact model identity or language scope was ambiguous in the source material, that's noted explicitly rather than silently treated as reliable (see the IndicParam / "Claude-4.5" row).

## Next refresh

Scheduled monthly. Next check: ~2027-01-26.
