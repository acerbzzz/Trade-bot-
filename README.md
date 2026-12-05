# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-05 05:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $44,690.80 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,406.22 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 22 | $-7.67 | Yes | $-1.10 |
| reversion | 44 | $-9.31 | Yes | $-2.56 |
| breakout | 27 | $-7.79 | Pending | — |
| momentum | 33 | $-11.25 | Yes | $+0.00 |
| relative_strength | 9 | $-3.02 | Pending | — |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 46 | $-15.12 | Yes | $-2.14 |
| grok_pullback | 37 | $-19.46 | Pending | — |
| grok_squeeze | 15 | $-10.39 | Pending | — |
| grok_supertrend | 25 | $+1.58 | Yes | $-1.50 |
| grok_stochastic | 16 | $-4.73 | Yes | $+0.00 |
| grok_confluence | 25 | $-2.96 | Yes | $-2.46 |

Relative strength trial equity: $196.98. 50/50 BTC–ETH buy-and-hold liquidation value: $142.89.

Validation leader: None profitable

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-05 05:23 UTC** · Target interval: 1 minute.
Worker started: **2026-12-05 05:02 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/47481743066) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/6adf5ba11726d3953d0d730db993a6176fb6d42f)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
