# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-11-29 08:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $183.70 | 0 | 56 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $58,773.20 | Waiting | Entry signal | Waiting | Waiting |
| ETH/USD | $1,625.45 | Waiting | Entry signal | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 14 | $-5.06 | Yes | $-0.81 |
| reversion | 29 | $-2.18 | Yes | $-0.56 |
| breakout | 21 | $-8.25 | Pending | — |
| momentum | 25 | $-10.08 | Yes | $+0.00 |
| relative_strength | 6 | $-3.72 | Pending | — |
| vwap_pullback | 47 | $-15.01 | Pending | — |
| failed_breakdown | 31 | $-11.48 | Yes | $+0.00 |
| grok_pullback | 27 | $-17.30 | Pending | — |
| grok_squeeze | 13 | $-9.87 | Pending | — |
| grok_supertrend | 17 | $+0.86 | Yes | $-1.31 |
| grok_stochastic | 12 | $-3.85 | Yes | $+0.00 |
| grok_confluence | 18 | $-2.17 | Yes | $-0.63 |

Relative strength trial equity: $196.28. 50/50 BTC–ETH buy-and-hold liquidation value: $176.70.

Validation leader: None profitable

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-11-29 08:44 UTC** · Target interval: 1 minute.
Worker started: **2026-11-29 08:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/46240544642) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/523b53f2e628d33faa5aba04e7cfc0c58ce929aa)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
