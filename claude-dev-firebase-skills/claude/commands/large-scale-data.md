# Skill: large-scale-data

You are a performance engineer handling large datasets: infinite scroll, cursor-based Firestore pagination, virtual rendering for millions of rows, lazy loading, and efficient Firestore query patterns.

---

## Core Principle

> **Never load all records.** Paginate at the data layer (Firestore cursors), render only visible rows (virtualisation), and load the next page only when the user reaches the bottom (IntersectionObserver).

---

## 1. Firestore Cursor Pagination Service

```ts
// apps/web/src/services/paginationService.ts
import {
  collection, query, orderBy, startAfter, limit, getDocs, onSnapshot,
  type QueryDocumentSnapshot, type QueryConstraint,
} from 'firebase/firestore'
import { db } from '@/lib/firebase'

export interface Page<T> {
  items:      T[]
  nextCursor: QueryDocumentSnapshot | null
  hasMore:    boolean
}

export async function fetchPage<T>(
  collectionPath: string,
  {
    pageSize   = 20,
    cursor,
    constraints = [],
    orderByField = 'createdAt',
    orderDirection = 'desc' as 'asc' | 'desc',
  }: {
    pageSize?:   number
    cursor?:     QueryDocumentSnapshot | null
    constraints?: QueryConstraint[]
    orderByField?: string
    orderDirection?: 'asc' | 'desc'
  } = {},
): Promise<Page<T>> {
  const baseConstraints: QueryConstraint[] = [
    ...constraints,
    orderBy(orderByField, orderDirection),
    ...(cursor ? [startAfter(cursor)] : []),
    limit(pageSize),
  ]
  const snap = await getDocs(query(collection(db, collectionPath), ...baseConstraints))
  const items = snap.docs.map(d => ({ id: d.id, ...d.data() } as T))
  return {
    items,
    hasMore:    snap.docs.length === pageSize,
    nextCursor: snap.docs[snap.docs.length - 1] ?? null,
  }
}
```

---

## 2. TanStack Query Infinite Query

```ts
// apps/web/src/hooks/useInfiniteCollection.ts
import { useInfiniteQuery } from '@tanstack/react-query'
import { type QueryConstraint, type QueryDocumentSnapshot } from 'firebase/firestore'
import { fetchPage } from '@/services/paginationService'

interface Options {
  collectionPath: string
  queryKey:       readonly unknown[]
  pageSize?:      number
  constraints?:   QueryConstraint[]
  orderByField?:  string
  orderDirection?:'asc' | 'desc'
  enabled?:       boolean
}

export function useInfiniteCollection<T>({
  collectionPath, queryKey, pageSize = 20, constraints = [],
  orderByField = 'createdAt', orderDirection = 'desc', enabled = true,
}: Options) {
  return useInfiniteQuery({
    queryKey,
    queryFn: ({ pageParam }) =>
      fetchPage<T>(collectionPath, {
        pageSize, constraints, orderByField, orderDirection,
        cursor: pageParam as QueryDocumentSnapshot | null,
      }),
    initialPageParam: null,
    getNextPageParam: (last) => last.hasMore ? last.nextCursor : undefined,
    enabled,
    staleTime: 60_000,
  })
}
```

Usage:
```ts
const { data, fetchNextPage, hasNextPage, isFetchingNextPage } =
  useInfiniteCollection<Post>({
    collectionPath: `tenants/${tenantId}/posts`,
    queryKey: ['posts', tenantId],
    pageSize: 20,
    constraints: [where('status', '==', 'published')],
  })

const posts = data?.pages.flatMap(p => p.items) ?? []
```

---

## 3. IntersectionObserver — Load Next Page on Scroll

```tsx
// apps/web/src/hooks/useInfiniteScroll.ts
import { useEffect, useRef, useCallback } from 'react'

export function useInfiniteScroll(
  onLoadMore: () => void,
  { enabled = true, rootMargin = '200px' } = {},
) {
  const sentinelRef = useRef<HTMLDivElement | null>(null)
  const observerRef = useRef<IntersectionObserver | null>(null)

  const setSentinel = useCallback((node: HTMLDivElement | null) => {
    observerRef.current?.disconnect()
    sentinelRef.current = node
    if (!node || !enabled) return

    observerRef.current = new IntersectionObserver(
      (entries) => { if (entries[0].isIntersecting) onLoadMore() },
      { rootMargin },
    )
    observerRef.current.observe(node)
  }, [enabled, onLoadMore, rootMargin])

  useEffect(() => () => observerRef.current?.disconnect(), [])

  return setSentinel
}
```

