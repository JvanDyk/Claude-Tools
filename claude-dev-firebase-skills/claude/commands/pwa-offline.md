# Skill: pwa-offline

You are a PWA engineer making a Next.js + Firebase application installable and fully functional offline with service workers, cache strategies, and offline-first data patterns.

---

## Setup

```bash
npm install next-pwa workbox-precaching workbox-routing workbox-strategies workbox-expiration workbox-cacheable-response
```

```ts
// next.config.ts
import withPWA from 'next-pwa'

const config = withPWA({
  dest: 'public',
  disable: process.env.NODE_ENV === 'development',
  register: true,
  skipWaiting: true,
  runtimeCaching: [
    {
      urlPattern: /^https:\/\/fonts\.googleapis\.com\/.*/,
      handler: 'CacheFirst',
      options: { cacheName: 'google-fonts', expiration: { maxEntries: 10, maxAgeSeconds: 365 * 24 * 60 * 60 } },
    },
    {
      urlPattern: /^https:\/\/firebasestorage\.googleapis\.com\/.*/,
      handler: 'CacheFirst',
      options: { cacheName: 'firebase-storage', expiration: { maxEntries: 100, maxAgeSeconds: 7 * 24 * 60 * 60 } },
    },
    {
      urlPattern: /^https:\/\/.*\.googleapis\.com\/.*/,
      handler: 'NetworkFirst',
      options: { cacheName: 'firebase-api', networkTimeoutSeconds: 3 },
    },
  ],
})({
  // existing next config
})

export default config
```

---

## Web App Manifest

```json
// public/manifest.json
{
  "name":             "Your App",
  "short_name":       "App",
  "description":      "App description",
  "start_url":        "/",
  "display":          "standalone",
  "orientation":      "portrait-primary",
  "background_color": "#FFFBFE",
  "theme_color":      "#6750A4",
  "icons": [
    { "src": "/icons/icon-72.png",   "sizes": "72x72",   "type": "image/png" },
    { "src": "/icons/icon-96.png",   "sizes": "96x96",   "type": "image/png" },
    { "src": "/icons/icon-128.png",  "sizes": "128x128", "type": "image/png" },
    { "src": "/icons/icon-144.png",  "sizes": "144x144", "type": "image/png" },
    { "src": "/icons/icon-152.png",  "sizes": "152x152", "type": "image/png" },
    { "src": "/icons/icon-192.png",  "sizes": "192x192", "type": "image/png", "purpose": "any maskable" },
    { "src": "/icons/icon-384.png",  "sizes": "384x384", "type": "image/png" },
    { "src": "/icons/icon-512.png",  "sizes": "512x512", "type": "image/png", "purpose": "any maskable" }
  ],
  "screenshots": [
    { "src": "/screenshots/desktop.png", "sizes": "1280x800", "type": "image/png", "form_factor": "wide" },
    { "src": "/screenshots/mobile.png",  "sizes": "390x844",  "type": "image/png", "form_factor": "narrow" }
  ],
  "categories":       ["productivity", "business"],
  "shortcuts": [
    { "name": "Dashboard", "url": "/dashboard", "icons": [{ "src": "/icons/icon-96.png", "sizes": "96x96" }] }
  ]
}
```

---

## Meta Tags in Layout

```tsx
// src/app/layout.tsx
export const metadata = {
  manifest: '/manifest.json',
  themeColor: '#6750A4',
  appleWebApp: { capable: true, statusBarStyle: 'default', title: 'App' },
  viewport: { width: 'device-width', initialScale: 1, viewportFit: 'cover' },
}
```

---

## Offline Indicator

```tsx
// src/hooks/useOnlineStatus.ts
import { useEffect, useState } from 'react'

export function useOnlineStatus() {
  const [online, setOnline] = useState(typeof navigator !== 'undefined' ? navigator.onLine : true)
  useEffect(() => {
    const on  = () => setOnline(true)
    const off = () => setOnline(false)
    window.addEventListener('online', on)
    window.addEventListener('offline', off)
    return () => { window.removeEventListener('online', on); window.removeEventListener('offline', off) }
  }, [])
  return online
}
```

```tsx
// src/components/organisms/OfflineBanner/OfflineBanner.tsx
import { useOnlineStatus } from '@/hooks/useOnlineStatus'
import { WifiOff } from 'lucide-react'

export function OfflineBanner() {
  const online = useOnlineStatus()
  if (online) return null
  return (
    <div className="fixed top-0 inset-x-0 z-50 bg-warning text-on-surface px-4 py-2 flex items-center justify-center gap-2 text-label-medium">
      <WifiOff className="h-4 w-4" /> You're offline — some features may be unavailable
    </div>
  )
}
```

---

## Firestore Offline Persistence

```ts
// src/lib/firebase.ts — enable offline persistence
import { enableIndexedDbPersistence } from 'firebase/firestore'

if (typeof window !== 'undefined') {
  enableIndexedDbPersistence(db).catch(err => {
    if (err.code === 'failed-precondition') {
      // Multiple tabs open — offline only works in one tab
      console.warn('Firestore offline persistence: multiple tabs open')
    } else if (err.code === 'unimplemented') {
      console.warn('Firestore offline persistence: browser not supported')
    }
  })
}
```

With the Firebase Modular SDK (v10+) use:
```ts
import { initializeFirestore, persistentLocalCache, persistentMultipleTabManager } from 'firebase/firestore'
export const db = initializeFirestore(app, {
  localCache: persistentLocalCache({ tabManager: persistentMultipleTabManager() }),
})
```

---

## Install Prompt

```ts
// src/hooks/useInstallPrompt.ts
import { useEffect, useState } from 'react'

export function useInstallPrompt() {
  const [prompt, setPrompt] = useState<BeforeInstallPromptEvent | null>(null)
  const [installed, setInstalled] = useState(false)

  useEffect(() => {
    const handler = (e: Event) => { e.preventDefault(); setPrompt(e as BeforeInstallPromptEvent) }
    window.addEventListener('beforeinstallprompt', handler)
    window.addEventListener('appinstalled', () => setInstalled(true))
    return () => window.removeEventListener('beforeinstallprompt', handler)
  }, [])

  const install = async () => {
    if (!prompt) return
    prompt.prompt()
    const { outcome } = await prompt.userChoice
    if (outcome === 'accepted') setInstalled(true)
    setPrompt(null)
  }

  return { canInstall: !!prompt && !installed, install }
}
```

---

## Checklist

- [ ] `manifest.json` has all icon sizes including 512x512 maskable.
- [ ] `theme_color` matches brand primary colour token.
- [ ] `next-pwa` configured with appropriate cache strategies.
- [ ] Firestore offline persistence enabled (multi-tab safe).
- [ ] `OfflineBanner` shown when `navigator.onLine === false`.
- [ ] Install prompt handled — shown to eligible users.
- [ ] `screenshots` in manifest for enhanced install UI.
- [ ] Lighthouse PWA score ≥ 90.
- [ ] App works without network for read-only views.
