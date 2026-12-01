# AI Audit

Project: Credit Card Default Prediction Using Machine Learning

Team: Leyan VERY and James HIM

This document records the methodological errors identified in AI-generated suggestions during our project.

For each error, we will explain what was wrong, how we detected it, how we corrected it, and how we verified the correction.

## Week 2, Step 1 - VIF Intercept Handling

### What Was Wrong

The first version of `notebooks/01_eda.ipynb` passed the six amount features
directly to `variance_inflation_factor` without explicitly adding a constant.
This is version-dependent: the installed statsmodels 0.15.0 implementation
standardizes inputs by default, centering the columns, so the resulting VIFs
were equivalent to using an intercept in this environment. Older implementations
may run the auxiliary regressions without centering or an intercept, which can
produce uncentered R-squared values and misleading VIFs. This was a portability
risk; the outputs from the tested environment were not incorrect.

### How We Detected It

During post-run review, we inspected the installed `variance_inflation_factor`
implementation and compared both VIF calculations for X12-X17 and X18-X23.
With statsmodels 0.15.0, the maximum absolute difference was 0 for X12-X17 and
approximately 4.44e-16 for X18-X23.

### How We Corrected It

The notebook now explicitly adds a constant to each VIF design matrix and
calculates VIF only for the feature columns, excluding the constant itself.

### How We Verified the Correction

We reran the notebook end to end. It completed without errors, the updated VIF
tables matched the previous statsmodels 0.15.0 results to the displayed
precision, and the preprocessing `ColumnTransformer` remained unfitted.

## Week 2, Step 3 - Deprecated LogisticRegression Parameter

### What Was Wrong

The AI-generated baseline pipeline explicitly passed `penalty="l2"` to
`LogisticRegression`. In the project's scikit-learn 1.9.1 environment, that
argument emits a `FutureWarning`: `penalty` was deprecated in 1.8 and is
scheduled for removal in 1.10. The fitted model still used L2 regularization,
but the explicit argument made the notebook less portable to the next version.

### How We Detected It

The warning appeared repeatedly when rerunning the training-only baseline in
Step 4. A focused check confirmed that explicitly passing `"l2"` and relying on
the constructor's default produce identical predictions with the tested
solver, while omitting the argument removes the warning.

### How We Corrected It

We removed the redundant `penalty="l2"` argument from the Step 3 baseline and
the Step 4 pipeline. The default L2 behavior is retained.

### How We Verified the Correction

The focused prediction comparison passed, and the corrected nested baseline
completed without the `penalty` deprecation warning. The Step 3 CV protocol and
regularization grid were otherwise unchanged.

## Week 2, Step 4 - AutoML Candidate Initialization Order

### What Was Wrong

The first AI-generated Step 4 draft constructed `AUTO_CANDIDATES` from
`MODEL_SPECS` before defining `MODEL_SPECS`. Executing the training-only cells
therefore raised `NameError` before the AutoML searches could start.

### How We Detected It

We executed the notebook cells through model-search setup without running the
holdout evaluation. The traceback identified the undefined `MODEL_SPECS`
reference. No holdout metrics were computed in this failed run.

### How We Corrected It

We moved the derived `AUTO_CANDIDATES` mapping below the `MODEL_SPECS`
definition, so candidate names are built only after their model specifications
exist.

### How We Verified the Correction

We reran all training-only cells. The five-fold nested grouped searches,
baseline comparisons, engineered-feature comparisons, and final training-only
refit completed; every training row received one outer-fold prediction. The
holdout scoring cell was not run in this verification.
