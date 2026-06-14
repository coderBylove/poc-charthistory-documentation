# 🚀 OptionArchive Tier Conversion Guide

This document explains the unified architecture of the OptionArchive platform and how the **Free** and **Pro** chart applications share an identical codebase, differentiated **exclusively** by environment variables.

---

## 🏗️ Unified Codebase Architecture

As of version **v2.4-phase6-complete**, the Free (`algotrader_v5.1_free/`) and Pro (`algotrader_v5.1_paid/`) projects are **byte-for-byte identical** across all three service layers. No source code changes are required to switch between tiers — all behavioral differences are injected at runtime via `.env` files.

### What "Identical" Means Precisely

| Component | Free Folder Path | Pro Folder Path | Identical? |
|---|---|---|---|
| **Vue 3 Frontend** | `algotrader_v5.1_free/frontend/src/` | `algotrader_v5.1_paid/frontend/src/` | ✅ Byte-for-byte identical |
| **Express Auth Backend** | `algotrader_v5.1_free/Free_backend/server.js` | `algotrader_v5.1_paid/Pro_backend/server.js` | ✅ Byte-for-byte identical |
| **Auth Middleware** | `Free_backend/middleware/requireAuth.js` | `Pro_backend/middleware/requireAuth.js` | ✅ Byte-for-byte identical |
| **Auth Adapter** | `Free_backend/services/auth/` | `Pro_backend/services/auth/` | ✅ Byte-for-byte identical |
| **Cache Service** | `Free_backend/services/cache.js` | `Pro_backend/services/cache.js` | ✅ Byte-for-byte identical |
| **FastAPI Data Engine** | `algotrader_v5.1_free/database-accessor-api/` | `algotrader_v5.1_paid/database-accessor-api/` | ✅ Byte-for-byte identical |
| **Data Ingestion Script** | `loading_data...` | `loading_data...` | ⚠️ Uses different target DB |
| **Vite Config** | `frontend/vite.config.js` | `frontend/vite.config.js` | ✅ Byte-for-byte identical |
| **Root package.json** | `algotrader_v5.1_free/package.json` | `algotrader_v5.1_paid/package.json` | ✅ Byte-for-byte identical |

The **only** files that differ between the two projects are:
- `.env` / `.env.development` / `.env.production` files (environment-specific values)
- The folder name itself (`Free_backend/` vs `Pro_backend/`)

---

## 🔄 How to Convert Free to Pro (or Vice Versa)

Because the code is identical, you can convert a "Free" instance into a "Pro" instance by modifying **only** the following environment variables.

### 1. Frontend Conversion (`frontend/.env.development`)

```env
# ── FREE CONFIGURATION ──
VITE_TIER=free
VITE_AUTH_BACKEND_URL=http://localhost:3002
VITE_DEV_PORT=5174
VITE_API_URL=http://127.0.0.1:8000

# ── PRO CONFIGURATION ──
VITE_TIER=paid
VITE_AUTH_BACKEND_URL=http://localhost:3003
VITE_DEV_PORT=5175
VITE_API_URL=http://127.0.0.1:8001
```

**What each variable controls:**
- `VITE_TIER` — UI branding + tier-specific rejection messages in `App.vue`
- `VITE_AUTH_BACKEND_URL` — Which Express auth backend to call for `/api/whoami`
- `VITE_DEV_PORT` — Vite dev server port (read by `vite.config.js`)
- `VITE_API_URL` — FastAPI data engine target for Vite's proxy

### 2. Auth Backend Conversion (`Free_backend/.env` or `Pro_backend/.env`)

```env
# ── FREE CONFIGURATION ──
APP_NAME="Free Charts Backend"
PORT=3002
EXPECTED_USER_TYPE=free
ALLOWED_ORIGINS=http://localhost:5174
REDIRECT_URL_FREE=http://localhost:5174
REDIRECT_URL_PRO=http://localhost:5175

# ── PRO CONFIGURATION ──
APP_NAME="Pro Charts Backend"
PORT=3003
EXPECTED_USER_TYPE=paid
ALLOWED_ORIGINS=http://localhost:5175
REDIRECT_URL_FREE=http://localhost:5174
REDIRECT_URL_PRO=http://localhost:5175
```

