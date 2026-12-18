# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-18 11:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $44,576.50 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,439.30 | Waiting | Waiting | Entry signal | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 36 | $-12.62 | Yes | $+0.00 |
| reversion | 70 | $-7.80 | Yes | $-1.66 |
| breakout | 46 | $+1.86 | Yes | $-3.15 |
| momentum | 60 | $-13.30 | Yes | $-1.94 |
| relative_strength | 16 | $+2.11 | Yes | $-1.50 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-0.90 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 24 | $-7.12 | Pending | — |
| grok_supertrend | 41 | $-1.41 | Yes | $+0.00 |
| grok_stochastic | 29 | $-4.47 | Yes | $+0.66 |
| grok_confluence | 36 | $-3.70 | Yes | $-1.91 |

Relative strength trial equity: $202.11. 50/50 BTC–ETH buy-and-hold liquidation value: $145.15.

Validation leader: grok_stochastic

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-18 11:12 UTC** · Target interval: 1 minute.
Worker started: **2026-12-18 10:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/50271643547) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/99041e28ab57b41ffd8cd3a7627266d9ba93d867)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
