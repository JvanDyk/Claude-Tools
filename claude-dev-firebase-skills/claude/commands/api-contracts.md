# Skill: api-contracts

You are an API architect. Define shared contracts between frontend and backend — request/response schemas, error envelopes, versioning, and OpenAPI documentation — so both sides stay consistent across projects.

---

## Contract-First Development

> Write the schema BEFORE writing the function or component. The schema is the contract. Both sides are correct when they satisfy the contract.

---

## 1. Standard Response Envelope

All Cloud Functions return this shape. No exceptions.

```ts
// src/types/api.types.ts (shared between web + functions)
export interface ApiSuccess<T> {
  data: T
  meta?: {
    total?:      number
    page?:       number
    pageSize?:   number
    hasMore?:    boolean
    nextCursor?: string
  }
}

export interface ApiError {
  error:   string          // human-readable message
  code?:   string          // machine-readable code e.g. 'USER_NOT_FOUND'
  details?: Record<string, string[]>  // field-level errors from Zod
}

export type ApiResponse<T> = ApiSuccess<T> | ApiError
```

Cloud Function response helpers:

```ts
// functions/src/lib/respond.ts
import type { Response } from 'express'

export const respond = {
  ok:      <T>(res: Response, data: T, meta?: object)  => res.status(200).json({ data, ...(meta && { meta }) }),
  created: <T>(res: Response, data: T)                 => res.status(201).json({ data }),
  noContent:(res: Response)                            => res.status(204).send(),
  error:   (res: Response, status: number, message: string, code?: string, details?: object) =>
    res.status(status).json({ error: message, ...(code && { code }), ...(details && { details }) }),
}
```

---

## 2. Shared Zod Schemas (web + functions)

Place contracts in a shared location both sides import from:

```
src/types/contracts/
├── user.contract.ts
├── post.contract.ts
├── member.contract.ts
└── index.ts
```

```ts
// src/types/contracts/member.contract.ts
import { z } from 'zod'

export const InviteMemberRequest = z.object({
  email: z.string().email(),
  role:  z.enum(['admin', 'manager', 'member', 'viewer']),
})

export const UpdateMemberRoleRequest = z.object({
  roles: z.array(z.enum(['admin', 'manager', 'member', 'viewer'])).min(1),
})

export const MemberResponse = z.object({
  uid:         z.string(),
  email:       z.string().email(),
  displayName: z.string(),
  photoURL:    z.string().nullable(),
  roles:       z.array(z.string()),
  status:      z.enum(['active', 'suspended']),
  joinedAt:    z.string().datetime(),
})

export type InviteMemberRequestType  = z.infer<typeof InviteMemberRequest>
export type MemberResponseType       = z.infer<typeof MemberResponse>
```

---

## 3. Error Codes

```ts
// src/types/errorCodes.ts
export const ErrorCodes = {
  // Auth
  UNAUTHENTICATED:          'UNAUTHENTICATED',
  FORBIDDEN:                'FORBIDDEN',
  TOKEN_EXPIRED:            'TOKEN_EXPIRED',
  // Resources
  USER_NOT_FOUND:           'USER_NOT_FOUND',
  TENANT_NOT_FOUND:         'TENANT_NOT_FOUND',
  INVITATION_NOT_FOUND:     'INVITATION_NOT_FOUND',
  INVITATION_EXPIRED:       'INVITATION_EXPIRED',
  INVITATION_ALREADY_USED:  'INVITATION_ALREADY_USED',
  DUPLICATE_INVITATION:     'DUPLICATE_INVITATION',
  // Validation
  VALIDATION_FAILED:        'VALIDATION_FAILED',
  INVALID_INPUT:            'INVALID_INPUT',
  // Limits
  RATE_LIMITED:             'RATE_LIMITED',
  QUOTA_EXCEEDED:           'QUOTA_EXCEEDED',
  // Payments
  PAYMENT_REQUIRED:         'PAYMENT_REQUIRED',
  SUBSCRIPTION_INACTIVE:    'SUBSCRIPTION_INACTIVE',
} as const

export type ErrorCode = typeof ErrorCodes[keyof typeof ErrorCodes]
```

---

## 4. Route Map

