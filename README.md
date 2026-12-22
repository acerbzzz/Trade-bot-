# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-22 11:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $45,394.70 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,472.00 | Entry signal | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 42 | $-16.15 | Yes | $-1.69 |
| reversion | 79 | $-1.51 | Yes | $+2.30 |
| breakout | 53 | $-1.69 | Yes | $+0.60 |
| momentum | 70 | $-18.84 | Yes | $-0.71 |
| relative_strength | 18 | $+4.36 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-1.31 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 29 | $-11.17 | Pending | — |
| grok_supertrend | 45 | $-7.28 | Yes | $-1.60 |
| grok_stochastic | 35 | $-0.06 | Yes | $+0.00 |
| grok_confluence | 44 | $-10.58 | Yes | $-2.42 |

Relative strength trial equity: $204.36. 50/50 BTC–ETH buy-and-hold liquidation value: $148.15.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-22 11:49 UTC** · Target interval: 1 minute.
Worker started: **2026-12-22 11:41 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/51048402599) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/d9a3fb50358f6bf4edbb1badcc85a696aa7bca76)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
