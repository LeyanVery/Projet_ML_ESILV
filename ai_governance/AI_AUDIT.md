# AI Audit

Project: Credit Card Default Prediction Using Machine Learning

Team: Leyan VERY and James HIM

This document records defects, methodological omissions and implementation risks identified in AI-assisted work through Week 3. Each entry describes the problem, detection, correction and verification. Historical entries retain the checks reported during James HIM’s initial development on December 1, 2026; those checks have not all been independently repeated. The December 2 entries distinguish Leyan VERY’s local executions from AI-assisted code review and testing. Open issues are recorded separately and are not counted as verified corrections.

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

## Week 2, Steps 2–4 - Missing Training-versus-Validation Diagnostics

Date: December 2, 2026

Review and execution: Leyan VERY, with ChatGPT assistance

### What Was Wrong

During the AI-assisted cleanup of `notebooks/02_split_baseline.ipynb`, the training-diagnostics function was removed. The original AutoML notebook also lacked an explicit comparison of training and outer-validation performance. Consequently, the saved validation metrics alone could not show the size of the generalization gap, despite the project requirement to examine overfitting and underfitting. This was an omission in the evaluation procedure rather than evidence that the existing validation scores were incorrect.

### How We Detected It

James's handover identified the missing controls. The December 2 AI-assisted review confirmed that the baseline and AutoML versions on GitHub lacked the explicit training-versus-validation diagnostic. The AutoML searches also used `return_train_score=False`; no separate comparison of fitted training and outer-validation average precision was recorded.

### How We Corrected It

We added average precision (AP) on each outer training partition and its corresponding outer validation partition, using the refitted model from that fold. The notebooks summarize the fold-level gaps and provide a comparison plot. The grouped split, inner search and outer evaluation protocol were retained. No holdout predictions are required for these diagnostics.

### How We Verified the Correction

Leyan executed both revised notebooks locally and provided their saved outputs. The AI-assisted review confirmed the following mean AP values across outer folds:

| Model | Training AP | Validation AP | Gap |
| --- | ---: | ---: | ---: |
| Logistic regression, unweighted baseline | 0.516469 | 0.511707 | 0.004762 |
| Histogram Gradient Boosting, engineered features | 0.612936 | 0.563438 | 0.049497 |
| Random Forest, engineered features | 0.702686 | 0.559598 | 0.143088 |

The larger Random Forest gap indicates a greater risk of overfitting in the tested configurations. These comparisons are descriptive; a small gap does not rule out underfitting, and learning curves or further capacity comparisons may be useful in Week 3. The baseline validation AP is reproduced in notebook 03. The models were not independently refitted as part of this audit review.

## Week 2, Step 4 - Premature Holdout Evaluation Risk

Date: December 2, 2026

Review and execution: Leyan VERY, with ChatGPT assistance

### What Was Wrong

The initial `notebooks/03_automl_v01.ipynb` included an unconditional final evaluation cell calling `final_model.predict_proba(X_test)`. Running all cells during Week 2 would therefore score the reserved holdout before the later model-selection and threshold decisions were finalized. The cell was intended for the final assessment, but its default execution conflicted with the planned workflow. This was a leakage-prevention defect, not evidence that the original holdout had already been scored.

### How We Detected It

The AI-assisted review compared the GitHub version of the final evaluation cell with the stated protocol of reserving the holdout until the final model and decision policy are fixed.

### How We Corrected It

We placed the final prediction, metric calculation and grouped bootstrap code behind an explicit `RUN_FINAL_HOLDOUT = False` guard. The evaluation remains available for the final stage but is skipped during normal Week 2 execution.

### How We Verified the Correction

Leyan ran the revised notebook and saved its outputs. The AI-assisted inspection confirmed the false flag, the guarded prediction call and the recorded output: `Final holdout evaluation skipped: reserved for the final model.` No final holdout metrics are present in this execution. This verifies the default execution path, not whether the holdout could have been accessed in an unrecorded earlier run.

