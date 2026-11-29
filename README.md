# quant-research-pipeline

A one-person equity research setup that runs every morning on a laptop, and the experiments I ran on top of it.
It has three parts:

1. **A daily pipeline.** It collects market data and newsletters, has LLM agents review a watchlist, writes a briefing, and checks itself. A watchdog opens and closes Jira incidents when a run fails.
2. **Research.** Hypotheses are fixed before running, tested walk-forward with purging, and logged to a ledger so multiple-testing corrections count every trial. Most results are **negative**, and the notes say so.
3. **A data layer.** PostgreSQL with constraints that encode the competition rules, a read-only FastAPI on top, and tests on synthetic data in CI.

Paper-trading results from the same process: 8th in Hong Kong and 155th globally in the Bloomberg Global Trading Challenge 2026.

> Code comments and some internal notes are in Korean, my working language. Everything under `docs/` is in English.

## Read these first

| | |
|---|---|
| [Research notes](docs/research/README.md) | PEAD, headline sentiment and "Lazy Prices" (10-K text changes). Each states what was fixed in advance, shows results in tables, lists the leaks caught, and says what would change the conclusion. |
| [Postmortem: briefing outage](docs/postmortem-2026-11-briefing-outage.md) | The briefing was missed on 3 of 4 days. Covers the timeline from logs, six root causes, what was fixed (PR by PR) and lessons such as "a success marker must be written by code, not by the LLM". |
| [`tools/api/`](tools/api/README.md) | FastAPI over the research database. Tests compute known answers by hand (e.g. +8.00 pp excess return) on a synthetic dataset. |

## Architecture

```
  06:00 launchd ──► ops/evening-chain.sh  (sleep lock, per-step timeouts, de-dup marker)
                      1 archive newsletters ─┐
                      2 market snapshot      ├─► personal data store (JSONL/Markdown, not published)
                      3 multi-agent review   │      │
                      4 daily conclusion ────┘      ├─► tools/db/load.py ─► PostgreSQL `quant` (market schema)
                      5 dashboard push              │                          │
                      6 event alerts ─► Slack       │                          └─► tools/api (FastAPI, read-only role)
                      7 health check (log)          │
  14:00 launchd ──► ops/chain-watchdog.sh ─► Slack alert + ops/jira_incident.py (open / comment / auto-resolve)

  ml/research  walk-forward CV · purging · cost-aware evaluation · experiment ledger (Holm/BH, Deflated Sharpe)
  ml/pead      post-earnings drift study          ml/headline-sentiment  news → returns / volatility
```

## Repository map

| Path | What it is |
|---|---|
| `ml/research/` | Research harness plus the cross-section ML, volatility, earnings-surprise and Lazy Prices studies. The full results log is `STUDIES.md` (Korean). The harness has its own tests (`test_research.py`): look-ahead checks, a planted-signal check and a shuffled-label placebo. |
| `ml/pead/` | Post-earnings-announcement drift with point-in-time S&P 500 membership |
| `ml/headline-sentiment/` | Headline collection, lexicon/VADER/DistilBERT baselines, walk-forward evaluation |
| `tools/db/` | `schema.sql`: 8 tables, composite keys, `CHECK (weight <= 0.2)` for the 20%-per-name rule, a read-only role. Also `load.py` and SQL practice questions. |
| `tools/api/` | FastAPI (`/regimes`, `/ratings/scorecard`, `/books`, `/headlines`, …) and pytest |
| `ops/` | Excerpt of the production scripts behind the postmortem: chain runner, watchdog, Jira incident client, Slack sender |
| `.github/workflows/ci.yml` | On every push and PR: API tests against a Postgres 17 service container, plus the research harness tests |

## Run it

```bash
# API tests (needs a local Postgres; CI uses a service container)
createdb quant_test
cd tools/api && uv sync && uv run pytest -v

# Research harness tests. 7 tests need the private price cache and are skipped without it.
cd ml && uv run --no-project --with numpy --with pandas --with scipy --with scikit-learn --with pytest \
  python -m pytest -q research/test_research.py
```

The raw data is not included: newsletters, briefings, ratings, headlines and price caches. Some of it is licensed, and the rest is my personal notes. The schema, loaders and tests show the shape of the data.

## What I would do next

- Move the chain off the laptop into a container on a schedule. The postmortem shows the laptop is the main single point of failure.
- Add a heartbeat for the watchdog itself. Nothing alerts today if the watchdog stops running.
- Keep collecting agent ratings until each rating has enough observations to test. There are 18 Overweight calls so far, and a +1.4 pp mean excess return on that sample is not evidence.

## How this was built

I built this with an AI pair programmer (Claude Code). Problems were tracked as Jira tickets and every change went through a pull request. The design decisions, open questions and research ledgers are kept in the repository.
