# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-11-30 22:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 1 | 60 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $58,910.20 | Entry signal | Waiting | Waiting | Waiting |
| ETH/USD | $1,651.57 | Waiting | Waiting | In position | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 16 | $-7.43 | Yes | $-1.84 |
| reversion | 32 | $-1.78 | Yes | $-1.33 |
| breakout | 22 | $-7.31 | Pending | — |
| momentum | 27 | $-11.58 | Yes | $-1.58 |
| relative_strength | 7 | $-5.19 | Pending | — |
| vwap_pullback | 48 | $-15.38 | Pending | — |
| failed_breakdown | 37 | $-12.06 | Yes | $+2.32 |
| grok_pullback | 29 | $-17.93 | Pending | — |
| grok_squeeze | 13 | $-9.87 | Pending | — |
| grok_supertrend | 19 | $+3.53 | Yes | $+2.88 |
| grok_stochastic | 13 | $-4.39 | Yes | $+0.00 |
| grok_confluence | 20 | $-1.88 | Yes | $-0.82 |

Relative strength trial equity: $194.81. 50/50 BTC–ETH buy-and-hold liquidation value: $178.18.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-11-30 22:45 UTC** · Target interval: 1 minute.
Worker started: **2026-11-30 21:30 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/46517450940) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/84830ffb6f3f6da4e81f260562dff7f98403f0fa)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