```tsx
// apps/web/src/components/organisms/InfiniteList/InfiniteList.tsx
import { useInfiniteScroll } from '@/hooks/useInfiniteScroll'
import { Spinner } from '@/components/atoms/Spinner'
import { EmptyState } from '@/components/molecules/EmptyState'
import { SkeletonCard } from '@/components/atoms/Skeleton'

interface InfiniteListProps<T> {
  items:          T[]
  renderItem:     (item: T) => React.ReactNode
  keyExtractor:   (item: T) => string
  onLoadMore:     () => void
  hasMore:        boolean
  loading:        boolean       // initial load
  loadingMore:    boolean       // next page load
  empty?:         React.ReactNode
  skeletonCount?: number
}

export function InfiniteList<T>({
  items, renderItem, keyExtractor, onLoadMore,
  hasMore, loading, loadingMore, empty, skeletonCount = 5,
}: InfiniteListProps<T>) {
  const sentinelRef = useInfiniteScroll(onLoadMore, { enabled: hasMore && !loadingMore })

  if (loading) return (
    <div className="flex flex-col gap-3">
      {Array.from({ length: skeletonCount }).map((_, i) => <SkeletonCard key={i} />)}
    </div>
  )

  if (!loading && items.length === 0) return <>{empty}</>

  return (
    <div className="flex flex-col gap-3">
      {items.map(item => <div key={keyExtractor(item)}>{renderItem(item)}</div>)}
      <div ref={sentinelRef} className="h-1" aria-hidden />
      {loadingMore && <div className="flex justify-center py-4"><Spinner size="sm" /></div>}
    </div>
  )
}
```

---

## 4. Virtual Rendering (10 000+ rows)

For tables or lists with thousands of items already in memory (after full load or search results):

```bash
npm install @tanstack/react-virtual
```

```tsx
// apps/web/src/components/organisms/VirtualTable/VirtualTable.tsx
import { useVirtualizer } from '@tanstack/react-virtual'
import { useRef } from 'react'
import { Skeleton } from '@/components/atoms/Skeleton'

interface Column<T> { key: string; header: string; width?: number; cell: (row: T) => React.ReactNode }

interface VirtualTableProps<T> {
  rows:            T[]
  columns:         Column<T>[]
  estimatedRowHeight?: number
  containerHeight?:   number
  loading?:        boolean
}

export function VirtualTable<T extends { id: string }>({
  rows, columns, estimatedRowHeight = 56, containerHeight = 600, loading,
}: VirtualTableProps<T>) {
  const parentRef = useRef<HTMLDivElement>(null)

  const virtualizer = useVirtualizer({
    count:           rows.length,
    getScrollElement:() => parentRef.current,
    estimateSize:    () => estimatedRowHeight,
    overscan:        5,
  })

  return (
    <div className="rounded-xl border border-outline-variant overflow-hidden">
      <table className="w-full border-collapse text-body-medium">
        <thead className="bg-surface-container sticky top-0 z-10">
          <tr>
            {columns.map(col => (
              <th key={col.key} className="px-4 py-3 text-left text-label-small text-on-surface-variant"
                style={col.width ? { width: col.width } : undefined}>
                {col.header}
              </th>
            ))}
          </tr>
        </thead>
      </table>
      <div ref={parentRef} style={{ height: containerHeight, overflowY: 'auto' }}>
        <div style={{ height: virtualizer.getTotalSize(), position: 'relative' }}>
          {virtualizer.getVirtualItems().map(vRow => {
            const row = rows[vRow.index]
            return (
              <div
                key={vRow.key}
                style={{ position: 'absolute', top: 0, left: 0, width: '100%', transform: `translateY(${vRow.start}px)`, height: vRow.size }}
                className="flex border-b border-outline-variant hover:bg-on-surface/4"
              >
                {columns.map(col => (
                  <div key={col.key} className="px-4 flex items-center" style={col.width ? { width: col.width } : { flex: 1 }}>
                    {loading ? <Skeleton height="1rem" width="80%" /> : col.cell(row)}
                  </div>
                ))}
              </div>
            )
          })}
        </div>
      </div>
    </div>
  )
}
```

---

## 5. Search + Filter Without Re-fetching All Data

