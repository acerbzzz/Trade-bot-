# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-19 00:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $46,178.10 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,542.14 | Waiting | Waiting | Entry signal | Entry signal |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 37 | $-9.11 | Yes | $+0.00 |
| reversion | 71 | $-4.38 | Yes | $-1.66 |
| breakout | 50 | $-2.00 | Yes | $-3.15 |
| momentum | 62 | $-15.37 | Yes | $-1.94 |
| relative_strength | 16 | $+2.11 | Yes | $-1.50 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-0.90 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 25 | $-8.24 | Pending | — |
| grok_supertrend | 42 | $-2.89 | Yes | $+0.00 |
| grok_stochastic | 29 | $-4.47 | Yes | $+0.66 |
| grok_confluence | 38 | $-6.10 | Yes | $-1.91 |

Relative strength trial equity: $203.97. 50/50 BTC–ETH buy-and-hold liquidation value: $153.12.

Validation leader: grok_stochastic

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-19 00:50 UTC** · Target interval: 1 minute.
Worker started: **2026-12-18 23:42 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/50412249031) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/519635f5ff62aed5648397fe18c66aaeab72500d)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
