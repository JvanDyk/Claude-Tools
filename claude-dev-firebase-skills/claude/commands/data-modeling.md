# Skill: data-modeling

You are a data architect. Define consistent Firestore document schemas, relationships, and naming conventions so every developer on the project produces compatible data structures.

---

## Core Rules

1. **Every document has base fields** — `id`, `createdAt`, `updatedAt`, `createdBy`.
2. **Names are camelCase** — no snake_case, no PascalCase in Firestore fields.
3. **Timestamps use `serverTimestamp()`** — never client `new Date()`.
4. **No nested arrays of objects** — use sub-collections or references instead.
5. **Denormalise for read performance** — store what you display together.
6. **Reference by ID** — never embed full documents (avoids stale data).

---

## 1. Base Document Schema

Every collection document extends this:

```ts
// src/types/base.types.ts
import type { Timestamp } from 'firebase/firestore'

export interface BaseDocument {
  id:        string      // document ID (added client-side on read)
  createdAt: Timestamp
  updatedAt: Timestamp
  createdBy: string      // uid of creator
}
```

Firestore write helper that enforces base fields:

```ts
// src/services/firestoreService.ts
import { serverTimestamp } from 'firebase/firestore'

export function withBaseFields<T extends object>(data: T, uid: string) {
  return {
    ...data,
    createdAt:  serverTimestamp(),
    updatedAt:  serverTimestamp(),
    createdBy:  uid,
  }
}

export function withUpdateFields<T extends object>(data: T) {
  return { ...data, updatedAt: serverTimestamp() }
}
```

---

## 2. Relationship Patterns

### One-to-Many (sub-collection)

Use when: child documents are numerous, queried independently, or need their own security rules.

```
tenants/{tenantId}/
  posts/{postId}
    comments/{commentId}   ← sub-collection
    likes/{userId}         ← sub-collection keyed by userId for fast "did I like this?"
```

### Many-to-Many (join collection)

```
tenants/{tenantId}/
  users/{userId}
  tags/{tagId}
  postTags/{postId_tagId}    ← join document
    postId: string
    tagId:  string
    tagName: string           ← denormalised for display without extra read
```

### Reference (foreign key)

```ts
// Embed only the ID + denormalised display fields
interface Post extends BaseDocument {
  title:       string
  authorId:    string        // FK → users/{authorId}
  authorName:  string        // denormalised — avoids join read
  authorAvatar:string | null // denormalised
  categoryId:  string        // FK → categories/{categoryId}
  categoryName:string        // denormalised
  tags:        string[]      // embedded array of tag names (< 10, low cardinality)
}
```

**Rule:** Denormalise name/avatar/label fields that are displayed alongside the reference. Keep IDs for navigation.

---

## 3. Standard Collections Reference

```ts
// src/types/schemas/index.ts — re-exports all schemas
export * from './userProfile.schema'
export * from './tenant.schema'
export * from './invitation.schema'
export * from './post.schema'
export * from './comment.schema'
export * from './notification.schema'
export * from './auditLog.schema'
```

### User Profile

```ts
// src/types/schemas/userProfile.schema.ts
import { z } from 'zod'

export const UserProfileSchema = z.object({
  uid:          z.string(),
  email:        z.string().email(),
  displayName:  z.string().min(1),
  photoURL:     z.string().url().nullable().default(null),
  roles:        z.array(z.enum(['admin', 'manager', 'member', 'viewer'])),
  tenantId:     z.string(),
  status:       z.enum(['active', 'suspended']).default('active'),
  invitedBy:    z.string().nullable().default(null),
  joinedAt:     z.any(),   // Firestore Timestamp
  createdAt:    z.any(),
  updatedAt:    z.any(),
  createdBy:    z.string(),
})
export type UserProfile = z.infer<typeof UserProfileSchema>
```

### Post (example domain document)

