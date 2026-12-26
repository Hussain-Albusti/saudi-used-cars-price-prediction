# Saudi Used Car Price Prediction

Predicting used car prices in Saudi Arabia using Python, pandas and scikit-learn.

## Data
"Saudi Arabia Used Cars" dataset from Kaggle: 8,248 rows, 15 columns.

## Data Quality Findings
- 2,596 listings had "Negotiable" instead of a price (removed)
- 20 duplicated rows (removed)
- Engine_Size was missing in about 27% of rows (median imputation)
- Filtered: Year >= 1990, Mileage <= 1,000,000 km, Price >= 5,000 SAR

Final dataset: 5,488 rows.

## Results (20% test set)
| Model | MAE (SAR) | R2 |
|---|---|---|
| Linear Regression | 32,198 | 0.466 |
| Linear Regression (log target) | 26,290 | 0.540 |
| Random Forest | 14,114 | 0.841 |
| Random Forest (log target) | 15,518 | 0.763 |

## Limitations
Negotiable listings are excluded, so results apply to listed prices only.
