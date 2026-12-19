# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-19 14:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $47,263.90 | Waiting | Waiting | Waiting | Entry signal |
| ETH/USD | $1,562.14 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 37 | $-9.11 | Yes | $+3.75 |
| reversion | 71 | $-4.38 | Yes | $+3.56 |
| breakout | 51 | $-0.79 | Yes | $-2.63 |
| momentum | 65 | $-16.77 | Yes | $-3.15 |
| relative_strength | 17 | $+5.90 | Yes | $+3.75 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-0.26 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 27 | $-8.31 | Pending | — |
| grok_supertrend | 42 | $-2.89 | Yes | $-1.50 |
| grok_stochastic | 34 | $+0.44 | Yes | $+5.26 |
| grok_confluence | 39 | $-4.91 | Yes | $-1.24 |

Relative strength trial equity: $205.90. 50/50 BTC–ETH buy-and-hold liquidation value: $155.84.

Validation leader: grok_stochastic

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-19 14:14 UTC** · Target interval: 1 minute.
Worker started: **2026-12-19 13:11 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/50484356737) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/53a29e801fdc3adc3604ab9ecdb5cc3f4cb85591)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
