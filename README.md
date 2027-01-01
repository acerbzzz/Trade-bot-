# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2027-01-01 21:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $48,375.00 | Waiting | Entry signal | Waiting | Waiting |
| ETH/USD | $1,586.21 | Waiting | Entry signal | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 52 | $-13.22 | Yes | $-2.28 |
| reversion | 90 | $-3.07 | Yes | $-1.49 |
| breakout | 77 | $-0.34 | Yes | $-0.32 |
| momentum | 76 | $-19.05 | Yes | $-1.50 |
| relative_strength | 23 | $+7.34 | Yes | $-1.50 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 43 | $-14.14 | Pending | — |
| grok_supertrend | 60 | $-2.30 | Yes | $+0.44 |
| grok_stochastic | 48 | $-4.98 | Yes | $+0.00 |
| grok_confluence | 64 | $-6.81 | Yes | $-1.50 |

Relative strength trial equity: $207.34. 50/50 BTC–ETH buy-and-hold liquidation value: $160.40.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2027-01-01 21:16 UTC** · Target interval: 1 minute.
Worker started: **2027-01-01 20:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/53191606661) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/b4adf6d61599a16a955ddfca29105bd6b2ecc36a)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
