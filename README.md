# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2027-01-01 00:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $49,387.00 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,601.78 | Entry signal | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 51 | $-12.19 | Yes | $+3.75 |
| reversion | 89 | $-4.33 | Yes | $+1.00 |
| breakout | 76 | $-0.57 | Yes | $+1.15 |
| momentum | 76 | $-19.05 | Yes | $-1.86 |
| relative_strength | 22 | $+8.90 | Yes | $+3.74 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 43 | $-14.14 | Pending | — |
| grok_supertrend | 58 | $-1.31 | Yes | $+3.75 |
| grok_stochastic | 48 | $-4.98 | Yes | $-2.75 |
| grok_confluence | 62 | $-4.53 | Yes | $+1.85 |

Relative strength trial equity: $209.23. 50/50 BTC–ETH buy-and-hold liquidation value: $161.20.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2027-01-01 00:23 UTC** · Target interval: 1 minute.
Worker started: **2026-12-31 23:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/53052129092) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/93ea2da7fe273bceaa4bdfd54813035b4b82d76c)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
