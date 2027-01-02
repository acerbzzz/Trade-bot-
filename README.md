# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2027-01-02 10:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $47,184.40 | Waiting | Waiting | Entry signal | Waiting |
| ETH/USD | $1,527.39 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 52 | $-13.22 | Yes | $-2.28 |
| reversion | 94 | $-7.32 | Yes | $-1.49 |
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

Relative strength trial equity: $207.34. 50/50 BTC–ETH buy-and-hold liquidation value: $153.85.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2027-01-02 10:39 UTC** · Target interval: 1 minute.
Worker started: **2027-01-02 09:29 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/53275887195) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/bcbe15214c15c7c63fa19578afa9b570a72be993)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
