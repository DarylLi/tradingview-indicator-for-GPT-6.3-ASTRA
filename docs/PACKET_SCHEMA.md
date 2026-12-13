# Packet schema: `astra-codec/v1`

One packet per closed candle (or only on setups and trade updates, depending on the **Send JSON packet** input). Missing values are `null`. Prices are rounded to the symbol's tick size. The body is plain JSON on one line; the receiver pretty-prints it to disk.

Full example: [`examples/sample_packet.json`](../examples/sample_packet.json) · Reply format: [`agent/astra-signal.schema.json`](../agent/astra-signal.schema.json)

Packets are kept compact on purpose: about 3,000 characters at the default 5 recent candles. The test suite checks that the sample packet, sent on one line, stays under 4,096 characters.

## Top level

| Field | Type | Description |
|---|---|---|
| `schema` | string | Always `"astra-codec/v1"` |
| `built_for` | string | Always `"gpt-6.3-astra"` |
| `reply_schema` | string | Always `"astra-signal/v1"`: the format the agent should answer in |
| `event` | enum | `BAR_CLOSE`, `LONG_SETUP`, `SHORT_SETUP`, `TRADE_UPDATE` |
| `tag` | string | The optional **Packet tag** input, for routing charts or accounts |
| `symbol` | string | Exchange prefix and ticker, e.g. `BINANCE:BTCUSDT.P` |
| `timeframe` | string | TradingView timeframe code: `5`, `15`, `60`, `240`, `D`, `W` |
| `time` | string | Candle close time, ISO 8601 UTC |
| `state_code` | string | One-line summary: `ASTRA\|TICKER\|TF\|REGIME\|L<long>\|S<short>\|SIDE:STATUS` |
| `brief` | string | One plain-English sentence about the candle, written by the indicator |
| `candle` | object | The candle that just closed |
| `sequence` | object | Direction tape and counts over the recent candles |
| `recent_candles` | array | The last N candles (default 5, max 8), oldest first; `bars_ago: 0` is the current candle |
| `regime` | enum | `TREND_UP`, `TREND_DOWN`, `RANGE`, `COMPRESSION`, `HIGH_VOLATILITY` |
| `trend` | object | EMAs, stretch and higher-timeframe bias |
| `momentum` | object | RSI and MACD histogram |
| `strength` | object | ADX and DI |
| `volatility` | object | ATR, ATR as % of price, ATR percentile |
| `volume` | object | Relative volume |
| `structure` | object | Swing structure, breaks and change of character |
| `levels` | object | Key levels, nearest support and resistance, room in ATR |
| `scores` | object | Long and short confluence scores and their six factors |
| `checks` | object | Seven yes/no checks for the leading side |
| `trade` | object | The indicator's tracked trade (risk map) |
| `last_setup` | object | The most recent setup |
| `record` | object | This chart's closed trades, in R |

## `candle`

