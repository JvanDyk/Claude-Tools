# Skill: typescript-fundamentals

You are a TypeScript expert. Apply or enforce these patterns in the current codebase. Reference this skill whenever writing types, generics, or utility types for the project.

---

## Core Principles

1. **Strict mode always** — `"strict": true` in `tsconfig.json`.
2. **Types describe shapes; code describes behaviour** — keep them separate.
3. **Prefer `interface` for object shapes** — use `type` for unions, intersections, mapped types.
4. **No `any`** — use `unknown` + type narrowing, or be explicit with generics.
5. **Import types separately** — `import type { Foo } from './foo'`.

---

## 1. Fundamental Type Patterns

### Discriminated Unions (replace boolean flags)

```ts
// BAD
interface Result { success: boolean; data?: User; error?: string }

// GOOD — compiler knows data is present when success=true
type Result<T> =
  | { status: 'success'; data: T }
  | { status: 'error';   error: string }
  | { status: 'loading' }

function handle(result: Result<User>) {
  switch (result.status) {
    case 'success': console.log(result.data.email); break   // type-safe
    case 'error':   console.log(result.error); break
  }
}
```

### Branded Types (prevent primitive confusion)

```ts
type UserId   = string & { readonly _brand: 'UserId' }
type TenantId = string & { readonly _brand: 'TenantId' }

function createUserId(id: string): UserId     { return id as UserId }
function createTenantId(id: string): TenantId { return id as TenantId }

function getUser(uid: UserId, tid: TenantId) { /* impossible to pass in wrong order */ }
```

### Readonly / Immutability

```ts
interface UserProfile {
  readonly uid:   string      // never mutated after creation
  displayName:    string      // mutable
  readonly email: string
}

// Deep readonly for config objects
type DeepReadonly<T> = {
  readonly [K in keyof T]: T[K] extends object ? DeepReadonly<T[K]> : T[K]
}
```

---

## 2. Generic Utility Patterns

### Paginated Response

```ts
// src/types/api.types.ts
export interface PaginatedResponse<T> {
  items:     T[]
  total:     number
  page:      number
  pageSize:  number
  hasMore:   boolean
  nextCursor?: string
}
```

### Async Result (no try/catch sprawl)

```ts
// src/types/result.types.ts
export type AsyncResult<T, E = string> =
  | { ok: true;  data: T }
  | { ok: false; error: E }

export async function safeAsync<T>(fn: () => Promise<T>): Promise<AsyncResult<T>> {
  try {
    return { ok: true, data: await fn() }
  } catch (e) {
    return { ok: false, error: e instanceof Error ? e.message : String(e) }
  }
}
```

Usage:
```ts
const result = await safeAsync(() => getUser(uid))
if (!result.ok) { showError(result.error); return }
console.log(result.data.email)   // TypeScript knows data is User here
```

### Repository Generic Interface

```ts
// src/types/repository.types.ts
export interface Repository<T, CreateInput, UpdateInput = Partial<CreateInput>> {
  findById(id: string):                    Promise<T | null>
  findAll(filters?: Partial<T>):           Promise<T[]>
  create(data: CreateInput):               Promise<T>
  update(id: string, data: UpdateInput):   Promise<T>
  delete(id: string):                      Promise<void>
}
```

---

## 3. Utility Types (built-in + custom)

```ts
// Built-ins to know
type UserKeys         = keyof UserProfile              // 'uid' | 'displayName' | 'email'
type PartialUser      = Partial<UserProfile>           // all optional
type RequiredUser     = Required<UserProfile>          // all required
type UserEmailOnly    = Pick<UserProfile, 'email'>     // subset
type UserNoEmail      = Omit<UserProfile, 'email'>     // exclude
type ReadonlyUser     = Readonly<UserProfile>          // all readonly
type UserRecord       = Record<string, UserProfile>    // string-keyed map

// Custom utilities
type Nullable<T>      = T | null
type Maybe<T>         = T | null | undefined
type NonNullableAll<T>= { [K in keyof T]-?: NonNullable<T[K]> }

// Extract function return type
type QueryResult      = Awaited<ReturnType<typeof getUser>>
```

---

## 4. TypeScript with React

### Component Props Patterns

```tsx
// Extend HTML element props correctly
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'filled' | 'outlined'
  loading?: boolean
}

// Children patterns
interface ContainerProps {
  children: React.ReactNode       // anything renderable
  header:   React.ReactElement    // must be a React element (not string)
  footer?:  React.ReactNode
}

// Generic components
function List<T extends { id: string }>({ items, renderItem }: {
  items: T[]
  renderItem: (item: T) => React.ReactNode
}) {
  return <ul>{items.map(item => <li key={item.id}>{renderItem(item)}</li>)}</ul>
}

// forwardRef with generic
const Input = React.forwardRef<HTMLInputElement, React.InputHTMLAttributes<HTMLInputElement>>(
  (props, ref) => <input ref={ref} {...props} />
)
```

### Event Handler Types

```tsx
const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => { }
const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => { e.preventDefault() }
const handleClick  = (e: React.MouseEvent<HTMLButtonElement>) => { }
const handleKey    = (e: React.KeyboardEvent<HTMLInputElement>) => { }
```

---

## 5. Strict Null Handling

```ts
// Optional chaining + nullish coalescing
const name = user?.profile?.displayName ?? 'Anonymous'

// Type narrowing (preferred over non-null assertion)
function processUser(user: User | null) {
  if (!user) throw new Error('User required')
  // TypeScript knows user is User below
  return user.email
}

// Type guards
function isUser(val: unknown): val is User {
  return typeof val === 'object' && val !== null && 'uid' in val && 'email' in val
}
```

---

## 6. `as const` and Literal Types

```ts
// Object literal with full type inference
const ROUTES = {
  home:      '/',
  dashboard: '/dashboard',
  settings:  '/settings',
} as const

type Route = typeof ROUTES[keyof typeof ROUTES]  // '/' | '/dashboard' | '/settings'

// Array literal
const ROLES = ['admin', 'member', 'viewer'] as const
type Role = typeof ROLES[number]   // 'admin' | 'member' | 'viewer'
```

---

## 7. Declaration Merging & Module Augmentation

```ts
// Extend Window with custom properties
declare global {
  interface Window {
    __TENANT_ID__: string
  }
}

// Extend Express Request (for Cloud Functions middleware)
declare global {
  namespace Express {
    interface Locals {
      user: DecodedIdToken
    }
  }
}
```

---

## Checklist

- [ ] `strict: true`, `noUncheckedIndexedAccess: true` in tsconfig.
- [ ] No `any` — use `unknown` + type guard or generic.
- [ ] Discriminated unions used instead of boolean-flag objects.
- [ ] `safeAsync` (or equivalent) wraps all async service calls.
- [ ] All shared types in `src/types/` — imported with `import type`.
- [ ] `as const` on all literal arrays and config objects.
- [ ] Generic interfaces (`Repository<T>`, `PaginatedResponse<T>`) used consistently.
