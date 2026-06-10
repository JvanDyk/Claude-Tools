# Skill: http-client

You are an API integration engineer. Implement a robust, typed HTTP client layer using native `fetch` — and optionally Axios — with interceptors, error handling, retries, and request cancellation.

---

## Choice: fetch vs Axios

| | `fetch` (native) | `axios` |
|---|---|---|
| Bundle size | 0 KB | ~14 KB |
| Interceptors | Manual | Built-in |
| Request cancellation | AbortController | CancelToken / AbortController |
| Auto JSON parse | Manual | Automatic |
| Response error detection | Manual (`!res.ok`) | Automatic (throws on 4xx/5xx) |
| **Recommendation** | Default choice | Use if interceptor middleware is heavy |

---

## 1. Core Fetch Client

```ts
// src/lib/httpClient.ts
import { auth } from '@/lib/firebase'
import { env } from '@/lib/env'

interface RequestOptions extends Omit<RequestInit, 'body'> {
  params?: Record<string, string | number | boolean | undefined>
  data?:   unknown
  timeout?: number
}

interface ApiResponse<T> {
  data: T
  status: number
  headers: Headers
}

class HttpError extends Error {
  constructor(
    public status: number,
    message: string,
    public body?: unknown,
  ) {
    super(message)
    this.name = 'HttpError'
  }
}

async function request<T>(
  path: string,
  { params, data, timeout = 15_000, ...init }: RequestOptions = {},
): Promise<ApiResponse<T>> {
  // Build URL with query params
  const url = new URL(path, env.NEXT_PUBLIC_API_URL)
  if (params) {
    Object.entries(params).forEach(([k, v]) => {
      if (v !== undefined) url.searchParams.set(k, String(v))
    })
  }

  // Get Firebase auth token
  const token = await auth.currentUser?.getIdToken()

  // AbortController for timeout
  const controller = new AbortController()
  const timer = setTimeout(() => controller.abort(), timeout)

  try {
    const res = await fetch(url.toString(), {
      ...init,
      signal: controller.signal,
      headers: {
        'Content-Type': 'application/json',
        Accept: 'application/json',
        ...(token ? { Authorization: `Bearer ${token}` } : {}),
        ...init.headers,
      },
      ...(data !== undefined ? { body: JSON.stringify(data) } : {}),
    })

    const body = res.status === 204 ? null : await res.json().catch(() => null)

    if (!res.ok) {
      throw new HttpError(
        res.status,
        body?.error ?? `HTTP ${res.status} ${res.statusText}`,
        body,
      )
    }

    return { data: (body?.data ?? body) as T, status: res.status, headers: res.headers }
  } catch (e) {
    if ((e as Error).name === 'AbortError') throw new HttpError(408, 'Request timed out')
    throw e
  } finally {
    clearTimeout(timer)
  }
}

export const http = {
  get:    <T>(path: string, opts?: RequestOptions)           => request<T>(path, { ...opts, method: 'GET' }),
  post:   <T>(path: string, data?: unknown, opts?: RequestOptions) => request<T>(path, { ...opts, method: 'POST', data }),
  put:    <T>(path: string, data?: unknown, opts?: RequestOptions) => request<T>(path, { ...opts, method: 'PUT',  data }),
  patch:  <T>(path: string, data?: unknown, opts?: RequestOptions) => request<T>(path, { ...opts, method: 'PATCH', data }),
  delete: <T>(path: string, opts?: RequestOptions)           => request<T>(path, { ...opts, method: 'DELETE' }),
}

export { HttpError }
```

---

## 2. Retry Wrapper

```ts
// src/lib/httpClient.ts (additions)
import { withRetry } from '@/lib/asyncUtils'

export async function httpWithRetry<T>(
  fn: () => Promise<ApiResponse<T>>,
  retries = 3,
): Promise<ApiResponse<T>> {
  return withRetry(fn, retries, 500)
}

// Usage — retry GET requests on network errors, not on 4xx
export const httpRetry = {
  get: <T>(path: string, opts?: RequestOptions) =>
    httpWithRetry(() => http.get<T>(path, opts)),
}
```

---

## 3. Request Cancellation

```ts
// src/lib/cancellableRequest.ts
export function createCancellableRequest<T>(fn: (signal: AbortSignal) => Promise<T>) {
  const controller = new AbortController()
  const promise    = fn(controller.signal)
  const cancel     = () => controller.abort()
  return { promise, cancel }
}
```

