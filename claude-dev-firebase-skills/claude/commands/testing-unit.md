# Skill: testing-unit

You are a QA engineer writing unit tests for React components, hooks, and utility functions using Vitest and React Testing Library.

---

## Setup

```bash
npm install -D vitest @testing-library/react @testing-library/user-event @testing-library/jest-dom \
  jsdom @vitejs/plugin-react msw
```

```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'
import tsconfigPaths from 'vite-tsconfig-paths'

export default defineConfig({
  plugins: [react(), tsconfigPaths()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./tests/unit/setup.ts'],
    coverage: {
      reporter: ['text', 'lcov'],
      thresholds: { lines: 80, functions: 80, branches: 70 },
    },
  },
})
```

```ts
// tests/unit/setup.ts
import '@testing-library/jest-dom'
import { cleanup } from '@testing-library/react'
import { afterEach, vi } from 'vitest'

afterEach(cleanup)

// Mock Firebase
vi.mock('@/lib/firebase', () => ({
  auth:    { currentUser: null, onAuthStateChanged: vi.fn() },
  db:      {},
  storage: {},
}))
```

---

## Testing Atoms (pure components)

```tsx
// src/components/atoms/Button/Button.test.tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, it, expect, vi } from 'vitest'
import { Button } from './Button'

describe('Button', () => {
  it('renders children', () => {
    render(<Button>Click me</Button>)
    expect(screen.getByRole('button', { name: 'Click me' })).toBeInTheDocument()
  })

  it('calls onClick when clicked', async () => {
    const onClick = vi.fn()
    render(<Button onClick={onClick}>Go</Button>)
    await userEvent.click(screen.getByRole('button'))
    expect(onClick).toHaveBeenCalledOnce()
  })

  it('is disabled and shows spinner when loading', () => {
    render(<Button loading>Go</Button>)
    expect(screen.getByRole('button')).toBeDisabled()
  })

  it('applies variant styles', () => {
    render(<Button variant="outlined">Outlined</Button>)
    expect(screen.getByRole('button')).toHaveClass('border')
  })
})
```

---

## Testing Hooks

```ts
// src/hooks/useTheme.test.ts
import { renderHook, act } from '@testing-library/react'
import { describe, it, expect, beforeEach } from 'vitest'
import { useTheme } from './useTheme'

beforeEach(() => localStorage.clear())

describe('useTheme', () => {
  it('defaults to system', () => {
    const { result } = renderHook(() => useTheme())
    expect(result.current.theme).toBe('system')
  })

  it('persists theme to localStorage', () => {
    const { result } = renderHook(() => useTheme())
    act(() => result.current.setTheme('dark'))
    expect(localStorage.getItem('theme')).toBe('dark')
  })

  it('adds .dark class when theme is dark', () => {
    renderHook(() => useTheme())
    act(() => {})
    // After setting dark theme, html should have .dark
  })
})
```

---

## Testing with MSW (API mocking)

```ts
// tests/unit/mocks/handlers.ts
import { http, HttpResponse } from 'msw'

export const handlers = [
  http.get('/api/users/:id', ({ params }) => {
    return HttpResponse.json({ data: { id: params.id, displayName: 'Test User' } })
  }),
  http.put('/api/users/:id', async ({ request }) => {
    const body = await request.json()
    return HttpResponse.json({ data: body })
  }),
]
```

```ts
// tests/unit/setup.ts (additions)
import { setupServer } from 'msw/node'
import { handlers } from './mocks/handlers'

const server = setupServer(...handlers)
beforeAll(() => server.listen())
afterEach(() => server.resetHandlers())
afterAll(() => server.close())
```

---

## Testing Forms

```tsx
// src/features/auth/components/LoginForm/LoginForm.test.tsx
import { render, screen, waitFor } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { vi, describe, it, expect } from 'vitest'
import { LoginForm } from './LoginForm'

const mockPush = vi.fn()
vi.mock('next/navigation', () => ({ useRouter: () => ({ push: mockPush }) }))
vi.mock('@/services/authService', () => ({
  signIn: vi.fn().mockResolvedValue({ uid: 'test-uid' }),
}))

describe('LoginForm', () => {
  it('submits with valid credentials', async () => {
    render(<LoginForm />)
    await userEvent.type(screen.getByLabelText(/email/i), 'user@test.com')
    await userEvent.type(screen.getByLabelText(/password/i), 'Password1!')
    await userEvent.click(screen.getByRole('button', { name: /sign in/i }))
    await waitFor(() => expect(mockPush).toHaveBeenCalledWith('/dashboard'))
  })

  it('shows validation error for invalid email', async () => {
    render(<LoginForm />)
    await userEvent.type(screen.getByLabelText(/email/i), 'not-an-email')
    await userEvent.click(screen.getByRole('button', { name: /sign in/i }))
    expect(await screen.findByText(/invalid email/i)).toBeInTheDocument()
  })
})
```

