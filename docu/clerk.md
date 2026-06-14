# Clerk Authentication Architecture

This document outlines how Clerk is used across the OptionArchive multi-tiered platform. Authentication is the backbone of the platform, connecting multiple independent frontends and backends to provide a seamless Free vs. Pro user experience. Because 3 distinct projects are interconnected by this auth flow, **if auth breaks, nothing works.**

## 1. High-Level Authentication Flow

The platform utilizes a "Gatekeeper" pattern combined with dedicated Auth Backends for each tier.

1. **Entry & Login:** The user visits the Landing Page (`localhost:5173`) and logs in using the Clerk React SDK (`<SignInButton>`).
2. **Identity Sync:** In the background, Clerk fires webhooks (e.g., `user.created`) to the Webhook Backend (`localhost:3000`), which syncs the user's details and defaults them to `user_type = 'free'` in the PostgreSQL `Users_DB`.
3. **Gatekeeper Routing:** The Landing Page frontend requests a Clerk JWT and sends it to the API Gatekeeper (`localhost:3001/api/me`). The Gatekeeper verifies the JWT, looks up the `user_type` from the DB, and returns the appropriate redirect URL.
4. **App Access:** The user is redirected to either the Free App (`localhost:5174`) or Pro App (`localhost:5175`). 
5. **Tier Verification:** The Free/Pro Vue frontends initialize the Clerk Vue SDK. They send the JWT to their respective Auth Backend (`localhost:3002` or `localhost:3003`). The Auth Backend verifies the JWT and ensures the user's `user_type` matches the environment's `EXPECTED_USER_TYPE`.

---

## 2. Directory Structures & Critical Auth Files

Below is the layout of every file and folder across the 3 projects that is directly responsible for Authentication.

### 2.1 Project 1: Clerk_LandingPage (Entry & Sync)

```text
Clerk_LandingPage/
├── html_frontend/                  # React Landing Page (Port 5173)
│   ├── .env.dev                    # Needs VITE_CLERK_PUBLISHABLE_KEY
│   ├── .env.prod                   # Needs VITE_CLERK_PUBLISHABLE_KEY
│   └── src/
│       ├── main.jsx                # Wraps the app in <ClerkProvider>
│       └── AuthButton.jsx          # CRITICAL: <SignInButton>, fetches token via useAuth(), calls /api/me
│
├── Api_backend/                    # API Gatekeeper (Port 3001)
│   ├── .env                        # Needs CLERK_SECRET_KEY
│   ├── server.js                   # CRITICAL: Exposes /api/me to evaluate JWT and route user
│   └── services/
│       ├── cache.js                # In-memory TTL cache for user_type lookup
│       └── auth/                   # AUTH ADAPTER (See section 4)
│           ├── index.js            # Switches between Clerk and Supabase based on AUTH_PROVIDER
│           └── providers/
│               ├── clerk.js        # Clerk's verifyToken() implementation
│               └── supabase.js     # Supabase stub implementation
│
└── Webhook_backend/                # Webhook DB Sync (Port 3000)
    ├── .env                        # Needs CLERK_WEBHOOK_SECRET, CLERK_SECRET_KEY
    ├── server.js                   # CRITICAL: Exposes /clerk/webhook, uses Svix to verify payload, upserts to DB
    └── services/
        └── auth/                   # AUTH ADAPTER
            ├── index.js
            └── providers/
                ├── clerk.js        # Helper to manually fetch missing user data from Clerk API
                └── supabase.js
```

### 2.2 Project 2: algotrader_v5.1_free (Free Tier)

```text
algotrader_v5.1_free/
├── frontend/                       # Vue Free Charts App (Port 5174)
│   ├── .env.development            # Needs VITE_CLERK_PUBLISHABLE_KEY
│   ├── .env.production
│   └── src/
│       ├── main.js                 # Initializes clerkPlugin for Vue
│       ├── App.vue                 # CRITICAL CLIENT GUARD: Monitors userId, calls backend /api/whoami
│       └── components/
│           └── TopBar/
│               └── TheTopBar.vue   # Renders <UserButton /> for sign-out/profile config
│
└── Free_backend/                   # Express Auth Enforcement Layer (Port 3002)
    ├── .env                        # Needs CLERK_SECRET_KEY, EXPECTED_USER_TYPE=free, AUTH_PROVIDER=clerk
    ├── server.js                   # Exposes /api/whoami. Applies requireAuth middleware.
    ├── middleware/
    │   └── requireAuth.js          # CRITICAL SERVER GUARD: Cryptographically verifies JWT + checks user_type
    └── services/
        ├── cache.js                # TTL Cache
        └── auth/                   # AUTH ADAPTER
            ├── index.js            
            └── providers/
                ├── clerk.js        # Uses @clerk/backend verifyToken
                └── supabase.js     
```

