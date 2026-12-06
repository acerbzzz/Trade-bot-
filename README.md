# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-06 03:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $44,383.90 | Waiting | Waiting | Entry signal | Waiting |
| ETH/USD | $1,399.95 | Waiting | Waiting | Entry signal | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 23 | $-9.10 | Yes | $-1.49 |
| reversion | 45 | $-8.10 | Yes | $+1.27 |
| breakout | 28 | $-8.62 | Pending | — |
| momentum | 33 | $-11.25 | Yes | $+0.00 |
| relative_strength | 9 | $-3.02 | Pending | — |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 46 | $-15.12 | Yes | $-0.70 |
| grok_pullback | 37 | $-19.46 | Pending | — |
| grok_squeeze | 15 | $-10.39 | Pending | — |
| grok_supertrend | 26 | $+0.08 | Yes | $-1.50 |
| grok_stochastic | 17 | $-4.76 | Yes | $-0.03 |
| grok_confluence | 26 | $-3.78 | Yes | $-0.84 |

Relative strength trial equity: $196.98. 50/50 BTC–ETH buy-and-hold liquidation value: $142.73.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-06 03:40 UTC** · Target interval: 1 minute.
Worker started: **2026-12-06 02:21 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/47597798554) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/23ff31ad81690c25be7c29058d58fcd405bc1c44)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
