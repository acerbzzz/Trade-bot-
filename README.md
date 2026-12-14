# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-14 10:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $46,800.30 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,453.71 | Waiting | Entry signal | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 31 | $-14.29 | Yes | $-2.99 |
| reversion | 55 | $-0.33 | Yes | $+2.98 |
| breakout | 39 | $+0.64 | Yes | $+0.00 |
| momentum | 55 | $-13.85 | Yes | $-3.75 |
| relative_strength | 15 | $+3.64 | Yes | $-1.47 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-3.41 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 20 | $-5.58 | Pending | — |
| grok_supertrend | 36 | $-1.50 | Yes | $-1.50 |
| grok_stochastic | 24 | $-3.05 | Yes | $+0.00 |
| grok_confluence | 32 | $-2.53 | Yes | $-2.37 |

Relative strength trial equity: $203.64. 50/50 BTC–ETH buy-and-hold liquidation value: $149.29.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-14 10:32 UTC** · Target interval: 1 minute.
Worker started: **2026-12-14 10:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/49260242164) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/e45f7d7e840fc9d18635d7c05c0b68b874498b40)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
