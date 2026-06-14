# 📋 PROJECT_SETUP.md — OptionArchive Complete Handover Document

> **Last Updated:** 2026-06-04  
> **Platform:** OptionArchive (charthistory.dpdns.org)  
> **Target OS:** Windows 10/11 (development), Linux (production)

---

## Table of Contents

1. [Platform Overview](#1-platform-overview)
2. [Project Structure](#2-project-structure)
3. [Prerequisites & System Dependencies](#3-prerequisites--system-dependencies)
4. [Service Registry](#4-service-registry)
5. [Project 1 — Clerk_LandingPage (Entry + Identity)](#5-project-1--clerk_landingpage-entry--identity)
6. [Project 2 — algotrader_v5.1_free (Free Charts)](#6-project-2--algotrader_v51_free-free-charts)
7. [Project 3 — algotrader_v5.1_paid (Pro Charts)](#7-project-3--algotrader_v51_paid-pro-charts)
8. [Inter-Service Connections](#8-inter-service-connections)
9. [Database Setup](#9-database-setup)
10. [Unified Startup Guide](#10-unified-startup-guide)
11. [Stop / Restart Instructions](#11-stop--restart-instructions)
12. [Environment Replication (Portability)](#12-environment-replication-portability)
13. [Error Handling & Troubleshooting](#13-error-handling--troubleshooting)

---

## 1. Platform Overview

**OptionArchive** is a multi-tiered platform for historical options charts (Nifty, Bank Nifty, Sensex). Users are gated into **Free** or **Pro** applications based on their subscription tier managed via Clerk authentication.

| Subdomain (Production) | Project | Folder | Purpose |
|:---|:---|:---|:---|
| `www.charthistory.dpdns.org` | Project 1 | `Clerk_LandingPage/` | Entry point. Login/Signup via Clerk. Routes users to Free or Pro. |
| `free.charthistory.dpdns.org` | Project 2 | `algotrader_v5.1_free/` | Free-tier charting application. |
| `pro.charthistory.dpdns.org` | Project 3 | `algotrader_v5.1_paid/` | Paid-tier charting application. |

---

## 2. Project Structure

```
master_charthistory/                    ← Master root
│
├── plan.md                             ← Project map, status, roadmap
├── antigravity.md                      ← AI handover guide (architecture overview)
├── future_task.md                      ← Detailed phase specs & code patterns
├── tier_conversion_guide.md            ← How Free ↔ Pro code sharing works
├── PROJECT_SETUP.md                    ← THIS FILE - Setup & handover document
├── start_all.bat                       ← Master launcher for all 9 services
├── .gitignore                          ← Root-level gitignore
│
├── Clerk_LandingPage/                  ← PROJECT 1 — Entry + Identity
│   ├── html_frontend/                  ← Vite React 19 — Landing page (port 5173)
│   ├── Api_backend/                    ← Express 5 — Gatekeeper API (port 3001)
│   ├── Webhook_backend/                ← Express 5 — Clerk webhook sync (port 3000)
│   └── antigravity.md                  ← Project-specific architecture doc
│
├── algotrader_v5.1_free/               ← PROJECT 2 — Free Charts App
│   ├── frontend/                       ← Vite Vue 3 — Free charting app (port 5174)
│   ├── Free_backend/                   ← Express 5 — Free auth enforcement (port 3002)
│   ├── database-accessor-api/          ← FastAPI — Free data engine (port 8000)
│   ├── load_data_to_DB/                ← Python scripts for data ingestion
│   └── antigravity.md                  ← Project-specific architecture doc
│
└── algotrader_v5.1_paid/               ← PROJECT 3 — Pro Charts App
    ├── frontend/                       ← Vite Vue 3 — Pro charting app (port 5175)
    ├── Pro_backend/                    ← Express 5 — Pro auth enforcement (port 3003)
    ├── database-accessor-api/          ← FastAPI — Pro data engine (port 8001)
    ├── load_data_to_DB/                ← Python scripts for data ingestion
    └── antigravity.md                  ← Project-specific architecture doc
```

---

## 3. Prerequisites & System Dependencies

### Required Software

| Software | Version | Purpose | Install Command |
|:---|:---|:---|:---|
| **Node.js** | ≥ 18.x LTS | All frontends and Express backends | [nodejs.org](https://nodejs.org) |
| **npm** | ≥ 9.x (bundled with Node) | Package management | Bundled with Node.js |
| **Python** | ≥ 3.8 (recommend 3.10+) | FastAPI database accessor APIs | [python.org](https://python.org) |
| **PostgreSQL** | ≥ 14.x | Users_DB, Free_DB, Paid_DB | [postgresql.org](https://postgresql.org) |
| **TimescaleDB** | Extension for PostgreSQL | Time-series candle data optimization | [timescale.com](https://docs.timescale.com/self-hosted/latest/install/) |
| **Windows Terminal** | Latest | Required for `start_all.bat` multi-tab launch | Microsoft Store |
| **Git** | Latest | Version control | [git-scm.com](https://git-scm.com) |

### Verify Installation

```powershell
node -v       # Expected: v18.x or higher
npm -v        # Expected: 9.x or higher
python --version  # Expected: Python 3.8+
psql --version    # Expected: psql (PostgreSQL) 14.x+
git --version     # Expected: git version 2.x+
```

### Required Accounts & Keys

| Service | What You Need | Where to Get It |
|:---|:---|:---|
| **Clerk** | Publishable Key + Secret Key + Webhook Secret | [clerk.com](https://clerk.com) Dashboard |
| **PostgreSQL** | Local database credentials | Your local PostgreSQL installation |

---

## 4. Service Registry

The platform runs **9 services** in development (all on `localhost`, differentiated by port):

| # | Service | Project | Folder Path | Port | Tech Stack | Entry Point |
|:---|:---|:---|:---|:---|:---|:---|
| 1 | Webhook Backend | 1 | `Clerk_LandingPage/Webhook_backend/` | **3000** | Express 5 + Svix | `server.js` |
| 2 | API Backend (Gatekeeper) | 1 | `Clerk_LandingPage/Api_backend/` | **3001** | Express 5 + Clerk SDK | `server.js` |
| 3 | Free Auth Backend | 2 | `algotrader_v5.1_free/Free_backend/` | **3002** | Express 5 + Clerk SDK | `server.js` |
| 4 | Pro Auth Backend | 3 | `algotrader_v5.1_paid/Pro_backend/` | **3003** | Express 5 + Clerk SDK | `server.js` |
| 5 | Free Data Engine | 2 | `algotrader_v5.1_free/database-accessor-api/` | **8000** | FastAPI + SQLAlchemy + asyncpg | `main.py` |
| 6 | Pro Data Engine | 3 | `algotrader_v5.1_paid/database-accessor-api/` | **8001** | FastAPI + SQLAlchemy + asyncpg | `main.py` |
| 7 | Landing Page | 1 | `Clerk_LandingPage/html_frontend/` | **5173** | Vite + React 19 + Clerk React SDK | `index.html` via Vite |
| 8 | Free Charts Frontend | 2 | `algotrader_v5.1_free/frontend/` | **5174** | Vite + Vue 3 + Naive UI + Pinia + Clerk Vue SDK | `index.html` via Vite |
| 9 | Pro Charts Frontend | 3 | `algotrader_v5.1_paid/frontend/` | **5175** | Vite + Vue 3 + Naive UI + Pinia + Clerk Vue SDK | `index.html` via Vite |

---

## 5. Project 1 — Clerk_LandingPage (Entry + Identity)

### 5.1 Webhook Backend (Port 3000)

**Path:** `Clerk_LandingPage/Webhook_backend/`  
**Purpose:** Receives Clerk webhook events (user.created, user.updated, session.created, etc.) and syncs user data to `Users_DB`.  
**Dependencies:** `express`, `body-parser`, `pg`, `svix`, `@clerk/backend`, `dotenv`, `nodemon`

#### Setup

```powershell
cd Clerk_LandingPage\Webhook_backend
copy .env.example .env
# Edit .env with your actual values
npm install
```

#### Environment Variables (`.env`)

```env
# Clerk Authentication
CLERK_WEBHOOK_SECRET=whsec_your_webhook_secret_here
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_your_publishable_key_here
CLERK_SECRET_KEY=sk_test_your_secret_key_here

# PostgreSQL Database (Users_DB)
DB_USER="postgres"
DB_HOST="localhost"
DB_NAME="users"
DB_PASSWORD="your_db_password_here"
DB_PORT="5432"
```

#### Run Commands

| Mode | Command | Hot Reload |
|:---|:---|:---|
| Development | `npm run dev` | ✅ Yes (nodemon) |
| Production | Not enough evidence in codebase — no `start` script defined. Use `node server.js` or a process manager like PM2. |

---

### 5.2 API Backend / Gatekeeper (Port 3001)

**Path:** `Clerk_LandingPage/Api_backend/`  
**Purpose:** The `/api/me` Gatekeeper endpoint. Verifies Clerk JWT, looks up `user_type` in `Users_DB`, and returns redirect instructions.  
**Key Files:**
- `server.js` — Main entry point with `/api/me` route
- `services/auth/` — Auth Adapter Pattern (Clerk provider, future Supabase)
- `services/cache.js` — In-memory TTL cache (60s) for `user_type`

#### Setup

```powershell
cd Clerk_LandingPage\Api_backend
copy .env.example .env
# Edit .env with your actual values
npm install
```

#### Environment Variables (`.env`)

```env
PORT=3001
CLERK_SECRET_KEY=sk_test_YOUR_SECRET_KEY_HERE

# Database (Users_DB)
DB_USER="postgres"
DB_HOST="localhost"
DB_NAME="users"
DB_PASSWORD=your_db_password_here
DB_PORT="5432"

# Networking
ALLOWED_ORIGINS="http://localhost:5173,http://localhost:5174,http://localhost:5175"
VITE_ENTRY_APP_URL="http://localhost:5173"
VITE_FREE_APP_URL="http://localhost:5174"
VITE_PRO_APP_URL="http://localhost:5175"
```

#### Run Commands

| Mode | Command | Hot Reload |
|:---|:---|:---|
| Development | `npm run dev` | ✅ Yes (nodemon) |
| Production | `npm start` (runs `node server.js`) | ❌ No |

---

### 5.3 Landing Page Frontend (Port 5173)

**Path:** `Clerk_LandingPage/html_frontend/`  
**Purpose:** Entry point for users. Provides Clerk login/signup. After auth, calls `/api/me` and redirects to Free or Pro charts.  
**Framework:** Vite 7 + React 19 + Clerk React SDK v5  
**Key Files:**
- `vite.config.js` — Server config (port 5173, strictPort)
- `src/` — React application source

#### Setup

```powershell
cd Clerk_LandingPage\html_frontend
copy .env.dev.example .env.dev
copy .env.prod.example .env.prod
# Edit .env.dev with your actual Clerk keys
npm install
```

#### Environment Variables (`.env.dev` for development)

```env
VITE_CLERK_PUBLISHABLE_KEY=pk_test_YOUR_PUBLISHABLE_KEY_HERE

# App URLs
VITE_ENTRY_APP_URL=http://localhost:5173
VITE_FREE_APP_URL=http://localhost:5174
VITE_PRO_APP_URL=http://localhost:5175
VITE_API_URL=http://localhost:3001
```

#### Environment Variables (`.env.prod` for production)

```env
VITE_CLERK_PUBLISHABLE_KEY=pk_test_YOUR_PUBLISHABLE_KEY_HERE

# App URLs (Production)
VITE_ENTRY_APP_URL=https://www.charthistory.dpdns.org
VITE_FREE_APP_URL=https://free.charthistory.dpdns.org
VITE_PRO_APP_URL=https://pro.charthistory.dpdns.org
VITE_API_URL=https://backend.charthistory.dpdns.org
```

#### Run Commands

| Mode | Command | Port | Hot Reload |
|:---|:---|:---|:---|
| Development | `npm run dev` | 5173 | ✅ Yes (Vite HMR) |
| Build | `npm run build` | N/A | N/A |
| Preview | `npm run preview` | Vite preview port | ❌ No |

> **Note:** `npm run dev` uses `vite --mode dev` which loads `.env.dev`. Build uses `--mode prod` which loads `.env.prod`.

---

## 6. Project 2 — algotrader_v5.1_free (Free Charts)

### 6.1 Free Auth Backend (Port 3002)

**Path:** `algotrader_v5.1_free/Free_backend/`  
**Purpose:** Auth enforcement layer. Verifies Clerk JWT and enforces `user_type === 'free'`. Provides `/health`, `/api/whoami`, `/api/chart-config` endpoints.  
**Key Files:**
- `server.js` — Main entry point (identical code to Pro_backend)
- `middleware/requireAuth.js` — JWT verification + user_type gating
- `services/auth/` — Auth Adapter Pattern
- `services/cache.js` — In-memory TTL cache

#### Setup

```powershell
cd algotrader_v5.1_free\Free_backend
copy .env.example .env
# Edit .env with your actual values
npm install
```

#### Environment Variables (`.env`)

```env
# App Identity
APP_NAME="Free Charts Backend"
PORT=3002
EXPECTED_USER_TYPE=free

# Clerk Auth
CLERK_SECRET_KEY=sk_test_YOUR_SECRET_KEY_HERE
AUTH_PROVIDER=clerk

# Users_DB (READ-ONLY credentials)
USERS_DB_USER=postgres
USERS_DB_HOST=localhost
USERS_DB_NAME=users
USERS_DB_PASSWORD=your_users_db_password_here
USERS_DB_PORT=5432

# Cache
CACHE_TTL_MS=60000

# CORS
ALLOWED_ORIGINS=http://localhost:5174

# Redirect URLs (for 403 misrouted-user guidance)
REDIRECT_URL_FREE=http://localhost:5174
REDIRECT_URL_PRO=http://localhost:5175
```

#### Run Commands

| Mode | Command | Hot Reload |
|:---|:---|:---|
| Development | `npm run dev` | ✅ Yes (nodemon) |
| Production | `npm start` (runs `node server.js`) | ❌ No |

---

### 6.2 Free Data Engine — FastAPI (Port 8000)

**Path:** `algotrader_v5.1_free/database-accessor-api/`  
**Purpose:** Serves candle data from `Free_DB` (TimescaleDB/PostgreSQL). REST API for markets and candle CRUD. v0.0.6.  
**Framework:** FastAPI + SQLAlchemy (async) + asyncpg  
**Key Files:**
- `main.py` — FastAPI app with all routes
- `app/` — Database models, schemas, CRUD operations
- `requirements.txt` — Python dependencies
- `pyproject.toml` — Project metadata

#### Setup

```powershell
cd algotrader_v5.1_free\database-accessor-api

# Create virtual environment
python -m venv .venv

# Activate virtual environment (Windows)
.venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Create .env
copy .env.example .env
# Edit .env with your actual database credentials
```

#### Environment Variables (`.env`)

```env
DB_HOST=127.0.0.1
DB_PORT=5432
DB_USER=your_db_user_here
DB_PASSWORD=your_password_here
DB_NAME=your_database_name_here
DB_ECHO=false
```

#### Run Commands

| Mode | Command | Port | Hot Reload |
|:---|:---|:---|:---|
| Development | `.venv\Scripts\python.exe -m uvicorn main:app --port 8000 --reload` | 8000 | ✅ Yes (uvicorn --reload) |
| Production | `uvicorn main:app --port 8000 --workers 4` | 8000 | ❌ No |

#### API Endpoints

| Method | Path | Description |
|:---|:---|:---|
| GET | `/health` | Health check |
| GET | `/markets` | List all markets (optional filter by symbol/exchange) |
| GET | `/markets/{symbol_id}` | Get market by ID |
| POST | `/markets` | Create a market |
| DELETE | `/markets/{symbol_id}` | Delete a market |
| GET | `/candles/{symbol_id}?timeframe=X` | Get aggregated candle data |
| POST | `/candles` | Batch insert candles |
| DELETE | `/candles/{symbol_id}` | Delete candles for a market |

> All routes are also available under `/api/data-accessor/` prefix for backwards compatibility.

---

### 6.3 Free Charts Frontend (Port 5174)

**Path:** `algotrader_v5.1_free/frontend/`  
**Purpose:** Full charting application for free-tier users. Uses TradingView's Lightweight Charts library with technical indicators.  
**Framework:** Vite 6 + Vue 3 + Naive UI + Pinia + Clerk Vue SDK + vue-router  
**Key Files:**
- `vite.config.js` — Dev server config + proxy `/api/data-accessor` → FastAPI
- `src/` — Vue 3 application source
- `Dockerfile` — Container build config

#### Setup

```powershell
cd algotrader_v5.1_free\frontend
copy .env.development.example .env.development
copy .env.production.example .env.production
# Edit .env.development with your actual values
npm install
```

#### Environment Variables (`.env.development`)

```env
VITE_CLERK_PUBLISHABLE_KEY=pk_test_YOUR_PUBLISHABLE_KEY_HERE
VITE_LANDING_PAGE_URL=http://localhost:5173
VITE_AUTH_BACKEND_URL=http://localhost:3002
VITE_TIER=free

# Vite development server config
VITE_DEV_HOST=127.0.0.1
VITE_DEV_PORT=5174

# Backend API target for Vite proxy (FastAPI Database Accessor)
VITE_API_URL=http://127.0.0.1:8000
```

#### Environment Variables (`.env.production`)

```env
VITE_CLERK_PUBLISHABLE_KEY=pk_test_YOUR_PUBLISHABLE_KEY_HERE
VITE_LANDING_PAGE_URL=https://www.charthistory.dpdns.org
VITE_TIER=free
```

#### Run Commands

| Mode | Command | Port | Hot Reload |
|:---|:---|:---|:---|
| Development | `npm run dev` | 5174 | ✅ Yes (Vite HMR) |
| Build | `npm run build` | N/A | N/A |
| Preview (static) | `npm run preview` | Vite preview port | ❌ No |

#### Vite Proxy Configuration

The Vite dev server proxies `/api/data-accessor/*` requests to the FastAPI backend:

```
Frontend (localhost:5174) → /api/data-accessor/markets
                ↓ (Vite proxy rewrite)
FastAPI  (localhost:8000) → /markets
```

---

## 7. Project 3 — algotrader_v5.1_paid (Pro Charts)

> **Critical:** Project 3 is a **byte-for-byte identical codebase** to Project 2. The only differences are in the `.env` files. See `tier_conversion_guide.md` for details.

### 7.1 Pro Auth Backend (Port 3003)

**Path:** `algotrader_v5.1_paid/Pro_backend/`  
**Setup & structure identical to Free_backend** (Section 6.1), with these `.env` differences:

```env
APP_NAME="Pro Charts Backend"
PORT=3003
EXPECTED_USER_TYPE=paid
ALLOWED_ORIGINS=http://localhost:5175
```

### 7.2 Pro Data Engine — FastAPI (Port 8001)

**Path:** `algotrader_v5.1_paid/database-accessor-api/`  
**Setup & structure identical to Free Data Engine** (Section 6.2), with these differences:

```env
DB_NAME=your_pro_database_name_here  # Points to Paid_DB instead of Free_DB
```

**Run command:** `.venv\Scripts\python.exe -m uvicorn main:app --port 8001 --reload`

### 7.3 Pro Charts Frontend (Port 5175)

**Path:** `algotrader_v5.1_paid/frontend/`  
**Setup & structure identical to Free Frontend** (Section 6.3), with these `.env.development` differences:

```env
VITE_AUTH_BACKEND_URL=http://localhost:3003
VITE_TIER=paid
VITE_DEV_PORT=5175
VITE_API_URL=http://127.0.0.1:8001
```

---

## 8. Inter-Service Connections

### Authentication Flow

```
User visits localhost:5173 → Logs in via Clerk (Google OAuth)
        ↓
Frontend calls GET http://localhost:3001/api/me (Bearer JWT)
        ↓
API Backend (3001) verifies JWT → Looks up user_type in Users_DB
        ↓
Returns { user_type: "free" | "paid", redirects: { free: "...", paid: "..." } }
        ↓
Frontend redirects to:
  localhost:5174 (Free)  OR  localhost:5175 (Pro)
        ↓
Charting frontend sends Bearer JWT to its Auth Backend (3002 or 3003)
        ↓
Auth Backend verifies JWT + checks user_type
  → 200 OK: User is authorized, frontend loads charts
  → 403: User type mismatch, redirect instructions returned
```

### Request Flow Diagram

```
       ┌─── Landing Page (5173) ────┐
       │  Clerk Login → /api/me     │
       └────────────┬───────────────┘
                    │ Bearer JWT
                    ▼
       ┌─── API Gatekeeper (3001) ──┐
       │  Verify JWT + lookup DB    │
       │  Return user_type          │
       └────────────┬───────────────┘
                    │
       ┌────────────┴────────────┐
       ▼                         ▼
Free Frontend (5174)     Pro Frontend (5175)
       │                         │
       │ Bearer JWT              │ Bearer JWT
       ▼                         ▼
Free Auth BE (3002)      Pro Auth BE (3003)
       │                         │
       │ /api/data-accessor/*    │ /api/data-accessor/*
       ▼                         ▼
Free Data API (8000)     Pro Data API (8001)
       │                         │
       ▼                         ▼
  Free_DB (PG)            Paid_DB (PG)
```

### Port Map Reference

| Port | Service | Connects To |
|:---|:---|:---|
| **3000** | Webhook Backend | ← Clerk webhook events → Users_DB |
| **3001** | API Gatekeeper | ← Frontend (5173) → Users_DB |
| **3002** | Free Auth Backend | ← Frontend (5174) → Users_DB (read-only) |
| **3003** | Pro Auth Backend | ← Frontend (5175) → Users_DB (read-only) |
| **5173** | Landing Page | → API Gatekeeper (3001) |
| **5174** | Free Frontend | → Free Auth BE (3002) + Free Data API (8000 via Vite proxy) |
| **5175** | Pro Frontend | → Pro Auth BE (3003) + Pro Data API (8001 via Vite proxy) |
| **8000** | Free Data API | → Free_DB (PostgreSQL) |
| **8001** | Pro Data API | → Paid_DB (PostgreSQL) |

### Services That Need Users_DB

| Service | Access Level |
|:---|:---|
| Webhook Backend (3000) | **Read + Write** (upsert users on webhook events) |
| API Gatekeeper (3001) | **Read** (lookup `user_type` for `/api/me`) |
| Free Auth Backend (3002) | **Read** (verify `user_type === 'free'`) |
| Pro Auth Backend (3003) | **Read** (verify `user_type === 'paid'`) |

---

## 9. Database Setup

### 9.1 Database Architecture

The platform uses **3 isolated PostgreSQL databases**:

| Database | Purpose | Write Access | Read Access |
|:---|:---|:---|:---|
| `users` (Users_DB) | User identity + `user_type` | Project 1 only | Projects 2 & 3 (read-only) |
| `Free_DB` (e.g. `marketdata_prod_free`) | Free-tier candle data | Project 2 only | Project 2 only |
| `Paid_DB` (e.g. `marketdata_prod_paid`) | Pro-tier candle data | Project 3 only | Project 3 only |

### 9.2 Users_DB Setup

```sql
-- Connect to PostgreSQL and create the database
CREATE DATABASE users;

\c users;

-- Create the users table
CREATE TABLE users (
  clerk_id VARCHAR(255) PRIMARY KEY,
  supabase_id VARCHAR(255),            -- Reserved for future Supabase migration
  email VARCHAR(255) UNIQUE NOT NULL,   -- True source of truth for business logic
  user_type VARCHAR(10) NOT NULL DEFAULT 'free',
  first_name VARCHAR(255),
  last_name VARCHAR(255),
  image_url TEXT,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  last_sign_in_at TIMESTAMP
);
```

### 9.3 Chart Data DB Setup (Free_DB / Paid_DB)

Both use **TimescaleDB** (PostgreSQL extension):

```sql
-- Create the database
CREATE DATABASE finance_data;   -- or marketdata_prod_free / marketdata_prod_paid

\c finance_data;

-- Enable TimescaleDB extension
CREATE EXTENSION IF NOT EXISTS timescaledb CASCADE;

-- Create markets table
CREATE TABLE IF NOT EXISTS markets (
    symbol_id SERIAL PRIMARY KEY,
    symbol VARCHAR(10) NOT NULL,
    exchange VARCHAR(20) NOT NULL,
    market_type VARCHAR(20) NOT NULL,
    min_move FLOAT NOT NULL
);

-- Create candles table
CREATE TABLE IF NOT EXISTS candles (
    symbol_id INTEGER NOT NULL,
    timestamp TIMESTAMP NOT NULL,
    open FLOAT NOT NULL,
    high FLOAT NOT NULL,
    low FLOAT NOT NULL,
    close FLOAT NOT NULL,
    volume FLOAT NOT NULL,
    FOREIGN KEY (symbol_id) REFERENCES markets (symbol_id),
    PRIMARY KEY (symbol_id, timestamp)
);
```

> The true DB schema is documented in `DATABASE_SCHEMA.md` at the project root.

### 9.4 Database Security (Production)

Enforce least-privilege at PostgreSQL level:

```sql
-- Read-only user for Projects 2 & 3 to query Users_DB
CREATE USER readonly_user WITH PASSWORD 'strongpassword';
GRANT CONNECT ON DATABASE users TO readonly_user;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly_user;

-- Project 2: full access to Free_DB only
CREATE USER free_app WITH PASSWORD 'strongpassword';
GRANT ALL PRIVILEGES ON DATABASE marketdata_prod_free TO free_app;

-- Project 3: full access to Paid_DB only
CREATE USER pro_app WITH PASSWORD 'strongpassword';
GRANT ALL PRIVILEGES ON DATABASE marketdata_prod_paid TO pro_app;
```

### 9.5 Data Ingestion

Historical data is loaded using Python scripts in `load_data_to_DB/`:

```powershell
cd algotrader_v5.1_free\load_data_to_DB
pip install -r requirements.txt
python loading_data_to_marketdata_prod_free_db_v2.py
```

---

## 10. Unified Startup Guide

### Quick Start (All 9 Services)

The master `start_all.bat` at the project root launches all 9 services in properly timed sequence using Windows Terminal tabs:

```powershell
# From master root directory
.\start_all.bat
```

**Expected output:** 9 Windows Terminal tabs open, one per service, in this order:

1. Webhook Backend (3000) — `✅ Backend running on http://localhost:3000`
2. API Gatekeeper (3001) — `✅ API Backend (Gatekeeper) running on http://localhost:3001`
3. Free Auth Backend (3002) — `✅ Free Charts Backend running on http://localhost:3002`
4. Pro Auth Backend (3003) — `✅ Pro Charts Backend running on http://localhost:3003`
5. Free Data API (8000) — `Started server process... Uvicorn running on http://127.0.0.1:8000`
6. Pro Data API (8001) — `Started server process... Uvicorn running on http://127.0.0.1:8001`
7. Landing Page (5173) — `VITE vX.X.X ready in Xms — Local: http://localhost:5173/`
8. Free Frontend (5174) — `VITE vX.X.X ready in Xms — Local: http://localhost:5174/`
9. Pro Frontend (5175) — `VITE vX.X.X ready in Xms — Local: http://localhost:5175/`

### Manual Start (Step by Step)

If you need to start services individually or `start_all.bat` doesn't work:

**Step 1: Start all backends first**

```powershell
# Terminal 1: Webhook Backend
cd Clerk_LandingPage\Webhook_backend
npm run dev

# Terminal 2: API Gatekeeper
cd Clerk_LandingPage\Api_backend
npm run dev

# Terminal 3: Free Auth Backend
cd algotrader_v5.1_free\Free_backend
npm run dev

# Terminal 4: Pro Auth Backend
cd algotrader_v5.1_paid\Pro_backend
npm run dev
```

**Step 2: Start FastAPI data engines**

```powershell
# Terminal 5: Free Data Engine
cd algotrader_v5.1_free\database-accessor-api
.venv\Scripts\python.exe -m uvicorn main:app --port 8000 --reload

# Terminal 6: Pro Data Engine
cd algotrader_v5.1_paid\database-accessor-api
.venv\Scripts\python.exe -m uvicorn main:app --port 8001 --reload
```

**Step 3: Start frontends last (to avoid port collisions)**

```powershell
# Terminal 7: Landing Page
cd Clerk_LandingPage\html_frontend
npm run dev -- --port 5173 --strictPort

# Terminal 8: Free Frontend
cd algotrader_v5.1_free\frontend
npm run dev -- --port 5174 --strictPort

# Terminal 9: Pro Frontend
cd algotrader_v5.1_paid\frontend
npm run dev -- --port 5175 --strictPort
```

### First-Time Setup (Fresh Machine)

1. Install all prerequisites (Section 3)
2. Set up PostgreSQL databases (Section 9)
3. Copy all `.env.example` files to `.env` (or `.env.dev`, `.env.development` as appropriate) and fill in real values
4. Install Node.js dependencies:

```powershell
# Project 1
cd Clerk_LandingPage\Webhook_backend && npm install
cd ..\Api_backend && npm install
cd ..\html_frontend && npm install

# Project 2
cd ..\..\algotrader_v5.1_free\Free_backend && npm install
cd ..\frontend && npm install

# Project 3
cd ..\..\algotrader_v5.1_paid\Pro_backend && npm install
cd ..\frontend && npm install
```

5. Set up Python virtual environments:

```powershell
# Project 2 FastAPI
cd algotrader_v5.1_free\database-accessor-api
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
deactivate

# Project 3 FastAPI
cd ..\..\algotrader_v5.1_paid\database-accessor-api
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
deactivate
```

6. Run `start_all.bat` from the master root

---

## 11. Stop / Restart Instructions

### Stop All Services

Each service runs in its own terminal tab. To stop:

- **Express backends (Node.js):** Press `Ctrl+C` in each terminal tab
- **FastAPI (Python):** Press `Ctrl+C` in each terminal tab
- **Vite frontends:** Press `Ctrl+C` in each terminal tab
- **Stop all at once:** Close the entire Windows Terminal window (kills all tabs)

### Restart All Services

```powershell
# 1. Close all terminal tabs or the Windows Terminal window
# 2. Re-run the master launcher
.\start_all.bat
```

### Restart Individual Service

```powershell
# In the relevant terminal tab:
# 1. Press Ctrl+C to stop
# 2. Press Up Arrow to recall the last command
# 3. Press Enter to restart
```

### Cleanup Steps

If you need to do a clean restart:

```powershell
# Remove all node_modules (optional, for dependency issues)
rd /s /q Clerk_LandingPage\Webhook_backend\node_modules
rd /s /q Clerk_LandingPage\Api_backend\node_modules
rd /s /q Clerk_LandingPage\html_frontend\node_modules
rd /s /q algotrader_v5.1_free\Free_backend\node_modules
rd /s /q algotrader_v5.1_free\frontend\node_modules
rd /s /q algotrader_v5.1_paid\Pro_backend\node_modules
rd /s /q algotrader_v5.1_paid\frontend\node_modules

# Then reinstall
# (repeat npm install in each directory as in Section 10)
```

---

## 12. Environment Replication (Portability)

### Absolute Paths

**No absolute paths exist in source code.** All paths are relative. The only absolute path reference is in `start_all.bat`, which uses `%CD%` (current directory — automatically resolved at runtime).

### OS-Specific Commands

| Item | Windows (Dev) | Linux (Prod) |
|:---|:---|:---|
| venv activation | `.venv\Scripts\activate` | `.venv/bin/activate` |
| Python executable | `.venv\Scripts\python.exe` | `.venv/bin/python` |
| Path separator | `\` | `/` |
| Start script | `start_all.bat` | Write a `start_all.sh` equivalent |
| Process manager | N/A | Use PM2 or systemd |

### Hardcoded Localhost

All `localhost` references are in `.env` files (not in code). To move to production, update the `.env` files to use real domain names. The code reads from environment variables exclusively.

### Port Conflicts

If a port is already in use, check with:

```powershell
netstat -ano | findstr :3000
netstat -ano | findstr :3001
# etc.
```

Kill the conflicting process:

```powershell
taskkill /PID <process_id> /F
```

### Node.js Version

All Node.js projects use **Express 5** and **Vite 6/7**, requiring Node.js ≥ 18. Verify:

```powershell
node -v
```

### Python Version

FastAPI backends require Python ≥ 3.8. Recommended: 3.10+. Verify:

```powershell
python --version
```

---

## 13. Error Handling & Troubleshooting

### Common Errors

| Error | Cause | Fix |
|:---|:---|:---|
| `EADDRINUSE: port already in use` | Another process is using the port | Kill it via `netstat + taskkill` (see Section 12) |
| `Error: Cannot find module 'xxx'` | Missing dependencies | Run `npm install` in the service folder |
| `MODULE_NOT_FOUND: No module named 'app'` | Python venv not activated or wrong working directory | Activate `.venv` and ensure you're in the `database-accessor-api/` directory |
| `401 Unauthorized` on `/api/me` | Missing or expired Clerk JWT | Check Clerk publishable/secret key in `.env` |
| `CORS: Origin not allowed` | Frontend origin not in `ALLOWED_ORIGINS` | Add the frontend URL to the backend's `ALLOWED_ORIGINS` env var |
| `connection refused` to PostgreSQL | PostgreSQL not running or wrong credentials | Start PostgreSQL service, verify `.env` credentials |
| `Webhook verification failed` | Wrong `CLERK_WEBHOOK_SECRET` | Copy the correct webhook secret from Clerk Dashboard |
| `Vite assigns wrong port` (e.g. 5176 instead of 5175) | Another Vite instance grabbed the port first | Use `--strictPort` flag or follow the timed startup sequence in `start_all.bat` |
| `TimescaleDB extension not found` | TimescaleDB not installed | Install TimescaleDB extension for your PostgreSQL version |
| `asyncpg.exceptions.InvalidCatalogNameError` | Database doesn't exist | Create the database first (Section 9) |

### Missing Dependencies Recovery

```powershell
# Node.js project dependency issues
cd <service_folder>
rd /s /q node_modules
del package-lock.json
npm install

# Python project dependency issues
cd <database-accessor-api_folder>
rd /s /q .venv
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

### Environment Misconfiguration Checklist

- [ ] All `.env` files exist (not just `.env.example`)
- [ ] Clerk keys match between Landing Page frontend and all backends
- [ ] PostgreSQL is running and accessible on the specified host:port
- [ ] Database names in `.env` match actual PostgreSQL databases
- [ ] `ALLOWED_ORIGINS` includes all frontend URLs
- [ ] `VITE_TIER` is set to `free` in Free project and `paid` in Pro project
- [ ] Python `.venv` exists in both `database-accessor-api/` folders

---

## 14. Linux VPS Production Deployment

When deploying to a Linux VPS (production), several infrastructure tunings are required that are outside of the codebase:

### 14.1 FastAPI with Gunicorn (Workers)
Do **not** use `--reload` or `python main.py` in production. You must use Gunicorn to spawn multiple Uvicorn workers to utilize all CPU cores.
```bash
# Example for a 2-core VPS (Rule of thumb: 2 * cores + 1 workers = 5, but 4 is safe)
cd /path/to/algotrader_v5.1_free/database-accessor-api
gunicorn -k uvicorn.workers.UvicornWorker main:app -w 4 -b 127.0.0.1:8000
```
Use `systemd` to keep these processes running in the background.

### 14.2 Nginx Reverse Proxy & Gzip
The FastAPI backend uses `orjson` for ultra-fast JSON serialization. However, it does **not** compress the response (to save Python CPU cycles). You must configure Nginx to apply Gzip or Brotli compression over the wire.
```nginx
location /api/data-accessor/ {
    proxy_pass http://127.0.0.1:8000;
    
    # Enable Gzip compression at the proxy layer
    gzip on;
    gzip_types application/json;
    gzip_min_length 1000;
    gzip_comp_level 4;
}
```

### 14.3 PostgreSQL `max_connections` Tuning
By default, PostgreSQL allows 100 maximum connections.
The API connection pools are hardened to 15 connections max per worker (`pool_size=10`, `max_overflow=5`).
If you run Free API (4 workers) + Pro API (4 workers) = 8 workers total.
8 workers × 15 connections = **120 connections**.
This will immediately crash a default PostgreSQL installation.

**Fix:**
Edit `/etc/postgresql/15/main/postgresql.conf` (version path may vary):
```ini
max_connections = 200
```
Then restart PostgreSQL: `sudo systemctl restart postgresql`.

### 14.4 PgBouncer (Optional)
If you scale to multiple VPS servers or increase worker counts significantly, increasing `max_connections` further will consume too much RAM. At that point, install **PgBouncer** on the database server to pool connections at the infrastructure level.

---

> **Document Status:** Complete as of 2026-06-06. All information derived from actual source code, config files, and documentation in the repository.
