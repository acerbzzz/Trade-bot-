# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-22 08:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $45,448.50 | Waiting | Waiting | Waiting | Entry signal |
| ETH/USD | $1,466.41 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 42 | $-16.15 | Yes | $-4.46 |
| reversion | 78 | $-2.46 | Yes | $+0.56 |
| breakout | 53 | $-1.69 | Yes | $-1.50 |
| momentum | 70 | $-18.84 | Yes | $-0.16 |
| relative_strength | 18 | $+4.36 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-4.71 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 29 | $-11.17 | Pending | — |
| grok_supertrend | 45 | $-7.28 | Yes | $-1.50 |
| grok_stochastic | 35 | $-0.06 | Yes | $+0.00 |
| grok_confluence | 44 | $-10.58 | Yes | $-1.50 |

Relative strength trial equity: $204.36. 50/50 BTC–ETH buy-and-hold liquidation value: $147.28.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-22 08:46 UTC** · Target interval: 1 minute.
Worker started: **2026-12-22 08:42 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/51005061186) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/6603e43a08d546c122e0fc8864f86d57a602b116)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
