# Bank Analytics — Empirical Analysis of 6 Indian Banks (FY2016-17 to FY2025-26)

End-to-end financial, statistical, machine learning, and algorithmic trading analysis of 6 Indian private and public sector banks over a balanced 10-year panel (**FY2016-17 to FY2025-26**).

## Banks Covered
1. **DCB Bank**
2. **Dhanlaxmi Bank Limited**
3. **Federal Bank**
4. **Karnataka Bank**
5. **Punjab National Bank (PNB)**
6. **Punjab and Sindh Bank (PSB)**

## Repository Structure
```text
BankAnalytics-Grp8/
├── data/
│   └── Grp8_Madhav.xlsx                        # Raw 10-year balanced panel dataset (60 rows × 24 cols)
├── notebooks/
│   └── BankAnalytics_Grp8_Madhav_v2.ipynb      # Complete end-to-end Google Colab / Jupyter notebook
├── outputs/
│   ├── bank_scores.csv                         # Composite Z-score fundamental bank rankings
│   ├── course_chaid_nodes.csv                  # CHAID decision tree node statistics
│   ├── course_logodds.csv                      # Logistic regression log-odds, SE, Z-stat, p-values, OR
│   ├── garch_summary.csv                       # GARCH(1,1) volatility model parameters
│   ├── ml_metrics.csv                          # ML model comparison (Accuracy, Precision, Recall, F1, ROC AUC)
│   ├── rebalancing.csv                         # Annual Rebalanced vs. Buy-and-Hold portfolio summary
│   └── strategy_comparison.csv                 # Algorithmic trading strategy returns & Sharpe ratios
├── reports/
│   └── BankAnalytics_Grp8_Madhav_Report-v2.docx # Full step-by-step report with charts & interpretations
├── .gitignore
├── requirements.txt
└── README.md
```

## Key Highlights & Results
- **Fundamental Scoring (Z-Score):** DCB Bank (+0.951), Federal Bank (+0.662), and Karnataka Bank (+0.536) led the cohort, while Dhanlaxmi Bank (-0.518), PNB (-0.742), and PSB (-0.889) lagged on historical averages despite strong post-FY2020-21 asset quality recovery.
- **Multicollinearity (VIF):** All core predictors recorded VIF < 5.0 (highest: GNPA % at 4.57, ROA % at 4.24).
- **Machine Learning (Lag-1 Stock Direction):** Gradient Boosting achieved the highest overall test performance (**ROC AUC: 0.918, F1: 0.875, Recall: 1.000**).
- **Logistic Regression:** `P/B (x)_lag1` was the only statistically significant predictor at the 5% level (`p = 0.015`, Odds Ratio = `0.168`).
- **Portfolio Rebalancing:** Annual rebalancing (**280.39, +180.39% total return, 10.86% CAGR**) outperformed Buy and Hold (**238.05, +138.05% total return, 9.06% CAGR**).
- **Algorithmic Trading:** `SMA_Trend` delivered the best risk-adjusted performance (mean return **+187.60%**, mean Sharpe **0.62**) and was profitable across all 6 banks.

## How to Run
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Open `notebooks/BankAnalytics_Grp8_Madhav_v2.ipynb` in **Google Colab** or **Jupyter Notebook**.
3. Run Cell 1 and upload `data/Grp8_Madhav.xlsx` when prompted (or update the path to read locally if running outside Colab).
4. Execute all cells sequentially to reproduce charts, tables, and CSV exports.