Every API route documented in one place:

```ts
// src/lib/apiRoutes.ts
export const API_ROUTES = {
  // Members
  members:       {
    list:       '/api/members',
    invite:     '/api/members/invite',
    byId:       (uid: string)           => `/api/members/${uid}`,
    role:       (uid: string)           => `/api/members/${uid}/roles`,
    sessions:   (uid: string)           => `/api/members/${uid}/sessions`,
  },
  // Posts
  posts: {
    list:       '/api/posts',
    create:     '/api/posts',
    byId:       (id: string)            => `/api/posts/${id}`,
    publish:    (id: string)            => `/api/posts/${id}/publish`,
  },
  // Billing
  billing: {
    checkout:   '/api/billing/checkout',
    portal:     '/api/billing/portal',
    subscription: '/api/billing/subscription',
  },
  // Notifications
  notifications: {
    list:       '/api/notifications',
    markRead:   (id: string)            => `/api/notifications/${id}/read`,
    markAllRead:'/api/notifications/read-all',
  },
} as const
```

Usage:
```ts
http.post(API_ROUTES.members.invite, { email, role })
http.get(API_ROUTES.members.list, { params: { tenantId } })
```

---

## 5. Pagination Contract

```ts
// src/types/contracts/pagination.contract.ts
import { z } from 'zod'

export const PaginationQuery = z.object({
  cursor:   z.string().optional(),
  limit:    z.coerce.number().int().min(1).max(100).default(20),
  orderBy:  z.string().optional(),
  order:    z.enum(['asc', 'desc']).default('desc'),
})

export const PaginatedMeta = z.object({
  total:      z.number().optional(),
  hasMore:    z.boolean(),
  nextCursor: z.string().optional(),
})

export type PaginationQueryType = z.infer<typeof PaginationQuery>
```

Cloud Function:
```ts
router.get('/posts', validate(PaginationQuery, 'query'), async (req, res) => {
  const { cursor, limit, order } = req.query as PaginationQueryType
  const { items, nextCursor } = await getPosts(tenantId, { cursor, limit, order })
  respond.ok(res, items, { hasMore: !!nextCursor, nextCursor })
})
```

---

## 6. Validate Query Params Middleware

```ts
// functions/src/middleware/validate.ts (additions)
export function validateQuery(schema: ZodSchema) {
  return (req: Request, res: Response, next: NextFunction) => {
    const result = schema.safeParse(req.query)
    if (!result.success) {
      return res.status(400).json({
        error: 'Invalid query parameters',
        code: 'INVALID_INPUT',
        details: result.error.flatten().fieldErrors,
      })
    }
    req.query = result.data as any
    next()
  }
}
```

---

## 7. API Contract Testing

```ts
// tests/unit/contracts/member.contract.test.ts
import { describe, it, expect } from 'vitest'
import { InviteMemberRequest, MemberResponse } from '@/types/contracts/member.contract'

describe('InviteMemberRequest', () => {
  it('accepts valid input', () => {
    const result = InviteMemberRequest.safeParse({ email: 'a@b.com', role: 'member' })
    expect(result.success).toBe(true)
  })

  it('rejects invalid email', () => {
    const result = InviteMemberRequest.safeParse({ email: 'not-email', role: 'member' })
    expect(result.success).toBe(false)
    expect(result.error?.flatten().fieldErrors.email).toBeDefined()
  })

  it('rejects unknown role', () => {
    const result = InviteMemberRequest.safeParse({ email: 'a@b.com', role: 'owner' })
    expect(result.success).toBe(false)
  })
})
```

---

## Checklist

- [ ] All API responses use `{ data } | { error, code }` envelope.
- [ ] `respond` helpers used in all Cloud Function handlers.
- [ ] Shared contracts in `src/types/contracts/` imported by both web and functions.
- [ ] Error codes are constants from `ErrorCodes` — no raw strings.
- [ ] `API_ROUTES` used for all `http.get/post/...` calls — no hardcoded paths.
- [ ] Pagination follows `PaginationQuery` contract — cursor-based, never offset.
- [ ] Query params validated with `validateQuery` middleware.
- [ ] Contract schemas have unit tests covering valid + invalid cases.
