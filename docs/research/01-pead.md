# Post-earnings-announcement drift (PEAD) in the S&P 500

**Verdict:** The drift is statistically real but appears only after 2020, and after realistic costs it is not a stand-alone strategy. It also adds nothing reliable as a filter on an existing screener.

Study dates: 2026-11-10 to 2026-11-26. Code: `ml/pead/`.

## Question and why it matters

After a positive (negative) earnings surprise, do large-cap stocks keep drifting in the same direction for weeks (Bernard & Thomas 1989)? If they do, a PM can either trade it directly or use it to rank names already on a screen. The study asks three things in order:

1. Is there drift in S&P 500 names, after removing look-ahead and survivorship?
2. Does it survive trading costs and capacity?
3. If not as a strategy, does it improve the screener the pipeline already runs?

## Data

| Item | Value |
|---|---|
| Universe | S&P 500, using index membership history: events only after a stock's inclusion date; names removed after 2013 included up to their removal date |
| Membership source | Wikipedia "List of S&P 500 companies" change table (2026-02 revision) |
| Prices, EPS estimate/actual, announcement time | yfinance (`get_earnings_dates`), about 12 years and about 48 quarters per ticker |
| Independent unit | Earnings season (calendar quarter): 52 quarters |
| Removed names | 249 in the change table; only 81 had yfinance history (8.3% of events) |

## Method (fixed before running)

| Choice | Definition |
|---|---|
| Reaction day d0 | Announcement before 09:30 ET: same session; otherwise next session. Rows stamped 00:00 dropped (timing unknown) |
| Surprise (SUE) | (actual EPS - estimate) / prior-day close. Not divided by the estimate, which explodes near zero |
| Entry | Close of d0+1, one day late on purpose, to absorb timestamp errors and after-hours fills |
| Label | drift(k) = sum of daily excess returns from d0+1 close to d0+k close, k in {5, 20, 60} |
| Excess return | Stock minus 250-day beta (lagged one day, clipped 0 to 3) times SPY |
| Portfolios | SUE quintiles; spread = Q5 - Q1; mean and t across quarters (Fama-MacBeth style) |
| Look-ahead-free buckets | Quintile edges from the previous quarter, or SUE percentile within the prior 90 calendar days |
| Costs | Round-trip 0 to 50 bp; then a full model (10 bp + 1 bp hedge + borrow + square-root impact) by capital size |

Multiple-testing control: this study predates the shared research harness (Holm/DSR ledger, see README). Specification checks were reported alongside the main result rather than chosen among. The screener overlay stage reports its best t out of all 24 tests run.

## Results

**Main spread (beta-adjusted, d0+1 entry)**

| Specification | Q5 - Q1 | t | Note |
|---|---|---|---|
| drift20, same-quarter quintiles | +0.79% | 4.2 | 71% of quarters positive |
| drift60, same-quarter quintiles | +0.97% | 2.5 | |
| drift20, previous-quarter edges | +0.72% | 3.6 | no look-ahead in buckets |
| drift20, prior-90-day percentile | +0.63% | 3.05 | no look-ahead in buckets |

The announcement-day return (EAR) had no explanatory power once SUE was controlled for. Most of the spread is on the long side (Q5 +0.61%, Q1 -0.18%).

**By period**

| Period | drift20 Q5 - Q1 |
|---|---|
| 2014-2019 | +0.04% (first run); still about 0 with look-ahead-free buckets |
| 2020 onward | +1.2 to +1.5% (first run); +1.1 to +1.3% with look-ahead-free buckets |

**Costs (prior-90-day buckets, 20-day hold, beta-hedged, calendar-time equal weight)**

| Portfolio | 0 bp | 10 bp | 50 bp | Sharpe 0 bp -> 10 bp |
|---|---|---|---|---|
| Long Q5, annual | +4.7% | +3.8% | +0.3% | 0.61 -> 0.50 |
| Long-short, annual | +2.9% | +2.0% | | 0.91 -> 0.63 |

Long Q5: +0.56% per event, break-even round trip 55 bp, max drawdown -28%, invested 55% of days. Long Q5 at 10 bp by period: 2014-19 +1.0% (Sharpe 0.24), 2020-22 +9.8% (0.80), 2023- +3.6% (0.48).

**After adding removed names and the full cost model**

| Item | Before | After |
|---|---|---|
| Long Q5 drift20 | +0.58% | +0.42% |
| Long Q5 break-even round trip | 55 bp | 40 bp |
| Q5 - Q1 | +0.65% | +0.65% (unchanged) |

