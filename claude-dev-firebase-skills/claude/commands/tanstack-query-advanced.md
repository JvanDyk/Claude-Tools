# Skill: tanstack-query-advanced

You are a data-fetching architect. Apply advanced TanStack Query v5 patterns for optimal caching, real-time sync with Firestore, background updates, and testing.

---

## Query Key Factory Pattern (mandatory)

Every feature defines its own key factory. This is the central contract for cache invalidation.

```ts
// src/features/users/queryKeys.ts
export const userKeys = {
  all:            ()                            => ['users']           as const,
  lists:          ()                            => ['users', 'list']   as const,
  list:           (tenantId: string)            => ['users', 'list', tenantId] as const,
  details:        ()                            => ['users', 'detail'] as const,
  detail:         (tenantId: string, uid: string)=> ['users', 'detail', tenantId, uid] as const,
  profile:        (tenantId: string, uid: string)=> ['users', 'profile', tenantId, uid] as const,
}

// src/features/posts/queryKeys.ts
export const postKeys = {
  all:    ()                           => ['posts']                      as const,
  list:   (tenantId: string)           => ['posts', 'list', tenantId]    as const,
  detail: (tenantId: string, id: string) => ['posts', 'detail', tenantId, id] as const,
  byTag:  (tenantId: string, tag: string)=> ['posts', 'tag', tenantId, tag]   as const,
}
```

---

## 1. Queries with Type Safety

```ts
// src/features/users/hooks/useUser.ts
import { useQuery } from '@tanstack/react-query'
import { userKeys } from '../queryKeys'
import { getUserProfile } from '@/services/userService'
import { useTenantStore } from '@/stores/tenantStore'

export function useUser(uid: string | undefined) {
  const tenantId = useTenantStore(s => s.tenantId)
  return useQuery({
    queryKey:  userKeys.detail(tenantId, uid!),
    queryFn:   () => getUserProfile(uid!, tenantId),
    enabled:   !!uid && !!tenantId,
    staleTime: 5 * 60_000,      // 5 min
    gcTime:    10 * 60_000,     // 10 min (was cacheTime in v4)
    retry: (count, err) => {
      // Don't retry on 404/403
      const status = (err as any)?.status
      if (status === 404 || status === 403) return false
      return count < 2
    },
  })
}
```

---

## 2. Infinite Query (Firestore cursor pagination)

```ts
// src/features/posts/hooks/useInfinitePosts.ts
import { useInfiniteQuery } from '@tanstack/react-query'
import { postKeys } from '../queryKeys'
import { getPosts } from '@/services/postService'

export function useInfinitePosts(tenantId: string) {
  return useInfiniteQuery({
    queryKey: postKeys.list(tenantId),
    queryFn:  ({ pageParam }) => getPosts(tenantId, { cursor: pageParam, limit: 20 }),
    initialPageParam: undefined as string | undefined,
    getNextPageParam: lastPage => lastPage.nextCursor,
    staleTime: 60_000,
  })
}

// In component
const { data, fetchNextPage, hasNextPage, isFetchingNextPage } = useInfinitePosts(tenantId)
const posts = data?.pages.flatMap(p => p.items) ?? []
```

---

## 3. Mutations with Optimistic Updates

```ts
// src/features/posts/hooks/useUpdatePost.ts
import { useMutation, useQueryClient } from '@tanstack/react-query'
import { postKeys } from '../queryKeys'
import { updatePost } from '@/services/postService'
import type { Post } from '@/types/post.types'

export function useUpdatePost(tenantId: string) {
  const qc = useQueryClient()

  return useMutation({
    mutationFn: ({ id, data }: { id: string; data: Partial<Post> }) =>
      updatePost(tenantId, id, data),

    // Optimistic update
    onMutate: async ({ id, data }) => {
      await qc.cancelQueries({ queryKey: postKeys.detail(tenantId, id) })
      const previous = qc.getQueryData<Post>(postKeys.detail(tenantId, id))
      qc.setQueryData<Post>(postKeys.detail(tenantId, id), old =>
        old ? { ...old, ...data } : old
      )
      return { previous, id }
    },

    // Rollback on error
    onError: (_, __, ctx) => {
      if (ctx?.previous) {
        qc.setQueryData(postKeys.detail(tenantId, ctx.id), ctx.previous)
      }
    },

    // Always refetch after settle
    onSettled: (_, __, { id }) => {
      qc.invalidateQueries({ queryKey: postKeys.detail(tenantId, id) })
      qc.invalidateQueries({ queryKey: postKeys.list(tenantId) })
    },
  })
}
```

