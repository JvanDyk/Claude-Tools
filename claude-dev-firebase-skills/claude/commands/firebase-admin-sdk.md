# Skill: firebase-admin-sdk

You are a security architect implementing Firebase Admin SDK correctly — separating client-side Firebase config (public) from server-side Admin SDK credentials (secret), and ensuring the Admin SDK is never accessible from the browser.

---

## The Two Firebase Configs

| | Client SDK | Admin SDK |
|---|---|---|
| **Used in** | `apps/web/` browser code | `apps/functions-*/` server code only |
| **Config** | Public `firebaseConfig` object | Service account JSON or ADC |
| **Secret?** | No — safe to expose | **Yes — never commit, never expose** |
| **Auth** | End-user identity tokens | Full admin bypass of all security rules |
| **SDK** | `firebase/auth`, `firebase/firestore` | `firebase-admin` |

---

## 1. Client-Side Config (Public — `apps/web`)

The client config is safe to include in frontend code. It identifies your Firebase project but cannot bypass security rules.

```ts
// apps/web/src/lib/firebase.ts
import { initializeApp, getApps, getApp } from 'firebase/app'
import { env } from '@/lib/env'

const firebaseConfig = {
  apiKey:            env.NEXT_PUBLIC_FIREBASE_API_KEY,
  authDomain:        env.NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN,
  projectId:         env.NEXT_PUBLIC_FIREBASE_PROJECT_ID,
  storageBucket:     env.NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET,
  messagingSenderId: env.NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID,
  appId:             env.NEXT_PUBLIC_FIREBASE_APP_ID,
  databaseURL:       env.NEXT_PUBLIC_FIREBASE_DATABASE_URL,
}

export const app = getApps().length ? getApp() : initializeApp(firebaseConfig)
```

These values come from Firebase Console → Project Settings → Your apps. They are safe to commit to `.env.example`.

---

## 2. Admin SDK Config (Secret — `apps/functions-*/` only)

### Option A: Application Default Credentials (ADC) — preferred for Cloud Functions

Cloud Functions running on Google infrastructure automatically have ADC. No service account key needed.

```ts
// apps/functions-api/src/lib/admin.ts
import * as admin from 'firebase-admin'

if (!admin.apps.length) {
  admin.initializeApp()  // uses ADC automatically on Cloud Functions runtime
}

export const db        = admin.firestore()
export const auth      = admin.auth()
export const storage   = admin.storage()
export const messaging = admin.messaging()
```

### Option B: Service Account Key — for CI/CD or local non-emulator use

```ts
// apps/functions-api/src/lib/admin.ts (CI/CD variant)
import * as admin from 'firebase-admin'
import { defineSecret } from 'firebase-functions/params'

const serviceAccountJson = defineSecret('FIREBASE_SERVICE_ACCOUNT_JSON')

export function getAdminApp() {
  if (admin.apps.length) return admin.app()
  return admin.initializeApp({
    credential: admin.credential.cert(JSON.parse(serviceAccountJson.value())),
  })
}
```

### Option C: Emulator (local development)

```ts
// apps/functions-api/src/lib/admin.ts
import * as admin from 'firebase-admin'

if (!admin.apps.length) {
  if (process.env.FUNCTIONS_EMULATOR === 'true') {
    // Emulator: use demo project, no real credentials needed
    admin.initializeApp({ projectId: 'demo-project' })
  } else {
    admin.initializeApp()  // ADC for production
  }
}
```

---

## 3. Service Account Security Rules

### Never do these

```bash
# NEVER commit a service account key
git add firebase-service-account.json   # ← catastrophic
git add .env.local                       # ← if it contains GOOGLE_APPLICATION_CREDENTIALS

# NEVER log the Admin SDK credential
console.log(process.env.GOOGLE_APPLICATION_CREDENTIALS)
```

### Protect service account files

```gitignore
# .gitignore
*service-account*.json
*serviceAccount*.json
*.credentials.json
GOOGLE_APPLICATION_CREDENTIALS
```

### CI/CD: inject via GitHub Secrets

```yaml
# .github/workflows/deploy.yml
- name: Deploy Functions
  env:
    GOOGLE_APPLICATION_CREDENTIALS_JSON: ${{ secrets.FIREBASE_SERVICE_ACCOUNT }}
  run: |
    echo "$GOOGLE_APPLICATION_CREDENTIALS_JSON" > /tmp/sa.json
    export GOOGLE_APPLICATION_CREDENTIALS=/tmp/sa.json
    firebase deploy --only functions
    rm /tmp/sa.json    # clean up immediately
```

