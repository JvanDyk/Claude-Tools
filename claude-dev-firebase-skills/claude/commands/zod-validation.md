# Skill: zod-validation

You are a type-safety engineer. Apply Zod schemas as the single source of truth for all data validation: API request/response, form inputs, environment variables, and Firestore document shapes.

---

## Core Philosophy

> **One schema = TypeScript type + runtime validation + error messages.**
> Never define a `type`/`interface` AND a separate validation library separately.

```ts
import { z } from 'zod'

const UserSchema = z.object({
  uid:          z.string().min(1),
  email:        z.string().email(),
  displayName:  z.string().min(2).max(100),
  roles:        z.array(z.enum(['admin', 'manager', 'member', 'viewer'])),
  tenantId:     z.string().min(1),
  createdAt:    z.date(),
})

// TypeScript type derived from schema — single source of truth
export type User = z.infer<typeof UserSchema>
```

---

## 1. Schema Building Blocks

```ts
// Primitives
z.string()          // string
z.number()          // number
z.boolean()         // boolean
z.date()            // Date
z.literal('admin')  // exact value
z.null()
z.undefined()
z.unknown()

// Coercion (useful for form inputs that are strings)
z.coerce.number()   // "42" → 42
z.coerce.boolean()  // "true" → true
z.coerce.date()     // ISO string → Date

// String refinements
z.string().min(1).max(200)
z.string().email()
z.string().url()
z.string().uuid()
z.string().regex(/^[a-z-]+$/, 'Only lowercase letters and hyphens')
z.string().trim().toLowerCase()   // transform on parse

// Number refinements
z.number().int().positive()
z.number().min(0).max(100)

// Arrays
z.array(z.string()).min(1).max(10)

// Enums
z.enum(['admin', 'member', 'viewer'])
const Role = z.enum(['admin', 'member', 'viewer'])
type Role  = z.infer<typeof Role>   // 'admin' | 'member' | 'viewer'

// Optional and nullable
z.string().optional()     // string | undefined
z.string().nullable()     // string | null
z.string().nullish()      // string | null | undefined
z.string().default('en')  // fills in default on parse
```

---

## 2. Object Schemas

```ts
const AddressSchema = z.object({
  street: z.string().min(1),
  city:   z.string().min(1),
  state:  z.string().length(2),
  zip:    z.string().regex(/^\d{5}$/),
})

// Partial / required
AddressSchema.partial()                       // all fields optional
AddressSchema.required()                      // all fields required
AddressSchema.pick({ city: true, zip: true }) // subset
AddressSchema.omit({ street: true })          // exclude

// Merge / extend
const BusinessAddressSchema = AddressSchema.extend({
  suite:   z.string().optional(),
  country: z.string().default('US'),
})

// Strip unknown keys (default), passthrough, or strict
z.object({...}).strict()       // error on unknown keys
z.object({...}).passthrough()  // keep unknown keys
```

---

## 3. Schema Composition Patterns

```ts
// Discriminated union
const NotificationSchema = z.discriminatedUnion('type', [
  z.object({ type: z.literal('email'),  to: z.string().email() }),
  z.object({ type: z.literal('push'),   token: z.string() }),
  z.object({ type: z.literal('sms'),    phone: z.string() }),
])

// Refinement (cross-field validation)
const PasswordSchema = z.object({
  password: z.string().min(8),
  confirm:  z.string(),
}).refine(d => d.password === d.confirm, {
  message: 'Passwords must match',
  path: ['confirm'],
})

// Transform (shape change on parse)
const ApiUserSchema = z.object({
  user_id:      z.string(),
  display_name: z.string(),
  email_addr:   z.string().email(),
}).transform(d => ({
  uid:         d.user_id,
  displayName: d.display_name,
  email:       d.email_addr,
}))
```

---

## 4. Parsing Patterns

```ts
// parse — throws ZodError on failure (use when you control the code path)
const user = UserSchema.parse(rawData)

// safeParse — returns { success, data } | { success: false, error } (use for external data)
const result = UserSchema.safeParse(rawData)
if (!result.success) {
  console.error(result.error.flatten())
  // { formErrors: [], fieldErrors: { email: ['Invalid email'] } }
  return
}
const user = result.data   // typed User

// parseAsync — for schemas with async refinements
const user = await UserSchema.parseAsync(rawData)
```

---

## 5. Form Validation with RHF

