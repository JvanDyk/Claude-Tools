# Skill: firebase-functions

You are a Firebase expert implementing Cloud Functions v2 (2nd gen) for a production application.

---

## Setup

```bash
# In project root
firebase init functions   # choose TypeScript
cd functions && npm install firebase-functions firebase-admin zod
```

```
functions/
├── src/
│   ├── index.ts              ← exports all functions
│   ├── auth/
│   │   ├── onUserCreate.ts
│   │   └── onUserDelete.ts
│   ├── api/
│   │   ├── userApi.ts
│   │   └── tenantApi.ts
│   ├── triggers/
│   │   └── onPostCreate.ts
│   ├── scheduled/
│   │   └── cleanupExpiredSessions.ts
│   ├── middleware/
│   │   ├── auth.ts
│   │   ├── cors.ts
│   │   └── rateLimiter.ts
│   └── lib/
│       └── admin.ts
├── tsconfig.json
└── package.json
```

---

## Admin SDK Init (singleton)

```ts
// functions/src/lib/admin.ts
import * as admin from 'firebase-admin'

if (!admin.apps.length) {
  admin.initializeApp()
}

export const db      = admin.firestore()
export const auth    = admin.auth()
export const storage = admin.storage()
```

---

## HTTP Function with Auth Middleware (v2)

```ts
// functions/src/middleware/auth.ts
import * as admin from 'firebase-admin'
import type { Request, Response, NextFunction } from 'express'

export async function requireAuth(req: Request, res: Response, next: NextFunction) {
  const token = req.headers.authorization?.split('Bearer ')[1]
  if (!token) return res.status(401).json({ error: 'Unauthorized' })
  try {
    const decoded = await admin.auth().verifyIdToken(token)
    res.locals.user = decoded
    next()
  } catch {
    res.status(401).json({ error: 'Invalid token' })
  }
}

export function requireRole(role: string) {
  return (req: Request, res: Response, next: NextFunction) => {
    const claims = res.locals.user as admin.auth.DecodedIdToken
    if (!claims?.roles?.includes(role)) {
      return res.status(403).json({ error: 'Forbidden' })
    }
    next()
  }
}
```

```ts
// functions/src/api/userApi.ts
import { onRequest } from 'firebase-functions/v2/https'
import express from 'express'
import { corsMiddleware } from '../middleware/cors'
import { requireAuth } from '../middleware/auth'
import { db } from '../lib/admin'
import { z } from 'zod'

const app = express()
app.use(corsMiddleware)
app.use(requireAuth)

const UpdateProfileSchema = z.object({
  displayName: z.string().min(1).max(100),
  photoURL: z.string().url().optional(),
})

app.put('/profile', async (req, res) => {
  const parsed = UpdateProfileSchema.safeParse(req.body)
  if (!parsed.success) return res.status(400).json({ error: parsed.error.flatten() })

  const uid      = res.locals.user.uid
  const tenantId = res.locals.user.tenantId as string

  await db.doc(`tenants/${tenantId}/users/${uid}`).update({
    ...parsed.data,
    updatedAt: new Date(),
  })

  res.json({ success: true })
})

export const userApi = onRequest(
  { region: 'us-central1', memory: '256MiB', timeoutSeconds: 30 },
  app,
)
```

---

## Auth Trigger: Set Custom Claims on User Create

```ts
// functions/src/auth/onUserCreate.ts
import { auth } from 'firebase-functions/v2'
import { db } from '../lib/admin'
import * as adminSdk from 'firebase-admin'

export const onUserCreate = auth.user().onCreate(async (user) => {
  const tenantId = 'default'  // resolve from invite or query param stored before signup
  await adminSdk.auth().setCustomUserClaims(user.uid, {
    tenantId,
    roles: ['member'],
  })
  await db.doc(`tenants/${tenantId}/users/${user.uid}`).set({
    email: user.email ?? '',
    displayName: user.displayName ?? '',
    photoURL: user.photoURL ?? '',
    roles: ['member'],
    tenantId,
    createdAt: new Date(),
    updatedAt: new Date(),
    createdBy: user.uid,
  })
})
```

---

## Firestore Trigger

