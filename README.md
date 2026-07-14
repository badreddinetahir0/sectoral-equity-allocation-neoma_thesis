# Statistical Learning for US Sectoral Equity Allocation
### Evidence from Macroeconomic Indicators

**Master's Thesis — MSc Quantitative Finance & Big Data, NEOMA Business School**
**Author:** Badr-eddine Tahir  |  **Supervisor:** Dr. Ano Kuhanathan  |  **August 2025**

---

## Abstract

This thesis studies whether macroeconomic indicators can improve monthly sector allocation in US equities. Using monthly data for the 11 GICS sectors and a broad panel of macro and financial-sentiment indicators from January 2000 to June 2025, I build a macro-driven allocation framework that ranks sectors each month and allocates accordingly, benchmarked against an equal-weight sector portfolio.

Nine models are compared under a strict walk-forward protocol: linear baselines (OLS, Ridge), tree-based ensembles (Random Forest, Gradient Boosting, XGBoost), sequence models (LSTM, GRU, TCN), and a sparse multivariate specification (VAR–LASSO). Two consistent patterns emerge. First, tree-based methods — particularly XGBoost and Gradient Boosting — materially improve sector ranking and portfolio performance relative to linear baselines. Second, VAR–LASSO delivers comparable risk-adjusted performance to the best tree ensembles with greater parsimony, by exploiting cross-sector lead–lag dynamics. Deep sequence models (LSTM, GRU, TCN) underperform in this data regime, consistent with limited sample size and high noise relative to model capacity.

## Data

- **Universe:** 11 GICS sectors of the US equity market
- **Period:** January 2000 – June 2025 (monthly frequency)
- **Target:** year-over-year sector returns, one month ahead
- **Predictors:** ~60 macro and financial indicators, grouped into: business surveys (ISM PMIs, NFIB), consumer surveys (UMich, Conference Board), output & activity (GDP, IP, retail sales), housing & trade, inflation (CPI/PPI components), labor market (initial claims, JOLTS, NFP), macro/financial markets (M2, credit, commodities, Fed balance sheet), stress/uncertainty (fin-stress, EPU, GPR, GSCPI), and financial conditions (10y–2y slope, Citi surprise)
- **Sources:** FactSet and Bloomberg
- **Transformations:** YoY growth, z-scoring, 12-month moving averages, or raw levels, applied per indicator group. All scalers and winsorization thresholds are fit strictly on the training fold to avoid look-ahead.

## Methodology

- **Two-stage pipeline per sector, per month:**
  1. **Feature selector** — Recursive Feature Elimination with a Random Forest base learner, retaining the top 10 macro predictors per sector. Chosen over PCA to preserve sector-specific heterogeneity in macro sensitivities.
  2. **Predictor** — one of nine forecasting models (see below), retrained on a rolling window.
- **Models compared:** OLS, Ridge, Random Forest, Gradient Boosting, XGBoost, LSTM, GRU, TCN, VAR–LASSO
- **Validation:** strict walk-forward with time-series cross-validation for hyperparameter tuning inside each training window; all preprocessing fit on the training fold only
- **Portfolio construction:** monthly rebalancing, top-N long-only ranking (with long-short variant), equal-weight within legs, benchmarked against an equal-weight sector portfolio
- **Evaluation:** out-of-sample R², MSE/MAE, Mean Directional Accuracy (MDA), and portfolio-level annualized return, volatility, Sharpe ratio, drawdowns

## Key Results

Out-of-sample portfolio performance (annualized) versus the equal-weight sector benchmark (return 11.7%, volatility 16.6%, Sharpe 0.70):

| Model | Return | Volatility | Sharpe |
|---|---|---|---|
| Random Forest | 24.2% | 14.5% | **1.67** |
| XGBoost | 23.7% | 14.5% | 1.63 |
| VAR–LASSO | 22.9% | 14.0% | 1.64 |
| Gradient Boosting | 23.3% | 14.6% | 1.59 |
| Ridge (benchmark) | 15.4% | 16.6% | 0.93 |
| GRU | 8.6% | 9.7% | 0.89 |
| LSTM | 1.5% | 16.6% | 0.09 |
| TCN | 3.1% | 8.7% | 0.36 |

**Main findings:**
- Tree ensembles and sparse VAR dominate at the monthly horizon; deep sequence models underperform due to limited sample and high noise
- Random Forest achieves the best risk-adjusted performance despite slightly lower point-forecast accuracy than XGBoost, driven by bagging-induced rank stability
- VAR–LASSO matches tree ensembles while remaining linear and interpretable, by exploiting cross-sector lead–lag structure
- Recurring feature themes across sectors: financial conditions and stress, survey and activity data, housing and wealth measures, and input/commodity costs

## Repository Structure

```
├── thesis.pdf              # Full thesis document
├── code/                   # Analysis code (Python)
│   └── ...
└── README.md
```

## Software & Reproducibility

Python 3.11, with `scikit-learn`, `xgboost`, `statsmodels`, `pytorch`/`keras`, `pandas`, `numpy`, `matplotlib`. Random seeds are fixed. Walk-forward splits and release-date alignment are enforced to prevent look-ahead bias. Note that macro indicators are aligned to their public release dates but not reconstructed as real-time vintages — a production implementation should use vintage databases.

## Contact

**Badr-eddine Tahir** — Portfolio & Fund Analyst, Natixis Investment Managers
📧 badreddine.tahir.24@neoma-bs.com
🔗 [LinkedIn](https://www.linkedin.com/in/tahirbadr-eddine/)
