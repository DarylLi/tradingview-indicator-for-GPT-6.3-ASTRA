# Changelog

## 1.0.0 · 2026-12-13

First release.

- **Indicator** `gpt-6.3-astra-indicator.pine` (Pine Script v6, overlay, no repainting)
  - One JSON packet per closed candle, schema `astra-codec/v1`, sent through a single TradingView alert
  - Candle anatomy, direction tape, last 1 to 8 candles, and a plain-English `brief`
  - Five regimes, including `COMPRESSION`
  - Six-factor long and short scores (trend, momentum, strength, volume, structure, higher timeframe)
  - Seven yes/no `checks` for the leading side, nearest support and resistance with room in ATR
  - BOS and CHoCH detection on confirmed swings
  - Risk map with breakeven at T1 and an on-chart record in R
  - Neon visual layer: Astra field, slow EMA orbit, codec tape, setup glow, risk boxes, packet beacon, dashboard
- **Agent**: `AGENTS.md` for Codex, `agent/ASTRA_PROMPT.md`, strict reply schema `astra-signal/v1`
- **Examples**: webhook receiver and a Responses API client for GPT-6.3 Astra (standard library only)
- **Docs**: full specification and packet schema
- **Tests**: 22 standard-library tests and CI on Python 3.10 and 3.12
