# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-10 13:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $48,498.60 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,478.99 | Entry signal | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 26 | $-7.59 | Yes | $+3.75 |
| reversion | 51 | $-5.96 | Yes | $+2.46 |
| breakout | 35 | $-1.44 | Pending | — |
| momentum | 47 | $-9.47 | Yes | $+3.44 |
| relative_strength | 12 | $-2.33 | Yes | $-1.50 |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 46 | $-20.00 | Pending | — |
| grok_squeeze | 19 | $-5.68 | Pending | — |
| grok_supertrend | 31 | $-1.95 | Yes | $+3.74 |
| grok_stochastic | 22 | $-3.13 | Yes | $+2.46 |
| grok_confluence | 29 | $+0.03 | Yes | $+3.74 |

Relative strength trial equity: $197.67. 50/50 BTC–ETH buy-and-hold liquidation value: $153.23.

Validation leader: trend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-10 13:39 UTC** · Target interval: 1 minute.
Worker started: **2026-12-10 13:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/48551532861) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/22d3e6f6b6942df57f703a5bed74c187ede70fb6)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
