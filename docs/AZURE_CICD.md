# Heimdall — Azure App Service CI/CD Setup

Tests and deployments live in separate workflows. Deployments only run in the **`UNAQ-Hackathon`** repository, which holds the Azure secrets; forks run the tests and skip the rest.

| Workflow | Runs on | Does |
|---|---|---|
| `ci-cd.yml` | Pull requests and pushes to `main`, forks included | Tests the frontend, API and analytics, and builds the frontend |
| `main_heimdall-uaq.yml` | Pushes to `main` that touch `api/` or `data/processed/` | Deploys the API to App Service |
| `main_heimdall-analytics-uaq.yml` | Pushes to `main` that touch `analytics/` or `PredictorFireHazard-main/` | Deploys analytics to App Service |
| `azure-static-web-apps-lively-river-0744b331e.yml` | Every push to `main`, and pull requests from branches in the same repository | Deploys the frontend to Static Web Apps |

A deployment does not wait for `ci-cd.yml`, so check that the pull request is green before merging. The API and analytics workflows can also be started by hand from the Actions tab, as can `ci-cd.yml`.

## 1. Secrets

Azure created these when each app was connected to the repository. They are stored under `Settings → Secrets and variables → Actions` in `UNAQ-Hackathon`:

- **API and analytics:** `AZUREAPPSERVICE_CLIENTID_*`, `AZUREAPPSERVICE_TENANTID_*` and `AZUREAPPSERVICE_SUBSCRIPTIONID_*`, one set per app
- **Frontend:** `AZURE_STATIC_WEB_APPS_API_TOKEN_LIVELY_RIVER_0744B331E`

`VITE_API_URL` is set in the Static Web Apps workflow.

## 2. Azure App Service Setup (2 Linux Web Apps)

### A. REST API (`heimdall-uaq`)

- **Runtime stack:** Node 22 LTS (Linux)
- **Startup command:** *(leave default; runs `npm start` → `node src/server.js`)*
- **Health check path:** `/api/health`
- **App settings:**
  - `NODE_ENV=production`
  - `SCM_DO_BUILD_DURING_DEPLOYMENT=false` (production `node_modules` are packaged during CI)
  - `MONGODB_URI=<your-mongodb-atlas-uri>`
  - `ANALYTICS_API_URL=https://<your-analytics-app>.azurewebsites.net`
  - `CORS_ORIGIN=https://<your-static-web-app-domain>`
  - `DEVIN_API_KEY=<key>` (and/or `GEMINI_API_KEY=<key>` as configured)

### B. Analytics Engine (`heimdall-analytics-uaq`)

- **Runtime stack:** Python 3.12 (Linux)
- **Startup command:**
  ```bash
  python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
  ```
- **Health check path:** `/api/health`
- **App settings:**
  - `ENV=production`
  - `WEBSITES_PORT=8000`
  - `SCM_DO_BUILD_DURING_DEPLOYMENT=true` (installs `requirements.txt` via Oryx during deployment)
  - `CORS_ORIGINS=https://<your-api-app>.azurewebsites.net,https://<your-static-web-app-domain>`

## 3. Manual Packaging

GitHub Actions does not use this script. It builds the archives for a manual App Service deployment.

```bash
cd frontend && npm run build && cd ..
./deploy/azure/package.sh all
```

Staged folders and `.zip` archives are generated under `deploy-artifacts/` (gitignored).
