# API Documentation

[← Back to CreditScope documentation](README.md)

| | |
|---|---|
| Live base URL | https://creditscope-b873.onrender.com |
| Interactive docs (Swagger UI) | https://creditscope-b873.onrender.com/api/docs |
| OpenAPI schema | https://creditscope-b873.onrender.com/api/openapi.json |
| Local base URL | http://127.0.0.1:8000 |
| API title and version | CreditScope API 0.1.0 |

The live backend is hosted on Render. Render's free instances sleep after 15 minutes without traffic
and take about a minute to wake up (Render documentation). The instance type of this service has not
been independently verified, so treat a slow first request as possible, not certain.

All endpoints are **read-only** except `POST /api/predict`, which computes a prediction **without
storing it**. There is no authentication, because nothing is stored and no secrets are involved. The
root path `/` is not an endpoint and returns 404.

The examples below are **real responses recorded from the running API** (the project's
`frontend/src/test/fixtures/`). On 5 December 2026 the live API returned exactly these responses.

## Endpoints

| Method | Path | Returns |
|---|---|---|
| GET | `/api/health` | Status, model fingerprint, trees used/stored, threshold, startup checks |
| GET | `/api/model-info` | Model details, inputs, training summary, validation and test metrics, dataset attribution, limitations, disclaimer |
| GET | `/api/input-schema` | The 22 input fields with sections, allowed codes (documented vs undocumented) and training ranges |
| GET | `/api/examples` | The 5 Step 5 example customers (22 inputs only, from the validation set) |
| POST | `/api/predict` | Probability, flag decision, SHAP contributions, strongest factors, warnings, verification results |
| GET | `/api/metrics/performance` | The saved Step 6 metrics file (`reports/step6_test_metrics.json`), byte-for-byte |
| GET | `/api/metrics/fairness` | The saved Step 7 metrics file (`reports/step7_fairness_metrics.json`), byte-for-byte |
| GET | `/api/visualization/test-predictions` | Aggregated chart data (risk histogram, ROC and PR curve points); no individual rows |
| GET | `/api/reports` | List of the 6 available reports |
| GET | `/api/reports/{report_id}` | One report: JSON with `id`, `title` and `markdown` (the report text) |
| GET | `/api/figures` | List of the 16 figures |
| GET | `/api/figures/{name}` | One figure as PNG |
| GET | `/api/docs`, `/api/openapi.json` | Swagger UI and OpenAPI schema |

## `GET /api/health`

```bash
curl https://creditscope-b873.onrender.com/api/health
```

```json
{
  "status": "ok",
  "model_sha256": "4575557042f07cfdab07fe3d54aa30f72f758c03fe824f2b3119fdabdeed1583",
  "trees_used": 95,
  "trees_stored": 145,
  "threshold": 0.22131194174289703,
  "startup_checks": {
    "model_sha256_verified": true,
    "threshold_verified": true,
    "trees_used": 95,
    "trees_stored": 145,
    "tree_copy_max_abs_prob_diff": 0.0,
    "examples_verified": 5
  }
}
```

## `GET /api/model-info`

Returns these top-level fields: `name`, `version`, `model_sha256`, `trees_used`, `trees_stored`,
`threshold`, `threshold_repr`, `threshold_source`, `comparison_threshold`, `inputs`,
`excluded_from_inputs`, `engineered_features`, `training`, `validation_metrics`, `test_metrics`,
`versions`, `dataset`, `limitations`, `disclaimer`.

For example, `training` includes `rows_fit: 4000`, `rows_validation: 1000`, the XGBoost parameters and
`best_iteration: 94` (that is, 95 trees), and `versions` is
`{"python": "3.12.10", "sklearn": "1.9.1", "xgboost": "3.4.1", "pandas": "2.3.3"}`.

## `GET /api/input-schema`

