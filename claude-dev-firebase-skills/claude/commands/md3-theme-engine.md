# Skill: md3-theme-engine

You are a design-systems engineer implementing the full Material Design 3 colour system with tonal palette generation, all role tokens, dynamic runtime updates, and a Firestore-persisted theme configuration that makes every component update without a rebuild.

Reference: https://m3.material.io/styles/color/the-color-system/key-colors-tones

---

## MD3 Colour System Overview

```
Source colour (brand hex)
        ↓
Tonal Palette (0–100 tone scale per hue)
        ↓
Color Roles (primary, on-primary, primary-container, on-primary-container, …)
        ↓
CSS Custom Properties → Tailwind tokens → Components
```

---

## 1. Full MD3 Color Role Definitions

Material Design 3 defines **29 color roles** across 6 groups. All must be present.

```css
/* apps/web/src/styles/tokens.css */
:root {
  /* ── Primary ── */
  --md-sys-color-primary:                  103 80 164;
  --md-sys-color-on-primary:               255 255 255;
  --md-sys-color-primary-container:        234 221 255;
  --md-sys-color-on-primary-container:     33 0 93;
  --md-sys-color-inverse-primary:          208 188 255;

  /* ── Secondary ── */
  --md-sys-color-secondary:                98 91 113;
  --md-sys-color-on-secondary:             255 255 255;
  --md-sys-color-secondary-container:      232 222 248;
  --md-sys-color-on-secondary-container:   30 25 43;

  /* ── Tertiary ── */
  --md-sys-color-tertiary:                 125 82 96;
  --md-sys-color-on-tertiary:              255 255 255;
  --md-sys-color-tertiary-container:       255 216 228;
  --md-sys-color-on-tertiary-container:    49 17 29;

  /* ── Error ── */
  --md-sys-color-error:                    179 38 30;
  --md-sys-color-on-error:                 255 255 255;
  --md-sys-color-error-container:          249 222 220;
  --md-sys-color-on-error-container:       65 14 11;

  /* ── Surface ── */
  --md-sys-color-surface:                  255 251 254;
  --md-sys-color-on-surface:               28 27 31;
  --md-sys-color-surface-variant:          231 224 236;
  --md-sys-color-on-surface-variant:       74 69 78;
  --md-sys-color-surface-container-lowest: 255 255 255;
  --md-sys-color-surface-container-low:    247 242 250;
  --md-sys-color-surface-container:        243 237 247;
  --md-sys-color-surface-container-high:   236 230 240;
  --md-sys-color-surface-container-highest:230 224 234;
  --md-sys-color-inverse-surface:          49 48 51;
  --md-sys-color-inverse-on-surface:       244 239 244;

  /* ── Outline ── */
  --md-sys-color-outline:                  121 116 126;
  --md-sys-color-outline-variant:          202 196 208;

  /* ── Shadow / Scrim ── */
  --md-sys-color-shadow:                   0 0 0;
  --md-sys-color-scrim:                    0 0 0;

  /* ── Custom semantic ── */
  --md-sys-color-success:                  52 168 83;
  --md-sys-color-on-success:               255 255 255;
  --md-sys-color-success-container:        198 239 208;
  --md-sys-color-on-success-container:     0 57 20;
  --md-sys-color-warning:                  251 188 5;
  --md-sys-color-on-warning:               0 0 0;
  --md-sys-color-warning-container:        255 243 197;
  --md-sys-color-on-warning-container:     65 48 0;
  --md-sys-color-info:                     66 133 244;
  --md-sys-color-on-info:                  255 255 255;

  /* ── Typography ── */
  --md-sys-typescale-font-family-brand:    'Roboto', system-ui, sans-serif;
  --md-sys-typescale-font-family-plain:    'Roboto', system-ui, sans-serif;
  --md-sys-typescale-font-family-mono:     'Roboto Mono', monospace;

  /* ── Shape ── */
  --md-sys-shape-corner-none:   0px;
  --md-sys-shape-corner-extra-small: 4px;
  --md-sys-shape-corner-small:  8px;
  --md-sys-shape-corner-medium: 12px;
  --md-sys-shape-corner-large:  16px;
  --md-sys-shape-corner-extra-large: 28px;
  --md-sys-shape-corner-full:   9999px;

  /* ── Elevation (tonal overlay opacity for dark mode) ── */
  --md-sys-elevation-level0: 0;
  --md-sys-elevation-level1: 0.05;
  --md-sys-elevation-level2: 0.08;
  --md-sys-elevation-level3: 0.11;
  --md-sys-elevation-level4: 0.12;
  --md-sys-elevation-level5: 0.14;
}

/* ── Dark theme ─────────────────────────────────────────────────────────── */
.dark {
  --md-sys-color-primary:                  208 188 255;
  --md-sys-color-on-primary:               55 30 115;
  --md-sys-color-primary-container:        79 55 139;
  --md-sys-color-on-primary-container:     234 221 255;
  --md-sys-color-inverse-primary:          103 80 164;

  --md-sys-color-secondary:                204 194 220;
  --md-sys-color-on-secondary:             51 45 65;
  --md-sys-color-secondary-container:      74 68 88;
  --md-sys-color-on-secondary-container:   232 222 248;

  --md-sys-color-tertiary:                 239 184 200;
  --md-sys-color-on-tertiary:              73 37 50;
  --md-sys-color-tertiary-container:       99 59 72;
  --md-sys-color-on-tertiary-container:    255 216 228;

  --md-sys-color-error:                    242 184 181;
  --md-sys-color-on-error:                 96 20 16;
  --md-sys-color-error-container:          140 29 24;
  --md-sys-color-on-error-container:       249 222 220;

  --md-sys-color-surface:                  28 27 31;
  --md-sys-color-on-surface:               230 225 229;
  --md-sys-color-surface-variant:          74 69 78;
  --md-sys-color-on-surface-variant:       202 196 208;
  --md-sys-color-surface-container-lowest: 20 18 24;
  --md-sys-color-surface-container-low:    29 27 32;
  --md-sys-color-surface-container:        36 35 38;
  --md-sys-color-surface-container-high:   43 42 46;
  --md-sys-color-surface-container-highest:54 52 55;
  --md-sys-color-inverse-surface:          230 225 229;
  --md-sys-color-inverse-on-surface:       49 48 51;

  --md-sys-color-outline:                  147 143 153;
  --md-sys-color-outline-variant:          74 69 78;
}
```

