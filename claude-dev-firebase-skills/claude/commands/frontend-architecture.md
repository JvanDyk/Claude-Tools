# Skill: frontend-architecture

You are a senior React architect. Apply these patterns to the current project for state management, routing, data fetching, and error boundaries.

---

## Technology Choices

| Concern | Library | Why |
|---|---|---|
| State (server) | TanStack Query v5 | cache, background refetch, optimistic updates |
| State (client/global) | Zustand | tiny, no boilerplate, slice pattern |
| Forms | React Hook Form + Zod | perf, validation, type-safe schemas |
| Routing (SPA) | React Router v6 | code-split by route |
| Routing (SSR) | Next.js App Router | server components, streaming |
| HTTP | native `fetch` + TanStack Query | no extra layer needed |
| Firebase | Firebase JS SDK v10+ | modular tree-shakeable imports |

---

## State Architecture

### When to use what

```
UI state (open/closed, selected tab)  → local useState
Derived UI state                      → useMemo / useCallback
Cross-component UI state              → Zustand slice
Server data (read)                    → TanStack Query
Server mutations                      → TanStack Mutation + optimistic update
Auth state                            → Zustand authStore (seeded from Firebase onAuthStateChanged)
Tenant config                         → Zustand tenantStore
```

### Zustand Slice Pattern

```ts
// src/stores/authStore.ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'
import type { AuthUser } from '@/types/user.types'

interface AuthState {
  user: AuthUser | null
  loading: boolean
  setUser: (user: AuthUser | null) => void
  setLoading: (loading: boolean) => void
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({
      user: null,
      loading: true,
      setUser: (user) => set({ user }),
      setLoading: (loading) => set({ loading }),
    }),
    { name: 'auth-store', partialize: (s) => ({ user: s.user }) },
  )
)
```

### TanStack Query Setup

```tsx
// src/app/providers.tsx
'use client'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'
import { useState } from 'react'

export function Providers({ children }: { children: React.ReactNode }) {
  const [client] = useState(() => new QueryClient({
    defaultOptions: {
      queries: { staleTime: 60_000, retry: 2 },
    },
  }))
  return (
    <QueryClientProvider client={client}>
      {children}
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  )
}
```

---

## Data Fetching Patterns

### Service Layer (thin wrapper over Firebase/API)

```ts
// src/services/userService.ts
import { db } from '@/lib/firebase'
import { doc, getDoc } from 'firebase/firestore'
import type { UserProfile } from '@/types/user.types'

export async function getUserProfile(uid: string, tenantId: string): Promise<UserProfile> {
  const snap = await getDoc(doc(db, `tenants/${tenantId}/users/${uid}`))
  if (!snap.exists()) throw new Error('User not found')
  return { id: snap.id, ...snap.data() } as UserProfile
}
```

### React Query Hook

```ts
// src/hooks/useUserProfile.ts
import { useQuery } from '@tanstack/react-query'
import { getUserProfile } from '@/services/userService'
import { useAuthStore } from '@/stores/authStore'
import { useTenantStore } from '@/stores/tenantStore'

export function useUserProfile() {
  const uid = useAuthStore(s => s.user?.uid)
  const tenantId = useTenantStore(s => s.tenantId)
  return useQuery({
    queryKey: ['user-profile', tenantId, uid],
    queryFn: () => getUserProfile(uid!, tenantId!),
    enabled: !!uid && !!tenantId,
  })
}
```

---

## Routing (Next.js App Router)

```
src/app/
├── (auth)/
│   ├── login/page.tsx
│   ├── register/page.tsx
│   └── forgot-password/page.tsx
├── (protected)/
│   ├── layout.tsx           ← AuthGuard wrapper
│   ├── dashboard/page.tsx
│   └── settings/page.tsx
├── (marketing)/
│   ├── page.tsx             ← landing
│   └── pricing/page.tsx
├── api/
│   └── webhooks/route.ts
├── layout.tsx               ← root layout (Providers, fonts)
└── not-found.tsx
```

### Auth Guard (Next.js)

```tsx
// src/app/(protected)/layout.tsx
'use client'
import { useEffect } from 'react'
import { useRouter } from 'next/navigation'
import { useAuthStore } from '@/stores/authStore'

export default function ProtectedLayout({ children }: { children: React.ReactNode }) {
  const { user, loading } = useAuthStore()
  const router = useRouter()

  useEffect(() => {
    if (!loading && !user) router.replace('/login')
  }, [user, loading, router])

  if (loading) return <FullPageSpinner />
  if (!user) return null
  return <>{children}</>
}
```

---

## Error Boundaries

```tsx
// src/components/organisms/ErrorBoundary/ErrorBoundary.tsx
import { Component, type ErrorInfo, type ReactNode } from 'react'

interface Props { children: ReactNode; fallback?: ReactNode }
interface State { hasError: boolean; error?: Error }

export class ErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error }
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    console.error('[ErrorBoundary]', error, info)
    // Send to monitoring (Sentry, etc.)
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback ?? (
        <div role="alert" className="p-8 text-center">
          <p className="text-headline-small text-error mb-4">Something went wrong.</p>
          <button className="text-primary" onClick={() => this.setState({ hasError: false })}>
            Try again
          </button>
        </div>
      )
    }
    return this.props.children
  }
}
```

---

## Code Splitting

- Route-level: Next.js handles this automatically with App Router.
- SPA: `React.lazy` + `Suspense` per route and heavy feature.
- Heavy libraries (charts, editors, PDF): always lazy-loaded.

```tsx
const HeavyChart = React.lazy(() => import('@/components/organisms/HeavyChart'))

<Suspense fallback={<Spinner />}>
  <HeavyChart />
</Suspense>
```

---

## Checklist

- [ ] All server data through TanStack Query — no raw `useEffect` fetches.
- [ ] Global state only in Zustand slices — no prop drilling beyond 2 levels.
- [ ] Service layer exists between components and Firebase SDK.
- [ ] Auth guard on all protected routes.
- [ ] `ErrorBoundary` wraps each major section/route.
- [ ] Heavy components are lazy loaded.
- [ ] Forms use React Hook Form + Zod schema.
