# Equal-Weight S&P 500 Strategy & Backtest

Builds an equal-weight S&P 500 portfolio and backtests it against
the market-cap-weighted index (SPY) and the real equal-weight ETF (RSP)
over 10 years with quarterly rebalancing.

## Results
![Results](image.png)

## What I built
- Pulled S&P 500 constituents from Wikipedia and prices via yfinance
- Calculated position sizes for a given portfolio size
- Backtested with quarterly rebalancing; measured CAGR, volatility,
  Sharpe ratio, and max drawdown

## Background
Started from a freeCodeCamp algorithmic trading tutorial, then updated
it (the original IEX Cloud API was shut down; replaced deprecated pandas
methods) and extended it with the backtest.

## Limitations
- Survivorship bias: uses today's constituents for the past 10 years
- No transaction costs; simplified Sharpe (no risk-free rate)

## How to run
pip install -r requirements.txt
Then open equal_weight.ipynb and run all cells.