**What each variable controls:**
- `EXPECTED_USER_TYPE` — The `requireUserType()` middleware reads this to decide whether to allow or reject a user
- `PORT` — Server listen port
- `ALLOWED_ORIGINS` — CORS whitelist for the corresponding frontend
- `APP_NAME` — Console log branding only

### 3. Database Accessor Conversion (`database-accessor-api/.env`)

```env
# ── FREE CONFIGURATION ──
DB_NAME=marketdata_prod_free
DB_PASSWORD="HistoricalChartFree@2026"

# ── PRO CONFIGURATION ──
DB_NAME=marketdata_prod_paid
DB_PASSWORD="HistoricalChartPaid@2026"
```

**What each variable controls:**
- `DB_NAME` — Which PostgreSQL database the FastAPI engine connects to
- `DB_PASSWORD` — Credentials for the target database

---

## 📍 Port Mapping Reference (Localhost)

When running the entire 9-service ecosystem on a single machine, use this strict port map to avoid collisions:

| Port | Service | Tier | Tech |
|---|---|---|---|
| **3000** | Webhook Backend | Common (Landing) | Express 5 |
| **3001** | API Gatekeeper | Common (Root) | Express 5 |
| **5173** | Landing Page | Common (UI) | Vite + React 19 |
| **3002** | Auth Backend | **Free** | Express 5 |
| **8000** | Data Engine | **Free** | FastAPI |
| **5174** | Vue Frontend | **Free** | Vite + Vue 3 |
| **3003** | Auth Backend | **Pro** | Express 5 |
| **8001** | Data Engine | **Pro** | FastAPI |
| **5175** | Vue Frontend | **Pro** | Vite + Vue 3 |

---

## 🔧 Env Variables That Drive All Behavior Differences

Here is the **complete** list of environment variables that differ between Free and Pro:

| Variable | Free Value | Pro Value | Used By |
|---|---|---|---|
| `VITE_TIER` | `free` | `paid` | Frontend (`App.vue`) |
| `VITE_AUTH_BACKEND_URL` | `http://localhost:3002` | `http://localhost:3003` | Frontend (`App.vue`) |
| `VITE_DEV_PORT` | `5174` | `5175` | Frontend (`vite.config.js`) |
| `VITE_API_URL` | `http://127.0.0.1:8000` | `http://127.0.0.1:8001` | Frontend (`vite.config.js` proxy) |
| `APP_NAME` | `"Free Charts Backend"` | `"Pro Charts Backend"` | Auth Backend (logging) |
| `PORT` | `3002` | `3003` | Auth Backend |
| `EXPECTED_USER_TYPE` | `free` | `paid` | Auth Backend (`requireUserType`) |
| `ALLOWED_ORIGINS` | `http://localhost:5174` | `http://localhost:5175` | Auth Backend (CORS) |
| `DB_NAME` | `marketdata_prod_free` | `marketdata_prod_paid` | Data Engine (FastAPI) |
| `DB_PASSWORD` | Free DB password | Pro DB password | Data Engine (FastAPI) |

---

## ⚠️ Critical Rules for Developers

When making changes to UI or business logic:

1. **Edit in ONE project** (e.g., Free).
2. **Verify** the changes work completely.
3. **Copy-Paste** the entire modified file(s) to the other project. For frontend changes, copy the `src/` folder. For backend changes, copy the `server.js` or `middleware/` folder.
4. **NEVER** hardcode "Free" or "Paid" strings in logic; always use `import.meta.env.VITE_TIER` (frontend) or `process.env.EXPECTED_USER_TYPE` (backend).
5. **NEVER** hardcode port numbers in source code; always read from `process.env.PORT` or `import.meta.env.VITE_DEV_PORT`.
6. After copying, verify `.env` files remain unchanged in the destination project — never overwrite `.env` files when syncing code.

---

*Last updated: 2026-06-04 | Latest tag: v2.4-phase6-complete*
