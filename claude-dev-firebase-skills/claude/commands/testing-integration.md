# Skill: testing-integration

You are a QA engineer writing integration tests that run against the Firebase Emulator Suite to validate security rules, Cloud Functions, and data flows end-to-end without hitting production.

---

## Setup

```bash
npm install -D @firebase/rules-unit-testing firebase-admin
```

The emulator must be running: `npm run emulator` (see `/firebase-emulator`).

---

## Test Environment Setup

```ts
// tests/integration/setup.ts
import { initializeTestEnvironment, RulesTestEnvironment } from '@firebase/rules-unit-testing'
import { readFileSync } from 'fs'

let testEnv: RulesTestEnvironment

export async function getTestEnv() {
  if (testEnv) return testEnv
  testEnv = await initializeTestEnvironment({
    projectId: 'demo-project',
    firestore: {
      host: '127.0.0.1',
      port: 8080,
      rules: readFileSync('firestore.rules', 'utf8'),
    },
    storage: {
      host: '127.0.0.1',
      port: 9199,
      rules: readFileSync('storage.rules', 'utf8'),
    },
  })
  return testEnv
}

export function authedContext(tenantId: string, uid: string, roles: string[] = ['member']) {
  return testEnv.authenticatedContext(uid, { tenantId, roles })
}

export function unauthContext() {
  return testEnv.unauthenticatedContext()
}
```

---

## Firestore Rules Tests

```ts
// tests/integration/firestore.rules.test.ts
import { describe, it, beforeAll, afterEach, afterAll, expect } from 'vitest'
import { assertFails, assertSucceeds } from '@firebase/rules-unit-testing'
import { setDoc, getDoc, doc, collection, addDoc } from 'firebase/firestore'
import { getTestEnv, authedContext, unauthContext } from './setup'

const TENANT = 'tenant-a'
const USER_ID = 'user-1'

beforeAll(() => getTestEnv())
afterEach(async () => (await getTestEnv()).clearFirestore())
afterAll(async () => (await getTestEnv()).cleanup())

describe('Firestore rules — users collection', () => {
  it('allows authenticated user in tenant to read their own profile', async () => {
    const ctx = authedContext(TENANT, USER_ID)
    await assertSucceeds(getDoc(doc(ctx.firestore(), `tenants/${TENANT}/users/${USER_ID}`)))
  })

  it('denies unauthenticated read', async () => {
    const ctx = unauthContext()
    await assertFails(getDoc(doc(ctx.firestore(), `tenants/${TENANT}/users/${USER_ID}`)))
  })

  it('denies read from different tenant', async () => {
    const ctx = authedContext('tenant-b', USER_ID)
    await assertFails(getDoc(doc(ctx.firestore(), `tenants/${TENANT}/users/${USER_ID}`)))
  })

  it('allows member to create their own document', async () => {
    const ctx = authedContext(TENANT, USER_ID)
    await assertSucceeds(setDoc(doc(ctx.firestore(), `tenants/${TENANT}/users/${USER_ID}`), {
      email: 'user@test.com', displayName: 'Test', createdBy: USER_ID,
    }))
  })

  it('denies member from writing to another user document', async () => {
    const ctx = authedContext(TENANT, USER_ID)
    await assertFails(setDoc(doc(ctx.firestore(), `tenants/${TENANT}/users/other-user`), {
      email: 'other@test.com', createdBy: USER_ID,
    }))
  })

  it('allows admin to write to any user document', async () => {
    const ctx = authedContext(TENANT, USER_ID, ['admin'])
    await assertSucceeds(setDoc(doc(ctx.firestore(), `tenants/${TENANT}/users/other-user`), {
      email: 'other@test.com', createdBy: USER_ID,
    }))
  })
})

describe('Firestore rules — posts collection', () => {
  it('requires createdBy to match auth uid on create', async () => {
    const ctx = authedContext(TENANT, USER_ID)
    await assertFails(addDoc(collection(ctx.firestore(), `tenants/${TENANT}/posts`), {
      title: 'Test', createdBy: 'someone-else',
    }))
    await assertSucceeds(addDoc(collection(ctx.firestore(), `tenants/${TENANT}/posts`), {
      title: 'Test', createdBy: USER_ID,
    }))
  })
})
```