## Week 2, Step 4 - Quadratic Memory Use in Threshold Selection

Date: December 2, 2026

Review and execution: Leyan VERY, with ChatGPT assistance

### What Was Wrong

The original AutoML function `cost_threshold_table` constructed a Boolean matrix with `probabilities[:, None] >= thresholds[None, :]`. With n observations and m distinct threshold candidates, this requires O(nm) memory, in addition to temporary arrays for counting false positives and false negatives. For 24,001 training observations and at most 24,002 thresholds, one Boolean matrix alone could occupy about 576 MB (decimal). This was a scalability problem, not an observed out-of-memory crash or an incorrect cost formula.

### How We Detected It

The December 2 AI-assisted code review inspected the original GitHub implementation and compared it with the sorted-probability method already used in notebook 02.

### How We Corrected It

The revised function sorts the predicted probabilities, computes cumulative positive counts and uses `searchsorted` to determine the predictions for each threshold. It retains the same threshold candidates, the same cost function c * FN + FP and the same highest-threshold tie-breaking rule. The main working arrays have linear rather than quadratic size.

### How We Verified the Correction

Leyan executed the revised AutoML notebook successfully. Its saved output for the provisional Gradient Boosting candidate at c = 5 reports 1,369 false negatives, 6,761 false positives and a simulated cost of 13,606.

During the audit review, ChatGPT extracted the revised function directly from the executed notebook and tested it against the original matrix-based computation on 100 seeded synthetic inputs (seed 42), including repeated and constant probabilities. All 400 comparisons across cost ratios 1, 2, 5 and 10 matched for the selected threshold, false negatives, false positives and total cost. This is an AI-executed verification; the students have not independently repeated it. No actual peak-memory measurement or full original-model rerun was performed.

## Open Issues and Reproducibility

The following issues are not presented as resolved AI errors:

- The saved notebook 02 output contains 810 runtime warning occurrences and notebook 03 contains 2,070. The warnings concern division by zero, overflow and invalid values in matrix multiplication. Prediction finiteness checks passed, but the numerical cause and its effect have not been independently established.
- The original split reported by James was 24,000 training and 6,000 holdout rows. Leyan's current execution uses 24,001 and 5,999, respectively, with no overlapping feature groups. The cause of the difference has not been isolated. Exact dependency versions, data ordering and split indices must be controlled before claiming full reproducibility.
- The engineered payment and utilization ratios in notebook 03 are not identical to the six-month averages explored in notebook 01. The timing and denominator conventions need financial validation before these variables are retained in a final model.
- Full-dataset exploratory analysis includes target associations. These observations must not be used to select predictors or tune the final model against holdout outcomes. Further validation must remain training-only.

The initial VIF and logistic-regression parameter entries describe portability risks, not demonstrated incorrect predictions. The initialization-order error, missing diagnostic, holdout guard and threshold memory issue describe different implementation or evaluation defects. The audit does not claim that every entry is a statistical error or that AI-executed checks constitute independent student verification.

## Week 3 - Optimization and Reporting

AI assistance was used for code explanations, debugging, methodological discussion, model comparison and report preparation. The Week 3 notebook uses nested `StratifiedGroupKFold` validation: hyperparameter searches and preprocessing are confined to training folds, and results are summarized from outer-fold predictions. The reserved holdout was not scored. HistGradientBoosting is a provisional choice by mean outer-fold average precision, and the threshold scenario is exploratory rather than a business-validated decision rule.

The team checked the code and saved experimental outputs against the notebook. AI-generated explanations remain subject to review: they do not establish feature validity, business costs, fairness, temporal generalization or final holdout performance.

### Cost-Threshold Table Interpretation Error

#### What Was Wrong

ChatGPT initially misread the cost-threshold table because its displayed columns were visually misaligned. It relied on the results for the 1:1 cost scenario instead of comparing the results for the selected 5:1 scenario, and incorrectly suggested that the selected threshold was inconsistent. It then suggested that the threshold-selection code might need correction. This was an interpretation error by the AI, not a defect in the threshold function.

