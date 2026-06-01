# Sales Prediction Project

A  project that explores how advertising spend (TV, Radio, Newspaper) relates to product sales and builds simple models to predict sales.

What’s here
- `Advertising.csv` — dataset with ad spend and sales.
- `sales_prediction_analysis.ipynb` — main notebook with EDA, feature engineering, model training, evaluation, and prediction examples.

Quick setup
1. Install Python 3.8+ (recommended).
2. Install required packages:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

How to run
- Open `sales_prediction_analysis.ipynb` in Jupyter or VS Code and run the cells top to bottom.
- The notebook does EDA, creates features, trains a Linear Regression and Random Forest, evaluates them, and shows example predictions.

Notes & tips
- This is a small, cross-sectional dataset. Results are illustrative, not production-ready.
- If you change feature names or add data, re-run the Feature Engineering cells before training.
- Use the saved model file `best_sales_model.joblib` (created by the notebook) to load the trained model later.

Next steps (ideas)
- Add time-series data (date) and build a time-aware model.
- Tune hyperparameters with `GridSearchCV` or `RandomizedSearchCV`.
- Collect more features (price, promotions) and run A/B tests to measure causal effects.

Enjoy!