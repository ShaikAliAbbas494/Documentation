# Overview

[← Back to CreditScope documentation](README.md)

## What CreditScope is

CreditScope estimates the probability that a credit-card customer will **default on next month's
payment**, explains each estimate with **SHAP**, and audits how the model's decisions differ across
demographic groups. It is available as a web app with a Python backend and a React frontend:

- **Live app:** https://credit-scope-nine.vercel.app
- **Live API documentation:** https://creditscope-b873.onrender.com/api/docs
- **Source code:** https://github.com/ShaikAliAbbas494/CreditScope

> **Educational prototype. Not for real lending decisions.** It is not a credit score, not a
> lending policy and not validated for any real-world use.

## Problem statement

Lenders estimate the risk that a borrower will fail to pay, then decide whom to review or flag. A
useful risk model must do three things:

1. **Rank risk well.** Customers who later default should receive higher scores.
2. **Explain its outputs.** A person reviewing a score should see which inputs pushed it up or down.
3. **Be examined for group differences.** Outcomes can differ across groups even when a protected
   attribute is not used as an input.

CreditScope addresses these three points on a public benchmark dataset, as a learning project. It
predicts the dataset's target, `default payment next month` (1 = default), from 22 customer inputs:
credit limit, education, marital status, age, six months of repayment status, bill amounts and
payment amounts (April–September 2005, in New Taiwan dollars).

## Motivation

The project was built to practise the full workflow of a responsible machine-learning project:

- evaluation discipline, so that reported results are not optimistic by accident;
- explanations that are mathematically verified before they are shown;
- an honest fairness audit that reports disparities without overclaiming;
- a usable application that serves only saved, verified results.

## Objectives

| Objective | How it was met |
|---|---|
| Leakage-safe data split | Group-aware, stratified split: identical input profiles never appear on both sides |
| Compare models fairly | Prior-rate baseline, logistic regression and XGBoost compared on the same validation set |
| One honest final test | Test set used **once**, after every setting was frozen. A preregistration file was written first and a lock file prevents a second run. |
| Explain every prediction | TreeSHAP contributions, checked for additivity and against XGBoost's built-in TreeSHAP |
| Audit fairness | Group comparisons across SEX, AGE, MARRIAGE and EDUCATION with confidence intervals |
| Serve results safely | A read-only API that verifies file fingerprints at startup, and a dashboard that recomputes nothing |

## Key features (implemented)

- **Leakage-safe data split.** Identical input profiles are grouped so that they never land on both
  sides of a split.
- **Models compared on validation data:** a prior-rate baseline, logistic regression and XGBoost.
- **Frozen decision threshold `0.22131194174289703`**, chosen to maximise F1 on validation data. A
  customer is flagged when the predicted probability is greater than or equal to this value.
  Threshold 0.5 is shown for comparison only.
- **One-time final evaluation** with 95% bootstrap intervals for every metric.
- **Verified SHAP explanations.** Each explanation must add up exactly to the model's output and
  agree with XGBoost's built-in TreeSHAP, or the request fails instead of returning it.
- **Fairness audit** across SEX, AGE, MARRIAGE and EDUCATION groups, with confidence intervals,
  minimum group sizes and cautious wording.
- **Integrity checks at startup.** The API refuses to start unless the model, its metadata and the
  Step 6 and Step 7 metrics files match their recorded SHA-256 fingerprints.
- **Dashboard with five pages:** Overview, Risk Prediction, Model Performance, Fairness & Bias and
  Reports. Every chart has a "Show data table" option, and there are light and dark themes.
- **Deployed** on Render (API) and Vercel (dashboard), with a clear message and a **Try again**
  button when the backend cannot be reached, for example while a sleeping instance wakes up.

## Project steps

The project was built in numbered steps. Each step's outputs are saved in the project repository.

| Step | What it did | Main output |
|---|---|---|
| Before 3 | Dataset download and verification | `docs/DATASET.md` |
| 3 | Group-aware stratified train/test split | `reports/split_report.md` |
| 4 | Model training, comparison and threshold selection | model files, `reports/step4_validation_report.md` |
| 5 | SHAP explainability | `reports/step5_shap_report.md`, 9 figures |
| 6 | One-time final test evaluation | `reports/step6_test_report.md`, metrics JSON, 2 figures |
| 7 | Fairness audit of the saved test predictions | `reports/step7_fairness_report.md`, metrics JSON, 5 figures |
| 8 | App data files and figure provenance | `app_assets/`, `reports/step8_figure_provenance.md` |
| – | FastAPI backend and React dashboard | `src/creditscope/api/`, `frontend/` |
| – | Deployment preparation and deployment | `frontend/vercel.json`, live services |

## What CreditScope is not

- Not a credit score and not a lending decision tool.
- Not validated for any population other than the 2005 Taiwanese dataset.
- Its explanations are not causes and are not legally compliant adverse-action notices.
- Its fairness audit is not a legal compliance certification and does not show that the model is fair.

See [Limitations and Security](Limitations-and-Security.md) for the full list.
