# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-22 02:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $45,488.10 | Waiting | Waiting | Entry signal | Waiting |
| ETH/USD | $1,503.28 | Waiting | Waiting | Entry signal | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 41 | $-14.77 | Yes | $-4.46 |
| reversion | 78 | $-2.46 | Yes | $+0.56 |
| breakout | 52 | $-2.28 | Yes | $-1.50 |
| momentum | 69 | $-18.69 | Yes | $-0.16 |
| relative_strength | 18 | $+4.36 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-4.71 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 28 | $-9.74 | Pending | — |
| grok_supertrend | 44 | $-5.83 | Yes | $-1.50 |
| grok_stochastic | 35 | $-0.06 | Yes | $+0.00 |
| grok_confluence | 43 | $-9.15 | Yes | $-1.50 |

Relative strength trial equity: $204.36. 50/50 BTC–ETH buy-and-hold liquidation value: $149.98.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-22 02:48 UTC** · Target interval: 1 minute.
Worker started: **2026-12-22 02:41 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/50946739159) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/18d769ab5ca4285e210c0464ac27f744737818f8)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
