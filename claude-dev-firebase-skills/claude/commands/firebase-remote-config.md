# Skill: firebase-remote-config

You are a Firebase engineer implementing Remote Config and A/B Testing for feature flags, gradual rollouts, and personalised experiences — without a redeployment.

---

## Setup

```ts
// src/lib/firebase.ts (additions)
import { getRemoteConfig, fetchAndActivate, getValue, connectRemoteConfigEmulator } from 'firebase/remote-config'

export const remoteConfig = getRemoteConfig(app)
remoteConfig.settings = {
  minimumFetchIntervalMillis: process.env.NODE_ENV === 'development' ? 0 : 3_600_000, // 1hr prod
  fetchTimeoutMillis: 10_000,
}

// Define defaults — app works correctly without a fetch
remoteConfig.defaultConfig = {
  maintenance_mode:           false,
  new_dashboard_enabled:      false,
  max_upload_size_mb:         10,
  promo_banner_text:          '',
  checkout_v2_enabled:        false,
  min_app_version:            '1.0.0',
}
```

---

## Remote Config Service

```ts
// src/services/remoteConfigService.ts
import { fetchAndActivate, getValue, getBoolean, getString, getNumber } from 'firebase/remote-config'
import { remoteConfig } from '@/lib/firebase'

export async function refreshRemoteConfig(): Promise<void> {
  await fetchAndActivate(remoteConfig)
}

export const rc = {
  bool:   (key: string): boolean => getBoolean(remoteConfig, key),
  string: (key: string): string  => getString(remoteConfig, key),
  number: (key: string): number  => getNumber(remoteConfig, key),
  json:   <T>(key: string): T | null => {
    try { return JSON.parse(getString(remoteConfig, key)) as T }
    catch { return null }
  },
}
```

---

## Remote Config Store (Zustand)

```ts
// src/stores/remoteConfigStore.ts
import { create } from 'zustand'
import { refreshRemoteConfig, rc } from '@/services/remoteConfigService'

interface RemoteConfigState {
  loaded: boolean
  maintenanceMode:       boolean
  newDashboardEnabled:   boolean
  maxUploadSizeMb:       number
  promoBannerText:       string
  checkoutV2Enabled:     boolean
  refresh: () => Promise<void>
}

export const useRemoteConfigStore = create<RemoteConfigState>()(set => ({
  loaded:               false,
  maintenanceMode:      false,
  newDashboardEnabled:  false,
  maxUploadSizeMb:      10,
  promoBannerText:      '',
  checkoutV2Enabled:    false,
  refresh: async () => {
    await refreshRemoteConfig()
    set({
      loaded:              true,
      maintenanceMode:     rc.bool('maintenance_mode'),
      newDashboardEnabled: rc.bool('new_dashboard_enabled'),
      maxUploadSizeMb:     rc.number('max_upload_size_mb'),
      promoBannerText:     rc.string('promo_banner_text'),
      checkoutV2Enabled:   rc.bool('checkout_v2_enabled'),
    })
  },
}))
```

Bootstrap in root layout:
```ts
useEffect(() => { useRemoteConfigStore.getState().refresh() }, [])
```

---

## Feature Flag Hook

```ts
// src/hooks/useFeatureFlag.ts
import { useRemoteConfigStore } from '@/stores/remoteConfigStore'

type FlagKey = keyof Omit<ReturnType<typeof useRemoteConfigStore.getState>, 'loaded' | 'refresh'>

export function useFeatureFlag(flag: FlagKey) {
  return useRemoteConfigStore(s => s[flag])
}
```

Usage:
```tsx
const dashboardV2 = useFeatureFlag('newDashboardEnabled')
return dashboardV2 ? <DashboardV2 /> : <DashboardV1 />
```

---

## Maintenance Mode Gate

```tsx
// src/components/organisms/MaintenanceGate/MaintenanceGate.tsx
import { useRemoteConfigStore } from '@/stores/remoteConfigStore'

export function MaintenanceGate({ children }: { children: React.ReactNode }) {
  const maintenance = useRemoteConfigStore(s => s.maintenanceMode)
  if (maintenance) return (
    <div className="min-h-screen flex items-center justify-center bg-surface">
      <div className="text-center max-w-md p-8">
        <h1 className="text-headline-large mb-4">We'll be right back</h1>
        <p className="text-body-large text-on-surface-variant">
          We're performing scheduled maintenance. Check back shortly.
        </p>
      </div>
    </div>
  )
  return <>{children}</>
}
```

---

## A/B Testing Integration

Set conditions in Firebase Console (e.g. "new_feature_variant": "control" | "variant_a" | "variant_b"):

```ts
// src/hooks/useABVariant.ts
import { useRemoteConfigStore } from '@/stores/remoteConfigStore'
import { rc } from '@/services/remoteConfigService'

export function useABVariant(experimentKey: string): string {
  // Not in store — read directly after config loaded
  const loaded = useRemoteConfigStore(s => s.loaded)
  if (!loaded) return 'control'
  return rc.string(experimentKey)
}
```

---

## Version Gate (force update)

```ts
// src/lib/versionCheck.ts
import { rc } from '@/services/remoteConfigService'

export function isVersionSupported(currentVersion: string): boolean {
  const minVersion = rc.string('min_app_version')
  const parse = (v: string) => v.split('.').map(Number)
  const [majCurr, minCurr, patCurr] = parse(currentVersion)
  const [majMin, minMin, patMin]     = parse(minVersion)
  return majCurr > majMin
    || (majCurr === majMin && minCurr > minMin)
    || (majCurr === majMin && minCurr === minMin && patCurr >= patMin)
}
```

---

## Checklist

- [ ] `defaultConfig` covers all keys — app functions without a fetch.
- [ ] `minimumFetchIntervalMillis` is 0 in dev, 3600000 (1hr) in prod.
- [ ] All Remote Config keys typed in the Zustand store — no raw `rc.string()` calls in components.
- [ ] `MaintenanceGate` wraps root layout.
- [ ] Feature flags use `useFeatureFlag` hook — never `rc.bool()` directly in components.
- [ ] A/B variants logged to analytics for experiment tracking.
- [ ] Remote Config rules in Firebase Console limit writes to admins.
