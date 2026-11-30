# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-11-30 11:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 59 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $59,622.50 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,663.44 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 16 | $-7.43 | Yes | $-1.84 |
| reversion | 30 | $-3.49 | Yes | $-1.33 |
| breakout | 22 | $-7.31 | Pending | — |
| momentum | 27 | $-11.58 | Yes | $-1.58 |
| relative_strength | 7 | $-5.19 | Pending | — |
| vwap_pullback | 48 | $-15.38 | Pending | — |
| failed_breakdown | 33 | $-9.29 | Yes | $+2.32 |
| grok_pullback | 29 | $-17.93 | Pending | — |
| grok_squeeze | 13 | $-9.87 | Pending | — |
| grok_supertrend | 19 | $+3.53 | Yes | $+2.88 |
| grok_stochastic | 13 | $-4.39 | Yes | $+0.00 |
| grok_confluence | 20 | $-1.88 | Yes | $-0.82 |

Relative strength trial equity: $194.81. 50/50 BTC–ETH buy-and-hold liquidation value: $180.03.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-11-30 11:00 UTC** · Target interval: 1 minute.
Worker started: **2026-11-30 09:30 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/46391161963) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/f9bee8765434e6411c708803ba040143878e52e8)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
