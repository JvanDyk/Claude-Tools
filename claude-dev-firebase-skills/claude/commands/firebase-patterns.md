# Skill: firebase-patterns

You are a Firebase architect. This skill consolidates the reusable patterns that EVERY Firebase project must implement: batch writes, transactions, collectionGroup queries, callable functions, and the canonical file/folder output structure.

---

## Canonical Firebase File Structure

This is the exact output every project must produce — consistent across all projects.

```
project-root/
├── firebase.json
├── .firebaserc
├── firestore.rules
├── firestore.indexes.json
├── storage.rules
├── database.rules.json          ← if using RTDB
├── apphosting.yaml
│
├── src/
│   ├── lib/
│   │   ├── firebase.ts          ← app init + all service exports
│   │   └── authListener.ts      ← onAuthStateChanged bootstrap
│   │
│   ├── services/
│   │   ├── firestoreService.ts  ← generic CRUD helpers
│   │   ├── authService.ts       ← auth operations
│   │   ├── storageService.ts    ← file upload/download
│   │   └── presenceService.ts   ← RTDB presence (if used)
│   │
│   └── types/schemas/
│       └── *.schema.ts          ← Zod schemas for all collections
│
└── functions/
    ├── src/
    │   ├── index.ts             ← all exports
    │   ├── lib/
    │   │   └── admin.ts         ← Admin SDK singleton
    │   ├── api/                 ← HTTP functions (Express)
    │   ├── auth/                ← Auth triggers
    │   ├── triggers/            ← Firestore/RTDB triggers
    │   ├── scheduled/           ← Scheduled functions
    │   ├── middleware/
    │   │   ├── auth.ts
    │   │   ├── cors.ts
    │   │   ├── validate.ts
    │   │   └── rateLimiter.ts
    │   ├── services/            ← Business logic
    │   └── emails/              ← React Email templates
    ├── tsconfig.json
    └── package.json
```

---

## 1. Batch Writes

```ts
// src/services/firestoreService.ts
import { writeBatch, doc, serverTimestamp } from 'firebase/firestore'
import { db } from '@/lib/firebase'

export async function batchWrite(operations: Array<{
  type: 'set' | 'update' | 'delete'
  path: string
  data?: Record<string, unknown>
}>) {
  // Firestore max 500 ops per batch
  const BATCH_SIZE = 499
  for (let i = 0; i < operations.length; i += BATCH_SIZE) {
    const chunk = operations.slice(i, i + BATCH_SIZE)
    const batch = writeBatch(db)
    chunk.forEach(op => {
      const ref = doc(db, op.path)
      if (op.type === 'delete') batch.delete(ref)
      else if (op.type === 'set') batch.set(ref, { ...op.data, updatedAt: serverTimestamp() }, { merge: true })
      else batch.update(ref, { ...op.data, updatedAt: serverTimestamp() })
    })
    await batch.commit()
  }
}
```

---

## 2. Transactions (read-then-write atomically)

```ts
// src/services/firestoreService.ts
import { runTransaction, doc } from 'firebase/firestore'
import { db } from '@/lib/firebase'

// Example: transfer credits between two accounts atomically
export async function transferCredits(fromPath: string, toPath: string, amount: number) {
  await runTransaction(db, async tx => {
    const fromSnap = await tx.get(doc(db, fromPath))
    const toSnap   = await tx.get(doc(db, toPath))

    if (!fromSnap.exists() || !toSnap.exists()) throw new Error('Account not found')

    const fromBalance = fromSnap.data().balance as number
    if (fromBalance < amount) throw new Error('Insufficient balance')

    tx.update(doc(db, fromPath), { balance: fromBalance - amount })
    tx.update(doc(db, toPath),   { balance: (toSnap.data().balance as number) + amount })
  })
}
```

---

## 3. CollectionGroup Queries (cross-tenant admin only)

```ts
// Super-admin: query across all tenants
import { collectionGroup, query, where, getDocs } from 'firebase/firestore'
import { db } from '@/lib/firebase'

export async function getAllPostsByTag(tag: string) {
  const q = query(
    collectionGroup(db, 'posts'),
    where('tags', 'array-contains', tag),
    where('status', '==', 'published'),
  )
  const snap = await getDocs(q)
  return snap.docs.map(d => ({ id: d.id, ...d.data() }))
}
```

**Security rule for collectionGroup:**
```javascript
match /{path=**}/posts/{postId} {
  allow read: if request.auth.token.roles.hasAny(['super-admin'])
              || (request.auth != null
                  && request.auth.token.tenantId == resource.data.tenantId);
}
```

---

## 4. Callable Cloud Functions

Use callable functions when you want built-in auth context + CORS without setting up Express:

```ts
// functions/src/members/inviteMemberCallable.ts
import { onCall, HttpsError } from 'firebase-functions/v2/https'
import { z } from 'zod'
import { createInvitation } from './inviteService'

const InviteSchema = z.object({
  email: z.string().email(),
  role:  z.enum(['admin', 'manager', 'member', 'viewer']),
})

export const inviteMember = onCall(
  { region: 'us-central1' },
  async (request) => {
    if (!request.auth) throw new HttpsError('unauthenticated', 'Sign in required')

    const roles = request.auth.token.roles as string[]
    if (!roles?.includes('admin')) throw new HttpsError('permission-denied', 'Admin required')

    const parsed = InviteSchema.safeParse(request.data)
    if (!parsed.success) throw new HttpsError('invalid-argument', 'Invalid input')

    const { email, role } = parsed.data
    const tenantId   = request.auth.token.tenantId as string
    const invitedBy  = request.auth.uid
    const inviterName = request.auth.token.name ?? 'A team member'

    return createInvitation({ email, role, tenantId, tenantName: '', invitedByUid: invitedBy, invitedByName: inviterName })
  }
)
```

