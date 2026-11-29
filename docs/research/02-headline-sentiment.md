# Headline sentiment: direction, importance, and future volatility

**Verdict:** Headlines do not predict the direction of returns. They know a little about how much a stock will move, but nearly all of that is "this is an earnings story". They add nothing to future volatility beyond what past volatility already gives.

Study dates: 2026-10-23 to 2026-11-26. Code: `ml/headline-sentiment/`.

## Question and why it matters

The pipeline scores news with a hand-built 78-word lexicon (written because VADER reads "beat" as assault). Can a fine-tuned transformer beat it? For a PM the practical question is whether headline text deserves a place in the signal stack, and the cheap way to find out is to measure the lexicon against a model on the same out-of-sample days. The study asked three questions in turn when each one failed:

1. **Direction:** do headlines predict 3-day excess returns?
2. **Importance:** do they predict how big the move is?
3. **Forecast:** do they improve next-day to next-week volatility forecasts over a HAR model?

## Data

| Item | Value |
|---|---|
| Source | yfinance news per ticker: about 20 recent articles, about one week back. Cannot be backfilled, so it was collected daily |
| First labelled date | 2026-10-15 |
| Publish time, publisher, related tickers | Stored from 2026-10-27 only (earlier rows lack them) |
| Final direction comparison | 20 trading days, 8 walk-forward folds (8 test days) |
| Clean set | 6,467 headlines |
| Volatility forecast | 237 tickers, sessions 2026-10-23 to 2026-11-25 |
| Label | 3-trading-day excess return vs ACWI, cut into terciles (down / no reaction / up). The clean setting ranks returns within each date instead, which also removes the US-vs-global gap a global benchmark leaves in US-stock labels |

The independent sample is the **entry trading day**, not the headline. Headlines from the same day share the same market, so their labels move together. Weekend articles enter at Monday's close: 19 calendar days were only 13 trading days.

## Method (fixed before running)

| Choice | Definition |
|---|---|
| Split | Time-ordered only. A random split puts articles about the same event in train and test |
| Tercile edges | Computed on the training set only, applied unchanged to test |
| Evaluation | Rolling-origin walk-forward (default warmup 10 days, validation 2), retrained from scratch each fold |
| Purge | 3-day labels overlap the test window, so training rows whose label ends inside the test period are removed |
| Baselines | Majority class **of the training fold** (not of the test fold, which is unknowable in real time) and the production lexicon |
| Data guards | Dates with fewer than 20 headlines are dropped and not counted; `train.py` refuses to run with fewer than 20 dates |
| Model | DistilBERT with a hand-written PyTorch training loop; TF-IDF for the importance and volatility questions |
| Volatility test | HAR (Corsi 2009) on past volatility; headlines judged only on the increment over HAR. Stock-days with no headline included as controls. Newey-West t with lag H-1 |

No Holm/DSR family here: every comparison was against fixed baselines, and none came out positive, so a correction could only weaken the result further.

## Results

**1. Direction: 3-class accuracy, 8 out-of-sample test days**

| Setting | DistilBERT | Majority class | 78-word lexicon |
|---|---|---|---|
| Raw | 32.6% | 28.6% | 37.0% |
| Clean (lead-company only, names masked, within-date rank label, price-description titles removed; 6,467 rows) | 34.4% | 33.3% | 32.2% |

In the clean setting the model beat the majority class on 3 of 8 days and lost on 5; direction accuracy 47.5%. The lexicon's lead in the raw setting disappears when the label is ranked within each date, so it appears to be picking up the day's market mood, not stock-specific news.

**2. Importance: is this a large move? (|reaction-window excess return| / 20-day volatility, top third within date)**

| Model | AUC | Note |
|---|---|---|
| TF-IDF | 0.60 | 6 of 6 folds above 0.5 |
| Rule-based event tags alone | 0.598 | mostly "earnings story = large move" |
| TF-IDF increment within tags | 0.53 to 0.55 | |
| After cleaning: model minus tags, all settings | -0.023 to +0.012 | \|t\| < 1.3 |

Cleaning raised model AUC (repackaged publishers only 0.568, primary publishers only 0.626), but the tag-only score rose with it. Direction checks: pre-market article, open-to-close IC -0.02; full reaction window (not tradable, an upper bound) IC +0.06, t < 1.

**3. Future volatility: increment over HAR (rank IC difference, mean across folds)**

| Horizon (days) | Folds | HAR IC | + news count and tags | + headline TF-IDF |
|---|---|---|---|---|
| 1 | 15 | 0.325 | -0.006 (t -1.0) | -0.014 (t -1.9) |
| 3 | 11 | 0.469 | -0.009 (t -1.4) | -0.007 (t -1.0) |
| 5 | 7 | 0.537 | -0.046 (t -2.9) | -0.045 (t -2.5) |

Adding headline features slightly hurts (more features, more overfitting). Harness check: a planted feature (true label plus noise with sd 1.5) is picked up at +0.079 (NW t 17.8), so a real signal of useful size would have shown.

## Verdict

Keep the 78-word lexicon; there is no case for replacing it with a model. Headline text in this data knows "earnings stories move stocks" and nothing about direction.

## Pitfalls caught (each first appeared as a good-looking number)

| Leak | Symptom | Fix and effect |
|---|---|---|
| Label overlap | 3-day labels in training contained test-period prices | Purge: TF-IDF IC +0.17 -> -0.12 |
| Company-name memorisation | TF-IDF learned names and fit short-term reversal (negative IC) | Mask all universe names and tickers, keep lead-company articles: IC about 0 |
| Price-description titles | "shares jump" restates the label (647 of 4,522 rows) | Earnings beat-minus-miss was positive on 9/9 days only because of these; without them 3/6 |
| After-hours timing | About 14% of rows are after 16:00 ET, so entry at that day's close gives the next-day gap for free | Reaction session = first close after publish time |
| Tiny validation set | First run reported "83% validation accuracy" | It was 5 of 6 rows; train loss 1.1208 -> 1.0726 never left ln(3) = 1.0986 |

What I learned: count independent units (trading days), not rows; and a strong number in a small, noisy problem is a leak until proven otherwise.

## Limitations and what would change my mind

- Only 20 trading days. A small edge (for example the 52-55% direction accuracy typical in published financial NLP) cannot be ruled out at this sample size.
- Universe is today's; the model sees less news about failing companies.
- yfinance gives a thin, recent-only feed and cannot be backfilled; collection was stopped after the study.
- What would change my mind: a point-in-time archive with publish timestamps over several years, where a masked, purged model beats the training-majority baseline across many months, not 8 days.

Related work in this repo: Lazy Prices tested longer text (10-K/10-Q) with years of history; also negative (`03-lazy-prices.md`).

## Reproduce

```bash
cd ml/headline-sentiment
python collect.py --stats        # data coverage by trading day
python baseline.py               # lexicon score
python walkforward.py            # direction comparison (DistilBERT vs majority vs lexicon)
python experiments.py            # label and filter experiments (purge, masking)
python reaction.py               # importance question and cleaning comparison
python forecast_vol.py           # increment over HAR
```

Scripts read the headline file from the path set in `data.py`, or from the `HEADLINES_DATA` environment variable.
