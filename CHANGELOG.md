# Changelog

## 1.1.0 · 2026-12-13

- **Cleaner chart.** The visuals now follow the AI Agent Lens style: EMA ribbon, key levels, swing dots with small BOS / CHoCH markers, `▲ LONG` / `▼ SHORT` labels, position boxes and a compact two-column Astra Readout panel. The glow band, top tape, break lines, two-line setup labels, result labels and the large dashboard are gone.
- **New name and schema.** The indicator is now "GPT-6.3 Astra Indicator" and packets use `gpt-6.3-astra/v1`. The `built_for` field was removed; every other packet field is unchanged.
- **README.** Shorter, with a single figure.

## 1.0.0 · 2026-12-13

First release: Pine Script v6 indicator that sends one JSON packet per closed candle to GPT-6.3 Astra, with six-factor scores, seven checks, a risk map and an on-chart record; `AGENTS.md`, the Astra system prompt and the `astra-signal/v1` reply schema; a webhook receiver and a Responses API client; docs and tests.
