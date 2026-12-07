# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-07 06:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $48,251.70 | Waiting | Waiting | Entry signal | Waiting |
| ETH/USD | $1,494.07 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 23 | $-9.10 | Yes | $+0.00 |
| reversion | 45 | $-8.10 | Yes | $+0.00 |
| breakout | 31 | $-5.09 | Pending | — |
| momentum | 38 | $-10.99 | Yes | $+0.99 |
| relative_strength | 9 | $-3.02 | Pending | — |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 46 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 40 | $-19.42 | Pending | — |
| grok_squeeze | 17 | $-8.29 | Pending | — |
| grok_supertrend | 26 | $+0.08 | Yes | $+0.00 |
| grok_stochastic | 18 | $-4.85 | Yes | $-0.09 |
| grok_confluence | 27 | $-5.25 | Yes | $-1.56 |

Relative strength trial equity: $200.34. 50/50 BTC–ETH buy-and-hold liquidation value: $153.33.

Validation leader: momentum

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-07 06:53 UTC** · Target interval: 1 minute.
Worker started: **2026-12-07 06:51 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/47767110029) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/5e06f14c0c929577040e40dbf0a27b53b1c323d7)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
