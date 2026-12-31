# Volatility Factor

Tests whether S&P 500 stocks with low idiosyncratic volatility (price swings not explained by the market) earn better risk-adjusted returns than stocks with high volatility.

## Method

- **Data:** about 156,000 monthly stock records, 2000 to 2025
- **Volatility:** rolling 60-month CAPM regressions for each stock, using only past data
- **Factor:** each month, stocks are sorted into five equal groups. The factor is the lowest-volatility group minus the highest.
- **Tests:** CAPM alpha and Fama-MacBeth regressions with Newey-West standard errors
- **Checks:** raw returns against two winsorization cut-offs, plus crisis months only

## Results

| Returns used | Monthly CAPM alpha | p-value |
|---|---:|---:|
| Raw | 0.32% | 0.17 |
| Winsorized 1% / 99% (main) | 0.50% | 0.024 |
| Winsorized 5% / 95% | 0.51% | 0.008 |

The result depends on how extreme returns are handled, and the Fama-MacBeth premium is not significant in any version. We don't treat this as strong evidence of a reliable premium.

## Running it

Needs Python 3.11 or newer with `pandas`, `numpy`, `matplotlib` and `jupyter`. The input files are not included because the stock data comes from CRSP.
