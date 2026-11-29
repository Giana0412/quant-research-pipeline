# Research notes

Three studies that ended negative or "already priced". Each note states what was fixed before running, the results in tables, the leaks that were caught, and what would change the conclusion.

**Research harness (`ml/research/`).** The later studies share one set of tools: an S&P 500 panel built from index membership history (events only while a stock is in the index), expanding-window walk-forward CV with purging (a training row is kept only if its label ends by the test start, minus an optional embargo), cost-inclusive evaluation (OOS R-squared, rank IC with Newey-West t, decile long-short at 0/10/25 bp, Diebold-Mariano), and an experiment ledger that logs every evaluation so Holm/BH corrections and the Deflated Sharpe Ratio use the true number of trials. The harness is tested before use (`ml/research/test_research.py`, 23 tests): changing or truncating all data after 2021-06-15 leaves earlier features and settled labels bit-for-bit identical; a planted synthetic signal (correlation 0.1 with the label) is found at IC +0.105 (NW t +18.3); labels shuffled within date 10 times give mean IC t +0.12 with no |t| > 2; the DSR threshold formula (0.1440) matches a Monte Carlo of 50 random strategies (0.1433).

| Note | Verdict |
|---|---|
| [01 - PEAD](01-pead.md) | Drift exists (Q5-Q1 drift20 +0.63-0.72% with look-ahead-free buckets) but is about 0 in 2014-19 and appears only after 2020; it does not survive full costs: long Q5 Sharpe 0.11 at $10M. |
| [02 - Headline sentiment](02-headline-sentiment.md) | No direction signal (clean DistilBERT 34.4% vs majority 33.3%); "importance" is just the earnings tag; no gain over HAR for volatility. |
| [03 - Lazy Prices](03-lazy-prices.md) | 10-K/10-Q text changes do not predict returns (similarity IC 0.002-0.008, all 31 variants Holm p = 1.00, best DSR 0.36); volatility sign is right but QLIKE gain is nil. |

Related work in this repo, not written up here: cross-section return ML (linear vs LightGBM vs MLP, negative), stock volatility forecasting (linear HAR-X with an earnings calendar matches LightGBM), and next-quarter surprise prediction (predictable, already priced). Summaries are in `ml/research/STUDIES.md`.
