# Quantitative Finance Portfolio

Selected quantitative finance and machine-learning coursework, together with research code from my bachelor's thesis.

**Samuel Íñigo Camacho** · [LinkedIn](https://www.linkedin.com/in/samuel-%C3%AD%C3%B1igo-camacho-639701368/)

## Projects

### Bachelor's thesis — Fractional Brownian motion and adaptive trading strategies

Research notebooks studying technical indicators and regime-dependent strategies under Brownian and fractional Brownian motion models.

- **Main notebook:** [Adaptive Hurst-regime strategy](thesis/notebooks/00_main/adaptive_hurst_regime_strategy.ipynb)
- Simulates GBM and fBm paths and validates covariance construction.
- Estimates the Hurst exponent using an approximate Whittle maximum-likelihood approach.
- Studies standalone indicators, parameter sweeps, and a composite Hurst-regime strategy.

### Linear regression and regularization

A housing-price prediction project using the Ames Housing dataset. Covers exploratory analysis, leakage-aware preprocessing, ordinary least squares, coefficient uncertainty, and regularized regression.

- [Notebook](projects/linear-regression-regularization/notebooks/linear_regression_regularization.ipynb)
- [Dataset and data description](projects/linear-regression-regularization/data/)

### Credit risk analytics

A simulated lending problem comparing logistic regression and support vector machines for repayment prediction, ranking performance, and lending-strategy profitability.

- [Notebook](projects/credit-risk-analytics/notebooks/credit_risk_analytics.ipynb)

### Deep hedging

A neural-network hedging project under the Black–Scholes model, including simulated stock paths, hedge training, out-of-sample P&L evaluation, and comparison with the analytical delta hedge.

- [Notebook](projects/deep-hedging/notebooks/deep_hedging.ipynb)

## Repository layout

<pre>
.
├── projects/
│   ├── linear-regression-regularization/
│   │   ├── data/
│   │   └── notebooks/
│   ├── credit-risk-analytics/
│   │   └── notebooks/
│   └── deep-hedging/
│       └── notebooks/
├── thesis/
│   └── notebooks/
│       ├── 00_main/
│       ├── 01_simulation/
│       ├── 02_estimation/
│       ├── 03_indicator_backtests/
│       └── 04_strategy_sweeps/
└── README.md
</pre>

## Running the notebooks

Open a notebook in Jupyter or Google Colab and run its cells in order. The projects use Python libraries including NumPy, pandas, SciPy, Matplotlib, scikit-learn, statsmodels, and PyTorch. Install any additional packages imported by the specific notebook.

The repository does not yet pin package versions in a requirements.txt; results can therefore vary with library versions. Some notebooks may also expect data or configuration documented in their own cells.

## Notes

These notebooks are academic projects and research experiments. Backtest and model results are historical or simulated analyses; they should not be interpreted as evidence of live-trading performance or investment advice.

