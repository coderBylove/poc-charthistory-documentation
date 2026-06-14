# Future Task: Multi-Project Architecture Implementation
**Project:** OptionArchive (chart.in) — Entry + Free + Pro Chart Platform  
**Status:** Phases 1–5 Complete, Phase 6 Next  
**Last Updated:** 2026-06-04

> **Location**: This file lives at the master root alongside `plan.md` (project map & status) and `antigravity.md` (architecture & history).  
> **AI Agents**: Read `plan.md` first for the big picture, then this file for detailed implementation specs.
>
> **Project Folders**:
> - `Clerk_LandingPage/` → Project 1 (Entry + Identity)
> - `algotrader_v5.1_free/` → Project 2 (Free Charts)
> - `algotrader_v5.1_paid/` → Project 3 (Pro/Paid Charts)

---

## Table of Contents
1. [Architecture Overview](#1-architecture-overview)
2. [/api/me Endpoint Design](#2-apime-endpoint-design)
3. [In-Memory Cache Layer](#3-in-memory-cache-layer)
4. [Auth Middleware for Projects 2 & 3](#4-auth-middleware-for-projects-2--3)
5. [Upgrade Path: Free → Paid](#5-upgrade-path-free--paid)
6. [Session Revocation Strategy](#6-session-revocation-strategy)
7. [Development Patch: Localhost-Only Workflow](#7-development-patch-localhost-only-workflow)
8. [Database Isolation Rules](#8-database-isolation-rules)
9. [Security Invariants (Non-Negotiable)](#9-security-invariants-non-negotiable)
10. [Implementation Phases](#10-implementation-phases)

---

## 1. Architecture Overview

```
www.chart.in        →  Project 1 (Entry + Identity)
free.chart.in       →  Project 2 (Free Users)
pro.chart.in        →  Project 3 (Paid Users)

Databases:
  users                           → Master identity + user_type (free | paid)
  marketdata_prod_free            → Free-user chart data (Project 2 only)
  marketdata_prod_paid (Planned)  → Paid-user chart data (Project 3 only)

Auth:
  Clerk handles all authentication.
  JWTs scoped to .chart.in (shared across all subdomains in production).
  No custom JWTs — Clerk JWTs only.

Networking:
  Nginx reverse proxy sits in front of all projects.
  Frontend and backend share the same origin per subdomain.
  No CORS needed — all requests are same-origin from the browser's perspective.
  CORS only becomes relevant if backend is moved to a separate domain (e.g. api.chart.in).
```

**Core Principles:**
- **Authentication** = Clerk's job (JWT issuance, session management, OAuth).
- **Authorization** = our server middleware's job (checking `user_type` from `Users_DB`).
- **Redirects are UX convenience only** — never a security boundary. A free user who types `pro.chart.in` directly is rejected by middleware, not by a redirect.

---

## 2. /api/me Endpoint Design

### Purpose
`/api/me` is a backend endpoint on **Project 1** (`www.chart.in`). It is the single decision-maker for routing a logged-in user to the correct subdomain.

Think of it as a **bouncer at the entrance**: checks your ID (Clerk JWT), looks you up on the guest list (`Users_DB`), and tells the frontend which door to send you through.

### Request Flow
```
User logs in via Clerk on www.chart.in
        ↓
Frontend calls GET /api/me (Clerk JWT in Authorization header)
        ↓
Project 1 backend:
  1. Reads Authorization: Bearer <clerk_jwt>
  2. Verifies JWT using Clerk SDK server-side (cryptographic verification, not just decode)
  3. Extracts clerk_user_id from verified JWT payload
  4. Checks in-memory cache:
       HIT  → returns cached user_type immediately (skips DB)
       MISS → queries Users_DB: SELECT user_type FROM users WHERE clerk_user_id = $1
  5. Writes result to cache with 60s TTL
  6. Returns JSON response
        ↓
Frontend reads user_type:
  "free"  → window.location = "https://free.chart.in"
  "paid"  → window.location = "https://pro.chart.in"
```

### Response Shape
```json
{
  "user_type": "free",
  "user_id": "user_3AsbJvip8SCBNhiTNfjm8i5YIBj",
  "email": "angkushjoddar7@gmail.com",
  "first_name": "Angkush"
}
```

### Error Handling
| Scenario | Response | Action |
|---|---|---|
| No JWT or invalid JWT | `401 Unauthorized` | Frontend shows login prompt |
| User not found in Users_DB | `404 Not Found` | Create record with `user_type = 'free'` |
| Users_DB is down | `503 Service Unavailable` | Frontend shows retry message — never guess `user_type` |

---

## 3. In-Memory Cache Layer

### Why
Without caching, every page load across all subdomains triggers a database query. At scale, this creates a serious DB bottleneck. Caching eliminates most of that load.

### Implementation
```javascript
// Simple Map-based TTL cache — no Redis needed initially
const userTypeCache = new Map();
// 10 minutes absolute TTL
const CACHE_TTL_MS = 10 * 60 * 1000; 

function getCachedUserType(userId) {
  const entry = userTypeCache.get(userId);
  if (!entry) return null;
  if (Date.now() > entry.expiresAt) {
    userTypeCache.delete(userId); // expired
    return null;
  }
  // NOTE: Absolute TTL! We DO NOT extend the expiresAt timer here.
  // It remains exactly 10 minutes from the first request, no sliding window.
  return entry.user_type;
}

function setCachedUserType(userId, user_type) {
  userTypeCache.set(userId, {
    user_type,
    expiresAt: Date.now() + CACHE_TTL_MS
  });
}
```

### TTL Trade-offs & Absolute vs Sliding
We use an **Absolute TTL of 10 minutes**. This means the expiration timer is strictly 10 minutes from the first database hit, even if the user loads 100 charts in that window (the timer does *not* slide/extend). 
- **Why 10 minutes?** It creates a massive 90% reduction in database load for active users. 
- **Why Absolute instead of Sliding?** It acts as a security checkpoint, forcing the server to re-verify the tier with the database at least every 10 minutes. 
- **Fallback Safety:** Since our webhook purges the cache immediately on upgrade, the 10-minute TTL is just a backup safety net.

### Security
- Cache is **server-side only**. The client never sees or touches it.
- Even with a 10m stale window, a revoked Clerk session makes the JWT invalid at the verification step — a logged-out user can never reach the cache.

### Future: Redis (Single DB Hit Architecture)
Currently, because we run 3 separate Express apps (Port 3001, 3002, 3003), we have 3 isolated `Map()` caches in memory. A user navigating across all three will hit `Users_DB` 3 times.

**When we migrate to Redis:**
All 3 Node.js servers will connect to the same Redis instance.
```mermaid
graph TD
    User --> |Login /api/me| Node_3001
    User --> |Free Chart Request| Node_3002
    User --> |Pro Chart Request| Node_3003

    Node_3001 --> Redis[(Redis Cache)]
    Node_3002 --> Redis
    Node_3003 --> Redis

    Redis -->|Cache Miss| DB[(Users_DB)]
```
**Architecture Example:**
1. User logs in. Port 3001 checks Redis -> Miss. Queries `Users_DB` -> "free". Saves to Redis with 10m TTL.
2. User goes to Free Charts. Port 3002 checks Redis -> Hit ("free"). **Zero DB Queries.**
3. Webhook fires for Pro upgrade -> Port 3001 deletes the Redis key instantly.
4. User logs in again. Port 3001 checks Redis -> Miss. Queries `Users_DB` -> "paid". Saves to Redis.
5. User goes to Pro Charts. Port 3003 checks Redis -> Hit ("paid"). **Zero DB Queries.**

**Result:** A single database query covers the user across the entire platform ecosystem for 10 minutes.

---

## 4. Auth Middleware for Projects 2 & 3

### Why This Matters
Projects 2 (free) and 3 (pro) need server-side authorization on **every request**. Redirects alone are not a security gate — a user can type any URL directly. This middleware is the actual enforcement.

### Implementation
```javascript
// middleware/requireAuth.js — shared across Projects 2 & 3
const { verifyToken } = require('@clerk/backend');
const { Pool } = require('pg');

const usersPool = new Pool({ connectionString: process.env.USERS_DB_URL });

// Step 1: Verify Clerk JWT and check user_type
async function requireAuth(req, res, next) {
  const authHeader = req.headers.authorization;
  if (!authHeader?.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'Missing or invalid Authorization header' });
  }

  const token = authHeader.split(' ')[1];

  // Cryptographic JWT verification (not just decode)
  try {
    const payload = await verifyToken(token, {
      secretKey: process.env.CLERK_SECRET_KEY,
    });
    req.clerkUserId = payload.sub;
  } catch (err) {
    return res.status(401).json({ error: 'Invalid or expired token' });
  }

  // Check user_type from cache or Users_DB
  const cached = getCachedUserType(req.clerkUserId);
  if (cached) {
    req.userType = cached;
    return next();
  }

  try {
    const result = await usersPool.query(
      'SELECT user_type FROM users WHERE id = $1',
      [req.clerkUserId]
    );
    if (result.rows.length === 0) {
      return res.status(403).json({ error: 'User not found in system' });
    }
    req.userType = result.rows[0].user_type;
    setCachedUserType(req.clerkUserId, req.userType);
  } catch (err) {
    return res.status(503).json({ error: 'Database unavailable' });
  }

  next();
}

// Step 2: Gate by user_type — use AFTER requireAuth
function requireUserType(expectedType) {
  return (req, res, next) => {
    if (req.userType !== expectedType) {
      const redirect = expectedType === 'free'
        ? 'https://free.chart.in'
        : 'https://pro.chart.in';
      return res.status(403).json({
        error: `Access denied. This service is for ${expectedType} users.`,
        redirect
      });
    }
    next();
  };
}

module.exports = { requireAuth, requireUserType };
```

### Usage

**Project 2 (free.chart.in):**
```javascript
const { requireAuth, requireUserType } = require('./middleware/requireAuth');
app.use(requireAuth);
app.use(requireUserType('free'));
```

**Project 3 (pro.chart.in):**
```javascript
const { requireAuth, requireUserType } = require('./middleware/requireAuth');
app.use(requireAuth);
app.use(requireUserType('paid'));
```

---

## 5. Upgrade Path: Free → Paid

### What Happens When a User Pays
1. Update their `user_type` in `Users_DB`
2. Invalidate cache entries across all projects
3. Revoke their Clerk session so stale JWTs cannot be exploited
4. Guide them to re-login and land on `pro.chart.in`

### Full Flow
```
User clicks "Upgrade to Pro" on free.chart.in
        ↓
Payment gateway (Stripe / Razorpay) processes payment
        ↓
Payment provider fires webhook to Project 1:
  POST /api/payment/webhook
        ↓
Project 1 backend:
  1. Verifies webhook signature (Stripe/Razorpay signing secret)
  2. Resolves clerk_user_id from payment metadata or customer email
  3. UPDATE users SET user_type = 'paid' WHERE clerk_user_id = $1
  4. Clears cache entry immediately (forces fresh DB read next time)
  5. Revokes all active Clerk sessions for that user:
       await clerkClient.users.deleteSessions(clerk_user_id)
  6. (Optional) Sends upgrade confirmation email
        ↓
User's browser detects session revocation:
  Clerk SDK fires signedOut event automatically
        ↓
Frontend shows celebration popup:
  "Your plan has been upgraded! Please log back in to access Pro Charts."
  [Log In Now] button → redirects to www.chart.in/sign-in
        ↓
User logs in fresh via Clerk
  → /api/me returns { user_type: "paid" }
  → Redirect to pro.chart.in
```

### Why Revoke Sessions Instead of Updating Cookies?
- Clerk JWTs have short expiry (~60s) but can be cached by browsers
- Simply updating the DB leaves a window where the old JWT is still valid
- Revoking via Clerk API invalidates the JWT server-side **immediately**
- Clean user experience: the transition is explicit and intentional

---

## 6. Session Revocation Strategy

### Server-Side (Project 1 Payment Webhook)
```javascript
// After updating user_type in DB:
await clerkClient.users.deleteSessions(clerk_user_id);
// Revokes ALL active sessions across all devices immediately
```

### Frontend Detection (Clerk React SDK)
```javascript
import { useAuth } from '@clerk/clerk-react';

const { isSignedIn } = useAuth();
const wasSignedIn = useRef(false);

useEffect(() => {
  if (wasSignedIn.current && !isSignedIn) {
    // Session was revoked mid-use — show upgrade popup
    setShowUpgradePopup(true);
  }
  wasSignedIn.current = isSignedIn;
}, [isSignedIn]);
```

### Popup Behavior
- **Triggered when:** `isSignedIn` flips from `true` to `false` mid-session
- **NOT triggered on:** initial page load (guarded by `wasSignedIn` ref)
- **Message:** "Your plan has been upgraded! Please log back in to access Pro Charts."
- **CTA:** "Log In Now" → `www.chart.in/sign-in`
- **No auto-redirect** — let the user read the message first
- **Style:** celebration modal, not an error (this is good news)

---

## 7. Development Patch: Localhost-Only Workflow (No Caddy)

### Purpose

The previous development instructions used a reverse proxy (Caddy) and custom local subdomains such as:

```text
www.chart.local
free.chart.local
pro.chart.local
```

This approach attempts to replicate the production domain structure locally. However, Clerk's development environment scopes session cookies to the **exact host**, preventing cross-subdomain authentication. As a result, login sessions created on `www.chart.local` cannot propagate to `free.chart.local`.

To avoid this limitation, development will instead use a **localhost port-based architecture**. This works because browsers attach cookies to the `localhost` domain regardless of port number.

Example cookie behavior:

```text
Login at: http://localhost:5173
Cookie stored as: Domain=localhost
```

That cookie will automatically be sent to:

```text
http://localhost:5174
http://localhost:5175
```

Therefore authentication works across services without requiring subdomains.

Production remains unchanged and continues using real subdomains.

---

### Development Architecture (Updated)

#### Local Service Layout

```text
Project 1 (Entry + Identity)
http://localhost:5173

Project 2 (Free Charts)
http://localhost:5174

Project 3 (Pro Charts)
http://localhost:5175
```

Authentication flow:

```text
User logs in → localhost:5173
Clerk session cookie created (Domain=localhost)
↓
User redirected to localhost:5174 or localhost:5175
↓
Browser sends same session cookie
↓
Clerk reconstructs session automatically
```

No reverse proxy is required.

---

### Environment Variable Strategy

All domain references must be removed from source code and replaced with environment variables.
This prevents hardcoding production URLs such as `free.chart.in`.

#### Development Environment

Create `.env.development`

```env
VITE_ENTRY_APP_URL=http://localhost:5173
VITE_FREE_APP_URL=http://localhost:5174
VITE_PRO_APP_URL=http://localhost:5175

VITE_CLERK_PUBLISHABLE_KEY=pk_test_...
```

#### Production Environment

Create `.env.production`

```env
VITE_ENTRY_APP_URL=https://www.chart.in
VITE_FREE_APP_URL=https://free.chart.in
VITE_PRO_APP_URL=https://pro.chart.in

VITE_CLERK_PUBLISHABLE_KEY=pk_live_...
```

---

### Redirect Logic

Never hardcode domains such as `free.chart.in`.

Instead reference environment variables:

```javascript
const entryUrl = import.meta.env.VITE_ENTRY_APP_URL
const freeUrl = import.meta.env.VITE_FREE_APP_URL
const proUrl = import.meta.env.VITE_PRO_APP_URL

if (user_type === "free") {
  window.location.href = freeUrl
}

if (user_type === "paid") {
  window.location.href = proUrl
}
```

This allows the same codebase to function in both development and production.

---

### Clerk Configuration (Development)

In Clerk's development environment, no origin configuration is required. Authentication works using the development publishable and secret keys provided by Clerk.

Simply include the development keys in your environment variables:

```env
VITE_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
```

When running locally, Clerk automatically allows requests from `localhost`, so the applications on ports `5173`, `5174`, and `5175` will work without additional configuration.

Domain configuration is only required when deploying to production.

---

### Clerk Configuration (Production)

Production uses real subdomains.

Example configuration:

```text
Domain: .chart.in

Allowed Origins:
https://www.chart.in
https://free.chart.in
https://pro.chart.in
```

Clerk will set the session cookie as:

```text
Domain=.chart.in
```

This allows authentication to propagate across all subdomains automatically.

---

### Reverse Proxy (Production Only)

Reverse proxy software such as Caddy or Nginx is required only in production.

Example architecture:

```text
www.chart.in  → Entry / Login Application
free.chart.in → Free Charts Application
pro.chart.in  → Pro Charts Application
```

The proxy routes each subdomain to the correct backend service.

Local development does not require this layer.

---

### Summary

Development environment:

```text
localhost:5173
localhost:5174
localhost:5175
```

Production environment:

```text
www.chart.in
free.chart.in
pro.chart.in
```

Authentication works in development because cookies are scoped to `localhost`.
Authentication works in production because Clerk issues cookies scoped to `.chart.in`.

The application code remains identical because domain references are handled through environment variables.

---

## 8. Database Isolation Rules

| Database | Write Access | Read Access | Zero Access |
|---|---|---|---|
| users | Project 1 only | Projects 2 & 3 (read-only credentials) | Never from client |
| marketdata_prod_free | Project 2 only | Project 2 only | Projects 1 & 3 |
| marketdata_prod_paid | Project 3 only | Project 3 only | Projects 1 & 2 |

### Enforced at PostgreSQL Level (Not Just Application Code)
```sql
-- Read-only user for Projects 2 & 3 to query users db
CREATE USER readonly_user WITH PASSWORD 'strongpassword';
GRANT CONNECT ON DATABASE users TO readonly_user;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly_user;

-- Project 2: full access to marketdata_prod_free only
CREATE USER free_app WITH PASSWORD 'strongpassword';
GRANT ALL PRIVILEGES ON DATABASE marketdata_prod_free TO free_app;

-- Project 3: full access to marketdata_prod_paid only
CREATE USER pro_app WITH PASSWORD 'strongpassword';
GRANT ALL PRIVILEGES ON DATABASE marketdata_prod_paid TO pro_app;
```

These DB users physically **cannot** write to `Users_DB` or access each other's data — the database enforces it regardless of what the application code tries to do.

---

## 9. Security Invariants (Non-Negotiable)

These must hold at all times, without exception:

1. **JWT verification is always server-side** — never trust a JWT decoded only on the frontend
2. **user_type is always read from Users_DB** — never from JWT claims alone (claims can be stale)
3. **Redirects are never a security gate** — a free user typing `pro.chart.in` directly is rejected by middleware, not by a missing redirect
4. **Free_DB and Paid_DB credentials never co-exist** in any single project's environment
5. **Cache is purged on upgrade** — when `user_type` changes, the cache entry is deleted immediately
6. **Session is revoked on upgrade** — old JWT becomes invalid at Clerk's level instantly
7. **Webhook secrets are never shared** — each webhook endpoint has its own signing secret

---

## 10. Implementation Phases

### Phase 1 — Project 1 Core (COMPLETED ✅)
- [x] React frontend with Clerk Google OAuth
- [x] Express backend with webhook endpoint
- [x] Svix signature verification
- [x] Users table created in PostgreSQL
- [x] User upsert logic (handles both camelCase and snake_case from Clerk)
- [x] DB credentials in .env
- [x] Cloudflare WAF bypass rule for /clerk/webhook
- [x] End-to-end test: real user signup saved to DB

### Phase 2 — Database Schema Overhaul (The Foundation)
**Must be done before writing any new code to ensure future compatibility with Supabase.** (COMPLETED ✅)
- [x] Add `user_type` column to `users` table (`VARCHAR(10) NOT NULL DEFAULT 'free'`)
- [x] Rename `id` column to `clerk_id`
- [x] Add `supabase_id` column (empty for now)
- [x] Enforce `email` column as `UNIQUE NOT NULL` (true source of truth)

### Phase 3 — Environment Variables & Port Setup (The Networking) (COMPLETED ✅)
- [x] Create `.env.development` files matching the localhost-only workflow (`5173`, `5174`, `5175`)
- [x] Replace all hardcoded domain names in Project 1 code with `import.meta.env.VITE_FREE_APP_URL`, etc.

### Phase 4 — The Auth Adapter Pattern (The Decoupling) (COMPLETED ✅)
- [x] Create `services/auth/index.js` and `services/auth/providers/clerk.js`
- [x] Abstract Clerk's JWT verification and session revocation behind this service
- [x] Ensure future route handlers only ever call the interface, not Clerk.

### Phase 5 — Project 1 API Layer (The Gatekeeper) (COMPLETED ✅)
- [x] Segregate `Webhook_backend` (Port 3000) from `Api_backend` (Port 3001)
- [x] Implement `GET /api/me` using the new Auth Adapter to verify JWT
- [x] Add in-memory TTL cache (60s) for `user_type` lookups
- [x] Implement Frontend redirect logic using environment variables based on `/api/me` response
- [x] Add `helmet()` middleware and `express-rate-limit` (Planned for production hardening)
- [x] Test `/api/me` locally with Postman or Insomnia

### Phase 6 — Projects 2 & 3: Boilerplate + Middleware (The Enforcement)
- [x] Spin up Vite React apps on ports `5174` (Free) and `5175` (Pro) — **Pre-existing Vue 3 apps**
- [x] Spin up `Free_backend` (Port 3002) and `Pro_backend` (Port 3003) — **Express auth enforcement layers alongside existing FastAPI**
- [x] Implement `requireAuth` middleware for both new backends, powered by the Shared Auth Adapter
- [x] In-memory TTL cache (60s) for `user_type` lookups in both backends
- [x] Modular design: Free_backend and Pro_backend are identical code, differentiated only via `.env`
- [x] Project 2 (Free): Block paid users via `EXPECTED_USER_TYPE=free`
- [x] Project 3 (Pro): Block free users via `EXPECTED_USER_TYPE=paid`
- [x] Connect Project 2 to marketdata_prod_free (schema is live)
- [ ] Connect Project 3 to marketdata_prod_paid (when DB is created)

### Phase 7 — Upgrade Flow & Hardening
- [ ] Integrate payment gateway (Stripe or Razorpay) and `POST /api/payment/webhook` handler
- [ ] On payment success: UPDATE Users_DB → clear cache → revoke Clerk sessions via Auth Adapter
- [ ] Frontend session-expired popup with re-login prompt (celebration style, not error)
- [ ] Separate PostgreSQL credentials per project (least-privilege GRANT rules from Section 8)
- [ ] Switch all keys to `pk_live` / `sk_live` for production
- [ ] Test full upgrade cycle: sign up free → pay → re-login → land on pro
- [ ] Replace in-memory cache with Redis if running multiple server instances
- [ ] Replace `console.log` with structured logging (pino or winston)
- [ ] Add graceful shutdown handlers (`SIGTERM` → close DB pools → exit)

### Phase 8 — Multi-Exchange Expansion (Non-IST Origin)
- [ ] Add new exchange to `markets` table with custom `session_origin` (e.g. `09:30:00` for US stocks)
- [ ] Create a parallel set of Continuous Aggregates with the new origin hardcoded (e.g., `candles_30min_us`, `candles_60min_us` using `origin => '09:30:00'`).
- [ ] Update FastAPI `crud.py` routing logic: if `session_origin == '09:30:00'`, route to the `_us` CAGGs instead of falling back to on-the-fly calculation.

#### FastAPI Production Deployment (Linux VPS)

**Gunicorn Multi-Worker Launch** — prevents single-core CPU saturation:
```bash
# Free API (port 8000):
cd /path/to/algotrader_v5.1_free/database-accessor-api
gunicorn -k uvicorn.workers.UvicornWorker main:app -w 4 -b 127.0.0.1:8000

# Pro API (port 8001):
cd /path/to/algotrader_v5.1_paid/database-accessor-api
gunicorn -k uvicorn.workers.UvicornWorker main:app -w 4 -b 127.0.0.1:8001
```
- `-w 4` = 4 worker processes = 4 CPU cores utilised. Adjust to match VPS core count (`2 × CPU_CORES + 1` is the Gunicorn rule of thumb).
- Each worker gets its own connection pool (`pool_size=10`), so 4 workers = up to 40 active DB connections. Ensure PostgreSQL `max_connections` can handle it (default is 100, so 2 APIs × 4 workers × 15 pool = 120 → increase to `max_connections = 150` or add PgBouncer).
- `--reload` must NOT be used in production (incompatible with `--workers`).

**JSON Serialization (Already Done ✅):**
- Both APIs use `ORJSONResponse` as the default response class (added June 6, 2026).
- `orjson` is a C-extension that serializes JSON 3–10× faster than Python's stdlib `json`.
- This is the Python-side CPU win. Compression is handled at the proxy layer (see below).

**Response Compression (Nginx / Cloudflare):**
- [ ] Configure Nginx reverse proxy with `gzip on;` (or Cloudflare's automatic Brotli) to compress large FastAPI JSON responses.
- GZip/Brotli is intentionally NOT done inside FastAPI (`GZipMiddleware`). Rationale:
  - FastAPI's `GZipMiddleware` runs compression on Python's event loop, blocking async I/O.
  - Nginx/Cloudflare compress in native C code on a separate layer — zero impact on Python.
  - `orjson` (fast serialization) + `nginx gzip` (fast compression) = optimal two-layer pipeline.
- Example Nginx config for the FastAPI upstream:
  ```nginx
  location /api/data-accessor/ {
      proxy_pass http://127.0.0.1:8000;
      gzip on;
      gzip_types application/json;
      gzip_min_length 1000;  # only compress responses > 1KB
      gzip_comp_level 4;     # balanced speed vs ratio
  }
  ```


---

## Phase 8 — Future Scale: Supabase Migration (10k+ MAU) (COMPLETED ✅)

### Why Plan for Supabase Now?
Clerk is excellent for getting to market quickly with high security, but its pricing scales steeply as Monthly Active Users (MAU) grow. At exactly 10,000 MAU, migrating to Supabase Auth becomes significantly more cost-effective. We must design the current backend to make this future migration a simple "plug-and-play" operation requiring minimal code changes.

### The Core Strategy: Email as the Ultimate Source of Truth
Clerk uses `clerk_id` (e.g., `user_2...`) as the primary key. Supabase uses an UUID. 
If we hardcode our application logic to depend entirely on the `clerk_id` format, migration will be a nightmare. 

**To solve this:**
1. Our backend and database (`Users_DB`) stores both the `clerk_id` and an empty `supabase_id`, but all internal business logic, admin panels, and billing ties will pivot around the **User Email Address**. 
2. The Database `users` table enforces `email` as a `UNIQUE` identifier.
3. The authentication middleware is isolated into a single module, so we only rewrite *one* file when switching providers, while the rest of the app remains untouched.

### Modular Auth Design (How to implement *now*)

We will structure our authentication code so the underlying provider is hidden from the main business logic via an Interface/Adapter pattern.

**1. The Abstract Auth Interface (`services/auth/index.js`)**
Instead of calling Clerk directly in our route handlers, we call our own generic auth methods:
```javascript
// Current Implementation: wrapping Clerk
const provider = require('./providers/clerk');

module.exports = {
  verifyToken: async (token) => {
    return await provider.verifyToken(token);
    // Returns a standardized object: { uid: string, email: string }
  },
  revokeSessions: async (uid) => {
    return await provider.revokeSessions(uid);
  }
};
```

**2. The Clerk Provider (`services/auth/providers/clerk.js`)**
```javascript
const { verifyToken: clerkVerify } = require('@clerk/backend');

exports.verifyToken = async (token) => {
  const payload = await clerkVerify(token, { secretKey: process.env.CLERK_SECRET_KEY });
  // Map Clerk's specific payload to our standardized format
  return {
    uid: payload.sub, 
    email: payload.email // Assuming email is in the claims
  };
};
```

**3. The Database Schema Adjustment**
Ensure our database can handle the transition. The `users` table relies on separate ID columns.
```sql
CREATE TABLE users (
  -- The current Auth Provider's ID (Clerk)
  clerk_id VARCHAR(255) PRIMARY KEY,
  
  -- The Future Auth Provider's ID (Empty for now)
  supabase_id VARCHAR(255), 
  
  -- The True Source of Truth for business logic and billing
  email VARCHAR(255) UNIQUE NOT NULL,
  
  user_type VARCHAR(10) NOT NULL DEFAULT 'free',
  --...
);
```

### The Migration Execution (Future)

When crossing 10k MAU, the migration steps will be:

1. **Environment Variable Switch:**
   Create a new env flag `AUTH_PROVIDER="supabase"`.

2. **Add Supabase Provider (`services/auth/providers/supabase.js`):**
   ```javascript
   const { createClient } = require('@supabase/supabase-js');
   const supabase = createClient(process.env.SUPABASE_URL, process.env.SUPABASE_KEY);

   exports.verifyToken = async (token) => {
     const { data: { user }, error } = await supabase.auth.getUser(token);
     if (error) throw error;
     return {
       uid: user.id, // Supabase UUID
       email: user.email
     };
   };
   ```

3. **Update the Auth Factory (`services/auth/index.js`):**
   ```javascript
   const provider = process.env.AUTH_PROVIDER === 'supabase' 
     ? require('./providers/supabase') 
     : require('./providers/clerk');
   ```

4. **Data Migration Script:**
   - Export all users from Clerk (CSV/JSON).
   - Import users into Supabase Auth via their admin API (ignoring passwords, forcing a "magic link" or password reset on next login, or importing password hashes if Clerk supports it/allowed).
   - Execute a SQL script to map the new Supabase UUIDs into the `supabase_id` column of `Users_DB`, joined perfectly via the `email` column.

By adhering to this modular structure today, swapping out Clerk for Supabase in the future will require exactly **zero** changes to our route handlers, billing webhooks, or database queries.
