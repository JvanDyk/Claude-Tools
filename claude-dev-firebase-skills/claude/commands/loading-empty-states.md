# Skill: loading-empty-states

You are a UX engineer ensuring every data-fetching surface in the app has correct loading, empty, and error states. No blank white screens, no unhandled nulls.

---

## The Three States Rule

Every component that fetches data MUST handle:

| State | When | What to show |
|---|---|---|
| **Loading** | `isLoading === true` | Skeleton or spinner in the content shape |
| **Error** | `isError === true` | Error card with retry action |
| **Empty** | Data fetched, `data.length === 0` | Empty state illustration + CTA |

---

## 1. Loading States

### Use Skeletons for Layout-Holding Loads

```tsx
// src/components/atoms/Skeleton/SkeletonCard.tsx
import { Skeleton } from '@/components/atoms/Skeleton'

export function SkeletonCard() {
  return (
    <div className="rounded-xl border border-outline-variant p-4 flex flex-col gap-3">
      <div className="flex items-center gap-3">
        <Skeleton variant="circular" width="2.5rem" height="2.5rem" />
        <div className="flex-1 flex flex-col gap-1.5">
          <Skeleton width="60%" />
          <Skeleton width="40%" />
        </div>
      </div>
      <Skeleton variant="rectangular" height="6rem" />
      <div className="flex gap-2">
        <Skeleton width="30%" />
        <Skeleton width="20%" />
      </div>
    </div>
  )
}

export function SkeletonList({ count = 5 }: { count?: number }) {
  return (
    <div className="flex flex-col gap-3">
      {Array.from({ length: count }).map((_, i) => <SkeletonCard key={i} />)}
    </div>
  )
}

export function SkeletonTable({ rows = 5, cols = 4 }: { rows?: number; cols?: number }) {
  return (
    <div className="rounded-xl border border-outline-variant overflow-hidden">
      <div className="bg-surface-container px-4 py-3 flex gap-4">
        {Array.from({ length: cols }).map((_, i) => <Skeleton key={i} width={`${20 + i * 5}%`} />)}
      </div>
      {Array.from({ length: rows }).map((_, i) => (
        <div key={i} className="px-4 py-4 border-t border-outline-variant flex gap-4">
          {Array.from({ length: cols }).map((_, j) => <Skeleton key={j} width={`${15 + j * 7}%`} />)}
        </div>
      ))}
    </div>
  )
}
```

### Page-Level Spinner (only for initial full-page loads)

```tsx
// src/components/atoms/Spinner/Spinner.tsx
import { cn } from '@/lib/cn'

interface SpinnerProps { size?: 'sm' | 'md' | 'lg'; className?: string }

const sizes = { sm: 'h-4 w-4', md: 'h-8 w-8', lg: 'h-12 w-12' }

export function Spinner({ size = 'md', className }: SpinnerProps) {
  return (
    <span
      role="status"
      aria-label="Loading"
      className={cn(
        'inline-block rounded-full border-2 border-current border-t-transparent animate-spin text-primary',
        sizes[size], className,
      )}
    />
  )
}

export function FullPageSpinner() {
  return (
    <div className="fixed inset-0 bg-surface flex items-center justify-center z-50">
      <Spinner size="lg" />
    </div>
  )
}
```

---

## 2. Empty States

```tsx
// src/components/molecules/EmptyState/EmptyState.tsx
import { cn } from '@/lib/cn'
import { Button } from '@/components/atoms/Button'

interface EmptyStateProps {
  icon?: React.ReactNode
  title: string
  description?: string
  action?: { label: string; onClick: () => void }
  secondaryAction?: { label: string; onClick: () => void }
  className?: string
}

export function EmptyState({ icon, title, description, action, secondaryAction, className }: EmptyStateProps) {
  return (
    <div className={cn('flex flex-col items-center justify-center gap-4 py-16 px-4 text-center', className)}>
      {icon && (
        <div className="h-20 w-20 rounded-full bg-surface-container flex items-center justify-center text-on-surface-variant">
          <div className="h-10 w-10">{icon}</div>
        </div>
      )}
      <div className="flex flex-col gap-2 max-w-sm">
        <h3 className="text-title-large text-on-surface">{title}</h3>
        {description && <p className="text-body-medium text-on-surface-variant">{description}</p>}
      </div>
      {(action || secondaryAction) && (
        <div className="flex gap-3 flex-wrap justify-center">
          {action && <Button onClick={action.onClick}>{action.label}</Button>}
          {secondaryAction && <Button variant="outlined" onClick={secondaryAction.onClick}>{secondaryAction.label}</Button>}
        </div>
      )}
    </div>
  )
}
```