```ts
// src/features/auth/schemas/loginSchema.ts
import { z } from 'zod'

export const LoginSchema = z.object({
  email:    z.string().email('Invalid email'),
  password: z.string().min(1, 'Password is required'),
})

export type LoginFormData = z.infer<typeof LoginSchema>
```

```tsx
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { LoginSchema, type LoginFormData } from './loginSchema'

const { register, handleSubmit, formState: { errors } } = useForm<LoginFormData>({
  resolver: zodResolver(LoginSchema),
})
```

---

## 6. API Response Validation

```ts
// src/services/userService.ts — validate untrusted API responses
const UserResponseSchema = z.object({
  id:          z.string().uuid(),
  displayName: z.string(),
  email:       z.string().email(),
})

export async function fetchUser(id: string) {
  const res  = await fetch(`/api/users/${id}`)
  const json = await res.json()
  return UserResponseSchema.parse(json)   // throws if shape is wrong
}
```

---

## 7. Firestore Document Validation

```ts
// src/types/schemas/userProfile.schema.ts
import { z } from 'zod'

export const UserProfileSchema = z.object({
  uid:          z.string().min(1),
  email:        z.string().email(),
  displayName:  z.string().min(1),
  photoURL:     z.string().url().nullable().default(null),
  roles:        z.array(z.enum(['admin', 'manager', 'member', 'viewer'])),
  tenantId:     z.string().min(1),
})

export type UserProfile = z.infer<typeof UserProfileSchema>

// Validate when reading from Firestore
export function parseUserProfile(raw: unknown): UserProfile {
  return UserProfileSchema.parse(raw)
}
```

---

## 8. Environment Variable Validation

```ts
// src/lib/env.ts
import { z } from 'zod'

const EnvSchema = z.object({
  NEXT_PUBLIC_FIREBASE_API_KEY:            z.string().min(1),
  NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN:        z.string().min(1),
  NEXT_PUBLIC_FIREBASE_PROJECT_ID:         z.string().min(1),
  NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET:     z.string().min(1),
  NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID:z.string().min(1),
  NEXT_PUBLIC_FIREBASE_APP_ID:             z.string().min(1),
  NEXT_PUBLIC_ALGOLIA_APP_ID:              z.string().optional(),
  NEXT_PUBLIC_ALGOLIA_SEARCH_KEY:          z.string().optional(),
  NEXT_PUBLIC_FIREBASE_VAPID_KEY:          z.string().optional(),
})

const parsed = EnvSchema.safeParse(process.env)
if (!parsed.success) {
  console.error('Missing required environment variables:')
  console.error(parsed.error.flatten().fieldErrors)
  throw new Error('Invalid environment — check .env.local')
}

export const env = parsed.data
```

---

## 9. Cloud Function Request Validation

```ts
// functions/src/middleware/validate.ts
import type { Request, Response, NextFunction } from 'express'
import { type ZodSchema, ZodError } from 'zod'

export function validate(schema: ZodSchema) {
  return (req: Request, res: Response, next: NextFunction) => {
    const result = schema.safeParse(req.body)
    if (!result.success) {
      return res.status(400).json({
        error: 'Validation failed',
        details: result.error.flatten().fieldErrors,
      })
    }
    req.body = result.data   // body is now typed and transformed
    next()
  }
}

// Usage in router
router.post('/users', validate(z.object({
  email:       z.string().email(),
  displayName: z.string().min(2).max(100),
  role:        z.enum(['admin', 'member', 'viewer']).default('member'),
})), createUserHandler)
```

---

## 10. Schema Versioning / Migration

```ts
// When Firestore documents have multiple versions
const UserProfileV1 = z.object({ version: z.literal(1), name: z.string() })
const UserProfileV2 = z.object({ version: z.literal(2), displayName: z.string() })

const UserProfileSchema = z.union([UserProfileV1, UserProfileV2])
  .transform(d => d.version === 1 ? { version: 2 as const, displayName: d.name } : d)

type UserProfile = z.infer<typeof UserProfileSchema>
```

---

## Checklist

- [ ] All form schemas in `src/features/<feature>/schemas/` files.
- [ ] All API response schemas in `src/services/` co-located with the service.
- [ ] All Firestore document schemas in `src/types/schemas/`.
- [ ] `env.ts` validates all env vars on startup.
- [ ] Cloud Function routes use `validate()` middleware.
- [ ] TypeScript types derived from Zod schemas with `z.infer<>` — no duplicate type definitions.
- [ ] `safeParse` used for external/untrusted data; `parse` for internal/controlled data.
