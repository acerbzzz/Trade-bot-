# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-11 10:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $46,736.70 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,455.02 | Entry signal | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 27 | $-9.03 | Yes | $-1.50 |
| reversion | 52 | $-5.21 | Yes | $+0.77 |
| breakout | 35 | $-1.44 | Pending | — |
| momentum | 48 | $-10.38 | Yes | $-0.95 |
| relative_strength | 12 | $-2.33 | Yes | $+0.00 |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-2.88 |
| grok_pullback | 46 | $-20.00 | Pending | — |
| grok_squeeze | 19 | $-5.68 | Pending | — |
| grok_supertrend | 32 | $-3.43 | Yes | $-1.50 |
| grok_stochastic | 22 | $-3.13 | Yes | $+0.00 |
| grok_confluence | 29 | $+0.03 | Yes | $+0.00 |

Relative strength trial equity: $197.67. 50/50 BTC–ETH buy-and-hold liquidation value: $149.27.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-11 10:34 UTC** · Target interval: 1 minute.
Worker started: **2026-12-11 10:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/48759483758) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/befc816e3d47b241475160da8dc7f609ba899a1e)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
