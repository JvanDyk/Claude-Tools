# Skill: multi-tenancy

You are an architect implementing complete tenant isolation for a SaaS application on Firebase.

---

## Isolation Model

Tenant data is **never** shared across tenants. Isolation is enforced at three layers:

1. **Firestore path prefix** — `tenants/{tenantId}/…`
2. **Custom JWT claim** — `tenantId` in every user's ID token
3. **Security rules** — every rule checks `request.auth.token.tenantId == tenantId`

---

## Tenant Resolution

### Sub-domain routing (recommended for white-label)
```
acme.yourapp.com     → tenantId = 'acme'
globex.yourapp.com   → tenantId = 'globex'
yourapp.com          → tenantId = 'default'
```

```ts
// src/lib/resolveTenant.ts
export function resolveTenantFromHostname(hostname: string): string {
  const parts = hostname.split('.')
  if (parts.length >= 3) return parts[0]      // acme.yourapp.com
  return 'default'
}
```

### Tenant Store

```ts
// src/stores/tenantStore.ts
import { create } from 'zustand'
import type { TenantConfig } from '@/types/tenant.types'

interface TenantState {
  tenantId: string
  config: TenantConfig | null
  setTenant: (id: string, config: TenantConfig) => void
}

export const useTenantStore = create<TenantState>()(set => ({
  tenantId: '',
  config: null,
  setTenant: (tenantId, config) => set({ tenantId, config }),
}))
```

### Tenant Bootstrap (root layout)

```tsx
// src/app/layout.tsx
'use client'
import { useEffect } from 'react'
import { useTenantStore } from '@/stores/tenantStore'
import { resolveTenantFromHostname } from '@/lib/resolveTenant'
import { getTenantConfig } from '@/services/tenantService'
import { applyTenantTheme } from '@/lib/applyTenantTheme'
import { initAuthListener } from '@/lib/authListener'

export default function RootLayout({ children }: { children: React.ReactNode }) {
  const setTenant = useTenantStore(s => s.setTenant)

  useEffect(() => {
    const tenantId = resolveTenantFromHostname(window.location.hostname)
    getTenantConfig(tenantId).then(config => {
      if (config) {
        setTenant(tenantId, config)
        applyTenantTheme(config.brand)
      }
    })
    return initAuthListener()
  }, [setTenant])

  return <html><body>{children}</body></html>
}
```

---

## Tenant Service

```ts
// src/services/tenantService.ts
import { doc, getDoc, setDoc, collection, query, where, getDocs } from 'firebase/firestore'
import { db } from '@/lib/firebase'
import type { TenantConfig } from '@/types/tenant.types'

export async function getTenantConfig(tenantId: string): Promise<TenantConfig | null> {
  const snap = await getDoc(doc(db, `tenants/${tenantId}`))
  return snap.exists() ? ({ id: snap.id, ...snap.data() } as TenantConfig) : null
}

export async function createTenant(tenantId: string, config: Omit<TenantConfig, 'id'>): Promise<void> {
  await setDoc(doc(db, `tenants/${tenantId}`), config)
  // Also register in global tenant registry
  await setDoc(doc(db, `global/tenants/${tenantId}`), { tenantId, createdAt: new Date() })
}
```

---

## Types

```ts
// src/types/tenant.types.ts
import type { Timestamp } from 'firebase/firestore'

export interface TenantBrandConfig {
  primaryRgb?: string
  primaryContainerRgb?: string
  logoUrl?: string
  fontSans?: string
  faviconUrl?: string
}

export interface TenantConfig {
  id: string
  name: string
  plan: 'free' | 'pro' | 'enterprise'
  brand: TenantBrandConfig
  allowedDomains?: string[]   // email domains allowed to self-register
  features: {
    mfa: boolean
    sso: boolean
    customDomain: boolean
  }
  createdAt: Timestamp
}
```

---

## Data Access Pattern: Always Inject `tenantId`

```ts
// src/services/userService.ts
import { tenantCol, tenantDoc } from '@/services/firestoreService'
import { useTenantStore } from '@/stores/tenantStore'

// In a React component/hook, get tenantId from the store:
const tenantId = useTenantStore.getState().tenantId

// In a service function, accept tenantId as parameter:
export async function getUsers(tenantId: string): Promise<UserProfile[]> {
  const snap = await getDocs(tenantCol(tenantId, 'users'))
  return snap.docs.map(d => ({ id: d.id, ...d.data() } as UserProfile))
}
```

**Never** hard-code or guess `tenantId` inside service functions.

---

## Tenant-Scoped Firestore Indexes

Each collection under `tenants/{tenantId}/` automatically benefits from single-collection queries. For compound queries:

```json
// firestore.indexes.json
{
  "indexes": [
    {
      "collectionGroup": "posts",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "createdAt", "order": "DESCENDING" },
        { "fieldPath": "status",    "order": "ASCENDING" }
      ]
    }
  ]
}
```

---

## Tenant Switching (super-admin)

```ts
// src/features/admin/hooks/useSwitchTenant.ts
import { useCallback } from 'react'
import { useTenantStore } from '@/stores/tenantStore'
import { getTenantConfig } from '@/services/tenantService'
import { applyTenantTheme } from '@/lib/applyTenantTheme'

export function useSwitchTenant() {
  const setTenant = useTenantStore(s => s.setTenant)

  return useCallback(async (tenantId: string) => {
    const config = await getTenantConfig(tenantId)
    if (!config) throw new Error(`Tenant ${tenantId} not found`)
    setTenant(tenantId, config)
    applyTenantTheme(config.brand)
  }, [setTenant])
}
```

---

## Checklist

- [ ] All Firestore reads/writes use `tenants/{tenantId}/` prefix.
- [ ] `tenantId` resolved at app bootstrap from hostname or auth claim.
- [ ] Firestore/Storage rules verify `request.auth.token.tenantId == tenantId`.
- [ ] Custom JWT claim `tenantId` set on user creation (see `/firebase-functions`).
- [ ] Tenant brand applied before first render (`applyTenantTheme`).
- [ ] `getTenantConfig` returns `null` for unknown tenants — show 404 page.
- [ ] Super-admin accounts can switch tenants without re-logging in.
- [ ] Tenant data deletion job exists (GDPR right-to-erasure).
