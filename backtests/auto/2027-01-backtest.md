# Signal backtest -- 2027-01-01

146 currently-compliant symbols, 3 years of daily bars, entry at the signal day's close, 5-day max hold, exit slippage 0.1% on stop/time-stop exits. Live default = 2.0x stop / 3.0x target.

## Signal days (full filter) -- by stop/target multiples

| Stop x ATR / Target x ATR | Trades | Win rate | Avg ret | Median | Avg win / loss | Profit factor | % stop/target/time |
|---|---|---|---|---|---|---|---|
| 1.0 / 1.5 | 2498 | 46.9% | +0.03% | -0.57% | +3.38% / -2.93% | 1.02 | 45.6/33.7/20.7 |
| 1.5 / 2.25 | 2326 | 50.1% | +0.10% | +0.02% | +3.72% / -3.53% | 1.06 | 32.8/19.5/47.7 |
| 2.0 / 3.0 (live) | 2265 | 52.1% | +0.20% | +0.25% | +3.83% / -3.74% | 1.11 | 22.1/11.1/66.8 |
| 1.5 / 3.0 | 2300 | 49.9% | +0.17% | -0.02% | +3.88% / -3.52% | 1.1 | 32.9/10.6/56.5 |
| 1.0 / 3.0 | 2384 | 43.5% | +0.16% | -1.15% | +4.12% / -2.89% | 1.1 | 47.2/10.1/42.7 |

## Any-day baseline (enter every day, same exits) -- is the filter adding anything?

| Stop x ATR / Target x ATR | Trades | Win rate | Avg ret | Median | Avg win / loss | Profit factor | % stop/target/time |
|---|---|---|---|---|---|---|---|
| 1.0 / 1.5 | 25763 | 46.6% | +0.07% | -0.67% | +3.59% / -2.99% | 1.05 | 44.7/30.5/24.8 |
| 1.5 / 2.25 | 20998 | 49.8% | +0.17% | -0.02% | +3.89% / -3.52% | 1.1 | 28.9/16.4/54.6 |
| 2.0 / 3.0 (live) | 19339 | 50.9% | +0.18% | +0.10% | +3.88% / -3.65% | 1.1 | 18.0/7.7/74.2 |
| 1.5 / 3.0 | 20358 | 49.4% | +0.18% | -0.06% | +3.95% / -3.49% | 1.1 | 29.1/7.5/63.5 |
| 1.0 / 3.0 | 22856 | 43.3% | +0.14% | -1.23% | +4.19% / -2.95% | 1.08 | 46.6/7.3/46.1 |

## Regime split: live parameters, by trend regime at entry

| Stop x ATR / Target x ATR | Trades | Win rate | Avg ret | Median | Avg win / loss | Profit factor | % stop/target/time |
|---|---|---|---|---|---|---|---|
| above own 200d SMA | 1914 | 51.8% | +0.18% | +0.20% | +3.77% / -3.68% | 1.1 | 22.3/11.1/66.6 |
| below own 200d SMA | 351 | 53.6% | +0.30% | +0.49% | +4.09% / -4.08% | 1.16 | 21.1/11.1/67.8 |
| SPY above 200d SMA | 2151 | 52.2% | +0.21% | +0.27% | +3.83% / -3.75% | 1.12 | 21.8/11.3/66.9 |
| SPY below 200d SMA | 112 | 50.0% | +0.04% | -0.10% | +3.78% / -3.70% | 1.02 | 27.7/8.0/64.3 |

A regime where the signal loses money is a reason to stand aside, not to re-tune. Small per-regime samples first: check n before believing a split.

## Stability: live parameters, first vs second half of the signal trades (by date)

| Stop x ATR / Target x ATR | Trades | Win rate | Avg ret | Median | Avg win / loss | Profit factor | % stop/target/time |
|---|---|---|---|---|---|---|---|
| first half | 1132 | 50.8% | +0.02% | +0.11% | +3.40% / -3.47% | 1.01 | 23.1/10.4/66.5 |
| second half | 1133 | 53.3% | +0.37% | +0.35% | +4.23% / -4.03% | 1.2 | 21.2/11.7/67.1 |

## Caveats (read before trusting any number above)

- **Look-ahead:** compliance uses today's fundamentals for every historical day.
- **Survivorship:** the universe is today's large caps, many chosen after big runs; that flatters any long-only test.
- **Correlation:** trades on the same days across symbols are not independent, so the real sample is smaller than the trade count.
- **Multiple comparisons:** five stop/target cells were tried; the best-looking one is partly luck. Do not re-tune the live parameters on this table alone.
- **Costs:** only exit slippage is modelled (no spread/fees/FX/tax; Trade Republic charges 1 EUR per order).
- **Execution:** entry at the signal day's close is an idealisation; the live report is read the next morning.
- Skipped (no data / too short): FTG.VI, BSP.
