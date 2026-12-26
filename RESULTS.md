# Results

All results are per subject, using Leave-One-Subject-Out (88 subjects: 36 AD, 23 FTD, 29 CN).

| Model | Input | Accuracy | F1-macro |
|-------|-------|----------|----------|
| Majority class | - | 0.41 | 0.19 |
| Logistic regression | log band power (19 channels x 5 bands) | 0.59 | 0.58 |

## Logistic regression

StandardScaler + LogisticRegression (class_weight="balanced"), no hyperparameter tuning.

| Class | Precision | Recall | F1 |
|-------|-----------|--------|----|
| AD    | 0.66 | 0.64 | 0.65 |
| FTD   | 0.38 | 0.43 | 0.41 |
| CN    | 0.70 | 0.66 | 0.68 |

Confusion matrix (rows: true, columns: predicted):

|     | AD | FTD | CN |
|-----|----|-----|----|
| AD  | 23 | 9   | 4  |
| FTD | 9  | 10  | 4  |
| CN  | 3  | 7   | 19 |

Most errors are between AD and FTD.