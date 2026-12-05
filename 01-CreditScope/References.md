# References

[← Back to CreditScope documentation](README.md)

## Project links

| | |
|---|---|
| Source code | https://github.com/ShaikAliAbbas494/CreditScope |
| Documented commit | https://github.com/ShaikAliAbbas494/CreditScope/commit/717907844cddccdd2627616057cd6445211152df |
| Live app | https://credit-scope-nine.vercel.app |
| Live API | https://creditscope-b873.onrender.com |
| API documentation (Swagger UI) | https://creditscope-b873.onrender.com/api/docs |
| Licence (code) | MIT, see [`LICENSE`](https://github.com/ShaikAliAbbas494/CreditScope/blob/717907844cddccdd2627616057cd6445211152df/LICENSE) |

## Project reports (in the CreditScope repository)

| Report | Contents |
|---|---|
| [`docs/DATASET.md`](https://github.com/ShaikAliAbbas494/CreditScope/blob/717907844cddccdd2627616057cd6445211152df/docs/DATASET.md) | Dataset source, checks, code meanings, protected attributes |
| [`reports/split_report.md`](https://github.com/ShaikAliAbbas494/CreditScope/blob/717907844cddccdd2627616057cd6445211152df/reports/split_report.md) | Step 3 split |
| [`reports/step4_validation_report.md`](https://github.com/ShaikAliAbbas494/CreditScope/blob/717907844cddccdd2627616057cd6445211152df/reports/step4_validation_report.md) | Step 4 training and validation |
| [`reports/step5_shap_report.md`](https://github.com/ShaikAliAbbas494/CreditScope/blob/717907844cddccdd2627616057cd6445211152df/reports/step5_shap_report.md) | Step 5 SHAP explanations |
| [`reports/step6_test_report.md`](https://github.com/ShaikAliAbbas494/CreditScope/blob/717907844cddccdd2627616057cd6445211152df/reports/step6_test_report.md) | Step 6 final test evaluation |
| [`reports/step7_fairness_report.md`](https://github.com/ShaikAliAbbas494/CreditScope/blob/717907844cddccdd2627616057cd6445211152df/reports/step7_fairness_report.md) | Step 7 fairness audit |
| [`reports/step7_provenance.md`](https://github.com/ShaikAliAbbas494/CreditScope/blob/717907844cddccdd2627616057cd6445211152df/reports/step7_provenance.md) | Step 7 provenance note |
| [`reports/step8_figure_provenance.md`](https://github.com/ShaikAliAbbas494/CreditScope/blob/717907844cddccdd2627616057cd6445211152df/reports/step8_figure_provenance.md) | Step 8 figure provenance note |

## Dataset

- Yeh, I. (2009). *Default of Credit Card Clients* [Dataset]. UCI Machine Learning Repository.
  https://doi.org/10.24432/C55S3H. Licence: CC BY 4.0.
  Dataset page: https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients
- Yeh, I.-C., & Lien, C.-H. (2009). The comparisons of data mining techniques for the predictive
  accuracy of probability of default of credit card clients. *Expert Systems with Applications*.
- Creative Commons Attribution 4.0 International licence:
  https://creativecommons.org/licenses/by/4.0/

## Papers cited in the fairness report

- Kleinberg, J., Mullainathan, S., & Raghavan, M. (2016). Inherent trade-offs in the fair
  determination of risk scores. arXiv:1609.05807. https://arxiv.org/abs/1609.05807
- Chouldechova, A. (2017). Fair prediction with disparate impact: A study of bias in recidivism
  prediction instruments. *Big Data*, 5(2). https://arxiv.org/abs/1703.00056

## Background on the methods used

These are the standard references for methods CreditScope uses. They are listed for further reading
and are not cited in the project's reports.

- Chen, T., & Guestrin, C. (2016). XGBoost: A scalable tree boosting system. *Proceedings of the 22nd
  ACM SIGKDD Conference*. https://arxiv.org/abs/1603.02754
- Lundberg, S. M., & Lee, S.-I. (2017). A unified approach to interpreting model predictions.
  *Advances in Neural Information Processing Systems 30*. https://arxiv.org/abs/1705.07874
- Lundberg, S. M., et al. (2020). From local explanations to global understanding with explainable AI
  for trees. *Nature Machine Intelligence*, 2, 56–67. https://doi.org/10.1038/s42256-019-0138-9

## Library and tool documentation

| Tool | Documentation |
|---|---|
| XGBoost | https://xgboost.readthedocs.io/ |
| SHAP | https://shap.readthedocs.io/ |
| scikit-learn | https://scikit-learn.org/stable/ |
| pandas | https://pandas.pydata.org/docs/ |
| FastAPI | https://fastapi.tiangolo.com/ |
| Pydantic | https://docs.pydantic.dev/ |
| Uvicorn | https://uvicorn.dev/ |
| React | https://react.dev/ |
| React Router | https://reactrouter.com/ |
| Vite | https://vite.dev/ |
| Tailwind CSS | https://tailwindcss.com/docs |
| Recharts | https://recharts.github.io/ |
| Vitest | https://vitest.dev/ |
| Testing Library | https://testing-library.com/ |

## Hosting documentation

| Topic | Link |
|---|---|
| Render free instances (spin-down behaviour) | https://render.com/docs/free |
| Render: setting the Python version | https://render.com/docs/python-version |
| Render: health checks | https://render.com/docs/health-checks |
| Vercel project configuration (`vercel.json`) | https://vercel.com/docs/project-configuration |
| Vercel: Vite | https://vercel.com/docs/frameworks/frontend/vite |
| Vercel: Node.js versions | https://vercel.com/docs/functions/runtimes/node-js/node-js-versions |
