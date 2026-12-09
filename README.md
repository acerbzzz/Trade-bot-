# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-09 12:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $48,781.80 | Waiting | Waiting | Waiting | Entry signal |
| ETH/USD | $1,448.74 | Waiting | Waiting | Waiting | Entry signal |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 25 | $-11.13 | Yes | $-1.49 |
| reversion | 48 | $-4.23 | Yes | $+0.32 |
| breakout | 33 | $-4.97 | Pending | — |
| momentum | 45 | $-12.69 | Yes | $-3.39 |
| relative_strength | 11 | $-0.84 | Yes | $+0.00 |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-2.35 |
| grok_pullback | 44 | $-19.78 | Pending | — |
| grok_squeeze | 19 | $-5.68 | Pending | — |
| grok_supertrend | 30 | $-5.59 | Yes | $-3.94 |
| grok_stochastic | 21 | $-5.53 | Yes | $-0.70 |
| grok_confluence | 28 | $-3.65 | Yes | $+0.00 |

Relative strength trial equity: $199.16. 50/50 BTC–ETH buy-and-hold liquidation value: $152.03.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-09 12:42 UTC** · Target interval: 1 minute.
Worker started: **2026-12-09 11:18 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/48289873262) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/001c65a2b3f7e7c09b2b6098a879e1c93a614d4c)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
