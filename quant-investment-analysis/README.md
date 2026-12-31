# Quantitative Investment Analysis

Three team studies on stock factors, mutual fund fees and real estate, written in Python. Each notebook has its results and charts saved inside.

| Study | Question | What we found |
|---|---|---|
| [Volatility Factor](Volatility%20Factor) | Do low-volatility S&P 500 stocks earn better risk-adjusted returns? | About 0.50% a month of CAPM alpha after limiting extreme returns (p = 0.024), but not significant with raw returns (p = 0.17). Fama-MacBeth tests show no reliable premium. |
| [Mutual Funds](Mutual%20Funds) | Do four large US growth funds earn enough to justify their fees? | Over 1993 to 2025, three of the four did. For two of those three, this has not held since 2009. |
| [Real Estate](Real%20Estate) | Does Canadian real estate protect a pension fund from inflation? | Housing grew faster than inflation from 2001 to 2025, but did not move with it (correlation about 0). |

## Credits

This is team work, and the notebooks were written by the whole team. The full commit history is in the [original team repository](https://github.com/Chara1236/CFM301).

My coding work in the commit history includes the volatility factor model and the winsorization (limiting extreme returns) in the Volatility Factor study.

## Data

Some data is not included because it can't be shared publicly:

- **Volatility Factor:** the stock data comes from CRSP, which needs a licence.
- **Real Estate:** the Teranet house price index has to be downloaded from housepriceindex.ca under its terms of use.

Those two notebooks need the missing files to run again, but their saved results can be read here. The Mutual Funds notebook runs with the files in this repository.
