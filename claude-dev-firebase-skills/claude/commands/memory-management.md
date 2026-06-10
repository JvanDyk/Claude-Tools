# Skill: memory-management

You are a performance engineer eliminating memory leaks and preventing unnecessary re-renders in React + Firebase applications.

---

## 1. React Memory Leaks

### The Pattern: cleanup every subscription

```ts
// Every useEffect that sets up a subscription MUST return a cleanup function
useEffect(() => {
  // BAD — no cleanup
  const unsub = onSnapshot(query, snap => setData(...))

  // GOOD
  return unsub   // called on unmount or dependency change
}, [tenantId])
```

### Firebase Listener Cleanup

```ts
// src/hooks/useDocument.ts
import { useEffect, useState } from 'react'
import { onSnapshot, doc } from 'firebase/firestore'
import { db } from '@/lib/firebase'

export function useDocument<T>(path: string | null) {
  const [data, setData]   = useState<T | null>(null)
  const [loading, setLoading] = useState(true)
  const [error, setError]  = useState<Error | null>(null)

  useEffect(() => {
    if (!path) { setLoading(false); return }

    setLoading(true)
    const unsub = onSnapshot(
      doc(db, path),
      snap => {
        setData(snap.exists() ? ({ id: snap.id, ...snap.data() } as T) : null)
        setLoading(false)
      },
      err => { setError(err); setLoading(false) },
    )

    return unsub   // unsubscribes on unmount or path change
  }, [path])

  return { data, loading, error }
}
```

### Cancelled Async State Updates

```ts
// Prevent "Can't perform a React state update on an unmounted component"
useEffect(() => {
  let mounted = true
  fetchData().then(data => {
    if (mounted) setData(data)     // only update if still mounted
  })
  return () => { mounted = false }
}, [id])

// Better: use TanStack Query (handles this automatically)
```

---

## 2. Event Listener Cleanup

```ts
// Always remove event listeners
useEffect(() => {
  const handler = (e: KeyboardEvent) => { if (e.key === 'Escape') onClose() }
  document.addEventListener('keydown', handler)
  return () => document.removeEventListener('keydown', handler)
}, [onClose])

// Timer cleanup
useEffect(() => {
  const timer = setInterval(() => checkStatus(), 5000)
  return () => clearInterval(timer)
}, [])
```

---

## 3. React Re-Render Prevention

### Stable References with useCallback / useMemo

```tsx
// BAD — new function on every render causes child re-render
<DataTable onRowClick={(row) => navigate(`/users/${row.id}`)} />

// GOOD — stable reference
const handleRowClick = useCallback((row: User) => navigate(`/users/${row.id}`), [navigate])
<DataTable onRowClick={handleRowClick} />

// BAD — new array on every render
<Select options={['a', 'b', 'c'].map(v => ({ value: v, label: v }))} />

// GOOD — computed once
const options = useMemo(
  () => ['a', 'b', 'c'].map(v => ({ value: v, label: v })),
  [],
)
<Select options={options} />
```

### React.memo for Expensive Components

```tsx
// Only apply React.memo when:
// 1. Component renders frequently AND props rarely change
// 2. Component is expensive to render (large list rows, chart cells)
const PostCard = React.memo(function PostCard({ post }: { post: Post }) {
  return <article>...</article>
}, (prev, next) => prev.post.id === next.post.id && prev.post.updatedAt === next.post.updatedAt)
```

### Avoid Object/Array Creation in JSX

```tsx
// BAD — new object every render
<Input style={{ padding: 8, margin: 4 }} />
<Select options={[{ value: 'a', label: 'A' }]} />

// GOOD — stable reference outside component
const inputStyle  = { padding: 8, margin: 4 } as const
const selectOpts  = [{ value: 'a', label: 'A' }] as const

// GOOD — inside component: useMemo for dynamic values
const cardStyle = useMemo(() => ({ padding: compact ? 8 : 16 }), [compact])
```

---

## 4. Large List Rendering

### Virtualization (thousands of rows)

```bash
npm install @tanstack/react-virtual
```

```tsx
// src/components/organisms/VirtualList/VirtualList.tsx
import { useVirtualizer } from '@tanstack/react-virtual'
import { useRef } from 'react'

export function VirtualList<T>({ items, renderItem, estimatedSize = 60 }: {
  items: T[]
  renderItem: (item: T, index: number) => React.ReactNode
  estimatedSize?: number
}) {
  const parentRef = useRef<HTMLDivElement>(null)
  const virtualizer = useVirtualizer({
    count:         items.length,
    getScrollElement: () => parentRef.current,
    estimateSize:  () => estimatedSize,
    overscan:      5,
  })

  return (
    <div ref={parentRef} className="overflow-auto h-full">
      <div style={{ height: `${virtualizer.getTotalSize()}px`, position: 'relative' }}>
        {virtualizer.getVirtualItems().map(vItem => (
          <div
            key={vItem.key}
            style={{ position: 'absolute', top: 0, left: 0, width: '100%', transform: `translateY(${vItem.start}px)` }}
          >
            {renderItem(items[vItem.index], vItem.index)}
          </div>
        ))}
      </div>
    </div>
  )
}
```

---

## 5. Image / Media Memory

```tsx
// Revoke object URLs to prevent blob memory leaks
useEffect(() => {
  const url = URL.createObjectURL(file)
  setPreviewUrl(url)
  return () => URL.revokeObjectURL(url)  // cleanup on unmount or file change
}, [file])
```

---

## 6. Zustand Memory Hygiene

```ts
// Reset stores on logout to prevent data leakage between sessions
export async function endSession() {
  await logout()

  // Reset all stores to initial state
  useAuthStore.setState({ user: null, loading: false })
  useTenantStore.setState({ tenantId: '', config: null })
  useUIStore.setState({ sidebarOpen: false, globalLoading: false })

  // Clear TanStack Query cache
  queryClient.clear()

  // Clear persisted localStorage
  localStorage.removeItem('auth-store')
}
```

---

## 7. Detecting Leaks

```bash
# Chrome DevTools Memory tab
# 1. Take heap snapshot before action
# 2. Perform action (open/close modal, navigate away)
# 3. Take another snapshot
# 4. Compare — objects that grew are likely leaks

# React DevTools Profiler
# Look for: components that render without user interaction
# Flame chart: identify unexpectedly expensive renders
```

---

## Common Leak Sources Checklist

- [ ] Every `onSnapshot`, `onAuthStateChanged`, `onValue` (RTDB) subscription has cleanup.
- [ ] Every `addEventListener` has a matching `removeEventListener` in cleanup.
- [ ] Every `setInterval` / `setTimeout` cleared on unmount.
- [ ] No async state updates after unmount — use `mounted` flag or TanStack Query.
- [ ] Object URLs from `createObjectURL` revoked with `revokeObjectURL`.
- [ ] All stores reset to initial state on logout.
- [ ] TanStack Query cache cleared on logout.
- [ ] Large lists use `useVirtualizer` — never render thousands of DOM nodes.
- [ ] React.memo used on list item components when the list re-renders frequently.
