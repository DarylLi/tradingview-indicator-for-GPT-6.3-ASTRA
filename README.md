# TradingView Indicator for GPT-6.3 Astra

**A free TradingView indicator that turns every candle into data GPT-6.3 Astra can read.**

People see a chart as candles. GPT-6.3 Astra can't see candles: it reads text. This indicator turns every closed candle into one clean JSON packet and sends it to Astra the moment the candle closes. Astra reads the packet and makes the call. You make the final decision.

Open source · MIT license · Pine Script v6 · No repainting

![People see candles. GPT-6.3 Astra reads this.](docs/images/candle-to-json.png)

---

## What Astra receives on every candle

One JSON packet per closed candle (schema `gpt-6.3-astra/v1`) with everything a trader looks at:

- **Candle breakdown:** body, wicks, range versus ATR, where it closed in its range, gap, pattern (engulfing, hammer, doji, inside bar and more)
- **The last 5 candles** in the same format, plus a direction tape like `"UUUDU"`, so Astra reads the sequence, not one bar
- **Brief:** one plain-English sentence about the candle, written by the indicator
- **Regime:** `TREND_UP`, `TREND_DOWN`, `RANGE`, `COMPRESSION` or `HIGH_VOLATILITY`
- **Trend:** EMA 20/50/200 stack, 200 EMA slope, distance from the fast EMA, higher-timeframe bias
- **Momentum and strength:** RSI, MACD histogram, ADX, DI+ and DI-
- **Volume and volatility:** relative volume, ATR, ATR percentile
- **Structure:** swing highs and lows, breaks of structure and change of character
- **Levels:** previous day high and low, VWAP, nearest support and resistance with the room to each in ATR
- **Long and short scores (0 to 100)** with the six factors behind each score
- **Seven yes/no checks** for the leading side, so Astra never has to guess
- **Risk map:** entry, ATR stop, 1.5R and 3R targets, live trade status and the chart's own record in R

Full field list: [docs/PACKET_SCHEMA.md](docs/PACKET_SCHEMA.md) · Example: [examples/sample_packet.json](examples/sample_packet.json)

---

## How it works

```
 TradingView chart                 GPT-6.3 Astra                    You
 ┌───────────────────┐  webhook   ┌──────────────────────────┐    ┌──────────────┐
 │  GPT-6.3 Astra    │ ─────────► │ reads the JSON packet    │ ─► │ signal:      │
 │  Indicator closes │  JSON per  │ reads the candles        │    │ LONG / SHORT │
 │  a candle, builds │  candle    │ applies your rules       │    │ WAIT / SKIP  │
 │  a packet         │            │                          │    │ entry, stop, │
 └───────────────────┘            └──────────────────────────┘    │ targets, why │
                                                                  └──────────────┘
```

1. The indicator runs on your TradingView chart and calculates everything on each closed candle.
2. One TradingView alert sends the packet to your webhook URL.
3. GPT-6.3 Astra reads it with the prompt in [agent/ASTRA_PROMPT.md](agent/ASTRA_PROMPT.md) and returns a signal: decision, confidence, entry, stop, targets, position size, invalidation and why it could fail.

---

## Quick start

### Step 1. Add the indicator to TradingView (1 minute)

1. Open [gpt-6.3-astra-indicator.pine](gpt-6.3-astra-indicator.pine) and copy all of it.
2. In TradingView, open the **Pine Editor** at the bottom of the chart.
3. Press **Ctrl + A** (Cmd + A on Mac) and delete the default code first, then paste.
4. Click **Save**, then **Add to chart**.

You'll see the EMA ribbon, key levels, swing points with BOS and CHoCH markers, ▲ LONG / ▼ SHORT score labels, position boxes for every setup, and the **Astra Readout** panel on the right.

### Step 2. Create one alert (1 minute)

1. Open the alert dialog (clock icon, or `Alt + A`).
2. **Condition:** `GPT-6.3 Astra Indicator` → `Any alert() function call`.
3. **Notifications:** tick **Webhook URL** and paste your URL (Step 3).
4. Leave the message box as it is. The indicator writes the message itself.
5. Click **Create**.

