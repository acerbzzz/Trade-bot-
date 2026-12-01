# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-01 15:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.24 | 0 | 62 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $61,035.20 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,706.90 | Entry signal | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 17 | $-3.82 | Yes | $+3.25 |
| reversion | 32 | $-1.78 | Yes | $+1.75 |
| breakout | 23 | $-3.70 | Pending | — |
| momentum | 29 | $-9.54 | Yes | $+1.62 |
| relative_strength | 8 | $-1.53 | Pending | — |
| vwap_pullback | 49 | $-15.45 | Pending | — |
| failed_breakdown | 38 | $-8.53 | Yes | $+0.79 |
| grok_pullback | 31 | $-14.99 | Pending | — |
| grok_squeeze | 14 | $-9.66 | Pending | — |
| grok_supertrend | 20 | $+7.33 | Yes | $+3.74 |
| grok_stochastic | 13 | $-4.39 | Yes | $-0.56 |
| grok_confluence | 21 | $+1.83 | Yes | $+1.62 |

Relative strength trial equity: $198.47. 50/50 BTC–ETH buy-and-hold liquidation value: $184.52.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-01 15:07 UTC** · Target interval: 1 minute.
Worker started: **2026-12-01 14:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/46662490844) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/dd8bd440ea16c3b0f99bf3684c01bace63ad9a19)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
