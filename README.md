# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-04 06:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $51,433.20 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,544.84 | Waiting | Entry signal | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 21 | $-6.60 | Yes | $+0.48 |
| reversion | 39 | $-7.23 | Yes | $-5.99 |
| breakout | 26 | $-6.80 | Pending | — |
| momentum | 33 | $-11.25 | Yes | $+0.46 |
| relative_strength | 9 | $-3.02 | Pending | — |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 46 | $-15.12 | Yes | $-6.00 |
| grok_pullback | 36 | $-19.03 | Pending | — |
| grok_squeeze | 15 | $-10.39 | Pending | — |
| grok_supertrend | 24 | $+3.10 | Yes | $+1.03 |
| grok_stochastic | 16 | $-4.73 | Yes | $-1.03 |
| grok_confluence | 23 | $-0.51 | Yes | $+0.00 |

Relative strength trial equity: $196.98. 50/50 BTC–ETH buy-and-hold liquidation value: $161.23.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-04 06:14 UTC** · Target interval: 1 minute.
Worker started: **2026-12-04 05:02 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/47270894022) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/1e414a4193ffdebe24aa8d79258978e1589e16c8)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
