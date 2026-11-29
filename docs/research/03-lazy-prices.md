# Lazy Prices: do year-over-year changes in 10-K/10-Q text predict returns or risk?

**Verdict:** No for returns. For volatility, the sign is right (firms that change their filings get somewhat riskier) but adding text does not improve the forecast over a HAR-X model. All 31 tested variants have Holm-adjusted p = 1.00.

Study date: 2026-11-27. Code: `ml/research/edgar.py` (download, cleaning, sections, similarity) and `ml/research/lazy_prices.py` (study).

## Question and why it matters

Cohen, Malloy and Nguyen (2020, "Lazy Prices") report that firms whose annual and quarterly reports change a lot from the prior year earn lower future returns, because investors are slow to read the changes. If that holds in today's large caps, it is a cheap, low-turnover signal built only from public filings. A PM would want to know whether it survives in the S&P 500 after 2014, after costs, and on top of standard price and earnings features.

## Data

| Item | Value |
|---|---|
| Universe | S&P 500 with membership history (the shared research panel): 586 tickers |
| Ticker to CIK | 584 from the SEC ticker file + 2 by company name; 0 failures. 84 removed names checked for ticker reuse (the CIK must have filed during the membership period) |
| Filings | Original 10-K and 10-Q only, amendments (/A) excluded; 2012-01 to 2026-11; 32,131 filings, 0 download errors |
| Year-over-year pairs found | 92.6% |
| Month-end panel coverage | full text 97.6%, risk factors 85.5%, MD&A 91.1% (2014: 94% -> 2026: 99%) |
| Median information age at use | 49 days |
| Return test period | 2014-01 to 2026-09 (153 months) |
| ML and volatility test period | from 2017-01: 117 months (66-day volatility: 103 months) |

## Method (fixed before running)

A development run (`LP_DEV=1`) on partially downloaded data was used only to check code, not results.

| Choice | Definition |
|---|---|
| Comparison | 10-K vs the 10-K one year earlier; 10-Q vs the same fiscal quarter's 10-Q a year earlier |
| Sections | Full text; risk factors (10-K Item 1A, 10-Q Part II 1A); MD&A (10-K Item 7, 10-Q Part I Item 2) |
| Similarity | Cosine (word counts), Jaccard (word sets), log length ratio |
| Timing | SEC acceptance timestamp; usable from the first session that **opens after** it (only filings accepted before 09:30 ET count the same day). Month-end rows use the latest filing available then; missing if older than 200 days |
| Normalisation | Percentile within (date, form type), because 10-K and 10-Q similarity levels differ |
| (a1) Portfolios | 7 signals x holding 1/3/6 months = 21. Quintiles, long similar / short changed (for length: short firms whose filings got longer). Overlapping Jegadeesh-Titman portfolios, beta-adjusted excess return, 0 and 10 bp, Newey-West t |
| (a2) Incremental ML | Same splits as the cross-section ML study (test from 2017-01, refit yearly, 12-month validation). Ridge and LightGBM depth 3, 40 baseline features vs + 18 text features |
| (b) Volatility | Next 22- and 66-session realised volatility. Pooled OLS: HAR and HAR-X, each with and without text. QLIKE, MSE of log RV, Diebold-Mariano |
| Multiple testing | All 31 ledger rows (21 portfolios, 4 ML, 6 volatility) form one Holm family. DSR on the best long-short |

## Results

**(a1) Quintile long-short, 10 bp costs, annualised (t)**

| Signal | IC (t) | 1 month | 3 months | 6 months | 6 months: 2014-19 / 2020-26 |
|---|---|---|---|---|---|
| cos_full | +0.004 (0.7) | -0.7% (-0.4) | -0.1% (-0.1) | +0.5% (0.4) | +1.3% / -0.1% |
| jac_full | +0.008 (1.5) | +0.8% (0.6) | +1.1% (0.8) | +1.8% (1.4) | +2.4% / +1.4% |
| cos_rf | +0.002 (0.4) | +0.6% (0.5) | -0.7% (-0.6) | -1.0% (-0.9) | -1.1% / -0.8% |
| jac_rf | +0.002 (0.5) | +0.8% (0.6) | +0.1% (0.1) | +0.2% (0.2) | -0.8% / +1.0% |
| cos_mda | +0.004 (0.8) | -0.4% (-0.3) | +0.2% (0.2) | +0.5% (0.4) | +0.4% / +0.6% |
| jac_mda | +0.006 (1.2) | -0.4% (-0.3) | -0.3% (-0.2) | +0.2% (0.1) | +1.7% / -1.1% |
| -dlen_full | -0.009 (-2.0) | -2.6% (-1.8) | -2.1% (-1.5) | -2.4% (-2.0) | -2.2% / -2.6% |

- The six similarity signals have the paper's sign but IC is 0.002 to 0.008 (t <= 1.5), and long-short returns stay within +/-2% a year, well below the paper's 30-60 bp a month (4-7% a year).
- The length signal goes the **opposite** way from the paper: firms whose filings got longer did 2-3% a year better (6-month t -1.96, same sign in both sub-periods). It has the smallest p (0.05) of all 31 tests but Holm p = 1.00, and it contradicts the prior hypothesis, so it is not treated as a signal.
- Turnover is low (8-22% per rebalance) and legs hold 75-86 names, so costs do not drive the conclusion.

**(a2) Does text add to a 40-feature ML model? (117 test months)**

