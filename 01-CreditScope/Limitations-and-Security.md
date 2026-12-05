# Limitations and Security

[← Back to CreditScope documentation](README.md)

## Responsible use

> **Educational prototype only.** CreditScope is not a credit score, not a lending decision and not
> validated for real-world use. Do not use it to make or support decisions about real people.

The dashboard shows this disclaimer on every page, and every API prediction includes it in its
`disclaimer` field.

## Model and data limitations

| Limitation | Detail |
|---|---|
| Old, single-source data | One dataset from one country and period (Taiwan, 2005). Results may not transfer to other populations, products or times. |
| Small training set | Trained on 4,000 rows, without hyperparameter search |
| Educational threshold | The threshold maximises F1 on validation data. A real policy would weigh the cost of each error type, regulation and a fairness review. |
| Moderate performance | Test ROC-AUC 0.773. At the frozen threshold, about 55% of flagged customers did not default and 37% of defaulters were missed. |
| Blind spot | Defaulters without a recent late payment are often missed (recall 0.155 for September status -2, 0.201 for status 0). |
| Explanations are not causes | SHAP shows how the model uses its inputs, not why a customer defaulted. The explanations are not legally compliant adverse-action notices. |
| No fairness guarantee | The audit reports observed disparities with unadjusted intervals. It does not show that the model is fair or unbiased. AGE and MARRIAGE are model inputs, and other inputs may be associated with SEX. |
| Undocumented codes | Several category codes have no documented meaning. The model treats them as separate categories without interpreting them. |
| Historical reports unchanged | The reports are kept exactly as generated. Some statements describe the state at the time of writing; for example, the Step 4 report says the model files are not committed, but the two required model files were later added so the app can run. |
| Re-training breaks the app | `python -m creditscope.train` overwrites the model files, after which the API refuses to start because the model no longer matches its fingerprint. The final evaluation is locked against a second run. |

## Deployment limitations

| Limitation | Detail |
|---|---|
| Possible cold starts | Render's free instances sleep after 15 minutes without traffic and take about a minute to wake up (general Render behaviour). The instance type of this service is **not verified**, so this may or may not apply. Either way, the dashboard explains a delay and offers a Try again button. See [Deployment](Deployment.md#cold-starts). |
| No user accounts | There is no login or authentication. Nothing is stored, so there is no user data to protect. |
| No rate limiting | The API has no request rate limiting of its own. |
| No custom domain | The app uses the default `vercel.app` and `onrender.com` addresses. |

## Privacy and data handling

- **No dataset files in the repository.** `data/` is excluded by `.gitignore`, including the raw file,
  the train and test partitions, and the per-customer test predictions.
- **Only aggregated test results are served.** The API returns summary metrics, curves and
  histograms, never individual test-set predictions.
- **Example customers** come from the validation set of the public dataset and carry only their 22
  model inputs (no SEX, no outcome).
- **Nothing is stored.** Prediction inputs are not logged, saved or echoed back in error messages.
  Server logs record only the method, path, status code and duration.
- **Inputs travel only in the request body** (`POST`), never in the URL, and the browser app never
  writes them to the console.

## Security measures

| Measure | Implementation |
|---|---|
| Integrity checks at startup | Model, metadata and Step 6/7 metrics are checked against full SHA-256 values recorded in the source code; app data files against `app_assets/manifest.json`. The API does not start if any file differs. |
| Safe model loading | The model is a joblib (pickle) file, and loading a pickle can execute code. Its SHA-256 is checked **before** it is loaded, and only the verified bytes are loaded. |
| Strict input validation | Exactly 22 fields with strict types and ranges; extra fields (including `SEX`), NaN and Infinity are rejected with HTTP 422. |
| Allow-listed files only | Reports and figures are served by name from a fixed list. Request paths are never joined onto file paths, and traversal attempts return 404. |
| Restricted CORS | No CORS headers unless `CORS_ORIGINS` is set. In production, only the Vercel frontend's origin is allowed; requests from other origins were verified to be rejected. |
| Security headers | `X-Content-Type-Options: nosniff` and `Referrer-Policy: no-referrer` on every response; `Cache-Control: no-store` on predictions. Verified on the live API. |
| Local by default | Without configuration, the backend listens on `127.0.0.1` only. |
| No secrets | The project needs no API keys or passwords. Real `.env` files are excluded from Git; only `.env.example` templates are committed. |
| Read-only runtime | The app never writes files and never opens anything under `data/` (proven by a test with an audit hook). |
| Byte-exact artifacts | `.gitattributes` stores fingerprinted files byte-for-byte, so line-ending conversion cannot change them. |

## Licence

- CreditScope's source code is released under the **MIT License**.
- The UCI dataset is **not** covered by that licence. It is published under **CC BY 4.0**, and files
  derived from it (model, reports, figures, example customers) keep that attribution.
