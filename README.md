# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-09 13:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $49,610.40 | Waiting | Waiting | Entry signal | Waiting |
| ETH/USD | $1,472.67 | Waiting | Waiting | Entry signal | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 25 | $-11.13 | Yes | $-1.49 |
| reversion | 48 | $-4.23 | Yes | $+0.32 |
| breakout | 33 | $-4.97 | Pending | — |
| momentum | 45 | $-12.69 | Yes | $-3.39 |
| relative_strength | 11 | $-0.84 | Yes | $+0.00 |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-2.35 |
| grok_pullback | 45 | $-19.23 | Pending | — |
| grok_squeeze | 19 | $-5.68 | Pending | — |
| grok_supertrend | 31 | $-1.95 | Yes | $-3.94 |
| grok_stochastic | 21 | $-5.53 | Yes | $-0.70 |
| grok_confluence | 29 | $+0.03 | Yes | $+0.00 |

Relative strength trial equity: $199.16. 50/50 BTC–ETH buy-and-hold liquidation value: $153.98.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-09 13:05 UTC** · Target interval: 1 minute.
Worker started: **2026-12-09 12:49 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/48305434830) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/353c727c8710b40fe8bfd8015f9e47a187688b86)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
