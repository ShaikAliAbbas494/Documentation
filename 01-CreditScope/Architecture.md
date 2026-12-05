# Architecture

[← Back to CreditScope documentation](README.md)

CreditScope has two parts that run at different times:

1. **An offline modelling pipeline** (Steps 3–8). It was run once, step by step, and its outputs
   (model, reports, metrics, figures, app data files) are saved in the repository.
2. **A runtime web application.** A FastAPI backend loads those saved outputs, verifies them and
   serves them read-only, and a React dashboard displays them. The app recomputes no metrics and
   never opens the dataset.

## 1. Modelling pipeline

```mermaid
flowchart TD
    raw["UCI .xls file<br/>30,000 rows<br/>(local only, not in Git)"]
    split["Step 3 · split.py<br/>group-aware stratified split"]
    train_part["Train partition<br/>24,000 rows"]
    test_part["Test partition<br/>6,000 rows<br/>(opened once, in Step 6)"]
    sample["Training sample<br/>5,000 rows"]
    train["Step 4 · train.py<br/>4,000 fit / 1,000 validation rows<br/>baseline, logistic regression, XGBoost"]
    model[("models/<br/>XGBoost pipeline + metadata")]
    explain["Step 5 · explain.py<br/>SHAP on the 1,000 validation rows"]
    evaluate["Step 6 · evaluate.py<br/>one-time final test evaluation"]
    preds["test_predictions.csv<br/>(local only, not in Git)"]
    fairness["Step 7 · fairness.py<br/>audit of the saved test predictions"]
    assets["Step 8 · build_app_assets.py<br/>input ranges, example customers,<br/>aggregated chart data"]
    reports[("reports/<br/>reports, metrics JSON, 16 figures")]
    appassets[("app_assets/")]

    raw --> split
    split --> train_part
    split --> test_part
    train_part --> sample --> train --> model
    model --> explain --> reports
    model --> evaluate
    test_part --> evaluate
    evaluate --> reports
    evaluate --> preds --> fairness --> reports
    model --> assets --> appassets
```

Important properties of the pipeline:

- The **test partition was read once**, in Step 6, after every model setting had been frozen. A
  preregistration file (`reports/step6_preregistration.json`) was written before it was read, and a
  lock file (`reports/step6.lock`) makes a second run fail.
- The **fairness audit (Step 7) reads only the saved test predictions**. It does not reopen the test
  partition and does not load or fit any model.
- The dataset files, partitions and per-customer predictions are kept **locally only**; they are
  excluded from Git.

## 2. Runtime application

### Deployed (production)

```mermaid
flowchart LR
    user["User's browser"]
    vercel["Vercel<br/>static React build<br/>credit-scope-nine.vercel.app"]
    render["Render<br/>FastAPI + Uvicorn<br/>creditscope-b873.onrender.com"]
    files[("Saved files, read-only<br/>models/ · reports/ · app_assets/")]

    user -- "loads the dashboard first" --> vercel
    user -- "then calls /api/* (CORS)" --> render
    render -- "verified once at startup" --> files
```

- The browser downloads the dashboard (HTML, JavaScript, CSS) from **Vercel**.
- The dashboard then calls the **Render** API directly. The API address is built into the frontend at
  build time through `VITE_API_BASE_URL`.
- The API allows cross-origin requests only from the configured frontend origin (`CORS_ORIGINS`).

### Local development

```mermaid
flowchart LR
    browser["Browser<br/>127.0.0.1:5173"]
    vite["Vite dev server<br/>forwards /api/*"]
    api["FastAPI backend<br/>127.0.0.1:8000"]
    files[("models/ · reports/ · app_assets/")]

    browser --> vite --> api --> files
```

Locally, the Vite dev server forwards `/api` requests to the backend, so no CORS configuration is
needed.

## 3. Backend design

The backend (`src/creditscope/api/`) follows one principle: **load and verify everything once at
startup, then serve from memory.**

