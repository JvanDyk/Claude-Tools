# Skill: skeleton-shared

You are a library engineer creating the complete `libs/shared` NX library — the single source of truth for types, Zod schemas, contracts, constants, and utilities shared between the web app and all Cloud Functions packages.

**Rule:** Anything imported by both `apps/web` and `apps/functions-*` lives here. Nothing else does.

---

## Complete File Tree

```
libs/shared/
├── project.json                      ← NX library targets
├── tsconfig.json
├── vitest.config.ts
└── src/
    ├── index.ts                      ← barrel: re-exports every public symbol
    │
    ├── types/
    │   ├── base.types.ts             ← BaseDocument, AsyncResult, PaginatedResponse
    │   ├── user.types.ts             ← AuthUser, UserProfile
    │   ├── tenant.types.ts           ← TenantConfig, TenantBrandConfig
    │   ├── rbac.types.ts             ← Role, Permission, RoleDefinition
    │   ├── api.types.ts              ← ApiSuccess, ApiError, ApiResponse
    │   ├── member.types.ts           ← Member, Invitation
    │   ├── notification.types.ts     ← Notification
    │   ├── onboarding.types.ts       ← OnboardingState
    │   └── index.ts                  ← re-exports all type files
    │
    ├── schemas/                      ← Zod schemas (Firestore document shapes)
    │   ├── userProfile.schema.ts
    │   ├── tenant.schema.ts
    │   ├── invitation.schema.ts
    │   ├── post.schema.ts
    │   ├── notification.schema.ts
    │   ├── auditLog.schema.ts
    │   └── index.ts
    │
    ├── contracts/                    ← Zod request/response schemas (API surface)
    │   ├── user.contract.ts
    │   ├── member.contract.ts
    │   ├── post.contract.ts
    │   ├── pagination.contract.ts
    │   └── index.ts
    │
    ├── constants/
    │   ├── errorCodes.ts             ← ErrorCodes as const object
    │   ├── apiRoutes.ts              ← API_ROUTES map
    │   ├── roles.ts                  ← ROLES, ROLE_PERMISSIONS
    │   └── index.ts
    │
    └── utils/
        ├── safeAsync.ts              ← AsyncResult<T> + safeAsync()
        ├── rbac.ts                   ← hasPermission, hasAnyPermission
        ├── formatting.ts             ← formatDate, formatCurrency, formatRelativeTime
        └── index.ts
```

---

## Complete File Contents

### `src/types/base.types.ts`

```ts
export interface BaseDocument {
  id:        string
  createdAt: FirestoreTimestamp
  updatedAt: FirestoreTimestamp
  createdBy: string
}

// Avoid importing firebase/* in shared — use a plain interface for timestamps
export interface FirestoreTimestamp {
  toDate():    Date
  toMillis():  number
  seconds:     number
  nanoseconds: number
}

export type AsyncResult<T, E = string> =
  | { ok: true;  data: T }
  | { ok: false; error: E }

export interface PaginatedResponse<T> {
  items:      T[]
  hasMore:    boolean
  nextCursor?: string
  total?:     number
}

export type Nullable<T>  = T | null
export type Maybe<T>     = T | null | undefined
```

---

### `src/types/user.types.ts`

```ts
import type { BaseDocument } from './base.types'

export interface AuthUser {
  uid:           string
  email:         string
  displayName:   string
  photoURL:      string | null
  tenantId:      string
  roles:         Role[]
  emailVerified: boolean
}

export interface UserProfile extends BaseDocument {
  uid:         string
  email:       string
  displayName: string
  photoURL:    string | null
  roles:       Role[]
  tenantId:    string
  status:      'active' | 'suspended'
  invitedBy:   string | null
  joinedAt:    BaseDocument['createdAt']
}
```

---

### `src/types/tenant.types.ts`

```ts
import type { FirestoreTimestamp } from './base.types'

export interface TenantBrandConfig {
  primaryRgb?:          string
  primaryContainerRgb?: string
  logoUrl?:             string
  fontSans?:            string
  faviconUrl?:          string
}

export interface TenantConfig {
  id:             string
  name:           string
  plan:           'free' | 'pro' | 'enterprise'
  brand:          TenantBrandConfig
  allowedDomains?: string[]
  features: {
    mfa:          boolean
    sso:          boolean
    customDomain: boolean
  }
  createdAt: FirestoreTimestamp
}
```

