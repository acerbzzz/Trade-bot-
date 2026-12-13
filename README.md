# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-13 14:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $47,894.30 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,481.68 | Entry signal | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 29 | $-11.47 | Yes | $-1.27 |
| reversion | 54 | $-2.33 | Yes | $+0.00 |
| breakout | 39 | $+0.64 | Yes | — |
| momentum | 52 | $-10.30 | Yes | $-1.78 |
| relative_strength | 14 | $+5.15 | Yes | $+3.75 |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 20 | $-5.58 | Pending | — |
| grok_supertrend | 35 | $-0.00 | Yes | $+2.98 |
| grok_stochastic | 24 | $-3.05 | Yes | $+0.07 |
| grok_confluence | 30 | $-0.17 | Yes | $-0.19 |

Relative strength trial equity: $205.15. 50/50 BTC–ETH buy-and-hold liquidation value: $152.33.

Validation leader: relative_strength

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-13 14:53 UTC** · Target interval: 1 minute.
Worker started: **2026-12-13 14:30 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/49121826512) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/c0786fd28da97902efc74aa12465e0d35541e791)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
