# FTSE MIB: Value at Risk and Expected Shortfall with Extreme Value Theory

This project estimates the 1-day **Value at Risk (VaR)** and **Expected Shortfall (ES)** of the FTSE MIB index, using daily data from 1998 to 2026. It compares a normal-distribution model with **Extreme Value Theory** (Peaks over Threshold with a Generalized Pareto Distribution) and then backtests the models out-of-sample, ending with the **GARCH + EVT** model of McNeil and Frey (2000).

## Main results

**1. The normal distribution underestimates tail risk** (in-sample, notebook 03)

| | Normal | GPD | Normal / GPD |
|---|---|---|---|
| VaR 99% | 3.43% | 4.29% | 0.80 |
| ES 99% | 3.93% | 5.82% | 0.68 |

At 95% the two models agree. At 99% the normal model gives about 20% less risk than the GPD for VaR, and about one third less for ES.

**2. Out-of-sample backtest** (notebooks 05 and 06)

Each VaR 99% is fitted only on the 1000 trading days before the day it predicts, and then compared with the real loss. There are 6378 test days, so about 64 exceedances are expected.

| Model | Exceedances | Kupiec p | Christoffersen p |
|---|---|---|---|
| Normal | 132 | < 0.001 | < 0.001 |
| Historical simulation | 76 | 0.14 | < 0.001 |
| GPD (static tail) | 68 | 0.60 | < 0.001 |
| GARCH + EVT | 73 | 0.26 | 0.27 |

- The **Kupiec** test checks the number of exceedances.
- The **Christoffersen** test checks whether they come in clusters.

The static GPD has the right number of exceedances, but they cluster in crises: after an exceedance, the chance of another one the next day is about 10% instead of 1%. GARCH + EVT raises the VaR the day after a shock, so that chance falls to 2.7% and the model passes both tests.

![Rolling GARCH + EVT VaR](figures/06_rolling_garch_evt_var.png)

## Notebooks

| Notebook | What it does |
|---|---|
| `01_losses` | Downloads the prices and computes daily log losses. Shows volatility clustering. |
| `02_threshold` | Chooses the POT threshold (u = 0.02) with mean residual life and parameter stability plots. |
| `03_gpd_var` | Fits the GPD, checks the fit, and computes VaR and ES with the GPD and the normal. |
| `04_backtesting` | In-sample count of exceedances, by year. |
| `05_rolling_backtest` | Out-of-sample rolling VaR (normal, historical simulation, GPD) with Kupiec and Christoffersen tests. |
| `06_garch_evt` | GARCH(1,1) + GPD on standardized residuals (McNeil and Frey, 2000), backtested out-of-sample. |

## How to run

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Run the notebooks in order, from `01` to `06`. Notebook 01 downloads the data from Yahoo Finance (ticker `FTSEMIB.MI`) and saves it to `data/`. The later notebooks read the saved files, so the numbers do not change when Yahoo updates its data.

## Limits

- The data is one index, with no portfolio effects.
- In the rolling models, GARCH and the GPD are refitted every 20 days, and the volatility is updated every day.
- Only one window length (1000 days) is tested.

## Reference

McNeil, A. J. and Frey, R. (2000). Estimation of tail-related risk measures for heteroscedastic financial time series: an extreme value approach. *Journal of Empirical Finance*, 7(3-4), 271-300.
