# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-01 00:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.23 | 1 | 60 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $59,371.00 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,657.55 | Waiting | Waiting | In position | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 16 | $-7.43 | Yes | $-1.84 |
| reversion | 32 | $-1.78 | Yes | $-1.33 |
| breakout | 22 | $-7.31 | Pending | — |
| momentum | 27 | $-11.58 | Yes | $-1.58 |
| relative_strength | 7 | $-5.19 | Pending | — |
| vwap_pullback | 49 | $-15.45 | Pending | — |
| failed_breakdown | 38 | $-8.53 | Yes | $+2.32 |
| grok_pullback | 29 | $-17.93 | Pending | — |
| grok_squeeze | 13 | $-9.87 | Pending | — |
| grok_supertrend | 19 | $+3.53 | Yes | $+2.88 |
| grok_stochastic | 13 | $-4.39 | Yes | $+0.00 |
| grok_confluence | 20 | $-1.88 | Yes | $-0.82 |

Relative strength trial equity: $194.25. 50/50 BTC–ETH buy-and-hold liquidation value: $179.34.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-01 00:56 UTC** · Target interval: 1 minute.
Worker started: **2026-12-01 00:30 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/46545765801) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/17595697a294a85cb22c90db4d73bc99c6d2d146)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
