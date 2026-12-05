# Deployment

[← Back to CreditScope documentation](README.md)

CreditScope is deployed as two services:

| Part | Host | Live URL |
|---|---|---|
| Frontend (React dashboard) | Vercel | https://credit-scope-nine.vercel.app |
| Backend (FastAPI) | Render | https://creditscope-b873.onrender.com |
| API documentation (Swagger UI) | Render | https://creditscope-b873.onrender.com/api/docs |

```mermaid
flowchart LR
    user["Browser"]
    vercel["Vercel<br/>static build of frontend/"]
    render["Render<br/>python -m creditscope.api<br/>(FastAPI + Uvicorn)"]
    files[("models/ · reports/ · app_assets/<br/>verified at startup")]

    user -- "HTML, JS, CSS" --> vercel
    user -- "fetch /api/* (CORS)" --> render
    render --> files
```

## How to read this page

Some deployment settings can be confirmed from outside, and some are visible only in the Render and
Vercel dashboards. Each setting below is marked:

- **Verified:** confirmed on 5 December 2026 by requests to the live services.
- **Inferred:** follows from observed behaviour, but the dashboard value itself was not seen.
- **Not verified:** the intended setting from the deployment plan. It was not independently
  confirmed and may differ from the actual configuration.

## Verification results

Checked on **5 December 2026** with read-only requests and two test predictions using public example
customers.

| Check | Result | Status |
|---|---|---|
| Backend served by Render | Responses carry Render headers (`x-render-origin-server: uvicorn`, `rndr-id`) | Verified |
| Frontend served by Vercel | Responses carry `Server: Vercel` and `X-Vercel-Id` | Verified |
| `GET /api/health` | HTTP 200, `"status": "ok"`; model SHA-256 `4575557042f07cfdab07fe3d54aa30f72f758c03fe824f2b3119fdabdeed1583` (the committed model); threshold `0.22131194174289703`; all startup checks passed, including 5 of 5 example customers | Verified |
| Swagger UI `/api/docs` | HTTP 200, "CreditScope API - Swagger UI" | Verified |
| OpenAPI schema | "CreditScope API" version 0.1.0 with the 12 endpoints that are in the code | Verified |
| Read-only API data | All 11 read-only GET endpoints returned **exactly** the responses recorded from the local API | Verified |
| Live predictions | Example customers 2561 (probability 0.025778…) and 20722 (0.847879…) returned responses **identical** to the recorded ones | Verified |
| Input validation | Invalid input returned HTTP 422 naming the invalid fields (`PAY_0`, `SEX`) | Verified |
| Security headers | `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`; `Cache-Control: no-store` on `/api/predict` | Verified |
| CORS from the Vercel site | Preflight HTTP 200 with `access-control-allow-origin: https://credit-scope-nine.vercel.app` | Verified |
| CORS from another site | Preflight from `https://example.com` rejected (HTTP 400, no allow-origin header) | Verified |
| Frontend loads | `/` returns HTTP 200 with the title "CreditScope" | Verified |
| Single-page-app rewrite | Direct requests to `/fairness` and to an unknown path return the app (HTTP 200) | Verified |
| Frontend uses the Render API | The deployed JavaScript contains `https://creditscope-b873.onrender.com` as the API base URL | Verified |
| Production error message | The deployed JavaScript contains the cold-start message and **does not** contain the local start command | Verified |
| Backend root `/` | HTTP 404 (expected: the API serves only `/api/...` paths) | Verified |

## Backend on Render

### What the code requires

These facts come from the project's code:

- **Start:** the API runs with `python -m creditscope.api`. It reads `API_HOST` and `API_PORT` from
  the environment (defaults `127.0.0.1` and `8000`).
- **Package install:** the code finds its files relative to the installed package
  (`PROJECT_ROOT = Path(__file__).resolve().parents[3]`), so the project must be installed in
  editable mode (`pip install -e .`) from the repository root, after `pip install -r requirements.txt`.
- **Python:** `pyproject.toml` requires Python `>=3.12,<3.13`.
- **Files:** the model, metadata, metrics, reports, figures and app assets are committed in the
  repository, and the API verifies them at startup. The dataset is not needed.
- **Health check path:** `/api/health`.

### Environment variables

| Variable | Value | Status |
|---|---|---|
| `CORS_ORIGINS` | Allows `https://credit-scope-nine.vercel.app` | **Inferred.** The API allows exactly this origin and rejects others; the variable itself was not seen. |
| `API_HOST` | A non-local address such as `0.0.0.0` | **Inferred.** The service is reachable from the internet, which the default `127.0.0.1` would not allow. The exact value was not seen. |
| `API_PORT` | Render's assigned port | **Not verified** |
| `PYTHON_VERSION` | `3.12.10` was planned | **Not verified** |
| `LOG_LEVEL` | Default `INFO` unless set | **Not verified** |