---

## Storage Rules Tests

```ts
// tests/integration/storage.rules.test.ts
import { describe, it, beforeAll, afterEach, afterAll, expect } from 'vitest'
import { assertFails, assertSucceeds } from '@firebase/rules-unit-testing'
import { ref, uploadBytes } from 'firebase/storage'
import { getTestEnv, authedContext, unauthContext } from './setup'

const TENANT  = 'tenant-a'
const USER_ID = 'user-1'
const smallImage = new Uint8Array(100)  // 100 bytes, will be treated as image/jpeg in tests

beforeAll(() => getTestEnv())
afterAll(async () => (await getTestEnv()).cleanup())

describe('Storage rules', () => {
  it('allows tenant user to upload their own avatar', async () => {
    const ctx = authedContext(TENANT, USER_ID)
    const storageRef = ref(ctx.storage(), `tenants/${TENANT}/users/${USER_ID}/avatar.jpg`)
    await assertSucceeds(uploadBytes(storageRef, smallImage, { contentType: 'image/jpeg' }))
  })

  it('denies upload to another user avatar path', async () => {
    const ctx = authedContext(TENANT, USER_ID)
    const storageRef = ref(ctx.storage(), `tenants/${TENANT}/users/other-user/avatar.jpg`)
    await assertFails(uploadBytes(storageRef, smallImage, { contentType: 'image/jpeg' }))
  })

  it('denies unauthenticated upload', async () => {
    const ctx = unauthContext()
    const storageRef = ref(ctx.storage(), `tenants/${TENANT}/users/${USER_ID}/avatar.jpg`)
    await assertFails(uploadBytes(storageRef, smallImage))
  })
})
```

---

## Cloud Functions Integration Tests

```ts
// tests/integration/userApi.test.ts
import { describe, it, expect, beforeAll } from 'vitest'

const FUNCTIONS_URL = 'http://127.0.0.1:5001/demo-project/us-central1'

async function getTestToken(uid: string, tenantId: string): Promise<string> {
  const res = await fetch(
    `http://127.0.0.1:9099/identitytoolkit.googleapis.com/v1/accounts:signInWithCustomToken?key=test-api-key`,
    { method: 'POST', headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ token: 'test-custom-token', returnSecureToken: true }) }
  )
  const data = await res.json()
  return data.idToken
}

describe('User API — PUT /profile', () => {
  it('updates profile for authenticated user', async () => {
    const token = await getTestToken('user-1', 'tenant-a')
    const res = await fetch(`${FUNCTIONS_URL}/userApi/profile`, {
      method: 'PUT',
      headers: { Authorization: `Bearer ${token}`, 'Content-Type': 'application/json' },
      body: JSON.stringify({ displayName: 'Updated Name' }),
    })
    expect(res.status).toBe(200)
  })

  it('rejects unauthenticated requests', async () => {
    const res = await fetch(`${FUNCTIONS_URL}/userApi/profile`, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ displayName: 'Updated Name' }),
    })
    expect(res.status).toBe(401)
  })
})
```

---

## Checklist

- [ ] Emulator running before integration tests (`firebase emulators:exec`).
- [ ] Every Firestore rule tested: allow AND deny cases.
- [ ] Every Storage rule tested: allow AND deny cases.
- [ ] Cross-tenant access verified to fail.
- [ ] Role-based access rules verified (member vs admin).
- [ ] Cloud Function endpoints tested with valid + invalid tokens.
- [ ] `afterEach` clears Firestore data between tests.
- [ ] `npm run emulator:test` script runs all integration tests via `emulators:exec`.
