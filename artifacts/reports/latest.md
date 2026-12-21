# Stochastix Research Report
_Generated 2026-12-21 13:54 UTC - run `20261221-135421_363316`_

> **Disclaimer:** educational software. Not investment advice. Markets are close to 
> efficient; any edge shown in-sample can vanish. Never trade real money on a demo model.

## Data

- Universe: AAPL, MSFT, NVDA, AMZN, GOOGL, META, TSLA, JPM, XOM, SPY
- History: 2015-01-02 to 2026-12-18
- Features: 17 engineered per (date, ticker)

## Model quality (purged walk-forward CV)

| Horizon | Best model | RMSE | Dir. accuracy | Info coeff | Obs |
|---|---|---|---|---|---|
| 1d | drift | 0.02408 | 52.8% | +0.000 | 28090 |
| 5d | drift | 0.05199 | 56.1% | +0.000 | 28050 |
| 21d | drift | 0.10726 | 61.4% | -0.000 | 27890 |

## Forecasts

### 1-day horizon

| Ticker | Last close | Forecast price | Expected return | 95% band | Direction |
|---|---|---|---|---|---|
| AAPL | $337.76 | $338.05 | 0.09% | $322.40 - $354.47 | up |
| AMZN | $264.38 | $264.61 | 0.09% | $252.35 - $277.46 | up |
| GOOGL | $282.49 | $282.74 | 0.09% | $269.64 - $296.47 | up |
| JPM | $304.23 | $304.49 | 0.09% | $290.39 - $319.28 | up |
| META | $712.46 | $713.08 | 0.09% | $680.05 - $747.71 | up |
| MSFT | $452.15 | $452.54 | 0.09% | $431.58 - $474.52 | up |
| NVDA | $141.22 | $141.34 | 0.09% | $134.80 - $148.21 | up |
| SPY | $727.39 | $728.02 | 0.09% | $694.30 - $763.38 | up |
| TSLA | $393.33 | $393.67 | 0.09% | $375.44 - $412.79 | up |
| XOM | $154.31 | $154.44 | 0.09% | $147.29 - $161.94 | up |

### 5-day horizon

| Ticker | Last close | Forecast price | Expected return | 95% band | Direction |
|---|---|---|---|---|---|
| AAPL | $337.76 | $339.21 | 0.43% | $306.21 - $375.76 | up |
| AMZN | $264.38 | $265.51 | 0.43% | $239.69 - $294.12 | up |
| GOOGL | $282.49 | $283.70 | 0.43% | $256.11 - $314.27 | up |
| JPM | $304.23 | $305.53 | 0.43% | $275.81 - $338.46 | up |
| META | $712.46 | $715.52 | 0.43% | $645.92 - $792.61 | up |
| MSFT | $452.15 | $454.09 | 0.43% | $409.92 - $503.02 | up |
| NVDA | $141.22 | $141.83 | 0.43% | $128.03 - $157.11 | up |
| SPY | $727.39 | $730.51 | 0.43% | $659.45 - $809.22 | up |
| TSLA | $393.33 | $395.02 | 0.43% | $356.59 - $437.58 | up |
| XOM | $154.31 | $154.97 | 0.43% | $139.90 - $171.67 | up |

### 21-day horizon

| Ticker | Last close | Forecast price | Expected return | 95% band | Direction |
|---|---|---|---|---|---|
| AAPL | $337.76 | $343.88 | 1.81% | $278.15 - $425.14 | up |
| AMZN | $264.38 | $269.17 | 1.81% | $217.72 - $332.78 | up |
| GOOGL | $282.49 | $287.61 | 1.81% | $232.64 - $355.57 | up |
| JPM | $304.23 | $309.74 | 1.81% | $250.54 - $382.94 | up |
| META | $712.46 | $725.37 | 1.81% | $586.73 - $896.78 | up |
| MSFT | $452.15 | $460.34 | 1.81% | $372.36 - $569.12 | up |
| NVDA | $141.22 | $143.78 | 1.81% | $116.30 - $177.75 | up |
| SPY | $727.39 | $740.57 | 1.81% | $599.02 - $915.57 | up |
| TSLA | $393.33 | $400.46 | 1.81% | $323.92 - $495.09 | up |
| XOM | $154.31 | $157.11 | 1.81% | $127.08 - $194.23 | up |

## Recommended portfolios

| Scheme | AAPL | AMZN | GOOGL | JPM | META | MSFT | NVDA | SPY | TSLA | XOM | Exp. return | Exp. vol | Sharpe |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **max_sharpe** | 15.1% ($15,122) | 5.7% ($5,669) | 3.9% ($3,882) | 13.2% ($13,170) | 1.9% ($1,860) | 3.8% ($3,771) | 0.0% ($0) | 28.9% ($28,878) | 0.0% ($0) | 27.6% ($27,648) | 24.05% | 12.91% | 1.71 |
| **min_variance** | 15.1% ($15,123) | 5.7% ($5,670) | 3.9% ($3,881) | 13.2% ($13,169) | 1.9% ($1,860) | 3.8% ($3,769) | 0.0% ($0) | 28.9% ($28,878) | 0.0% ($0) | 27.6% ($27,650) | 24.05% | 12.91% | 1.71 |
| **hrp** | 20.1% ($20,141) | 5.5% ($5,545) | 5.6% ($5,581) | 17.7% ($17,747) | 5.0% ($5,030) | 7.4% ($7,374) | 2.1% ($2,104) | 15.7% ($15,697) | 3.6% ($3,573) | 17.2% ($17,209) | 24.05% | 14.13% | 1.56 |
| **risk_parity** | 12.8% ($12,824) | 7.7% ($7,712) | 7.8% ($7,828) | 12.1% ($12,091) | 6.7% ($6,666) | 8.3% ($8,320) | 4.9% ($4,864) | 11.5% ($11,453) | 5.6% ($5,551) | 22.7% ($22,690) | 24.05% | 14.70% | 1.50 |

## Walk-forward backtest (out-of-sample predictions)

| Scheme | CAGR | Vol | Sharpe | MaxDD | Calmar | Turnover/trade | Excess CAGR vs equal-weight |
|---|---|---|---|---|---|---|---|
| **max_sharpe** | 17.23% | 19.94% | 0.80 | -34.94% | 0.49 | 11.30% | -14.76% |
| **equal_weight** | 31.06% | 25.75% | 1.10 | -35.21% | 0.88 | 6.87% | -0.93% |

## Methodology notes

- Targets are forward log-returns; features use only information
  available at decision time.
- Walk-forward splits purge `embargo_days` between train and test to kill target leakage.
- Covariances use Ledoit-Wolf shrinkage; Black-Litterman blends equilibrium priors
  with model views.
- Backtest costs: 10 bps of traded value per rebalance.