<<<<<<< HEAD
# Water Quality Prediction and Analysis

VOIS AICTE Batch 2 (2026–2027) — Introduction to Machine Learning.

Educational supervised learning project comparing Logistic Regression, Decision Tree and Random Forest against a majority-class baseline. The supplied dataset has 3,276 rows and nine inputs. No external dataset is used.

**Important:** Predictions are dataset-label estimates only. This project cannot determine whether water is safe to drink. Laboratory testing is required.

## Files
- `water_quality_prediction.ipynb` — executed notebook with charts and results
- `data/water_potability.csv` — original supplied dataset
- `models/` — three trained pipelines and selected model
- `outputs/` — charts, model comparisons, feature importance and sample prediction
- `requirements.txt` — dependencies

## Run locally
From the project directory, create and activate a virtual environment, then run:

```bash
python -m pip install -r requirements.txt
jupyter notebook water_quality_prediction.ipynb
```

Run all cells in order. The notebook saves the plots and trained models automatically. Use the same scikit-learn version to load trusted joblib files.

## Workflow
Inspect and clean → visualize → stratified 80:20 split → median-imputation pipelines → five-fold training-only cross-validation → held-out evaluation → feature importance → sample prediction → model save and reload verification.

## Actual test results

| Model | Accuracy | Precision (1) | Recall (1) | F1 (1) | Macro F1 |
|---|---:|---:|---:|---:|---:|
| Majority baseline | 0.6098 | 0.0000 | 0.0000 | 0.0000 | 0.3788 |
| Logistic Regression | 0.5244 | 0.4146 | 0.5313 | 0.4658 | 0.5186 |
| Decision Tree | 0.6311 | 0.5729 | 0.2148 | 0.3125 | 0.5302 |
| Random Forest | 0.6692 | 0.6275 | 0.3750 | 0.4694 | 0.6146 |

Random Forest is selected by training cross-validation (macro F1 0.6203). It has 57 false positives and 160 false negatives on the held-out test split. pH and sulfate have the highest Random Forest impurity-based importance. These observations do not imply causation or reliable safety predictions.

## Limitations
Missing readings are imputed; classes are imbalanced; geographic/temporal representativeness and microbiological safety are not established. No external validation or probability calibration has been performed.

## Data and submission
Dataset and assignment supplied by VOIS; redistribution terms were not provided. Confirm permission before public redistribution or use an evaluator-accessible repository consistent with programme rules. Review and personalize the notebook, understand each step and comply with the programme's originality and AI-use rules. Do not publish your AICTE ID, registered email or certificate in the repository; add those only to official submission materials as required.
=======
# vois-water-quality-prediction
Machine Learning based Water Quality Prediction and Analysis | VOIS AICTE Major Internship Project 2026–2027.
>>>>>>> 4b48bd62edbafc1bcd03a5c211385b28f8232b75
