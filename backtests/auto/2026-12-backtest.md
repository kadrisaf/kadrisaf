# Signal backtest -- 2026-12-02

148 currently-compliant symbols, 3 years of daily bars, entry at the signal day's close, 5-day max hold, exit slippage 0.1% on stop/time-stop exits. Live default = 2.0x stop / 3.0x target.

## Signal days (full filter) -- by stop/target multiples

| Stop x ATR / Target x ATR | Trades | Win rate | Avg ret | Median | Avg win / loss | Profit factor | % stop/target/time |
|---|---|---|---|---|---|---|---|
| 1.0 / 1.5 | 2514 | 47.2% | +0.06% | -0.52% | +3.39% / -2.92% | 1.04 | 45.6/34.3/20.1 |
| 1.5 / 2.25 | 2341 | 50.4% | +0.13% | +0.08% | +3.73% / -3.52% | 1.08 | 32.8/19.9/47.3 |
| 2.0 / 3.0 (live) | 2280 | 52.5% | +0.23% | +0.29% | +3.83% / -3.75% | 1.13 | 22.0/11.1/66.8 |
| 1.5 / 3.0 | 2316 | 50.1% | +0.21% | +0.02% | +3.90% / -3.51% | 1.12 | 32.9/10.7/56.4 |
| 1.0 / 3.0 | 2400 | 43.7% | +0.19% | -1.21% | +4.14% / -2.88% | 1.12 | 47.4/10.2/42.4 |

## Any-day baseline (enter every day, same exits) -- is the filter adding anything?

| Stop x ATR / Target x ATR | Trades | Win rate | Avg ret | Median | Avg win / loss | Profit factor | % stop/target/time |
|---|---|---|---|---|---|---|---|
| 1.0 / 1.5 | 26063 | 46.6% | +0.07% | -0.66% | +3.53% / -2.95% | 1.04 | 44.8/30.6/24.6 |
| 1.5 / 2.25 | 21257 | 49.6% | +0.15% | -0.03% | +3.82% / -3.49% | 1.08 | 29.2/16.4/54.4 |
| 2.0 / 3.0 (live) | 19580 | 50.8% | +0.16% | +0.10% | +3.80% / -3.62% | 1.09 | 18.2/7.7/74.1 |
| 1.5 / 3.0 | 20587 | 49.3% | +0.17% | -0.06% | +3.88% / -3.45% | 1.1 | 29.2/7.5/63.4 |
| 1.0 / 3.0 | 23125 | 43.2% | +0.12% | -1.24% | +4.10% / -2.92% | 1.07 | 46.8/7.3/45.9 |

## Regime split: live parameters, by trend regime at entry

| Stop x ATR / Target x ATR | Trades | Win rate | Avg ret | Median | Avg win / loss | Profit factor | % stop/target/time |
|---|---|---|---|---|---|---|---|
| above own 200d SMA | 1917 | 52.2% | +0.21% | +0.27% | +3.77% / -3.68% | 1.12 | 22.1/11.2/66.7 |
| below own 200d SMA | 363 | 54.0% | +0.32% | +0.45% | +4.10% / -4.13% | 1.17 | 21.5/11.0/67.5 |
| SPY above 200d SMA | 2198 | 52.6% | +0.23% | +0.29% | +3.80% / -3.75% | 1.13 | 21.7/11.1/67.2 |
| SPY below 200d SMA | 80 | 48.8% | +0.32% | -0.22% | +4.57% / -3.93% | 1.16 | 30.0/11.2/58.8 |

A regime where the signal loses money is a reason to stand aside, not to re-tune. Small per-regime samples first: check n before believing a split.

## Stability: live parameters, first vs second half of the signal trades (by date)

| Stop x ATR / Target x ATR | Trades | Win rate | Avg ret | Median | Avg win / loss | Profit factor | % stop/target/time |
|---|---|---|---|---|---|---|---|
| first half | 1140 | 51.1% | +0.03% | +0.11% | +3.35% / -3.44% | 1.02 | 23.1/10.4/66.5 |
| second half | 1140 | 53.9% | +0.43% | +0.42% | +4.28% / -4.08% | 1.23 | 21.0/11.8/67.2 |

## Caveats (read before trusting any number above)

- **Look-ahead:** compliance uses today's fundamentals for every historical day.
- **Survivorship:** the universe is today's large caps, many chosen after big runs; that flatters any long-only test.
- **Correlation:** trades on the same days across symbols are not independent, so the real sample is smaller than the trade count.
- **Multiple comparisons:** five stop/target cells were tried; the best-looking one is partly luck. Do not re-tune the live parameters on this table alone.
- **Costs:** only exit slippage is modelled (no spread/fees/FX/tax; Trade Republic charges 1 EUR per order).
- **Execution:** entry at the signal day's close is an idealisation; the live report is read the next morning.
- Skipped (no data / too short): FTG.VI, BSP.