| Field | Type | Description |
|---|---|---|
| `open`, `high`, `low`, `close` | number | Prices |
| `volume` | number or null | Volume (`null` on symbols without volume) |
| `direction` | enum | `bull`, `bear`, `flat` |
| `body_pct` | number | Body as % of the range |
| `upper_wick_pct` | number | Upper wick as % of the range |
| `lower_wick_pct` | number | Lower wick as % of the range |
| `range_atr` | number or null | Range divided by ATR |
| `close_position_pct` | number | Where the close sits in the range: 0 = low, 100 = high |
| `gap_pct` | number or null | Open versus previous close, % |
| `closed_above_prev_high` | bool | Close > previous high |
| `closed_below_prev_low` | bool | Close < previous low |
| `pattern` | enum | `BULLISH_ENGULFING`, `BEARISH_ENGULFING`, `DOJI`, `HAMMER`, `SHOOTING_STAR`, `BULLISH_MARUBOZU`, `BEARISH_MARUBOZU`, `INSIDE_BAR`, `OUTSIDE_BAR`, `WIDE_RANGE_BULL`, `WIDE_RANGE_BEAR`, `FLAT`, `NONE` ([rules](SPECIFICATION.md#5-candle-patterns)) |

## `sequence`

| Field | Type | Description |
|---|---|---|
| `tape` | string | One letter per recent candle, oldest first: `U` bull, `D` bear, `F` flat |
| `bull`, `bear` | int | Bull and bear candles in the window |
| `higher_closes` | int | Candles that closed above the previous close |
| `net_move_atr` | number or null | Close now minus the open of the oldest candle, in ATR |

## `recent_candles[]`

| Field | Type | Description |
|---|---|---|
| `bars_ago` | int | 0 = current candle |
| `o`, `h`, `l`, `c` | number | Prices |
| `v` | number or null | Volume |
| `dir` | enum | `bull`, `bear`, `flat` |
| `body_pct` | number | Body as % of the range |
| `close_pos` | number | Close position in the range, 0 to 100 |
| `range_atr` | number or null | Range divided by ATR at that candle |
| `pattern` | enum | Pattern of that candle |

## `trend`

| Field | Type | Description |
|---|---|---|
| `ema_fast`, `ema_mid`, `ema_slow` | number | EMA 20 / 50 / 200 (defaults) |
| `stack` | enum | `BULLISH` (fast > mid > slow), `BEARISH`, `MIXED` |
| `slow_slope` | enum | `RISING`, `FALLING`, `FLAT` over the slope lookback |
| `distance_fast_atr` | number or null | (close − fast EMA) / ATR. Positive above, negative below |
| `htf` | string | Higher timeframe code |
| `htf_bias` | enum | `UP`, `DOWN`, `FLAT`, `N/A` (when the HTF is not higher than the chart) |

## `momentum` · `strength` · `volatility` · `volume`

| Field | Type | Description |
|---|---|---|
| `momentum.rsi` | number | RSI 14 |
| `momentum.macd_hist` | number | MACD histogram (12, 26, 9) |
| `momentum.macd_hist_rising` | bool | Histogram above its previous value |
| `strength.adx`, `di_plus`, `di_minus` | number | ADX and DMI 14 |
| `volatility.atr` | number | ATR 14 |
| `volatility.atr_pct_of_price` | number | ATR as % of the close |
| `volatility.atr_percentile` | number | ATR percentile over the last 100 bars |
| `volume.relative` | number or null | Volume / 20-bar average volume |

## `structure`

| Field | Type | Description |
|---|---|---|
| `bias` | enum | `BULLISH` (higher high and higher low), `BEARISH`, `MIXED` |
| `event` | enum | `BREAK_UP`, `BREAK_DOWN`, `NONE`: the first close beyond the last confirmed swing |
| `change_of_character` | bool | The break goes against the prior structure bias (CHoCH) |
| `last_swing_high`, `last_swing_low` | number or null | Last confirmed pivots |

## `levels`

| Field | Type | Description |
|---|---|---|
| `prev_day_high`, `prev_day_low` | number or null | Previous closed daily candle |
| `vwap` | number | Session VWAP |
| `nearest_resistance` | number or null | Lowest of the last two swing highs and the previous day high that sits above the close |
| `nearest_support` | number or null | Highest of the last two swing lows and the previous day low that sits below the close |
| `room_up_atr`, `room_down_atr` | number or null | Distance to those levels in ATR. `null` = open space |

## `scores`

| Field | Type | Description |
|---|---|---|
| `long`, `short` | int | 0 to 100 |
| `threshold` | int | Setup threshold (default 70) |
| `lead` | enum | `LONG`, `SHORT`, `NONE` |
| `edge` | int | \|long − short\| |
| `aligned` | int | Factors of the leading side at 60%+ of their maximum (0 to 6) |
| `long_factors`, `short_factors` | object | `trend` /20, `momentum` /20, `strength` /15, `volume` /15, `structure` /15, `htf` /15 |

## `checks`

Seven yes/no answers for the leading side (`LONG` when tied), so the model never has to derive them.

| Field | True when |
|---|---|
| `side` | `LONG` or `SHORT`: the side being checked |
| `passed`, `of` | Number of checks that pass, out of 7 |
| `trend_aligned` | Trend factor ≥ 14 of 20 |
| `htf_aligned` | Higher-timeframe bias points the same way |
| `momentum_confirms` | Momentum factor ≥ 14 of 20 |
| `volume_confirms` | Relative volume ≥ 1.0 on a candle in that direction |
| `structure_confirms` | Structure factor ≥ 11 of 15 |
| `not_overextended` | \|close − fast EMA\| ≤ 2 ATR (input) |
| `room_to_target_1` | Nearest opposing level is at least T1 away (T1 R × stop ATR = 2.25 ATR by default), or there is none |

## `trade`

| Field | Type | Description |
|---|---|---|
| `side` | enum | `LONG`, `SHORT`, `NONE` (keeps the last side after a trade closes) |
| `status` | enum | `NONE`, `ACTIVE`, `TARGET_1_HIT`, `TARGET_2_HIT`, `STOPPED`, `STOPPED_AT_BREAKEVEN`, `STOPPED_AFTER_T1`, `REVERSED` |
| `entry`, `stop`, `target_1`, `target_2` | number or null | Risk map. `stop` moves to `entry` after T1 when breakeven is on |
| `risk_per_unit` | number or null | \|entry − original stop\| (1R) |
| `open_r` | number or null | Open profit or loss in R while a trade is open |
| `bars_since_entry` | int or null | Candles since entry |
| `closed_now` | bool | A trade closed on this candle |
| `result_r` | number or null | Result of that trade in R (only when `closed_now`) |

## `last_setup` · `record`

| Field | Type | Description |
|---|---|---|
| `last_setup.side` | enum | `LONG`, `SHORT`, `NONE` |
| `last_setup.bars_ago` | int or null | Candles since that setup |
| `record.trades`, `wins`, `losses` | int | Closed trades on this chart (flat results count as neither) |
| `record.win_rate` | number or null | Wins / trades, % |
| `record.net_r` | number | Sum of results in R. No fees or slippage |