---

### `src/types/rbac.types.ts`

```ts
export type Role =
  | 'super-admin'
  | 'admin'
  | 'manager'
  | 'member'
  | 'viewer'

export type Permission =
  | 'users:read'   | 'users:write'   | 'users:delete'  | 'users:invite'
  | 'content:read' | 'content:write' | 'content:delete'| 'content:publish'
  | 'billing:read' | 'billing:manage'
  | 'settings:read'| 'settings:manage'
  | 'analytics:read'
  | 'tenant:manage'
```

---

### `src/types/api.types.ts`

```ts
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
  error:    string
  code?:    string
  details?: Record<string, string[]>
}

export type ApiResponse<T> = ApiSuccess<T> | ApiError
```

---

### `src/types/member.types.ts`

```ts
import type { BaseDocument, FirestoreTimestamp } from './base.types'
import type { Role } from './rbac.types'

export interface Member extends BaseDocument {
  uid:         string
  email:       string
  displayName: string
  photoURL:    string | null
  roles:       Role[]
  tenantId:    string
  status:      'active' | 'suspended'
  invitedBy:   string | null
  joinedAt:    FirestoreTimestamp
}

export interface Invitation {
  id:           string
  email:        string
  role:         Role
  tenantId:     string
  tenantName:   string
  invitedBy:    string
  invitedByName:string
  token:        string
  expiresAt:    FirestoreTimestamp
  status:       'pending' | 'accepted' | 'expired' | 'revoked'
  createdAt:    FirestoreTimestamp
}
```

---

### `src/constants/errorCodes.ts`

```ts
export const ErrorCodes = {
  UNAUTHENTICATED:         'UNAUTHENTICATED',
  FORBIDDEN:               'FORBIDDEN',
  USER_NOT_FOUND:          'USER_NOT_FOUND',
  TENANT_NOT_FOUND:        'TENANT_NOT_FOUND',
  INVITATION_NOT_FOUND:    'INVITATION_NOT_FOUND',
  INVITATION_EXPIRED:      'INVITATION_EXPIRED',
  INVITATION_ALREADY_USED: 'INVITATION_ALREADY_USED',
  DUPLICATE_INVITATION:    'DUPLICATE_INVITATION',
  VALIDATION_FAILED:       'VALIDATION_FAILED',
  INVALID_INPUT:           'INVALID_INPUT',
  RATE_LIMITED:            'RATE_LIMITED',
  PAYMENT_REQUIRED:        'PAYMENT_REQUIRED',
  SUBSCRIPTION_INACTIVE:   'SUBSCRIPTION_INACTIVE',
} as const

export type ErrorCode = typeof ErrorCodes[keyof typeof ErrorCodes]
```

---

### `src/constants/apiRoutes.ts`

```ts
export const API_ROUTES = {
  users: {
    list:    '/api/users',
    byId:    (uid: string) => `/api/users/${uid}`,
  },
  members: {
    list:    '/api/members',
    invite:  '/api/members/invite',
    byId:    (uid: string) => `/api/members/${uid}`,
    role:    (uid: string) => `/api/members/${uid}/roles`,
  },
  sessions: {
    list:    '/api/sessions',
    byId:    (id: string)  => `/api/sessions/${id}`,
  },
  posts: {
    list:    '/api/posts',
    create:  '/api/posts',
    byId:    (id: string)  => `/api/posts/${id}`,
    publish: (id: string)  => `/api/posts/${id}/publish`,
  },
  billing: {
    checkout: '/api/billing/checkout',
    portal:   '/api/billing/portal',
  },
  notifications: {
    list:       '/api/notifications',
    markRead:   (id: string) => `/api/notifications/${id}/read`,
    markAllRead:'/api/notifications/read-all',
  },
} as const
```

---

### `src/constants/roles.ts`

