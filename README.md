# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-01 22:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 63 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $59,631.70 | Waiting | Entry signal | Waiting | Waiting |
| ETH/USD | $1,650.85 | Waiting | Entry signal | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 19 | $-5.89 | Yes | $+3.25 |
| reversion | 32 | $-1.78 | Yes | $+1.75 |
| breakout | 23 | $-3.70 | Pending | — |
| momentum | 29 | $-9.54 | Yes | $+1.62 |
| relative_strength | 8 | $-1.53 | Pending | — |
| vwap_pullback | 51 | $-16.51 | Pending | — |
| failed_breakdown | 38 | $-8.53 | Yes | $+0.79 |
| grok_pullback | 32 | $-15.75 | Pending | — |
| grok_squeeze | 14 | $-9.66 | Pending | — |
| grok_supertrend | 20 | $+7.33 | Yes | $+3.74 |
| grok_stochastic | 13 | $-4.39 | Yes | $-0.56 |
| grok_confluence | 22 | $+1.00 | Yes | $+1.62 |

Relative strength trial equity: $198.47. 50/50 BTC–ETH buy-and-hold liquidation value: $181.65.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-01 22:46 UTC** · Target interval: 1 minute.
Worker started: **2026-12-01 21:30 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/46749601291) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/192f49f38e8beabcd5a3c9f5aa1546fbfb0b3ee5)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
