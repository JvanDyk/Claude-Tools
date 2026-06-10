# Skill: firebase-emulator

You are a Firebase developer setting up and using the Firebase Emulator Suite for local development and integration testing.

---

## Installation

```bash
npm install -D firebase-tools
npx firebase init emulators
```

Select: **Authentication, Firestore, Realtime Database, Storage, Functions, Hosting, Pub/Sub**.

---

## `firebase.json` Emulator Config

```json
{
  "emulators": {
    "auth":      { "port": 9099 },
    "firestore": { "port": 8080, "websocketPort": 8081 },
    "database":  { "port": 9000 },
    "storage":   { "port": 9199 },
    "functions": { "port": 5001 },
    "hosting":   { "port": 5000 },
    "pubsub":    { "port": 8085 },
    "ui":        { "enabled": true, "port": 4000 },
    "singleProjectMode": true
  },
  "firestore": {
    "rules": "firestore.rules",
    "indexes": "firestore.indexes.json"
  },
  "storage": {
    "rules": "storage.rules"
  }
}
```

---

## npm Scripts

```json
// package.json
{
  "scripts": {
    "dev":             "next dev",
    "emulator":        "firebase emulators:start --import=./emulator-data --export-on-exit",
    "emulator:test":   "firebase emulators:exec --import=./emulator-data 'npx vitest run tests/integration'",
    "dev:full":        "concurrently \"npm run emulator\" \"npm run dev\"",
    "seed":            "npx tsx scripts/seedEmulator.ts"
  }
}
```

---

## Emulator Seed Script

```ts
// scripts/seedEmulator.ts
import { initializeApp } from 'firebase/app'
import { getFirestore, connectFirestoreEmulator, setDoc, doc } from 'firebase/firestore'
import { getAuth, connectAuthEmulator, createUserWithEmailAndPassword } from 'firebase/auth'

const app = initializeApp({ projectId: 'demo-project' })
const db  = getFirestore(app)
const auth = getAuth(app)

connectFirestoreEmulator(db, '127.0.0.1', 8080)
connectAuthEmulator(auth, 'http://127.0.0.1:9099', { disableWarnings: true })

const TENANT_ID = 'tenant-demo'

async function seed() {
  // Create test user
  const { user } = await createUserWithEmailAndPassword(auth, 'admin@demo.com', 'password123')

  // Seed tenant config
  await setDoc(doc(db, `tenants/${TENANT_ID}`), {
    name: 'Demo Corp',
    plan: 'pro',
    brand: { primaryRgb: '103 80 164', logoUrl: '' },
    createdAt: new Date(),
  })

  // Seed user profile
  await setDoc(doc(db, `tenants/${TENANT_ID}/users/${user.uid}`), {
    email: user.email,
    displayName: 'Demo Admin',
    photoURL: '',
    roles: ['admin'],
    tenantId: TENANT_ID,
    createdAt: new Date(),
    updatedAt: new Date(),
    createdBy: user.uid,
  })

  console.log('Seed complete')
  process.exit(0)
}

seed().catch(console.error)
```

---

## Using Emulator in Tests

```ts
// tests/integration/setup.ts
import { initializeTestEnvironment, RulesTestEnvironment } from '@firebase/rules-unit-testing'
import { readFileSync } from 'fs'

let testEnv: RulesTestEnvironment

beforeAll(async () => {
  testEnv = await initializeTestEnvironment({
    projectId: 'demo-project',
    firestore: {
      host: '127.0.0.1',
      port: 8080,
      rules: readFileSync('firestore.rules', 'utf8'),
    },
  })
})

afterEach(async () => {
  await testEnv.clearFirestore()
})

afterAll(async () => {
  await testEnv.cleanup()
})

export { testEnv }
```

---

## Emulator vs Production Toggle

```ts
// src/lib/firebase.ts — safe connection guard
function connectEmulators() {
  if (process.env.NODE_ENV !== 'development') return
  if (process.env.NEXT_PUBLIC_USE_EMULATOR !== 'true') return
  try { connectAuthEmulator(auth, 'http://127.0.0.1:9099', { disableWarnings: true }) } catch {}
  try { connectFirestoreEmulator(db, '127.0.0.1', 8080) } catch {}
  try { connectStorageEmulator(storage, '127.0.0.1', 9199) } catch {}
}
connectEmulators()
```

`.env.local`:
```
NEXT_PUBLIC_USE_EMULATOR=true
```

---

## Emulator Data Persistence

```bash
# Start with data import (persists between restarts)
firebase emulators:start --import=./emulator-data --export-on-exit=./emulator-data
```

Commit `emulator-data/` to git for a shared baseline seed state.

---

## Checklist

- [ ] `firebase.json` has all emulator ports defined.
- [ ] `npm run emulator` starts emulators with import/export.
- [ ] `npm run seed` populates emulator with test data.
- [ ] `NEXT_PUBLIC_USE_EMULATOR=true` in `.env.local`.
- [ ] `emulator-data/` committed to repo for shared seed.
- [ ] Integration tests use `@firebase/rules-unit-testing` against emulator.
- [ ] `concurrently` runs emulator + dev server together with `npm run dev:full`.
