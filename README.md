# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-06 15:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $46,735.90 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,441.12 | Waiting | Waiting | Waiting | Entry signal |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 23 | $-9.10 | Yes | $-1.49 |
| reversion | 45 | $-8.10 | Yes | $+1.27 |
| breakout | 31 | $-5.09 | Pending | — |
| momentum | 35 | $-9.16 | Yes | $+0.00 |
| relative_strength | 9 | $-3.02 | Pending | — |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 46 | $-15.12 | Yes | $-0.70 |
| grok_pullback | 37 | $-19.46 | Pending | — |
| grok_squeeze | 17 | $-8.29 | Pending | — |
| grok_supertrend | 26 | $+0.08 | Yes | $-1.50 |
| grok_stochastic | 17 | $-4.76 | Yes | $-0.03 |
| grok_confluence | 27 | $-5.25 | Yes | $-0.84 |

Relative strength trial equity: $196.98. 50/50 BTC–ETH buy-and-hold liquidation value: $148.52.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-06 15:36 UTC** · Target interval: 1 minute.
Worker started: **2026-12-06 14:21 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/47652013773) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/4a33d4111e64fd14b9180055963a55ea4692646d)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
