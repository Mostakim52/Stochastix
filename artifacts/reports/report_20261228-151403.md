# Stochastix Research Report
_Generated 2026-12-28 15:14 UTC - run `20261228-151345_4c80e5`_

> **Disclaimer:** educational software. Not investment advice. Markets are close to 
> efficient; any edge shown in-sample can vanish. Never trade real money on a demo model.

## Data

- Universe: AAPL, MSFT, NVDA, AMZN, GOOGL, META, TSLA, JPM, XOM, SPY
- History: 2015-01-02 to 2026-12-28
- Features: 17 engineered per (date, ticker)

## Model quality (purged walk-forward CV)

| Horizon | Best model | RMSE | Dir. accuracy | Info coeff | Obs |
|---|---|---|---|---|---|
| 1d | drift | 0.02406 | 52.9% | +0.000 | 28140 |
| 5d | drift | 0.05207 | 56.2% | -0.000 | 28100 |
| 21d | drift | 0.10734 | 61.3% | -0.000 | 27940 |

## Forecasts

### 1-day horizon

| Ticker | Last close | Forecast price | Expected return | 95% band | Direction |
|---|---|---|---|---|---|
| AAPL | $344.08 | $344.38 | 0.09% | $328.44 - $361.09 | up |
| AMZN | $274.26 | $274.50 | 0.09% | $261.80 - $287.82 | up |
| GOOGL | $288.79 | $289.04 | 0.09% | $275.67 - $303.07 | up |
| JPM | $311.20 | $311.47 | 0.09% | $297.06 - $326.58 | up |
| META | $729.34 | $729.98 | 0.09% | $696.20 - $765.39 | up |
| MSFT | $464.92 | $465.33 | 0.09% | $443.80 - $487.91 | up |
| NVDA | $140.06 | $140.18 | 0.09% | $133.70 - $146.98 | up |
| SPY | $737.44 | $738.08 | 0.09% | $703.93 - $773.89 | up |
| TSLA | $382.12 | $382.45 | 0.09% | $364.76 - $401.01 | up |
| XOM | $160.80 | $160.95 | 0.09% | $153.50 - $168.75 | up |

### 5-day horizon

| Ticker | Last close | Forecast price | Expected return | 95% band | Direction |
|---|---|---|---|---|---|
| AAPL | $344.08 | $345.59 | 0.44% | $311.93 - $382.88 | up |
| AMZN | $274.26 | $275.46 | 0.44% | $248.64 - $305.18 | up |
| GOOGL | $288.79 | $290.06 | 0.44% | $261.81 - $321.35 | up |
| JPM | $311.20 | $312.56 | 0.44% | $282.12 - $346.29 | up |
| META | $729.34 | $732.54 | 0.44% | $661.20 - $811.57 | up |
| MSFT | $464.92 | $466.96 | 0.44% | $421.49 - $517.35 | up |
| NVDA | $140.06 | $140.67 | 0.44% | $126.97 - $155.85 | up |
| SPY | $737.44 | $740.67 | 0.44% | $668.54 - $820.59 | up |
| TSLA | $382.12 | $383.80 | 0.44% | $346.42 - $425.20 | up |
| XOM | $160.80 | $161.51 | 0.44% | $145.78 - $178.94 | up |

### 21-day horizon

| Ticker | Last close | Forecast price | Expected return | 95% band | Direction |
|---|---|---|---|---|---|
| AAPL | $344.08 | $350.32 | 1.81% | $283.35 - $433.12 | up |
| AMZN | $274.26 | $279.24 | 1.81% | $225.85 - $345.24 | up |
| GOOGL | $288.79 | $294.03 | 1.81% | $237.82 - $363.53 | up |
| JPM | $311.20 | $316.85 | 1.81% | $256.27 - $391.74 | up |
| META | $729.34 | $742.57 | 1.81% | $600.61 - $918.09 | up |
| MSFT | $464.92 | $473.36 | 1.81% | $382.86 - $585.24 | up |
| NVDA | $140.06 | $142.60 | 1.81% | $115.34 - $176.31 | up |
| SPY | $737.44 | $750.82 | 1.81% | $607.28 - $928.28 | up |
| TSLA | $382.12 | $389.05 | 1.81% | $314.67 - $481.01 | up |
| XOM | $160.80 | $163.72 | 1.81% | $132.42 - $202.42 | up |

## Recommended portfolios

| Scheme | AAPL | AMZN | GOOGL | JPM | META | MSFT | NVDA | SPY | TSLA | XOM | Exp. return | Exp. vol | Sharpe |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **max_sharpe** | 14.9% ($14,928) | 5.7% ($5,713) | 3.8% ($3,843) | 13.5% ($13,467) | 1.8% ($1,753) | 3.7% ($3,671) | 0.0% ($0) | 29.0% ($29,043) | 0.0% ($0) | 27.6% ($27,580) | 24.08% | 12.93% | 1.71 |
| **min_variance** | 14.9% ($14,929) | 5.7% ($5,713) | 3.8% ($3,842) | 13.5% ($13,466) | 1.8% ($1,754) | 3.7% ($3,670) | 0.0% ($0) | 29.0% ($29,043) | 0.0% ($0) | 27.6% ($27,581) | 24.08% | 12.93% | 1.71 |
| **hrp** | 20.0% ($20,040) | 5.6% ($5,592) | 5.6% ($5,608) | 17.8% ($17,807) | 5.0% ($5,014) | 7.3% ($7,340) | 2.1% ($2,111) | 15.8% ($15,757) | 3.6% ($3,602) | 17.1% ($17,129) | 24.08% | 14.16% | 1.56 |
| **risk_parity** | 12.7% ($12,734) | 7.7% ($7,732) | 7.8% ($7,830) | 12.2% ($12,151) | 6.7% ($6,657) | 8.3% ($8,307) | 4.9% ($4,912) | 11.5% ($11,468) | 5.6% ($5,572) | 22.6% ($22,636) | 24.08% | 14.71% | 1.50 |

## Walk-forward backtest (out-of-sample predictions)

| Scheme | CAGR | Vol | Sharpe | MaxDD | Calmar | Turnover/trade | Excess CAGR vs equal-weight |
|---|---|---|---|---|---|---|---|
| **max_sharpe** | 16.52% | 19.93% | 0.77 | -34.65% | 0.48 | 11.37% | -15.63% |
| **equal_weight** | 29.79% | 25.79% | 1.06 | -34.67% | 0.86 | 6.79% | -2.37% |

## Methodology notes

- Targets are forward log-returns; features use only information
  available at decision time.
- Walk-forward splits purge `embargo_days` between train and test to kill target leakage.
- Covariances use Ledoit-Wolf shrinkage; Black-Litterman blends equilibrium priors
  with model views.
- Backtest costs: 10 bps of traded value per rebalance.