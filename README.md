# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-16 16:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $42,796.30 | Waiting | Entry signal | Waiting | Waiting |
| ETH/USD | $1,313.14 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 34 | $-18.00 | Yes | $-2.70 |
| reversion | 66 | $-7.54 | Yes | $+0.09 |
| breakout | 42 | $-3.27 | Yes | $-2.51 |
| momentum | 56 | $-13.31 | Yes | $+0.59 |
| relative_strength | 15 | $+3.64 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 21 | $-7.04 | Pending | — |
| grok_supertrend | 40 | $-5.06 | Yes | $-4.13 |
| grok_stochastic | 26 | $-4.81 | Yes | $-1.78 |
| grok_confluence | 33 | $-3.54 | Yes | $-1.02 |

Relative strength trial equity: $203.64. 50/50 BTC–ETH buy-and-hold liquidation value: $135.88.

Validation leader: momentum

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-16 16:06 UTC** · Target interval: 1 minute.
Worker started: **2026-12-16 16:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/49840147854) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/64ef085a774d27b3e6b8643af5a4d5ca3e5d2cca)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
