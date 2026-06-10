# Skill: state-management-advanced

You are a frontend architect. Apply these patterns for Zustand store design, React context, derived state, and cross-store coordination — keeping state minimal, predictable, and testable.

---

## Decision Tree: Where Does State Live?

```
Is the state local to one component?
  ├─ Yes → useState / useReducer
  └─ No → Is it server data (fetched async)?
             ├─ Yes → TanStack Query (single source of truth)
             └─ No → Is it needed across many components?
                        ├─ Yes → Zustand store slice
                        └─ Is it only a subtree? → React Context
```

**Common mistake:** putting server data in Zustand. TanStack Query IS the cache for server data. Zustand holds client-only state (auth user object, theme, UI state, tenant config).

---

## 1. Zustand Store Structure

```
src/stores/
├── authStore.ts         ← signed-in user + loading flag
├── tenantStore.ts       ← resolved tenant config + brand
├── notificationStore.ts ← toast queue (see /modals-notifications)
├── modalStore.ts        ← modal stack (see /modals-notifications)
├── uiStore.ts           ← sidebar open, global loading overlay
└── index.ts             ← re-exports all stores
```

---

## 2. Zustand Best Practices

### Slice Pattern (one concern per file)

```ts
// src/stores/uiStore.ts
import { create } from 'zustand'

interface UIState {
  sidebarOpen:    boolean
  globalLoading:  boolean
  setSidebarOpen: (open: boolean) => void
  toggleSidebar:  () => void
  setGlobalLoading: (loading: boolean) => void
}

export const useUIStore = create<UIState>()(set => ({
  sidebarOpen:      false,
  globalLoading:    false,
  setSidebarOpen:   open    => set({ sidebarOpen: open }),
  toggleSidebar:    ()      => set(s => ({ sidebarOpen: !s.sidebarOpen })),
  setGlobalLoading: loading => set({ globalLoading: loading }),
}))
```

### Selective Subscriptions (prevent unnecessary re-renders)

```ts
// BAD — re-renders on any store change
const { user, loading, setUser } = useAuthStore()

// GOOD — each selector re-renders only when its slice changes
const user    = useAuthStore(s => s.user)
const loading = useAuthStore(s => s.loading)
const setUser = useAuthStore(s => s.setUser)   // stable function reference

// GOOD — shallow equality for objects
import { useShallow } from 'zustand/react/shallow'
const { user, loading } = useAuthStore(useShallow(s => ({ user: s.user, loading: s.loading })))
```

### Persist Middleware (selective)

```ts
// Only persist what's safe to restore from storage
export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({ ... }),
    {
      name: 'auth-store',
      partialize: (s) => ({ user: s.user }),   // DON'T persist loading/callbacks
      version: 1,
      migrate: (persisted: any, version: number) => {
        if (version === 0) return { ...persisted, user: null }   // migration
        return persisted
      },
    },
  )
)
```

### Immer Middleware (for deep updates)

```ts
import { immer } from 'zustand/middleware/immer'

interface CartState {
  items: { id: string; qty: number }[]
  updateQty: (id: string, qty: number) => void
}

export const useCartStore = create<CartState>()(
  immer(set => ({
    items: [],
    updateQty: (id, qty) => set(state => {
      const item = state.items.find(i => i.id === id)
      if (item) item.qty = qty                   // mutate directly — Immer handles immutability
    }),
  }))
)
```

### Reading Store Outside React

```ts
// In event handlers, services, or non-component code
const uid = useAuthStore.getState().user?.uid
useAuthStore.getState().setUser(newUser)

// Subscribe without React
const unsub = useAuthStore.subscribe(state => {
  if (!state.user) redirectToLogin()
})
```

---

## 3. React Context (for subtree-scoped state)

Use Context for state that is:
- Scoped to a feature/route subtree (not global)
- Rarely changes (theme, locale, current feature config)

```ts
// src/features/editor/context/EditorContext.tsx
import { createContext, useContext, useReducer, type ReactNode } from 'react'

interface EditorState { isDirty: boolean; selectedBlockId: string | null }
type EditorAction =
  | { type: 'MARK_DIRTY' }
  | { type: 'SELECT_BLOCK'; id: string }
  | { type: 'CLEAR_SELECTION' }

function reducer(s: EditorState, a: EditorAction): EditorState {
  switch (a.type) {
    case 'MARK_DIRTY':      return { ...s, isDirty: true }
    case 'SELECT_BLOCK':    return { ...s, selectedBlockId: a.id }
    case 'CLEAR_SELECTION': return { ...s, selectedBlockId: null }
  }
}

const EditorContext = createContext<{
  state: EditorState
  dispatch: React.Dispatch<EditorAction>
} | null>(null)

export function EditorProvider({ children }: { children: ReactNode }) {
  const [state, dispatch] = useReducer(reducer, { isDirty: false, selectedBlockId: null })
  return <EditorContext.Provider value={{ state, dispatch }}>{children}</EditorContext.Provider>
}

export function useEditor() {
  const ctx = useContext(EditorContext)
  if (!ctx) throw new Error('useEditor must be used within EditorProvider')
  return ctx
}
```

---

## 4. Derived State

Never store derived state in Zustand. Compute it where it's used.

```ts
// BAD — derived value stored in store
setFullName: () => set(s => ({ fullName: `${s.firstName} ${s.lastName}` }))

// GOOD — computed at call site
const fullName = useAuthStore(s => s.user ? `${s.user.firstName} ${s.user.lastName}` : '')

// GOOD — memoized in component (when expensive)
const sortedItems = useMemo(
  () => [...items].sort((a, b) => a.createdAt - b.createdAt),
  [items],
)
```

---

## 5. Cross-Store Coordination

```ts
// When one action should affect multiple stores, use a service function
// NOT by importing one store inside another

// src/services/sessionService.ts
export async function endSession() {
  await logout()                                    // Firebase
  useAuthStore.getState().setUser(null)            // clear auth
  useNotificationStore.getState().showInfo('You have been signed out.')
}
```

---

## 6. Testing Zustand Stores

```ts
// tests/unit/stores/authStore.test.ts
import { beforeEach, describe, it, expect } from 'vitest'
import { useAuthStore } from '@/stores/authStore'
import type { AuthUser } from '@/types/user.types'

const mockUser: AuthUser = {
  uid: 'u1', email: 'a@b.com', displayName: 'Alice',
  photoURL: '', tenantId: 'tenant-a', roles: ['member'], emailVerified: true,
}

beforeEach(() => useAuthStore.setState({ user: null, loading: false }))

describe('authStore', () => {
  it('sets user', () => {
    useAuthStore.getState().setUser(mockUser)
    expect(useAuthStore.getState().user?.uid).toBe('u1')
  })

  it('clears user', () => {
    useAuthStore.setState({ user: mockUser })
    useAuthStore.getState().setUser(null)
    expect(useAuthStore.getState().user).toBeNull()
  })
})
```

---

## Checklist

- [ ] No server data in Zustand — TanStack Query owns it.
- [ ] All Zustand selectors are granular — not destructuring entire store.
- [ ] `useShallow` used when selecting multiple fields at once.
- [ ] `persist` uses `partialize` — no callbacks or large objects persisted.
- [ ] Context used for feature-subtree state — Zustand for truly global state.
- [ ] Cross-store coordination via service functions, not inter-store imports.
- [ ] Store files have unit tests that reset state in `beforeEach`.
