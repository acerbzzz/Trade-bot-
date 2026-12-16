# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-16 10:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $43,766.10 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,367.04 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 34 | $-18.00 | Yes | $-1.33 |
| reversion | 63 | $-5.75 | Yes | $-5.09 |
| breakout | 42 | $-3.27 | Yes | $-1.40 |
| momentum | 56 | $-13.31 | Yes | $+0.00 |
| relative_strength | 15 | $+3.64 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-2.06 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 21 | $-7.04 | Pending | — |
| grok_supertrend | 40 | $-5.06 | Yes | $-0.99 |
| grok_stochastic | 26 | $-4.81 | Yes | $+0.00 |
| grok_confluence | 33 | $-3.54 | Yes | $+0.00 |

Relative strength trial equity: $203.64. 50/50 BTC–ETH buy-and-hold liquidation value: $140.02.

Validation leader: None profitable

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-16 10:13 UTC** · Target interval: 1 minute.
Worker started: **2026-12-16 10:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/49770029861) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/ed93d5f4bc4fafd9c82f56873b6e31945668a417)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