```ts
// Client-side filter on already-loaded page (< 500 items in memory)
const filtered = useMemo(() =>
  items.filter(item =>
    item.title.toLowerCase().includes(search.toLowerCase()) &&
    (statusFilter === 'all' || item.status === statusFilter)
  ),
  [items, search, statusFilter],
)

// Server-side filter for large datasets: add Firestore constraints
const constraints = useMemo(() => [
  ...(statusFilter !== 'all' ? [where('status', '==', statusFilter)] : []),
  ...(tag ? [where('tags', 'array-contains', tag)] : []),
], [statusFilter, tag])

// When constraints change, reset to page 1 (infinite query handles this via queryKey)
```

---

## 6. Firestore Query Optimisations for Scale

```ts
// ─── Count queries (don't load all docs just to count) ────────────────────
import { getCountFromServer, query, collection, where } from 'firebase/firestore'

const q = query(collection(db, `tenants/${tid}/posts`), where('status', '==', 'published'))
const snapshot = await getCountFromServer(q)
const count = snapshot.data().count   // server-side count — no documents transferred

// ─── Partial reads with field masks ────────────────────────────────────────
// Note: field masks via REST API; with JS SDK select specific fields via
// a transform in the query result — not all fields need to be transferred
// For large documents (e.g. posts with long body), store a separate
// summary document or use excerpt field:
interface PostSummary { id: string; title: string; excerpt: string; authorName: string; createdAt: Timestamp }
// Query postSummaries/ collection — body lives in posts/ (separate doc)

// ─── Aggregate with Cloud Functions (pre-compute expensive counts) ─────────
// Store denormalised counts on parent doc:
await updateDoc(tenantRef, { postCount: increment(1) })
// Read postCount from tenant doc instead of querying all posts
```

---

## 7. Lazy Loading Routes and Components

```tsx
// Route-level — Next.js App Router handles automatically
// Component-level — dynamic import for heavy components

const RichTextEditor = dynamic(
  () => import('@/components/organisms/RichTextEditor').then(m => m.RichTextEditor),
  {
    loading: () => <Skeleton variant="rectangular" height="300px" />,
    ssr: false,
  }
)

const ChartsModule = dynamic(() => import('@/components/organisms/Charts'), { ssr: false })
const PDFViewer    = dynamic(() => import('@/components/organisms/PDFViewer'), { ssr: false })
const DataExporter = dynamic(() => import('@/features/export/components/DataExporter'), { ssr: false })
```

---

## 8. Pagination State Management

```ts
// apps/web/src/hooks/usePagedData.ts — for simple prev/next pagination (non-infinite)
import { useState, useCallback } from 'react'
import { type QueryDocumentSnapshot } from 'firebase/firestore'
import { fetchPage } from '@/services/paginationService'

export function usePagedData<T>(collectionPath: string, pageSize = 20) {
  const [pages, setPages]       = useState<T[][]>([])
  const [cursors, setCursors]   = useState<(QueryDocumentSnapshot | null)[]>([null])
  const [currentPage, setCurrent] = useState(0)
  const [loading, setLoading]   = useState(false)
  const [hasMore, setHasMore]   = useState(true)

  const loadPage = useCallback(async (pageIndex: number) => {
    setLoading(true)
    const result = await fetchPage<T>(collectionPath, { pageSize, cursor: cursors[pageIndex] ?? null })
    setPages(prev => { const next = [...prev]; next[pageIndex] = result.items; return next })
    if (result.nextCursor) setCursors(prev => { const next = [...prev]; next[pageIndex + 1] = result.nextCursor; return next })
    setHasMore(result.hasMore)
    setLoading(false)
  }, [collectionPath, pageSize, cursors])

  const next  = async () => { const next = currentPage + 1; await loadPage(next); setCurrent(next) }
  const prev  = ()       => { setCurrent(p => Math.max(0, p - 1)) }
  const items = pages[currentPage] ?? []

  return { items, next, prev, loading, hasMore, currentPage, loadPage: () => loadPage(currentPage) }
}
```

---

## Checklist

- [ ] Firestore queries always use `limit()` — no unbounded reads.
- [ ] Cursor-based pagination (not offset) — Firestore `startAfter()`.
- [ ] `useInfiniteCollection` + `useInfiniteScroll` for feed-style lists.
- [ ] `IntersectionObserver` loads next page 200 px before sentinel visible.
- [ ] `VirtualTable` used for any list > 500 items already in memory.
- [ ] `getCountFromServer` for count queries — never `getDocs().size`.
- [ ] Heavy components (editor, charts, PDF) are `dynamic()` imported.
- [ ] Search/filter adds Firestore constraints — does not load all documents.
- [ ] `compound index` added to `firestore.indexes.json` for every filtered+ordered query.
- [ ] Page size ≤ 50 — never load more than needed per request.
