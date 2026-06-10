# Skill: firebase-realtime-db

You are a Firebase expert implementing Firebase Realtime Database for use cases where ultra-low latency, presence detection, or simple key-value syncing is needed alongside Firestore.

---

## When to Use RTDB vs Firestore

| Use case | Use |
|---|---|
| User online presence / typing indicators | **Realtime DB** — `onDisconnect` support |
| Simple counters with high write rate | **Realtime DB** — atomic increments, cheaper |
| Chat messages (high frequency, ordered) | **Realtime DB** — append-only, ordered by key |
| Complex queries, multi-tenant data model | **Firestore** |
| Rich documents with sub-collections | **Firestore** |

---

## Setup

```ts
// src/lib/firebase.ts (additions)
import { getDatabase, connectDatabaseEmulator } from 'firebase/database'

export const rtdb = getDatabase(app)
if (process.env.NODE_ENV === 'development') {
  try { connectDatabaseEmulator(rtdb, '127.0.0.1', 9000) } catch {}
}
```

---

## Data Path Convention

```
presence/{userId}
  online: boolean
  lastSeen: number (timestamp ms)

tenants/{tenantId}/
  chats/{chatId}/messages/{messageKey}
  typing/{chatId}/{userId}: boolean
```

---

## Online Presence Service

```ts
// src/services/presenceService.ts
import { ref, set, onDisconnect, onValue, serverTimestamp, get } from 'firebase/database'
import { rtdb } from '@/lib/firebase'

export function initPresence(uid: string) {
  const presenceRef = ref(rtdb, `presence/${uid}`)
  const connectedRef = ref(rtdb, '.info/connected')

  const unsub = onValue(connectedRef, snap => {
    if (!snap.val()) return
    onDisconnect(presenceRef).set({ online: false, lastSeen: serverTimestamp() })
    set(presenceRef, { online: true, lastSeen: serverTimestamp() })
  })

  return () => {
    unsub()
    set(presenceRef, { online: false, lastSeen: serverTimestamp() })
  }
}

export function subscribeToPresence(uid: string, callback: (online: boolean) => void) {
  const presenceRef = ref(rtdb, `presence/${uid}`)
  return onValue(presenceRef, snap => callback(snap.val()?.online ?? false))
}
```

Call in root layout after auth: `useEffect(() => uid ? initPresence(uid) : undefined, [uid])`

---

## Presence Hook

```ts
// src/hooks/usePresence.ts
import { useEffect, useState } from 'react'
import { subscribeToPresence } from '@/services/presenceService'

export function usePresence(uid: string | undefined) {
  const [online, setOnline] = useState(false)
  useEffect(() => {
    if (!uid) return
    return subscribeToPresence(uid, setOnline)
  }, [uid])
  return online
}
```

---

## Typing Indicator

```ts
// src/services/typingService.ts
import { ref, set, remove, onValue } from 'firebase/database'
import { rtdb } from '@/lib/firebase'

export function setTyping(tenantId: string, chatId: string, uid: string, typing: boolean) {
  const r = ref(rtdb, `tenants/${tenantId}/typing/${chatId}/${uid}`)
  return typing ? set(r, true) : remove(r)
}

export function subscribeTyping(tenantId: string, chatId: string, myUid: string, callback: (uids: string[]) => void) {
  const r = ref(rtdb, `tenants/${tenantId}/typing/${chatId}`)
  return onValue(r, snap => {
    const data = snap.val() ?? {}
    callback(Object.keys(data).filter(uid => uid !== myUid))
  })
}
```

---

## Chat Messages (RTDB ordered append)

```ts
// src/services/chatService.ts
import { ref, push, query, limitToLast, onChildAdded, serverTimestamp } from 'firebase/database'
import { rtdb } from '@/lib/firebase'

export function sendMessage(tenantId: string, chatId: string, uid: string, text: string) {
  const messagesRef = ref(rtdb, `tenants/${tenantId}/chats/${chatId}/messages`)
  return push(messagesRef, { uid, text, createdAt: serverTimestamp() })
}

export function subscribeMessages(
  tenantId: string,
  chatId: string,
  onMessage: (msg: { key: string; uid: string; text: string; createdAt: number }) => void,
  limit = 50,
) {
  const q = query(ref(rtdb, `tenants/${tenantId}/chats/${chatId}/messages`), limitToLast(limit))
  return onChildAdded(q, snap => onMessage({ key: snap.key!, ...snap.val() }))
}
```

---

## Security Rules (RTDB)

```json
// database.rules.json
{
  "rules": {
    "presence": {
      "$uid": {
        ".read":  "auth != null",
        ".write": "auth != null && auth.uid === $uid"
      }
    },
    "tenants": {
      "$tenantId": {
        ".read":  "auth != null && auth.token.tenantId === $tenantId",
        ".write": "auth != null && auth.token.tenantId === $tenantId",
        "typing": {
          "$chatId": {
            "$uid": {
              ".write": "auth.uid === $uid"
            }
          }
        },
        "chats": {
          "$chatId": {
            "messages": {
              "$messageKey": {
                ".validate": "newData.hasChildren(['uid','text','createdAt']) && newData.child('text').isString() && newData.child('text').val().length <= 2000"
              }
            }
          }
        }
      }
    }
  }
}
```

---

## Checklist

- [ ] RTDB emulator connected in `development`.
- [ ] `onDisconnect` set before marking user online (prevents ghost presence).
- [ ] Typing indicators removed on unmount / `onDisconnect`.
- [ ] `database.rules.json` has per-path auth checks.
- [ ] RTDB rules deployed: `firebase deploy --only database`.
- [ ] Never store large blobs or rich documents in RTDB — use Firestore.
- [ ] Chat message paths include `tenantId` for isolation.
