# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-27 02:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $49,148.40 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,575.40 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 46 | $-11.06 | Yes | $+3.75 |
| reversion | 83 | $-0.28 | Yes | $+0.35 |
| breakout | 66 | $+0.87 | Yes | $+2.88 |
| momentum | 76 | $-19.05 | Yes | $-0.84 |
| relative_strength | 21 | $+5.07 | Yes | $-1.50 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-0.37 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 35 | $-8.27 | Pending | — |
| grok_supertrend | 52 | $+0.26 | Yes | $+2.22 |
| grok_stochastic | 41 | $-0.86 | Yes | $-0.48 |
| grok_confluence | 54 | $-6.00 | Yes | $+2.22 |

Relative strength trial equity: $205.07. 50/50 BTC–ETH buy-and-hold liquidation value: $159.63.

Validation leader: trend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-27 02:34 UTC** · Target interval: 1 minute.
Worker started: **2026-12-27 01:12 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/52036289170) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/9deb490061191a4613f3e82bbbd4a7f8c5c00ffb)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
