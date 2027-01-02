# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2027-01-02 11:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $47,164.30 | Entry signal | Waiting | Waiting | Waiting |
| ETH/USD | $1,530.81 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 52 | $-13.22 | Yes | $+0.00 |
| reversion | 94 | $-7.32 | Yes | $-3.06 |
| breakout | 77 | $-0.34 | Yes | $-1.89 |
| momentum | 76 | $-19.05 | Yes | $-2.00 |
| relative_strength | 23 | $+7.34 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-6.61 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 43 | $-14.14 | Pending | — |
| grok_supertrend | 60 | $-2.30 | Yes | $-1.50 |
| grok_stochastic | 48 | $-4.98 | Yes | $+0.00 |
| grok_confluence | 64 | $-6.81 | Yes | $-2.34 |

Relative strength trial equity: $207.34. 50/50 BTC–ETH buy-and-hold liquidation value: $154.00.

Validation leader: None profitable

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2027-01-02 11:43 UTC** · Target interval: 1 minute.
Worker started: **2027-01-02 10:59 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/53287870359) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/7e9237248191fb4c97686ab871675bb568358089)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
