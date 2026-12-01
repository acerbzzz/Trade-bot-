# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-01 09:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.24 | 0 | 61 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $60,919.70 | Waiting | Waiting | Waiting | Entry signal |
| ETH/USD | $1,703.85 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 17 | $-3.82 | Yes | $+3.25 |
| reversion | 32 | $-1.78 | Yes | $+1.75 |
| breakout | 23 | $-3.70 | Pending | — |
| momentum | 28 | $-9.91 | Yes | $+1.62 |
| relative_strength | 8 | $-1.53 | Pending | — |
| vwap_pullback | 49 | $-15.45 | Pending | — |
| failed_breakdown | 38 | $-8.53 | Yes | $+0.79 |
| grok_pullback | 30 | $-14.53 | Pending | — |
| grok_squeeze | 13 | $-9.87 | Pending | — |
| grok_supertrend | 20 | $+7.33 | Yes | $+3.74 |
| grok_stochastic | 13 | $-4.39 | Yes | $-0.56 |
| grok_confluence | 20 | $-1.88 | Yes | $+1.62 |

Relative strength trial equity: $198.47. 50/50 BTC–ETH buy-and-hold liquidation value: $184.18.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-01 09:44 UTC** · Target interval: 1 minute.
Worker started: **2026-12-01 09:30 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/46617131317) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/464445760d60a7b54b0bb26e1be4f358c192bcb0)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
