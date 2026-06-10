# Skill: performance-optimization

You are a performance engineer auditing and optimising a Next.js + Firebase application for Core Web Vitals, bundle size, and runtime efficiency.

---

## Audit First

```bash
# Build analysis
ANALYZE=true npm run build
# (requires @next/bundle-analyzer in next.config.ts)

# Lighthouse CLI
npx lighthouse http://localhost:3000 --output html --view

# React DevTools Profiler — record and identify expensive re-renders
```

---

## 1. Bundle Size

### Bundle Analyzer Setup

```ts
// next.config.ts
import withBundleAnalyzer from '@next/bundle-analyzer'

const withAnalyzer = withBundleAnalyzer({ enabled: process.env.ANALYZE === 'true' })
export default withAnalyzer({ /* next config */ })
```

```bash
npm install -D @next/bundle-analyzer
```

### Rules
- Initial JS payload < 200 KB gzipped.
- Split large third-party libs into separate chunks.
- Never import an entire icon library — import individual icons only.
- Firebase: use modular SDK (`firebase/app`, `firebase/auth`) — never `import firebase from 'firebase'`.

### Dynamic imports for heavy modules

```tsx
// Lazy-load heavy features
const RichEditor   = dynamic(() => import('@/components/organisms/RichEditor'), { ssr: false })
const ChartsModule = dynamic(() => import('@/components/organisms/Charts'),     { ssr: false })
const PDFViewer    = dynamic(() => import('@/components/organisms/PDFViewer'),  { ssr: false })
```

---

## 2. React Performance

### Memo patterns

```tsx
// Memoize expensive child components
const ExpensiveRow = React.memo(function ExpensiveRow({ item }: { item: Item }) {
  return <tr>...</tr>
})

// Memoize derived data
const sortedItems = useMemo(
  () => [...items].sort((a, b) => a.name.localeCompare(b.name)),
  [items],
)

// Stable callbacks
const handleDelete = useCallback((id: string) => {
  mutate(id)
}, [mutate])
```

### Avoid Re-Render Anti-Patterns

```tsx
// BAD — new object on every render
<Component style={{ margin: 16 }} />

// GOOD — stable reference
const style = { margin: 16 } as const
<Component style={style} />

// BAD — inline function
<Button onClick={() => doThing(id)} />

// GOOD — useCallback
const handleClick = useCallback(() => doThing(id), [id])
<Button onClick={handleClick} />
```

### Zustand selector granularity

```ts
// BAD — re-renders on any store change
const store = useAuthStore()
const user = store.user

// GOOD — only re-renders when `user` changes
const user = useAuthStore(s => s.user)
```

---

## 3. Image Optimisation

```tsx
// next.config.ts
images: {
  formats: ['image/avif', 'image/webp'],
  minimumCacheTTL: 60,
  deviceSizes: [640, 750, 828, 1080, 1200, 1920],
  imageSizes: [16, 32, 48, 64, 96, 128, 256, 384],
  remotePatterns: [
    { protocol: 'https', hostname: 'firebasestorage.googleapis.com' },
    { protocol: 'https', hostname: 'lh3.googleusercontent.com' },
  ],
},
```

```tsx
// Hero images: priority + explicit size
<Image src={hero.url} alt={hero.alt} width={1200} height={600} priority quality={85} />

// Content images: lazy + sizes
<Image
  src={post.coverImage} alt={post.title}
  fill className="object-cover"
  sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
/>
```

---

## 4. TanStack Query Optimisations

```ts
// Prefetch on hover — data ready before user clicks
const qc = useQueryClient()
const prefetch = () => qc.prefetchQuery({ queryKey: ['user', id], queryFn: () => getUser(id) })

// Background refetch on window focus (default enabled)
// Deduplicated requests — multiple components using same queryKey share one request

// Optimistic updates
const mutation = useMutation({
  mutationFn: updatePost,
  onMutate: async (newData) => {
    await qc.cancelQueries({ queryKey: ['posts', newData.id] })
    const previous = qc.getQueryData(['posts', newData.id])
    qc.setQueryData(['posts', newData.id], newData)
    return { previous }
  },
  onError: (_err, _vars, ctx) => {
    qc.setQueryData(['posts', ctx?.previous?.id], ctx?.previous)
  },
  onSettled: (_, __, vars) => qc.invalidateQueries({ queryKey: ['posts', vars.id] }),
})
```

---

## 5. Firestore Query Efficiency

```ts
// BAD — reads entire collection
const all = await getDocs(collection(db, `tenants/${tid}/posts`))

// GOOD — compound query with index
const recent = await getDocs(query(
  collection(db, `tenants/${tid}/posts`),
  where('status', '==', 'published'),
  orderBy('createdAt', 'desc'),
  limit(20),
))

// Avoid onSnapshot on large collections — use for small, frequently changing data only
// Batch writes to stay under 1 write/sec limit per document
```

---

## 6. Font Loading

```tsx
// src/app/layout.tsx
import { Roboto } from 'next/font/google'

const roboto = Roboto({
  subsets: ['latin'],
  weight: ['300', '400', '500', '700'],
  variable: '--font-sans',
  display: 'swap',   // prevent FOIT
  preload: true,
})
```

---

## 7. Third-Party Scripts

```tsx
// Use next/script for non-critical third-party scripts
import Script from 'next/script'

<Script src="https://analytics.example.com/script.js" strategy="lazyOnload" />
<Script src="https://widget.example.com/embed.js" strategy="afterInteractive" />
```

---

## Core Web Vitals Targets & Fixes

| Metric | Target | Common fix |
|---|---|---|
| LCP | < 2.5 s | `priority` on hero image; preload fonts; reduce TTFB |
| CLS | < 0.1 | Size all images/embeds; don't inject content above fold |
| INP | < 200 ms | Debounce inputs; defer non-critical JS; use `startTransition` |
| TTFB | < 600 ms | Enable SSG/ISR for static pages; CDN cache headers |

```tsx
// startTransition for non-urgent state updates
import { startTransition } from 'react'
startTransition(() => { setSearchQuery(value) })
```

---

## Checklist

- [ ] Bundle analyzer run — no unexpectedly large chunks.
- [ ] Initial JS < 200 KB gzipped.
- [ ] All heavy components dynamically imported.
- [ ] Hero images have `priority`.
- [ ] All images have explicit width/height or use `fill` with `sizes`.
- [ ] Zustand selectors are granular (not reading whole store).
- [ ] `useMemo`/`useCallback` on expensive computations and stable callbacks.
- [ ] TanStack Query uses optimistic updates for mutations.
- [ ] Firestore queries always use `limit()`.
- [ ] Fonts loaded with `next/font` and `display: 'swap'`.
- [ ] Lighthouse Performance ≥ 90.