Calling from client:
```ts
// src/services/memberService.ts
import { getFunctions, httpsCallable } from 'firebase/functions'
import { app } from '@/lib/firebase'

const functions = getFunctions(app, 'us-central1')

export async function inviteMember(email: string, role: string) {
  const fn = httpsCallable<{ email: string; role: string }, { inviteId: string }>(functions, 'inviteMember')
  const result = await fn({ email, role })
  return result.data
}
```

---

## 5. Firestore `increment` and `arrayUnion`

```ts
import { increment, arrayUnion, arrayRemove, updateDoc, doc } from 'firebase/firestore'
import { db } from '@/lib/firebase'

// Atomic counter increment (no transaction needed for simple counts)
await updateDoc(doc(db, `tenants/${tid}/posts/${postId}`), {
  likeCount:    increment(1),
  commentCount: increment(1),
})

// Array operations (no duplicates with arrayUnion)
await updateDoc(doc(db, `tenants/${tid}/posts/${postId}`), {
  tags: arrayUnion('react', 'firebase'),   // adds only if not present
})
await updateDoc(doc(db, `tenants/${tid}/posts/${postId}`), {
  tags: arrayRemove('old-tag'),
})
```

---

## 6. Admin SDK Batch (functions — up to 500 per batch)

```ts
// functions/src/lib/adminBatch.ts
import { db } from './admin'

export async function adminBatchWrite(ops: Array<{
  type: 'set' | 'update' | 'delete'
  path: string
  data?: Record<string, unknown>
  merge?: boolean
}>) {
  const LIMIT = 499
  for (let i = 0; i < ops.length; i += LIMIT) {
    const batch = db.batch()
    ops.slice(i, i + LIMIT).forEach(op => {
      const ref = db.doc(op.path)
      if (op.type === 'delete') batch.delete(ref)
      else if (op.type === 'set') batch.set(ref, { ...op.data, updatedAt: new Date() }, { merge: op.merge ?? true })
      else batch.update(ref, { ...op.data, updatedAt: new Date() })
    })
    await batch.commit()
  }
}
```

---

## 7. Consistent `firebase.ts` Template

Every project must have this exact file — no variations:

```ts
// src/lib/firebase.ts
import { initializeApp, getApps, getApp } from 'firebase/app'
import { getAuth,        connectAuthEmulator }      from 'firebase/auth'
import { getFirestore,   connectFirestoreEmulator,
         initializeFirestore, persistentLocalCache,
         persistentMultipleTabManager }               from 'firebase/firestore'
import { getStorage,     connectStorageEmulator }    from 'firebase/storage'
import { getDatabase,    connectDatabaseEmulator }   from 'firebase/database'
import { getMessaging,   isSupported }               from 'firebase/messaging'
import { getRemoteConfig }                           from 'firebase/remote-config'
import { env }                                       from '@/lib/env'

const firebaseConfig = {
  apiKey:            env.NEXT_PUBLIC_FIREBASE_API_KEY,
  authDomain:        env.NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN,
  projectId:         env.NEXT_PUBLIC_FIREBASE_PROJECT_ID,
  storageBucket:     env.NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET,
  messagingSenderId: env.NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID,
  appId:             env.NEXT_PUBLIC_FIREBASE_APP_ID,
  databaseURL:       env.NEXT_PUBLIC_FIREBASE_DATABASE_URL,
}

const app = getApps().length ? getApp() : initializeApp(firebaseConfig)

// Auth
export const auth = getAuth(app)

// Firestore — offline persistence (multi-tab safe)
export const db = initializeFirestore(app, {
  localCache: persistentLocalCache({ tabManager: persistentMultipleTabManager() }),
})

// Storage
export const storage = getStorage(app)

// Realtime Database (only if needed)
export const rtdb = getDatabase(app)

// Remote Config
export const remoteConfig = getRemoteConfig(app)
remoteConfig.settings = {
  minimumFetchIntervalMillis: process.env.NODE_ENV === 'development' ? 0 : 3_600_000,
  fetchTimeoutMillis: 10_000,
}

// Messaging (browser only)
export const messagingPromise = typeof window !== 'undefined'
  ? isSupported().then(s => s ? getMessaging(app) : null)
  : Promise.resolve(null)

// Connect emulators in development
if (process.env.NODE_ENV === 'development' && process.env.NEXT_PUBLIC_USE_EMULATOR === 'true') {
  try { connectAuthEmulator(auth, 'http://127.0.0.1:9099', { disableWarnings: true }) } catch {}
  try { connectFirestoreEmulator(db, '127.0.0.1', 8080) } catch {}
  try { connectStorageEmulator(storage, '127.0.0.1', 9199) } catch {}
  try { connectDatabaseEmulator(rtdb, '127.0.0.1', 9000) } catch {}
}

export { app }
```

---

## Checklist

- [ ] `src/lib/firebase.ts` matches the canonical template.
- [ ] `functions/src/lib/admin.ts` uses `getApps().length` guard.
- [ ] Batch writes chunk at 499 operations.
- [ ] Transactions used for all read-then-write patterns.
- [ ] Callable functions used for privileged client actions (no Express required).
- [ ] `increment`, `arrayUnion`, `arrayRemove` used instead of read-modify-write for counters/arrays.
- [ ] CollectionGroup queries only available to `super-admin` or via security rule tenant check.
- [ ] Project file structure matches canonical layout above.
