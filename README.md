# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2027-01-01 09:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $49,449.80 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,607.56 | Waiting | Waiting | Entry signal | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 52 | $-13.22 | Yes | $+3.75 |
| reversion | 89 | $-4.33 | Yes | $+1.00 |
| breakout | 76 | $-0.57 | Yes | $+1.15 |
| momentum | 76 | $-19.05 | Yes | $-1.86 |
| relative_strength | 23 | $+7.34 | Yes | $+3.74 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 43 | $-14.14 | Pending | — |
| grok_supertrend | 58 | $-1.31 | Yes | $+3.75 |
| grok_stochastic | 48 | $-4.98 | Yes | $-2.75 |
| grok_confluence | 62 | $-4.53 | Yes | $+1.85 |

Relative strength trial equity: $207.34. 50/50 BTC–ETH buy-and-hold liquidation value: $161.60.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2027-01-01 09:50 UTC** · Target interval: 1 minute.
Worker started: **2027-01-01 09:30 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/53119473398) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/0321c8bb863a8373134263b59b462760e019a54e)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
