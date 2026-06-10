# Skill: firebase-firestore

You are a Firebase expert designing and implementing Firestore NoSQL data models for multi-tenant applications.

---

## Setup

```ts
// src/lib/firebase.ts (additions)
import { getFirestore, connectFirestoreEmulator } from 'firebase/firestore'

export const db = getFirestore(app)
if (process.env.NODE_ENV === 'development') {
  try { connectFirestoreEmulator(db, '127.0.0.1', 8080) } catch {}
}
```

---

## Data Model: Multi-Tenant Top-Level Separation

```
tenants/{tenantId}/                   ← tenant config
  users/{userId}                      ← user profiles
  roles/{roleId}                      ← role definitions
  settings/app                        ← tenant app settings

tenants/{tenantId}/posts/{postId}     ← example domain collection
tenants/{tenantId}/media/{mediaId}

global/                               ← super-admin only
  tenants/{tenantId}                  ← tenant registry
```

**Rule:** Every collection the app reads/writes lives under `tenants/{tenantId}/`.

---

## TypeScript Document Types

```ts
// src/types/firestore.types.ts
import { Timestamp } from 'firebase/firestore'

export interface BaseDocument {
  id: string
  createdAt: Timestamp
  updatedAt: Timestamp
  createdBy: string
}

export interface UserProfile extends BaseDocument {
  email: string
  displayName: string
  photoURL: string
  roles: string[]
  tenantId: string
}

export interface TenantConfig {
  id: string
  name: string
  plan: 'free' | 'pro' | 'enterprise'
  brand: {
    primaryRgb: string
    logoUrl: string
    fontSans?: string
  }
  createdAt: Timestamp
}
```

---

## Firestore Service Patterns

```ts
// src/services/firestoreService.ts
import {
  collection, doc, getDoc, getDocs, addDoc, setDoc, updateDoc, deleteDoc,
  onSnapshot, query, where, orderBy, limit, startAfter,
  serverTimestamp, Timestamp,
  type QueryConstraint, type DocumentSnapshot,
} from 'firebase/firestore'
import { db } from '@/lib/firebase'

export function tenantCol(tenantId: string, ...segments: string[]) {
  return collection(db, 'tenants', tenantId, ...segments)
}

export function tenantDoc(tenantId: string, ...segments: string[]) {
  return doc(db, 'tenants', tenantId, ...segments)
}

export async function getDocument<T>(path: string): Promise<T | null> {
  const snap = await getDoc(doc(db, path))
  return snap.exists() ? ({ id: snap.id, ...snap.data() } as T) : null
}

export async function setDocument<T extends object>(path: string, data: T): Promise<void> {
  await setDoc(doc(db, path), {
    ...data,
    updatedAt: serverTimestamp(),
  }, { merge: true })
}

export async function createDocument<T extends object>(
  collectionPath: string,
  data: T,
  uid: string,
): Promise<string> {
  const ref = await addDoc(collection(db, collectionPath), {
    ...data,
    createdAt: serverTimestamp(),
    updatedAt: serverTimestamp(),
    createdBy: uid,
  })
  return ref.id
}

export async function queryDocuments<T>(
  collectionPath: string,
  constraints: QueryConstraint[],
): Promise<T[]> {
  const q = query(collection(db, collectionPath), ...constraints)
  const snap = await getDocs(q)
  return snap.docs.map(d => ({ id: d.id, ...d.data() } as T))
}
```

---

## Real-Time Subscription Hook

```ts
// src/hooks/useCollection.ts
import { useEffect, useState } from 'react'
import { collection, query, onSnapshot, type QueryConstraint } from 'firebase/firestore'
import { db } from '@/lib/firebase'

export function useCollection<T>(path: string, constraints: QueryConstraint[] = []) {
  const [data, setData]     = useState<T[]>([])
  const [loading, setLoading] = useState(true)
  const [error, setError]   = useState<Error | null>(null)

  useEffect(() => {
    const q = query(collection(db, path), ...constraints)
    const unsub = onSnapshot(
      q,
      snap => {
        setData(snap.docs.map(d => ({ id: d.id, ...d.data() } as T)))
        setLoading(false)
      },
      err => { setError(err); setLoading(false) },
    )
    return unsub
  // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [path])

  return { data, loading, error }
}
```

---

## Pagination (cursor-based)

```ts
// src/hooks/usePaginatedCollection.ts
import { useState, useCallback } from 'react'
import { getDocs, query, collection, orderBy, startAfter, limit, type DocumentSnapshot } from 'firebase/firestore'
import { db } from '@/lib/firebase'

export function usePaginatedCollection<T>(path: string, pageSize = 20) {
  const [items, setItems]     = useState<T[]>([])
  const [cursor, setCursor]   = useState<DocumentSnapshot | null>(null)
  const [hasMore, setHasMore] = useState(true)

  const fetchNext = useCallback(async () => {
    const constraints = cursor
      ? [orderBy('createdAt', 'desc'), startAfter(cursor), limit(pageSize)]
      : [orderBy('createdAt', 'desc'), limit(pageSize)]
    const snap = await getDocs(query(collection(db, path), ...constraints))
    const docs = snap.docs.map(d => ({ id: d.id, ...d.data() } as T))
    setItems(prev => [...prev, ...docs])
    setCursor(snap.docs[snap.docs.length - 1] ?? null)
    setHasMore(snap.docs.length === pageSize)
  }, [path, cursor, pageSize])

  return { items, fetchNext, hasMore }
}
```

---

## Firestore Security Rules

```javascript
// firestore.rules
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    function isSignedIn()          { return request.auth != null; }
    function hasTenant(t)          { return request.auth.token.tenantId == t; }
    function isOwner(uid)          { return request.auth.uid == uid; }
    function hasRole(role)         { return role in request.auth.token.roles; }

    match /tenants/{tenantId} {
      allow read: if isSignedIn() && hasTenant(tenantId);
      allow write: if isSignedIn() && hasTenant(tenantId) && hasRole('admin');

      match /users/{userId} {
        allow read:  if isSignedIn() && hasTenant(tenantId);
        allow write: if isSignedIn() && hasTenant(tenantId) && (isOwner(userId) || hasRole('admin'));
      }

      match /{collection}/{docId} {
        allow read:  if isSignedIn() && hasTenant(tenantId);
        allow create: if isSignedIn() && hasTenant(tenantId)
                      && request.resource.data.createdBy == request.auth.uid;
        allow update: if isSignedIn() && hasTenant(tenantId)
                      && (isOwner(resource.data.createdBy) || hasRole('admin'));
        allow delete: if isSignedIn() && hasTenant(tenantId) && hasRole('admin');
      }
    }

    match /global/tenants/{tenantId} {
      allow read:  if isSignedIn() && hasTenant(tenantId);
      allow write: if isSignedIn() && hasRole('super-admin');
    }
  }
}
```

---

## Checklist

- [ ] Firestore emulator connected in `development`.
- [ ] All collections under `tenants/{tenantId}/`.
- [ ] `createdAt`, `updatedAt`, `createdBy` on every document.
- [ ] `serverTimestamp()` used — never `new Date()` client-side.
- [ ] Security rules deployed and tested against emulator.
- [ ] Indexes defined in `firestore.indexes.json` for all compound queries.
- [ ] Pagination uses cursor, not offset.
- [ ] TypeScript types for every collection in `src/types/firestore.types.ts`.
