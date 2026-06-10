# Skill: theme-admin-panel

You are a UI engineer building a runtime theme editor accessible only to admins. It lets admins pick a source colour, preview the generated MD3 palette, customise typography and shape, and save to Firestore so all connected users see the change instantly. The panel is conditionally compiled out of production builds.

---

## Architecture

```
/admin/theme                           ← Admin-only route (PermissionGate: settings:manage)
       │
ThemeEditorPage
  ├── ColorPicker (source colour)      ← generates full MD3 palette live
  ├── PalettePreview (29 roles)        ← shows all swatches
  ├── TypographyPicker                 ← font family selection
  ├── ShapeScalePicker                 ← default / rounded / sharp
  ├── ComponentPreview                 ← live preview of key components
  └── SaveButton → Firestore           ← all users update via onSnapshot
```

---

## 1. Route & Guard

```tsx
// apps/web/src/app/(protected)/admin/theme/page.tsx
import { PermissionGate } from '@/components/atoms/PermissionGate'
import { ThemeEditorPage } from '@/features/theme-admin/components/ThemeEditorPage'

export default function AdminThemePage() {
  return (
    <PermissionGate permission="settings:manage" fallback={<p className="p-8 text-error">Access denied.</p>}>
      <ThemeEditorPage />
    </PermissionGate>
  )
}
```

**Production build exclusion** — disable via Remote Config feature flag:

```ts
// In route layout or page
const showThemeAdmin = useFeatureFlag('themeAdminEnabled')
if (!showThemeAdmin) notFound()
```

Set `themeAdminEnabled: false` in Firebase Remote Config before production deploy. The route still exists but returns 404 for everyone.

---

## 2. Theme Editor State

```ts
// apps/web/src/features/theme-admin/hooks/useThemeEditor.ts
import { useState, useCallback } from 'react'
import { generateMD3Theme, applyThemeToDOM, type MD3ColorRoles } from '@/lib/generateTheme'
import { applyShapeScale } from '@/lib/applyShapeScale'
import { saveTheme, getTheme } from '@/services/themeService'
import { useAuthStore } from '@/stores/authStore'
import { useTenantStore } from '@/stores/tenantStore'
import { toast } from '@/stores/notificationStore'

interface ThemeEditorState {
  sourceColor: string
  fontSans:    string
  shapeScale:  'default' | 'rounded' | 'sharp'
  preview:     { light: MD3ColorRoles; dark: MD3ColorRoles } | null
  saving:      boolean
}

export function useThemeEditor() {
  const uid      = useAuthStore(s => s.user?.uid)
  const tenantId = useTenantStore(s => s.tenantId)
  const [state, setState] = useState<ThemeEditorState>({
    sourceColor: '#6750A4',
    fontSans:    'Roboto',
    shapeScale:  'default',
    preview:     null,
    saving:      false,
  })

  const previewTheme = useCallback((sourceColor: string) => {
    const { light, dark } = generateMD3Theme(sourceColor)
    setState(s => ({ ...s, sourceColor, preview: { light, dark } }))
    // Apply light variant immediately so the page shows live preview
    applyThemeToDOM(light, 'light')
  }, [])

  const updateFont = useCallback((fontSans: string) => {
    setState(s => ({ ...s, fontSans }))
    document.documentElement.style.setProperty('--md-sys-typescale-font-family-brand', `'${fontSans}', system-ui, sans-serif`)
  }, [])

  const updateShape = useCallback((shapeScale: ThemeEditorState['shapeScale']) => {
    setState(s => ({ ...s, shapeScale }))
    applyShapeScale(shapeScale)
  }, [])

  const save = useCallback(async () => {
    if (!state.preview || !uid || !tenantId) return
    setState(s => ({ ...s, saving: true }))
    try {
      await saveTheme(tenantId, uid, {
        id: 'app-theme',
        sourceColor: state.sourceColor,
        fontSans: state.fontSans,
        shapeScale: state.shapeScale,
        light: state.preview.light,
        dark:  state.preview.dark,
      })
      toast.success('Theme saved. All users will see the update.')
    } catch {
      toast.error('Failed to save theme. Please try again.')
    } finally {
      setState(s => ({ ...s, saving: false }))
    }
  }, [state, uid, tenantId])

  return { state, previewTheme, updateFont, updateShape, save }
}
```

---

## 3. Colour Picker with Live Preview

