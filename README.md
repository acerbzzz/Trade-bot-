# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-11-29 21:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $183.24 | 1 | 57 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $60,171.70 | In position | Waiting | Waiting | Waiting |
| ETH/USD | $1,663.70 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 14 | $-5.06 | Yes | $-0.81 |
| reversion | 30 | $-3.49 | Yes | $-0.56 |
| breakout | 22 | $-7.31 | Pending | — |
| momentum | 26 | $-11.00 | Yes | $+0.00 |
| relative_strength | 6 | $-3.72 | Pending | — |
| vwap_pullback | 47 | $-15.01 | Pending | — |
| failed_breakdown | 33 | $-9.29 | Yes | $+0.00 |
| grok_pullback | 27 | $-17.30 | Pending | — |
| grok_squeeze | 13 | $-9.87 | Pending | — |
| grok_supertrend | 18 | $+4.61 | Yes | $-1.31 |
| grok_stochastic | 12 | $-3.85 | Yes | $+0.00 |
| grok_confluence | 19 | $-1.20 | Yes | $-0.63 |

Relative strength trial equity: $196.28. 50/50 BTC–ETH buy-and-hold liquidation value: $180.88.

Validation leader: None profitable

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-11-29 21:02 UTC** · Target interval: 1 minute.
Worker started: **2026-11-29 20:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/46304017867) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/eba645b398296c9f7efc0b10f8c0d75573a3d366)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
