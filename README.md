# Credit Card Default Prediction – ESILV ML Project 2026

**Finance specialization – Leyan VERY & James HIM**

## Project Objective

This project aims to predict the probability of credit card default in the following month using machine learning. We compare predictive performance, probability calibration and the financial implications of classification errors.

## Dataset

We use the UCI Default of Credit Card Clients dataset (ID 350).

- 30,000 observations
- 23 explanatory variables
- 6,636 defaults (22.12%)
- 23,364 non-defaults (77.88%)
- No missing values in the original predictors

Source: https://doi.org/10.24432/C55S3H

## Repository Structure

- `src/` – Dataset validation script.
- `notebooks/01_eda.ipynb` – Exploratory data analysis and preprocessing.
- `notebooks/02_split_baseline.ipynb` – Grouped validation, baseline models, calibration and financial thresholds.
- `notebooks/03_automl_v01.ipynb` – Initial AutoML experiments and model comparison.
- `notebooks/04_week3_optimization.ipynb` – Nested grouped optimization, ensemble comparison and XGBoost.
- `report/` – `report_week1.docx`, `report_week2.docx` and `report_week3.docx`.
- `ai_governance/` – AI prompt log and audit.
- `CONTRIBUTIONS.md` – Individual and collaborative contributions.
- `requirements.txt` – Pinned Python dependencies.

## Installation

The reference environment for the Week 2 results uses Python 3.9.6 on macOS.

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

## Execution

Run the initial dataset validation:

```bash
python3 src/check_dataset.py
```

Open the notebooks in VS Code or a compatible Jupyter environment, select the project Python environment and execute them in numerical order.

An internet connection is required to retrieve the dataset from the UCI repository.

All random seeds are set to 42 where applicable. Learned preprocessing steps are fitted within training folds.

The final holdout evaluation is reserved for Week 4. It was not scored during the Week 3 experiments.

## Preliminary Results – Week 2

The following results are mean scores from five-fold outer grouped cross-validation.

| Model | Average Precision | ROC-AUC |
| --- | ---: | ---: |
| Dummy Classifier | 0.2223 | 0.5000 |
| Logistic Regression | 0.5117 | 0.7509 |
| Balanced Logistic Regression | 0.5077 | 0.7526 |
| Random Forest | 0.5596 | 0.7823 |
| Histogram Gradient Boosting | 0.5634 | 0.7874 |

Logistic regression remains the reference baseline. Histogram Gradient Boosting with engineered features is the leading provisional candidate.

These results are cross-validation estimates, not final test scores.

## Reproducibility and Limitations

The main dependency versions are pinned in `requirements.txt`. Numerical warnings and differences between execution environments are documented in the AI audit. Exact numerical reproducibility across platforms has not yet been established.

The dataset represents a single historical target period and does not establish performance under different economic conditions. Financial misclassification costs are hypothetical scenarios.

## Project Progress

- **Week 1:** Dataset selection, problem definition and initial validation completed.
- **Week 2:** Exploratory analysis, preprocessing, baseline implementation and preliminary AutoML evaluation completed.
- **Week 3:** Nested grouped optimization, XGBoost and ensemble comparison completed on the training partition. HistGradientBoosting leads by mean outer-fold average precision, with XGBoost close behind. The final model and threshold remain provisional; the holdout is reserved for Week 4.
- **Week 4:** Final evaluation, report and presentation.

## AI Governance

AI assistance is documented in `ai_governance/PROMPT_LOG.md` and `ai_governance/AI_AUDIT.md`. Individual contributions are described in `CONTRIBUTIONS.md`.