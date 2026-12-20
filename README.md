# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-20 19:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $46,833.40 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,551.81 | Entry signal | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 39 | $-11.96 | Yes | $-1.50 |
| reversion | 74 | $-1.82 | Yes | $+1.66 |
| breakout | 52 | $-2.28 | Yes | $+0.00 |
| momentum | 68 | $-18.65 | Yes | $-2.62 |
| relative_strength | 18 | $+4.36 | Yes | $-1.50 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 28 | $-9.74 | Pending | — |
| grok_supertrend | 44 | $-5.83 | Yes | $-1.50 |
| grok_stochastic | 35 | $-0.06 | Yes | $-0.16 |
| grok_confluence | 42 | $-8.36 | Yes | $-2.05 |

Relative strength trial equity: $204.36. 50/50 BTC–ETH buy-and-hold liquidation value: $154.06.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-20 19:10 UTC** · Target interval: 1 minute.
Worker started: **2026-12-20 17:41 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/50657145166) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/d3a6396d46bb6b3320eccd33c4df21d5128577de)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
