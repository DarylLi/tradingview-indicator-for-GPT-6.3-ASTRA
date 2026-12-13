# GPT-6.3 Astra Candle Codec: Specification

Version 1.0 · Pine Script v6 · Packet schema `astra-codec/v1` · Reply schema `astra-signal/v1`

This document describes exactly what the indicator calculates, so a person or a model can verify every number it produces.

---

## 1. Design principles

| Principle | How it is enforced |
|---|---|
| No repainting | Setups, trade tracking, the record and alert packets run only when `barstate.isconfirmed` is true, i.e. on closed candles. Swing pivots are confirmed `swing strength` bars after the pivot and never move. |
| No lookahead | Daily and higher-timeframe values are requested as `expr[1]` with `lookahead = barmerge.lookahead_on`, so only already-closed higher-timeframe candles are used. |
| Model-first output | Every value is emitted as JSON with fixed field names and enum values. Nothing has to be read from colors or shapes. |
| Pre-computed reasoning | The packet carries a plain-English `brief`, a direction `tape`, and seven yes/no `checks`, so the model spends its reasoning on judgment, not arithmetic. |
| Transparent scoring | Each score is the sum of six published factors. Every factor is in every packet. |
| Human-readable too | The same values are shown in the dashboard and in TradingView's Data Window. |

---

## 2. Inputs and defaults

| Group | Input | Default |
|---|---|---|
| Signals | Setup score threshold | 70 |
| Signals | Block setups in HIGH_VOLATILITY | true |
| Signals | Higher timeframe / its EMA length | 240 (4h) / 50 |
| Signals | Overextended beyond | 2.0 × ATR from the fast EMA |
| Trend & momentum | Fast / mid / slow EMA | 20 / 50 / 200 |
| Trend & momentum | Slow EMA slope lookback | 5 bars |
| Trend & momentum | RSI length, overbought, oversold | 14, 75, 25 |
| Trend & momentum | ADX / DMI length, trend threshold | 14, 20 |
| Volume & volatility | Volume average length | 20 |
| Volume & volatility | ATR length, percentile lookback | 14, 100 |
| Volume & volatility | HIGH_VOLATILITY at percentile ≥ / COMPRESSION at ≤ | 90 / 15 |
| Structure & levels | Swing pivot strength | 5 bars each side |
| Risk map | Stop distance | 1.5 × ATR |
| Risk map | Target 1 / Target 2 | 1.5R / 3R |
| Risk map | Move stop to breakeven at T1 | true |
| Risk map | Bank % at T1 (record only) | 50 |
| Packet | Send JSON packet | Every bar close |
| Packet | Recent candles in packet | 5 (1 to 8) |

---

## 3. Regime

Evaluated in this order; the first match wins.

| Regime | Condition |
|---|---|
| `HIGH_VOLATILITY` | ATR percentile ≥ 90 |
| `TREND_UP` | close > slow EMA, slow EMA rising over the slope lookback, ADX ≥ 20 |
| `TREND_DOWN` | close < slow EMA, slow EMA falling, ADX ≥ 20 |
| `COMPRESSION` | ATR percentile ≤ 15 |
| `RANGE` | anything else |

---

## 4. Scores (0 to 100, six factors)

| Factor | Max | Long side points |
|---|---|---|
| Trend | 20 | fast EMA > mid EMA: 7 · mid EMA > slow EMA: 7 · close > fast EMA: 6 |
| Momentum | 20 | RSI > 50: 10 (only 4 if RSI ≥ overbought) · MACD histogram > 0: 5 · histogram rising: 5 |
| Strength | 15 | DI+ > DI−: 7 · DI+ > DI− and ADX ≥ 20: 8 |
| Volume | 15 | bull candle on relative volume ≥ 1.5: 15 · ≥ 1.0: 9 · bull candle on lower volume: 4 |
| Structure | 15 | structure BULLISH: 8 (MIXED: 4) · close above the last swing high: 7 (else above the last swing low: 3) |
| Higher timeframe | 15 | HTF close above its EMA: 15 · flat or not available: 7 |

The short score mirrors every rule. A factor is **aligned** at 60% of its maximum (12 of 20, 9 of 15). The **weakest factor** shown on the dashboard is the leading side's factor with the lowest share of its maximum.

---

## 5. Candle patterns

Shape only, checked in this order on the current candle (`a` = ATR):

