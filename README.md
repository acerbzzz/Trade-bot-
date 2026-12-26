# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-26 01:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $49,974.80 | Waiting | Waiting | Waiting | Entry signal |
| ETH/USD | $1,589.77 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 45 | $-10.43 | Yes | $+3.08 |
| reversion | 82 | $-0.63 | Yes | $+1.02 |
| breakout | 64 | $+2.09 | Yes | $+0.36 |
| momentum | 75 | $-19.05 | Yes | $+1.81 |
| relative_strength | 20 | $+6.62 | Yes | $+2.98 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 34 | $-7.06 | Pending | — |
| grok_supertrend | 51 | $+1.15 | Yes | $+2.52 |
| grok_stochastic | 38 | $+0.34 | Yes | $+0.84 |
| grok_confluence | 52 | $-4.76 | Yes | $-0.54 |

Relative strength trial equity: $206.16. 50/50 BTC–ETH buy-and-hold liquidation value: $160.90.

Validation leader: trend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-26 01:32 UTC** · Target interval: 1 minute.
Worker started: **2026-12-26 01:11 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/51875703697) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/8abf276f984b5924eb21220f094eab8fffc972f1)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
