# 📋 Master Plan — OptionArchive Platform
> **Root Document** — This file lives at the master root and covers all three projects.  
> **Last Updated:** 2026-06-04  
> **AI Agents**: Read this file FIRST when opening from the master root. Then drill into per-project docs as needed.

---

## 📂 Master Folder Structure

```
OptionArchive/                          ← Master root (you are here)
│
├── plan.md                             ← THIS FILE — Master plan & project map
├── antigravity.md                      ← AI handover guide (architecture overview)
├── future_task.md                      ← Detailed phase-by-phase implementation plan
│
├── Clerk_LandingPage/                  ← PROJECT 1 — Entry Point & Identity
│   ├── html_frontend/                  ← Vite React — Landing page (port 5173)
│   ├── Api_backend/                    ← Express — Gatekeeper API (port 3001)
│   ├── Webhook_backend/                ← Express — Clerk webhook sync (port 3000)
│   ├── clerk/                          ← Clerk config files
│   ├── start.bat                       ← Launches all Project 1 services
│   └── .gitignore
│
├── algotrader_v5.1_free/               ← PROJECT 2 — Free Charts App
│   ├── frontend/                       ← Vite Vue 3 — Charts frontend (port 5174)
│   ├── Free_backend/                   ← Express — Auth enforcement API (port 3002)
│   ├── database-accessor-api/          ← FastAPI — Market data accessor (port 8000)
│   └── load_data_to_DB/                ← Scripts to populate TimescaleDB
│
└── algotrader_v5.1_paid/               ← PROJECT 3 — Pro/Paid Charts App
    ├── frontend/                       ← Vite Vue 3 — Charts frontend (port 5175)
    ├── Pro_backend/                    ← Express — Auth enforcement API (port 3003)
    ├── database-accessor-api/          ← FastAPI — Market data accessor (port 8001)
    └── load_data_to_DB/                ← Scripts to populate TimescaleDB
```

---

## 🎯 Platform Overview

**OptionArchive** is a multi-tiered platform for historical options charts (Nifty, Bank Nifty, Sensex).

| Subdomain | Project | Folder | Purpose |
|:---|:---|:---|:---|
| `www.chart.in` | Project 1 | `Clerk_LandingPage/` | Entry point. Login/Signup via Clerk. Routes users to Free or Pro based on `user_type`. |
| `free.chart.in` | Project 2 | `algotrader_v5.1_free/` | Free-tier charting application. Reads from `Free_DB`. |
| `pro.chart.in` | Project 3 | `algotrader_v5.1_paid/` | Paid-tier charting application. Reads from `Paid_DB`. |

---

## 🔑 How Authentication Works Across All 3 Projects

```
User visits www.chart.in → Logs in via Clerk (Google OAuth)
        ↓
Frontend calls GET /api/me (Project 1 API Backend)
        ↓
Backend verifies Clerk JWT → Looks up user_type in Users_DB (or Cache)
        ↓
Returns { user_type: "free" | "paid" }
        ↓
Frontend redirects to:
  free.chart.in (Project 2)  OR  pro.chart.in (Project 3)
        ↓
Project 2/3 backend middleware:
  1. Verifies Clerk JWT (same shared cookie)
  2. Checks user_type from Users_DB (or Cache)
  3. Rejects if user_type doesn't match (403)
```

### ⚡ High-Load Caching Strategy (Auth & Tier Verification)
To prevent DB CPU spikes when 1,000+ users log in and navigate, we use an **Absolute TTL Cache of 10 minutes** (`services/cache.js`).
- **Absolute 10m TTL**: The timer does *not* slide/extend on new requests. It acts as a strict security checkpoint forcing a DB verify every 10 minutes max.
- **Future Scale (Redis Master Architecture)**: Currently, all 3 backend projects have isolated memory caches. In the future, they will all share a single Redis instance. A single DB query in Project 1 will cache the user tier in Redis, instantly authorizing them in Projects 2 and 3 with **Zero additional DB Queries**. Upgrades via Webhook will instantly purge this central Redis key.

---

## 🗄️ Database Architecture

> **Schema Reference:** See `DATABASE_SCHEMA.md` at the project root for exact tables, data types, and constraints.

```
Databases:
  users                           → Master identity + user_type (free | paid)
                                    Write: Project 1 ONLY
                                    Read:  Projects 2 & 3 (read-only credentials)

  marketdata_prod_free            → Free-tier chart data (V2 TimescaleDB architecture)
                                    Access: Project 2 ONLY
                                    Tables: markets (metadata), candles (numeric(18,2) hypertable)

  marketdata_prod_paid (Planned)  → Paid-tier chart data (V2 TimescaleDB architecture)
                                    Access: Project 3 ONLY
```

---

## 🌐 Networking — Dev vs Production

### Development (Localhost Ports)
| Service | Port | Project | Tech |
|:---|:---|:---|:---|
| Landing Page Frontend | 5173 | Project 1 | Vite React |
| Free Charts Frontend | 5174 | Project 2 | Vite Vue 3 |
| Pro Charts Frontend | 5175 | Project 3 | Vite Vue 3 |
| Webhook Backend | 3000 | Project 1 | Express |
| API Backend (Gatekeeper) | 3001 | Project 1 | Express |
| Free Auth Backend | 3002 | Project 2 | Express |
| Pro Auth Backend | 3003 | Project 3 | Express |
| Free Data API | 8000 | Project 2 | FastAPI |
| Pro Data API | 8001 | Project 3 | FastAPI |