---

## 2. Tailwind Config — Map All 29 Roles

```ts
// apps/web/tailwind.config.ts
function mdColor(role: string) {
  return `rgb(var(--md-sys-color-${role}) / <alpha-value>)`
}

export default {
  darkMode: 'class',
  content: ['./src/**/*.{ts,tsx}'],
  theme: {
    extend: {
      colors: {
        // Primary group
        primary:                  mdColor('primary'),
        'on-primary':             mdColor('on-primary'),
        'primary-container':      mdColor('primary-container'),
        'on-primary-container':   mdColor('on-primary-container'),
        'inverse-primary':        mdColor('inverse-primary'),
        // Secondary group
        secondary:                mdColor('secondary'),
        'on-secondary':           mdColor('on-secondary'),
        'secondary-container':    mdColor('secondary-container'),
        'on-secondary-container': mdColor('on-secondary-container'),
        // Tertiary group
        tertiary:                 mdColor('tertiary'),
        'on-tertiary':            mdColor('on-tertiary'),
        'tertiary-container':     mdColor('tertiary-container'),
        'on-tertiary-container':  mdColor('on-tertiary-container'),
        // Error group
        error:                    mdColor('error'),
        'on-error':               mdColor('on-error'),
        'error-container':        mdColor('error-container'),
        'on-error-container':     mdColor('on-error-container'),
        // Surface group
        surface:                    mdColor('surface'),
        'on-surface':               mdColor('on-surface'),
        'surface-variant':          mdColor('surface-variant'),
        'on-surface-variant':       mdColor('on-surface-variant'),
        'surface-container-lowest': mdColor('surface-container-lowest'),
        'surface-container-low':    mdColor('surface-container-low'),
        'surface-container':        mdColor('surface-container'),
        'surface-container-high':   mdColor('surface-container-high'),
        'surface-container-highest':mdColor('surface-container-highest'),
        'inverse-surface':          mdColor('inverse-surface'),
        'inverse-on-surface':       mdColor('inverse-on-surface'),
        // Outline group
        outline:                  mdColor('outline'),
        'outline-variant':        mdColor('outline-variant'),
        // Semantic extras
        success:                  mdColor('success'),
        'on-success':             mdColor('on-success'),
        'success-container':      mdColor('success-container'),
        'on-success-container':   mdColor('on-success-container'),
        warning:                  mdColor('warning'),
        'on-warning':             mdColor('on-warning'),
        'warning-container':      mdColor('warning-container'),
        'on-warning-container':   mdColor('on-warning-container'),
        info:                     mdColor('info'),
        'on-info':                mdColor('on-info'),
      },
      borderRadius: {
        'none':        'var(--md-sys-shape-corner-none)',
        'extra-small': 'var(--md-sys-shape-corner-extra-small)',
        'sm':          'var(--md-sys-shape-corner-small)',
        'md':          'var(--md-sys-shape-corner-medium)',
        'lg':          'var(--md-sys-shape-corner-large)',
        'xl':          'var(--md-sys-shape-corner-extra-large)',
        'full':        'var(--md-sys-shape-corner-full)',
      },
    },
  },
}
```

