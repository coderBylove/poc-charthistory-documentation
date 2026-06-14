# 🌌 Antigravity — AI Handover Guide & Architecture Overview

> **IMPORTANT FOR AI AGENTS**: Read `plan.md` first for the big picture, then read this file for architecture details. When you complete a milestone or change the core structure, update the "Implementation History" section below.  
> **Last Updated:** 2026-06-04

---

## 📂 Master Root Structure

This file lives at the **master root** alongside `plan.md` and `future_task.md`.
The master root contains three project folders:

```
master_charthistory/                    ← Master root
├── plan.md                             ← Project map, status, roadmap
├── antigravity.md                      ← THIS FILE — Architecture & history
├── future_task.md                      ← Detailed phase specs & code patterns
├── tier_conversion_guide.md            ← Free ↔ Pro env-only conversion guide
├── PROJECT_SETUP.md                    ← Full developer handover document
├── start_all.bat                       ← Master launcher for all 9 services
│
├── Clerk_LandingPage/                  ← PROJECT 1 — Entry + Identity
├── algotrader_v5.1_free/               ← PROJECT 2 — Free Charts
└── algotrader_v5.1_paid/               ← PROJECT 3 — Pro/Paid Charts
```

> See `plan.md` for full folder breakdowns and project status.  
> See `PROJECT_SETUP.md` for exact setup & run instructions for every service.

---

## 📚 Master Documentation Directory

Below is the directory of all `.md` files in the root folder and what each represents:

| File Name | Purpose / Representation |
|:---|:---|
| `antigravity.md` | **(THIS FILE)** Master architecture guide, history, and component registry for AI agents. |
| `PROJECT_SETUP.md` | Comprehensive setup guide containing terminal commands to run all 9 services. |
| `DATABASE_SCHEMA.md` | The exact blueprint of the PostgreSQL tables, constraints, and the 09:15 Continuous Aggregates. |
| `plan.md` | The high-level roadmap tracking project status and completed milestones. |
| `future_task.md` | Detailed specs and technical patterns for upcoming features (like timezone logic or Redis caching). |
| `tier_conversion_guide.md` | Guide proving Free and Pro share identical code, explaining the specific `.env` differences. |
| `timescaledb_guide.md` | Deep dive into TimescaleDB, background compression policies, and how to set up the Paid DB. |
| `timescaledb_guide copy.md` | Backup/older copy of the TimescaleDB guide. |
| `DEVELOPER_RULES.md` | Strict coding standards and formatting rules for anyone touching the codebase. |
| `supabase_migration_guide.md` | Future strategy document for migrating off Clerk authentication to Supabase. |

---

## 🎯 Project: OptionArchive
A multi-project platform for providing historical options charts (Nifty, Bank Nifty, Sensex). Users are gated into **Free** or **Pro** applications based on their subscription tier.

| Subdomain (Production) | Project | Folder |
|:---|:---|:---|
| `www.charthistory.dpdns.org` | Project 1 | `Clerk_LandingPage/` |
| `free.charthistory.dpdns.org` | Project 2 | `algotrader_v5.1_free/` |
| `pro.charthistory.dpdns.org` | Project 3 | `algotrader_v5.1_paid/` |

---

## 🏗️ Core Architecture (Localhost-Only Workflow)
The project uses a **port-based architecture** to avoid Clerk session cookie issues across subdomains in development.

```mermaid
graph TD
    Browser[User Browser]
    Clerk[Clerk Auth]
    
    subgraph "Project 1 — Clerk_LandingPage"
        LP[Landing Page - 5173]
        API[API Backend - 3001]
        WEB[Webhook Backend - 3000]
    end
    
    subgraph "Project 2 — algotrader_v5.1_free"
        Free_FE[Free Frontend - 5174]
        Free_BE[Free Auth Backend - 3002]
        Free_DATA[Free Data API - 8000]
    end
    
    subgraph "Project 3 — algotrader_v5.1_paid"
        Pro_FE[Pro Frontend - 5175]
        Pro_BE[Pro Auth Backend - 3003]
        Pro_DATA[Pro Data API - 8001]
    end
    
    DB_Users[(users)]
    DB_Free[(marketdata_prod_free)]
    DB_Paid[(marketdata_prod_paid)]

    Browser -->|Login| Clerk
    Clerk -->|Events| WEB
    WEB -->|Sync| DB_Users
    
    Browser -->|GET /api/me| API
    API -->|Verify JWT| Clerk
    API -->|Lookup user_type| DB_Users
    API -->|Redirect Instruction| Browser
    
    Free_BE -->|Auth check| DB_Users
    Free_DATA -->|Chart data| DB_Free
    Free_FE -->|Vite proxy| Free_DATA
    
    Pro_BE -->|Auth check| DB_Users
    Pro_DATA -->|Chart data| DB_Paid
    Pro_FE -->|Vite proxy| Pro_DATA
```

