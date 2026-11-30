# Exercise 1 – House Price Regression

**Notebook:** `house_price_regression.ipynb` (executed, with outputs and a 450-word written summary)

- **Data:** `housing.csv` – California Housing, 20,640 census block groups, 9 input features, target = median house value.
- **Preprocessing:** median imputation (207 missing `total_bedrooms`), one-hot encoding of `ocean_proximity`, standardisation, 3 engineered ratio features.
- **Models:** baseline (mean), Linear Regression (original features), Linear Regression (+ ratio features).
- **Evaluation:** MAE, MSE, RMSE, R² on train and test, 5-fold cross-validation, error analysis by price band.
- **Charts:** bar charts and tables, plus an actual vs predicted scatter plot (price distribution, feature correlations, averages by group, train vs test metrics, predicted vs actual by decile, error distribution, error by price band, coefficients).

| Model | Test MAE | Test R² |
|---|---|---|
| Baseline | $90,607 | 0.000 |
| Linear Regression (A) | $50,670 | 0.625 |
| Linear Regression + ratios (B) | $49,645 | 0.635 |