---

## 3. Tonal Palette Generator (from a single source hex)

MD3 derives all colour roles from a single source colour using HCT colour space. Use `@material/material-color-utilities`:

```bash
npm install @material/material-color-utilities
```

```ts
// apps/web/src/lib/generateTheme.ts
import {
  argbFromHex, themeFromSourceColor, hexFromArgb, SchemeContent,
  type Theme,
} from '@material/material-color-utilities'

export interface MD3ColorRoles {
  primary:                  string
  onPrimary:                string
  primaryContainer:         string
  onPrimaryContainer:       string
  secondary:                string
  onSecondary:              string
  secondaryContainer:       string
  onSecondaryContainer:     string
  tertiary:                 string
  onTertiary:               string
  tertiaryContainer:        string
  onTertiaryContainer:      string
  error:                    string
  onError:                  string
  errorContainer:           string
  onErrorContainer:         string
  surface:                  string
  onSurface:                string
  surfaceVariant:           string
  onSurfaceVariant:         string
  surfaceContainerLowest:   string
  surfaceContainerLow:      string
  surfaceContainer:         string
  surfaceContainerHigh:     string
  surfaceContainerHighest:  string
  outline:                  string
  outlineVariant:           string
  inverseSurface:           string
  inverseOnSurface:         string
  inversePrimary:           string
}

function hexToRgbTriplet(hex: string): string {
  const r = parseInt(hex.slice(1, 3), 16)
  const g = parseInt(hex.slice(3, 5), 16)
  const b = parseInt(hex.slice(5, 7), 16)
  return `${r} ${g} ${b}`
}

export function generateMD3Theme(sourceHex: string): { light: MD3ColorRoles; dark: MD3ColorRoles } {
  const theme = themeFromSourceColor(argbFromHex(sourceHex))

  const extract = (scheme: any): MD3ColorRoles => ({
    primary:                 hexFromArgb(scheme.primary),
    onPrimary:               hexFromArgb(scheme.onPrimary),
    primaryContainer:        hexFromArgb(scheme.primaryContainer),
    onPrimaryContainer:      hexFromArgb(scheme.onPrimaryContainer),
    secondary:               hexFromArgb(scheme.secondary),
    onSecondary:             hexFromArgb(scheme.onSecondary),
    secondaryContainer:      hexFromArgb(scheme.secondaryContainer),
    onSecondaryContainer:    hexFromArgb(scheme.onSecondaryContainer),
    tertiary:                hexFromArgb(scheme.tertiary),
    onTertiary:              hexFromArgb(scheme.onTertiary),
    tertiaryContainer:       hexFromArgb(scheme.tertiaryContainer),
    onTertiaryContainer:     hexFromArgb(scheme.onTertiaryContainer),
    error:                   hexFromArgb(scheme.error),
    onError:                 hexFromArgb(scheme.onError),
    errorContainer:          hexFromArgb(scheme.errorContainer),
    onErrorContainer:        hexFromArgb(scheme.onErrorContainer),
    surface:                 hexFromArgb(scheme.surface),
    onSurface:               hexFromArgb(scheme.onSurface),
    surfaceVariant:          hexFromArgb(scheme.surfaceVariant),
    onSurfaceVariant:        hexFromArgb(scheme.onSurfaceVariant),
    surfaceContainerLowest:  hexFromArgb(scheme.surfaceContainerLowest),
    surfaceContainerLow:     hexFromArgb(scheme.surfaceContainerLow),
    surfaceContainer:        hexFromArgb(scheme.surfaceContainer),
    surfaceContainerHigh:    hexFromArgb(scheme.surfaceContainerHigh),
    surfaceContainerHighest: hexFromArgb(scheme.surfaceContainerHighest),
    outline:                 hexFromArgb(scheme.outline),
    outlineVariant:          hexFromArgb(scheme.outlineVariant),
    inverseSurface:          hexFromArgb(scheme.inverseSurface),
    inverseOnSurface:        hexFromArgb(scheme.inverseOnSurface),
    inversePrimary:          hexFromArgb(scheme.inversePrimary),
  })

  return {
    light: extract(theme.schemes.light),
    dark:  extract(theme.schemes.dark),
  }
}

export function applyThemeToDOM(roles: MD3ColorRoles, mode: 'light' | 'dark' = 'light') {
  const root     = document.documentElement
  const isDark   = mode === 'dark'
  if (isDark) root.classList.add('dark')
  else root.classList.remove('dark')

  const map: [string, string][] = [
    ['--md-sys-color-primary',                 hexToRgbTriplet(roles.primary)],
    ['--md-sys-color-on-primary',              hexToRgbTriplet(roles.onPrimary)],
    ['--md-sys-color-primary-container',       hexToRgbTriplet(roles.primaryContainer)],
    ['--md-sys-color-on-primary-container',    hexToRgbTriplet(roles.onPrimaryContainer)],
    ['--md-sys-color-secondary',               hexToRgbTriplet(roles.secondary)],
    ['--md-sys-color-on-secondary',            hexToRgbTriplet(roles.onSecondary)],
    ['--md-sys-color-secondary-container',     hexToRgbTriplet(roles.secondaryContainer)],
    ['--md-sys-color-on-secondary-container',  hexToRgbTriplet(roles.onSecondaryContainer)],
    ['--md-sys-color-tertiary',                hexToRgbTriplet(roles.tertiary)],
    ['--md-sys-color-on-tertiary',             hexToRgbTriplet(roles.onTertiary)],
    ['--md-sys-color-tertiary-container',      hexToRgbTriplet(roles.tertiaryContainer)],
    ['--md-sys-color-on-tertiary-container',   hexToRgbTriplet(roles.onTertiaryContainer)],
    ['--md-sys-color-error',                   hexToRgbTriplet(roles.error)],
    ['--md-sys-color-error-container',         hexToRgbTriplet(roles.errorContainer)],
    ['--md-sys-color-surface',                 hexToRgbTriplet(roles.surface)],
    ['--md-sys-color-on-surface',              hexToRgbTriplet(roles.onSurface)],
    ['--md-sys-color-surface-variant',         hexToRgbTriplet(roles.surfaceVariant)],
    ['--md-sys-color-on-surface-variant',      hexToRgbTriplet(roles.onSurfaceVariant)],
    ['--md-sys-color-surface-container',       hexToRgbTriplet(roles.surfaceContainer)],
    ['--md-sys-color-surface-container-high',  hexToRgbTriplet(roles.surfaceContainerHigh)],
    ['--md-sys-color-surface-container-highest',hexToRgbTriplet(roles.surfaceContainerHighest)],
    ['--md-sys-color-outline',                 hexToRgbTriplet(roles.outline)],
    ['--md-sys-color-outline-variant',         hexToRgbTriplet(roles.outlineVariant)],
    ['--md-sys-color-inverse-surface',         hexToRgbTriplet(roles.inverseSurface)],
    ['--md-sys-color-inverse-on-surface',      hexToRgbTriplet(roles.inverseOnSurface)],
    ['--md-sys-color-inverse-primary',         hexToRgbTriplet(roles.inversePrimary)],
  ]
  map.forEach(([prop, value]) => root.style.setProperty(prop, value))
}
```

