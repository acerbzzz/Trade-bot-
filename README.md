# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-05 22:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $43,650.00 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,341.52 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 23 | $-9.10 | Yes | $-1.10 |
| reversion | 45 | $-8.10 | Yes | $-2.56 |
| breakout | 28 | $-8.62 | Pending | — |
| momentum | 33 | $-11.25 | Yes | $+0.00 |
| relative_strength | 9 | $-3.02 | Pending | — |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 46 | $-15.12 | Yes | $-2.14 |
| grok_pullback | 37 | $-19.46 | Pending | — |
| grok_squeeze | 15 | $-10.39 | Pending | — |
| grok_supertrend | 26 | $+0.08 | Yes | $-1.50 |
| grok_stochastic | 16 | $-4.73 | Yes | $+0.00 |
| grok_confluence | 26 | $-3.78 | Yes | $-2.46 |

Relative strength trial equity: $196.98. 50/50 BTC–ETH buy-and-hold liquidation value: $138.47.

Validation leader: None profitable

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-05 22:26 UTC** · Target interval: 1 minute.
Worker started: **2026-12-05 21:51 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/47573535137) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/314309bff459972c2e3e7d51950e4d3bd19f5ffc)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
