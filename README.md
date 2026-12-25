# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-25 08:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $49,841.30 | Waiting | Waiting | Waiting | Entry signal |
| ETH/USD | $1,588.07 | Waiting | Waiting | Entry signal | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 43 | $-17.33 | Yes | $+0.00 |
| reversion | 82 | $-0.63 | Yes | $-0.13 |
| breakout | 61 | $-0.47 | Yes | $+0.62 |
| momentum | 75 | $-19.05 | Yes | $+0.98 |
| relative_strength | 19 | $+2.83 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 33 | $-10.61 | Pending | — |
| grok_supertrend | 48 | $-1.49 | Yes | $+3.58 |
| grok_stochastic | 38 | $+0.34 | Yes | $-0.43 |
| grok_confluence | 50 | $-6.91 | Yes | $+1.60 |

Relative strength trial equity: $204.23. 50/50 BTC–ETH buy-and-hold liquidation value: $160.73.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-25 08:46 UTC** · Target interval: 1 minute.
Worker started: **2026-12-25 08:41 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/51757029422) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/78a72d9aa2c881cec337453aa4a2c1cb377f8d7e)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