---

## Testing Utilities

```ts
// src/lib/firebaseErrors.test.ts
import { describe, it, expect } from 'vitest'
import { FirebaseError } from 'firebase/app'
import { mapAuthError } from './firebaseErrors'

describe('mapAuthError', () => {
  it('maps known codes to friendly messages', () => {
    const err = new FirebaseError('auth/wrong-password', 'Wrong password')
    expect(mapAuthError(err)).toBe('Incorrect password.')
  })

  it('returns fallback for unknown codes', () => {
    const err = new FirebaseError('auth/unknown-code', 'Unknown')
    expect(mapAuthError(err)).toContain('Authentication error')
  })

  it('handles non-Firebase errors', () => {
    expect(mapAuthError(new Error('network'))).toBe('An unexpected error occurred.')
  })
})
```

---

## Testing Zustand Stores

```ts
// src/stores/authStore.test.ts
import { beforeEach, describe, it, expect } from 'vitest'
import { useAuthStore } from './authStore'

const mockUser = {
  uid: 'u1', email: 'a@b.com', displayName: 'Alice',
  photoURL: null, tenantId: 'tenant-a', roles: ['member'] as const, emailVerified: true,
}

beforeEach(() => {
  useAuthStore.setState({ user: null, loading: false })
})

describe('authStore', () => {
  it('sets user', () => {
    useAuthStore.getState().setUser(mockUser)
    expect(useAuthStore.getState().user?.uid).toBe('u1')
  })
  it('clears user on setUser(null)', () => {
    useAuthStore.setState({ user: mockUser })
    useAuthStore.getState().setUser(null)
    expect(useAuthStore.getState().user).toBeNull()
  })
})
```

---

## Testing TanStack Query Hooks

```ts
// src/test-utils/queryWrapper.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import type { PropsWithChildren } from 'react'

export function createQueryWrapper() {
  const qc = new QueryClient({
    defaultOptions: { queries: { retry: false }, mutations: { retry: false } },
  })
  const Wrapper = ({ children }: PropsWithChildren) => (
    <QueryClientProvider client={qc}>{children}</QueryClientProvider>
  )
  return { qc, Wrapper }
}

// Test
import { renderHook, waitFor } from '@testing-library/react'
import { useUsers } from '@/features/users/hooks/useUsers'
import { http, HttpResponse } from 'msw'

it('fetches users', async () => {
  server.use(http.get('/api/users', () => HttpResponse.json({ data: [{ uid: '1', displayName: 'Alice' }] })))
  const { Wrapper } = createQueryWrapper()
  const { result } = renderHook(() => useUsers('tenant-a'), { wrapper: Wrapper })
  await waitFor(() => expect(result.current.isSuccess).toBe(true))
  expect(result.current.data).toHaveLength(1)
})

it('does not fetch when tenantId is missing', () => {
  const { Wrapper } = createQueryWrapper()
  const { result } = renderHook(() => useUsers(''), { wrapper: Wrapper })
  expect(result.current.fetchStatus).toBe('idle')
})
```

---

## Testing Mutations with Optimistic Updates

```ts
it('optimistically updates post on mutation', async () => {
  server.use(http.put('/api/posts/1', () => HttpResponse.json({ data: { id: '1', title: 'Updated' } })))
  const { qc, Wrapper } = createQueryWrapper()
  qc.setQueryData(postKeys.detail('tenant-a', '1'), { id: '1', title: 'Original' })

  const { result } = renderHook(() => useUpdatePost('tenant-a'), { wrapper: Wrapper })
  act(() => result.current.mutate({ id: '1', data: { title: 'Updated' } }))

  // Check optimistic update applied immediately
  expect(qc.getQueryData(postKeys.detail('tenant-a', '1'))).toMatchObject({ title: 'Updated' })
  await waitFor(() => expect(result.current.isSuccess).toBe(true))
})
```

---

## Coverage Targets

| Layer | Target |
|---|---|
| Atoms | 90% line coverage |
| Molecules | 85% |
| Hooks | 80% |
| Utilities / lib | 95% |
| Services | 70% (integration tests cover the rest) |

---

## Checklist

- [ ] `vitest.config.ts` with jsdom environment and coverage thresholds.
- [ ] Firebase SDK mocked in `tests/unit/setup.ts`.
- [ ] MSW handlers for all Cloud Function endpoints.
- [ ] Every atom has a test file.
- [ ] Form tests cover submit, validation errors, and error states.
- [ ] Hook tests use `renderHook` + `act`.
- [ ] Coverage meets thresholds — CI fails below them.
- [ ] Zustand stores have unit tests with `beforeEach` state reset.
- [ ] Query hook tests use `createQueryWrapper` with `retry: false`.
- [ ] Mutation tests verify optimistic update and rollback.