| Model | R-squared (vs 0) | IC (t) | Top-bottom decile 10 bp, annual (t) | Text minus baseline IC (t) |
|---|---|---|---|---|
| Ridge baseline | -0.14% | +0.022 (1.3) | +3.1% (0.6) | |
| Ridge + text | -0.12% | +0.020 (1.2) | +3.9% (0.7) | -0.001 (-0.6) |
| LightGBM-d3 baseline | -0.10% | +0.012 (0.8) | +2.9% (0.6) | |
| LightGBM-d3 + text | -0.08% | +0.011 (0.7) | +1.7% (0.4) | -0.001 (-0.1) |

The Ridge baseline reproduces the earlier cross-section study exactly (IC +0.0215, long-short +3.09%), which confirms the splits match.

**(b) Volatility: does text improve a HAR / HAR-X forecast?**

| Horizon | Comparison | QLIKE improvement | DM (p) | Rank IC model / baseline |
|---|---|---|---|---|
| 22 | HAR + text vs HAR | -0.03% | +0.13 (0.90) | 0.554 / 0.555 |
| 22 | HAR-X + text vs HAR-X | +0.13% | -1.37 (0.17) | 0.679 / 0.680 |
| 66 | HAR + text vs HAR | -0.07% | +0.30 (0.76) | 0.644 / 0.647 |
| 66 | HAR-X + text vs HAR-X | +0.05% | -0.73 (0.47) | 0.740 / 0.741 |

Diagnostic (outside the ledger): the rank IC of the "changed" signal with HAR-X residuals is +0.014 (22 days, t 2.2) and +0.035 (66 days, t 3.4). Changer-quintile firms have 2-4% higher variance than HAR-X predicts. The direction fits "changers get riskier", but the effect is small relative to the cross-sectional spread in volatility, and most of the information is already in HAR-X's size, leverage-effect and earnings-calendar terms.

**Multiple testing:** smallest p 0.050 (length signal, 6 months); Holm 1.00, BH 0.95. Best long-short (jac_full, 6 months): monthly SR 0.107 vs deflated threshold SR0 0.137, **DSR 0.36**.

## Verdict

Not reproduced in the S&P 500 since 2014. No return signal, no increment on top of standard features, and no forecast gain for volatility. The earlier lesson from this repo ("inputs matter more than models") still holds; this input was not the answer.

## Pitfalls caught

- **Filing timestamp.** Using the filing date can put an after-close filing into that day's price. Acceptance time is mapped to the first session that opens after it.
- **10-K vs 10-Q level gap.** Median Jaccard similarity is 0.89 for 10-Ks vs 0.81 for 10-Qs. Ranking raw scores would make "is the latest filing a 10-Q?" the signal. Fixed by ranking within (date, form type).
- **Amendments.** A 10-K/A refiles only some items, so its similarity is mechanically low; excluded.
- **Ticker reuse.** A ticker can belong to a different company later; each removed name's CIK was checked against its membership period.
- **Cosine saturation.** Bag-of-words cosine clusters near 0.99 because common words dominate; another reason to use within-type percentiles.
- **A significant-looking result in the wrong direction** (length, t -1.96) was the single best p-value. Pre-stating the direction and counting all 31 trials stopped it from becoming a "finding".

## Limitations and what would change my mind

- **Power.** About 450 large caps, about 85 names per quintile leg, 153 months: the standard error of a 2%-a-year long-short is about 1.3% a year. The paper's 4-7% would have been detected; smaller effects cannot be ruled out. The paper's effect was largest in small caps and low-analyst-coverage names, which this universe excludes.
- **Survivorship.** The price panel has only 101 of 249 removed names. Firms whose CIK changed in a holding-company reorganisation lose their older filings.
- **Text processing.** Regex section extraction and bag-of-words without stemming or stop-word removal. The paper's sentiment-of-changes analysis (negative and litigation words) was not done. Only the most recent filing (10-K or 10-Q) is used; a 10-K-only variant was not tried.
- Volatility labels use daily squared returns; month-end sampling has 1/21 of the rows of the daily volatility study. No delisting returns, hedge or borrow costs.
- What would change my mind: a positive result in small/mid caps or low-coverage names under the same timing rules, or a sentiment-of-changes signal that adds IC on top of the 40-feature baseline.

Related work in this repo: cross-section ML (Ridge, LightGBM, MLP) was negative; volatility forecasting found a linear HAR-X with an earnings calendar matches LightGBM; next-quarter earnings surprises are predictable but already priced (all in `ml/research/STUDIES.md`).

## Reproduce

```bash
cd ml
export QA_SEC_UA="<your name and contact>"   # SEC requires a User-Agent; never commit it
../headline-sentiment/.venv/bin/python -m research.edgar index      # filing list
../headline-sentiment/.venv/bin/python -m research.edgar fetch      # about 67 min, <= 8 requests/s
../headline-sentiment/.venv/bin/python -m research.edgar sims       # similarities
../headline-sentiment/.venv/bin/python -m research.edgar coverage
../headline-sentiment/.venv/bin/python -m research.lazy_prices      # about 30 s (15 s cached); --fresh to recompute
../headline-sentiment/.venv/bin/python -m pytest research/test_research.py -q
```

Only cleaned text and section offsets are cached (`ml/research/runs/edgar/`, 2.02 GB, gitignored); raw HTML is not stored. Results are in the ledger study `kan-32-lazy` (31 rows).
