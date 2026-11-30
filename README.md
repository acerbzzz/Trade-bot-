# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-11-30 00:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 58 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $59,994.60 | Waiting | Waiting | Waiting | Entry signal |
| ETH/USD | $1,657.28 | Waiting | Waiting | Waiting | Entry signal |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 15 | $-6.51 | Yes | $-0.81 |
| reversion | 30 | $-3.49 | Yes | $-0.56 |
| breakout | 22 | $-7.31 | Pending | — |
| momentum | 26 | $-11.00 | Yes | $+0.00 |
| relative_strength | 6 | $-3.72 | Pending | — |
| vwap_pullback | 47 | $-15.01 | Pending | — |
| failed_breakdown | 33 | $-9.29 | Yes | $+0.00 |
| grok_pullback | 28 | $-17.18 | Pending | — |
| grok_squeeze | 13 | $-9.87 | Pending | — |
| grok_supertrend | 18 | $+4.61 | Yes | $-1.31 |
| grok_stochastic | 12 | $-3.85 | Yes | $+0.00 |
| grok_confluence | 19 | $-1.20 | Yes | $-0.63 |

Relative strength trial equity: $196.27. 50/50 BTC–ETH buy-and-hold liquidation value: $180.27.

Validation leader: None profitable

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-11-30 00:26 UTC** · Target interval: 1 minute.
Worker started: **2026-11-29 23:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/46320877523) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/d224f72c3a44eb8a25052d1fca7e8c735d71f823)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