```tsx
// apps/web/src/features/theme-admin/components/ThemeEditorPage/ThemeEditorPage.tsx
'use client'
import { useThemeEditor } from '../hooks/useThemeEditor'
import { PalettePreview } from './PalettePreview'
import { Button } from '@/components/atoms/Button'
import { Select } from '@/components/atoms/Select'
import { ComponentPreview } from './ComponentPreview'

const FONT_OPTIONS = [
  { value: 'Roboto',     label: 'Roboto (MD3 Default)' },
  { value: 'Inter',      label: 'Inter' },
  { value: 'Poppins',    label: 'Poppins' },
  { value: 'DM Sans',    label: 'DM Sans' },
  { value: 'Plus Jakarta Sans', label: 'Plus Jakarta Sans' },
  { value: 'Nunito',     label: 'Nunito' },
]

const SHAPE_OPTIONS = [
  { value: 'default', label: 'Default (MD3)' },
  { value: 'rounded', label: 'Rounded (friendly)' },
  { value: 'sharp',   label: 'Sharp (professional)' },
]

export function ThemeEditorPage() {
  const { state, previewTheme, updateFont, updateShape, save } = useThemeEditor()

  return (
    <div className="max-w-4xl mx-auto p-6 flex flex-col gap-8">
      <div>
        <h1 className="text-headline-medium mb-1">Theme Editor</h1>
        <p className="text-body-medium text-on-surface-variant">
          Changes save to Firestore and update all users in real time.
        </p>
      </div>

      {/* Source colour */}
      <section className="flex flex-col gap-3">
        <h2 className="text-title-large">Source colour</h2>
        <p className="text-body-small text-on-surface-variant">
          The entire MD3 palette is generated from this single colour.
        </p>
        <div className="flex items-center gap-4">
          <input
            type="color"
            value={state.sourceColor}
            onChange={e => previewTheme(e.target.value)}
            className="h-12 w-20 rounded-lg cursor-pointer border-2 border-outline p-0.5"
          />
          <span className="text-body-large font-mono">{state.sourceColor}</span>
        </div>
      </section>

      {/* Generated palette */}
      {state.preview && <PalettePreview roles={state.preview.light} label="Light palette" />}
      {state.preview && <PalettePreview roles={state.preview.dark}  label="Dark palette"  />}

      {/* Typography */}
      <section className="flex flex-col gap-3">
        <h2 className="text-title-large">Typography</h2>
        <Select label="Font family" options={FONT_OPTIONS} value={state.fontSans} onChange={updateFont} />
        <p className="text-body-medium" style={{ fontFamily: `'${state.fontSans}', sans-serif` }}>
          The quick brown fox jumps over the lazy dog.
        </p>
      </section>

      {/* Shape scale */}
      <section className="flex flex-col gap-3">
        <h2 className="text-title-large">Shape scale</h2>
        <Select label="Corner radius" options={SHAPE_OPTIONS} value={state.shapeScale} onChange={v => updateShape(v as any)} />
      </section>

      {/* Live component preview */}
      <section className="flex flex-col gap-3">
        <h2 className="text-title-large">Live preview</h2>
        <ComponentPreview />
      </section>

      <Button onClick={save} loading={state.saving} className="self-start">
        Save theme for all users
      </Button>
    </div>
  )
}
```

---

## 4. Palette Preview Component

```tsx
// apps/web/src/features/theme-admin/components/PalettePreview/PalettePreview.tsx
import type { MD3ColorRoles } from '@/lib/generateTheme'
import { cn } from '@/lib/cn'

interface Swatch { label: string; bg: string; text: string }

function Swatch({ label, bg, text }: Swatch) {
  return (
    <div className="flex flex-col rounded-md overflow-hidden border border-outline-variant">
      <div className="h-16 flex items-end p-2" style={{ backgroundColor: bg }}>
        <span className="text-label-small" style={{ color: text }}>{label}</span>
      </div>
      <div className="h-8 flex items-center px-2" style={{ backgroundColor: text }}>
        <span className="text-label-small" style={{ color: bg }}>on {label}</span>
      </div>
    </div>
  )
}

export function PalettePreview({ roles, label }: { roles: MD3ColorRoles; label: string }) {
  const groups: [string, string, string][] = [
    ['Primary',    roles.primary,          roles.onPrimary],
    ['P-Container',roles.primaryContainer,  roles.onPrimaryContainer],
    ['Secondary',  roles.secondary,         roles.onSecondary],
    ['S-Container',roles.secondaryContainer,roles.onSecondaryContainer],
    ['Tertiary',   roles.tertiary,          roles.onTertiary],
    ['T-Container',roles.tertiaryContainer, roles.onTertiaryContainer],
    ['Error',      roles.error,             roles.onError],
    ['E-Container',roles.errorContainer,    roles.onErrorContainer],
    ['Surface',    roles.surface,           roles.onSurface],
    ['Surf-Var',   roles.surfaceVariant,    roles.onSurfaceVariant],
    ['Surf-Cont',  roles.surfaceContainer,  roles.onSurface],
    ['Outline',    roles.outline,           roles.surface],
  ]

  return (
    <div>
      <p className="text-label-large mb-3 text-on-surface-variant">{label}</p>
      <div className="grid grid-cols-3 sm:grid-cols-4 md:grid-cols-6 gap-2">
        {groups.map(([l, bg, text]) => <Swatch key={l} label={l} bg={bg} text={text} />)}
      </div>
    </div>
  )
}
```