| Capital | Long Q5 annual / Sharpe | Long-short annual |
|---|---|---|
| $1M | +1.9% / 0.22 | |
| $10M | +0.95% / 0.11 | +0.33% |
| $100M | negative | |

**Why only after 2020? (`hypo.py`)**

| Hypothesis | Evidence | Result |
|---|---|---|
| Sector / size / volatility regime | Same in non-tech sectors, unchanged without Mag7; strongest in the most liquid large caps; 2020 dummy +1.31% (t=3.3) after volatility controls | Not the cause |
| Timing | Step at 2020 (BIC -435.5) vs linear trend (-434.9): indistinguishable; best break 2020Q2; 2022-24 weak, 2025-26 strong | Not a clean step |
| H1 retail inattention | Busy days, Fridays, 2020-21 volume-surge names: pre/post difference \|t\| <= 1.1 | No consistent support |
| H2 passive ownership | High SPY R-squared names: \|t\| < 0.4 | No support |
| H3 slow analyst updating | Next-quarter SUE rank correlation 0.205 -> 0.30 (t=4.2); beat followed by beat 76% -> 81-83% (t=4.9) | Only supported one |

Controlling for next quarter's SUE moves the drift20 coefficient 1.53 -> 1.20 (2020-22) and 1.38 -> 1.28 (2023-): persistence explains only about 10-20% of the drift. The rest is unexplained. Announcement-day reaction size stayed near 4%, while the drift/reaction ratio went from 0.01 to 0.23.

**As a filter on the existing screener (`overlay.py`, `signals.py`)**

- No reliable addition from PEAD conditions; weakly positive only after 2020; best t 2.7 out of 24 tests.
- Side finding: the operational screener (21-day relative momentum, top quintile) earned -2 to -4% a year beta-adjusted, before costs.
- The S&P 500 equal-weight universe itself returned -1.5% a year versus SPY, so signals were read against it. Versus that baseline at 0 bp: screener -1.8 to -2.1 pp, 12-1 momentum -0.7 to +0.2 pp, one-month reversal +0.7 to +2.3 pp (2020 onward only). From 10 bp, no signal beat the baseline.

## Verdict

The drift exists in large caps after 2020 and survives look-ahead-free bucketing and the survivorship fix. It does not survive costs at any capital size worth running, and it is too period-dependent to trust as a stand-alone edge. Not deployed.

## Pitfalls caught

- **Look-ahead in bucket edges.** Same-quarter quintiles use announcements that have not happened yet. Previous-quarter and prior-90-day edges cut the spread from +0.79% to +0.63-0.72%.
- **Pre-inclusion look-ahead.** Using today's members before their inclusion date picks up the run-up that got them into the index, so only post-inclusion events are used. Checked both ways: including pre-inclusion events or using beta = 1 gave +0.72 to +0.80%, so this bias was small here.
- **Survivorship lives on the long side.** Adding removed names left Q5 - Q1 unchanged but cut long Q5 drift from +0.58% to +0.42%. A long-only backtest on current members overstates the edge.
- **Gross t-stats are not tradability.** t=4.2 became a Sharpe of 0.11 at $10M once hedging, borrow and impact were priced.
- **The baseline matters.** The screener comparison only made sense after measuring that equal-weight S&P 500 itself lost to SPY.

## Limitations and what would change my mind

- Only 81 of 249 removed names have price history; delisting returns are set to zero.
- Consensus EPS is what Yahoo stores now, which may differ from the screen at announcement time. No revenue surprises.
- One data vendor; no point-in-time estimate revision history, so H3 is tested through its outcome (persistence), not revision speed.
- Cost model omits daily hedge rebalancing in the simple runs.
- What would change my mind: a point-in-time estimate dataset showing the post-2020 drift in an out-of-sample period (2027 onward) at net Sharpe above the equal-weight baseline, or small/mid caps with lower costs per unit of drift.

Related work in this repo: next-quarter surprise direction is predictable, but the predictable part is already priced before the announcement (`ml/research/STUDIES.md`, surprise section).

## Reproduce

```bash
cd ml/pead
../headline-sentiment/.venv/bin/python pead.py                  # main study (downloads to runs/, gitignored)
../headline-sentiment/.venv/bin/python pead.py --current-only   # survivorship comparison
../headline-sentiment/.venv/bin/python pead.py --keep-pre-inclusion --no-beta   # bias checks
../headline-sentiment/.venv/bin/python hypo.py                  # post-2020 hypotheses
../headline-sentiment/.venv/bin/python overlay.py               # screener overlay
../headline-sentiment/.venv/bin/python signals.py               # screener vs 12-1 momentum vs reversal
```
