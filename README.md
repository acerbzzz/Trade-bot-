# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-17 09:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $44,933.10 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,411.09 | Waiting | Waiting | Entry signal | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 35 | $-15.25 | Yes | $-2.70 |
| reversion | 68 | $-6.19 | Yes | $+0.09 |
| breakout | 43 | $+0.42 | Yes | $-2.51 |
| momentum | 57 | $-11.47 | Yes | $+0.59 |
| relative_strength | 15 | $+3.64 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 22 | $-6.05 | Pending | — |
| grok_supertrend | 41 | $-1.41 | Yes | $-4.13 |
| grok_stochastic | 26 | $-4.81 | Yes | $-1.78 |
| grok_confluence | 34 | $-1.80 | Yes | $-1.02 |

Relative strength trial equity: $203.64. 50/50 BTC–ETH buy-and-hold liquidation value: $144.17.

Validation leader: momentum

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-17 09:32 UTC** · Target interval: 1 minute.
Worker started: **2026-12-17 08:30 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/50010730091) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/e6a6b4861c2d9e475f6059d8cdd7eedff7726317)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
