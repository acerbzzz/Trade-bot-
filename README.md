# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-22 22:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $48,590.10 | Waiting | Waiting | Entry signal | Waiting |
| ETH/USD | $1,565.00 | Waiting | Waiting | Entry signal | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 43 | $-17.33 | Yes | $-1.69 |
| reversion | 79 | $-1.51 | Yes | $+2.30 |
| breakout | 54 | $+2.02 | Yes | $+0.60 |
| momentum | 73 | $-18.96 | Yes | $-0.71 |
| relative_strength | 18 | $+4.36 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-1.31 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 29 | $-11.17 | Pending | — |
| grok_supertrend | 47 | $-5.14 | Yes | $-1.60 |
| grok_stochastic | 35 | $-0.06 | Yes | $+0.00 |
| grok_confluence | 46 | $-7.92 | Yes | $-2.42 |

Relative strength trial equity: $204.36. 50/50 BTC–ETH buy-and-hold liquidation value: $156.18.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-22 22:17 UTC** · Target interval: 1 minute.
Worker started: **2026-12-22 22:11 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/51167269019) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/cd4bcdf1d2d1ab75f520a90b65caacb8bbfdc8ec)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
