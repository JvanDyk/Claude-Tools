# Skill: firebase-security

You are a security engineer hardening a Firebase-based web application: rules, IAM, secret management, middleware, and attack-surface reduction.

---

## 1. Firebase Security Rules Principles

### Deny by default
```javascript
// firestore.rules — always start with deny all, then grant
match /{document=**} {
  allow read, write: if false;  // default deny
}
```

### Validate incoming data (never trust client)
```javascript
match /tenants/{tenantId}/posts/{postId} {
  allow create: if isSignedIn()
    && hasTenant(tenantId)
    && request.resource.data.keys().hasAll(['title', 'body', 'createdBy'])
    && request.resource.data.title is string
    && request.resource.data.title.size() <= 200
    && request.resource.data.body.size() <= 10000
    && request.resource.data.createdBy == request.auth.uid;

  allow update: if isSignedIn()
    && hasTenant(tenantId)
    && isOwner(resource.data.createdBy)
    && !request.resource.data.diff(resource.data).affectedKeys().hasAny(['createdBy', 'createdAt']);
}
```

### Rate-limit writes using timestamps
```javascript
allow create: if isSignedIn()
  && request.time > resource.data.lastWriteAt + duration.value(1, 's');
```

---

## 2. IAM Roles (GCP)

In Firebase Console → IAM, assign least-privilege:

| Service account | Role |
|---|---|
| Cloud Functions runtime | `roles/datastore.user`, `roles/firebase.sdkAdminServiceAgent` |
| CI/CD deploy SA | `roles/firebase.admin` |
| Client (end-users) | No IAM roles — controlled by Security Rules only |

**Never** use `roles/owner` or `roles/editor` for functions or CI.

---

## 3. Secret Management

```bash
# Set secrets for Cloud Functions v2
firebase functions:secrets:set STRIPE_SECRET_KEY
firebase functions:secrets:set SENDGRID_API_KEY
```

Access in function:
```ts
// functions/src/index.ts
import { defineSecret } from 'firebase-functions/params'

const stripeKey = defineSecret('STRIPE_SECRET_KEY')

export const createPayment = onRequest(
  { secrets: [stripeKey] },
  async (req, res) => {
    const key = stripeKey.value()
    // use key
  }
)
```

**Never** hardcode secrets in source or `.env` files committed to git.

---

## 4. Content Security Policy (Next.js)

```ts
// next.config.ts
const cspHeader = [
  "default-src 'self'",
  "script-src 'self' 'nonce-{NONCE}' https://apis.google.com https://www.gstatic.com",
  "style-src 'self' 'unsafe-inline' https://fonts.googleapis.com",
  "font-src 'self' https://fonts.gstatic.com",
  "img-src 'self' data: https://firebasestorage.googleapis.com",
  "connect-src 'self' https://*.googleapis.com wss://*.firebaseio.com https://identitytoolkit.googleapis.com",
  "frame-src https://project-id.firebaseapp.com",
  "object-src 'none'",
  "base-uri 'self'",
  "form-action 'self'",
].join('; ')

const config = {
  headers: async () => [
    {
      source: '/(.*)',
      headers: [
        { key: 'Content-Security-Policy',      value: cspHeader },
        { key: 'X-Frame-Options',              value: 'DENY' },
        { key: 'X-Content-Type-Options',       value: 'nosniff' },
        { key: 'Referrer-Policy',              value: 'strict-origin-when-cross-origin' },
        { key: 'Permissions-Policy',           value: 'camera=(), microphone=(), geolocation=()' },
        { key: 'Strict-Transport-Security',    value: 'max-age=63072000; includeSubDomains; preload' },
      ],
    },
  ],
}
```

---

## 5. Firebase App Check

```ts
// src/lib/firebase.ts
import { initializeAppCheck, ReCaptchaV3Provider } from 'firebase/app-check'

if (typeof window !== 'undefined') {
  initializeAppCheck(app, {
    provider: new ReCaptchaV3Provider(env.NEXT_PUBLIC_RECAPTCHA_SITE_KEY),
    isTokenAutoRefreshEnabled: true,
  })
}
```

Enable App Check enforcement in Firebase Console for Firestore, Storage, Functions.

---

## 6. CORS for Cloud Functions

```ts
// functions/src/middleware/cors.ts
import cors from 'cors'

const allowedOrigins = [
  'https://yourapp.web.app',
  'https://yourdomain.com',
  ...(process.env.FUNCTIONS_EMULATOR ? ['http://localhost:3000'] : []),
]

export const corsMiddleware = cors({
  origin: (origin, cb) => {
    if (!origin || allowedOrigins.includes(origin)) cb(null, true)
    else cb(new Error('Not allowed by CORS'))
  },
  credentials: true,
})
```

---

## 7. API Abuse Prevention (Cloud Functions)

```ts
// functions/src/middleware/rateLimiter.ts
import * as admin from 'firebase-admin'
import { Timestamp } from 'firebase-admin/firestore'

const WINDOW_MS = 60_000   // 1 minute
const MAX_REQUESTS = 30

export async function rateLimit(ip: string, endpoint: string): Promise<boolean> {
  const db = admin.firestore()
  const key = `rate_limits/${ip}_${endpoint}`
  const ref = db.doc(key)

  return db.runTransaction(async tx => {
    const snap = await tx.get(ref)
    const now = Date.now()
    if (!snap.exists) {
      tx.set(ref, { count: 1, windowStart: now, expiresAt: Timestamp.fromMillis(now + WINDOW_MS * 2) })
      return true
    }
    const { count, windowStart } = snap.data()!
    if (now - windowStart > WINDOW_MS) {
      tx.update(ref, { count: 1, windowStart: now })
      return true
    }
    if (count >= MAX_REQUESTS) return false
    tx.update(ref, { count: count + 1 })
    return true
  })
}
```

Use TTL policy on `rate_limits` collection (set `expiresAt` field + Firestore TTL).

---

## 8. Firestore Field-Level Encryption (for PII)

For GDPR-sensitive fields (SSN, health data), encrypt before write:
```ts
// src/lib/crypto.ts
export async function encryptField(value: string, key: CryptoKey): Promise<string> {
  const iv = crypto.getRandomValues(new Uint8Array(12))
  const encoded = new TextEncoder().encode(value)
  const encrypted = await crypto.subtle.encrypt({ name: 'AES-GCM', iv }, key, encoded)
  return btoa(String.fromCharCode(...iv, ...new Uint8Array(encrypted)))
}
```

Store encryption keys in Secret Manager, never in Firestore.

---

## Checklist

- [ ] Firestore/Storage rules default-deny with explicit grants.
- [ ] Data shape validated in rules (types, sizes, required fields).
- [ ] IAM follows least privilege — no `owner`/`editor` for function SAs.
- [ ] Secrets stored in Firebase Secret Manager — not in env files.
- [ ] App Check enabled for Firestore, Storage, Functions.
- [ ] CSP, HSTS, X-Frame-Options headers set.
- [ ] CORS whitelist set for Functions — no wildcard `*` in production.
- [ ] Rate limiting on all public-facing Cloud Function endpoints.
- [ ] PII fields encrypted at rest where required.
- [ ] `firestore.rules` and `storage.rules` tested with emulator (see `/testing-integration`).