### Service Registry (All 9 Services)

| # | Service | Project | Folder | Port | Tech Stack | Entry Point |
|:---|:---|:---|:---|:---|:---|:---|
| 1 | **Webhook Backend** | 1 | `Clerk_LandingPage/Webhook_backend/` | 3000 | Express 5 + Svix | `server.js` |
| 2 | **API Backend (Gatekeeper)** | 1 | `Clerk_LandingPage/Api_backend/` | 3001 | Express 5 + Clerk SDK | `server.js` |
| 3 | **Free Auth Backend** | 2 | `algotrader_v5.1_free/Free_backend/` | 3002 | Express 5 + Clerk SDK | `server.js` |
| 4 | **Pro Auth Backend** | 3 | `algotrader_v5.1_paid/Pro_backend/` | 3003 | Express 5 + Clerk SDK | `server.js` |
| 5 | **Free Data Engine** | 2 | `algotrader_v5.1_free/database-accessor-api/` | 8000 | FastAPI + SQLAlchemy + asyncpg | `main.py` |
| 6 | **Pro Data Engine** | 3 | `algotrader_v5.1_paid/database-accessor-api/` | 8001 | FastAPI + SQLAlchemy + asyncpg | `main.py` |
| 7 | **Landing Page** | 1 | `Clerk_LandingPage/html_frontend/` | 5173 | Vite 7 + React 19 + Clerk React SDK | `index.html` |
| 8 | **Free Frontend** | 2 | `algotrader_v5.1_free/frontend/` | 5174 | Vite 6 + Vue 3 + Naive UI + Clerk Vue SDK | `index.html` |
| 9 | **Pro Frontend** | 3 | `algotrader_v5.1_paid/frontend/` | 5175 | Vite 6 + Vue 3 + Naive UI + Clerk Vue SDK | `index.html` |

### Key Dependencies (Exact Versions)

| Package | Version | Used In |
|:---|:---|:---|
| `express` | ^5.2.1 | All 4 Express backends |
| `@clerk/backend` | ^2.29.3 | All 4 Express backends |
| `@clerk/clerk-react` | ^5.59.2 | Landing Page frontend |
| `@clerk/vue` | ^2.0.7 | Free & Pro frontends |
| `react` / `react-dom` | ^19.2.0 | Landing Page frontend |
| `vue` | ^3.5.16 | Free & Pro frontends |
| `naive-ui` | ^2.42.0 | Free & Pro frontends (UI library) |
| `pinia` | ^3.0.2 | Free & Pro frontends (state) |
| `lightweight-charts` | ^5.0.2 | Free & Pro frontends (charting) |
| `fastapi` | latest | Both Data Engine APIs |
| `uvicorn` | latest | Both Data Engine APIs |
| `sqlalchemy[asyncio]` | latest | Both Data Engine APIs |
| `asyncpg` | latest | Both Data Engine APIs |
| `pg` | ^8.16.3 | All 4 Express backends |
| `svix` | ^1.84.1 | Webhook Backend (signature verification) |
| `vite` | ^7.2.4 / ^6.3.5 | All 3 frontends |

---

## 🔐 Authentication & Identity Strategy
- **Source of Truth**: The `email` column is the primary business identifier.
- **Auth Provider**: Clerk (Current).
- **Future Scale**: Pre-architected for **Supabase migration** (at 10k MAU) using the **Auth Adapter Pattern**.
- **Auth Adapter**: Found in `Clerk_LandingPage/Api_backend/services/auth/`. It decouples logic from the provider (Clerk/Supabase).
- **Shared Middleware**: Projects 2 & 3 use `requireAuth` + `requireUserType` middleware powered by the same adapter pattern.
- **Cache Layer**: 60-second TTL in-memory cache (`services/cache.js`) in all backends that query `Users_DB`.

### Design Decision: Database vs. Clerk Metadata for User Tier
We explicitly chose to store `user_type` in `Users_DB` rather than using Clerk's `publicMetadata` injected into the JWT.
- **Why Database (Current):** It prevents vendor lock-in, enabling a seamless future migration to Supabase. It allows for instant server-side tier revocation. Our 10-minute Absolute TTL Cache neutralizes the DB query overhead.
- **Why NOT Clerk Metadata:** While it would allow 100% database bypass (Zero DB queries for Auth), JWTs are notoriously difficult to update on the client side mid-session. If a user pays for Pro, their browser's JWT remains stale ("free") until they are forced to log out and log back in. Additionally, migrating off Clerk in the future would require a massive codebase rewrite.

