# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-03 00:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $59,172.40 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,655.30 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 20 | $-7.01 | Yes | $-2.11 |
| reversion | 33 | $-1.14 | Yes | $-0.08 |
| breakout | 25 | $-5.77 | Pending | — |
| momentum | 32 | $-11.68 | Yes | $+0.40 |
| relative_strength | 9 | $-3.02 | Pending | — |
| vwap_pullback | 55 | $-18.38 | Pending | — |
| failed_breakdown | 41 | $-11.16 | Yes | $-0.44 |
| grok_pullback | 34 | $-17.93 | Pending | — |
| grok_squeeze | 15 | $-10.39 | Pending | — |
| grok_supertrend | 22 | $+4.24 | Yes | $+0.00 |
| grok_stochastic | 14 | $-3.71 | Yes | $+0.00 |
| grok_confluence | 23 | $-0.51 | Yes | $-0.83 |

Relative strength trial equity: $196.98. 50/50 BTC–ETH buy-and-hold liquidation value: $178.78.

Validation leader: momentum

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-03 00:46 UTC** · Target interval: 1 minute.
Worker started: **2026-12-03 00:32 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/47003975510) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/9df031aabbac87caba2e0b6db078d73f7bfddc30)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
