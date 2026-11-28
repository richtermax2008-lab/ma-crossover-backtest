# 50/200-Day Moving-Average Crossover Backtest (SPY, 2015–2026)

**Question:** could a simple trend-following rule have beaten just buying the S&P 500 and holding it?

I backtested the classic 50/200-day moving-average crossover on SPY in Python, with a one-day execution delay and transaction costs, and compared it with buy-and-hold over the same period.

## The strategy

- **50-day average above the 200-day:** the trend is up, so be invested in SPY.
- **50-day average below the 200-day:** the trend is down, so hold cash.

## Method

1. **Data:** daily SPY prices from January 2015 to November 2026 via `yfinance` (dividend- and split-adjusted).
2. **Indicators:** 50- and 200-day simple moving averages of the close.
3. **Signals:** 1 = invested, 0 = cash. Signals are shifted by one day (`signal.shift(1)`), because a crossover is only known after the close, so it can only be traded the next day. This avoids lookahead bias.
4. **Fair start:** both strategies start on 16 Oct 2015, the first day the 200-day average exists, with $10,000 each.
5. **Costs:** 0.1% per trade.
6. **Metrics:** final value, annualised return, maximum drawdown, and Sharpe ratio (annualised with √252; risk-free rate ignored).

## Results (16 Oct 2015 – Nov 2026)

| | Buy & hold | 50/200 crossover |
|---|---|---|
| $10,000 becomes | $42,345 | $25,066 (after costs) |
| Return per year | ~13.9% | ~8.6% |
| Max drawdown (whole period) | −33.7% | −33.7% |
| Max drawdown in 2022 | −24.5% | −12.9% |
| Sharpe ratio | 0.82 | 0.63 |
| Number of trades | 1 | 11 |

## Key findings

- **The crossover underperformed buy-and-hold** by about 5 percentage points a year, with a lower Sharpe ratio.
- **The problem was lag, not costs.** Eleven trades cost only about 1%. But the signal sold after drops and bought back after recoveries: in 4 of its 5 exits, it bought back at a higher price than it sold.
- **It didn't protect against the biggest crash.** COVID (Feb–Mar 2020) happened too fast; the sell signal came on 31 March, a week after the bottom, so the strategy took the full −33.7% and then missed a 23.5% rebound.
- **It did help in a slow bear market.** In 2022 it sat in cash from March and halved the drawdown (−12.9% vs −24.5%).

**Conclusion:** trend-following helps in slow, grinding declines but loses in V-shaped crashes and choppy markets. Over this decade, a mostly rising US market with fast recoveries, it was clearly worse than buy-and-hold.

## Limitations and next steps

- One asset, one period, one pair of windows. Next: test other windows (e.g. 20/100), other assets, and other periods (e.g. 2000–2015).
- Cash earns 0% here; adding the risk-free rate would help the strategy slightly, especially in 2023–2025.
- Sharpe ratio ignores the risk-free rate.

## How to run

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Then open `ma_crossover_backtest.ipynb` in VS Code or Jupyter and run all cells.

Built with Python 3.15, pandas, yfinance and matplotlib.