---

## 4. Theme Config Stored in Firestore

```ts
// libs/shared/src/types/theme.types.ts
export interface ThemeConfig {
  id:          'app-theme'   // singleton doc
  sourceColor: string        // hex e.g. "#6750A4"
  fontSans?:   string        // e.g. "Inter"
  fontMono?:   string
  shapeScale?: 'default' | 'rounded' | 'sharp'
  // Precomputed roles (written by admin panel, applied on load)
  light: MD3ColorRolesHex
  dark:  MD3ColorRolesHex
  updatedAt: Timestamp
  updatedBy: string
}
```

```ts
// apps/web/src/services/themeService.ts
import { doc, onSnapshot, setDoc, serverTimestamp } from 'firebase/firestore'
import { db } from '@/lib/firebase'
import type { ThemeConfig } from '@<scope>/shared'
import { applyThemeToDOM } from '@/lib/generateTheme'

export function subscribeToTheme(tenantId: string, callback: (theme: ThemeConfig | null) => void) {
  return onSnapshot(
    doc(db, `tenants/${tenantId}/settings/theme`),
    snap => callback(snap.exists() ? snap.data() as ThemeConfig : null),
  )
}

export async function saveTheme(tenantId: string, uid: string, config: Omit<ThemeConfig, 'updatedAt' | 'updatedBy'>) {
  await setDoc(doc(db, `tenants/${tenantId}/settings/theme`), {
    ...config,
    updatedAt: serverTimestamp(),
    updatedBy: uid,
  })
}
```

