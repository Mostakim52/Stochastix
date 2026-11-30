# Stochastix Research Report
_Generated 2026-11-30 17:55 UTC - run `20261130-175508_1a635e`_

> **Disclaimer:** educational software. Not investment advice. Markets are close to 
> efficient; any edge shown in-sample can vanish. Never trade real money on a demo model.

## Data

- Universe: AAPL, MSFT, NVDA, AMZN, GOOGL, META, TSLA, JPM, XOM, SPY
- History: 2015-01-02 to 2026-11-30
- Features: 17 engineered per (date, ticker)

## Model quality (purged walk-forward CV)

| Horizon | Best model | RMSE | Dir. accuracy | Info coeff | Obs |
|---|---|---|---|---|---|
| 1d | drift | 0.02393 | 52.8% | +0.000 | 27950 |
| 5d | drift | 0.05178 | 56.2% | +0.000 | 27910 |
| 21d | drift | 0.10700 | 61.5% | +0.000 | 27750 |

## Forecasts

### 1-day horizon

| Ticker | Last close | Forecast price | Expected return | 95% band | Direction |
|---|---|---|---|---|---|
| AAPL | $354.88 | $355.19 | 0.09% | $338.82 - $372.35 | up |
| AMZN | $257.40 | $257.63 | 0.09% | $245.75 - $270.07 | up |
| GOOGL | $292.00 | $292.26 | 0.09% | $278.79 - $306.38 | up |
| JPM | $325.00 | $325.29 | 0.09% | $310.30 - $341.00 | up |
| META | $632.99 | $633.55 | 0.09% | $604.35 - $664.16 | up |
| MSFT | $492.11 | $492.54 | 0.09% | $469.84 - $516.34 | up |
| NVDA | $151.40 | $151.53 | 0.09% | $144.55 - $158.85 | up |
| SPY | $734.55 | $735.20 | 0.09% | $701.32 - $770.72 | up |
| TSLA | $411.68 | $412.05 | 0.09% | $393.06 - $431.95 | up |
| XOM | $162.92 | $163.06 | 0.09% | $155.55 - $170.94 | up |

### 5-day horizon

| Ticker | Last close | Forecast price | Expected return | 95% band | Direction |
|---|---|---|---|---|---|
| AAPL | $354.88 | $356.44 | 0.44% | $321.86 - $394.72 | up |
| AMZN | $257.40 | $258.53 | 0.44% | $233.46 - $286.30 | up |
| GOOGL | $292.00 | $293.28 | 0.44% | $264.84 - $324.79 | up |
| JPM | $325.00 | $326.43 | 0.44% | $294.77 - $361.49 | up |
| META | $632.99 | $635.78 | 0.44% | $574.11 - $704.07 | up |
| MSFT | $492.11 | $494.28 | 0.44% | $446.33 - $547.37 | up |
| NVDA | $151.40 | $152.07 | 0.44% | $137.32 - $168.40 | up |
| SPY | $734.55 | $737.78 | 0.44% | $666.22 - $817.03 | up |
| TSLA | $411.68 | $413.50 | 0.44% | $373.39 - $457.91 | up |
| XOM | $162.92 | $163.64 | 0.44% | $147.76 - $181.21 | up |

### 21-day horizon

| Ticker | Last close | Forecast price | Expected return | 95% band | Direction |
|---|---|---|---|---|---|
| AAPL | $354.88 | $361.46 | 1.85% | $292.45 - $446.74 | up |
| AMZN | $257.40 | $262.17 | 1.85% | $212.12 - $324.03 | up |
| GOOGL | $292.00 | $297.42 | 1.85% | $240.64 - $367.59 | up |
| JPM | $325.00 | $331.03 | 1.85% | $267.83 - $409.13 | up |
| META | $632.99 | $644.73 | 1.85% | $521.65 - $796.85 | up |
| MSFT | $492.11 | $501.24 | 1.85% | $405.55 - $619.50 | up |
| NVDA | $151.40 | $154.21 | 1.85% | $124.77 - $190.59 | up |
| SPY | $734.55 | $748.17 | 1.85% | $605.34 - $924.70 | up |
| TSLA | $411.68 | $419.32 | 1.85% | $339.27 - $518.26 | up |
| XOM | $162.92 | $165.94 | 1.85% | $134.26 - $205.10 | up |

## Recommended portfolios

| Scheme | AAPL | AMZN | GOOGL | JPM | META | MSFT | NVDA | SPY | TSLA | XOM | Exp. return | Exp. vol | Sharpe |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **max_sharpe** | 15.0% ($14,985) | 4.5% ($4,536) | 5.0% ($4,998) | 12.9% ($12,875) | 1.7% ($1,742) | 5.9% ($5,854) | 0.0% ($0) | 27.5% ($27,480) | 0.0% ($0) | 27.5% ($27,529) | 24.67% | 12.10% | 1.87 |
| **min_variance** | 15.0% ($14,985) | 4.5% ($4,538) | 5.0% ($4,998) | 12.9% ($12,873) | 1.7% ($1,742) | 5.9% ($5,854) | 0.0% ($0) | 27.5% ($27,480) | 0.0% ($0) | 27.5% ($27,530) | 24.67% | 12.10% | 1.87 |
| **hrp** | 20.5% ($20,544) | 3.9% ($3,882) | 4.0% ($3,991) | 16.7% ($16,707) | 4.5% ($4,509) | 6.2% ($6,158) | 2.8% ($2,850) | 19.9% ($19,931) | 3.7% ($3,733) | 17.7% ($17,695) | 24.67% | 13.18% | 1.72 |
| **risk_parity** | 12.7% ($12,741) | 7.5% ($7,466) | 7.8% ($7,780) | 12.0% ($11,973) | 6.3% ($6,349) | 8.6% ($8,628) | 5.1% ($5,115) | 11.5% ($11,498) | 5.3% ($5,272) | 23.2% ($23,178) | 24.67% | 13.66% | 1.66 |

## Walk-forward backtest (out-of-sample predictions)

| Scheme | CAGR | Vol | Sharpe | MaxDD | Calmar | Turnover/trade | Excess CAGR vs equal-weight |
|---|---|---|---|---|---|---|---|
| **max_sharpe** | 17.87% | 19.82% | 0.83 | -33.97% | 0.53 | 11.30% | -15.19% |
| **equal_weight** | 31.93% | 25.77% | 1.13 | -35.46% | 0.90 | 6.89% | -1.13% |

## Methodology notes

- Targets are forward log-returns; features use only information
  available at decision time.
- Walk-forward splits purge `embargo_days` between train and test to kill target leakage.
- Covariances use Ledoit-Wolf shrinkage; Black-Litterman blends equilibrium priors
  with model views.
- Backtest costs: 10 bps of traded value per rebalance.