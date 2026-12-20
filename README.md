# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-20 01:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $46,939.60 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,562.44 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 38 | $-10.54 | Yes | $+3.75 |
| reversion | 72 | $-3.58 | Yes | $+3.56 |
| breakout | 51 | $-0.79 | Yes | $-2.63 |
| momentum | 68 | $-18.65 | Yes | $-3.15 |
| relative_strength | 17 | $+5.90 | Yes | $+3.75 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-0.26 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 27 | $-8.31 | Pending | — |
| grok_supertrend | 43 | $-4.37 | Yes | $-1.50 |
| grok_stochastic | 35 | $-0.06 | Yes | $+5.26 |
| grok_confluence | 41 | $-6.91 | Yes | $-1.24 |

Relative strength trial equity: $205.83. 50/50 BTC–ETH buy-and-hold liquidation value: $155.47.

Validation leader: grok_stochastic

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-20 01:08 UTC** · Target interval: 1 minute.
Worker started: **2026-12-19 23:41 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/50548690206) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/e2dbf1779e49c47e774ad4ecb6f728a0200238a7)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
