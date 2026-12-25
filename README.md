# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-25 21:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $49,700.60 | Waiting | Waiting | Entry signal | Waiting |
| ETH/USD | $1,584.00 | Waiting | Waiting | Entry signal | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 44 | $-13.91 | Yes | $+3.08 |
| reversion | 82 | $-0.63 | Yes | $+1.02 |
| breakout | 62 | $-0.78 | Yes | $+0.36 |
| momentum | 75 | $-19.05 | Yes | $+1.81 |
| relative_strength | 20 | $+6.62 | Yes | $+2.98 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 33 | $-10.61 | Pending | — |
| grok_supertrend | 49 | $-1.06 | Yes | $+2.52 |
| grok_stochastic | 38 | $+0.34 | Yes | $+0.84 |
| grok_confluence | 50 | $-6.91 | Yes | $-0.54 |

Relative strength trial equity: $206.62. 50/50 BTC–ETH buy-and-hold liquidation value: $159.72.

Validation leader: trend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-25 21:31 UTC** · Target interval: 1 minute.
Worker started: **2026-12-25 20:41 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/51845116142) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/d1ba53de1bc9cbad6ab4ea5af6af6495b213051f)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
