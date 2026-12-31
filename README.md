# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-31 16:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $49,493.00 | Waiting | Entry signal | Waiting | Waiting |
| ETH/USD | $1,601.10 | Waiting | Entry signal | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 50 | $-11.06 | Yes | $+3.75 |
| reversion | 88 | $-2.85 | Yes | $+1.00 |
| breakout | 76 | $-0.57 | Yes | $+1.15 |
| momentum | 76 | $-19.05 | Yes | $-1.86 |
| relative_strength | 22 | $+8.90 | Yes | $+3.74 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 43 | $-14.14 | Pending | — |
| grok_supertrend | 57 | $+0.19 | Yes | $+3.75 |
| grok_stochastic | 48 | $-4.98 | Yes | $-2.75 |
| grok_confluence | 62 | $-4.53 | Yes | $+1.85 |

Relative strength trial equity: $208.90. 50/50 BTC–ETH buy-and-hold liquidation value: $161.83.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-31 16:18 UTC** · Target interval: 1 minute.
Worker started: **2026-12-31 15:29 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/52990848192) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/de92fa0c0f25c9a660385bc3aa4a67857718d79d)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
