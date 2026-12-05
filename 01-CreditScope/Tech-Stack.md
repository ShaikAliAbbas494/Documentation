# Tech Stack

[← Back to CreditScope documentation](README.md)

The versions below are the ones **installed in the development environment** used to build and test
the project (checked on 5 December 2026). The allowed version ranges are in the project's
`requirements.txt` and `frontend/package.json`; exact frontend versions are pinned in
`frontend/package-lock.json`.

## Backend and modelling (Python)

| Area | Library | Installed version | Allowed range (`requirements.txt`) | Used for |
|---|---|---|---|---|
| Language | Python | 3.12.10 | `>=3.12,<3.13` (`pyproject.toml`) | Everything in `src/creditscope` |
| Data | pandas | 2.3.3 | `>=2.2,<3.0` | Loading and handling tabular data |
| Data | NumPy | 2.5.5 | `>=1.26,<3.0` | Numerical work |
| Data | xlrd | 2.0.2 | `>=2.0,<3.0` | Reading the original UCI `.xls` file |
| Modelling | XGBoost | 3.4.1 | `>=2.1,<4.0` | The gradient-boosted tree model |
| Modelling | scikit-learn | 1.9.1 | `>=1.5,<2.0` | Splitting, pipelines, logistic regression, baseline, metrics |
| Explainability | SHAP | 0.54.1 | `>=0.46,<1.0` | TreeSHAP explanations |
| Figures | Matplotlib | 3.11.2 | `>=3.8,<4.0` | Report figures (SHAP, ROC/PR, calibration, fairness) |
| API | FastAPI | 0.165.1 | `>=0.115,<1.0` | Web API and Swagger UI |
| API | Uvicorn | 0.55.0 | `>=0.30,<1.0` | ASGI server |
| API | Pydantic | 2.14.4 | `>=2.8,<3.0` | Input validation and response models |
| API | pydantic-settings | 2.16.4 | `>=2.4,<3.0` | Settings from environment variables or `.env` |
| API | python-dotenv | 1.2.4 | `>=1.0,<2.0` | `.env` support |
| Model files | joblib | 1.6.0 | (installed with scikit-learn) | Saving and loading the model pipeline |
| Testing | pytest | 8.4.2 | `>=8.3,<9.0` | Backend tests |
| Testing | httpx | 0.29.0 | `>=0.27,<1.0` | FastAPI's test client |

`requirements.txt` also lists **MLflow** (3.18.0 installed), but the current code does not use it.

## Frontend (TypeScript)

| Area | Package | Version | Used for |
|---|---|---|---|
| Runtime | Node.js | 22.17.0 locally; `engines.node` is `22.x` | Building and testing the frontend |
| Package manager | npm | 10.9.2 | Installing dependencies (`npm ci`) |
| Language | TypeScript | 6.0.3 | Typed frontend code |
| Framework | React, React DOM | 19.3.1 | User interface |
| Routing | React Router | 7.18.7 | Page routes |
| Build tool | Vite | 8.4.1 (`@vitejs/plugin-react` 6.3.1) | Dev server with `/api` proxy, production build |
| Styling | Tailwind CSS | 4.3.5 (`@tailwindcss/vite`) | Styles, light and dark themes |
| Charts | Recharts | 3.11.3 | ROC, PR, calibration, histogram, SHAP and fairness charts |
| Content | react-markdown 10.1.0, remark-gfm 4.0.1 | | Rendering the Markdown reports |
| Icons | lucide-react | 1.88.0 | Icons |
| Testing | Vitest 5.1.2, Testing Library (React 16.3.3, user-event 14.6.14, jest-dom 8.0.0), jsdom 29.1.1 | | Unit, component and page tests |
| Linting | ESLint 10.16.0, typescript-eslint 8.74.0, react-hooks and react-refresh plugins | | Code quality (`--max-warnings 0`) |

Frontend scripts (`frontend/package.json`):

| Command | What it does |
|---|---|
| `npm run dev` | Start the Vite dev server |
| `npm run typecheck` | Type-check the app and the build configuration |
| `npm run lint` | ESLint with zero warnings allowed |
| `npm test` | Run the Vitest tests once |
| `npm run build` | Type-check, then build into `frontend/dist` |
| `npm run preview` | Serve the production build locally |

## Hosting and tools

| Tool | Role |
|---|---|
| Render | Hosts the FastAPI backend (https://creditscope-b873.onrender.com) |
| Vercel | Hosts the built frontend (https://credit-scope-nine.vercel.app) |
| GitHub | Source code repository (https://github.com/ShaikAliAbbas494/CreditScope) |
| Git | Version control. `.gitattributes` stores fingerprinted files byte-for-byte. |

See [Deployment](Deployment.md) for which hosting settings were verified.
