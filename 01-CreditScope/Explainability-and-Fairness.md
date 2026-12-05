# Explainability and Fairness

[← Back to CreditScope documentation](README.md)

Sources:
[`step5_shap_report.md`](https://github.com/ShaikAliAbbas494/CreditScope/blob/717907844cddccdd2627616057cd6445211152df/reports/step5_shap_report.md),
[`step7_fairness_report.md`](https://github.com/ShaikAliAbbas494/CreditScope/blob/717907844cddccdd2627616057cd6445211152df/reports/step7_fairness_report.md),
[`step7_fairness_metrics.json`](https://github.com/ShaikAliAbbas494/CreditScope/blob/717907844cddccdd2627616057cd6445211152df/reports/step7_fairness_metrics.json),
[`step7_provenance.md`](https://github.com/ShaikAliAbbas494/CreditScope/blob/717907844cddccdd2627616057cd6445211152df/reports/step7_provenance.md)
and
[`step8_figure_provenance.md`](https://github.com/ShaikAliAbbas494/CreditScope/blob/717907844cddccdd2627616057cd6445211152df/reports/step8_figure_provenance.md).

---

## Part 1 — SHAP explainability (Step 5)

### How to read SHAP values

- Each customer starts from the model's average output, the **base value**: -1.2656 log-odds, or a
  probability of 0.220.
- A **positive** contribution means the input **raised** this customer's estimated risk; a **negative**
  one means it **lowered** it.
- Contributions are in **log-odds**. They add up exactly to the model's output, which is then
  converted to a probability. They do not add up on the probability scale.
- The 53 engineered columns are summed back into the 22 original inputs.

> **SHAP contributions are explanatory, not causal.** They show how this model uses its inputs. They
> do not show that an input causes default, and they are not reasons a lender could rely on.

### Verification

All checks had to pass before any SHAP value was used (validation set, 1,000 rows):

| Check | Result |
|---|---|
| 95-tree copy reproduces the saved pipeline (log-odds and probability) | PASS, max difference 0 |
| Check is sensitive: all 145 stored trees give different predictions | PASS, max difference 0.1058 |
| Additivity: base + sum(SHAP) = model log-odds | PASS, max error 1.20e-06 (tolerance 1e-4) |
| Probability reconstruction | PASS, max error 2.32e-07 (tolerance 1e-5) |
| SHAP library = XGBoost native TreeSHAP | PASS, max difference 0 |

The same checks run on **every prediction** in the live API, and each response reports them in its
`verification` field.

### Global importance (validation set, mean |SHAP|)

| Rank | Input | Mean \|SHAP\| | Share |
|---|---|---|---|
| 1 | `PAY_0` (repayment status, September 2005) | 0.6031 | 32.9% |
| 2 | `LIMIT_BAL` (credit limit) | 0.1594 | 8.7% |
| 3 | `PAY_AMT3` (amount paid, July 2005) | 0.1384 | 7.5% |
| 4 | `PAY_AMT2` (amount paid, August 2005) | 0.1291 | 7.0% |
| 5 | `BILL_AMT2` (bill amount, August 2005) | 0.0723 | 3.9% |
| 6 | `PAY_2` (repayment status, August 2005) | 0.0713 | 3.9% |
| 7 | `AGE` | 0.0705 | 3.8% |
| 8 | `PAY_5` | 0.0671 | 3.7% |
| 9 | `PAY_AMT6` | 0.0631 | 3.4% |
| 10 | `BILL_AMT1` | 0.0589 | 3.2% |
| … | … | … | … |
| 19 | `MARRIAGE` | 0.0274 | 1.5% |
| 22 | `EDUCATION` | 0.0118 | 0.6% |

The full 22-row table is in the Step 5 report. `SEX` is not a model input, so it has no SHAP value;
that does **not** establish fairness, because other inputs may act as proxies.

![SHAP global importance, 22 inputs](https://raw.githubusercontent.com/ShaikAliAbbas494/CreditScope/717907844cddccdd2627616057cd6445211152df/reports/figures/shap_summary_bar_grouped.png)

![SHAP beeswarm, 22 inputs](https://raw.githubusercontent.com/ShaikAliAbbas494/CreditScope/717907844cddccdd2627616057cd6445211152df/reports/figures/shap_beeswarm_grouped.png)

Versions with the 53 engineered features:
[summary bar](https://raw.githubusercontent.com/ShaikAliAbbas494/CreditScope/717907844cddccdd2627616057cd6445211152df/reports/figures/shap_summary_bar_engineered.png),
[beeswarm](https://raw.githubusercontent.com/ShaikAliAbbas494/CreditScope/717907844cddccdd2627616057cd6445211152df/reports/figures/shap_beeswarm_engineered.png).

### Five worked examples (validation customers)

Selected by fixed rules. These are records from the public UCI dataset. The live app offers them as
example customers, with their 22 inputs only.

| Customer ID | Why it was selected | Actual outcome | Predicted probability | Flagged at 0.2213? |
|---|---|---|---|---|
| 2561 | Required example: defaulted, low predicted risk | Defaulted | 0.026 | No |
| 20722 | Most confident correct alarm | Defaulted | 0.848 | Yes |
| 23360 | Most confident false alarm | Did not default | 0.804 | Yes |
| 11421 | Most confident miss (excluding the required example) | Defaulted | 0.035 | No |
| 25985 | Borderline (closest to the threshold) | Defaulted | 0.221 | Yes |

Example: customer 2561 defaulted but received a low estimate. The strongest factors lowering the
estimate were a large August payment (`PAY_AMT2` = NT$66,008, -0.791 log-odds) and a September status
of -2 (`PAY_0`, -0.522 log-odds). The explanation shows what the model relied on; it cannot tell why
the customer actually defaulted, because that reason is not in the data.

![SHAP waterfall for customer 2561](https://raw.githubusercontent.com/ShaikAliAbbas494/CreditScope/717907844cddccdd2627616057cd6445211152df/reports/figures/shap_waterfall_ID2561.png)

Other waterfalls:
[20722](https://raw.githubusercontent.com/ShaikAliAbbas494/CreditScope/717907844cddccdd2627616057cd6445211152df/reports/figures/shap_waterfall_ID20722.png),
[23360](https://raw.githubusercontent.com/ShaikAliAbbas494/CreditScope/717907844cddccdd2627616057cd6445211152df/reports/figures/shap_waterfall_ID23360.png),
[11421](https://raw.githubusercontent.com/ShaikAliAbbas494/CreditScope/717907844cddccdd2627616057cd6445211152df/reports/figures/shap_waterfall_ID11421.png),
[25985](https://raw.githubusercontent.com/ShaikAliAbbas494/CreditScope/717907844cddccdd2627616057cd6445211152df/reports/figures/shap_waterfall_ID25985.png).

### SHAP limitations

- **Not causal.** SHAP describes the model's use of features, not real-world cause and effect.
- **Correlated features share credit.** For example, `BILL_AMT1–6` move together, so credit between
  them can be split somewhat arbitrarily.
- **Tree-path-dependent TreeSHAP** was used. An interventional variant with a background sample
  would give somewhat different values.
- **Log-odds units.** Contributions are not probability percentage points.
- **1,000 validation rows only**, which were also used for early stopping and threshold selection.
- **Undocumented codes:** SHAP shows how the model uses them, but their real-world meaning is
  unconfirmed.
- Explanations are adverse-action-style reasons for learning purposes, **not legally compliant
  notices**.

---

## Part 2 — Fairness audit (Step 7)

> **Educational audit, not a legal compliance certification.** These metrics describe statistical
> disparities in one set of saved test predictions. A disparity is **not proof of discrimination**,
> and similar metrics are **not proof of fairness**.

### Data and integrity

- Input: **only** the saved test predictions (6,000 rows, written once by Step 6). The test partition
  was not reopened, and no model was loaded or fitted.
- Before the audit, every Step 6 number derivable from the predictions file was reproduced: metrics,
  all 9 confusion matrices, calibration tables, and the bootstrap intervals.
- Step 6 did not record a fingerprint of the predictions file. A Step 7 baseline fingerprint was
  recorded instead; it detects changes made after the audit began, but it does not authenticate the
  file as the original Step 6 output. This is documented in `step7_provenance.md`.

### Method

- **Groups fixed in advance:** SEX (male, female); AGE (21–29, 30–39, 40–49, 50+); MARRIAGE
  (married, single, others, undocumented); EDUCATION (graduate school, university, high school,
  others, undocumented).
- **Reliable group:** at least 100 customers, 30 defaulters and 30 non-defaulters. Smaller groups are
  reported but excluded from summaries.
- **Intervals:** rates have 95% Wilson intervals; differences have 95% bootstrap intervals (2,000
  resamples, seed 42). Intervals are **not adjusted for multiple comparisons**.
- **Reference group:** the largest group of each attribute.
- **Measures:** flag rate, true-positive rate (TPR), false-positive rate (FPR), precision (PPV), NPV,
  demographic parity difference and ratio, equal opportunity difference, equalized odds difference,
  and calibration and AUC by group.
- **Models and thresholds:** XGBoost at the frozen threshold (main); XGBoost at 0.5 and logistic
  regression at its own frozen threshold (comparison).

**SEX is excluded from model training, but fairness is audited separately.** Excluding SEX does not
guarantee equal outcomes across SEX groups, because other inputs may be statistically associated with
SEX.

### Findings at the frozen threshold

Differences in flag rate whose unadjusted 95% interval excludes 0:

| Comparison (vs largest group) | Flag-rate difference [95% CI] | Observed default rates |
|---|---|---|
| male vs female | +0.029 [0.005, 0.054] | 22.7% vs 21.8% |
| AGE 50+ vs 30–39 | +0.161 [0.116, 0.207] | 27.2% vs 19.8% |
| AGE 21–29 vs 30–39 | +0.040 [0.011, 0.067] | 23.7% vs 19.8% |
| AGE 40–49 vs 30–39 | +0.039 [0.008, 0.069] | 21.9% vs 19.8% |
| married vs single | +0.052 [0.027, 0.075] | 23.9% vs 20.5% |
| high school vs university | +0.073 [0.039, 0.109] | 25.2% vs 24.1% |
| graduate school vs university | -0.055 [-0.079, -0.028] | 18.5% vs 24.1% |

SEX in more detail (XGBoost, frozen threshold):

| Group | n | Default rate | Flag rate | TPR | FPR | Precision |
|---|---|---|---|---|---|---|
| male | 2,406 | 22.7% | 32.6% | 65.7% | 22.9% | 45.7% |
| female | 3,594 | 21.8% | 29.7% | 61.0% | 20.9% | 44.7% |

Demographic parity ratio (lowest / highest flag rate): 0.910 [0.842, 0.982]. Equalized odds difference:
0.047 [0.013, 0.103].

![Fairness by SEX](https://raw.githubusercontent.com/ShaikAliAbbas494/CreditScope/717907844cddccdd2627616057cd6445211152df/reports/figures/step7_sex.png)

![Fairness by AGE](https://raw.githubusercontent.com/ShaikAliAbbas494/CreditScope/717907844cddccdd2627616057cd6445211152df/reports/figures/step7_age.png)

Other figures:
[MARRIAGE](https://raw.githubusercontent.com/ShaikAliAbbas494/CreditScope/717907844cddccdd2627616057cd6445211152df/reports/figures/step7_marriage.png),
[EDUCATION](https://raw.githubusercontent.com/ShaikAliAbbas494/CreditScope/717907844cddccdd2627616057cd6445211152df/reports/figures/step7_education.png),
[calibration by group](https://raw.githubusercontent.com/ShaikAliAbbas494/CreditScope/717907844cddccdd2627616057cd6445211152df/reports/figures/step7_group_calibration.png).

The full report also covers TPR and FPR differences, predictive values, calibration by group, the
logistic-regression comparison and a descriptive SEX × AGE breakdown.

### How to read these results

1. A statistical disparity is **not proof of discrimination**. It can come from different base rates,
   historical patterns, unrecorded factors or chance.
2. Similar metrics are **not proof of fairness**. The audit draws no overall fairness conclusion, and
   the model is not claimed to be fair or unbiased.
3. **Fairness definitions conflict.** When default rates differ between groups, flag rates, error rates
   and calibration generally cannot all be equalised at once.
4. **AGE and MARRIAGE are model inputs**, so part of those differences reflects the model design.
5. **Recent repayment status dominates the model.** If groups differ in how often members were
   recently late, flag rates differ too. This cannot be decomposed with the predictions file alone.
6. **Multiple comparisons.** Around 1 in 20 intervals can exclude 0 by chance.
7. **Small groups** (MARRIAGE "others" and "undocumented", EDUCATION "others" and "undocumented")
   give unstable estimates.
8. **Single dataset and period** (Taiwan, 2005). Results do not transfer to other populations or times.
9. **Not a legal compliance certification.**

### Possible future work (not implemented)

- A proxy analysis on training data, measuring how strongly the model inputs are associated with SEX.
  The Step 7 report mentions this as a possible future step.
