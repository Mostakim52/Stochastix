# Stochastix Research Report
_Generated 2026-12-15 00:00 UTC - run `20261215-000026_f784b0`_

> **Disclaimer:** educational software. Not investment advice. Markets are close to 
> efficient; any edge shown in-sample can vanish. Never trade real money on a demo model.

## Data

- Universe: AAPL, MSFT, NVDA, AMZN, GOOGL, META, TSLA, JPM, XOM, SPY
- History: 2015-01-02 to 2026-12-14
- Features: 17 engineered per (date, ticker)

## Model quality (purged walk-forward CV)

| Horizon | Best model | RMSE | Dir. accuracy | Info coeff | Obs |
|---|---|---|---|---|---|
| 1d | drift | 0.02406 | 52.8% | +0.000 | 28050 |
| 5d | drift | 0.05186 | 56.2% | -0.000 | 28010 |
| 21d | drift | 0.10726 | 61.4% | +0.000 | 27850 |

## Forecasts

### 1-day horizon

| Ticker | Last close | Forecast price | Expected return | 95% band | Direction |
|---|---|---|---|---|---|
| AAPL | $332.67 | $332.95 | 0.08% | $317.54 - $349.11 | up |
| AMZN | $253.28 | $253.50 | 0.08% | $241.76 - $265.80 | up |
| GOOGL | $266.59 | $266.82 | 0.08% | $254.47 - $279.76 | up |
| JPM | $294.09 | $294.34 | 0.08% | $280.72 - $308.62 | up |
| META | $659.14 | $659.70 | 0.08% | $629.17 - $691.71 | up |
| MSFT | $428.19 | $428.55 | 0.08% | $408.72 - $449.35 | up |
| NVDA | $123.62 | $123.72 | 0.08% | $118.00 - $129.73 | up |
| SPY | $697.43 | $698.02 | 0.08% | $665.72 - $731.89 | up |
| TSLA | $362.57 | $362.88 | 0.08% | $346.08 - $380.49 | up |
| XOM | $151.23 | $151.36 | 0.08% | $144.35 - $158.70 | up |

### 5-day horizon

| Ticker | Last close | Forecast price | Expected return | 95% band | Direction |
|---|---|---|---|---|---|
| AAPL | $332.67 | $334.10 | 0.43% | $301.67 - $370.02 | up |
| AMZN | $253.28 | $254.37 | 0.43% | $229.68 - $281.72 | up |
| GOOGL | $266.59 | $267.74 | 0.43% | $241.75 - $296.52 | up |
| JPM | $294.09 | $295.36 | 0.43% | $266.69 - $327.11 | up |
| META | $659.14 | $661.98 | 0.43% | $597.72 - $733.15 | up |
| MSFT | $428.19 | $430.04 | 0.43% | $388.29 - $476.27 | up |
| NVDA | $123.62 | $124.15 | 0.43% | $112.10 - $137.50 | up |
| SPY | $697.43 | $700.44 | 0.43% | $632.44 - $775.74 | up |
| TSLA | $362.57 | $364.13 | 0.43% | $328.79 - $403.28 | up |
| XOM | $151.23 | $151.88 | 0.43% | $137.14 - $168.21 | up |

### 21-day horizon

| Ticker | Last close | Forecast price | Expected return | 95% band | Direction |
|---|---|---|---|---|---|
| AAPL | $332.67 | $338.74 | 1.83% | $274.00 - $418.79 | up |
| AMZN | $253.28 | $257.90 | 1.83% | $208.61 - $318.84 | up |
| GOOGL | $266.59 | $271.46 | 1.83% | $219.57 - $335.60 | up |
| JPM | $294.09 | $299.46 | 1.83% | $242.22 - $370.22 | up |
| META | $659.14 | $671.17 | 1.83% | $542.89 - $829.77 | up |
| MSFT | $428.19 | $436.00 | 1.83% | $352.67 - $539.03 | up |
| NVDA | $123.62 | $125.88 | 1.83% | $101.82 - $155.62 | up |
| SPY | $697.43 | $710.16 | 1.83% | $574.42 - $877.97 | up |
| TSLA | $362.57 | $369.19 | 1.83% | $298.62 - $456.43 | up |
| XOM | $151.23 | $153.99 | 1.83% | $124.56 - $190.38 | up |

## Recommended portfolios

| Scheme | AAPL | AMZN | GOOGL | JPM | META | MSFT | NVDA | SPY | TSLA | XOM | Exp. return | Exp. vol | Sharpe |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **max_sharpe** | 14.5% ($14,521) | 5.2% ($5,158) | 4.6% ($4,570) | 13.2% ($13,196) | 2.1% ($2,071) | 4.5% ($4,460) | 0.0% ($0) | 28.4% ($28,351) | 0.0% ($0) | 27.7% ($27,672) | 24.24% | 12.48% | 1.78 |
| **min_variance** | 14.5% ($14,522) | 5.2% ($5,162) | 4.6% ($4,570) | 13.2% ($13,192) | 2.1% ($2,071) | 4.5% ($4,460) | 0.0% ($0) | 28.4% ($28,350) | 0.0% ($0) | 27.7% ($27,673) | 24.24% | 12.48% | 1.78 |
| **hrp** | 20.3% ($20,309) | 3.9% ($3,882) | 3.9% ($3,937) | 17.7% ($17,745) | 4.6% ($4,584) | 6.0% ($5,967) | 2.7% ($2,738) | 19.8% ($19,754) | 3.7% ($3,708) | 17.4% ($17,376) | 24.24% | 13.59% | 1.64 |
| **risk_parity** | 12.5% ($12,546) | 7.6% ($7,581) | 7.8% ($7,806) | 12.1% ($12,082) | 6.5% ($6,544) | 8.4% ($8,367) | 5.0% ($4,987) | 11.5% ($11,475) | 5.5% ($5,464) | 23.1% ($23,148) | 24.24% | 14.10% | 1.58 |

## Walk-forward backtest (out-of-sample predictions)

| Scheme | CAGR | Vol | Sharpe | MaxDD | Calmar | Turnover/trade | Excess CAGR vs equal-weight |
|---|---|---|---|---|---|---|---|
| **max_sharpe** | 17.23% | 19.94% | 0.80 | -34.94% | 0.49 | 11.30% | -13.38% |
| **equal_weight** | 31.06% | 25.75% | 1.10 | -35.21% | 0.88 | 6.87% | 0.45% |

## Methodology notes

- Targets are forward log-returns; features use only information
  available at decision time.
- Walk-forward splits purge `embargo_days` between train and test to kill target leakage.
- Covariances use Ledoit-Wolf shrinkage; Black-Litterman blends equilibrium priors
  with model views.
- Backtest costs: 10 bps of traded value per rebalance.