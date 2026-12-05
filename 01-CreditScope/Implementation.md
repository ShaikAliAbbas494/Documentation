# Implementation

[← Back to CreditScope documentation](README.md)

This page describes how the pipeline, the model, the API and the dashboard are implemented. File
paths refer to the [CreditScope repository](https://github.com/ShaikAliAbbas494/CreditScope).

## 1. Python modules

| Module | Step | Responsibility |
|---|---|---|
| `src/creditscope/split.py` | 3 | Group-aware stratified train/test split; 5,000-row training sample |
| `src/creditscope/features.py` | 4 | Fixed rules turning the 22 inputs into 53 engineered features; code validation |
| `src/creditscope/train.py` | 4 | Prior-rate baseline, logistic regression and XGBoost; validation metrics; threshold selection; saving the model |
| `src/creditscope/explain.py` | 5 | SHAP computation and verification; example selection; plain-language descriptions |
| `src/creditscope/evaluate.py` | 6 | One-time test evaluation with preflight checks, preregistration, lock file and bootstrap intervals |
| `src/creditscope/fairness.py` | 7 | Group metrics, disparities and intervals from the saved test predictions |
| `src/creditscope/build_app_assets.py` | 8 | Input ranges, example customers and aggregated chart data for the app, plus their manifest |
| `src/creditscope/api/` | App | FastAPI app: `config.py`, `constants.py`, `schemas.py`, `service.py`, `reports.py`, `main.py`, `__main__.py` |

Each pipeline step is run as a module, for example `python -m creditscope.split`. The steps have
already been run, and their outputs are saved in the repository.

## 2. Feature engineering

`features.py` applies **fixed rules taken from the dataset documentation**. Nothing is learned from
data, so this step cannot leak information between training, validation and test rows.

| Raw input | Engineered features | Count |
|---|---|---|
| `PAY_0`, `PAY_2` … `PAY_6` (each) | `_code_-2`, `_code_-1`, `_code_0` (three separate status indicators), `_delayed` (yes/no), `_delay_months` (the code 1–9 when delayed, otherwise **missing**, not 0) | 6 × 5 = 30 |
| `LIMIT_BAL`, `AGE`, `BILL_AMT1–6`, `PAY_AMT1–6` | Passed through unchanged (no scaling; negative bill amounts kept) | 14 |
| `EDUCATION` | One-hot: graduate school, university, high school, others, undocumented (codes 0/5/6) | 5 |
| `MARRIAGE` | One-hot: married, single, others, undocumented (code 0) | 4 |
| **Total** | | **53** |

- `ID` and `SEX` are never features.
- An unknown code or a missing value raises an error instead of being guessed.
- The input DataFrame is never modified; a new one is returned.
- The transformer is the first step of the saved scikit-learn pipeline, so the API applies exactly
  the same rules as training.

## 3. Model training (Step 4)

**Data.** Only the 5,000-row training sample was read. It was split with the same group-aware
method into 4,000 fit rows and 1,000 validation rows. The test partition was not read.

**Models compared:**

| Model | Configuration |
|---|---|
| Prior-rate baseline | `DummyClassifier(strategy="prior")`: predicts the training default rate for everyone |
| Logistic regression | Pipeline: features → `SimpleImputer(constant 0)` for the missing `delay_months` values → `StandardScaler` → `LogisticRegression(max_iter=5000, random_state=42)` |
| **XGBoost** (selected) | Pipeline: features → `XGBClassifier`; missing values handled natively; no class weighting |

**XGBoost parameters** (from `reports/step4_validation_report.md`):

```json
{"objective": "binary:logistic", "n_estimators": 1000, "early_stopping_rounds": 50,
 "eval_metric": "logloss", "learning_rate": 0.05, "max_depth": 4, "min_child_weight": 5,
 "subsample": 0.8, "colsample_bytree": 0.8, "tree_method": "hist", "random_state": 42, "n_jobs": -1}
```

- Early stopping on the validation log loss selected **95 trees**. The saved model stores 145 trees
  and predicts with the first 95.
- **No hyperparameter search** was performed.
- **Threshold:** the value that maximises F1 on the validation set, **0.22131194174289703**. A
  customer is flagged when probability ≥ threshold. This is an educational choice, not a lending policy.
- The validation set was used for both early stopping and threshold selection, so validation results
  are slightly optimistic. The unbiased estimate comes from the test set (Step 6).

**Saved artifacts:**

| File | SHA-256 (first 16 characters) |
|---|---|
| `models/creditscope_xgb_pipeline.joblib` | `4575557042f07cfd…` |
| `models/creditscope_xgb_metadata.json` | `d6870312534bc748…` |

The full fingerprints are recorded in `src/creditscope/api/constants.py`, and the API refuses to
start if either file differs.

## 4. SHAP explanations (Step 5)

Implemented in `explain.py` and reused by the API:

1. SHAP values are computed with TreeSHAP on an **in-memory copy of the model that contains exactly the
   95 trees** the pipeline predicts with. The saved model file is never modified.
2. Every explanation is **verified** before it is used:
   - additivity: base value + sum of contributions = model log-odds (tolerance 1e-4);
   - probability: the sigmoid of that sum equals the pipeline's probability (tolerance 1e-5);
   - agreement with XGBoost's own TreeSHAP (`pred_contribs`).
3. The 53 engineered contributions are summed back into the **22 original inputs** (valid because
   SHAP values are additive).
4. Each contribution gets a plain-language description, for example "PAY_AMT2: amount paid Aug 2005 =
   NT$66,008 — lowered the model's risk estimate (-0.791 log-odds)".
5. Up to 5 factors are listed in each direction (raised / lowered), ignoring contributions smaller than
   0.001 log-odds.

Example selection for the report follows fixed rules (`explain.select_examples`): a required example,
the most confident correct alarm, the most confident false alarm, the most confident miss and a
borderline case. See [Explainability and Fairness](Explainability-and-Fairness.md).

## 5. Final evaluation (Step 6)

`evaluate.py` runs **once**:

1. **Preflight, before the test file is opened.** It confirms that the model and metadata fingerprints,
   the training data fingerprints, the 95-tree setting, the validation metrics and the recomputed
   thresholds all match Step 4, and that no lock file exists.
2. **Preregistration.** Every frozen setting is written to `reports/step6_preregistration.json`.
3. **Test read once.** The file's SHA-256 must match the split report; the bytes that are hashed are
   the bytes that are parsed.
4. **Predictions saved before metrics** (`data/processed/test_predictions.csv`, local only).
5. **Metrics** with 95% percentile intervals from 2,000 bootstrap resamples (seed 42), including a
   paired bootstrap for the XGBoost vs logistic-regression ROC-AUC difference.
6. **Lock file** `reports/step6.lock` makes a second run fail.

Results are in [Model Evaluation](Model-Evaluation.md).

## 6. Fairness audit (Step 7)

`fairness.py` reads **only** the saved test predictions (6,000 rows). Before computing anything new, it
reproduces every Step 6 number derivable from that file (metrics, all 9 confusion matrices,
calibration tables, bootstrap intervals). Groups are fixed in advance, and a group counts as reliable
with at least 100 customers, 30 defaulters and 30 non-defaulters. See
[Explainability and Fairness](Explainability-and-Fairness.md).

## 7. App data files (Step 8)

`build_app_assets.py` writes the files the app serves, and a manifest with their SHA-256 values:

| File | Contents |
|---|---|
| `app_assets/input_ranges.json` | Minimum and maximum of each input (and observed codes) in the 4,000 fit rows, for training-range warnings |
| `app_assets/example_customers.json` | The 5 Step 5 example customers (validation set): their 22 inputs only and their verified probability |
| `app_assets/test_prediction_summary.json` | Aggregated chart data: risk histogram and ROC / PR curve points, with no individual rows |
| `app_assets/manifest.json` | SHA-256 of the three files above |

While it runs, the script installs a guard that blocks any attempt to open the test partition.

## 8. API implementation

| File | Role |
|---|---|
| `api/config.py` | Settings from environment variables or `.env`: `API_HOST` (default `127.0.0.1`), `API_PORT` (default `8000`), `LOG_LEVEL` (default `INFO`), `CORS_ORIGINS` (default empty = no CORS headers) |
| `api/constants.py` | File paths, the recorded SHA-256 fingerprints, the frozen threshold, the disclaimer |
| `api/schemas.py` | Pydantic models: `CustomerInput` (22 fields, strict types, extra fields forbidden, no NaN/Infinity), `PredictionResponse`; field descriptions and sections for the input form |
| `api/service.py` | `ModelService`: verified loading, startup checks, prediction, SHAP, range warnings |
| `api/reports.py` | The allow-list of 6 reports and 16 figures |
| `api/main.py` | `create_app()`: routes, CORS, security headers, logging, error handlers |
| `api/__main__.py` | Entry point for `python -m creditscope.api` (runs Uvicorn with the configured host and port) |

**Input validation (`CustomerInput`):**

| Field | Rule |
|---|---|
| `LIMIT_BAL` | > 0 and ≤ 100,000,000 |
| `EDUCATION` | integer 0–6 |
| `MARRIAGE` | integer 0–3 |
| `AGE` | integer 21–100 |
| `PAY_0`, `PAY_2` … `PAY_6` | integer -2 to 9 |
| `BILL_AMT1–6` | -100,000,000 to 100,000,000 |
| `PAY_AMT1–6` | 0 to 100,000,000 |

Any other field (including `SEX` and `ID`), a missing field or a wrong type returns HTTP 422. Error
responses give the field, message and error type, but **never echo the submitted values**.

**Prediction flow** (`ModelService.predict`):

1. The probability comes from the saved pipeline (`predict_proba`), the same way as in Step 6.
2. SHAP values are computed on the engineered features with the 95-tree copy and verified. If
   verification fails, the API returns HTTP 500 with "The explanation failed its verification checks,
   so no result was returned."
3. Contributions are grouped to the 22 inputs, sorted, and the strongest raised and lowered factors
   are listed.
4. Range warnings are added for values outside the 4,000 training rows' range, or codes never seen in
   training.

## 9. Frontend implementation

**Pages** (`frontend/src/pages/`):

| Page | Route | Contents |
|---|---|---|
| Overview | `/` | What CreditScope does and what it is not; key performance indicators; model information (threshold, trees, SHA-256 fingerprint, dataset, software); credit-risk distribution; known limitations |
| Risk Prediction | `/predict` | Input form in sections with validation and training-range hints; 5 example customers; result with probability, flag decision, SHAP contribution chart and the strongest factors |
| Model Performance | `/performance` | Test metrics with intervals; ROC and precision-recall curves; calibration; confusion matrices at the frozen threshold and at 0.5; other thresholds (context only); error analysis and limitations |
| Fairness & Bias | `/fairness` | Attribute and model/threshold selectors; group comparison chart; disparity summary; comparison with the reference group; calibration and AUC by group; integrity checks; the original Step 7 chart; how to read the audit |
| Reports | `/reports` | The 6 reports rendered from Markdown, and a gallery of the 16 figures |

**API client** (`src/api/client.ts`):

- The base URL comes from `VITE_API_BASE_URL` at build time; it is empty in development, where the
  Vite proxy is used.
- Read-only responses are cached; predictions are never cached and are sent only in a POST body.
- Errors are classified as `network`, `validation`, `http`, `parse` or `aborted`. A failed connection and
  502/503/504 responses count as "backend unavailable".
- Customer inputs are never written to the browser console.

**Backend-unavailable handling.** The message depends on the build:

- Development build: "Cannot reach the CreditScope API. Make sure the backend is running…" with the
  local start command.
- Production build: "Cannot reach the CreditScope API. The backend runs on a free hosting plan that
  goes to sleep after 15 minutes without use. Waking it up takes about a minute. Please wait a moment,
  then select Try again."

  This is the app's own wording, written for the planned free Render instance. The actual instance
  type is not independently verified; see [Deployment](Deployment.md#cold-starts).

Every data page offers a **Try again** button. On the Risk Prediction page, the button re-sends the
same inputs. Rejected inputs (HTTP 422) get field messages instead, because retrying would not help.

**Accessibility and usability:** every chart has a data-table view, danger alerts use `role="alert"`,
the educational disclaimer is always visible, and there are light and dark themes and a mobile
navigation dialog.
