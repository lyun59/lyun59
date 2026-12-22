# Pei-Yun (Doris) Lee

I'm studying for an MS in Financial Engineering at NYU Tandon (expected December 2027), after a BS in Quantitative Finance at National Tsing Hua University in Taiwan. I work on derivatives and volatility research: implied-volatility smiles, hedging, and backtests that hold up out of sample and after trading costs.

Looking for quantitative research and trading internships · [LinkedIn](https://www.linkedin.com/in/pei-yun-lee59/)

## Projects

**[Taiwan Derivatives Relative Value](https://github.com/lyun59/taiwan-derivatives-relative-value)**: intraday research on Taiwan's derivatives market, built from public tick data. It grew out of my 2025 quantitative research internship in Taipei and was rewritten from scratch.

- **TAIEX option (TXO) smile mean reversion:**
  - implied vols synchronized to the second;
  - robust smile fits;
  - a minimum-variance delta hedge with micro futures;
  - an 864-configuration search with a deflated Sharpe ratio.

  The signal is real before costs, but flat out of sample after fees and taxes.
- **TSMC across the TWSE, TAIFEX and the NYSE:** the ADR's overnight move explains about half of the variance of the Taipei opening gap.

**[SPX Overnight Volatility Arbitrage via SABR Smile Fitting](https://github.com/lyun59/spx-sabr-volatility-arbitrage)**: S&P 500 option smiles fitted daily with SABR and traded overnight with a delta hedge. I reproduce my course project exactly, then audit and rebuild it.

- **The audit:** the original backtest paired implied vols with the wrong strikes and filled at stale last-trade prices. With next-day fills, its Sharpe ratio falls from 19 to 1.5.
- **The rebuild:** put–call-parity forwards, robust SABR calibration, noise and placebo benchmarks, and an out-of-sample test after costs.

**[Computational Finance in C++](https://github.com/lyun59/computational-finance-cpp)**: coursework for NYU's Financial Computing (FRE-GY 6883).

- **Pricing programs:** twelve tested C++ programs, from binomial trees to Monte Carlo with a control variate.
- **Team project:** my part of a five-person Russell 3000 earnings event study, the market-data client.

## Toolkit

Python (NumPy, pandas, SciPy, Matplotlib, pytest) · C/C++ · R · SQL · MATLAB · Git and GitHub Actions
