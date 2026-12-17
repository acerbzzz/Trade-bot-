# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-17 19:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $46,136.30 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,487.95 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 36 | $-12.62 | Yes | $+6.10 |
| reversion | 68 | $-6.19 | Yes | $-1.46 |
| breakout | 45 | $+2.65 | Yes | $+3.02 |
| momentum | 59 | $-12.74 | Yes | $+1.96 |
| relative_strength | 15 | $+3.64 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+6.30 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 23 | $-6.46 | Pending | — |
| grok_supertrend | 41 | $-1.41 | Yes | $+3.75 |
| grok_stochastic | 28 | $-3.78 | Yes | $-0.19 |
| grok_confluence | 36 | $-3.70 | Yes | $+1.77 |

Relative strength trial equity: $203.64. 50/50 BTC–ETH buy-and-hold liquidation value: $150.13.

Validation leader: failed_breakdown

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-17 19:29 UTC** · Target interval: 1 minute.
Worker started: **2026-12-17 19:01 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/50125279897) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/d2a3e10c74c1ed81d2d9effab205c6de3dad4043)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
