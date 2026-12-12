# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-12 21:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $48,064.10 | Entry signal | Waiting | Waiting | Waiting |
| ETH/USD | $1,469.46 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 28 | $-10.26 | Yes | $-1.29 |
| reversion | 53 | $-3.27 | Yes | $+2.00 |
| breakout | 37 | $-1.09 | Pending | — |
| momentum | 51 | $-9.14 | Yes | $+1.87 |
| relative_strength | 13 | $+1.38 | Yes | $+2.41 |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+3.74 |
| grok_pullback | 47 | $-20.00 | Pending | — |
| grok_squeeze | 20 | $-5.58 | Pending | — |
| grok_supertrend | 34 | $-2.93 | Yes | $+0.49 |
| grok_stochastic | 23 | $-2.53 | Yes | $+0.42 |
| grok_confluence | 30 | $-0.17 | Yes | $+0.00 |

Relative strength trial equity: $201.38. 50/50 BTC–ETH buy-and-hold liquidation value: $152.06.

Validation leader: failed_breakdown

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-12 21:56 UTC** · Target interval: 1 minute.
Worker started: **2026-12-12 20:31 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/49022644307) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/88f808f62975df69721918f5e12a7ef722d5ace0)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
