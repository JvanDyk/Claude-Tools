# Skill: backend-architecture

You are a cloud architect designing the backend for a React/Next.js + Firebase application. Apply these patterns to define the API layer, data flow, and service boundaries.

---

## Architecture Overview

```
Client (Next.js / React SPA)
         │
         ├── Firebase JS SDK (direct)
         │       ├── Firestore (read/write with security rules)
         │       ├── Firebase Auth (tokens)
         │       └── Firebase Storage (upload/download)
         │
         └── REST API (Cloud Functions v2 via Express)
                 ├── /api/users
                 ├── /api/tenants
                 ├── /api/payments  (Stripe webhook, etc.)
                 └── /api/notifications
```

**Use the Firebase SDK directly for CRUD**; call Cloud Functions only for:
- Privileged operations (admin actions, Stripe, email)
- Aggregations / computed results the client shouldn't compute
- Webhooks from third-party services

---

## API Design Conventions

- REST, not RPC. Resources are nouns: `/api/users`, not `/api/getUser`.
- Versioning prefix when needed: `/api/v1/users`.
- Responses always JSON: `{ data: T } | { error: string, details?: unknown }`.
- HTTP status codes:
  - `200` — OK
  - `201` — Created
  - `400` — Validation error
  - `401` — Not authenticated
  - `403` — Not authorized
  - `404` — Not found
  - `422` — Unprocessable entity
  - `429` — Rate limited
  - `500` — Server error

---

## Express Router Pattern (Cloud Functions)

```ts
// functions/src/api/userRouter.ts
import { Router } from 'express'
import { requireAuth, requireRole } from '../middleware/auth'
import { rateLimit }                from '../middleware/rateLimiter'
import { getUserHandler }           from './handlers/getUser'
import { updateUserHandler }        from './handlers/updateUser'
import { listUsersHandler }         from './handlers/listUsers'

export const userRouter = Router()

userRouter.get  ('/',    requireAuth, requireRole('admin'),  listUsersHandler)
userRouter.get  ('/:id', requireAuth,                        getUserHandler)
userRouter.put  ('/:id', requireAuth,                        updateUserHandler)
```

### Handler pattern

```ts
// functions/src/api/handlers/getUser.ts
import type { Request, Response } from 'express'
import { db } from '../../lib/admin'

export async function getUserHandler(req: Request, res: Response) {
  const { id } = req.params
  const tenantId = res.locals.user.tenantId as string

  const snap = await db.doc(`tenants/${tenantId}/users/${id}`).get()
  if (!snap.exists) return res.status(404).json({ error: 'User not found' })

  res.json({ data: { id: snap.id, ...snap.data() } })
}
```

---

## Request Validation Middleware

```ts
// functions/src/middleware/validate.ts
import type { Request, Response, NextFunction } from 'express'
import type { ZodSchema } from 'zod'

export function validate(schema: ZodSchema) {
  return (req: Request, res: Response, next: NextFunction) => {
    const result = schema.safeParse(req.body)
    if (!result.success) {
      return res.status(400).json({ error: 'Validation failed', details: result.error.flatten() })
    }
    req.body = result.data
    next()
  }
}
```

---

## Service → Repository Pattern

```
Handler (HTTP layer)
   ↓ calls
Service (business logic, no Firebase-specific code)
   ↓ calls
Repository (Firebase SDK, one collection per repo)
```

```ts
// functions/src/repositories/userRepository.ts
import { db } from '../lib/admin'
import type { UserProfile } from '../types/user.types'

export const userRepository = {
  async findById(tenantId: string, uid: string): Promise<UserProfile | null> {
    const snap = await db.doc(`tenants/${tenantId}/users/${uid}`).get()
    return snap.exists ? ({ id: snap.id, ...snap.data() } as UserProfile) : null
  },

  async update(tenantId: string, uid: string, data: Partial<UserProfile>): Promise<void> {
    await db.doc(`tenants/${tenantId}/users/${uid}`).update({ ...data, updatedAt: new Date() })
  },
}
```

---

## Error Handling (Cloud Functions)

```ts
// functions/src/middleware/errorHandler.ts
import type { Request, Response, NextFunction } from 'express'

export class AppError extends Error {
  constructor(public statusCode: number, message: string) {
    super(message)
  }
}

export function errorHandler(err: Error, req: Request, res: Response, _next: NextFunction) {
  console.error('[Error]', err)
  if (err instanceof AppError) {
    return res.status(err.statusCode).json({ error: err.message })
  }
  res.status(500).json({ error: 'Internal server error' })
}
```

Register last in express app: `app.use(errorHandler)`.

---

## API Client (Frontend)

```ts
// src/lib/apiClient.ts
import { auth } from '@/lib/firebase'
import { env } from '@/lib/env'

const BASE = env.NEXT_PUBLIC_API_URL   // https://us-central1-project.cloudfunctions.net

async function request<T>(path: string, options: RequestInit = {}): Promise<T> {
  const token = await auth.currentUser?.getIdToken()
  const res = await fetch(`${BASE}${path}`, {
    ...options,
    headers: {
      'Content-Type': 'application/json',
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
      ...options.headers,
    },
  })
  const body = await res.json()
  if (!res.ok) throw new Error(body.error ?? 'Request failed')
  return body.data as T
}

export const api = {
  get:    <T>(path: string)                    => request<T>(path),
  post:   <T>(path: string, body: unknown)     => request<T>(path, { method: 'POST',  body: JSON.stringify(body) }),
  put:    <T>(path: string, body: unknown)     => request<T>(path, { method: 'PUT',   body: JSON.stringify(body) }),
  delete: <T>(path: string)                    => request<T>(path, { method: 'DELETE' }),
}
```

---

## Checklist

- [ ] Direct Firebase SDK calls for Firestore CRUD (no unnecessary HTTP round-trips).
- [ ] Cloud Functions only for privileged / aggregation / webhook operations.
- [ ] Every Cloud Function HTTP handler uses `requireAuth` middleware.
- [ ] Request bodies validated with Zod in `validate()` middleware.
- [ ] Handler → Service → Repository layering in place.
- [ ] `errorHandler` middleware registered last in Express app.
- [ ] `apiClient.ts` attaches Bearer token on every request.
- [ ] API responses follow `{ data } | { error }` envelope.
