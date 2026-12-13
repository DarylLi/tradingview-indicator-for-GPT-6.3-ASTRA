<p align="center">
  <img src="docs/images/hero.png" alt="GPT-6.3 Astra Candle Codec: a TradingView indicator that encodes every closed candle as JSON for GPT-6.3 Astra" width="100%">
</p>

<p align="center">
  <a href="https://github.com/roan-maverick/tradingview-indicator-for-GPT-6.3-ASTRA/actions/workflows/tests.yml"><img src="https://github.com/roan-maverick/tradingview-indicator-for-GPT-6.3-ASTRA/actions/workflows/tests.yml/badge.svg" alt="tests"></a>
  <img src="https://img.shields.io/badge/Pine%20Script-v6-00E5FF?style=flat-square" alt="Pine Script v6">
  <img src="https://img.shields.io/badge/built%20for-GPT--6.3%20Astra-A855F7?style=flat-square" alt="built for GPT-6.3 Astra">
  <img src="https://img.shields.io/badge/packet-astra--codec%2Fv1-536DFE?style=flat-square" alt="packet astra-codec/v1">
  <img src="https://img.shields.io/badge/repainting-none-00C27A?style=flat-square" alt="no repainting">
  <img src="https://img.shields.io/badge/license-MIT-6B7280?style=flat-square" alt="MIT license">
</p>

<h3 align="center">A free TradingView indicator that turns every candle into data GPT-6.3 Astra understands.</h3>
<p align="center">People read a chart as candles. A language model reads text. The Candle Codec translates one into the other,<br>so GPT-6.3 Astra can read your chart candle by candle and make the call.</p>

<p align="center">
  <a href="#-quick-start">Quick start</a> ·
  <a href="#-what-astra-receives-on-every-candle">What Astra receives</a> ·
  <a href="#-connect-gpt-63-astra">Connect Astra</a> ·
  <a href="#-what-you-see-on-the-chart">On the chart</a> ·
  <a href="#-how-the-scores-work">Scores</a> ·
  <a href="#-faq">FAQ</a>
</p>

---

## ✦ The idea in 20 seconds

1. **You see candles.** Green, red, wicks, patterns.
2. **GPT-6.3 Astra can't see candles.** It reads text, and it reads JSON best.
3. **The Candle Codec translates.** The moment a candle closes, the indicator encodes it (and the candles before it, and everything around it) into one clean JSON packet.
4. **Astra reads the packet and makes the call:** `LONG`, `SHORT`, `WAIT`, `SKIP` or `MANAGE`, with entry, stop, targets, size, and the reason it could be wrong.

<p align="center">
  <img src="docs/images/candle-to-json.png" alt="One bullish engulfing candle on the left, the JSON packet GPT-6.3 Astra receives on the right" width="100%">
</p>

No screenshots, no guessing colors from an image. Every number Astra needs is in the packet as a number, an enum or a yes/no.

---

## ✦ What Astra receives on every candle

One JSON packet (`astra-codec/v1`, about 3,100 characters) per closed candle, built from nine layers:

| # | Layer | What's inside |
|---|---|---|
| 1 | **Candle** | Open, high, low, close, volume, body and wicks as % of range, range in ATR, where it closed in its range, gap, pattern (engulfing, hammer, doji, inside bar and more) |
| 2 | **Sequence** | The last 5 candles (up to 8) in the same format, plus a direction tape like `"UUUDU"`, higher closes and net move in ATR |
| 3 | **Brief** | One plain-English sentence the indicator writes about the candle: *"Bullish engulfing candle, 1.38x ATR range, closed in the top quarter of its range…"* |
| 4 | **Context** | Regime (`TREND_UP`, `TREND_DOWN`, `RANGE`, `COMPRESSION`, `HIGH_VOLATILITY`), EMA 20/50/200 stack and slope, stretch from the fast EMA, 4h bias, RSI, MACD, ADX, DI, ATR, ATR percentile, relative volume |
| 5 | **Structure** | Last swing high and low, structure bias, break of structure (`BREAK_UP` / `BREAK_DOWN`) and change of character |
| 6 | **Levels** | Previous day high and low, VWAP, nearest support and resistance, and the room to each in ATR |
| 7 | **Scores** | Long and short confluence from 0 to 100, the leading side, the edge, and the six factors behind each score |
| 8 | **Checks** | Seven yes/no answers for the leading side: trend, higher timeframe, momentum, volume, structure, not overextended, room to target 1 |
| 9 | **Risk map** | Entry, ATR stop, T1 and T2, live trade status, open R, and this chart's own record in R |

Every field: [docs/PACKET_SCHEMA.md](docs/PACKET_SCHEMA.md) · Full example: [examples/sample_packet.json](examples/sample_packet.json) · Every formula: [docs/SPECIFICATION.md](docs/SPECIFICATION.md)

