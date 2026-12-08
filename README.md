# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-08 09:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $47,737.40 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,447.49 | Waiting | Waiting | Waiting | Entry signal |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 24 | $-9.70 | Yes | $-0.64 |
| reversion | 46 | $-6.89 | Yes | $+1.27 |
| breakout | 32 | $-3.49 | Pending | — |
| momentum | 41 | $-9.46 | Yes | $-0.75 |
| relative_strength | 11 | $-0.84 | Yes | — |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 46 | $-15.12 | Yes | $-0.08 |
| grok_pullback | 43 | $-19.42 | Pending | — |
| grok_squeeze | 19 | $-5.68 | Pending | — |
| grok_supertrend | 28 | $-2.65 | Yes | $-1.24 |
| grok_stochastic | 18 | $-4.85 | Yes | $+0.00 |
| grok_confluence | 28 | $-3.65 | Yes | $+0.00 |

Relative strength trial equity: $199.16. 50/50 BTC–ETH buy-and-hold liquidation value: $150.38.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-08 09:23 UTC** · Target interval: 1 minute.
Worker started: **2026-12-08 08:17 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/48018180395) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/c0584f0cf3bcbf770aaaf2a69cc510f81ae0d919)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
