# Credit Card Default Prediction – ESILV ML Project 2026

Finance specialization – Leyan VERY & James HIM

## Goal
Predict whether a credit card customer will default next month, using the
UCI "Default of Credit Card Clients" dataset (ID 350).

## Repository structure
- `src/` – scripts
- `notebooks/` – Week 2 analysis notebooks
- `report/` – project reports
- `ai_governance/` – `PROMPT_LOG.md` and `AI_AUDIT.md`

## Setup
```bash
pip install -r requirements.txt
python src/check_dataset.py
```

Open `notebooks/01_eda.ipynb` for Week 2 EDA and
`notebooks/02_split_baseline.ipynb` for the split, nested-CV baseline,
calibration, and cost-threshold analysis. Run the notebook's cells from top to
bottom in VS Code; reserve the holdout for one final model evaluation.

## Status
Week 1 done: topic, dataset, first checks. Week 2, Steps 1-3: EDA, grouped
validation, nested-CV baseline, calibration, and threshold sensitivity
completed. The holdout has not been used for model scoring and remains reserved
for one final evaluation; AutoML has not been run.
