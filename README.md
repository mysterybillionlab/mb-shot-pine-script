# Multi-Timeframe Regime & Liquidity Scoring Engine (Pine Script v5)

A modular quantitative indicator built in **Pine Script v5** for TradingView that combines multi-timeframe regime classification, ATR-normalized liquidity sweep detection, volatility recompression filtering, and a composite additive scoring model.

![Signal Overview](assets/chart_overview.png)

---

## 1. Architecture & Signal Pipeline

Rather than relying on single-indicator crossovers, the engine evaluates market state across four sequential stages:

1. **Multi-Timeframe Regime Classification**
   * **Intraday Structure:** Classifies bars into *Bullish*, *Bearish*, *Compressed Range*, or *Neutral* regimes using dual exponential moving averages (`EMA 21 / 55`), EMA slope polarity, and normalized rolling range width (`(High_N - Low_N) / Close`).
   * **Macro Alignment:** Queries higher-timeframe daily structure (`request.security` with default non-repainting `lookahead_off`) to weight directional alignment (`+1 / 0 / -1`).
   * **No-Trade Zone Suppression:** Automatically disables entries inside the central band (`midBandPct`) of low-volatility ranges to avoid mean-reverting chop.

2. **Microstructure & Liquidity Sweep Detection**
   * Detects stop-run wicks (`bullGrab` / `bearGrab`) piercing prior rolling swing extremes (`swingLen`) and closing back inside structure, requiring a minimum rejection wick scaled to Average True Range (`>= 0.5 * ATR`).
   * Tracks structural level reclaims (`bullReclaim` / `bearReject`) and dynamic EMA support/resistance holds.

3. **Impulse Exhaustion & Volatility Recompression Filter**
   * Measures price extension from recent extremes in units of ATR (`moveFromLowATR`, `moveFromHighATR`).
   * Penalizes extended late entries (`> 2.0 * ATR`) unless local range width contracts below `1.5 * flatRangePct` (*volatility recompression*).

4. **Asymmetric Composite Scoring & State-Machine Output**
   * Aggregates weighted structural, volatility, and momentum features into discrete `longScore` and `shortScore` metrics.
   * Applies an asymmetric threshold penalty (`shortExtraStrict = +1`) on short setups to account for positive drift and upside squeeze asymmetry in crypto assets.
   * Emits deduplicated three-tier signals (`WATCH` → `EARLY` → `CONFIRMED`) paired with ATR-bounded stop-loss caps (`maxStopPct`) and `1x / 2x / 3x ATR` profit targets.

---