```ts
// src/types/schemas/post.schema.ts
import { z } from 'zod'

export const PostSchema = z.object({
  title:        z.string().min(1).max(200),
  slug:         z.string().regex(/^[a-z0-9-]+$/),
  body:         z.string(),
  excerpt:      z.string().max(300).optional(),
  status:       z.enum(['draft', 'published', 'archived']),
  authorId:     z.string(),
  authorName:   z.string(),
  authorAvatar: z.string().nullable().default(null),
  coverImageUrl:z.string().url().nullable().default(null),
  tags:         z.array(z.string()).max(10).default([]),
  tenantId:     z.string(),
  publishedAt:  z.any().nullable().default(null),
  createdAt:    z.any(),
  updatedAt:    z.any(),
  createdBy:    z.string(),
})
export type Post = z.infer<typeof PostSchema>
```

### Notification

```ts
// src/types/schemas/notification.schema.ts
import { z } from 'zod'

export const NotificationSchema = z.object({
  type:     z.enum(['info', 'success', 'warning', 'alert']),
  title:    z.string(),
  body:     z.string().optional(),
  url:      z.string().url().optional(),
  read:     z.boolean().default(false),
  tenantId: z.string(),
  userId:   z.string(),
  createdAt:z.any(),
  updatedAt:z.any(),
  createdBy:z.string(),
})
export type Notification = z.infer<typeof NotificationSchema>
```

---

## 4. Naming Conventions

| Type | Convention | Example |
|---|---|---|
| Collection | camelCase plural | `posts`, `userInvitations` |
| Document field | camelCase | `displayName`, `createdAt` |
| Boolean fields | `is*` / `has*` / `can*` | `isPublished`, `hasAccepted` |
| Timestamp fields | `*At` | `createdAt`, `publishedAt` |
| ID reference fields | `*Id` | `authorId`, `tenantId` |
| Denormalised name | `*Name` / `*Label` | `authorName`, `categoryLabel` |
| Count fields | `*Count` | `commentCount`, `likeCount` |

---

## 5. Firestore Indexes (required for compound queries)

```json
// firestore.indexes.json — add as you build queries
{
  "indexes": [
    {
      "collectionGroup": "posts",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "tenantId",   "order": "ASCENDING" },
        { "fieldPath": "status",     "order": "ASCENDING" },
        { "fieldPath": "createdAt",  "order": "DESCENDING" }
      ]
    },
    {
      "collectionGroup": "posts",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "authorId",  "order": "ASCENDING" },
        { "fieldPath": "createdAt", "order": "DESCENDING" }
      ]
    }
  ],
  "fieldOverrides": []
}
```

**Rule:** Every `where + orderBy` combination on a non-indexed field requires an index. Add the index before deploying the query.

---

## 6. Counter Pattern (avoid write contention)

Firestore limit: 1 write/sec per document. Use distributed counters for high-volume counts.

```ts
// src/services/counterService.ts — sharded counter
const SHARDS = 10

export async function incrementCounter(path: string) {
  const shardId = Math.floor(Math.random() * SHARDS)
  const ref = doc(db, path, 'counter', 'shards', String(shardId))
  await updateDoc(ref, { count: increment(1) })
}

export async function getCount(path: string): Promise<number> {
  const snap = await getDocs(collection(db, path, 'counter', 'shards'))
  return snap.docs.reduce((sum, d) => sum + (d.data().count ?? 0), 0)
}
```

---

## Checklist

- [ ] All Firestore document types extend `BaseDocument` / have base fields.
- [ ] Zod schema exists for every collection in `src/types/schemas/`.
- [ ] `serverTimestamp()` used — never `new Date()` on write.
- [ ] Denormalised display fields (name, avatar) stored alongside IDs.
- [ ] No nested arrays of objects — sub-collections used for > 5 items.
- [ ] `firestore.indexes.json` updated for every compound query.
- [ ] Naming conventions: camelCase fields, plural collections, `*At` timestamps, `*Id` refs.
- [ ] High-write counters use sharded pattern.