### 2.3 Project 3: algotrader_v5.1_paid (Pro Tier)

*Note: The codebase structure here is **byte-for-byte identical** to the Free tier. The divergence happens entirely within `.env` settings.*

```text
algotrader_v5.1_paid/
├── frontend/                       # Vue Pro Charts App (Port 5175)
│   ├── .env.development            # Needs VITE_CLERK_PUBLISHABLE_KEY, VITE_TIER=paid
│   └── ... (same as free)
│
└── Pro_backend/                    # Express Auth Enforcement Layer (Port 3003)
    ├── .env                        # Needs CLERK_SECRET_KEY, EXPECTED_USER_TYPE=paid, AUTH_PROVIDER=clerk
    └── ... (same as free)
```

---

## 3. Environment Variables Breakdown

For the system to function correctly, Clerk keys must be synchronized exactly across the subprojects.

| Project & Component | `.env` Variable | Value Description |
| :--- | :--- | :--- |
| **All 3 Frontends** | `VITE_CLERK_PUBLISHABLE_KEY` | `pk_test_...` (Initializes SDKs, creates login UI) |
| **Api, Free, Pro Backends** | `CLERK_SECRET_KEY` | `sk_test_...` (Required to verify JWT tokens securely) |
| **Free / Pro Backends** | `EXPECTED_USER_TYPE` | `free` or `paid` (Tells the middleware what tier to enforce) |
| **All 4 Backends** | `AUTH_PROVIDER` | `clerk` (Determines which auth adapter to load) |
| **Webhook Backend** | `CLERK_WEBHOOK_SECRET` | `whsec_...` (Required by `Svix` to verify Clerk webhooks) |

---

## 4. Auth Adapter Pattern & Supabase Migration

To avoid vendor lock-in and prepare for scaling (e.g., when Monthly Active Users > 10,000), the backends implement an **Auth Adapter Pattern**. 

Instead of hardcoding Clerk calls in the route handlers, every backend uses `services/auth/index.js`. 

### How it works:
1. The adapter checks `process.env.AUTH_PROVIDER`.
2. If `AUTH_PROVIDER=clerk`, it loads `providers/clerk.js`.
3. If `AUTH_PROVIDER=supabase`, it loads `providers/supabase.js`.

### The Supabase Stub:
Currently, the `supabase.js` file contains a stub designed as a drop-in replacement. Once Supabase is fully configured, this file will be updated with real Supabase Auth code, and you simply flip the `.env` variable to migrate.

```javascript
// Example of the current Supabase Stub in services/auth/providers/supabase.js
exports.verifyToken = async (token) => {
  // Placeholder for future Supabase JWT verification
  // const { data: { user }, error } = await supabase.auth.getUser(token);
  console.log("Supabase Provider: verifyToken (Stub called)");
  
  return {
    uid: "supabase_uuid_placeholder",
    email: "test@example.com"
  };
};
```

---

## 5. Critical Points of Failure

Because auth bridges 3 projects, a failure in one node can bring down access to the others.

1. **Webhook Secret Mismatch:** If `CLERK_WEBHOOK_SECRET` is wrong, the Webhook Backend will reject events. Users will log in via the frontend but won't exist in `Users_DB`, causing `/api/me` to return a `404 User not found in database`.
2. **Secret Key Mismatch:** If the `CLERK_SECRET_KEY` in the Gatekeeper or Auth Backends is outdated, JWTs generated by the frontend will fail verification (`401 Unauthorized`).
3. **Database Connection:** The Gatekeeper, Free Backend, and Pro Backend all require Read access to `Users_DB` to fetch `user_type`. The Webhook Backend requires Read/Write access. If `Users_DB` goes down, no user can log in or access charts.
4. **CORS Misconfiguration:** If `ALLOWED_ORIGINS` in the backends don't match the frontend URLs (e.g., ports change from 5174 to 5176 because Vite couldn't secure the port), auth requests will be blocked by the browser.
