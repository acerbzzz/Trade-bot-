# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-04 15:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $50,822.30 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,553.87 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 21 | $-6.60 | Yes | $+0.48 |
| reversion | 40 | $-5.32 | Yes | $-5.99 |
| breakout | 27 | $-7.79 | Pending | — |
| momentum | 33 | $-11.25 | Yes | $+0.46 |
| relative_strength | 9 | $-3.02 | Pending | — |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 46 | $-15.12 | Yes | $-6.00 |
| grok_pullback | 37 | $-19.46 | Pending | — |
| grok_squeeze | 15 | $-10.39 | Pending | — |
| grok_supertrend | 25 | $+1.58 | Yes | $+1.03 |
| grok_stochastic | 16 | $-4.73 | Yes | $-1.03 |
| grok_confluence | 25 | $-2.96 | Yes | $+0.00 |

Relative strength trial equity: $196.98. 50/50 BTC–ETH buy-and-hold liquidation value: $161.68.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-04 15:36 UTC** · Target interval: 1 minute.
Worker started: **2026-12-04 15:32 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/47365941346) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/aebe31685368b39f7126259232a448fd34123762)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