---

## ✦ How it works

<p align="center">
  <img src="docs/images/pipeline.png" alt="TradingView indicator, webhook, GPT-6.3 Astra, your signal" width="100%">
</p>

1. **The indicator** runs on your TradingView chart and encodes each candle the moment it closes.
2. **One alert** sends the packet to your webhook receiver, which saves it to disk.
3. **GPT-6.3 Astra** reads it with the prompt in [agent/ASTRA_PROMPT.md](agent/ASTRA_PROMPT.md) and answers in the strict [`astra-signal/v1`](agent/astra-signal.schema.json) format.
4. **You** get one clear call you can check, and you decide.

---

## ⚡ Quick start

### Step 1. Add the indicator to TradingView (1 minute)

1. Open [`gpt-6.3-astra-indicator.pine`](gpt-6.3-astra-indicator.pine) and copy all of it.
2. In TradingView, open the **Pine Editor** at the bottom of the chart.
3. Press **Ctrl + A** (Cmd + A on Mac) and **delete the default code first**. A script holds only one `indicator()` line, so pasting under the template gives *"Scripts must contain one declaration statement"*.
4. Paste, click **Save**, then **Add to chart**.

You'll see the Astra field around price, the slow EMA orbit, swing points with BOS and CHoCH, the codec tape along the top, `✦ ASTRA LONG` / `✦ ASTRA SHORT` setups with risk boxes, and the dashboard on the right.

### Step 2. Create one alert (1 minute)

1. Open the alert dialog (clock icon, or `Alt + A`).
2. **Condition:** `GPT-6.3 Astra · Candle Codec` → `Any alert() function call`.
3. **Notifications:** tick **Webhook URL** and paste your receiver's URL (Step 3).
4. Leave the message box as it is. The indicator writes the JSON itself.
5. Click **Create**.

One alert covers one chart (one symbol on one timeframe). Repeat it for every chart you want Astra to watch.

> Webhook alerts need a paid TradingView plan with two-factor authentication on. Alerts on some plans expire after a while, so recreate them when they do.

### Step 3. Start the receiver

```bash
git clone https://github.com/roan-maverick/tradingview-indicator-for-GPT-6.3-ASTRA
cd tradingview-indicator-for-GPT-6.3-ASTRA

# 1. Receive packets (Python 3, no installs)
python3 examples/webhook_receiver.py --port 8080 --token YOUR_SECRET

# 2. In a second terminal, give it a public HTTPS address
cloudflared tunnel --url http://localhost:8080
```

Your webhook URL for Step 2 is `https://<your-tunnel-address>/webhook?token=YOUR_SECRET`.

Every packet lands in `packets/latest.json`, `packets/latest/<SYMBOL>_<TF>.json` and `packets/history.jsonl`.

---

## 🤖 Connect GPT-6.3 Astra

Pick one.

### Option A: Codex with GPT-6.3 Astra (recommended)

This repository ships an [`AGENTS.md`](AGENTS.md), so Codex already knows where the packets are, which prompt to use and that it must never place orders. In the repository folder:

```bash
codex -m gpt-6.3-astra
```

Then ask:

```
Read packets/latest.json and give me the signal for this candle.
```

More things to ask:

```
Read every file in packets/latest/ and rank the charts by setup quality.

Combine the BTC 4h and 1h packets: the 4h sets direction, the 1h sets timing.

Read the last 50 lines of packets/history.jsonl for ETH and walk me through
how momentum and structure changed this session.

Read every packet with "closed_now": true this week and tell me which
check fails most often before my losing trades.
```

GPT-6.3 Astra in Codex also has a **persistent mode** for long, uninterrupted tasks. Give it a deadline and ask it to watch `packets/history.jsonl` and answer each new `LONG_SETUP`, `SHORT_SETUP` and `TRADE_UPDATE` until the session closes.

### Option B: Responses API, fully automatic

[`examples/astra_agent.py`](examples/astra_agent.py) sends each packet to `gpt-6.3-astra` with the system prompt and the strict output schema, and saves every reply to `signals/latest.json` and `signals/history.jsonl`. Standard library only.

```bash
export OPENAI_API_KEY=sk-...

# answer every new setup and trade update as it arrives
python3 examples/astra_agent.py --watch --events-only

# or one packet, or a dry run that prints the request without calling the API
python3 examples/astra_agent.py --packet packets/latest.json
python3 examples/astra_agent.py --packet examples/sample_packet.json --dry-run
```

Optional: `--effort high` sends a reasoning effort, `--model` (or `ASTRA_MODEL`) switches models.

### Option C: ChatGPT

Create a Project, paste the block from [agent/ASTRA_PROMPT.md](agent/ASTRA_PROMPT.md) as its instructions, choose GPT-6.3 Astra, and paste a packet from the TradingView alert log. Good for testing before you automate.

