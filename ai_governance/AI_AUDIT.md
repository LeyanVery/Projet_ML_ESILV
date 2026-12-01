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
