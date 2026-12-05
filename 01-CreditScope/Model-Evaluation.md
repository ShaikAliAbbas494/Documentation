# Model Evaluation

[← Back to CreditScope documentation](README.md)

All numbers on this page are copied from the project's saved reports:
[`step4_validation_report.md`](https://github.com/ShaikAliAbbas494/CreditScope/blob/717907844cddccdd2627616057cd6445211152df/reports/step4_validation_report.md),
[`step6_test_report.md`](https://github.com/ShaikAliAbbas494/CreditScope/blob/717907844cddccdd2627616057cd6445211152df/reports/step6_test_report.md)
and
[`step6_test_metrics.json`](https://github.com/ShaikAliAbbas494/CreditScope/blob/717907844cddccdd2627616057cd6445211152df/reports/step6_test_metrics.json).
Validation results and final test results are **reported separately**.

## Evaluation protocol

| Stage | Data | Used for |
|---|---|---|
| Validation (Step 4) | 1,000 rows, 221 defaults | Model comparison, early stopping, threshold selection |
| Final test (Step 6) | 6,000 rows, 1,327 defaults | **One** unbiased evaluation after everything was frozen |

- Before the test file was opened, a preflight confirmed that the model, metadata, threshold and
  validation results were unchanged, and a preregistration file recorded every frozen setting.
- The test partition was read **once**. No model, feature or threshold was changed afterwards, and a
  lock file prevents a second run.
- 95% intervals come from **2,000 bootstrap resamples** (seed 42, percentile method).
- Calibration statistics are **descriptive only**; they were never used to adjust the model.

**Metrics used:** ROC-AUC and PR-AUC (ranking), KS statistic (separation), Brier score and log loss
(probability quality). Higher is better for ROC-AUC, PR-AUC and KS; lower is better for Brier and log
loss. A random ranking scores ROC-AUC 0.5 and a PR-AUC equal to the default rate (about 0.22).

## 1. Validation results (Step 4)

| Model | ROC-AUC | PR-AUC | KS | Brier | Log loss |
|---|---|---|---|---|---|
| Prior-rate baseline | 0.5000 | 0.2210 | 0.0000 | 0.1722 | 0.5282 |
| Logistic regression | 0.7374 | 0.5305 | 0.3638 | 0.1412 | 0.4527 |
| **XGBoost** | **0.7532** | **0.5422** | **0.3809** | **0.1404** | **0.4463** |

XGBoost at the F1-selected threshold (0.221): precision 0.433, recall 0.602, F1 0.504, 30.7% flagged.
Logistic regression's own F1-selected threshold was 0.335 (precision 0.557, recall 0.466, F1 0.507).

Validation calibration (XGBoost): ECE 0.0298, with 9 of 10 bins inside their 95% interval.

> **Caveat:** the validation set was also used for early stopping and threshold selection, so these
> numbers are slightly optimistic. With about 1,000 rows they also carry sampling noise.

## 2. Final test results (Step 6)

### Threshold-free metrics

| Model | ROC-AUC | PR-AUC | KS | Brier | Log loss |
|---|---|---|---|---|---|
| **XGBoost** | **0.7732** [0.7586, 0.7877] | **0.5387** [0.5094, 0.5678] | **0.4201** [0.3950, 0.4493] | **0.1376** [0.1321, 0.1435] | **0.4365** [0.4222, 0.4514] |
| Logistic regression | 0.7603 [0.7450, 0.7757] | 0.5186 [0.4890, 0.5496] | 0.3944 [0.3692, 0.4247] | 0.1406 [0.1347, 0.1466] | 0.4470 [0.4314, 0.4639] |
| Prior-rate baseline | 0.5000 | 0.2212 | 0.0000 | 0.1723 | 0.5284 |

Brackets are 95% bootstrap intervals.

**XGBoost vs logistic regression (ROC-AUC):** +0.0129, 95% CI [0.0040, 0.0216]. The interval excludes
0, so the advantage is statistically supported on this test set, but it is small.

![ROC and precision-recall curves on the test set](https://raw.githubusercontent.com/ShaikAliAbbas494/CreditScope/717907844cddccdd2627616057cd6445211152df/reports/figures/step6_roc_pr_test.png)

### Decisions at the frozen threshold

| Threshold | Precision | Recall | F1 | Flagged | TN / FP / FN / TP |
|---|---|---|---|---|---|
| **0.22131194174289703** (frozen) | 0.4514 | 0.6292 | 0.5257 | 30.8% | 3,658 / 1,015 / 492 / 835 |
| 0.5 (comparison only) | 0.6382 | 0.3602 | 0.4605 | 12.5% | 4,402 / 271 / 849 / 478 |

Confusion matrix at the frozen threshold:

| | Predicted no default | Predicted default |
|---|---|---|
| **Actual no default** | TN = 3,658 | FP = 1,015 |
| **Actual default** | FN = 492 | TP = 835 |

At the frozen threshold, about **55% of flagged customers did not default**, and **492 of the 1,327
defaulters were missed**.

Other thresholds (reported for context only; not used to choose anything):

| Threshold | Precision | Recall | F1 | Flagged |
|---|---|---|---|---|
| 0.2 | 0.428 | 0.671 | 0.523 | 34.7% |
| 0.3 | 0.518 | 0.520 | 0.519 | 22.2% |
| 0.4 | 0.600 | 0.430 | 0.501 | 15.8% |
| 0.5 | 0.638 | 0.360 | 0.461 | 12.5% |
| 0.6 | 0.683 | 0.304 | 0.420 | 9.8% |

Logistic regression at its own frozen threshold (0.33454975054156566): precision 0.5253, recall 0.4770,
F1 0.5000, 20.1% flagged.

### Calibration (descriptive)

| Model | ECE | Bins inside 95% CI | Largest bin gap | Slope | Intercept |
|---|---|---|---|---|---|
| XGBoost | 0.0120 | 10 / 10 | 0.0301 | 0.944 | -0.086 |
| Logistic regression | 0.0210 | 7 / 10 | 0.0803 | 0.862 | -0.181 |

Method: customers are sorted by predicted probability and cut into 10 equal-size bins (about 600 rows
each). In each bin, the average prediction is compared with the observed default rate (95% Wilson
interval). ECE is the size-weighted average gap. Slope and intercept come from a logistic fit of the
outcome on the logit of the prediction (ideal: slope 1, intercept 0).

![Calibration on the test set](https://raw.githubusercontent.com/ShaikAliAbbas494/CreditScope/717907844cddccdd2627616057cd6445211152df/reports/figures/step6_calibration_test.png)

This is evidence about calibration on this dataset only, not a guarantee. The probabilities were not
recalibrated.

## 3. Validation vs test

| XGBoost metric | Validation | Validation 95% CI | Test | Test 95% CI |
|---|---|---|---|---|
| ROC-AUC | 0.7532 | [0.7123, 0.7901] | 0.7732 | [0.7586, 0.7877] |
| PR-AUC | 0.5422 | [0.4733, 0.6059] | 0.5387 | [0.5094, 0.5678] |
| KS | 0.3809 | [0.3251, 0.4585] | 0.4201 | [0.3950, 0.4493] |
| Brier | 0.1404 | [0.1259, 0.1553] | 0.1376 | [0.1321, 0.1435] |
| Log loss | 0.4463 | [0.4092, 0.4851] | 0.4365 | [0.4222, 0.4514] |

Every XGBoost test metric lies inside its validation 95% interval or is better, so there is no
evidence of a meaningful drop from validation to test.

## 4. Error analysis: the `PAY_0` blind spot

XGBoost at the frozen threshold, by September 2005 repayment status (`PAY_0`):

| `PAY_0` group | Rows | Defaults | Default rate | Flagged | Recall | Missed defaulters |
|---|---|---|---|---|---|---|
| -2 (undocumented) | 522 | 84 | 16.1% | 11.3% | 0.155 | 71 |
| -1 (paid duly) | 1,168 | 182 | 15.6% | 19.2% | 0.412 | 107 |
| 0 (undocumented) | 2,896 | 373 | 12.9% | 8.3% | 0.201 | 298 |
| 1 month late | 768 | 250 | 32.6% | 88.5% | 0.936 | 16 |
| 2+ months late | 646 | 438 | 67.8% | 100.0% | 1.000 | 0 |

The model relies heavily on the most recent repayment status. **Most missed defaulters had not been
recently late**: among customers with status -2, only 15.5% of defaulters were flagged (71 of 84
missed).

## 5. Train/test overlap check

Compared against the full 24,000-row train partition: 0 shared IDs, 0 shared 22-input profiles and 0
shared engineered 53-feature profiles.

## 6. Summary

- **Ranking ability:** test ROC-AUC 0.773, clearly better than random (0.5), but moderate. Many
  defaulters and non-defaulters receive similar scores.
- **XGBoost vs logistic regression:** a statistically supported but small advantage (+0.0129 ROC-AUC).
- **Generalisation:** no evidence of a meaningful validation-to-test drop.
- **Decisions:** at the educational threshold, 63% of defaulters are caught and 30.8% of customers are
  flagged; about 55% of flagged customers did not default.
- **Calibration:** good on this dataset (ECE 0.0120, 10/10 bins inside their intervals), descriptive only.
- **Main weakness:** defaulters without a recent late payment are often missed.