#### How We Detected It

The user supplied the complete original function and a direct Python audit of the calculations. For HistGradientBoosting at c = 5, the audit confirmed that threshold 0.152069 gives FN = 1,081, FP = 7,939 and cost = 13,344. At threshold 0.5, it gives FN = 3,370, FP = 884 and cost = 17,734.

#### Correction and Verification

The user checked the calculations and corrected ChatGPT's interpretation before the analysis was finalized. The original threshold-selection function was correct and did not need modification. The temporary threshold diagnostic cell was used only for checking and was subsequently removed.

This incident shows why displayed tables should be checked against their raw values and direct calculations. Human verification remains necessary, especially when an AI interpretation could lead to an unnecessary code change.

## Week 3 - Missing Early Metric Summary and Local Execution

Date: December 7, 2026
Review and execution: Leyan VERY, with ChatGPT assistance

### What Was Wrong

The original Week 3 notebook contained an empty summary cell with retained outputs. The subsequent cost and calibration cell referenced `mean_ap`, but its next definition appeared later in the notebook. A clean sequential execution could therefore fail because the variable had not yet been defined. This is an execution-order defect, not evidence that the earlier saved metrics were fabricated or incorrect.

### Correction and Verification

The AI-assisted review identified the missing definition and proposed computing `mean_ap` from `fold_metric_records` immediately after the initial nested training loop. Leyan applied the change and executed the notebook locally. Inspection of the supplied notebook confirms an early metric summary, sequential execution counts 1 to 11, seven evaluated models and no saved error output. XGBoost initially failed to import on macOS; after Homebrew and libomp installation, XGBoost 2.1.4 imported successfully and the notebook completed. The installation issue is an environment dependency problem rather than a statistical model error.

## Week 4 - Threshold Transfer and Probability Calibration (Unresolved Limitation)

Date: December 7, 2026
Review and execution: Leyan VERY, with ChatGPT assistance

### What Was Wrong

The AI-assisted final evaluation locked the Week 3 HGB threshold of 0.16283 and then performed a new training-only hyperparameter search and refit. It did not first verify that the threshold was appropriate for the final configuration using training-only out-of-fold predictions. The final search selected `class_weight="balanced"`, which can change probability estimates. This is a methodological omission in threshold transfer, not proof that class weighting alone caused the observed result.

### How We Detected It

The supplied notebook 05 reports a Brier score of 0.180410, compared with 0.169774 for the constant-prevalence dummy. The locked threshold yields 25 false negatives and 4,167 false positives (cost 4,292), whereas 0.50 yields 480 false negatives and 964 false positives (cost 3,364). The observed cost at the locked threshold is approximately 27.6% higher under the assumed FN/FP ratio of 5. The final model nevertheless achieves ROC-AUC 0.785734 and AP 0.549488.

### Response and Remaining Limitation

We did not retune the model or threshold using the observed holdout. Instead, the final reporting retains both threshold results, the poor probability score relative to the dummy, and the limitation. A future study should establish calibration and threshold selection using training-only predictions for the intended final fitting procedure and evaluate the frozen policy on new independent data. This issue is disclosed as unresolved, not as a verified technical correction.

## Week 4 - Cross-Environment Holdout Independence (Unresolved Limitation)

James's original Week 3 run used 24,000 development rows and 6,000 holdout rows. Leyan's Weeks 2–4 local runs use 24,001 and 5,999 rows. The local Week 4 notebook verifies its own fingerprints and group separation, but the overlap with James's training partition was not established. The exact cause of the partition difference has not been isolated; package versions differ. The AI-assisted review initially proposed comparing both holdout index sets, but this comparison was not completed. Therefore, the final results are reported as internal local validation, not as a proven untouched test across all team experiments. No claim is made that contamination actually occurred for a specific observation. Historical outputs and the final internal evaluation must remain distinguishable.