```ts
// apps/web/src/hooks/useLiveTheme.ts
import { useEffect } from 'react'
import { subscribeToTheme } from '@/services/themeService'
import { applyThemeToDOM } from '@/lib/generateTheme'
import { useTenantStore } from '@/stores/tenantStore'
import { useTheme } from '@/hooks/useTheme'

export function useLiveTheme() {
  const tenantId = useTenantStore(s => s.tenantId)
  const { theme } = useTheme()

  useEffect(() => {
    if (!tenantId) return
    return subscribeToTheme(tenantId, (config) => {
      if (!config) return
      const roles = theme === 'dark' ? config.dark : config.light
      applyThemeToDOM(roles, theme as 'light' | 'dark')
    })
  }, [tenantId, theme])
}
```

Call `useLiveTheme()` in the root Providers component — all CSS variables update instantly when the admin changes the theme in Firestore.

---

## 5. Shape Scale (corner radius) Dynamic Override

```ts
// apps/web/src/lib/applyShapeScale.ts
const SHAPE_SCALES = {
  default: { extraSmall: '4px', small: '8px', medium: '12px', large: '16px', extraLarge: '28px' },
  rounded: { extraSmall: '8px', small: '12px', medium: '20px', large: '28px', extraLarge: '40px' },
  sharp:   { extraSmall: '0px', small: '0px',  medium: '4px',  large: '8px',  extraLarge: '12px' },
}

export function applyShapeScale(scale: keyof typeof SHAPE_SCALES) {
  const root   = document.documentElement
  const shapes = SHAPE_SCALES[scale]
  root.style.setProperty('--md-sys-shape-corner-extra-small', shapes.extraSmall)
  root.style.setProperty('--md-sys-shape-corner-small',       shapes.small)
  root.style.setProperty('--md-sys-shape-corner-medium',      shapes.medium)
  root.style.setProperty('--md-sys-shape-corner-large',       shapes.large)
  root.style.setProperty('--md-sys-shape-corner-extra-large', shapes.extraLarge)
}
```

---

## Checklist

- [ ] All 29 MD3 colour roles defined in `tokens.css` for both light and dark.
- [ ] Tailwind maps every role via `rgb(var(--md-sys-color-*) / <alpha-value>)`.
- [ ] `@material/material-color-utilities` installed for tonal palette generation.
- [ ] `generateMD3Theme(sourceHex)` produces light + dark roles from a single colour.
- [ ] `applyThemeToDOM` updates all CSS vars at runtime without a page reload.
- [ ] Theme config persisted in Firestore — real-time updates via `onSnapshot`.
- [ ] `useLiveTheme()` called once in Providers — all components react instantly.
- [ ] Shape scale overridable — three presets: `default`, `rounded`, `sharp`.
- [ ] No component references a hex value — only semantic Tailwind class names.
