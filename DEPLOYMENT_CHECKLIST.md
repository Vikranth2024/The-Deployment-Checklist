# Deployment Checklist — LaunchPad Reference

## Header Info
- **Application:** LaunchPad
- **Platform:** Render (Web Service)
- **Live URL:** [https://launchpad-api.onrender.com](https://launchpad-api.onrender.com)
- **Checklist completed:** 2024-03-31
- **Engineer:** Senior DevOps Engineer (Reference Solution)

---

## Deployment Status Table

| Item | Requirement | Status | Evidence / Link |
| :--- | :--- | :--- | :--- |
| **01** | **Env variables configured** | ✅ PASS | screenshots/01-render-env-vars.png — 5 vars visible: `DATABASE_URL`, `JWT_SECRET`, `CORS_ORIGIN`, `NODE_ENV`, `PORT` |
| **02** | **Build passes locally** | ✅ PASS | `npm run build` — dist/index.html + 4 assets in 6.2s, 0 errors |
| **03** | **Build passes in CI** | ✅ PASS | [github.com/ref/launchpad/actions/runs/845210](https://github.com/ref/launchpad/actions/runs/845210) — Node 18, build step green |
| **04** | **DB migrations executed** | ✅ PASS | Deploy log: `"Applying migration 20240115_initial... Database schema is up to date!"` |
| **05** | **CORS verified** | ✅ PASS | screenshots/05-cors-network-tab.png — `GET /api/products` returns 200, no CORS errors in console |
| **06** | **API base URL correct** | ✅ PASS | `VITE_API_URL=https://launchpad-api.onrender.com` shown in Render env vars. Network tab confirms requests to production domain |
| **07** | **Auth flow tested** | ✅ PASS | screenshots/07-auth-production.png — logged in as `admin@launchpad.com` at `https://launchpad.onrender.com`, `/products` route loads |
| **08** | **Health endpoint responding** | ✅ PASS | `curl https://launchpad-api.onrender.com/health` → `{"status":"ok","database":"connected","uptime":142.3}` |
| **09** | **No secrets in Git** | ✅ PASS | `git log --all --oneline -- .env`: 0 results. `git log --all -S "SECRET"`: 0 results. `.gitignore` includes `.env` |
| **10** | **.env.example committed** | ✅ PASS | [/blob/main/.env.example](https://github.com/ref/launchpad/blob/main/.env.example) — 5 keys with placeholder values |
| **11** | **Node version pinned** | ✅ PASS | `package.json` engines: `"node": ">=18.0.0"`. Render configured: Node 18.17.0 |
| **12** | **Docker image builds** | ⏭️ SKIP | No Dockerfile in project. Deployed directly from GitHub to Render. Platform manages Node.js build environment. |

---

## Follow-up Tasks
*(None — all items passed or validly skipped)*

---

## Skip Justifications
- **Item 12:** Project is configured for a native Node.js deployment on Render utilizing their build pipeline from Git. No Dockerfile exists or is required for this specific deployment path.

---

## Failure Example Scenarios

*(For reference: what failing marks would look like)*

| Item | Requirement | Status | Evidence / Link |
| :--- | :--- | :--- | :--- |
| **05** | **CORS verified** | ❌ FAIL | Browser console: `"Access to fetch at 'https://launchpad-api.onrender.com/api/products' from origin 'https://launchpad.onrender.com' has been blocked by CORS policy"` |
| **08** | **Health endpoint responding** | ❌ FAIL | `curl https://launchpad-api.onrender.com/health` → `404 Not Found` |

### Follow-up Tasks for FAIL Example:
- [ ] **Item 05 FAIL:** Set `CORS_ORIGIN=https://launchpad.onrender.com` in Render environment variables and redeploy.
- [ ] **Item 08 FAIL:** Create `backend/routes/health.js` with `GET /health` returning `{ status: 'ok' }` and register it in `index.js`.
