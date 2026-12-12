# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-12 11:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $47,656.60 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,463.43 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 28 | $-10.26 | Yes | $-1.29 |
| reversion | 53 | $-3.27 | Yes | $+2.00 |
| breakout | 36 | $-0.50 | Pending | — |
| momentum | 49 | $-8.60 | Yes | $+1.87 |
| relative_strength | 12 | $-2.33 | Yes | $+2.41 |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+3.74 |
| grok_pullback | 46 | $-20.00 | Pending | — |
| grok_squeeze | 19 | $-5.68 | Pending | — |
| grok_supertrend | 33 | $-4.91 | Yes | $+0.49 |
| grok_stochastic | 23 | $-2.53 | Yes | $+0.42 |
| grok_confluence | 29 | $+0.03 | Yes | $+0.00 |

Relative strength trial equity: $200.18. 50/50 BTC–ETH buy-and-hold liquidation value: $151.12.

Validation leader: failed_breakdown

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-12 11:56 UTC** · Target interval: 1 minute.
Worker started: **2026-12-12 11:30 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/48961684255) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/6d910baf1a02247bad6b2dea05b77795dd796e2e)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