```ts
import type { Role, Permission } from '../types/rbac.types'

export const ROLES = ['super-admin', 'admin', 'manager', 'member', 'viewer'] as const

export const ROLE_PERMISSIONS: Record<Role, Permission[]> = {
  'super-admin': ['tenant:manage', 'users:delete', 'billing:manage', 'settings:manage'],
  'admin':       ['users:read','users:write','users:delete','users:invite','content:read','content:write','content:delete','content:publish','billing:read','billing:manage','settings:read','settings:manage','analytics:read'],
  'manager':     ['users:read','users:invite','content:read','content:write','content:publish','billing:read','settings:read','analytics:read'],
  'member':      ['content:read','content:write','users:read'],
  'viewer':      ['content:read','users:read','analytics:read'],
}
```

---

### `src/utils/safeAsync.ts`

```ts
import type { AsyncResult } from '../types/base.types'

export async function safeAsync<T>(fn: () => Promise<T>): Promise<AsyncResult<T>> {
  try {
    return { ok: true, data: await fn() }
  } catch (e) {
    return { ok: false, error: e instanceof Error ? e.message : String(e) }
  }
}
```

---

### `src/utils/rbac.ts`

```ts
import { ROLE_PERMISSIONS } from '../constants/roles'
import type { Role, Permission } from '../types/rbac.types'

export function hasPermission(roles: Role[], permission: Permission): boolean {
  return roles.some(r => (ROLE_PERMISSIONS[r] ?? []).includes(permission))
}

export function hasAnyPermission(roles: Role[], permissions: Permission[]): boolean {
  return permissions.some(p => hasPermission(roles, p))
}

export function hasAllPermissions(roles: Role[], permissions: Permission[]): boolean {
  return permissions.every(p => hasPermission(roles, p))
}
```

---

### `src/utils/formatting.ts`

```ts
export function formatDate(date: Date, locale = 'en', options?: Intl.DateTimeFormatOptions): string {
  return new Intl.DateTimeFormat(locale, options ?? { dateStyle: 'medium' }).format(date)
}

export function formatCurrency(amount: number, currency: string, locale = 'en'): string {
  return new Intl.NumberFormat(locale, { style: 'currency', currency }).format(amount)
}

export function formatRelativeTime(date: Date, locale = 'en'): string {
  const rtf  = new Intl.RelativeTimeFormat(locale, { numeric: 'auto' })
  const diff = (date.getTime() - Date.now()) / 1000
  if (Math.abs(diff) < 60)    return rtf.format(Math.round(diff), 'second')
  if (Math.abs(diff) < 3600)  return rtf.format(Math.round(diff / 60), 'minute')
  if (Math.abs(diff) < 86400) return rtf.format(Math.round(diff / 3600), 'hour')
  return rtf.format(Math.round(diff / 86400), 'day')
}
```

---

### `src/index.ts` (master barrel)

```ts
// Types
export * from './types/index'
// Schemas
export * from './schemas/index'
// Contracts
export * from './contracts/index'
// Constants
export * from './constants/index'
// Utils
export * from './utils/index'
```

---

## Unit Tests for the Shared Library

```ts
// libs/shared/src/utils/rbac.test.ts
import { describe, it, expect } from 'vitest'
import { hasPermission, hasAnyPermission } from './rbac'

describe('hasPermission', () => {
  it('grants admin full access', () => {
    expect(hasPermission(['admin'], 'users:delete')).toBe(true)
  })
  it('denies viewer destructive actions', () => {
    expect(hasPermission(['viewer'], 'users:delete')).toBe(false)
  })
  it('checks any role in array', () => {
    expect(hasPermission(['viewer', 'admin'], 'users:delete')).toBe(true)
  })
})

describe('hasAnyPermission', () => {
  it('returns true when one permission matches', () => {
    expect(hasAnyPermission(['member'], ['content:read', 'users:delete'])).toBe(true)
  })
})
```

---

## Checklist

- [ ] `libs/shared/src/index.ts` exports everything from all sub-barrels.
- [ ] No Firebase SDK imports in `libs/shared` — only plain TS and Zod.
- [ ] `FirestoreTimestamp` is a plain interface, not imported from `firebase/firestore`.
- [ ] All types re-exported from `src/types/index.ts`.
- [ ] All constants in `src/constants/` use `as const`.
- [ ] `safeAsync`, `hasPermission`, `formatDate` tested in `*.test.ts` files.
- [ ] `npx tsc --noEmit -p libs/shared/tsconfig.json` passes.
- [ ] `nx run shared:test` passes.
