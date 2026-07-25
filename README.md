# Diversification Across Market Regimes: How Many Stocks Are Enough?

Code and analysis for my MSc dissertation examining whether the number of stocks
required for effective diversification changes across different market regimes
between 2000 and 2026.

**MSc in Business Analytics — Trinity Business School, Trinity College Dublin**
Author: Eduardo Andrés Dada Lara · Supervisor: Nicholas Danks · July 2026

---

## Overview

Using daily price data for S&P 500 constituents, equally weighted portfolios of
1 to 100 randomly selected stocks are constructed through Monte Carlo simulation
(100 simulations at each portfolio size) for six retrospectively defined market
regimes. For each regime the analysis estimates:

- the smallest portfolio size (**N\***) that achieves 95% of the volatility
  reduction observed between a 1-stock and a 100-stock portfolio, and
- the average pairwise correlation between stocks, as an explanatory measure.

The study tests the hypothesis that N\* increases with a regime's average pairwise
correlation. It finds instead that N\* is close to constant (17–27 stocks) across
all six regimes, while the level of residual risk at which diversification is
exhausted varies by roughly a factor of 2.7.

The six market regimes are:

| Regime | Period |
|---|---|
| Dot-Com Crash & Early Recession | Mar 2000 – Sep 2002 |
| Recovery & Credit Expansion | Oct 2002 – Oct 2007 |
| Global Financial Crisis | Nov 2007 – Jun 2009 |
| Post-GFC Recovery & QE Era | Jul 2009 – Dec 2021 |
| Inflation & Rate-Hike Regime | Jan 2022 – Oct 2022 |
| AI & Soft-Landing Market | Nov 2022 – May 2026 |

## Repository contents

| File | Description |
|---|---|
| `FinalDissertation1.ipynb` | Main analysis notebook: data cleaning, regime definition, portfolio simulation, and all figures and tables reported in the dissertation. |
| `README.md` | This file. |

## Data

The data is **not** included in this repository because the price file exceeds
GitHub's file-size limit. It is publicly available from Kaggle:

- **Dataset:** *S&P 500 Stocks: 25 Years of Data* (Kaggle, 2026).
- **Files used:** `sp500_stocks.csv` (daily OHLCV by ticker) and
  `sp500_companies.csv` (ticker → sector mapping).
- **Coverage:** March 2000 – May 2026 (2,928,143 daily observations).

> **Note on survivorship bias.** The dataset contains only firms that were
> S&P 500 constituents at the end of the sample period, so firms that were
> delisted, acquired, or went bankrupt during the period (e.g. Lehman Brothers,
> Enron, WorldCom) are excluded. Results should be read as reflecting the
> diversification characteristics of surviving firms. This is discussed in
> Section 3.1.1 and Section 5.1 of the dissertation.

## Reproducing the results

The notebook was developed in Google Colab and reads the data from `/content/`.

1. Download `sp500_stocks.csv` and `sp500_companies.csv` from the Kaggle dataset above.
2. Place both files where the notebook expects them:
   - **Colab:** upload them to `/content/` (the paths used in the notebook), or
   - **Local:** edit the two `pd.read_csv(...)` paths near the top of the notebook
     to point at your local copies.
3. Run the cells in order from top to bottom.