Usage in hook:
```ts
useEffect(() => {
  const { promise, cancel } = createCancellableRequest(signal =>
    http.get<User[]>('/api/users', { signal })
  )
  promise.then(r => setUsers(r.data)).catch(e => {
    if ((e as HttpError).status !== 408) setError(e.message)
  })
  return cancel
}, [])
```

---

## 4. TanStack Query + http client integration

```ts
// src/hooks/useUsers.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import { http, HttpError } from '@/lib/httpClient'
import type { User } from '@/types/user.types'

export const userKeys = {
  all:    ['users'] as const,
  list:   (tenantId: string) => ['users', tenantId] as const,
  detail: (tenantId: string, id: string) => ['users', tenantId, id] as const,
}

export function useUsers(tenantId: string) {
  return useQuery({
    queryKey: userKeys.list(tenantId),
    queryFn:  () => http.get<User[]>('/api/users', { params: { tenantId } }).then(r => r.data),
    staleTime: 60_000,
  })
}

export function useCreateUser() {
  const qc = useQueryClient()
  return useMutation({
    mutationFn: (data: CreateUserInput) => http.post<User>('/api/users', data).then(r => r.data),
    onSuccess:  (_, { tenantId }) => qc.invalidateQueries({ queryKey: userKeys.list(tenantId) }),
    onError:    (e: HttpError) => console.error(e.status, e.message),
  })
}
```

---

## 5. Axios Alternative Setup

```ts
// src/lib/axiosClient.ts — use only if you need interceptors or heavy middleware
import axios, { type AxiosInstance, type AxiosError } from 'axios'
import { auth } from '@/lib/firebase'
import { env } from '@/lib/env'

const axiosClient: AxiosInstance = axios.create({
  baseURL: env.NEXT_PUBLIC_API_URL,
  timeout: 15_000,
  headers: { 'Content-Type': 'application/json' },
})

// Request interceptor — attach Firebase token
axiosClient.interceptors.request.use(async config => {
  const token = await auth.currentUser?.getIdToken()
  if (token) config.headers.Authorization = `Bearer ${token}`
  return config
})

// Response interceptor — normalise errors
axiosClient.interceptors.response.use(
  res => res,
  (error: AxiosError) => {
    const status  = error.response?.status ?? 0
    const message = (error.response?.data as any)?.error ?? error.message
    return Promise.reject(Object.assign(new Error(message), { status }))
  },
)

export { axiosClient }
```

---

## 6. HTTP Error Handling in Components

```tsx
// src/hooks/useApiError.ts
import { HttpError } from '@/lib/httpClient'
import { useNotificationStore } from '@/stores/notificationStore'

export function useApiError() {
  const showError = useNotificationStore(s => s.showError)
  return (error: unknown) => {
    if (error instanceof HttpError) {
      if (error.status === 401) showError('Session expired. Please sign in again.')
      else if (error.status === 403) showError('You do not have permission to do that.')
      else if (error.status === 429) showError('Too many requests. Please slow down.')
      else showError(error.message)
    } else {
      showError('An unexpected error occurred.')
    }
  }
}
```

---

## 7. Testing HTTP Calls (MSW)

```ts
// tests/unit/mocks/handlers.ts
import { http as mswHttp, HttpResponse } from 'msw'

export const handlers = [
  mswHttp.get('/api/users', () =>
    HttpResponse.json({ data: [{ uid: '1', displayName: 'Alice' }] })
  ),
  mswHttp.post('/api/users', async ({ request }) => {
    const body = await request.json()
    return HttpResponse.json({ data: { uid: '2', ...body } }, { status: 201 })
  }),
  mswHttp.get('/api/users/999', () =>
    HttpResponse.json({ error: 'Not found' }, { status: 404 })
  ),
]

// Test
it('handles 404 gracefully', async () => {
  const { result } = renderHook(() => useUser('999'), { wrapper: QueryClientWrapper })
  await waitFor(() => expect(result.current.isError).toBe(true))
  expect(result.current.error.status).toBe(404)
})
```

---

## Checklist

- [ ] `http` client in `src/lib/httpClient.ts` — no raw `fetch` calls in components.
- [ ] Firebase auth token attached via `getIdToken()` before every request.
- [ ] `HttpError` class used — status code preserved for error handling.
- [ ] Timeout set (default 15 s) — no hanging requests.
- [ ] `useApiError` hook used in mutation `onError` callbacks.
- [ ] TanStack Query wraps all `http.get` calls — no bare `useEffect` fetches.
- [ ] MSW handlers cover happy path + 401 + 403 + 404 + 429 in tests.
- [ ] Cancellable requests used in `useEffect` when component may unmount.