| Pattern | Rule |
|---|---|
| `FLAT` | high = low |
| `BULLISH_ENGULFING` | bull candle, previous candle bear, close ≥ previous open, open ≤ previous close |
| `BEARISH_ENGULFING` | mirror |
| `DOJI` | body ≤ 10% of range |
| `HAMMER` | lower wick ≥ 2 × body and upper wick ≤ 15% of range |
| `SHOOTING_STAR` | upper wick ≥ 2 × body and lower wick ≤ 15% of range |
| `BULLISH_MARUBOZU` / `BEARISH_MARUBOZU` | body ≥ 90% of range |
| `INSIDE_BAR` | high < previous high and low > previous low |
| `OUTSIDE_BAR` | high > previous high and low < previous low |
| `WIDE_RANGE_BULL` / `WIDE_RANGE_BEAR` | range ≥ 1.8 × ATR |
| `NONE` | none of the above |

---

## 6. Structure

- Swing highs and lows are `ta.pivothigh/low(5, 5)`: confirmed 5 bars after the pivot.
- `bias`: BULLISH when the last swing high > the one before and the last swing low > the one before; BEARISH when both are lower; MIXED otherwise.
- `BREAK_UP`: the first closed candle that closes above the last swing high. Each swing can be broken once. `BREAK_DOWN` mirrors it.
- `change_of_character`: a BREAK_UP while the bias was BEARISH, or a BREAK_DOWN while it was BULLISH. Drawn as `CHoCH` in cyan; normal breaks are drawn as `BOS`.

---

## 7. Levels and room

- Previous day high and low come from the previous closed daily candle.
- `nearest_resistance` is the lowest of {last swing high, swing high before it, previous day high} that sits above the close. `nearest_support` mirrors it.
- `room_up_atr = (nearest_resistance − close) / ATR`. `null` means open space.
- `room_to_target_1` passes when the room on the leading side is at least `T1 R × stop ATR` (1.5 × 1.5 = 2.25 ATR by default), or there is no level.

---

## 8. Brief

A sentence built from the packet's own values, for example:

> Bullish engulfing candle, 1.38x ATR range, closed in the top quarter of its range on 0.94x average volume. Closed above the last swing high. Regime trend up, HTF up. Long 89 vs short 0.

Close position ≥ 75% = "top quarter", ≤ 25% = "bottom quarter", otherwise "mid-range".

---

## 9. Setups and the risk map

A **LONG setup** fires on a closed candle when:

1. the long score crosses the threshold (≥ 70 now, < 70 on the previous candle),
2. the regime is not `TREND_DOWN`,
3. the regime is not `HIGH_VOLATILITY` (when blocking is on),
4. a short setup does not fire on the same candle,
5. no long trade is already open.

SHORT mirrors it. Then:

| Item | Value |
|---|---|
| Entry | close of the setup candle |
| Stop | entry ∓ 1.5 × ATR (1R) |
| Target 1 / 2 | entry ± 1.5R / 3R |

Trade management on every later closed candle, in this order (conservative: the stop is checked first):

1. Stop touched → `STOPPED`, or `STOPPED_AT_BREAKEVEN` / `STOPPED_AFTER_T1` once T1 was hit.
2. Target 2 touched → `TARGET_2_HIT`.
3. Target 1 touched → `TARGET_1_HIT` (once). With breakeven on, the stop moves to entry.
4. An opposite setup closes the trade at the close (`REVERSED`) and opens the new one.

### Result in R (on-chart record)

```
part   = bank % at T1 if T1 was hit, else 0
rest_R = (exit price − entry) × side / 1R
result = part × T1_R + (1 − part) × rest_R
```

With the defaults: stop before T1 = −1R, breakeven after T1 = +0.75R, target 2 = +2.25R. Results within ±0.05R count as breakeven. No fees or slippage.

---

## 10. Alerts

| Alert | Fires |
|---|---|
| `Any alert() function call` | The JSON packet, once per closed candle (or only on `LONG_SETUP`, `SHORT_SETUP`, `TRADE_UPDATE` events) |
| `ASTRA: LONG setup` / `ASTRA: SHORT setup` | Plain-text notification on a new setup |
| `ASTRA: trade closed` | Plain-text notification when the tracked trade closes |

---

## 11. Visual layer (never part of a signal)

| Element | Meaning |
|---|---|
| Astra field | Fast EMA core with a ± ATR band, cyan above and violet below, glowing in the leading side's color |
| Orbit | Slow EMA with a glow |
| Codec tape | One square at the top of the chart per closed candle that became a packet; color = leading side, brightness = edge |
| Swing dots, BOS, CHoCH | Confirmed pivots and the first close through them |
| Setup glow and label | `✦ ASTRA LONG 89`, checks and aligned factors; hover for the factor breakdown |
| Risk map | Risk box, reward box, dotted T1 line, ENTRY / STOP / T1 / T2 tags, `🛡 T1 · STOP TO BREAKEVEN`, result label in R |
| Packet beacon | Next to price: leading side, score, checks, packet size, schema |
| Dashboard | ① Candle → data · ② Context · ③ Astra score · Signal · ④ Risk map · On-chart record |