One alert covers one chart (one symbol on one timeframe). Repeat it for every chart you want Astra to watch.

> Webhook alerts need a paid TradingView plan with two-factor authentication turned on.

### Step 3. Connect GPT-6.3 Astra

Start the receiver first:

```bash
git clone https://github.com/roan-maverick/tradingview-indicator-for-GPT-6.3-ASTRA
cd tradingview-indicator-for-GPT-6.3-ASTRA

# 1. Receive packets (Python 3, no installs)
python3 examples/webhook_receiver.py --port 8080 --token YOUR_SECRET

# 2. In a second terminal, give it a public HTTPS address
cloudflared tunnel --url http://localhost:8080
```

Your webhook URL for Step 2 is:

```
https://<your-tunnel-address>/webhook?token=YOUR_SECRET
```

Every packet is saved to `packets/latest.json`, `packets/latest/<SYMBOL>_<TF>.json` and `packets/history.jsonl`. Then pick one.

#### Option A: Codex with GPT-6.3 Astra (recommended)

The repository includes an [AGENTS.md](AGENTS.md), so Codex already knows where the packets are and which prompt to use. In the same folder:

```bash
codex -m gpt-6.3-astra
```

and ask:

```
Read packets/latest.json and give me the signal for this candle.
```

More things to ask:

```
Read every file in packets/latest/ and rank the charts by setup quality.

Combine the BTC 4h and 1h packets: the 4h sets direction, the 1h sets timing.

Read the last 50 lines of packets/history.jsonl for ETH and tell me how
the momentum and structure changed over the session.
```

#### Option B: OpenAI API, fully automatic

[examples/astra_agent.py](examples/astra_agent.py) sends each new packet to `gpt-6.3-astra` with the prompt and a strict output schema, and saves every reply to `signals/`. Python 3, no installs.

```bash
export OPENAI_API_KEY=sk-...
python3 examples/astra_agent.py --watch --events-only
```

#### Option C: No-code (n8n, Make, Zapier)

1. Create a **Webhook** trigger and copy its URL into the TradingView alert.
2. Add an **OpenAI** step with GPT-6.3 Astra. Use the block in [agent/ASTRA_PROMPT.md](agent/ASTRA_PROMPT.md) as the instructions and the webhook body as the input.
3. Send the reply to Telegram, Discord, Slack or email.

#### Option D: Your own bot

Point the webhook at your server. The body is plain JSON with the schema `gpt-6.3-astra/v1`. Check the `schema` field, then use the fields directly or pass the packet to Astra with the prompt.

---

## What a signal looks like

Example output from the prompt ([examples/sample_signal.json](examples/sample_signal.json)):

```json
{
  "decision": "LONG",
  "confidence": 71,
  "entry": 104602.7,
  "stop": 103684.1,
  "target_1": 105980.6,
  "target_2": 107358.5,
  "candle_read": "A bullish engulfing candle with an 81% body closed at 90% of its range, 1.38x ATR, and finished above the 104420.0 swing high.",
  "invalidation": "A 1h close back below 104420.0 (the broken swing high) or a touch of the 103684.1 stop",
  "why_this_could_fail": "Low volume breakouts often get retested."
}
```

The example files are illustrative, not live market data or a real trade.

---

## What you see on the chart

| Element | What it shows |
|---|---|
| **Astra Readout panel** | A clean signal card: LONG, SHORT or WAIT, regime, scores, confluence, checks, the open trade with its live R multiple, and market context |
| **Position boxes** | A red risk box (entry to stop) and a green reward box (entry to target 2) with a dashed target 1 line, like TradingView's long/short tool |
| **Price tags** | ENTRY, STOP, T1 and T2 tags on the right of the open trade |
| **Setup labels** | ▲ LONG 81 / ▼ SHORT 77. Hover a label to see the factors and checks behind the score |
| **EMA ribbon** | EMA 20 and 50 with a green or red fill, and a glowing EMA 200 |
| **Structure** | Confirmed swing highs and lows as dots, BOS markers on breaks and CHoCH when structure flips |
| **Key levels** | Previous day high and low (PDH, PDL) and VWAP |
| **Optional** | Candles colored by score, background shaded by regime |

