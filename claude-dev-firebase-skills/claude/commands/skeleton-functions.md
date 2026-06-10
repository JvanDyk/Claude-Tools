# Skill: skeleton-functions

You are a Firebase engineer creating the complete skeleton file tree for both Cloud Functions packages: `apps/functions-api` (HTTP + callable functions) and `apps/functions-workers` (background triggers). Every file must compile, have working stubs, and be wired to the shared library.

---

## How to Use

Run after `/nx-workspace` and `/skeleton-shared`. Replace `<scope>` with your org name.

---

## Package 1: `apps/functions-api`

Handles: authenticated HTTP endpoints, callable functions, admin operations.

```
apps/functions-api/
├── project.json
├── tsconfig.json
├── package.json
└── src/
    ├── index.ts                         ← exports ALL functions for this package
    │
    ├── lib/
    │   ├── admin.ts                     ← Firebase Admin SDK singleton
    │   └── respond.ts                   ← response helpers: ok, created, error
    │
    ├── middleware/
    │   ├── auth.ts                      ← requireAuth, requireRole, requirePermission
    │   ├── cors.ts                      ← corsMiddleware with allowlist
    │   ├── validate.ts                  ← validate(schema), validateQuery(schema)
    │   └── rateLimiter.ts               ← per-IP rate limiting via Firestore
    │
    ├── api/
    │   ├── userRouter.ts                ← GET /users, PUT /users/:id, DELETE /users/:id
    │   ├── memberRouter.ts              ← POST /members/invite, PUT /members/:id/roles
    │   ├── sessionRouter.ts             ← GET /sessions, DELETE /sessions/:id
    │   ├── postRouter.ts                ← CRUD /posts, POST /posts/:id/publish
    │   └── handlers/
    │       ├── getUser.ts
    │       ├── updateUser.ts
    │       ├── listUsers.ts
    │       ├── inviteMember.ts
    │       ├── updateMemberRole.ts
    │       ├── listSessions.ts
    │       └── revokeSession.ts
    │
    ├── callables/
    │   ├── updateProfile.ts             ← httpsCallable: update own profile
    │   ├── acceptInvitation.ts          ← httpsCallable: accept invite token
    │   └── sendVerificationEmail.ts     ← httpsCallable: resend verification
    │
    ├── auth/
    │   ├── onUserCreate.ts              ← Auth trigger: set claims, create profile, welcome email
    │   └── onUserDelete.ts              ← Auth trigger: cleanup user data
    │
    └── services/
        ├── userService.ts               ← business logic for user CRUD
        ├── memberService.ts             ← invitation creation & acceptance
        ├── sessionService.ts            ← session management
        ├── emailService.ts              ← Resend wrapper
        └── emailTemplates/
            ├── WelcomeEmail.tsx
            ├── InvitationEmail.tsx
            ├── PasswordResetEmail.tsx
            └── PaymentFailedEmail.tsx
```

---

## `apps/functions-api/src/index.ts`

```ts
// HTTP function apps
export { userApi }     from './api/userRouter'
export { memberApi }   from './api/memberRouter'
export { sessionApi }  from './api/sessionRouter'
export { postApi }     from './api/postRouter'

// Callables
export { updateProfile }         from './callables/updateProfile'
export { acceptInvitation }      from './callables/acceptInvitation'
export { sendVerificationEmail } from './callables/sendVerificationEmail'

// Auth triggers
export { onUserCreate } from './auth/onUserCreate'
export { onUserDelete } from './auth/onUserDelete'
```

---

## `apps/functions-api/src/lib/admin.ts`

```ts
import * as admin from 'firebase-admin'

if (!admin.apps.length) admin.initializeApp()

export const db      = admin.firestore()
export const auth    = admin.auth()
export const storage = admin.storage()
export const messaging = admin.messaging()
```

---

## `apps/functions-api/src/api/userRouter.ts` (stub)

```ts
import { onRequest } from 'firebase-functions/v2/https'
import express from 'express'
import { corsMiddleware }   from '../middleware/cors'
import { requireAuth }      from '../middleware/auth'
import { listUsersHandler } from './handlers/listUsers'
import { getUserHandler }   from './handlers/getUser'
import { updateUserHandler } from './handlers/updateUser'

const app = express()
app.use(corsMiddleware)
app.use(requireAuth)

app.get('/',    listUsersHandler)
app.get('/:id', getUserHandler)
app.put('/:id', updateUserHandler)

export const userApi = onRequest({ region: 'us-central1', memory: '256MiB' }, app)
```

---

## Package 2: `apps/functions-workers`

Handles: background Firestore triggers, Stripe webhooks, Algolia sync, FCM push, scheduled jobs.