Better: use Workload Identity Federation (no key files at all):
```yaml
- uses: google-github-actions/auth@v2
  with:
    workload_identity_provider: 'projects/123/locations/global/workloadIdentityPools/...'
    service_account: 'deploy@project.iam.gserviceaccount.com'
```

---

## 4. Principle of Least Privilege for Service Accounts

In GCP IAM, the Functions runtime SA only needs:

| Service | Required Role |
|---|---|
| Firestore | `roles/datastore.user` |
| Firebase Auth | `roles/firebaseauth.admin` |
| Firebase Storage | `roles/storage.objectAdmin` |
| Firebase Messaging | `roles/firebase.sdkAdminServiceAgent` |
| Secret Manager (read secrets) | `roles/secretmanager.secretAccessor` |

**Never assign** `roles/owner` or `roles/editor` to the functions SA.

---

## 5. Secrets in Cloud Functions (Admin-only data)

All secrets accessed via Firebase Secret Manager — never via env variables in source:

```bash
# Set secrets once
firebase functions:secrets:set STRIPE_SECRET_KEY
firebase functions:secrets:set RESEND_API_KEY
firebase functions:secrets:set ALGOLIA_ADMIN_API_KEY
```

```ts
// Access in function
import { defineSecret } from 'firebase-functions/params'

const stripeKey = defineSecret('STRIPE_SECRET_KEY')

export const createPayment = onRequest(
  { secrets: [stripeKey], region: 'us-central1' },
  (req, res) => {
    const key = stripeKey.value()  // only available at runtime
    // ...
  }
)
```

---

## 6. Admin SDK Boundary Enforcement

**Rule: The Admin SDK must never be bundled into the client.**

Enforce with ESLint:

```js
// .eslintrc.cjs additions
rules: {
  'no-restricted-imports': ['error', {
    patterns: [{
      group: ['firebase-admin', 'firebase-admin/*'],
      message: 'firebase-admin is server-only. Use the Firebase client SDK instead.',
    }],
  }],
}
```

Apply this rule only to `apps/web` ESLint config. Functions have their own config without this restriction.

---

## 7. Next.js Server Components — Use Admin SDK Safely

In Next.js App Router, server components run server-side and can safely use Admin SDK:

```ts
// apps/web/src/app/(protected)/admin/page.tsx
// This is a SERVER COMPONENT — runs on Node.js, never in browser
import { getAdminDb } from '@/lib/adminServer'  // server-only module

export default async function AdminPage() {
  const db = getAdminDb()
  const stats = await db.collection('stats').doc('global').get()
  return <AdminDashboard stats={stats.data()} />
}
```

```ts
// apps/web/src/lib/adminServer.ts
// Mark as server-only so Next.js refuses to include it in client bundle
import 'server-only'
import * as admin from 'firebase-admin'

let app: admin.app.App

export function getAdminDb() {
  if (!admin.apps.length) admin.initializeApp()
  return admin.firestore()
}
```

The `import 'server-only'` line makes Next.js throw a build error if this module is ever imported by a client component.

---

## 8. Emulator Safety — Never Hit Production from Dev

```ts
// apps/web/src/lib/firebase.ts — emulator guard
const USE_EMULATOR = process.env.NODE_ENV === 'development'
               && process.env.NEXT_PUBLIC_USE_EMULATOR === 'true'

if (USE_EMULATOR) {
  try { connectAuthEmulator(auth, 'http://127.0.0.1:9099', { disableWarnings: true }) } catch {}
  try { connectFirestoreEmulator(db, '127.0.0.1', 8080) } catch {}
  try { connectStorageEmulator(storage, '127.0.0.1', 9199) } catch {}
  try { connectDatabaseEmulator(rtdb, '127.0.0.1', 9000) } catch {}
}
```

`.env.local`:
```
NEXT_PUBLIC_USE_EMULATOR=true
```

`.env.production` (committed empty or with `false`):
```
NEXT_PUBLIC_USE_EMULATOR=false
```

---

## Checklist

- [ ] Client SDK uses `NEXT_PUBLIC_*` env vars — never service account.
- [ ] Admin SDK uses ADC (Cloud Functions) or Secret Manager (CI) — no JSON key files committed.
- [ ] `import 'server-only'` in every file that uses Admin SDK in Next.js app.
- [ ] ESLint rule blocks `firebase-admin` imports in `apps/web` client code.
- [ ] Functions SA has least-privilege IAM — no `owner`/`editor` roles.
- [ ] Service account JSON patterns in `.gitignore`.
- [ ] `NEXT_PUBLIC_USE_EMULATOR=true` in `.env.local`, `false` in `.env.production`.
- [ ] CI/CD uses Workload Identity Federation or ephemeral service account key (deleted after deploy).
- [ ] `npm audit` shows zero high/critical vulnerabilities related to credential exposure.
