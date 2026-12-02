# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-02 00:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 1 | 63 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $59,752.90 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,662.20 | Waiting | In position | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 19 | $-5.89 | Yes | $+3.25 |
| reversion | 32 | $-1.78 | Yes | $+1.75 |
| breakout | 23 | $-3.70 | Pending | — |
| momentum | 29 | $-9.54 | Yes | $+1.62 |
| relative_strength | 8 | $-1.53 | Pending | — |
| vwap_pullback | 51 | $-16.51 | Pending | — |
| failed_breakdown | 38 | $-8.53 | Yes | $+0.79 |
| grok_pullback | 32 | $-15.75 | Pending | — |
| grok_squeeze | 14 | $-9.66 | Pending | — |
| grok_supertrend | 20 | $+7.33 | Yes | $+3.74 |
| grok_stochastic | 13 | $-4.39 | Yes | $-0.56 |
| grok_confluence | 22 | $+1.00 | Yes | $+1.62 |

Relative strength trial equity: $198.47. 50/50 BTC–ETH buy-and-hold liquidation value: $179.95.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-02 00:18 UTC** · Target interval: 1 minute.
Worker started: **2026-12-01 23:01 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/46765544886) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/5a5674867b9b751c8c224b5a11c895535e56ff3a)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