No secrets are needed. The API uses no keys, passwords or tokens.

### Service settings

| Setting | Planned value | Status |
|---|---|---|
| Build command | `pip install -r requirements.txt && pip install -e .` | **Not verified** |
| Start command | `API_PORT=${PORT:-10000} python -m creditscope.api` | **Not verified** |
| Health check path | `/api/health` | **Not verified** as a dashboard setting (the endpoint itself works) |
| Region | Singapore | **Not verified** |
| Instance type | Free | **Not verified** |

### Cold starts

Render documents that **free** web services spin down after 15 minutes without traffic and take about
a minute to spin up again (see [References](References.md)). Whether this service is on the free
instance type is **not verified** here. The frontend is built to handle a sleeping backend either way:

- A failed connection, or a 502/503/504 response, is treated as "backend unavailable".
- The production build then shows: "Cannot reach the CreditScope API. The backend runs on a free
  hosting plan that goes to sleep after 15 minutes without use. Waking it up takes about a minute.
  Please wait a moment, then select Try again." This is the app's own wording, written for the planned
  free instance; it is not evidence of the actual instance type.
- Every data page and the Risk Prediction result area offer a **Try again** button.

During the checks on 5 December 2026 the backend was already awake (for example, `/api/health`
answered in about 0.4 seconds), so no cold start was observed.

## Frontend on Vercel

### What the code requires

| Item | Value (from the repository) |
|---|---|
| Project folder | `frontend/` |
| Install | `npm ci` (uses `package-lock.json`) |
| Build | `npm run build` (type-check, then `vite build`) |
| Output | `frontend/dist` |
| Node.js | `"engines": {"node": "22.x"}` in `package.json` |
| API address | `VITE_API_BASE_URL`, read at **build time**; a trailing `/` is removed |
| Routing | `frontend/vercel.json` rewrites every path to `/index.html` |

`frontend/vercel.json`:

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

On the live site, real files such as the JavaScript bundles are still served as themselves (verified
while checking the deployed JavaScript), so only page routes fall back to `index.html`.

### Environment variables and settings

| Setting | Value | Status |
|---|---|---|
| `VITE_API_BASE_URL` | `https://creditscope-b873.onrender.com` | **Verified** (the value is in the deployed JavaScript) |
| Root directory | `frontend` | **Inferred.** `frontend/vercel.json` takes effect on the live site. |
| Framework preset | Vite | **Not verified** |
| Install / build / output | `npm ci` / `npm run build` / `dist` | **Not verified** as dashboard settings |
| Node.js version used for the build | 22.x expected from `package.json` | **Not verified** |
| Plan | Hobby (free) was planned | **Not verified** |

### Deployed code version

The live frontend contains the production error message added in commit
[`7179078`](https://github.com/ShaikAliAbbas494/CreditScope/commit/717907844cddccdd2627616057cd6445211152df)
("Prepare CreditScope for Render and Vercel deployment"), so it was built from that commit or a later
one. The exact deployed commits of the frontend and the backend were **not verified**. The backend
serves the same model fingerprint and the same results as the repository.

## How to check the deployment yourself

```bash
# Backend health: expect "status": "ok" and the model SHA-256 above
curl https://creditscope-b873.onrender.com/api/health

# CORS: the Vercel origin is allowed
curl -i -X OPTIONS https://creditscope-b873.onrender.com/api/predict \
  -H "Origin: https://credit-scope-nine.vercel.app" \
  -H "Access-Control-Request-Method: POST" \
  -H "Access-Control-Request-Headers: content-type"

# Frontend routing: a direct link to a page returns the app
curl -I https://credit-scope-nine.vercel.app/fairness
```

If the backend instance sleeps when idle (as Render's free instances do), the first request may take
about a minute.

## Updating the deployment

1. Make and test changes locally (backend tests, frontend tests, type check, lint and build).
2. Do not change the model or the fingerprinted files. The API refuses to start if they differ from the
   values recorded in `src/creditscope/api/constants.py`.
3. Commit and push to GitHub.
4. Redeploy on Render and Vercel. Whether automatic deploys on push are enabled was **not verified**.
5. If the Vercel address changes, update `CORS_ORIGINS` on Render. Use the exact origin, with no
   trailing `/`; the origin must match exactly.
6. Repeat the checks above.

## Known gaps

- The CreditScope repository README does not yet contain the live links, and it still lists Node.js
  "22.12 or newer". Both updates are pending.
- There is no custom domain, authentication or rate limiting.
