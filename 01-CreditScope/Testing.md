# Testing

[← Back to CreditScope documentation](README.md)

CreditScope has automated backend tests (pytest) and frontend tests (Vitest), plus safeguards built
into the pipeline and the API. The results below are from **5 December 2026**.

## Latest results

| Suite | Command | Result |
|---|---|---|
| Backend (pytest) | `.\.venv\Scripts\python.exe -m pytest --deselect tests/test_features.py::test_test_partition_unchanged` | **279 passed, 0 failed, 1 deselected** (2 warnings) |
| Frontend tests (Vitest) | `npm test` | **89 passed** in 8 test files |
| Frontend type check | `npm run typecheck` | Passed |
| Frontend lint | `npm run lint` | Passed, 0 warnings |
| Frontend production build | `npm run build` | Passed |

**About the deselected backend test.** `tests/test_features.py::test_test_partition_unchanged` opens
the protected held-out test partition (`data/processed/test.csv`) to check its fingerprint. The project
rule is that this file is never reopened after the one-time final evaluation, so the test is always
deselected. The 5 December 2026 run was also watched by a separate audit helper (not part of the
repository) that records every attempt to open `test.csv`: it recorded **0 attempts**. With this one
test deselected, no other backend test opens the file.

**On a fresh clone without the local data files,** the tests that need the dataset outputs are
skipped automatically. A fresh-clone check of the earlier commit `f073024` gave 259 passed and 21
skipped. Commit `7179078` changed only frontend files.

## Backend tests (`tests/`)

| File | Test functions | What it covers |
|---|---|---|
| `test_api.py` | 31 | The FastAPI app (details below) |
| `test_features.py` | 19 | Repayment-code mapping (-2, -1 and 0 kept distinct), EDUCATION and MARRIAGE mapping with undocumented codes kept separate from "others", unknown codes and missing values raise errors, SEX and ID ignored, input not modified, no leakage in the validation split, training code never references the test partition |
| `test_explain.py` | 15 | 95-tree copy, SHAP additivity, probability conversion, agreement with native TreeSHAP, model file unchanged, grouping to the 22 inputs, non-causal wording, cautious labels for undocumented codes, deterministic example selection. Uses validation rows only. |
| `test_evaluate.py` | 16 | Step 6 logic: preflight checks and their failure cases, lock file, test file read once with fingerprint checks, preregistration never overwritten, bootstrap, calibration slope and intercept, error analysis, paired AUC difference, overlap check. Never reads the real test partition. |
| `test_fairness.py` | 22 | Step 7 logic: only allowed files read, predictions unchanged, integrity checks, hand-calculated counts and rates, "not estimable" handling, reliability rule, largest-group reference, age bins, bootstrap, report wording makes no fairness or compliance claims. Never reads the original test partition. |

Many test functions are parametrized, so pytest counts 280 tests in total (279 passed plus 1
deselected).

**Safeguards proven by `test_api.py`:**

- The running app **never opens anything under `data/`**. An audit hook records every file opened
  during the app's lifetime.
- The API probability is **exactly** the pipeline's `predict_proba`; the threshold is exact; the
  model uses 95 of 145 trees.
- The API refuses to start with a wrong model fingerprint or a wrong threshold.
- Every explanation passes the SHAP checks, and all five Step 5 examples reproduce the report.
- Strict input validation: SEX, unknown codes, missing fields, NaN and Infinity are rejected, and
  validation errors do not echo the inputs.
- Only allow-listed reports and figures can be served; path traversal attempts return 404.
- No CORS headers by default; predictions are sent with `Cache-Control: no-store`.
- Customer inputs never appear in logs.
- Historical artifacts (model, metrics, reports) are unchanged, by full SHA-256.

## Frontend tests (`frontend/src/`)

| File | Tests (`it` blocks) | What it covers |
|---|---|---|
| `api/client.test.ts` | 11 | Recorded responses passed through unchanged; network, 502/503/504, 422 and other HTTP errors; caching; cancellation; predictions only in POST bodies; inputs never logged |
| `app/App.test.tsx` | 10 | Routing and layout; disclaimer on every page; behaviour when the backend is down (no invented numbers; local instructions in development; the cold-start explanation and Try again in production); mobile navigation |
| `pages/pages.test.tsx` | 22 | Each page's content against the recorded API responses; prediction flow; 422 field messages; Try again on a failed prediction |
| `pages/predict/fieldValidation.test.ts` | 5 | Form validation and training-range notes |
| `components/ui/ui.test.tsx` | 9 | KPI tiles never show a number while loading or failed; loading, error (with a working retry button) and empty states; buttons; keyboard-accessible tabs; data tables |
| `components/layout/ThemeToggle.test.tsx` | 3 | Light and dark theme |
| `lib/format.test.ts` | 9 | Number and percentage formatting |
| `test/deployConfig.test.ts` | 4 | `vercel.json` single-page-app rewrite; Node `22.x` in `package.json` and `package-lock.json` |

Several blocks use `it.each`, so Vitest runs 89 tests in total.

**Recorded fixtures.** The frontend tests use **real responses recorded from the running API**
(`frontend/src/test/fixtures/`, with a SHA-256 manifest), not invented data. Tests can therefore check
that the pages show exactly the numbers the API returns.

## Safeguards built into the pipeline

| Safeguard | Where |
|---|---|
| Preregistration written before the test file was read | `reports/step6_preregistration.json` |
| Lock file refusing a second final evaluation | `reports/step6.lock` |
| Test file fingerprint checked; bytes hashed = bytes parsed | `evaluate.py` |
| Fairness audit reproduces every Step 6 number before computing new ones | `fairness.py` |
| Guard blocking the test partition while building app assets | `build_app_assets.py` |
| SHA-256 checks of model, metadata and metrics at API startup | `api/service.py`, `api/main.py` |
| Fingerprinted files stored byte-for-byte in Git | `.gitattributes` |

## Live deployment check (5 December 2026)

The deployed app was checked against the recorded fixtures:

- all 11 read-only GET endpoints returned **exactly** the recorded responses;
- live predictions for example customers 2561 and 20722 were **identical** to the recorded responses;
- invalid input was rejected with HTTP 422, naming the invalid fields.

Details: [Deployment](Deployment.md#verification-results).

## How to run the tests

Backend, from the project folder (Windows PowerShell):

```powershell
.\.venv\Scripts\python.exe -m pytest --deselect tests/test_features.py::test_test_partition_unchanged
```

This is the safe test selection: it runs every backend test except the one that opens the protected
test partition, and reproduces the result above (279 passed, 1 deselected) when the local data files
are present. On a fresh clone without `data/`, the tests that need the dataset outputs are skipped.

> **Do not run plain `pytest` on a machine that has the local data files.** Without the `--deselect`
> option, `test_test_partition_unchanged` opens `data/processed/test.csv`. The CreditScope
> repository's own README currently shows the plain command; correcting it there is a pending change.

Frontend, from `frontend/`:

```powershell
npm test
npm run typecheck
npm run lint
npm run build
```
