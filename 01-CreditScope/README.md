# 01 – CreditScope

**Explainable credit-default risk prediction with XGBoost and SHAP, a separate fairness audit, a
FastAPI backend and a React dashboard.**

> **Educational prototype. Not for real lending decisions.** CreditScope is trained on a public
> credit-card dataset from Taiwan (2005). It is not a credit score, not a lending policy and not
> validated for any real-world use. SHAP values describe how the model uses its inputs; they do not
> show causes. The fairness audit reports statistical disparities; it does not certify the model as
> fair.

## Links

| | |
|---|---|
| Live app (frontend, Vercel) | https://credit-scope-nine.vercel.app |
| Live API (backend, Render) | https://creditscope-b873.onrender.com |
| Interactive API docs (Swagger UI) | https://creditscope-b873.onrender.com/api/docs |
| Source code | https://github.com/ShaikAliAbbas494/CreditScope |
| Documented version | commit [`7179078`](https://github.com/ShaikAliAbbas494/CreditScope/commit/717907844cddccdd2627616057cd6445211152df) |

The live links were checked on 5 December 2026 (see [Deployment](Deployment.md)). The backend is
hosted on Render. If its instance is on Render's free tier, it sleeps when unused and the first request
after a quiet period can take about a minute; the instance type of this service has not been
independently verified.

## Status

| Item | Status |
|---|---|
| Modelling pipeline (Steps 3–8) | Complete. Outputs are saved and fingerprinted. |
| Final evaluation on the held-out test set | Complete. Run once and locked. |
| Fairness audit | Complete |
| Web app (API and dashboard) | Complete |
| Automated tests | Backend 279 passed, frontend 89 passed (5 December 2026) |
| Deployment | Live on Render (backend) and Vercel (frontend) |

## Key results at a glance

Final held-out test set: 6,000 customers, 1,327 defaults, used once. All numbers come from
`reports/step6_test_metrics.json` and `reports/step6_test_report.md` in the project repository.

| Metric | XGBoost (95% bootstrap interval) |
|---|---|
| ROC-AUC | 0.7732 [0.7586, 0.7877] |
| PR-AUC | 0.5387 [0.5094, 0.5678] |
| Brier score | 0.1376 [0.1321, 0.1435] |
| At the frozen threshold 0.22131194174289703 | precision 0.4514, recall 0.6292, F1 0.5257, 30.8% flagged |

Ranking ability is clearly better than random but moderate. See [Model Evaluation](Model-Evaluation.md).

## Documents

| Document | Contents |
|---|---|
| [Overview](Overview.md) | Objectives, problem statement, motivation, key features |
| [Architecture](Architecture.md) | Modelling pipeline, runtime architecture, data flow, diagrams |
| [Tech Stack](Tech-Stack.md) | Languages, frameworks, libraries and tools, with versions |
| [Dataset](Dataset.md) | Source, licence, structure, preprocessing, split, limitations |
| [Implementation](Implementation.md) | Modules, feature engineering, model training, API and frontend internals |
| [Model Evaluation](Model-Evaluation.md) | Validation and final test results, thresholds, calibration, error analysis |
| [Explainability and Fairness](Explainability-and-Fairness.md) | SHAP explanations and the fairness audit |
| [Testing](Testing.md) | Backend and frontend test suites, safeguards, verification results |
| [Limitations and Security](Limitations-and-Security.md) | Limitations, responsible use, privacy and security measures |
| [API Documentation](API-Documentation.md) | All 12 endpoints with request and response examples |
| [User Guide](User-Guide.md) | Using the live app, and installing and running it locally |
| [Deployment](Deployment.md) | Render and Vercel deployment, configuration, verified links |
| [References](References.md) | Dataset citation, papers, library documentation |

## Figures

Figures are linked from the project repository at the documented commit. No screenshots of the app
are included.
