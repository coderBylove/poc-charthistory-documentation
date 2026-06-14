# 🚀 Supabase Migration Guide

**Project:** OptionArchive (chart.in)
**Trigger:** Expected execution when reaching 10,000 MAU to optimize auth vendor costs.

This document outlines the exact code changes required across all 9 services to switch the authentication provider from Clerk to Supabase. Because the application was built using the **Auth Adapter Pattern**, backend business logic changes are virtually zero.

---

## 🏗️ 1. Backend Changes (Express)

When we say "the backend is ready," we mean **Project 2 (Algotrader Free Backend)**, **Project 3 (Algotrader Paid Backend)**, and **Project 1's API (`Clerk_LandingPage/Api_backend`)**. Their business logic requires virtually zero changes because they leverage the abstract Auth Adapter (`services/auth/index.js` or equivalent). 

This means:
1. **API Backends:** The Auth Middleware (`requireAuth.js`) in Project 1, 2, and 3 doesn't need to change its overall flow; it simply relies on the updated auth adapter (Step 1.2 and 1.3) to verify Supabase tokens instead of Clerk tokens.
2. **Webhook Backend:** Project 1's standalone Webhook service (`Clerk_LandingPage/Webhook_backend`) *does* require changes to handle Supabase's payload instead of Clerk's (see Step 1.4).

### Step 1.1: Environment Variables
Create the new Supabase credentials in `.env` for **Project 2, Project 3, and Project 1's `Api_backend` & `Webhook_backend`**:
```env
# Remove Clerk keys
# CLERK_SECRET_KEY=sk_...
# CLERK_PUBLISHABLE_KEY=pk_...

# Add Supabase keys
AUTH_PROVIDER=supabase
SUPABASE_URL=https://your-project-ref.supabase.co
SUPABASE_SERVICE_ROLE_KEY=ey...
```

### Step 1.2: Add Supabase to Auth Adapter
Modify `services/auth/providers/supabase.js` (this file may need to be created if not fully fleshed out during Phase 8):
```javascript
const { createClient } = require('@supabase/supabase-js');
const supabase = createClient(process.env.SUPABASE_URL, process.env.SUPABASE_SERVICE_ROLE_KEY);

exports.verifyToken = async (token) => {
  const { data: { user }, error } = await supabase.auth.getUser(token);
  if (error) throw error;
  return {
    uid: user.id, // Supabase UUID
    email: user.email
  };
};

exports.revokeSessions = async (uid) => {
  // Update user's session metadata to force token invalidation
  await supabase.auth.admin.updateUserById(uid, {
    user_metadata: { force_reauthenticate: Date.now() }
  });
};
```

### Step 1.3: Update DB Lookup Query
In `middleware/requireAuth.js`, the query currently looks up by `clerk_id`:
```javascript
// Change this:
// const result = await usersPool.query('SELECT user_type FROM users WHERE clerk_id = $1', [req.uid]);

// To this:
const result = await usersPool.query('SELECT user_type FROM users WHERE supabase_id = $1', [req.uid]);
```

*(Note: Data must be migrated first using Supabase Admin API so `supabase_id` is populated in `Users_DB` matching the emails).*

### Step 1.4: Update Webhook Backend (User Sync)
Currently, **Project 1** contains a dedicated `Webhook_backend`. This service runs a Clerk Webhook endpoint that listens for events like `user.created` to insert users into `Users_DB`. To migrate this:
1. Configure a **Supabase Database Webhook** or Auth Trigger on the Supabase `auth.users` table explicitly for insert/update events.
2. Modify the **`Clerk_LandingPage/Webhook_backend`** codebase to accept the Supabase webhook payload instead of Clerk's payload. Extract the `user.id` and `user.email` from the Supabase payload to execute your existing `Users_DB` insert/update logic.

---

## 🎨 2. Frontend Changes (Vue 3 & React 19)

Unlike the backend, the frontend relies heavily on Clerk's pre-built UI components (`<UserButton />`, `useAuth()`). Supabase does not provide drop-in Vue/React UI components of the same caliber out-of-the-box, so we must replace them with Supabase JS logic.

### Step 2.1: Uninstall Clerk, Install Supabase
In Project 1 (`Clerk_LandingPage/html_frontend`), Project 2 (`algotrader_v5.1_free/frontend`), and Project 3 (`algotrader_v5.1_paid/frontend`):
```bash
npm uninstall @clerk/vue @clerk/clerk-react
npm install @supabase/supabase-js
```

### Step 2.2: Remove Clerk Provider
Remove `<ClerkProvider>` from `Project 1/main.jsx` and `app.use(clerkPlugin)` from `Project 2 & 3/main.js`. 

Replace with a singleton Supabase client:
```javascript
// src/supabaseClient.js
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL
const supabaseAnonKey = import.meta.env.VITE_SUPABASE_ANON_KEY

export const supabase = createClient(supabaseUrl, supabaseAnonKey)
```

### Step 2.3: Replace Frontend Auth Hooks
In `App.vue` (Projects 2 & 3) and `App.jsx` (Project 1), the logic `const { isLoaded, userId, getToken } = useAuth()` must be replaced with Supabase session streaming:

```javascript
import { supabase } from '@/supabaseClient';
import { ref, watchEffect } from 'vue';

export default {
  setup() {
    const isLoaded = ref(false);
    const userId = ref(null);
    const token = ref(null);

    // Listen to Supabase auth changes automatically
    supabase.auth.onAuthStateChange((event, session) => {
      isLoaded.value = true;
      if (session) {
        userId.value = session.user.id;
        token.value = session.access_token;
      } else {
        userId.value = null;
        token.value = null;
      }
    });

    // ... replace getToken.value() fetch calls with simply using token.value
  }
}
```

### Step 2.4: Rebuild UI Components
The `<UserButton />` we injected into the Chart TopBar does not exist in Supabase. You must build a custom Avatar component that opens a dropdown.

**New custom component blueprint:**
1. Fetch avatar URL: `supabase.auth.getUser()`
2. Render generic circular button with `<img>` tag
3. Dropdown Menu:
   - "Manage Account" (Routes to a custom settings page you must build)
   - "Sign Out" → `await supabase.auth.signOut(); window.location.href = '/'`

---

## 🚀 3. Migration Roadmap Summary

1. **Auth Interface:** Ensure `services/auth/index.js` is fully respected across all routes.
2. **Data Migration Script:** Write a bash/Node script to export `[email, clerk_id]` from Clerk, importing to Supabase Auth API, and saving the returned Supabase UUID into `Users_DB.supabase_id`.
3. **Frontend Rewrite:** Swap `@clerk/*` with `@supabase/supabase-js`. Rebuild the UserButton and SignIn modal natively.
4. **Deploy:** Perform a 15-minute maintenance window. Run data sync. Push code. Switch env vars.
