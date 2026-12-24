# Explainable Machine Learning for Severe Wasting in Bangladeshi Children

## Study overview

This study uses the Bangladesh Multiple Indicator Cluster Survey (MICS) child dataset to examine whether routinely collected child, maternal, and household characteristics can help identify children at elevated risk of **severe wasting**. Severe wasting is defined using the World Health Organization weight-for-height z-score threshold (WHZ < -3).

The analysis combines predictive modelling with model interpretation. It is designed as a risk-identification exercise, not as a causal study: model associations and feature contributions should not be interpreted as proof that a predictor causes severe wasting.

## Data

The analysis uses the revised MICS child dataset, `MICS-child-ISRC-revised.dta`.

The final modelling notebooks report **22,311 children**, including **552 severe-wasting cases**. The unweighted prevalence in this modelling sample is **2.47%** (approximately 2.52% when weighted by the survey child weight). The sample is also examined by age:

| Age group | Children | Severe-wasting cases | Unweighted prevalence |
|---|---:|---:|---:|
| Under 2 years | 8,888 | 297 | 3.34% |
| 2–4 years | 13,423 | 255 | 1.90% |
| All children | 22,311 | 552 | 2.47% |

The low prevalence makes this an imbalanced classification problem. All final machine-learning notebooks use the survey child weight (`chweight`) in model fitting and evaluation, and household/cluster identifiers (`hh1`) to keep observations from the same cluster together during cross-validation.

## Final modelling files

### 1. CatBoost — `Catboost2-final.ipynb`

The CatBoost workflow uses 32 predictors covering child age and sex, birth and newborn characteristics, antenatal and delivery care, feeding and diet, recent illness, household socioeconomic conditions, geography, and maternal characteristics. Four nominal predictors are handled as native categorical features.

The notebook tunes a regularized CatBoost model within the training data and evaluates it using **repeated, stratified, household-grouped cross-validation (5 folds × 3 repeats)**. It includes early stopping, probability calibration, training-fold threshold selection, subgroup evaluation, and permutation-based feature assessment. SHAP and LIME analyses are used to interpret the fitted model.

### 2. Random Forest — `RandomForest2-final.ipynb`

The Random Forest workflow uses the same outcome and survey/cluster structure, with 49 model columns after categorical predictors are one-hot encoded. It uses a regularized parameter grid, repeated stratified group cross-validation (5 folds × 3 repeats), training-fold threshold selection, probability calibration, subgroup evaluation, and permutation-based feature assessment.

### 3. Ridge logistic regression — `ridge_logit_final.smcl`

The Stata log records an age-stratified elastic-net logistic workflow configured with `alpha = 0` (ridge penalty). It evaluates separate models for children under 2 and children aged 2–4 using five household-grouped folds, with thresholds selected on the training folds. The logged complete-case samples are 8,387 children (280 cases) for the under-2 model and 13,185 children (249 cases) for the 2–4 model.

The pooled out-of-fold results in the log are:

| Age group | ROC-AUC | PR-AUC | Accuracy | Precision | Sensitivity | Specificity | F1 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Under 2 years | 0.6142 | 0.0483 | 0.8126 | 0.0533 | 0.2750 | 0.8311 | 0.0892 |
| 2–4 years | 0.5220 | 0.0211 | 0.8906 | 0.0262 | 0.1325 | 0.9052 | 0.0438 |

The Stata log is retained as the available `ridge_logit_final` artifact; it is an SMCL log file rather than an `.ipynb` notebook.

### 4. XGBoost — `xgboost_and_lightgbm.ipynb`

The XGBoost workflow uses the same outcome and survey/cluster structure as the Random Forest, with 49 model columns after categorical predictors are one-hot encoded. It uses a regularized grid of 8 configurations (tree depth, minimum child weight and L2 penalty) with early stopping, repeated stratified group cross-validation (5 folds × 3 repeats) with 3 inner folds, training-fold threshold selection, sigmoid probability calibration, and subgroup evaluation for children under 2 and aged 2–4.

### 5. LightGBM — `xgboost_and_lightgbm.ipynb`

