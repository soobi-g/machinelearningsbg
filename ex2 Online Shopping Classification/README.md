# Exercise 2 – Online Shopping Purchase Classification

Notebook: `shopping_classification.ipynb` (executed, with outputs and a 421-word written summary)

- Data: `online_shoppers_intention.csv` – 12,330 sessions (12,205 after removing duplicates), 17 features, target = `Revenue` (purchase / no purchase, 15.6% purchases).
- **Preprocessing:** duplicate removal, one-hot ncoding, standardisation, stratified split, class weighting for the imbalance.
- **Models:** baseline (always "No purchase"), Logistic Regression, balanced Logistic Regression (C tuned byy crross-validation), Random Forest (comparison).
- **Evaluation:** accuracy, precision,f recall, F1, confusion matrix, ROC-AUC, average precision, cross-validation, threshold analysis, test without `PageValues`, 30 repeated splits
- **Charts:** bar charts and tables, plus the ROC curve and the precision–recall curve. The confusion matrix is shown as a table and a bar chart, and the threshold results are shown as tables and bar charts

| Model (test set) | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| Logistic Regression | 0.756 | 0.414 | 0.535 | 0.900 |
| Logistic Regression (balanced, tuned) | 0.530 | 0.791 | 0.634 | 0.910 |
| Random Forest (balanced) | 0.650 | 0.736 | 0.690 | 0.927 |
