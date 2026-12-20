# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-20 13:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $47,067.10 | Entry signal | Waiting | Entry signal | Waiting |
| ETH/USD | $1,566.85 | Waiting | Waiting | Entry signal | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 38 | $-10.54 | Yes | $-1.50 |
| reversion | 73 | $-2.76 | Yes | $+1.66 |
| breakout | 51 | $-0.79 | Yes | $+0.00 |
| momentum | 68 | $-18.65 | Yes | $-2.62 |
| relative_strength | 18 | $+4.36 | Yes | $-1.50 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 27 | $-8.31 | Pending | — |
| grok_supertrend | 43 | $-4.37 | Yes | $-1.50 |
| grok_stochastic | 35 | $-0.06 | Yes | $-0.16 |
| grok_confluence | 41 | $-6.91 | Yes | $-2.05 |

Relative strength trial equity: $204.36. 50/50 BTC–ETH buy-and-hold liquidation value: $154.21.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-20 13:15 UTC** · Target interval: 1 minute.
Worker started: **2026-12-20 13:11 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/50627409812) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/9697033940cee2310504512159a958ee278b26ca)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