The LightGBM workflow uses the same outcome, survey/cluster structure and 49 model columns as XGBoost. It uses a regularized grid of 8 configurations (tree depth and number of leaves, minimum child samples and L2 penalty) with early stopping, repeated stratified group cross-validation (5 folds × 3 repeats) with 3 inner folds, training-fold threshold selection, sigmoid probability calibration, and subgroup evaluation for children under 2 and aged 2–4.

## Selected results from the final machine-learning notebooks

The following figures are the mean classification results across the 15 held-out test folds, with survey-weighted metrics. Classification metrics use the F1-optimal threshold selected from training data.

| Model / age group | ROC-AUC | PR-AUC | No-skill PR-AUC | Brier score | Sensitivity | Precision | F1 |
|---|---:|---:|---:|---:|---:|---:|---:|
| CatBoost — all children | 0.611 | 0.050 | 0.025 | 0.0244 | 0.158 | 0.059 | 0.083 |
| CatBoost — under 2 | 0.621 | 0.066 | 0.033 | 0.0318 | 0.288 | 0.059 | 0.095 |
| CatBoost — ages 2–4 | 0.551 | 0.034 | 0.020 | 0.0194 | 0.010 | 0.054 | 0.016 |
| Random Forest — all children | 0.601 | 0.047 | 0.025 | 0.0244 | 0.174 | 0.058 | 0.085 |
| Random Forest — under 2 | 0.622 | 0.062 | 0.033 | 0.0319 | 0.318 | 0.058 | 0.096 |
| Random Forest — ages 2–4 | 0.520 | 0.031 | 0.020 | 0.0194 | 0.011 | 0.107 | 0.018 |
| XGBoost — all children | 0.606 | 0.048 | 0.025 | 0.0244 | 0.158 | 0.058 | 0.080 |
| XGBoost — under 2 | 0.615 | 0.063 | 0.033 | 0.0319 | 0.293 | 0.058 | 0.093 |
| XGBoost — ages 2–4 | 0.543 | 0.031 | 0.020 | 0.0194 | 0.007 | 0.038 | 0.007 |
| LightGBM — all children | 0.606 | 0.047 | 0.025 | 0.0244 | 0.159 | 0.056 | 0.078 |
| LightGBM — under 2 | 0.617 | 0.060 | 0.033 | 0.0319 | 0.294 | 0.056 | 0.090 |
| LightGBM — ages 2–4 | 0.541 | 0.031 | 0.020 | 0.0194 | 0.006 | 0.132 | 0.009 |

The final CatBoost, Random Forest, XGBoost and LightGBM results show modest discrimination overall, with more useful ranking performance among children under 2. Performance is weak for children aged 2–4. Because severe wasting is uncommon, accuracy alone is not an informative measure of model quality; PR-AUC, sensitivity, precision, calibration, and the proportion of children flagged should be considered together. The reported results do not support treating any of these models as a standalone diagnostic tool.

## Reproducibility

1. Clone or download this repository.
2. Install the Python dependencies used by the relevant notebook, including pandas, numpy, matplotlib, scikit-learn, statsmodels, CatBoost, XGBoost, and LightGBM; the CatBoost notebook also uses SHAP and LIME for interpretation.
3. Open the required final notebook and run its cells in order.
4. Keep the revised Stata dataset in the same working directory as the notebooks, or update the `DATA_PATH` variable.

The CatBoost, Random Forest, and XGBoost/LightGBM notebooks create their respective output directories when run. Their evaluation design, saved predictions, diagnostics, and interpretation plots are documented in the notebooks themselves.

## Interpretation and limitations

- The outcome is rare, so false negatives and false positives remain important even when ROC-AUC is above 0.5.
- Cross-validation is grouped by household/cluster to reduce leakage between training and test folds.
- Survey weights are used in the machine-learning fitting/evaluation workflows, but grouped cross-validation is not a complete replacement for a full complex-survey variance design.
- The study is cross-sectional. Predictive importance and model coefficients describe patterns in the observed data and do not establish causality.
- The ridge-logistic complete-case samples differ by age group and from the full machine-learning sample because its predictor sets require different non-missing observations.

## Repository contents

The repository retains the final modelling artifacts, the revised MICS dataset, and the existing folder structure. The modelling folders are retained as empty directories and can be populated again when the notebooks are rerun.
