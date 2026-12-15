# MB SHOT — MTF Regime & Liquidity Scoring Engine (Pine Script v5)

A TradingView indicator for **BTCUSDT on 8H** (with Daily context). It looks for liquidity sweeps and fakeout reclaims in the context of the 8H trend, gives each setup an additive score, and labels it in three tiers: **WATCH → EARLY → CONFIRMED**.

Conceptually inspired by the multi-timeframe approach of GG Shot. The logic and code here are original.

![MB SHOT on BTCUSDT 8H](assets/example-btc-8h.png)

> **Status: research project.** No performance statistics have been measured yet. The score is a ranking of confluence, **not a probability**. Signals are meant to be validated with discretionary context (order flow, liquidity, VWAP) before any trade.

---

## How it works

**1. Regime (8H).** Each bar is classified as *Bull* (close and EMA 21 above EMA 55, EMA 21 rising), *Bear* (mirror), *Range* (20-bar range under 2.5% of price) or *Neutral*. Entries are blocked in the middle band of a range.

**2. Daily context.** Daily close vs. daily EMA 50 and its slope, read from **closed daily bars only** (`close[1]` + `lookahead_on`), so it does not repaint. It adds +1 / 0 / −1 to the score. It is weighted into the score, never used as a hard block.

**3. Liquidity events.**
- *Grab*: a wick through the prior 5-bar swing high or low (at least 0.5 ATR) with a close back inside.
- *Reclaim / Reject*: a two-bar fakeout, where the previous bar closed beyond the swing level and this bar closes back.
- *Retest hold*: the EMA 21 is tested and holds, in trend direction.

**4. Anti-FOMO filter.** Setups more than 2 ATR away from the 20-bar extreme are rejected unless the range has recompressed. Setups too close to the extreme they would be chasing are also rejected.

**5. Score.** Regime (+2/+1), daily (+1/0/−1), grab (+2), reclaim, retest, recompression, momentum and breakout (+1 each). Filters that already block a signal are not scored a second time.

**6. Tiers.**
| Tier | Condition |
|---|---|
| WATCH | Valid setup, score ≥ 3 |
| EARLY | WATCH + momentum bar, score ≥ 5 |
| CONFIRMED | A WATCH/EARLY scoring ≥ 5 within the last 6 bars, then a close above the swing high + 0.2 ATR, above EMA 21 |

Shorts need +1 on every threshold, because BTC has upside drift and shorts get squeezed.

**7. Trade levels.** Stop at the structural swing / EMA 21. The signal is skipped if this stop is more than 5% away, and the label shows `stop > 5%`. Targets are at 1 / 2 / 3 ATR. The trade closes on the stop (on close by default) or at TP3.

---

## Repository

```
├── mb_shot_v1_1.pine            # indicator source
├── mb_shot_v1_1_strategy.pine   # strategy() version: signal statistics + Strategy Tester
├── assets/
│   └── example-btc-8h.png   # example chart, BTCUSDT 8H
├── LICENSE
└── README.md
```

## Usage

1. TradingView → **Pine Editor** → paste `mb_shot_v1_1.pine` → **Add to chart**.
2. Use it on **BTCUSDT 8H** with Daily Context TF = `D`.
3. Alerts: create an alert, choose *MB SHOT*, and pick one of the WATCH / EARLY / CONFIRMED conditions.

## Measuring the signals (strategy version)

`mb_shot_v1_1_strategy.pine` reuses the indicator's signal code unchanged and adds two things. Add it to the same BTCUSDT 8H chart.

**1. A statistics table.** Every signal opens an independent virtual trade at the signal bar's close, with the indicator's stop and 1 / 2 / 3 ATR targets. For each tier and side the table shows:

| Column | Meaning |
|---|---|
| N / Open / Wide | resolved trades / still running / skipped because the stop is wider than the cap |
| TP1 [95% CI] | share of trades that reached TP1 before the stop, with a Wilson 95% interval |
| TP2, TP3, Stop | same for the other targets, and for the stop |
| E[R] TP1 / TP2 / TP3 | average result in R (1R = distance to the stop) if the whole position exits at that target, net of costs |

The **BASELINE** rows are virtual trades opened on a regular grid of bars with the same stop and targets. A tier is only worth something if it clearly beats its baseline. Also check N: a hit rate on 30 trades is compatible with a wide range of true values, which is what the interval shows.

**2. Strategy Tester orders.** One position at a time, risk-based sizing (default 1% of equity per trade), one exit at the chosen TP, WATCH not traded by default. Entries fill at the next bar's open, so results are slightly more conservative than the table.

Caveats: signals overlap in time, so trades are not independent; the thresholds were chosen by looking at BTC, so the first run is in-sample; costs and slippage are assumptions. Treat the output as a first measurement, not a proof of edge.

## Known limitations

- Not yet backtested. The thresholds are design choices, not optimised values.
- Calibrated only on BTC. Other assets (e.g. gold) are more mean-reverting and would need retuning.
- 8H/Daily only. On lower timeframes it is noisy.

## Roadmap

- Run `mb_shot_v1_1_strategy.pine` over the full history and record the results here (hit rate per tier and per TP, against the baseline)
- Replace fixed thresholds with measured statistics, validated out of sample
- Key-level module (previous week/month highs and lows, CME gaps) as an extra confluence factor

## Changelog

**v1.1**
- Daily context now non-repainting, and its slope is measured daily-to-daily (it previously compared 8H bars, so it was flat on 2 of every 3 bars)
- Removed "TP1 %" labels, which were not measured probabilities
- Removed score terms that were constant for every signal
- Reclaim redefined as a true two-bar fakeout
- CONFIRMED rebuilt as "armed setup + breakout", because the old logic almost never fired
- Trade levels close at the stop or TP3, and a new signal no longer overwrites an open trade
- Gaps in the trend lines are no longer bridged, and the labels are smaller

**v1.0**: initial release.

## Disclaimer

Educational and research use only. Not financial advice.