At startup (`AppState` in `main.py` and `ModelService` in `service.py`):

1. The model file's full SHA-256 is checked against the value recorded in `constants.py`
   **before** the file is loaded. The model is a joblib (pickle) file, and loading an untrusted pickle
   can execute code, so the check comes first.
2. The model metadata and the Step 6 and Step 7 metrics files are checked against their recorded
   SHA-256 values.
3. The app data files in `app_assets/` are checked against `app_assets/manifest.json`.
4. The service confirms the model predicts with 95 trees (of 145 stored) and that the frozen
   threshold equals `0.22131194174289703`.
5. The five example customers are re-scored and must reproduce their recorded probabilities.
6. The six allow-listed reports and the 16 figures are read into memory.

If any check fails, the API **does not start**. After startup, requests never read files, and nothing
under `data/` is ever opened.

Request handling:

- `POST /api/predict` validates the 22 inputs (Pydantic), builds the 53 engineered features, predicts
  with the 95-tree model, computes SHAP contributions on an in-memory copy of the model and verifies
  them before responding. If verification fails, the API returns an error instead of an unverified
  explanation.
- The read-only endpoints return the saved metrics files byte-for-byte, the aggregated chart data,
  and the allow-listed reports and figures.
- A middleware adds `X-Content-Type-Options: nosniff` and `Referrer-Policy: no-referrer` to every
  response and `Cache-Control: no-store` to predictions. It logs only the method, path, status and
  duration, never request bodies.

## 4. Frontend design

The frontend (`frontend/`) is a single-page React application built with Vite.

| Layer | Location | Role |
|---|---|---|
| App shell | `src/app/`, `src/components/layout/` | Routes, sidebar and mobile navigation, top bar, theme toggle, the always-visible educational disclaimer |
| API client | `src/api/client.ts`, `useApi.ts` | Typed `fetch` calls, caching of read-only data, error classification (network, validation, HTTP, cancelled) |
| Pages | `src/pages/` | Overview, Risk Prediction, Model Performance, Fairness & Bias, Reports, and a not-found page |
| Charts | `src/components/charts/` | ROC, precision-recall, calibration, confusion matrix, risk histogram, SHAP and group-interval charts (Recharts), each with a data-table view |
| UI kit | `src/components/ui/` | Buttons, cards, alerts, tabs, tables, loading and error states |

Pages are loaded lazily. All numbers shown come from the API; when the API cannot be reached the
pages show an error and a **Try again** button and never show invented values.

On Vercel, `frontend/vercel.json` rewrites every path to `index.html`, so direct links and page
refreshes on routes such as `/fairness` work.

## 5. Repository structure

```
CreditScope/
├── src/creditscope/
│   ├── split.py               Step 3: group-aware train/test split and 5,000-row sample
│   ├── features.py            the 22 inputs -> 53 engineered features; code validation
│   ├── train.py               Step 4: baselines, XGBoost, validation metrics, threshold
│   ├── explain.py             Step 5: verified SHAP explanations
│   ├── evaluate.py            Step 6: one-time final test evaluation
│   ├── fairness.py            Step 7: fairness audit of the saved test predictions
│   ├── build_app_assets.py    Step 8: read-only data files for the app
│   └── api/                   FastAPI app: config, constants, schemas, model service, reports
├── tests/                     pytest suite (API, features, evaluation, SHAP, fairness)
├── models/                    frozen XGBoost pipeline (.joblib) and its metadata (.json)
├── reports/                   Step 4–8 reports, metrics JSON, preregistration, lock, figures/
├── app_assets/                input ranges, example customers, aggregated test summary, manifest
├── frontend/                  React + TypeScript dashboard (Vite), vercel.json
├── docs/DATASET.md            dataset source, checks, code meanings, protected attributes
├── data/                      local data only; not committed (empty placeholders)
├── .env.example               backend settings template (no secrets required)
├── pyproject.toml             package definition (Python 3.12)
└── requirements.txt           Python dependencies
```
