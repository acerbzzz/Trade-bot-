# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-09 02:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $47,680.10 | Waiting | Waiting | Waiting | Entry signal |
| ETH/USD | $1,433.68 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 24 | $-9.70 | Yes | $-0.64 |
| reversion | 47 | $-6.57 | Yes | $+1.27 |
| breakout | 33 | $-4.97 | Pending | — |
| momentum | 44 | $-11.75 | Yes | $-0.75 |
| relative_strength | 11 | $-0.84 | Yes | — |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-0.08 |
| grok_pullback | 44 | $-19.78 | Pending | — |
| grok_squeeze | 19 | $-5.68 | Pending | — |
| grok_supertrend | 29 | $-4.13 | Yes | $-1.24 |
| grok_stochastic | 21 | $-5.53 | Yes | $+0.00 |
| grok_confluence | 28 | $-3.65 | Yes | $+0.00 |

Relative strength trial equity: $199.16. 50/50 BTC–ETH buy-and-hold liquidation value: $148.78.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-09 02:08 UTC** · Target interval: 1 minute.
Worker started: **2026-12-09 00:48 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/48199152824) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/3d405e29020c27de6568fbb9cd44624a9e7b4dce)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
