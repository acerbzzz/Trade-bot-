# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-11-29 09:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $182.87 | 1 | 56 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $58,555.80 | Waiting | In position | Waiting | Waiting |
| ETH/USD | $1,618.90 | Waiting | Waiting | Waiting | Waiting |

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

Relative strength trial equity: $196.28. 50/50 BTC–ETH buy-and-hold liquidation value: $176.02.

Validation leader: None profitable

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-11-29 09:51 UTC** · Target interval: 1 minute.
Worker started: **2026-11-29 09:30 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/46247727217) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/cd5c15f5a7ea9a6e40d58e8dfd4ddc2856d4f814)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
