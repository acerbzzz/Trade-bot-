# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-27 18:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $50,151.90 | Waiting | Waiting | Entry signal | Entry signal |
| ETH/USD | $1,608.75 | Waiting | Waiting | Entry signal | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 46 | $-11.06 | Yes | $-0.66 |
| reversion | 83 | $-0.28 | Yes | $+0.00 |
| breakout | 67 | $+1.33 | Yes | $-0.17 |
| momentum | 76 | $-19.05 | Yes | $-0.01 |
| relative_strength | 21 | $+5.07 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 36 | $-7.48 | Pending | — |
| grok_supertrend | 53 | $-0.79 | Yes | $+0.16 |
| grok_stochastic | 43 | $-2.56 | Yes | $-1.07 |
| grok_confluence | 55 | $-5.55 | Yes | $-0.24 |

Relative strength trial equity: $205.07. 50/50 BTC–ETH buy-and-hold liquidation value: $162.73.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-27 18:05 UTC** · Target interval: 1 minute.
Worker started: **2026-12-27 17:41 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/52146727332) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/529e7773356c599a1d143d298775e27dabf18d4a)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
