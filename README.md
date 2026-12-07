# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-07 10:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $47,889.80 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,493.03 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 23 | $-9.10 | Yes | $+0.00 |
| reversion | 45 | $-8.10 | Yes | $+0.00 |
| breakout | 31 | $-5.09 | Pending | — |
| momentum | 40 | $-8.76 | Yes | $+0.99 |
| relative_strength | 10 | $+0.66 | Yes | — |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 46 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 40 | $-19.42 | Pending | — |
| grok_squeeze | 18 | $-4.70 | Pending | — |
| grok_supertrend | 26 | $+0.08 | Yes | $+0.00 |
| grok_stochastic | 18 | $-4.85 | Yes | $-0.09 |
| grok_confluence | 28 | $-3.65 | Yes | $-1.56 |

Relative strength trial equity: $200.66. 50/50 BTC–ETH buy-and-hold liquidation value: $153.06.

Validation leader: momentum

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-07 10:39 UTC** · Target interval: 1 minute.
Worker started: **2026-12-07 09:51 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/47794224741) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/e420e0a2cedd552b43479f245e65b9062587fffa)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