### Option D: No-code (n8n, Make, Zapier)

1. A **Webhook** trigger; paste its URL into the TradingView alert.
2. An **OpenAI** step with model `gpt-6.3-astra`: the prompt block as instructions, the webhook body as input.
3. Send the reply to Telegram, Discord, Slack or email.

### Option E: Your own bot

Point the webhook at your server. Check that `schema` is `astra-codec/v1`, then use the fields directly or hand the packet to the model with the prompt.

---

## ✦ What a signal looks like

GPT-6.3 Astra's reply for [the sample packet](examples/sample_packet.json) ([full file](examples/sample_signal.json)):

```json
{
  "schema": "astra-signal/v1",
  "decision": "LONG",
  "confidence": 71,
  "entry": 104602.7,
  "stop": 103684.1,
  "target_1": 105980.6,
  "target_2": 107358.5,
  "position_size_units": 0.108,
  "candle_read": "A bullish engulfing candle with an 81% body closed at 90% of its range, 1.38x ATR, and finished above the 104420.0 swing high.",
  "concerns": [
    "Relative volume is 0.94x: the breakout candle came on below-average volume",
    "Target 2 at 107358.5 sits above the 106420.0 previous day high, which may cap the move"
  ],
  "invalidation": "A 1h close back below 104420.0 (the broken swing high) or a touch of the 103684.1 stop",
  "why_this_could_fail": "Low volume breakouts often get retested."
}
```

The example files are illustrative, not live market data or a real trade.

---

## 🖥 What you see on the chart

| Element | What it shows |
|---|---|
| **Dashboard** | ① Candle → data · ② Context · ③ Astra score with six factor meters · Signal · ④ Risk map · On-chart record |
| **Astra field** | A glowing band around the fast EMA: cyan above, violet below, its core lit in the color of the leading side |
| **Orbit** | The 200 EMA with a soft glow |
| **Codec tape** | A square along the top for every closed candle that became a packet. Green or red for the leading side, brighter when the edge is bigger |
| **Structure** | Glowing swing highs and lows, dashed `BOS ▲ / ▼` lines, and `CHoCH` in cyan when the structure flips |
| **Setups** | A neon box around the signal candle and a `✦ ASTRA LONG 89 · 6/7 checks · 5/6 aligned` label. Hover it for the factor breakdown |
| **Risk map** | Red risk box, green reward box, dotted T1 line, `🛡 T1 · STOP TO BREAKEVEN`, and the result in R when the trade closes |
| **Price tags** | ENTRY, STOP, T1 and T2 to the right of the open trade, PDH and PDL |
| **Packet beacon** | Next to price: the leading side, score, checks, the packet's size and schema |
| **Optional** | EMA ribbon, candles colored by score, background shaded by regime, full packet preview on the chart |

### The dashboard

| Section | Rows |
|---|---|
| Header | ✦ GPT-6.3 ASTRA · CANDLE CODEC, market, timeframe, packet status |
| ① Candle → data | Pattern, body and wicks, close-in-range meter, range in ATR, volume meter, the ▲▼ tape |
| ② Context | Regime (solid color cell), trend, higher timeframe, momentum, strength, structure, resistance and support with room in ATR, ATR percentile. ✔ ◐ ✕ lights show what agrees with the leading side |
| ③ Astra score | Long and short meters, six factor meters, confluence, checks |
| Signal | `▲ LONG ACTIVE`, `◇ LONG BUILDING 62/70`, `⚠ STAND ASIDE · HIGH VOL` or `○ WAIT · NO EDGE`, plus the next step and the weakest factor |
| ④ Risk map | Entry, stop (or breakeven), targets, open P&L meter in R |
| On-chart record | Trades, win rate, net R, average R, profit factor |

Switch **Mode** to Compact for the essentials only. Every value is also in TradingView's **Data Window**.

---

## 🧮 How the scores work

Each score is out of 100, from six factors:

| Factor | Points | Long side scores when |
|---|---|---|
| Trend | 20 | EMA 20 > 50 > 200 and close above EMA 20 |
| Momentum | 20 | RSI above 50 (not overbought), MACD histogram positive and rising |
| Strength | 15 | DI+ above DI− and ADX at or above 20 |
| Volume | 15 | Bullish candle on above-average volume (full points at 1.5x) |
| Structure | 15 | Higher highs and higher lows, close above the last swing high |
| Higher timeframe | 15 | 4h close above its 50 EMA |

The short score mirrors it. A **setup** fires when a score crosses 70 on a closed candle and the regime doesn't point the other way (and isn't `HIGH_VOLATILITY`). One move gives one setup: repeats in the same direction are ignored while a trade is open.

The seven **checks** are there so Astra spends its reasoning on judgment, not arithmetic:

