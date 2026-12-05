# User Guide

[← Back to CreditScope documentation](README.md)

> **Educational prototype. Not for real lending decisions.**

## Part 1 — Using the live app

Open **https://credit-scope-nine.vercel.app**.

**If a page says "Cannot reach the CreditScope API":** the backend may be waking up after a period
without use (on Render's free tier this takes about a minute). Wait a moment, then select **Try again**.

### Pages

| Page | What you can do |
|---|---|
| **Overview** | Read what CreditScope does and does not do; see the headline test metrics, model information (threshold, trees, model fingerprint, dataset, software versions), the credit-risk distribution and the known limitations. |
| **Risk Prediction** | Enter a customer's 22 inputs, or load one of the 5 example customers, and get a prediction with its explanation. |
| **Model Performance** | See the test metrics with 95% intervals, ROC and precision-recall curves, calibration, confusion matrices, other thresholds, and the error analysis. |
| **Fairness & Bias** | Choose an attribute (SEX, AGE, MARRIAGE, EDUCATION) and a model/threshold, and compare groups with intervals; read how to interpret the audit. |
| **Reports** | Read the original Step 4–8 reports and browse the 16 figures. |

Every chart has a **Show data table** option. Use the theme button in the top bar to switch between
light and dark mode. On small screens, open the menu with the navigation button.

### Making a prediction

1. Open **Risk Prediction**.
2. Select **Load example** to fill in an example customer, or enter values yourself. The form is
   grouped into Customer profile, Repayment history, Bill amounts and Payment amounts.
   - Invalid values are marked next to the field.
   - Values that are allowed but were not seen in the 4,000 training rows get a note.
3. Select **Predict risk**.
4. Read the result:
   - **Probability:** the estimated probability of default next month.
   - **Decision:** flagged if the probability is at least the frozen threshold 0.22131194174289703.
   - **SHAP chart:** which inputs raised or lowered this estimate (in log-odds).
   - **Strongest factors** in each direction, in plain language.
   - **Warnings** for values outside the training range.

If you change an input after predicting, the page shows "Inputs changed" so you know the result
belongs to the earlier values.

Remember: the explanation shows how the model uses the inputs, **not** what causes default.

### Using the API directly

Open the Swagger UI at **https://creditscope-b873.onrender.com/api/docs** to try every endpoint in the
browser. See [API Documentation](API-Documentation.md) for examples.

---

## Part 2 — Running CreditScope locally (Windows, PowerShell)

### Prerequisites

| Tool | Version |
|---|---|
| Python | 3.12 (the project requires `>=3.12,<3.13`). Check with `py -3.12 --version`. |
| Node.js | 22.x with npm (`frontend/package.json` sets `"engines": {"node": "22.x"}`). Check with `node --version`. |
| Git | Any recent version |

The dataset is **not** needed to run the app or the API tests. The saved model, reports and app data
files are included in the repository.

> **Note:** the CreditScope repository's own README still says "Node.js 22.12 or newer". The
> `package.json` requirement is now `22.x`. Updating that README line is a pending change.

### 1. Get the code

```powershell
git clone https://github.com/ShaikAliAbbas494/CreditScope.git CreditScope
cd CreditScope
```

### 2. Set up the backend

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip install -e .
```

The last command installs the `creditscope` package from `src/` in editable mode, so that
`python -m creditscope.api` can find it.

Optional: copy `.env.example` to `.env` to change settings. The defaults (host `127.0.0.1`, port
`8000`) work without a `.env` file, and no secret keys are needed.

### 3. Set up the frontend

```powershell
cd frontend
npm ci
cd ..
```

Optional: copy `frontend/.env.example` to `frontend/.env.local` only if the backend runs at a
different address.

### 4. Run the app

Use two PowerShell windows, both opened in the project folder.

**Window 1, backend** (FastAPI on http://127.0.0.1:8000):

```powershell
.\.venv\Scripts\python.exe -m creditscope.api
```

At startup the backend checks the model and results files against their recorded SHA-256
fingerprints and stops with an error if any file differs.

**Window 2, frontend** (Vite on http://127.0.0.1:5173):

```powershell
cd frontend
npm run dev
```

Open **http://127.0.0.1:5173**. The Vite dev server forwards `/api` requests to the backend. If the
backend is not running, the pages say so and show the command that starts it.

Swagger UI for the local API: **http://127.0.0.1:8000/api/docs**.

To stop either server, press `Ctrl+C` in its window.

### Optional: production build

```powershell
cd frontend
npm run build      # type-checks, then builds into frontend/dist
npm run preview    # serves the build on http://127.0.0.1:4173
```

### Example: prediction from PowerShell

With the local backend running:

```powershell
$examples = Invoke-RestMethod http://127.0.0.1:8000/api/examples
$body = $examples.customers[0].inputs | ConvertTo-Json
$result = Invoke-RestMethod http://127.0.0.1:8000/api/predict -Method Post -ContentType "application/json" -Body $body

$result.probability          # estimated default probability
$result.decision             # "flagged" or "not_flagged"
$result.raised  | Select-Object feature, shap, description
$result.lowered | Select-Object feature, shap, description
$result.verification.passed  # True: the explanation passed its checks
```

Windows PowerShell 5.1 may display the dash (—) in `description` as `â`. The API sends correct UTF-8;
PowerShell 5.1 decodes JSON responses that do not declare a character set differently.

### Running the tests

See [Testing](Testing.md#how-to-run-the-tests).

### Important: do not retrain

`python -m creditscope.train` overwrites the model files and the Step 4 report. The API then refuses
to start, because the model no longer matches its recorded fingerprint. The final evaluation
(`python -m creditscope.evaluate`) is locked against a second run.