---

## 4. Prefetching

```ts
// Prefetch on hover (before user clicks)
const qc = useQueryClient()
const prefetchUser = (uid: string) =>
  qc.prefetchQuery({
    queryKey: userKeys.detail(tenantId, uid),
    queryFn:  () => getUserProfile(uid, tenantId),
    staleTime: 5 * 60_000,
  })

// Prefetch in Next.js server component
import { dehydrate, HydrationBoundary, QueryClient } from '@tanstack/react-query'

export default async function UsersPage() {
  const qc = new QueryClient()
  await qc.prefetchQuery({ queryKey: userKeys.list(tenantId), queryFn: () => getUsers(tenantId) })
  return (
    <HydrationBoundary state={dehydrate(qc)}>
      <UserList />   {/* client component reads from pre-populated cache */}
    </HydrationBoundary>
  )
}
```

---

## 5. Firestore Real-Time with React Query

Bridge `onSnapshot` subscriptions into the Query cache:

```ts
// src/hooks/useFirestoreQuery.ts
import { useEffect } from 'react'
import { useQueryClient } from '@tanstack/react-query'
import { onSnapshot, type Query } from 'firebase/firestore'

export function useFirestoreQuery<T>(
  queryKey: readonly unknown[],
  firestoreQuery: Query,
  transform: (docs: any[]) => T[],
) {
  const qc = useQueryClient()

  useEffect(() => {
    return onSnapshot(firestoreQuery, snap => {
      const data = transform(snap.docs.map(d => ({ id: d.id, ...d.data() })))
      qc.setQueryData(queryKey, data)
    })
  }, [queryKey.join(','), qc])    // eslint-disable-line

  return qc.getQueryData<T[]>(queryKey)
}

// Usage
const posts = useFirestoreQuery(
  postKeys.list(tenantId),
  query(collection(db, `tenants/${tenantId}/posts`), orderBy('createdAt', 'desc'), limit(20)),
  docs => docs as Post[],
)
```

---

## 6. Global Query Client Config

```tsx
// src/app/providers.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime:          60_000,      // 1 min default
      gcTime:             5 * 60_000,  // 5 min
      retry:              2,
      refetchOnWindowFocus: true,
      refetchOnReconnect:   true,
    },
    mutations: {
      retry: 0,
    },
  },
})

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <QueryClientProvider client={queryClient}>
      {children}
      <ReactQueryDevtools initialIsOpen={false} buttonPosition="bottom-right" />
    </QueryClientProvider>
  )
}
```

---

## 7. Testing Queries and Mutations

```tsx
// src/test-utils/queryWrapper.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import type { PropsWithChildren } from 'react'

export function createQueryWrapper() {
  const qc = new QueryClient({
    defaultOptions: { queries: { retry: false }, mutations: { retry: false } },
  })
  return function Wrapper({ children }: PropsWithChildren) {
    return <QueryClientProvider client={qc}>{children}</QueryClientProvider>
  }
}

// Test
import { renderHook, waitFor } from '@testing-library/react'
import { useUsers } from './useUsers'

it('fetches users for tenant', async () => {
  const wrapper = createQueryWrapper()
  const { result } = renderHook(() => useUsers('tenant-a'), { wrapper })
  await waitFor(() => expect(result.current.isSuccess).toBe(true))
  expect(result.current.data).toHaveLength(2)
})

it('does not fetch when tenantId is empty', () => {
  const wrapper = createQueryWrapper()
  const { result } = renderHook(() => useUsers(''), { wrapper })
  expect(result.current.fetchStatus).toBe('idle')
})
```

---

## Checklist

- [ ] Query key factory file per feature — no inline string arrays.
- [ ] `enabled` guards on all queries that depend on auth/tenant state.
- [ ] `staleTime` set per query — no default 0 (causes constant refetch).
- [ ] Infinite queries use `getNextPageParam` returning `undefined` when exhausted.
- [ ] Mutations implement `onMutate` (optimistic) + `onError` (rollback) + `onSettled` (refetch).
- [ ] Prefetch on hover for detail pages.
- [ ] Firestore `onSnapshot` bridges into query cache with `setQueryData`.
- [ ] Tests use `createQueryWrapper` with `retry: false`.