Switch **Panel mode** to Compact to keep only the signal, regime, scores, confluence and checks. Every value is also in TradingView's **Data Window**.

---

## How the scores work

Each score is out of 100, from six factors:

| Factor | Points | Long side gets points when |
|---|---|---|
| Trend | 20 | EMA 20 > 50 > 200 and close above EMA 20 |
| Momentum | 20 | RSI above 50 (not overbought), MACD histogram positive and rising |
| Strength | 15 | DI+ above DI- and ADX at or above 20 |
| Volume | 15 | Bullish candle on above-average volume |
| Structure | 15 | Higher highs and higher lows, close above the last swing high |
| Higher timeframe | 15 | 4h close above its 50 EMA |

The short score mirrors it. A **setup** fires when a score crosses 70 on a closed candle and the regime does not point the other way. While a trade is open, repeat signals in the same direction are ignored, so one move gives one signal. Full rules: [docs/SPECIFICATION.md](docs/SPECIFICATION.md).

---

## Settings

| Setting | Default | What it changes |
|---|---|---|
| Setup score threshold | 70 | Higher = fewer, stronger setups |
| Higher timeframe | 240 (4h) | Use D on a 4h chart, W on a daily chart |
| Block setups in HIGH_VOLATILITY | On | Skips setups during volatility spikes |
| Stop distance | 1.5 x ATR | Wider or tighter stops |
| Target 1 / Target 2 | 1.5R / 3R | Reward multiples |
| Move stop to breakeven at T1 | On | Risk-free after target 1 |
| Send JSON packet | Every bar close | Or only setups and trade updates, or off |
| Recent candles in packet | 5 | 1 to 8 |
| Show packet preview on chart | Off | Prints the live packet next to price, useful for checking your setup |
| Panel mode, position, text size | Full, top right, small | Where and how big the panel is |

---

## FAQ

**Does it repaint?**
No. Setups, trade tracking and packets use closed candles only. Higher-timeframe and daily values use only bars that have already closed. Swing points appear 5 bars after the pivot and never move.

**Which markets and timeframes?**
Any symbol on TradingView: crypto, stocks, forex, futures. Intraday timeframes (5m to 4h) get the most out of VWAP and previous-day levels.

**Can I use it on the free TradingView plan?**
Yes. The indicator, panel and Data Window all work. Sending packets to Astra needs webhook alerts, which need a paid plan.

**How many packets will I get?**
One per closed candle per chart. A 1h chart sends 24 a day. Switch "Send JSON packet" to "Setups and trade updates" to receive only the important ones.

**Does it place trades?**
No. It produces data and signals. Nothing in this repository places orders.

---

## Repository

```
tradingview-indicator-for-GPT-6.3-ASTRA/
├── gpt-6.3-astra-indicator.pine   the indicator (Pine Script v6)
├── AGENTS.md                      instructions Codex reads automatically
├── agent/ASTRA_PROMPT.md          system prompt for GPT-6.3 Astra
├── agent/astra-signal.schema.json output format for Astra's signal
├── docs/SPECIFICATION.md          every calculation and rule
├── docs/PACKET_SCHEMA.md          every field in the JSON packet
├── examples/webhook_receiver.py   receive packets locally (Python 3, no installs)
├── examples/astra_agent.py        send packets to GPT-6.3 Astra (OpenAI API)
├── examples/sample_packet.json    example packet
├── examples/sample_signal.json    example signal
└── LICENSE                        MIT
```

---

## Disclaimer

This project is for education and research. It is not financial advice. The indicator describes the chart using fixed rules; it does not predict the future. Signals from any AI model can be wrong. Test on paper first, size small, and never risk money you can't afford to lose. Not affiliated with OpenAI or TradingView.

## License

MIT. Use it, fork it, build on it.