```ts
// functions/src/triggers/onPostCreate.ts
import { firestore } from 'firebase-functions/v2'
import { db } from '../lib/admin'

export const onPostCreate = firestore
  .document('tenants/{tenantId}/posts/{postId}')
  .onCreate(async (snap, context) => {
    const { tenantId, postId } = context.params
    const post = snap.data()

    // Update counter
    await db.doc(`tenants/${tenantId}/stats/posts`).set(
      { total: db.FieldValue.increment(1) },
      { merge: true },
    )
  })
```

---

## Scheduled Function (PubSub)

```ts
// functions/src/scheduled/cleanupExpiredSessions.ts
import { scheduler } from 'firebase-functions/v2'
import { db } from '../lib/admin'
import { Timestamp } from 'firebase-admin/firestore'

export const cleanupExpiredSessions = scheduler
  .onSchedule({ schedule: 'every 24 hours', region: 'us-central1' }, async () => {
    const cutoff = Timestamp.fromMillis(Date.now() - 7 * 24 * 60 * 60 * 1000)
    const snap = await db.collectionGroup('sessions')
      .where('expiresAt', '<', cutoff)
      .limit(500)
      .get()
    const batch = db.batch()
    snap.docs.forEach(d => batch.delete(d.ref))
    await batch.commit()
  })
```

---

## `index.ts` — Central Exports

```ts
// functions/src/index.ts
export { userApi }                from './api/userApi'
export { onUserCreate }           from './auth/onUserCreate'
export { onPostCreate }           from './triggers/onPostCreate'
export { cleanupExpiredSessions } from './scheduled/cleanupExpiredSessions'
```

---

## Function Config Best Practices

```ts
onRequest({
  region: 'us-central1',     // co-locate with Firestore region
  memory: '256MiB',
  timeoutSeconds: 60,
  minInstances: 0,           // 0 for dev, set 1+ for latency-sensitive prod
  maxInstances: 10,
  concurrency: 80,           // v2: multiple requests per instance
  secrets: ['STRIPE_SECRET_KEY'],
}, handler)
```

---

## Callable Functions (simpler auth, no CORS setup)

```ts
// functions/src/api/userCallable.ts
import { onCall, HttpsError } from 'firebase-functions/v2/https'
import { z } from 'zod'
import { db } from '../lib/admin'

const UpdateProfileSchema = z.object({
  displayName: z.string().min(1).max(100),
  photoURL:    z.string().url().optional(),
})

export const updateProfile = onCall(
  { region: 'us-central1' },
  async (request) => {
    if (!request.auth) throw new HttpsError('unauthenticated', 'Sign in required')

    const parsed = UpdateProfileSchema.safeParse(request.data)
    if (!parsed.success) throw new HttpsError('invalid-argument', 'Invalid input', parsed.error.flatten())

    const uid      = request.auth.uid
    const tenantId = request.auth.token.tenantId as string

    await db.doc(`tenants/${tenantId}/users/${uid}`).update({
      ...parsed.data,
      updatedAt: new Date(),
    })

    return { success: true }
  }
)
```

Client call:
```ts
import { getFunctions, httpsCallable } from 'firebase/functions'
import { app } from '@/lib/firebase'

const functions = getFunctions(app, 'us-central1')

export async function updateProfile(data: { displayName: string; photoURL?: string }) {
  const fn = httpsCallable<typeof data, { success: boolean }>(functions, 'updateProfile')
  const result = await fn(data)
  return result.data
}
```

Use callable when: no custom headers needed, auth context sufficient, no streaming.
Use HTTP (Express) when: webhooks, custom CORS, streaming responses, third-party callers.

---

## Checklist

- [ ] All functions use `firebase-functions/v2` imports (not v1).
- [ ] HTTP functions use express + `requireAuth` middleware.
- [ ] All request bodies validated with Zod schemas.
- [ ] CORS whitelist set (not wildcard `*`).
- [ ] Secrets accessed via `defineSecret`, never hard-coded.
- [ ] Auth triggers set `tenantId` + `roles` custom claims.
- [ ] Scheduled functions use `scheduler.onSchedule` (not `pubsub.schedule`).
- [ ] Functions co-located in same region as Firestore instance.
- [ ] `index.ts` is the only entry point — all functions exported from here.
- [ ] Callable functions used for privileged client-initiated actions.
- [ ] HTTP functions used for webhooks and third-party integrations.
- [ ] `respond` helpers from `src/lib/respond.ts` used — not raw `res.json()`.