---

## 3. Error States

```tsx
// src/components/molecules/ErrorState/ErrorState.tsx
import { AlertCircle, RefreshCw } from 'lucide-react'
import { Button } from '@/components/atoms/Button'

interface ErrorStateProps {
  title?: string
  message?: string
  onRetry?: () => void
  compact?: boolean
}

export function ErrorState({ title = 'Something went wrong', message, onRetry, compact }: ErrorStateProps) {
  if (compact) return (
    <div className="flex items-center gap-3 p-4 rounded-lg bg-error-container text-on-error-container">
      <AlertCircle className="h-5 w-5 shrink-0" />
      <p className="text-body-medium flex-1">{title}</p>
      {onRetry && <button onClick={onRetry} className="text-label-medium hover:underline">Retry</button>}
    </div>
  )

  return (
    <div className="flex flex-col items-center gap-4 py-16 px-4 text-center">
      <div className="h-20 w-20 rounded-full bg-error-container flex items-center justify-center">
        <AlertCircle className="h-10 w-10 text-error" />
      </div>
      <div className="flex flex-col gap-2 max-w-sm">
        <h3 className="text-title-large text-on-surface">{title}</h3>
        {message && <p className="text-body-medium text-on-surface-variant">{message}</p>}
      </div>
      {onRetry && (
        <Button variant="tonal" onClick={onRetry}>
          <RefreshCw className="h-4 w-4" /> Try again
        </Button>
      )}
    </div>
  )
}
```

---

## 4. Async State Wrapper Hook

```tsx
// src/hooks/useAsyncState.ts
import { type UseQueryResult } from '@tanstack/react-query'

interface AsyncStateResult<T> {
  loading: boolean
  error: string | null
  empty: boolean
  data: T[]
}

export function useAsyncState<T>(query: UseQueryResult<T[]>): AsyncStateResult<T> {
  return {
    loading: query.isLoading,
    error:   query.isError ? (query.error as Error).message : null,
    empty:   !query.isLoading && !query.isError && (query.data?.length ?? 0) === 0,
    data:    query.data ?? [],
  }
}
```

Usage:
```tsx
const { loading, error, empty, data } = useAsyncState(useQuery({ queryKey: [...], queryFn: ... }))

if (loading) return <SkeletonList count={5} />
if (error)   return <ErrorState message={error} onRetry={refetch} />
if (empty)   return <EmptyState title="No items yet" action={{ label: 'Add first item', onClick: openModal }} />
return <ItemList items={data} />
```

---

## 5. Suspense Boundaries (Next.js Server Components)

```tsx
// src/app/(protected)/dashboard/page.tsx
import { Suspense } from 'react'
import { SkeletonList } from '@/components/atoms/Skeleton'
import { UserList } from '@/components/organisms/UserList'

export default function DashboardPage() {
  return (
    <main>
      <h1 className="text-headline-medium mb-6">Dashboard</h1>
      <Suspense fallback={<SkeletonList count={5} />}>
        <UserList />
      </Suspense>
    </main>
  )
}
```

---

## Checklist

- [ ] Every list/table has loading skeleton, error state, and empty state.
- [ ] Skeletons match the shape of the real content (no generic grey box).
- [ ] Empty states have a CTA (add first item, invite someone, etc.).
- [ ] Error states have a retry button wired to `refetch`.
- [ ] `FullPageSpinner` only used for initial auth loading — not data fetching.
- [ ] Next.js Suspense boundaries wrap server components that fetch data.
- [ ] `useAsyncState` used to destructure TanStack Query results uniformly.
