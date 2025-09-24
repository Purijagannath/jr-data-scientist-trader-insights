# Trader Behavior Insights — Junior Data Scientist Assignment

This repository contains the analysis for the Trader Behavior Insights assignment. The analysis investigates the relationship between trader performance (from Hyperliquid historical trades) and the Bitcoin Fear & Greed Index.

## Files included (generated)
- `assignment_outputs/daily_sentiment_trader_metrics.csv` - daily aggregated metrics merged with sentiment
- `assignment_outputs/account_metrics_masked.csv` - per-account metrics with anonymized trader IDs
- `assignment_outputs/timeseries_pnl_fg.png` - main time-series visualization
- `assignment_outputs/analysis_notebook.ipynb` - Jupyter notebook to reproduce analysis
- `assignment_outputs/report.pdf` - 2-page executive summary
- `assignment_outputs/rf_feature_importances.csv` - feature importances (if model trained)

## How to reproduce
1. Clone this repo and place the raw CSVs (`historical_data.csv` and `fear_greed_index.csv`) in the project root or update paths in the notebook.
2. Install requirements: `pip install -r requirements.txt` (pandas, numpy, matplotlib, seaborn, scikit-learn, statsmodels)
3. Open `assignment_outputs/analysis_notebook.ipynb` and run all cells.

## Contact
- Gunda Purijagannath - mobile no-8008044421 — GitHub: https://github.com/Purijagannath/jr-data-scientist-trader-insights