---

## 💾 Database Schema (`users` table in Users_DB)
- `clerk_id`: (Primary Key) Clerk User ID.
- `supabase_id`: (Nullable) Reserved for future migration.
- `email`: (Unique, Not Null) Main lookup key.
- `user_type`: (`free` or `paid`) Controls application access.
- `first_name`, `last_name`, `image_url`: User profile fields.
- `created_at`, `updated_at`, `last_sign_in_at`: Timestamps.

### Database Isolation
| Database | Write Access | Read Access | Zero Access |
|:---|:---|:---|:---|
| users | Project 1 only | Projects 2 & 3 (read-only) | Never from client |
| marketdata_prod_free | Project 2 only | Project 2 only | Projects 1 & 3 |
| marketdata_prod_paid | Project 3 only | Project 3 only | Projects 1 & 2 |

### Chart Data Schema
Both market data databases use a **TimescaleDB V2 Architecture** with exact `numeric(18,2)` precisions. See `DATABASE_SCHEMA.md` at the project root for the exact table structures (`markets` and `candles`), constraints, and defaults. The FastAPI `database-accessor-api` (v0.0.6) provides REST CRUD endpoints for this data.

---

## 🔗 Unified Codebase Architecture (Projects 2 & 3)

As of v2.3, Projects 2 and 3 are **byte-for-byte identical** in source code. All differences are driven by `.env` files:

| Config Key | Free Value | Pro Value |
|:---|:---|:---|
| `VITE_TIER` | `free` | `paid` |
| `EXPECTED_USER_TYPE` | `free` | `paid` |
| `PORT` (auth backend) | `3002` | `3003` |
| `VITE_DEV_PORT` | `5174` | `5175` |
| `VITE_API_URL` | `http://127.0.0.1:8000` | `http://127.0.0.1:8001` |
| `DB_NAME` (data engine) | Free DB name | Paid DB name |

> See `tier_conversion_guide.md` for the full conversion reference.

---

## ⚡ High-Load Caching & Scaling Strategy

As the platform scales to 1,000+ concurrent users, heavy reliance on PostgreSQL/TimescaleDB for every interaction will bottleneck the CPU. The following caching architectures are implemented or planned to bypass the database entirely for high-frequency reads.

### 1. Auth Caching (Tier Verification)
**The Problem:** Every new chart load or API fetch requires verifying if the user is `free` or `paid`. Hitting `Users_DB` on every request for 1,000 concurrent users creates unnecessary database load.
**The Solution (Implemented):** 
- We utilize an in-memory TTL Cache (`services/cache.js`) using a Node.js `Map()`. 
- When a user logs in, the DB is queried exactly **once**. The `user_type` is then cached in the server's RAM with an **Absolute TTL of 10 minutes** (the timer does not slide on new requests).
- During that 10-minute window, any subsequent chart loads or API requests are authorized entirely via RAM (< 0.001ms), bypassing the DB completely.
- **Future Scale (Redis):** Currently, all 3 backend projects have their own isolated `Map()` memory, requiring 3 separate DB hits. When we migrate to **Redis**, all 3 Node.js servers will share one Redis pool. A single DB hit in Project 1 will instantly authorize the user in Projects 2 and 3. Webhook upgrades will instantly purge this central Redis key.

### 2. Chart Data Caching (OHLC Candles)
**The Problem:** While TimescaleDB is highly optimized for querying 4,000+ continuous candles, the FastAPI (Python) layer bottlenecks when attempting to serialize 4,000 Pydantic models into a JSON string for 1,000 simultaneous users.
**The Solution (Planned Redis Integration):**
- Market data (unlike user profiles) is identical for everyone. A Nifty 50 5-minute chart is exactly the same for User A and User B.
- Instead of querying TimescaleDB and serializing Python models for every user, the FastAPI backend will utilize **Pre-Computed API Caching** via Redis.
- **The Flow:** 
  1. User #1 requests `chart:nifty50:5m`. FastAPI queries TimescaleDB, generates the massive JSON string, and sends it to the user.
  2. Simultaneously, FastAPI saves that exact pre-serialized JSON string into Redis with an expiration matching the timeframe.
  3. Users #2 through #1000 request the same chart. FastAPI fetches the raw JSON string directly from Redis and serves it in `<1ms`.
- **Result:** TimescaleDB query load drops to near-zero for popular charts, and FastAPI CPU serialization overhead is completely bypassed.

---

## 📜 Implementation History (Milestones)

