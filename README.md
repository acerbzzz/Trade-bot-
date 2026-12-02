# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-02 12:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 66 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $59,960.10 | Waiting | Waiting | Waiting | Entry signal |
| ETH/USD | $1,679.72 | Waiting | Waiting | Waiting | Entry signal |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 20 | $-7.01 | Yes | $-2.11 |
| reversion | 33 | $-1.14 | Yes | $-0.08 |
| breakout | 25 | $-5.77 | Pending | — |
| momentum | 30 | $-10.25 | Yes | $+0.40 |
| relative_strength | 8 | $-1.53 | Pending | — |
| vwap_pullback | 54 | $-17.78 | Pending | — |
| failed_breakdown | 38 | $-8.53 | Yes | $-0.44 |
| grok_pullback | 33 | $-16.56 | Pending | — |
| grok_squeeze | 15 | $-10.39 | Pending | — |
| grok_supertrend | 21 | $+5.78 | Yes | $+0.00 |
| grok_stochastic | 13 | $-4.39 | Yes | $+0.00 |
| grok_confluence | 23 | $-0.51 | Yes | $-0.83 |

Relative strength trial equity: $199.26. 50/50 BTC–ETH buy-and-hold liquidation value: $181.42.

Validation leader: momentum

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-02 12:07 UTC** · Target interval: 1 minute.
Worker started: **2026-12-02 11:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/46866872001) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/f88750438b5185718d11f6d463d9a6a1cf53a5db)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
