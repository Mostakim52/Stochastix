# Stochastix Research Report
_Generated 2026-12-07 17:59 UTC - run `20261207-175920_0ff4a9`_

> **Disclaimer:** educational software. Not investment advice. Markets are close to 
> efficient; any edge shown in-sample can vanish. Never trade real money on a demo model.

## Data

- Universe: AAPL, MSFT, NVDA, AMZN, GOOGL, META, TSLA, JPM, XOM, SPY
- History: 2015-01-02 to 2026-12-07
- Features: 17 engineered per (date, ticker)

## Model quality (purged walk-forward CV)

| Horizon | Best model | RMSE | Dir. accuracy | Info coeff | Obs |
|---|---|---|---|---|---|
| 1d | drift | 0.02404 | 52.9% | -0.000 | 28000 |
| 5d | drift | 0.05186 | 56.2% | +0.000 | 27960 |
| 21d | drift | 0.10713 | 61.5% | +0.000 | 27800 |

## Forecasts

### 1-day horizon

| Ticker | Last close | Forecast price | Expected return | 95% band | Direction |
|---|---|---|---|---|---|
| AAPL | $346.26 | $346.56 | 0.09% | $330.53 - $363.37 | up |
| AMZN | $254.68 | $254.90 | 0.09% | $243.10 - $267.26 | up |
| GOOGL | $288.64 | $288.89 | 0.09% | $275.52 - $302.90 | up |
| JPM | $314.72 | $314.99 | 0.09% | $300.42 - $330.27 | up |
| META | $651.55 | $652.11 | 0.09% | $621.94 - $683.75 | up |
| MSFT | $450.66 | $451.05 | 0.09% | $430.18 - $472.93 | up |
| NVDA | $129.45 | $129.56 | 0.09% | $123.57 - $135.85 | up |
| SPY | $719.21 | $719.83 | 0.09% | $686.53 - $754.75 | up |
| TSLA | $365.92 | $366.24 | 0.09% | $349.29 - $384.00 | up |
| XOM | $162.70 | $162.84 | 0.09% | $155.30 - $170.74 | up |

### 5-day horizon

| Ticker | Last close | Forecast price | Expected return | 95% band | Direction |
|---|---|---|---|---|---|
| AAPL | $346.26 | $347.78 | 0.44% | $314.02 - $385.18 | up |
| AMZN | $254.68 | $255.80 | 0.44% | $230.96 - $283.30 | up |
| GOOGL | $288.64 | $289.91 | 0.44% | $261.77 - $321.08 | up |
| JPM | $314.72 | $316.10 | 0.44% | $285.42 - $350.09 | up |
| META | $651.55 | $654.42 | 0.44% | $590.89 - $724.78 | up |
| MSFT | $450.66 | $452.64 | 0.44% | $408.70 - $501.31 | up |
| NVDA | $129.45 | $130.02 | 0.44% | $117.40 - $144.00 | up |
| SPY | $719.21 | $722.37 | 0.44% | $652.25 - $800.04 | up |
| TSLA | $365.92 | $367.53 | 0.44% | $331.85 - $407.05 | up |
| XOM | $162.70 | $163.41 | 0.44% | $147.55 - $180.98 | up |

### 21-day horizon

| Ticker | Last close | Forecast price | Expected return | 95% band | Direction |
|---|---|---|---|---|---|
| AAPL | $346.26 | $352.64 | 1.84% | $285.28 - $435.91 | up |
| AMZN | $254.68 | $259.37 | 1.84% | $209.83 - $320.61 | up |
| GOOGL | $288.64 | $293.96 | 1.84% | $237.81 - $363.37 | up |
| JPM | $314.72 | $320.52 | 1.84% | $259.30 - $396.20 | up |
| META | $651.55 | $663.56 | 1.84% | $536.81 - $820.24 | up |
| MSFT | $450.66 | $458.97 | 1.84% | $371.30 - $567.34 | up |
| NVDA | $129.45 | $131.84 | 1.84% | $106.65 - $162.96 | up |
| SPY | $719.21 | $732.47 | 1.84% | $592.56 - $905.41 | up |
| TSLA | $365.92 | $372.67 | 1.84% | $301.48 - $460.66 | up |
| XOM | $162.70 | $165.70 | 1.84% | $134.05 - $204.82 | up |

## Recommended portfolios

| Scheme | AAPL | AMZN | GOOGL | JPM | META | MSFT | NVDA | SPY | TSLA | XOM | Exp. return | Exp. vol | Sharpe |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **max_sharpe** | 14.8% ($14,789) | 4.4% ($4,438) | 5.2% ($5,157) | 12.9% ($12,940) | 1.7% ($1,661) | 5.5% ($5,511) | 0.0% ($0) | 27.7% ($27,711) | 0.0% ($0) | 27.8% ($27,793) | 24.51% | 12.10% | 1.86 |
| **min_variance** | 14.8% ($14,789) | 4.4% ($4,439) | 5.2% ($5,157) | 12.9% ($12,939) | 1.7% ($1,661) | 5.5% ($5,511) | 0.0% ($0) | 27.7% ($27,711) | 0.0% ($0) | 27.8% ($27,793) | 24.51% | 12.10% | 1.86 |
| **hrp** | 20.6% ($20,610) | 3.9% ($3,860) | 3.9% ($3,897) | 16.9% ($16,930) | 4.6% ($4,579) | 6.1% ($6,089) | 2.7% ($2,724) | 19.9% ($19,870) | 3.6% ($3,631) | 17.8% ($17,811) | 24.51% | 13.23% | 1.70 |
| **risk_parity** | 12.7% ($12,718) | 7.5% ($7,464) | 7.8% ($7,790) | 12.0% ($12,035) | 6.4% ($6,395) | 8.5% ($8,539) | 4.9% ($4,946) | 11.5% ($11,519) | 5.2% ($5,183) | 23.4% ($23,411) | 24.51% | 13.72% | 1.64 |

## Walk-forward backtest (out-of-sample predictions)

| Scheme | CAGR | Vol | Sharpe | MaxDD | Calmar | Turnover/trade | Excess CAGR vs equal-weight |
|---|---|---|---|---|---|---|---|
| **max_sharpe** | 17.03% | 19.81% | 0.79 | -35.08% | 0.49 | 11.14% | -14.13% |
| **equal_weight** | 31.38% | 25.74% | 1.11 | -35.26% | 0.89 | 6.95% | 0.22% |

## Methodology notes

- Targets are forward log-returns; features use only information
  available at decision time.
- Walk-forward splits purge `embargo_days` between train and test to kill target leakage.
- Covariances use Ledoit-Wolf shrinkage; Black-Litterman blends equilibrium priors
  with model views.
- Backtest costs: 10 bps of traded value per rebalance.