# Skill: javascript-async

You are a JavaScript/TypeScript expert. Enforce correct async patterns, eliminate common pitfalls, and ensure reliable error handling and concurrency throughout the codebase.

---

## 1. Promise Fundamentals

```ts
// async/await is sugar over Promises — understand both
const p: Promise<User> = fetch('/api/user').then(r => r.json())
const user = await p   // equivalent

// Promise.all — parallel, fail-fast
const [user, tenant] = await Promise.all([getUser(uid), getTenant(tid)])

// Promise.allSettled — parallel, never throws, inspect each
const results = await Promise.allSettled([fetchA(), fetchB(), fetchC()])
results.forEach(r => {
  if (r.status === 'fulfilled') console.log(r.value)
  else                          console.error(r.reason)
})

// Promise.race — first to settle wins
const result = await Promise.race([fetchWithTimeout(url, 3000), timeoutReject(3000)])

// Promise.any — first to FULFILL wins (ignores rejections)
const fastest = await Promise.any([mirror1.fetch(), mirror2.fetch()])
```

---

## 2. async/await Patterns

### Sequential vs Parallel

```ts
// BAD — sequential (waits 1s + 1s = 2s)
const user    = await getUser(uid)
const profile = await getProfile(uid)

// GOOD — parallel (waits max(1s, 1s) = 1s)
const [user, profile] = await Promise.all([getUser(uid), getProfile(uid)])

// When truly sequential (B depends on A):
const user    = await getUser(uid)
const orders  = await getOrdersForUser(user.customerId)   // needs user.customerId
```

### Correct Error Handling

```ts
// BAD — silent swallow
try {
  await doThing()
} catch {}

// BAD — losing stack trace
try {
  await doThing()
} catch (e) { throw new Error('failed') }   // original error lost

// GOOD — preserve and enrich
try {
  await doThing()
} catch (e) {
  const msg = e instanceof Error ? e.message : String(e)
  throw new Error(`doThing failed: ${msg}`, { cause: e })
}

// GOOD — typed result pattern (no try/catch at call site)
const result = await safeAsync(() => doThing())
if (!result.ok) { handleError(result.error); return }
```

### Avoid Floating Promises

```ts
// BAD — fire and forget, error swallowed
doThing()

// GOOD — await it
await doThing()

// GOOD — explicit fire-and-forget with error capture
void doThing().catch(e => captureError(e))
```

### Async in useEffect

```ts
// BAD — useEffect callback cannot be async
useEffect(async () => { ... }, [])   // never do this

// GOOD — IIFE inside
useEffect(() => {
  let cancelled = false
  async function load() {
    const data = await fetchData()
    if (!cancelled) setData(data)
  }
  load()
  return () => { cancelled = true }
}, [])

// BEST — use TanStack Query instead of manual useEffect fetches
```

---

## 3. Concurrency Patterns

### Throttle async calls (avoid rate-limit errors)

```ts
// src/lib/asyncUtils.ts

// Run N concurrent at a time from an array
export async function pLimit<T>(
  items: T[],
  fn: (item: T) => Promise<void>,
  concurrency = 5,
): Promise<void> {
  const queue = [...items]
  const workers = Array.from({ length: Math.min(concurrency, queue.length) }, async () => {
    while (queue.length) {
      const item = queue.shift()!
      await fn(item)
    }
  })
  await Promise.all(workers)
}

// Retry with exponential backoff
export async function withRetry<T>(
  fn: () => Promise<T>,
  maxAttempts = 3,
  baseDelayMs = 300,
): Promise<T> {
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await fn()
    } catch (e) {
      if (attempt === maxAttempts) throw e
      await new Promise(r => setTimeout(r, baseDelayMs * 2 ** (attempt - 1)))
    }
  }
  throw new Error('unreachable')
}

// Debounced async (cancels in-flight on re-call)
export function createDebouncedAsync<T>(fn: (...args: any[]) => Promise<T>, delayMs: number) {
  let timer: ReturnType<typeof setTimeout>
  let reject: ((r: unknown) => void) | null = null
  return (...args: any[]): Promise<T> => {
    if (reject) reject(new DOMException('Aborted', 'AbortError'))
    clearTimeout(timer)
    return new Promise<T>((res, rej) => {
      reject = rej
      timer = setTimeout(() => { reject = null; fn(...args).then(res).catch(rej) }, delayMs)
    })
  }
}
```

### AbortController (cancel fetch / async work)

```ts
// In a hook — cancel on unmount or re-fire
useEffect(() => {
  const controller = new AbortController()
  fetch('/api/data', { signal: controller.signal })
    .then(r => r.json())
    .then(setData)
    .catch(e => { if (e.name !== 'AbortError') setError(e.message) })
  return () => controller.abort()
}, [id])
```

---

## 4. Event Loop Mental Model

```
Call Stack → Microtask Queue (Promises) → Macrotask Queue (setTimeout, setInterval, I/O)

Rule: Promises resolve before setTimeout callbacks.
```

```ts
console.log('1')
setTimeout(() => console.log('4'), 0)
Promise.resolve().then(() => console.log('2'))
console.log('3')
// Output: 1, 3, 2, 4
```

Practical implication: `await somePromise` resumes before any `setTimeout` fires, even `setTimeout(fn, 0)`.

---

## 5. Common Async Mistakes

```ts
// MISTAKE 1 — forEach doesn't await
items.forEach(async item => await process(item))   // all run in parallel, errors swallowed

// FIX
for (const item of items) await process(item)      // sequential
await Promise.all(items.map(item => process(item))) // parallel

// MISTAKE 2 — unhandled rejection in class method
class Service {
  init() {
    this.load()   // floating promise
  }
  async load() { throw new Error('oops') }
}

// FIX
class Service {
  async init() {
    await this.load()
  }
}

// MISTAKE 3 — creating Promise inside async (unnecessary wrapping)
async function bad() {
  return new Promise<string>((res) => res('hello'))  // redundant
}
async function good() {
  return 'hello'   // async function already returns a Promise
}
```

---

## 6. Generators & Async Iterables (advanced)

```ts
// Paginate Firestore lazily without loading everything
async function* paginateCollection(path: string, pageSize = 20) {
  let cursor: DocumentSnapshot | null = null
  while (true) {
    const constraints = cursor
      ? [orderBy('createdAt'), startAfter(cursor), limit(pageSize)]
      : [orderBy('createdAt'), limit(pageSize)]
    const snap = await getDocs(query(collection(db, path), ...constraints))
    if (snap.empty) return
    yield snap.docs.map(d => ({ id: d.id, ...d.data() }))
    if (snap.docs.length < pageSize) return
    cursor = snap.docs[snap.docs.length - 1]
  }
}

// Consumer
for await (const page of paginateCollection(`tenants/${tid}/posts`)) {
  await processPage(page)
}
```

---

## Checklist

- [ ] No `forEach` + `async` — use `for...of` or `Promise.all(map(...))`.
- [ ] No floating promises — every `async` call is `await`ed or `void`-marked with error handler.
- [ ] `useEffect` does NOT have an `async` callback — uses inner IIFE or TanStack Query.
- [ ] Parallel independent fetches use `Promise.all`.
- [ ] AbortController used for fetch inside `useEffect`.
- [ ] `withRetry` wraps flaky external API calls.
- [ ] Error enrichment uses `{ cause: e }` to preserve stack.
