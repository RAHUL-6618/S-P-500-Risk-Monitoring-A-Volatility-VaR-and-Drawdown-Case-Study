# S&P 500 VaR and Drawdown Analysis

A small market risk case study on the S&P 500 index, covering volatility, Value at Risk breaches, and drawdown from 2015 to present.

## What this does

Pulls daily S&P 500 price data (ticker ^GSPC) from Yahoo Finance and builds a basic risk monitoring view on top of it:

- Computes daily log returns and their descriptive statistics (skewness, kurtosis)
- Calculates 21-day rolling volatility
- Sets a 95% Value at Risk threshold from the historical return distribution and flags breach days
- Tracks drawdown from the running peak to measure cumulative loss, not just day-to-day volatility
- Visualizes all of the above, including a year-by-year breach count to compare stress periods directly

## Feature Engineering

**Log return**

r_t = ln(P_t / P_(t-1))

Where `P_t` is the closing price on day `t`. Log returns are used instead of simple returns because they're additive over time and better approximate a stable distribution for statistical testing.

**21-day rolling volatility**

σ_21,t = std(r_(t-20), r_(t-19), ..., r_t)

A trailing 21-trading-day (roughly one month) standard deviation of log returns, recalculated at every point in time.

**Value at Risk (95%)**

VaR_95 = 5th percentile of {r_1, r_2, ..., r_n}

The historical log return value below which only 5% of all observed daily returns fall. A day is flagged as a **breach** if:

r_t < VaR_95

**Drawdown from running peak**

M_t = max(P_1, P_2, ..., P_t)
D_t = (P_t / M_t) - 1

Where `M_t` is the running maximum (all-time high) price up to day `t`, and `D_t` expresses how far the current price sits below that peak, as a negative percentage.

## Key findings

- Daily log returns show negative skew (-0.65) and high excess kurtosis (15.82), confirming fat tails, extreme moves happen far more often than a normal distribution would predict
- 21-day rolling volatility peaks on 2020-04-06, during the COVID crash
- 2022 had more VaR breach days (33) than 2020 (31), even though 2020 is generally remembered as the bigger crisis
- The COVID crash produced the deepest single drawdown (-34%) but recovered quickly, while the 2022 decline was shallower (-25%) but stayed underwater for much longer

## Files

- `sp500-risk-monitoring.ipynb` — full analysis notebook
- `sp500_2015_present.csv` — cached dataset (optional, lets you rerun without hitting yfinance again)

## Requirements