> Cookies scoped to `localhost` — auth works across all ports automatically.

### Production (Subdomains)
| Subdomain | Project |
|:---|:---|
| `www.chart.in` | Project 1 |
| `free.chart.in` | Project 2 |
| `pro.chart.in` | Project 3 |

> Clerk cookie scoped to `.chart.in` — auth works across all subdomains.

---

## 📊 Project Status Summary

### Project 1 — Clerk_LandingPage ✅ (Phases 1–5 Complete)
| Phase | Status | Description |
|:---|:---|:---|
| Phase 1 — Core Setup | ✅ Done | React frontend, Clerk OAuth, Webhook backend, DB sync |
| Phase 2 — DB Schema | ✅ Done | Added `user_type`, renamed `id` → `clerk_id`, added `supabase_id` |
| Phase 3 — Env Vars & Ports | ✅ Done | `.env.dev` / `.env.prod` with port-based localhost workflow |
| Phase 4 — Auth Adapter | ✅ Done | Provider-agnostic auth via `services/auth/` (Clerk ↔ Supabase) |
| Phase 5 — API Layer | ✅ Done | `/api/me` gatekeeper endpoint, JWT verification |
| Phase 5 (remaining) | ✅ Done | Frontend redirect logic via AuthButton |

### Project 2 — algotrader_v5.1_free ✅ (Phase 6 Complete)
| Task | Status | Description |
|:---|:---|:---|
| Vue 3 charting frontend | ✅ Pre-existing | Port 5174 — full charting app with indicators |
| FastAPI data backend | ✅ Pre-existing | Port 8000 — candles, markets, aggregation |
| Express auth backend (`Free_backend/`) | ✅ Done | Port 3002 — JWT + user_type gating |
| `requireAuth` middleware | ✅ Done | Verify JWT + check `user_type === 'free'` |
| Connect to marketdata_prod_free | ✅ Done | V2 DB schema is live and integrated with FastAPI via TimescaleDB |

### Project 3 — algotrader_v5.1_paid ✅ (Phase 6 Complete)
| Task | Status | Description |
|:---|:---|:---|
| Vue 3 charting frontend | ✅ Pre-existing | Port 5175 — full charting app with indicators |
| FastAPI data backend | ✅ Pre-existing | Port 8001 — candles, markets, aggregation |
| Express auth backend (`Pro_backend/`) | ✅ Done | Port 3003 — JWT + user_type gating |
| `requireAuth` middleware | ✅ Done | Verify JWT + check `user_type === 'paid'` |
| Connect to marketdata_prod_paid | ⬜ Pending | When Paid_DB is created |
| Payment integration | ⬜ Pending | Stripe / Razorpay |

---

## 🛤️ Implementation Roadmap (Cross-Project)

### ✅ Completed
- [x] Project 1 core: Frontend, Clerk OAuth, Webhook, DB sync
- [x] Database schema: `clerk_id`, `supabase_id`, `user_type`, `email`
- [x] Environment variables & port-based dev workflow
- [x] Auth Adapter Pattern (`services/auth/`)
- [x] API Backend with `/api/me` gatekeeper
- [x] Backend refactor: split into Webhook_backend + Api_backend

### 🔜 Next Up (Priority Order: Phase 7 — Upgrade Flow & Hardening)
1. **Payment Gateway Integration** — Stripe/Razorpay `POST /api/payment/webhook` handler
2. **Upgrade Session Revocation** — Clear JWT and TTL Cache dynamically upon successful payment
3. **Database Security Hardening** — Enforce least-privilege PostgreSQL `GRANT` rules for `Free_DB` and `Paid_DB`
4. **Production Redis Cache** — Replace simple memory `Map` with Redis for horizontal scaling
5. **Full Upgrade Cycle Test** — Free signup → Pay → Auto-Redirect → Pro access.

### 🔮 Future
- Payment gateway (Stripe/Razorpay) + upgrade webhook
- Session revocation on upgrade (free → paid)
- Redis cache (when horizontally scaling)
- Supabase migration (at 10k MAU)
- Production hardening (helmet, rate-limiting, structured logging)
- Nginx/Caddy reverse proxy for production subdomains

---

## 🧭 Navigation Guide for AI Agents

| What you need | Where to look |
|:---|:---|
| **High-level plan & project map** | `plan.md` (this file) |
| **Architecture deep-dive & history** | `antigravity.md` |
| **Detailed implementation specs & code patterns** | `future_task.md` |
| **Project 1 code** | `Clerk_LandingPage/` |
| **Project 2 code** | `algotrader_v5.1_free/` |
| **Project 3 code** | `algotrader_v5.1_paid/` |

---

## ⚠️ Critical Rules (Non-Negotiable)

1. **JWT verification is always server-side** — never trust frontend-decoded JWTs
2. **`user_type` is always read from Users_DB** — never from JWT claims alone
3. **Redirects are UX convenience, not security** — middleware is the gate
4. **Free_DB and Paid_DB credentials never co-exist** in any single project
5. **Cache is purged on upgrade** — stale `user_type` is a security hole
6. **Session is revoked on upgrade** — old JWT invalid instantly at Clerk level
7. **No hardcoded domains** — always use environment variables