---

## 5. Component Preview (shows real components with live theme)

```tsx
// apps/web/src/features/theme-admin/components/ComponentPreview/ComponentPreview.tsx
import { Button } from '@/components/atoms/Button'
import { Card } from '@/components/atoms/Card'
import { Chip } from '@/components/atoms/Chip'
import { Badge } from '@/components/atoms/Badge'
import { TextField } from '@/components/atoms/TextField'
import { Switch } from '@/components/atoms/Switch'
import { LinearProgress } from '@/components/atoms/Progress'

export function ComponentPreview() {
  return (
    <div className="flex flex-col gap-6 p-6 rounded-xl bg-surface border border-outline-variant">
      {/* Buttons */}
      <div className="flex flex-wrap gap-3">
        <Button variant="filled">Filled</Button>
        <Button variant="tonal">Tonal</Button>
        <Button variant="outlined">Outlined</Button>
        <Button variant="text">Text</Button>
        <Button variant="elevated">Elevated</Button>
      </div>

      {/* Cards */}
      <div className="grid grid-cols-3 gap-3">
        <Card variant="elevated"  className="p-3"><p className="text-body-small">Elevated</p></Card>
        <Card variant="filled"    className="p-3"><p className="text-body-small">Filled</p></Card>
        <Card variant="outlined"  className="p-3"><p className="text-body-small">Outlined</p></Card>
      </div>

      {/* Chips */}
      <div className="flex flex-wrap gap-2">
        <Chip label="Assist" />
        <Chip label="Filter" selected />
        <Chip label="Input" onRemove={() => {}} />
      </div>

      {/* Badges */}
      <div className="flex gap-6">
        <Badge count={3}><Button variant="tonal">Notifications</Button></Badge>
        <Badge dot><Button variant="outlined">Status</Button></Badge>
      </div>

      {/* TextField */}
      <TextField label="Email address" placeholder="you@example.com" />

      {/* Switch */}
      <Switch label="Enable notifications" checked={false} onCheckedChange={() => {}} />

      {/* Progress */}
      <div className="flex flex-col gap-2">
        <LinearProgress value={65} />
        <LinearProgress indeterminate />
      </div>

      {/* Typography scale */}
      <div className="flex flex-col gap-1">
        <p className="text-display-small">Display Small</p>
        <p className="text-headline-medium">Headline Medium</p>
        <p className="text-title-large">Title Large</p>
        <p className="text-body-large">Body Large — the quick brown fox</p>
        <p className="text-label-medium text-on-surface-variant">Label Medium</p>
      </div>
    </div>
  )
}
```

---

## 6. Firestore Rules for Theme Config

```javascript
// firestore.rules
match /tenants/{tenantId}/settings/theme {
  allow read:  if isSignedIn() && hasTenant(tenantId);
  allow write: if isSignedIn() && hasTenant(tenantId) && hasRole('admin');
}
```

---

## Production Disable Pattern

```ts
// Remove via Remote Config — no code deletion needed
// Set in Firebase Console: themeAdminEnabled = false

// OR: compile-time exclusion with Next.js config
// next.config.ts
const config = {
  env: {
    ENABLE_THEME_ADMIN: process.env.ENABLE_THEME_ADMIN ?? 'false',
  },
}
// In page:
if (process.env.ENABLE_THEME_ADMIN !== 'true') return notFound()
```

---

## Checklist

- [ ] `/admin/theme` route behind `PermissionGate permission="settings:manage"`.
- [ ] `themeAdminEnabled` Remote Config flag gates the page.
- [ ] Colour picker generates full MD3 palette from single hex via `generateMD3Theme`.
- [ ] Live preview updates CSS vars on every colour change — no save required to preview.
- [ ] Font family change applied immediately to `--md-sys-typescale-font-family-brand`.
- [ ] Shape scale has three presets; updates all `--md-sys-shape-corner-*` vars.
- [ ] Save writes to `tenants/${tenantId}/settings/theme` in Firestore.
- [ ] All connected clients update via `useLiveTheme()` onSnapshot subscription.
- [ ] Firestore rule: only `admin` can write; all tenant members can read.
- [ ] Production deploy uses Remote Config or env var to disable the route.
