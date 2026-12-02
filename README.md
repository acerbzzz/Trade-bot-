# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-02 08:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 1 | 65 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $60,298.90 | Waiting | Waiting | Entry signal | Waiting |
| ETH/USD | $1,685.68 | Waiting | Waiting | Entry signal | In position |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 20 | $-7.01 | Yes | $-2.11 |
| reversion | 33 | $-1.14 | Yes | $-0.08 |
| breakout | 24 | $-4.70 | Pending | — |
| momentum | 29 | $-9.54 | Yes | $+0.40 |
| relative_strength | 8 | $-1.53 | Pending | — |
| vwap_pullback | 54 | $-17.78 | Pending | — |
| failed_breakdown | 38 | $-8.53 | Yes | $-0.44 |
| grok_pullback | 32 | $-15.75 | Pending | — |
| grok_squeeze | 15 | $-10.39 | Pending | — |
| grok_supertrend | 20 | $+7.33 | Yes | $+0.00 |
| grok_stochastic | 13 | $-4.39 | Yes | $+0.00 |
| grok_confluence | 22 | $+1.00 | Yes | $-0.83 |

Relative strength trial equity: $200.24. 50/50 BTC–ETH buy-and-hold liquidation value: $182.26.

Validation leader: momentum

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-02 08:28 UTC** · Target interval: 1 minute.
Worker started: **2026-12-02 08:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/46837393780) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/7fc6e084e07e8db64b9184cf435569ef6a403344)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
