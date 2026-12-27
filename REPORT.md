# State of Telugu in AI Systems — Executive Summary

**Edition:** 1 (baseline) · **Report date:** 2026-12-26

## TL;DR

- Telugu is consistently measured as "covered but behind English" everywhere it appears in the literature — there is no benchmark surveyed where Telugu (or the Indic-language aggregate it's reported within) matches English performance.
- Most published numbers are **Indic-language aggregates**, not Telugu-specific. Only one benchmark found so far — **HinTel-AlignBench** (Nov 2025) — isolates Telugu directly, reporting a **5.5-point accuracy gap vs. English** on vision-language tasks.
- On the aggregates that do exist: GPT-4o leads MILU (72% accuracy across 11 Indic languages); Gemini edges out GPT-4o specifically on Telugu↔English translation quality in one 2025 study.
- **New this edition — a real historical trend line:** on the IN22-Gen translation benchmark (chrF++, English↔Telugu), GPT-3.5-Turbo (2023) scored 34.3/46.5, GPT-4 (2024) scored ~41/~56 — a genuine ~7-10 point gain between model generations. Both still trail IndicTrans2, a dedicated Indic translation model, by 10+ points. See "Historical trend" below.
- **Gap closed — we now have a Claude Telugu-isolated result.** The Language Mosaic Foundation's Multilingual LLM Leaderboard (new find this edition, data dated 11 Dec 2026) gives direct FLORES-200 chrF++ scores for Telugu across 15 current flagship models, including **Claude Opus 5.5 (53.2 chrF++) and Claude Fable 5.2 (53.1 chrF++)**, and OpenAI's current flagship GPT-6 Astra (49.0). Only 3 of the 15 models clear the site's "strong support" bar (chrF++ ≥ 54) for Telugu: Muse Wonder, Muse Spark, and Gemini 4 Carbon. Even the best of 15 still trails IndicTrans2's dedicated-MT score (59.4) — general-purpose models still haven't closed that gap. See "Historical trend" below.
- **No benchmark tests classical/literary/devotional Telugu** (Puranas, Shatakalu, Keerthanas) — every benchmark surveyed uses modern/conversational/exam-style/news-register text. This is the gap most directly relevant to the Telugu Books Catalog project.

## Current performance snapshot

| Benchmark | Scope | Model(s) | Result | Telugu-isolated? |
|---|---|---|---|---|
| MILU | 11 Indic languages, 8 domains | GPT-4o | 72% accuracy | No (aggregate) |
| HinTel-AlignBench | Hindi + Telugu, vision-language | Various VLMs (GPT-4.1, Gemini 2.5 Flash, ...) | −5.5 pts vs. English (Telugu); −8.3 pts (Hindi) | **Yes** |
| Telugu↔English translation study | Telugu-English pair | Gemini vs. GPT-4o | Gemini ranked highest; GPT-4o close second | Yes |
| IndicParam | Low-resource Indic languages (Telugu inclusion unconfirmed) | Gemini-2.5 / GPT-5 / Claude-4.5\* / DeepSeek-3.2 | 54.9% / 44.9% / 42.0% / 41.6% | Unconfirmed |
| FLORES-200 (via Language Mosaic leaderboard) | Telugu, En→Telugu, 15 flagship models | Muse Wonder (best, 55.0 chrF++) ... Claude Opus 5.5 (53.2) ... Claude Fable 5.2 (53.1) ... MiniMax M3 (worst, 48.5) | Full ranked table in "Historical trend" below | **Yes** |

\* The "Claude-4.5" entry in IndicParam appears to reference a Haiku-class model rather than Claude's flagship — unverified, flagged for next cycle. See `ledger.json` for full detail, caveats, and sources on every row above.

## Historical trend

*This report tracks two kinds of "history": (a) what changes between our own monthly refreshes (starts empty — this is edition 1), and (b) backward-looking trends already measured by benchmarks that have existed long enough to compare successive model generations. This edition adds the first real instance of (b).*

### Telugu machine translation quality, by model generation

Sourced from primary tables/figures in the **IndicTrans2 paper** (AI4Bharat, published in TMLR 12/2023) and the **MEGAVERSE paper** (Ahuja et al., NAACL 2024) — see `ledger.json` entries `in22gen-chrf-llm-progression-2023-2024` and `ntrex-chrf-dedicated-mt-progression-2020-2023` for full sourcing and caveats.

**General-purpose LLMs, same benchmark (IN22-Gen) and metric (chrF++) across generations:**

| Model (generation) | En→Telugu | Telugu→En |
|---|---|---|
| GPT-3.5-Turbo, 0-shot (2023) | 34.3 | 46.5 |
| GPT-4, 8-shot (2024) | ~41 | ~56 |
| *IndicTrans2 — dedicated Indic MT model, for reference (2023)* | *52.4* | *64.8* |

GPT-3.5→GPT-4 is a genuine ~7-10 chrF++ point gain for Telugu on identical test data — the clearest "newer model, better Telugu" signal found in this research pass. (Caveat: GPT-4's score also benefited from 8-shot prompting vs. GPT-3.5's 0-shot, so part of the gain is prompting, not only model capability. The GPT-4 figures were read off a published bar chart, not a numeric table — precision is ±~1 point; this was validated by confirming the same chart reproduces GPT-3.5's exact published score before trusting the GPT-4 bars.) Even at GPT-4, general-purpose LLMs still trail a dedicated Indic translation model by 10+ points — **this gap has not closed across model generations measured so far.**

**Dedicated Indic MT systems, same benchmark (NTREX, news domain) across generations, En→Telugu chrF++:**

| System (year) | chrF++ |
|---|---|
| IndicTrans1 (2021) | 42.0 |
| NLLB-1.2B (2022) | 43.9 |
| IndicTrans2 (2023) | 46.7 |
| Google Translate (2023 snapshot) | 46.8 |
| Azure Translate (2023 snapshot) | 43.8 |

Dedicated MT systems show steady but modest (~1-2 points/generation) improvement — much slower than the LLM-side jump above, though on a different test set (NTREX, not IN22-Gen), so the two tables aren't directly comparable number-to-number.

### Telugu machine translation quality, current frontier models (Dec 2026)

Found this edition via the **[Language Mosaic Foundation](https://languagemosaic.org/)** — "the coalition for language equity in AI" (academics, industry, community representatives) — whose Multilingual LLM Leaderboard publishes Telugu-isolated FLORES-200 results (chrF++ and pass@1, the share of 100 test sentences translated at chrF++ ≥ 54, their calibrated "strong support" threshold), data dated 11 Dec 2026, alongside the first annual edition of their "State of Multilinguality in AI Report." See `ledger.json` entries `languagemosaic-flagship-telugu-2026-12` and `languagemosaic-openweight-telugu-2026-12`.

**Flagship models, English→Telugu:**

| Rank | Model | Org | pass@1 | chrF++ |
|---|---|---|---|---|
| 1 | Muse Wonder | Meta | 57% | 55.0 |
| 2 | Muse Spark | Meta | 52% | 54.1 |
| 3 | Grok 4.7 | xAI | 51% | 53.3 |
| 4 (tied) | Gemini 4 Carbon | Google | 49% | 54.1 |
| 4 (tied) | Gemini 4 Argon | Google | 49% | 53.0 |
| 6 | **Claude Opus 5.5** | Anthropic | 48% | **53.2** |
| 7 | DeepSeek V4 Pro (0813) | DeepSeek | 47% | 52.7 |
| 8 | **Claude Fable 5.2** | Anthropic | 46% | **53.1** |
| 9 | Qwen3.8 Max Prime | Alibaba | 43% | 50.5 |
| 10 | Qwen3.8 Max (0902) | Alibaba | 42% | 51.0 |
| 11 | GPT-6 Astra | OpenAI | 36% | 49.0 |
| 12 (tied) | Kimi K3.1 Pro | Moonshot AI | 35% | 51.0 |
| 12 (tied) | GLM-5.3 Prime | Zhipu AI | 35% | 50.3 |
| 14 | GLM-5.3 | Zhipu AI | 34% | 50.0 |
| 15 | MiniMax M3 | MiniMax | 26% | 48.5 |

Only 3 of these 15 clear the site's chrF++ ≥ 54 "strong support" bar for Telugu (Muse Wonder, Muse Spark, Gemini 4 Carbon). Among open-weight models, the best performer on Telugu — **Gemma 4 31B IT / Gemma 4 26B A4B IT, both 56.6 chrF++** — actually outscores every flagship model above, though the site scores open-weight models by one chrF++ per language rather than per-sentence pass@1, so that comparison is directional rather than strictly apples-to-apples. All 15 flagship models, and the best open-weight model, still trail IndicTrans2's dedicated-MT FLORES-200 score of 59.4 chrF++ — the "dedicated MT beats general LLMs on Telugu" pattern from the 2023 data above still holds in this current snapshot. The site also classifies Telugu as "resource class 1 of 5" (Joshi et al. 2020 scheme) — still among the lower-resourced languages even as of this measurement.

This is a single third-party source, new to us this edition — high confidence on the figures themselves (read directly from the site's table view, not chart-estimated), but not yet independently cross-checked against another source measuring the same current models on Telugu. We're treating Language Mosaic as a primary monitored source going forward (see "Sources monitored" below).

**The gap that remains:** IN22-Gen specifically (as opposed to FLORES-200) still has no published chrF++ score for any current-generation model — that trend line (above) still stops at GPT-4 (2024).

## Known gaps / what's NOT measured

1. ~~No publicly available Telugu-isolated benchmark result for any Claude model.~~ **Resolved this edition** — see Claude Opus 5.5 / Claude Fable 5.2 rows above, via Language Mosaic's FLORES-200 leaderboard. Still no Claude result specifically on IN22-Gen (only FLORES-200, from one source).
2. No benchmark covers classical/literary/devotional-register Telugu — the exact content domain of the Telugu Books Catalog (Puranas, Mahabharata, Bhagavatam, Shatakalu, Keerthanas, etc.).
3. Cross-benchmark numbers are not directly comparable — different task types, scoring methods, and model versions. Treat comparisons across rows above as directional, not a single "Telugu leaderboard."
4. IN22-Gen specifically still has no published chrF++ score for any current-generation model (GPT-6 Astra, Gemini 4, Claude Opus 5.5/Fable 5.2) — that historical trend line stops at GPT-4 (2024).

## Benchmarks being tracked

| Benchmark | Task type | Telugu coverage |
|---|---|---|
| [MILU](https://github.com/AI4Bharat/MILU) | Multi-domain exam-style MCQ | Yes, aggregate only |
| [IndicGenBench](https://arxiv.org/abs/2404.16816) | Generative: QA, summarization, translation | Yes, aggregate only |
| [IndicXTREME](https://arxiv.org/abs/2212.05409) | Classic NLU: NLI, sentiment, NER | Yes, aggregate only |
| [BELEBELE](https://github.com/facebookresearch/belebele) | Reading comprehension MCQ | Yes, aggregate only |
| [FLORES-200 / FLORES+](https://github.com/facebookresearch/flores) | Machine translation (BLEU/chrF) | **Yes, Telugu-isolated** for current flagship models via Language Mosaic (Dec 2026); aggregate only in most other sources |
| [HinTel-AlignBench](https://arxiv.org/abs/2511.15183) | Vision-language QA | **Yes, Telugu-isolated** |
| [Indic LLM Arena](https://www.analyticsvidhya.com/blog/2025/11/indic-llm-arena/) | Crowdsourced human-preference arena | Unconfirmed detail |
| [IN22-Gen / IN22-Conv](https://arxiv.org/abs/2305.16307) | Machine translation (chrF++), general + conversational | **Yes, Telugu-isolated** |
| [NTREX](https://github.com/MicrosoftTranslator/NTREX) | Machine translation (chrF++/BLEU), news domain | **Yes, Telugu-isolated** |

## Sources monitored each refresh

We looked into running our own recurring benchmark (translating/testing across a fixed roster of models and languages, monthly, ourselves) to close gaps like the one above. At the scope discussed (2 benchmark types, 5-6 models, ~25-30 languages, monthly) that would run several hundred to low thousands of dollars a month in API cost plus real orchestration effort — so for now we monitor institutes already doing adjacent recurring work instead, and fold their output into this monthly refresh. We'll revisit self-running (narrow, gap-filling only) if these sources stop covering what we need.

| Source | What we check | Why |
|---|---|---|
| [Language Mosaic Foundation](https://languagemosaic.org/leaderboard) | Multilingual LLM Leaderboard, Telugu filter (flagship + open-weight tables); new annual "State of Multilinguality in AI Report" editions | **New lead source this edition** — recurring, methodologically serious, Telugu-isolated, cross-model FLORES-200 evaluation; closed our Claude gap on first look |
| [AI4Bharat (IIT Madras)](https://ai4bharat.iitm.ai/blog/indic-llm-arena/) | Indic LLM-Arena standings snapshot; new benchmark releases on GitHub/arXiv | Source of IndicTrans2, MILU, IN22, IndicXTREME already in this ledger; most active Indic-benchmark group |
| [Microsoft Research India](https://arxiv.org/abs/2311.07463) (Sitaram et al.) | New papers continuing the MEGAVERSE line of multilingual LLM evaluation | Gave us our only GPT-4 Telugu chrF++ data point so far |
| [Cohere Labs / Aya team](https://labscommunity.cohere.com/blog/2026/talking-to-a-four-year-old/) | Blog + papers for Telugu-inclusive multilingual results | Publishes its own periodic multilingual benchmark research that includes Telugu |
| [indicllms.com](https://indicllms.com/) and similar third-party leaderboards | Periodic snapshots mentioning Telugu, directional cross-check only | Frequent and Telugu-inclusive, but methodology unverified / some commercially adjacent — never a primary source |

Funding/partnership path (not pursued yet, noted for future reference): Bhashini Mission (MeitY), Nilekani Philanthropies, and EkStep Foundation already fund AI4Bharat's benchmark work directly and would be the natural institutes to approach if we ever want a properly resourced, larger-scale version of this tracking effort.

## Methodology & caveats

- This report is produced via periodic web research, not first-party reproduction of each benchmark — numbers are as reported by their original authors/papers, linked at the source.
- `ledger.json` is append-only: past entries are never edited or deleted on refresh, so it is itself the historical record this report summarizes. Every entry carries a `confidence` note where the data has known limitations (aggregate-vs-isolated, unconfirmed scope, etc.).
- Where a reported number's exact model identity or language scope was ambiguous in the source material, that's noted explicitly rather than silently treated as reliable (see the IndicParam / "Claude-4.5" row).
- Historical figures in this edition were pulled directly from primary-source PDFs (tables and, where no table existed, chart bars read visually from a rendered page image) rather than from search-engine snippets, which proved too unreliable for exact per-language figures buried in large multi-language tables. Any chart-read (vs. tabulated) value is marked "~" and flagged in its ledger entry.
- The Language Mosaic leaderboard's Telugu figures were pulled by driving the live site directly (selecting Telugu in its language filter, reading the resulting table view) rather than scraping the default "all languages" page, since the per-language breakdown is rendered client-side and isn't present in the page's static HTML.

## Next refresh

Scheduled monthly. Next check: ~2027-01-26.
