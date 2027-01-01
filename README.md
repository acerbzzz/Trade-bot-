# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2027-01-01 17:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $49,328.30 | Waiting | Waiting | Waiting | Entry signal |
| ETH/USD | $1,625.01 | Waiting | Waiting | Waiting | Entry signal |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 52 | $-13.22 | Yes | $-2.28 |
| reversion | 89 | $-4.33 | Yes | $-1.49 |
| breakout | 77 | $-0.34 | Yes | $-0.32 |
| momentum | 76 | $-19.05 | Yes | $-1.50 |
| relative_strength | 23 | $+7.34 | Yes | $-1.50 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 43 | $-14.14 | Pending | — |
| grok_supertrend | 59 | $-0.81 | Yes | $+0.44 |
| grok_stochastic | 48 | $-4.98 | Yes | $+0.00 |
| grok_confluence | 63 | $-5.85 | Yes | $-1.50 |

Relative strength trial equity: $207.34. 50/50 BTC–ETH buy-and-hold liquidation value: $161.44.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2027-01-01 17:19 UTC** · Target interval: 1 minute.
Worker started: **2027-01-01 16:59 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/53169714303) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/cca1930de0ce67f6807232102b2029fd8f0f6045)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
