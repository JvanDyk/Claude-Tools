# Skill: session-management

You are a security engineer implementing robust session management: token lifecycle, idle timeout, concurrent session control, and remember-me behaviour.

---

## Firebase Token Lifecycle

Firebase ID tokens expire after **1 hour**. The Firebase SDK refreshes them automatically. Never build custom JWT expiry logic — let the SDK manage it.

```
Firebase SDK auto-refreshes when:
- Token expires (every 60 min)
- App gains focus after background
- Developer calls getIdToken(true)
```

---

## 1. Session Persistence

```ts
// src/lib/authPersistence.ts
import { setPersistence, browserLocalStorage, browserSessionStorage, inMemoryPersistence } from 'firebase/auth'
import { auth } from '@/lib/firebase'

type PersistenceMode = 'local' | 'session' | 'none'

export async function setAuthPersistence(mode: PersistenceMode) {
  const p = {
    local:   browserLocalStorage,
    session: browserSessionStorage,
    none:    inMemoryPersistence,
  }[mode]
  await setPersistence(auth, p)
}
```

Use at login:
```ts
// Remember me = local; default = session
await setAuthPersistence(rememberMe ? 'local' : 'session')
await signIn(email, password)
```

---

## 2. Idle Timeout

```ts
// src/lib/idleTimer.ts
type IdleCallback = () => void

export function createIdleTimer(timeoutMs: number, onIdle: IdleCallback) {
  const EVENTS = ['mousemove', 'keydown', 'pointerdown', 'scroll', 'touchstart', 'visibilitychange']
  let timer: ReturnType<typeof setTimeout>

  const reset = () => {
    clearTimeout(timer)
    timer = setTimeout(onIdle, timeoutMs)
  }

  EVENTS.forEach(e => window.addEventListener(e, reset, { passive: true }))
  reset()

  return () => {
    clearTimeout(timer)
    EVENTS.forEach(e => window.removeEventListener(e, reset))
  }
}
```

```ts
// src/hooks/useIdleTimeout.ts
import { useEffect } from 'react'
import { createIdleTimer } from '@/lib/idleTimer'
import { logout } from '@/services/authService'
import { useAuthStore } from '@/stores/authStore'
import { useNotificationStore } from '@/stores/notificationStore'

const IDLE_MS = 30 * 60 * 1000   // 30 minutes

export function useIdleTimeout() {
  const user       = useAuthStore(s => s.user)
  const showWarning = useNotificationStore(s => s.showWarning)

  useEffect(() => {
    if (!user) return

    let warnTimer: ReturnType<typeof setTimeout>

    const cleanup = createIdleTimer(IDLE_MS, async () => {
      showWarning('You have been signed out due to inactivity.')
      await logout()
    })

    // Warn 5 min before timeout
    warnTimer = setTimeout(() => {
      showWarning('You will be signed out in 5 minutes due to inactivity.')
    }, IDLE_MS - 5 * 60 * 1000)

    return () => { cleanup(); clearTimeout(warnTimer) }
  }, [user, showWarning])
}
```

Wire in root layout: `useIdleTimeout()`

---

## 3. Concurrent Session Management (Cloud Function)

```ts
// functions/src/auth/sessionManager.ts
import * as admin from 'firebase-admin'
import { db } from '../lib/admin'

interface SessionRecord {
  uid: string
  tenantId: string
  createdAt: Date
  deviceInfo: string
  lastSeen: Date
  sessionId: string
}

export async function createSession(uid: string, tenantId: string, deviceInfo: string): Promise<string> {
  const sessionId = admin.firestore().collection('_').doc().id
  await db.doc(`tenants/${tenantId}/users/${uid}/sessions/${sessionId}`).set({
    uid, tenantId, deviceInfo, sessionId,
    createdAt: new Date(), lastSeen: new Date(),
  })
  return sessionId
}

export async function listSessions(uid: string, tenantId: string): Promise<SessionRecord[]> {
  const snap = await db.collection(`tenants/${tenantId}/users/${uid}/sessions`).get()
  return snap.docs.map(d => d.data() as SessionRecord)
}

export async function revokeSession(uid: string, tenantId: string, sessionId: string) {
  await db.doc(`tenants/${tenantId}/users/${uid}/sessions/${sessionId}`).delete()
  // Revoke all Firebase refresh tokens for this user
  await admin.auth().revokeRefreshTokens(uid)
}

export async function revokeAllSessions(uid: string, tenantId: string) {
  const snap = await db.collection(`tenants/${tenantId}/users/${uid}/sessions`).get()
  const batch = db.batch()
  snap.docs.forEach(d => batch.delete(d.ref))
  await batch.commit()
  await admin.auth().revokeRefreshTokens(uid)
}
```

---

## 4. Active Sessions UI

```tsx
// src/features/settings/components/ActiveSessions/ActiveSessions.tsx
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import { api } from '@/lib/apiClient'
import { Button } from '@/components/atoms/Button'
import { Monitor, Smartphone, Trash2 } from 'lucide-react'

export function ActiveSessions() {
  const qc = useQueryClient()
  const { data: sessions = [] } = useQuery({ queryKey: ['sessions'], queryFn: () => api.get<any[]>('/api/sessions') })
  const revoke = useMutation({
    mutationFn: (sessionId: string) => api.delete(`/api/sessions/${sessionId}`),
    onSuccess: () => qc.invalidateQueries({ queryKey: ['sessions'] }),
  })

  return (
    <div className="flex flex-col gap-3">
      {sessions.map(s => (
        <div key={s.sessionId} className="flex items-center gap-3 p-4 rounded-xl border border-outline-variant">
          {s.deviceInfo?.includes('Mobile') ? <Smartphone className="h-5 w-5" /> : <Monitor className="h-5 w-5" />}
          <div className="flex-1">
            <p className="text-body-medium font-medium">{s.deviceInfo}</p>
            <p className="text-body-small text-on-surface-variant">Last active: {new Date(s.lastSeen).toLocaleString()}</p>
          </div>
          <Button variant="text" onClick={() => revoke.mutate(s.sessionId)}>
            <Trash2 className="h-4 w-4" /> Revoke
          </Button>
        </div>
      ))}
    </div>
  )
}
```

---

## 5. Token Refresh on Tab Focus

```ts
// src/lib/tokenRefresh.ts
export function initTokenRefreshOnFocus() {
  document.addEventListener('visibilitychange', async () => {
    if (document.visibilityState === 'visible') {
      const { auth } = await import('@/lib/firebase')
      if (auth.currentUser) await auth.currentUser.getIdToken(true)
    }
  })
}
```

Call once in root layout.

---

## Checklist

- [ ] `setPersistence` called before `signIn` — respects "Remember me" toggle.
- [ ] `useIdleTimeout` active in root layout — signs out after 30 min idle.
- [ ] 5-minute warning shown before idle logout.
- [ ] Sessions stored per-user in Firestore.
- [ ] `revokeRefreshTokens` called when revoking sessions.
- [ ] Active sessions page in account settings.
- [ ] Token refreshed on tab focus (prevents stale token errors after sleep).