Returns `sections`, `fields` (22 entries), `training_rows` (4000) and a `note` ("Values outside the
training range are accepted with a warning.").

Sections: `profile` (Customer profile), `repayment` (Repayment history, April–September 2005), `bill`
(Bill amounts), `payment` (Payment amounts).

Example field (shortened):

```json
{
  "name": "PAY_0",
  "label": "Repayment status, September 2005",
  "section": "repayment",
  "kind": "code",
  "help": "-1 = paid duly; 1-8 = months late; 9 = nine or more months late. -2 and 0 are undocumented codes kept as separate categories.",
  "options": [
    {"value": -2, "label": "-2: undocumented code", "documented": false},
    {"value": -1, "label": "-1: paid duly", "documented": true},
    {"value": 0, "label": "0: undocumented code", "documented": false},
    {"value": 1, "label": "1: 1 month late", "documented": true}
  ]
}
```

## `GET /api/examples`

Returns `description`, `verification` and `customers`. Each customer has `id`, `label`, `inputs` (the
22 model inputs only) and `verified_probability`. The five IDs are 2561, 20722, 23360, 11421 and
25985.

## `POST /api/predict`

### Request

A JSON object with **exactly these 22 fields**:

`LIMIT_BAL`, `EDUCATION`, `MARRIAGE`, `AGE`, `PAY_0`, `PAY_2`, `PAY_3`, `PAY_4`, `PAY_5`, `PAY_6`,
`BILL_AMT1` … `BILL_AMT6`, `PAY_AMT1` … `PAY_AMT6`.

| Field | Allowed values |
|---|---|
| `LIMIT_BAL` | > 0 and ≤ 100,000,000 |
| `EDUCATION` | integer 0–6 |
| `MARRIAGE` | integer 0–3 |
| `AGE` | integer 21–100 |
| `PAY_0`, `PAY_2` … `PAY_6` | integer -2 to 9 |
| `BILL_AMT1` … `BILL_AMT6` | -100,000,000 to 100,000,000 |
| `PAY_AMT1` … `PAY_AMT6` | 0 to 100,000,000 |

Example: customer 2561, one of the example customers.

```bash
curl -X POST https://creditscope-b873.onrender.com/api/predict \
  -H "Content-Type: application/json" \
  -d '{"LIMIT_BAL": 310000, "EDUCATION": 1, "MARRIAGE": 2, "AGE": 32,
       "PAY_0": -2, "PAY_2": -2, "PAY_3": -2, "PAY_4": -2, "PAY_5": -2, "PAY_6": -2,
       "BILL_AMT1": 20138, "BILL_AMT2": 8267, "BILL_AMT3": 65993, "BILL_AMT4": 8543,
       "BILL_AMT5": 1695, "BILL_AMT6": 750,
       "PAY_AMT1": 8267, "PAY_AMT2": 66008, "PAY_AMT3": 8543, "PAY_AMT4": 1695,
       "PAY_AMT5": 750, "PAY_AMT6": 7350}'
```

### Response (HTTP 200)

Recorded response. The `contributions` list (22 entries) and the `lowered` list (5 entries) are
shortened here with `…`.

```json
{
  "probability": 0.025778217241168022,
  "threshold": 0.22131194174289703,
  "flagged": false,
  "decision": "not_flagged",
  "base_value_logodds": -1.2655965089797974,
  "base_value_probability": 0.22001198895723706,
  "logodds": -3.6321085176896304,
  "contributions": [
    {
      "feature": "LIMIT_BAL",
      "value": 310000.0,
      "shap": -0.16702726483345032,
      "description": "LIMIT_BAL: credit limit = NT$310,000 — lowered the model's risk estimate (-0.167 log-odds)"
    },
    {
      "feature": "EDUCATION",
      "value": 1,
      "shap": -0.0018588211387395859,
      "description": "EDUCATION: education code 1 (graduate school) — lowered the model's risk estimate (-0.002 log-odds)"
    },
    "…"
  ],
  "raised": [
    {
      "feature": "PAY_AMT5",
      "value": 750.0,
      "shap": 0.026291707530617714,
      "description": "PAY_AMT5: amount paid May 2005 = NT$750 — raised the model's risk estimate (+0.026 log-odds)"
    },
    {
      "feature": "PAY_AMT4",
      "value": 1695.0,
      "shap": 0.010006939060986042,
      "description": "PAY_AMT4: amount paid Jun 2005 = NT$1,695 — raised the model's risk estimate (+0.010 log-odds)"
    }
  ],
  "lowered": [
    {
      "feature": "PAY_AMT2",
      "value": 66008.0,
      "shap": -0.791488528251648,
      "description": "PAY_AMT2: amount paid Aug 2005 = NT$66,008 — lowered the model's risk estimate (-0.791 log-odds)"
    },
    {
      "feature": "PAY_0",
      "value": -2,
      "shap": -0.5222855567117222,
      "description": "PAY_0: repayment status Sep 2005 = -2 (undocumented code) — lowered the model's risk estimate (-0.522 log-odds)"
    },
    "…"
  ],
  "warnings": [],
  "verification": {
    "additivity_error_logodds": 6.475020200014114e-07,
    "probability_error": 1.558900247777828e-08,
    "native_shap_max_diff": 0.0,
    "tolerance_logodds": 0.0001,
    "tolerance_probability": 1e-05,
    "passed": true
  },
  "model_sha256": "4575557042f07cfdab07fe3d54aa30f72f758c03fe824f2b3119fdabdeed1583",
  "disclaimer": "Educational prototype trained on a public 2005 Taiwanese dataset. It is not a lending decision, not a credit score, and not validated for any real-world use. SHAP values describe how this model uses its inputs; they do not show causes."
}
```

Field meanings:

| Field | Meaning |
|---|---|
| `probability` | Estimated probability of default next month |
| `threshold`, `flagged`, `decision` | Flagged (`"flagged"`) when probability ≥ 0.22131194174289703, otherwise `"not_flagged"` |
| `base_value_logodds`, `base_value_probability` | The model's average starting point |
| `logodds` | Base value + sum of all contributions |
| `contributions` | One SHAP contribution per input (22), in log-odds, with a plain-language description |
| `raised` / `lowered` | Up to 5 strongest factors in each direction |
| `warnings` | Values outside the range of the 4,000 training rows, or codes never seen in training. Each warning has `field`, `value` and `message`. |
| `verification` | Results of the SHAP checks; `passed` is always `true` in a successful response |

Responses to `/api/predict` carry `Cache-Control: no-store`.

### Validation error (HTTP 422)

Missing fields, extra fields (including `SEX` and `ID`), wrong types, NaN or Infinity, and values outside
the allowed ranges are rejected. The response names the field and the problem, but **never echoes
the submitted values**. Recorded example (a `PAY_0` value above 9 and an extra `SEX` field):

```json
{
  "detail": [
    {"loc": ["body", "PAY_0"], "msg": "Input should be less than or equal to 9", "type": "less_than_equal"},
    {"loc": ["body", "SEX"], "msg": "Extra inputs are not permitted", "type": "extra_forbidden"}
  ]
}
```

### Explanation failure (HTTP 500)

If an explanation fails its verification checks, no result is returned:

```json
{"detail": "The explanation failed its verification checks, so no result was returned."}
```

## `GET /api/metrics/performance` and `GET /api/metrics/fairness`

Return the saved files `reports/step6_test_metrics.json` and `reports/step7_fairness_metrics.json`
**byte-for-byte**. Both files are fingerprint-checked at startup. See
[Model Evaluation](Model-Evaluation.md) and [Explainability and Fairness](Explainability-and-Fairness.md)
for their contents.

## `GET /api/visualization/test-predictions`

Aggregated chart data built in Step 8 from the saved test predictions. It contains no individual rows.
Top-level fields: `generated_utc`, `title`, `data_source`, `source_sha256`, `n`, `n_default`,
`consistency_checks`, `histogram` (`model`, `bin_width`, `bins`, `threshold`, `flagged_at_threshold`),
`curves_note`, and `xgboost` and `logistic_regression` (each with `roc_auc`, `pr_auc`, `roc`, `pr` and
`operating_points`).

## `GET /api/reports` and `GET /api/reports/{report_id}`

```json
{
  "reports": [
    {"id": "step4-validation", "title": "Step 4 - Validation report"},
    {"id": "step5-shap", "title": "Step 5 - SHAP explanation report"},
    {"id": "step6-test", "title": "Step 6 - Final holdout test report"},
    {"id": "step7-fairness", "title": "Step 7 - Fairness audit report"},
    {"id": "step7-provenance", "title": "Step 7 - Provenance note"},
    {"id": "step8-figure-provenance", "title": "Step 8 - Figure provenance note"}
  ]
}
```

`GET /api/reports/step6-test` returns JSON with `id`, `title` and `markdown`, the full text of the
report. Unknown IDs return 404.

## `GET /api/figures` and `GET /api/figures/{name}`

`/api/figures` lists the 16 figures, each with `name`, `title` and `step`. For example:
`{"name": "shap_summary_bar_grouped.png", "title": "SHAP global importance (22 inputs)", "step": 5}`.

`/api/figures/{name}` returns the PNG, for example
https://creditscope-b873.onrender.com/api/figures/step6_roc_pr_test.png. Only allow-listed names are
served; anything else returns 404.

## Errors summary

| Status | When |
|---|---|
| 200 | Success |
| 404 | Unknown path, report ID or figure name |
| 422 | Invalid prediction input |
| 500 | A prediction's explanation failed verification |
| 400 | A CORS preflight request from an origin that is not allowed (live deployment) |

## CORS

The live API allows cross-origin requests only from `https://credit-scope-nine.vercel.app`, for `GET`
and `POST` with the `Content-Type` header. Without `CORS_ORIGINS` set (the local default), no CORS headers
are sent.
