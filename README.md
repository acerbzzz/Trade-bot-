# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-27 12:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $49,979.30 | Waiting | Waiting | Entry signal | Entry signal |
| ETH/USD | $1,597.07 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 46 | $-11.06 | Yes | $-0.66 |
| reversion | 83 | $-0.28 | Yes | $+0.00 |
| breakout | 66 | $+0.87 | Yes | $-0.17 |
| momentum | 76 | $-19.05 | Yes | $-0.01 |
| relative_strength | 21 | $+5.07 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 36 | $-7.48 | Pending | — |
| grok_supertrend | 52 | $+0.26 | Yes | $+0.16 |
| grok_stochastic | 42 | $-1.21 | Yes | $-1.07 |
| grok_confluence | 54 | $-6.00 | Yes | $-0.24 |

Relative strength trial equity: $205.07. 50/50 BTC–ETH buy-and-hold liquidation value: $161.84.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-27 12:07 UTC** · Target interval: 1 minute.
Worker started: **2026-12-27 11:41 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/52103143316) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/5c7df3ca6499b1df033dd9d4cf895e54315a9cd0)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