```
apps/functions-workers/
├── project.json
├── tsconfig.json
├── package.json
└── src/
    ├── index.ts                         ← exports ALL background functions
    │
    ├── lib/
    │   └── admin.ts                     ← same Admin SDK singleton pattern
    │
    ├── triggers/
    │   ├── onPostWrite.ts               ← Firestore trigger: sync to Algolia, update counters
    │   ├── onInvitationCreate.ts        ← Firestore trigger: send invitation email
    │   └── onNotificationCreate.ts      ← Firestore trigger: send FCM push
    │
    ├── scheduled/
    │   ├── cleanupExpiredSessions.ts    ← daily: delete expired sessions
    │   ├── cleanupExpiredInvitations.ts ← daily: mark stale invites expired
    │   └── generateAnalyticsSummary.ts  ← weekly: aggregate analytics to Firestore
    │
    ├── billing/
    │   └── stripeWebhook.ts             ← HTTP: Stripe webhook handler
    │
    ├── search/
    │   └── syncToAlgolia.ts             ← Algolia index sync helper
    │
    └── services/
        ├── notificationService.ts       ← build + send FCM notifications
        └── analyticsService.ts         ← aggregate event counts
```

---

## `apps/functions-workers/src/index.ts`

```ts
// Firestore triggers
export { onPostWrite }              from './triggers/onPostWrite'
export { onInvitationCreate }       from './triggers/onInvitationCreate'
export { onNotificationCreate }     from './triggers/onNotificationCreate'

// Scheduled
export { cleanupExpiredSessions }     from './scheduled/cleanupExpiredSessions'
export { cleanupExpiredInvitations }  from './scheduled/cleanupExpiredInvitations'
export { generateAnalyticsSummary }   from './scheduled/generateAnalyticsSummary'

// HTTP
export { stripeWebhook } from './billing/stripeWebhook'
```

---

## `firebase.json` — Multi-Package Functions

```json
{
  "functions": [
    {
      "source":   "dist/apps/functions-api",
      "codebase": "api",
      "runtime":  "nodejs20"
    },
    {
      "source":   "dist/apps/functions-workers",
      "codebase": "workers",
      "runtime":  "nodejs20"
    }
  ]
}
```

NX build outputs compiled JS to `dist/` before Firebase deploy reads it.

---

## Shared `tsconfig.json` for Both Function Packages

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "target":      "ES2022",
    "module":      "commonjs",
    "lib":         ["ES2022"],
    "outDir":      "../../dist/apps/functions-api",
    "rootDir":     "src",
    "strict":      true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "resolveJsonModule": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

---

## Key Stub Implementations

### `onUserCreate.ts`

```ts
import { auth as authTrigger } from 'firebase-functions/v2'
import { defineSecret } from 'firebase-functions/params'
import * as admin from 'firebase-admin'
import { db } from '../lib/admin'
import { sendEmail } from '../services/emailService'
import { WelcomeEmail } from '../services/emailTemplates/WelcomeEmail'

const resendKey = defineSecret('RESEND_API_KEY')

export const onUserCreate = authTrigger.user().onCreate(async (user) => {
  const tenantId = 'default'  // resolved from invite or query param
  await admin.auth().setCustomUserClaims(user.uid, { tenantId, roles: ['member'] })
  await db.doc(`tenants/${tenantId}/users/${user.uid}`).set({
    uid:         user.uid,
    email:       user.email ?? '',
    displayName: user.displayName ?? '',
    photoURL:    user.photoURL ?? null,
    roles:       ['member'],
    tenantId,
    status:      'active',
    invitedBy:   null,
    joinedAt:    new Date(),
    createdAt:   new Date(),
    updatedAt:   new Date(),
    createdBy:   user.uid,
  })
  if (user.email) {
    await sendEmail({
      to: user.email,
      subject: 'Welcome!',
      template: WelcomeEmail({ name: user.displayName ?? user.email, actionUrl: 'https://yourapp.com/verify-email' }),
    })
  }
})
```

### `cleanupExpiredSessions.ts`

```ts
import { scheduler } from 'firebase-functions/v2'
import { db } from '../lib/admin'
import { Timestamp } from 'firebase-admin/firestore'

export const cleanupExpiredSessions = scheduler.onSchedule(
  { schedule: 'every 24 hours', region: 'us-central1' },
  async () => {
    const cutoff = Timestamp.fromMillis(Date.now() - 30 * 24 * 60 * 60 * 1000)
    const snap = await db.collectionGroup('sessions').where('createdAt', '<', cutoff).limit(500).get()
    const batch = db.batch()
    snap.docs.forEach(d => batch.delete(d.ref))
    await batch.commit()
    console.log(`Deleted ${snap.size} expired sessions`)
  }
)
```

---

## Checklist

- [ ] Both packages compile: `tsc --noEmit -p apps/functions-api/tsconfig.json`.
- [ ] Both `index.ts` files export every function — Firebase CLI reads from here.
- [ ] `firebase.json` references `dist/apps/functions-api` and `dist/apps/functions-workers`.
- [ ] `lib/admin.ts` uses `getApps().length` guard — no duplicate init.
- [ ] Auth trigger sets custom claims AND creates Firestore profile.
- [ ] Background workers import shared types from `@<scope>/shared`.
- [ ] Each router file is ≤ 100 lines — handlers in separate files.
- [ ] Scheduled functions use `scheduler.onSchedule` (v2) not `pubsub.schedule` (v1).
