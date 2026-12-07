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
- `notebooks/05_week4_final_evaluation.ipynb` – Final HGB fitting and internal local holdout evaluation.
- `report/` – Weekly reports, final English report and presentation.
- `ai_governance/` – AI prompt log and audit.
- `CONTRIBUTIONS.md` – Individual and collaborative contributions.
- `requirements.txt` – Pinned Python dependencies.

## Installation

The reference environment for Leyan's Weeks 2–4 results uses Python 3.9.6 on macOS. James's original Week 3 run used different package versions, including scikit-learn 1.9.1 and XGBoost 3.4.1. The pinned dependencies below reproduce the local reference environment, not both environments.

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

On macOS, XGBoost may require the OpenMP runtime (`brew install libomp` with Homebrew installed). XGBoost is pinned to 2.1.4 for the local reference environment. Notebook 04 also contains an installation cell; use the pinned environment rather than upgrading XGBoost during reproduction.

## Execution

Run the initial dataset validation:

```bash
python3 src/check_dataset.py
```

Open the notebooks in VS Code or a compatible Jupyter environment, select the project Python environment and execute them in numerical order.

An internet connection is required to retrieve the dataset from the UCI repository.

All random seeds are set to 42 where applicable. Learned preprocessing steps are fitted within training folds.

Notebooks 01–04 do not score the reserved local holdout. Notebook 05 scores it for the final internal assessment; do not use its outputs for further model or threshold tuning.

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

## Week 3 and Week 4 Results

The local Week 3 nested grouped cross-validation compared seven models. The original Week 3 report records James's separate execution; the following values are from Leyan's local rerun.

| Model | Mean outer-fold AP |
| --- | ---: |
| XGBoost | 0.56324 |
| Histogram Gradient Boosting | 0.56296 |
| Soft Voting | 0.55950 |
| Random Forest | 0.55814 |
| Logistic Regression | 0.51534 |
| Decision Tree | 0.49406 |
| Dummy Classifier | 0.22232 |

HGB was retained for final evaluation as a practical near-tie compromise. XGBoost has the slightly higher local AP, and the difference does not establish statistical superiority. The final training-only search used AP and selected balanced class weights and engineered features.

The final internal local holdout includes 5,999 observations (1,300 defaults), after development on 24,001 observations.

| Metric | Estimate | Group bootstrap 95% interval |
| --- | ---: | --- |
| Average Precision | 0.5495 | [0.5208, 0.5788] |
| ROC-AUC | 0.7857 | [0.7720, 0.8013] |
| Brier score | 0.1804 | [0.1757, 0.1847] |

The constant-prevalence dummy has AP 0.2167 and Brier score 0.1698. Ranking performance is substantially better than the naive baseline, but the probability score is worse. For the hypothetical cost function 5 * FN + FP:

| Threshold | FN | FP | Recall | Simulated cost |
| --- | ---: | ---: | ---: | ---: |
| 0.50 (prespecified comparator) | 480 | 964 | 0.6308 | 3,364 |
| 0.16283 (locked Week 3 threshold) | 25 | 4,167 | 0.9808 | 4,292 |

The lower threshold improves recall but increases simulated cost. Neither policy is established as a deployment rule. No further tuning on these holdout outcomes is performed.

## Reproducibility and Limitations

The main dependency versions are pinned in `requirements.txt`. Numerical warnings and differences between execution environments are documented in the AI audit. Exact numerical reproducibility across platforms has not yet been established. The original 24,000/6,000 split and the local 24,001/5,999 split have not been compared by exact membership. The final local holdout is not proven independent of all team experiments. The bootstrap intervals describe sampling uncertainty within this local evaluation, not this cross-environment risk. Threshold transfer to the refitted model and probability calibration need further training-only validation.

The dataset represents a single historical target period and does not establish performance under different economic conditions. Financial misclassification costs are hypothetical scenarios.

## Project Progress

- **Week 1:** Dataset selection, problem definition and initial validation completed.
- **Week 2:** Exploratory analysis, preprocessing, baseline implementation and preliminary AutoML evaluation completed.
- **Week 3:** Nested grouped optimization, XGBoost and ensemble comparison completed; both original and local results are documented.
- **Week 4:** Internal local holdout evaluation completed; final report and presentation prepared for team review.

## AI Governance

AI assistance is documented in `ai_governance/PROMPT_LOG.md` and `ai_governance/AI_AUDIT.md`. Individual contributions are described in `CONTRIBUTIONS.md`.
