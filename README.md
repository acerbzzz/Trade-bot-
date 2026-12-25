# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-25 10:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $50,467.40 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,608.94 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 43 | $-17.33 | Yes | $+0.00 |
| reversion | 82 | $-0.63 | Yes | $-0.13 |
| breakout | 61 | $-0.47 | Yes | $+0.62 |
| momentum | 75 | $-19.05 | Yes | $+0.98 |
| relative_strength | 19 | $+2.83 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 33 | $-10.61 | Pending | — |
| grok_supertrend | 48 | $-1.49 | Yes | $+3.58 |
| grok_stochastic | 38 | $+0.34 | Yes | $-0.43 |
| grok_confluence | 50 | $-6.91 | Yes | $+1.60 |

Relative strength trial equity: $205.60. 50/50 BTC–ETH buy-and-hold liquidation value: $162.42.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-25 10:32 UTC** · Target interval: 1 minute.
Worker started: **2026-12-25 10:12 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/51762693705) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/721c8f28b1439c10f12544e98ddadaf3ae8caadf)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
