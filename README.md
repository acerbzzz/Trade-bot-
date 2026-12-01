# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-01 17:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 63 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $60,608.60 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,685.77 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 19 | $-5.89 | Yes | $+3.25 |
| reversion | 32 | $-1.78 | Yes | $+1.75 |
| breakout | 23 | $-3.70 | Pending | — |
| momentum | 29 | $-9.54 | Yes | $+1.62 |
| relative_strength | 8 | $-1.53 | Pending | — |
| vwap_pullback | 50 | $-16.21 | Pending | — |
| failed_breakdown | 38 | $-8.53 | Yes | $+0.79 |
| grok_pullback | 32 | $-15.75 | Pending | — |
| grok_squeeze | 14 | $-9.66 | Pending | — |
| grok_supertrend | 20 | $+7.33 | Yes | $+3.74 |
| grok_stochastic | 13 | $-4.39 | Yes | $-0.56 |
| grok_confluence | 22 | $+1.00 | Yes | $+1.62 |

Relative strength trial equity: $198.47. 50/50 BTC–ETH buy-and-hold liquidation value: $182.73.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-01 17:38 UTC** · Target interval: 1 minute.
Worker started: **2026-12-01 17:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/46698008139) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/3c81c5c398201a323424006eacbb09906b8068d2)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
