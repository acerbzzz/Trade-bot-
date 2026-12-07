# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-07 05:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $47,719.00 | Waiting | Waiting | Entry signal | Waiting |
| ETH/USD | $1,485.81 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 23 | $-9.10 | Yes | $+0.00 |
| reversion | 45 | $-8.10 | Yes | $+0.00 |
| breakout | 31 | $-5.09 | Pending | — |
| momentum | 38 | $-10.99 | Yes | $+0.99 |
| relative_strength | 9 | $-3.02 | Pending | — |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 46 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 40 | $-19.42 | Pending | — |
| grok_squeeze | 17 | $-8.29 | Pending | — |
| grok_supertrend | 26 | $+0.08 | Yes | $+0.00 |
| grok_stochastic | 18 | $-4.85 | Yes | $-0.09 |
| grok_confluence | 27 | $-5.25 | Yes | $-1.56 |

Relative strength trial equity: $199.55. 50/50 BTC–ETH buy-and-hold liquidation value: $152.42.

Validation leader: momentum

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-07 05:37 UTC** · Target interval: 1 minute.
Worker started: **2026-12-07 05:21 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/47755675071) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/d7e178d9ee92c1d4274693a8442dd99421151658)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
