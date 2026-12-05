# Documentation

Technical documentation for the projects completed in my **30 Days – 30 Projects** challenge.

## About this repository

This repository holds detailed, Markdown-only documentation for each project **after it has been
completed and verified**. Each project's source code lives in its own repository; this repository
explains what was built, how it works, how it was evaluated and how to run it.

Rules this documentation follows:

- **Completed projects only.** A project gets a folder here only once it is finished. There are no
  placeholder folders for planned projects, and project ideas may change.
- **Numbered by completion order.** `01-` is the first completed project, `02-` the second, and so on.
- **Facts from the project itself.** Everything is taken from the project's source code,
  configuration, test results and saved reports. Metrics are copied from the project's own result
  files, never estimated or invented. Planned improvements are labelled as such.
- **No secrets or private data.** No API keys, passwords, tokens or personal information.

## The challenge

The goal of the challenge is to build 30 projects in 30 days. The list below grows only as projects
are completed.

## Documented projects

| No. | Project | Description | Live app | Documentation |
|---|---|---|---|---|
| 01 | **CreditScope** | Explainable credit-default risk prediction with XGBoost and SHAP, a separate fairness audit, a FastAPI backend and a React dashboard. Educational prototype. | [credit-scope-nine.vercel.app](https://credit-scope-nine.vercel.app) | [01-CreditScope](01-CreditScope/README.md) |

## Folder layout

```
Documentation/
├── README.md            this index
└── 01-CreditScope/      documentation for project 01
```

Each project folder starts with its own `README.md`, which links to the other documents for that
project.
