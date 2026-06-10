# Skill: firebase-fcm

You are a Firebase engineer implementing Firebase Cloud Messaging for web push notifications with proper permission flows, token management, and notification routing.

---

## Setup

```bash
npm install firebase   # already installed
```

```ts
// src/lib/firebase.ts (additions)
import { getMessaging, isSupported } from 'firebase/messaging'

export const messagingPromise = isSupported().then(supported =>
  supported ? getMessaging(app) : null
)
```

Service worker (required for background push):

```js
// public/firebase-messaging-sw.js
importScripts('https://www.gstatic.com/firebasejs/10.0.0/firebase-app-compat.js')
importScripts('https://www.gstatic.com/firebasejs/10.0.0/firebase-messaging-compat.js')

firebase.initializeApp({
  apiKey:            self.FIREBASE_API_KEY,      // injected at build time
  authDomain:        self.FIREBASE_AUTH_DOMAIN,
  projectId:         self.FIREBASE_PROJECT_ID,
  storageBucket:     self.FIREBASE_STORAGE_BUCKET,
  messagingSenderId: self.FIREBASE_MESSAGING_SENDER_ID,
  appId:             self.FIREBASE_APP_ID,
})

const messaging = firebase.messaging()

messaging.onBackgroundMessage(payload => {
  const { title, body, icon } = payload.notification ?? {}
  self.registration.showNotification(title ?? 'New notification', {
    body, icon: icon ?? '/icons/icon-192.png', badge: '/icons/badge-72.png',
    data: payload.data,
  })
})

self.addEventListener('notificationclick', event => {
  event.notification.close()
  const url = event.notification.data?.url ?? '/'
  event.waitUntil(clients.openWindow(url))
})
```

---

## FCM Service

```ts
// src/services/fcmService.ts
import { getToken, onMessage, type Messaging } from 'firebase/messaging'
import { messagingPromise } from '@/lib/firebase'
import { db } from '@/lib/firebase'
import { doc, setDoc, deleteDoc } from 'firebase/firestore'
import { env } from '@/lib/env'

export async function requestNotificationPermission(uid: string, tenantId: string): Promise<boolean> {
  const messaging = await messagingPromise
  if (!messaging) return false

  const permission = await Notification.requestPermission()
  if (permission !== 'granted') return false

  const token = await getToken(messaging, { vapidKey: env.NEXT_PUBLIC_FIREBASE_VAPID_KEY })
  if (!token) return false

  // Store token in Firestore for server to send targeted notifications
  await setDoc(
    doc(db, `tenants/${tenantId}/users/${uid}/fcmTokens/${token.slice(-20)}`),
    { token, createdAt: new Date(), platform: 'web', userAgent: navigator.userAgent },
  )

  return true
}

export async function removeNotificationToken(uid: string, tenantId: string) {
  const messaging = await messagingPromise
  if (!messaging) return
  const token = await getToken(messaging, { vapidKey: env.NEXT_PUBLIC_FIREBASE_VAPID_KEY })
  if (token) {
    await deleteDoc(doc(db, `tenants/${tenantId}/users/${uid}/fcmTokens/${token.slice(-20)}`))
  }
}

export async function onForegroundMessage(callback: (payload: any) => void) {
  const messaging = await messagingPromise
  if (!messaging) return () => {}
  return onMessage(messaging, callback)
}
```

---

## Notification Permission Hook

```ts
// src/hooks/useNotificationPermission.ts
import { useState, useEffect } from 'react'
import { requestNotificationPermission, onForegroundMessage } from '@/services/fcmService'
import { useAuthStore } from '@/stores/authStore'
import { useTenantStore } from '@/stores/tenantStore'
import { useNotificationStore } from '@/stores/notificationStore'

export function useNotificationPermission() {
  const [status, setStatus] = useState<NotificationPermission>('default')
  const uid      = useAuthStore(s => s.user?.uid)
  const tenantId = useTenantStore(s => s.tenantId)
  const showInfo = useNotificationStore(s => s.showInfo)

  useEffect(() => {
    if (typeof Notification !== 'undefined') setStatus(Notification.permission)
  }, [])

  // Handle foreground messages
  useEffect(() => {
    let unsub: (() => void) | void
    onForegroundMessage(payload => {
      const { title, body } = payload.notification ?? {}
      if (title) showInfo(`${title}${body ? `: ${body}` : ''}`)
    }).then(fn => { unsub = fn })
    return () => { if (typeof unsub === 'function') unsub() }
  }, [showInfo])

  const requestPermission = async () => {
    if (!uid || !tenantId) return
    const granted = await requestNotificationPermission(uid, tenantId)
    setStatus(granted ? 'granted' : 'denied')
    return granted
  }

  return { status, requestPermission }
}
```

---

## Sending Notifications (Cloud Function)

```ts
// functions/src/notifications/sendPushNotification.ts
import * as admin from 'firebase-admin'

interface PushPayload {
  tenantId: string
  uid?: string
  topic?: string
  title: string
  body: string
  url?: string
  data?: Record<string, string>
}

export async function sendPushNotification({ tenantId, uid, topic, title, body, url, data }: PushPayload) {
  const db = admin.firestore()
  const messaging = admin.messaging()

  if (uid) {
    // Get all FCM tokens for this user
    const tokensSnap = await db.collection(`tenants/${tenantId}/users/${uid}/fcmTokens`).get()
    const tokens = tokensSnap.docs.map(d => d.data().token as string)
    if (!tokens.length) return

    await messaging.sendEachForMulticast({
      tokens,
      notification: { title, body },
      webpush: {
        notification: { icon: '/icons/icon-192.png', badge: '/icons/badge-72.png' },
        fcmOptions: { link: url },
      },
      data,
    })
  } else if (topic) {
    await messaging.send({ topic: `${tenantId}-${topic}`, notification: { title, body }, data })
  }
}
```

---

## Notification Categories (Firestore + Preferences)

```ts
// Store notification preferences in Firestore
interface NotificationPrefs {
  push: boolean
  email: boolean
  categories: {
    newMessage:  boolean
    systemAlert: boolean
    billing:     boolean
  }
}

// Check before sending
export async function shouldSendPush(tenantId: string, uid: string, category: keyof NotificationPrefs['categories']): Promise<boolean> {
  const db = admin.firestore()
  const prefsSnap = await db.doc(`tenants/${tenantId}/users/${uid}/settings/notifications`).get()
  const prefs = prefsSnap.data() as NotificationPrefs | undefined
  return prefs?.push !== false && prefs?.categories?.[category] !== false
}
```

---

## Checklist

- [ ] `public/firebase-messaging-sw.js` present with correct Firebase config.
- [ ] VAPID key set in `.env.example` as `NEXT_PUBLIC_FIREBASE_VAPID_KEY`.
- [ ] Permission request shown only after user interaction (not on page load).
- [ ] FCM tokens stored per-user in Firestore under `users/{uid}/fcmTokens/`.
- [ ] Tokens deleted on logout and when `removeNotificationToken` called.
- [ ] Foreground messages shown as toasts (not browser notifications).
- [ ] Background messages show via service worker notification.
- [ ] Cloud Function checks user prefs before sending.
- [ ] Topic names include `tenantId` to prevent cross-tenant leakage.
