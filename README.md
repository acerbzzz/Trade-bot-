# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-22 06:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $44,761.00 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,458.79 | Waiting | Entry signal | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 42 | $-16.15 | Yes | $-4.46 |
| reversion | 78 | $-2.46 | Yes | $+0.56 |
| breakout | 53 | $-1.69 | Yes | $-1.50 |
| momentum | 70 | $-18.84 | Yes | $-0.16 |
| relative_strength | 18 | $+4.36 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-4.71 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 29 | $-11.17 | Pending | — |
| grok_supertrend | 45 | $-7.28 | Yes | $-1.50 |
| grok_stochastic | 35 | $-0.06 | Yes | $+0.00 |
| grok_confluence | 44 | $-10.58 | Yes | $-1.50 |

Relative strength trial equity: $204.36. 50/50 BTC–ETH buy-and-hold liquidation value: $146.93.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-22 06:10 UTC** · Target interval: 1 minute.
Worker started: **2026-12-22 05:41 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/50983227028) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/1aae79c1160c8cb76c6bac65b62d1eedffca8e71)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
