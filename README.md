# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2027-01-01 14:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $48,916.70 | Waiting | Entry signal | Waiting | Waiting |
| ETH/USD | $1,607.63 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 52 | $-13.22 | Yes | $-2.28 |
| reversion | 89 | $-4.33 | Yes | $-1.49 |
| breakout | 76 | $-0.57 | Yes | $-0.32 |
| momentum | 76 | $-19.05 | Yes | $-1.50 |
| relative_strength | 23 | $+7.34 | Yes | $-1.50 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 43 | $-14.14 | Pending | — |
| grok_supertrend | 58 | $-1.31 | Yes | $+0.44 |
| grok_stochastic | 48 | $-4.98 | Yes | $+0.00 |
| grok_confluence | 63 | $-5.85 | Yes | $-1.50 |

Relative strength trial equity: $207.34. 50/50 BTC–ETH buy-and-hold liquidation value: $160.80.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2027-01-01 14:51 UTC** · Target interval: 1 minute.
Worker started: **2027-01-01 13:59 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/53148511280) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/7eb5f54a33f13b514c1a53ab252096aa1aa61aa4)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
