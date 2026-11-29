# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-11-29 04:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $184.55 | 0 | 55 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $59,245.50 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,641.98 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 14 | $-5.06 | Yes | $-0.81 |
| reversion | 29 | $-2.18 | Yes | $-0.56 |
| breakout | 20 | $-7.37 | Pending | — |
| momentum | 25 | $-10.08 | Yes | $+0.00 |
| relative_strength | 6 | $-3.72 | Pending | — |
| vwap_pullback | 46 | $-14.94 | Pending | — |
| failed_breakdown | 31 | $-11.48 | Yes | $+0.00 |
| grok_pullback | 27 | $-17.30 | Pending | — |
| grok_squeeze | 12 | $-8.81 | Pending | — |
| grok_supertrend | 16 | $+1.77 | Yes | $-1.31 |
| grok_stochastic | 12 | $-3.85 | Yes | $+0.00 |
| grok_confluence | 17 | $-1.07 | Yes | $-0.63 |

Relative strength trial equity: $196.28. 50/50 BTC–ETH buy-and-hold liquidation value: $178.31.

Validation leader: None profitable

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-11-29 04:04 UTC** · Target interval: 1 minute.
Worker started: **2026-11-29 03:30 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/46220662416) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/fd9c388e3612cc654703d424eb1e3fda5b94e723)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
