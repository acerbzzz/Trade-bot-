# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-16 07:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $43,985.70 | Waiting | Entry signal | Waiting | Waiting |
| ETH/USD | $1,385.36 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 34 | $-18.00 | Yes | $-1.33 |
| reversion | 62 | $-4.28 | Yes | $-5.09 |
| breakout | 42 | $-3.27 | Yes | $-1.40 |
| momentum | 56 | $-13.31 | Yes | $+0.00 |
| relative_strength | 15 | $+3.64 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-2.06 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 21 | $-7.04 | Pending | — |
| grok_supertrend | 39 | $-3.58 | Yes | $-0.99 |
| grok_stochastic | 26 | $-4.81 | Yes | $+0.00 |
| grok_confluence | 33 | $-3.54 | Yes | $+0.00 |

Relative strength trial equity: $203.64. 50/50 BTC–ETH buy-and-hold liquidation value: $141.34.

Validation leader: None profitable

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-16 07:19 UTC** · Target interval: 1 minute.
Worker started: **2026-12-16 07:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/49739781874) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/a19ef29f84035655b73a5f0384f3c1506472043a)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