### Project 1 — Clerk_LandingPage
- **v1.0 – v2.0**: Initial setup and basic Clerk integration.
- **v3.0**: Phase 2 Complete. Database schema overhaul: renamed `id` to `clerk_id`, added `user_type`.
- **v4.0**: Added "Go to charts" button shell to frontend.
- **v5.0**: **Architecture Refactor**. Segregated the original backend into `Webhook_backend` (sync) and `Api_backend` (API).
- **v6.0**: **Phase 4 & 5 Complete**.
    - Implemented Auth Adapter Pattern (Clerk/Supabase providers).
    - Implemented `/api/me` Gatekeeper endpoint.
    - Updated Networking/Ports for Localhost-only workflow.
    - Cleaned up `.env` strategy (`.env.dev`, `.env.prod`).
- **v7.0**: **Phase 6 Complete**.
    - Fully connected landing page "Go to charts" router to the Free/Pro environments based on API tier checks.

### Project 2 — algotrader_v5.1_free
- **v1.0**: Phase 6 Complete.
    - Integrated pre-existing Vue 3 frontend (port 5174) and FastAPI `database-accessor-api` (port 8000).
    - Created new Express `Free_backend` (port 3002) as auth enforcement layer.
    - Adopted shared Auth Adapter via `requireAuth` middleware to enforce JWT validation.
    - Forged a generic, `.env`-driven architecture (`VITE_TIER="free"`, `EXPECTED_USER_TYPE=free`).
    - Vite dev proxy configured: `/api/data-accessor/*` → FastAPI on port 8000.

### Project 3 — algotrader_v5.1_paid
- **v1.0**: Phase 6 Complete.
    - Byte-for-byte clone of Project 2, differentiated via `.env` only.
    - Express `Pro_backend` (port 3003) with `EXPECTED_USER_TYPE=paid`.
    - FastAPI `database-accessor-api` (port 8001) pointing to Paid_DB.
    - Vite dev proxy: `/api/data-accessor/*` → FastAPI on port 8001.

### Cross-Project
- **Master Launcher**: Created `start_all.bat` at root to launch all 9 services in timed sequence across Windows Terminal tabs.
- **`.env.example` Files**: Created for all services to enable reproducible setup.
- **Git Consolidation**: Root `.gitignore` manages nested git repos; all `.env` (non-example) files are gitignored.

---

## 🚀 How to Run

### One-Command Start (All 9 Services)

```powershell
# From master root directory
.\start_all.bat
```

This opens 9 Windows Terminal tabs in a timed sequence to ensure correct port assignment.

### Manual Start (Individual Services)

For per-service commands and detailed setup instructions, see **`PROJECT_SETUP.md`** Section 10.

### Quick Reference

| Service | Directory | Command |
|:---|:---|:---|
| Webhook Backend | `Clerk_LandingPage/Webhook_backend/` | `npm run dev` |
| API Gatekeeper | `Clerk_LandingPage/Api_backend/` | `npm run dev` |
| Free Auth Backend | `algotrader_v5.1_free/Free_backend/` | `npm run dev` |
| Pro Auth Backend | `algotrader_v5.1_paid/Pro_backend/` | `npm run dev` |
| Free Data API | `algotrader_v5.1_free/database-accessor-api/` | `.venv\Scripts\python.exe -m uvicorn main:app --port 8000 --reload` |
| Pro Data API | `algotrader_v5.1_paid/database-accessor-api/` | `.venv\Scripts\python.exe -m uvicorn main:app --port 8001 --reload` |
| Landing Page | `Clerk_LandingPage/html_frontend/` | `npm run dev -- --port 5173 --strictPort` |
| Free Frontend | `algotrader_v5.1_free/frontend/` | `npm run dev -- --port 5174 --strictPort` |
| Pro Frontend | `algotrader_v5.1_paid/frontend/` | `npm run dev -- --port 5175 --strictPort` |


---

## 🗺️ Roadmap
- **`plan.md`** — High-level roadmap, project status, and next steps.
- **`future_task.md`** — Detailed phase-by-phase implementation plan with code patterns.
- **`PROJECT_SETUP.md`** — Complete setup, run, and troubleshooting guide.
- **`tier_conversion_guide.md`** — How Free ↔ Pro conversion works via `.env` only.

---

## ⚠️ Critical Rules (Non-Negotiable)

1. **JWT verification is always server-side** — never trust frontend-decoded JWTs
2. **`user_type` is always read from Users_DB** — never from JWT claims alone
3. **Redirects are UX convenience, not security** — middleware is the gate
4. **Free_DB and Paid_DB credentials never co-exist** in any single project
5. **Cache is purged on upgrade** — stale `user_type` is a security hole
6. **Session is revoked on upgrade** — old JWT invalid instantly at Clerk level
7. **No hardcoded domains** — always use environment variables
8. **Never hardcode "Free" or "Paid"** in logic — always use `VITE_TIER` / `EXPECTED_USER_TYPE`
