# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-23 02:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $46,725.00 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,506.11 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 43 | $-17.33 | Yes | $-1.69 |
| reversion | 79 | $-1.51 | Yes | $+2.30 |
| breakout | 55 | $+0.51 | Yes | $+0.60 |
| momentum | 73 | $-18.96 | Yes | $-0.71 |
| relative_strength | 19 | $+2.83 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-1.31 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 29 | $-11.17 | Pending | — |
| grok_supertrend | 47 | $-5.14 | Yes | $-1.60 |
| grok_stochastic | 35 | $-0.06 | Yes | $+0.00 |
| grok_confluence | 46 | $-7.92 | Yes | $-2.42 |

Relative strength trial equity: $202.83. 50/50 BTC–ETH buy-and-hold liquidation value: $152.49.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-23 02:32 UTC** · Target interval: 1 minute.
Worker started: **2026-12-23 01:11 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/51212201731) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/d3c42a26602f63447d67b4620a0fde91c6df8b61)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