| Check | Passes when |
|---|---|
| `trend_aligned` | Trend factor ≥ 14 of 20 |
| `htf_aligned` | The 4h bias points the same way |
| `momentum_confirms` | Momentum factor ≥ 14 of 20 |
| `volume_confirms` | Relative volume ≥ 1.0 on a candle in that direction |
| `structure_confirms` | Structure factor ≥ 11 of 15 |
| `not_overextended` | Price within 2 ATR of the fast EMA |
| `room_to_target_1` | No support or resistance before target 1 |

Risk map: stop 1.5 × ATR, T1 at 1.5R (stop moves to breakeven), T2 at 3R. The on-chart record banks 50% at T1, so a full winner is +2.25R and a stop after T1 is +0.75R. Full rules: [docs/SPECIFICATION.md](docs/SPECIFICATION.md).

---

## ⚙ Settings

| Setting | Default | What it changes |
|---|---|---|
| Setup score threshold | 70 | Higher = fewer, stronger setups |
| Higher timeframe | 240 (4h) | Use D on a 4h chart, W on a daily chart |
| Block setups in HIGH_VOLATILITY | On | Skips setups during volatility spikes |
| Overextended beyond | 2.0 × ATR | When the `not_overextended` check fails |
| Stop distance | 1.5 × ATR | Wider or tighter stops |
| Target 1 / Target 2 | 1.5R / 3R | Reward multiples |
| Move stop to breakeven at T1 | On | Risk-free after T1 |
| Send JSON packet | Every bar close | Or only setups and trade updates, or off |
| Recent candles in packet | 5 | 1 to 8 |
| Packet tag | empty | Copied into every packet, for routing charts |
| Show packet beacon / preview | On / Off | The packet summary or the full JSON next to price |
| Visuals | Field, orbit, tape, structure, setups, risk map on | Each one can be switched off |
| Dashboard | Full, top right, small | Full or Compact, six positions, three text sizes |

---

## ❓ FAQ

**Does it repaint?**
No. Setups, trade tracking, the record and packets use closed candles only. Daily and 4h values come from candles that already closed. Swing points appear 5 bars after the pivot and never move.

**Which markets and timeframes?**
Anything on TradingView: crypto, stocks, forex, futures, gold, indices. 5m to 4h charts get the most from VWAP and the previous-day levels. Symbols without volume send `null` volume fields.

**Can I use it on the free TradingView plan?**
Yes: the indicator, dashboard and Data Window work on every plan. Sending packets to Astra needs webhook alerts, which need a paid plan.

**How many packets will I get?**
One per closed candle per chart: a 1h chart sends 24 a day. Set **Send JSON packet** to *Setups and trade updates* to receive only the important ones, or use `--events-only` in the agent script.

**Does it work with other models?**
Yes. The packet is plain JSON and the prompt works with any capable model. It is written and tuned for GPT-6.3 Astra.

**Does it place trades?**
No. It produces data and signals. Nothing in this repository places, changes or cancels orders, and `AGENTS.md` tells Codex never to.

**Is this an OpenAI or TradingView product?**
No. It is an independent open-source project that works with both.

---

## 📁 Repository

```
tradingview-indicator-for-GPT-6.3-ASTRA/
├── gpt-6.3-astra-indicator.pine   the indicator (Pine Script v6)
├── AGENTS.md                      instructions Codex reads automatically
├── agent/
│   ├── ASTRA_PROMPT.md            system prompt for GPT-6.3 Astra
│   └── astra-signal.schema.json   strict output schema (astra-signal/v1)
├── docs/
│   ├── SPECIFICATION.md           every calculation and rule
│   ├── PACKET_SCHEMA.md           every field in the packet (astra-codec/v1)
│   └── images/                    README images
├── examples/
│   ├── webhook_receiver.py        receive packets (Python 3, no installs)
│   ├── astra_agent.py             send packets to GPT-6.3 Astra (Responses API)
│   ├── sample_packet.json         example packet
│   └── sample_signal.json         example signal
├── tests/test_repository.py       22 tests that keep code, docs and examples in sync
├── CONTRIBUTING.md · SECURITY.md · CHANGELOG.md
└── LICENSE                        MIT
```

Run the tests: `python3 -m unittest discover -s tests -v` (standard library only).

---

## 🤝 Contributing

Issues and pull requests are welcome: new packet fields, sharper checks, cleaner visuals, agent workflows. Read [CONTRIBUTING.md](CONTRIBUTING.md) first. Security reports go through [SECURITY.md](SECURITY.md).

## ⚠️ Disclaimer

This project is for education and research. It is not financial advice. The indicator describes the chart with fixed rules; it does not predict the future, and no model, GPT-6.3 Astra included, makes every call right. Test on paper first, size small, and never risk money you can't afford to lose. Not affiliated with OpenAI or TradingView.

## License

[MIT](LICENSE). Use it, fork it, build on it.
