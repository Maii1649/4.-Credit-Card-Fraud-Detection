# Credit Card Fraud Detection

Classify card transactions as normal or potentially fraudulent under strong class imbalance.

## Data
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud
Download `creditcard.csv` and place it in `Credit_Card_Fraud_Detection/dataset/`.

## How to run
Open the notebook in Google Colab and choose Runtime > Run all. Outside Colab, run `pip install -r requirements.txt`.

## Folders
- `dataset/` input data
- `models/` trained models, scaler and thresholds
- `results/figures/` plots
- `results/tables/` result tables

## Results (test set)
| Model | Val PR-AUC | Test PR-AUC | Test ROC-AUC | Precision | Recall | F1 | Macro-F1 | Accuracy | Caught fraud | Missed fraud | False alarms |
|---|---|---|---|---|---|---|---|---|---|---|---|
| XGBoost | 0.7876 | 0.8594 | 0.9780 | 0.9615 | 0.7895 | 0.8671 | 0.9334 | 0.9996 | 75 | 20 | 3 |
| Random Forest | 0.7802 | 0.8257 | 0.9609 | 0.8824 | 0.7895 | 0.8333 | 0.9165 | 0.9995 | 75 | 20 | 10 |
| MLP | 0.7359 | 0.7897 | 0.9590 | 0.8810 | 0.7789 | 0.8268 | 0.9133 | 0.9995 | 74 | 21 | 10 |
| Logistic Regression | 0.6983 | 0.7282 | 0.9619 | 0.8861 | 0.7368 | 0.8046 | 0.9021 | 0.9994 | 70 | 25 | 9 |
| Autoencoder | 0.4156 | 0.5399 | 0.9529 | 0.5747 | 0.5263 | 0.5495 | 0.7744 | 0.9986 | 50 | 45 | 37 |

Best model (chosen on validation): XGBoost.
On the test set it caught 75 of 95 frauds (recall 78.9%), missed 20, and raised 3 false alarms (precision 96.2%). PR-AUC = 0.859.

Classroom project only; not for real financial decisions.
