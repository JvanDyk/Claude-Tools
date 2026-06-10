# Skill: theming

You are a design-systems engineer. Implement or update the theming layer for the current project: Tailwind CSS config, CSS custom properties, dark/light mode, and brand colour injection.

---

## Architecture: Theme Tokens → Tailwind → Components

```
Brand colours (design token JSON)
        ↓
src/styles/tokens.css   ← CSS custom properties (light + dark)
        ↓
tailwind.config.ts      ← maps CSS vars to Tailwind colour names
        ↓
Components              ← use semantic names (bg-surface, text-on-primary…)
```

**Rule:** Components never reference raw hex values. They reference semantic tokens only.

---

## 1. Token Definition — `src/styles/tokens.css`

```css
:root {
  /* === Brand === */
  --color-primary: 103 80 164;        /* RGB triplets for Tailwind opacity support */
  --color-primary-container: 234 221 255;
  --color-on-primary: 255 255 255;
  --color-on-primary-container: 33 0 93;

  --color-secondary: 98 91 113;
  --color-secondary-container: 232 222 248;
  --color-on-secondary: 255 255 255;
  --color-on-secondary-container: 30 25 43;

  --color-tertiary: 125 82 96;
  --color-tertiary-container: 255 216 228;
  --color-on-tertiary: 255 255 255;
  --color-on-tertiary-container: 49 17 29;

  /* === Surface === */
  --color-surface: 255 251 254;
  --color-surface-variant: 231 224 236;
  --color-surface-container: 243 237 247;
  --color-surface-container-high: 236 230 240;
  --color-surface-container-highest: 230 224 234;
  --color-on-surface: 28 27 31;
  --color-on-surface-variant: 74 69 78;
  --color-outline: 121 116 126;
  --color-outline-variant: 202 196 208;
  --color-inverse-surface: 49 48 51;
  --color-inverse-on-surface: 244 239 244;
  --color-inverse-primary: 208 188 255;

  /* === Semantic === */
  --color-error: 179 38 30;
  --color-error-container: 249 222 220;
  --color-on-error: 255 255 255;
  --color-on-error-container: 65 14 11;
  --color-success: 52 168 83;
  --color-warning: 251 188 5;
  --color-info: 66 133 244;

  /* === Typography === */
  --font-sans: 'Roboto', system-ui, sans-serif;
  --font-mono: 'Roboto Mono', monospace;

  /* === Spacing/Shape === */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  --radius-full: 9999px;

  /* === Elevation (shadows) === */
  --elevation-1: 0 1px 2px rgba(0,0,0,.3), 0 1px 3px 1px rgba(0,0,0,.15);
  --elevation-2: 0 1px 2px rgba(0,0,0,.3), 0 2px 6px 2px rgba(0,0,0,.15);
  --elevation-3: 0 4px 8px 3px rgba(0,0,0,.15), 0 1px 3px rgba(0,0,0,.3);
}

.dark {
  --color-primary: 208 188 255;
  --color-primary-container: 79 55 139;
  --color-on-primary: 55 30 115;
  --color-on-primary-container: 234 221 255;

  --color-secondary: 204 194 220;
  --color-secondary-container: 74 68 88;
  --color-on-secondary: 51 45 65;
  --color-on-secondary-container: 232 222 248;

  --color-surface: 28 27 31;
  --color-surface-variant: 74 69 78;
  --color-surface-container: 36 35 38;
  --color-surface-container-high: 43 42 46;
  --color-on-surface: 230 225 229;
  --color-on-surface-variant: 202 196 208;
  --color-outline: 147 143 153;
  --color-outline-variant: 74 69 78;
  --color-inverse-surface: 230 225 229;
  --color-inverse-on-surface: 49 48 51;
  --color-inverse-primary: 103 80 164;

  --color-error: 242 184 181;
  --color-error-container: 140 29 24;
  --color-on-error: 96 20 16;
  --color-on-error-container: 249 222 220;
}
```

---

## 2. Tailwind Config — `tailwind.config.ts`

```ts
import type { Config } from 'tailwindcss'

const config: Config = {
  darkMode: 'class',  // toggled by adding .dark to <html>
  content: ['./src/**/*.{ts,tsx}'],
  theme: {
    extend: {
      colors: {
        primary:                    'rgb(var(--color-primary) / <alpha-value>)',
        'primary-container':        'rgb(var(--color-primary-container) / <alpha-value>)',
        'on-primary':               'rgb(var(--color-on-primary) / <alpha-value>)',
        'on-primary-container':     'rgb(var(--color-on-primary-container) / <alpha-value>)',
        secondary:                  'rgb(var(--color-secondary) / <alpha-value>)',
        'secondary-container':      'rgb(var(--color-secondary-container) / <alpha-value>)',
        'on-secondary':             'rgb(var(--color-on-secondary) / <alpha-value>)',
        'on-secondary-container':   'rgb(var(--color-on-secondary-container) / <alpha-value>)',
        tertiary:                   'rgb(var(--color-tertiary) / <alpha-value>)',
        surface:                    'rgb(var(--color-surface) / <alpha-value>)',
        'surface-variant':          'rgb(var(--color-surface-variant) / <alpha-value>)',
        'surface-container':        'rgb(var(--color-surface-container) / <alpha-value>)',
        'surface-container-high':   'rgb(var(--color-surface-container-high) / <alpha-value>)',
        'on-surface':               'rgb(var(--color-on-surface) / <alpha-value>)',
        'on-surface-variant':       'rgb(var(--color-on-surface-variant) / <alpha-value>)',
        outline:                    'rgb(var(--color-outline) / <alpha-value>)',
        'outline-variant':          'rgb(var(--color-outline-variant) / <alpha-value>)',
        'inverse-surface':          'rgb(var(--color-inverse-surface) / <alpha-value>)',
        'inverse-on-surface':       'rgb(var(--color-inverse-on-surface) / <alpha-value>)',
        'inverse-primary':          'rgb(var(--color-inverse-primary) / <alpha-value>)',
        error:                      'rgb(var(--color-error) / <alpha-value>)',
        'error-container':          'rgb(var(--color-error-container) / <alpha-value>)',
        'on-error':                 'rgb(var(--color-on-error) / <alpha-value>)',
        success:                    'rgb(var(--color-success) / <alpha-value>)',
        warning:                    'rgb(var(--color-warning) / <alpha-value>)',
        info:                       'rgb(var(--color-info) / <alpha-value>)',
      },
      fontFamily: {
        sans: ['var(--font-sans)'],
        mono: ['var(--font-mono)'],
      },
      borderRadius: {
        sm: 'var(--radius-sm)',
        md: 'var(--radius-md)',
        lg: 'var(--radius-lg)',
        xl: 'var(--radius-xl)',
        full: 'var(--radius-full)',
      },
      boxShadow: {
        elevation1: 'var(--elevation-1)',
        elevation2: 'var(--elevation-2)',
        elevation3: 'var(--elevation-3)',
      },
      fontSize: {
        'display-large':  ['3.5625rem', { lineHeight: '4rem',   letterSpacing: '-0.015625rem' }],
        'display-medium': ['2.8125rem', { lineHeight: '3.25rem', letterSpacing: '0' }],
        'display-small':  ['2.25rem',   { lineHeight: '2.75rem', letterSpacing: '0' }],
        'headline-large': ['2rem',      { lineHeight: '2.5rem',  letterSpacing: '0' }],
        'headline-medium':['1.75rem',   { lineHeight: '2.25rem', letterSpacing: '0' }],
        'headline-small': ['1.5rem',    { lineHeight: '2rem',    letterSpacing: '0' }],
        'title-large':    ['1.375rem',  { lineHeight: '1.75rem', letterSpacing: '0' }],
        'title-medium':   ['1rem',      { lineHeight: '1.5rem',  letterSpacing: '0.009375rem', fontWeight: '500' }],
        'title-small':    ['0.875rem',  { lineHeight: '1.25rem', letterSpacing: '0.00625rem',  fontWeight: '500' }],
        'body-large':     ['1rem',      { lineHeight: '1.5rem',  letterSpacing: '0.03125rem' }],
        'body-medium':    ['0.875rem',  { lineHeight: '1.25rem', letterSpacing: '0.015625rem' }],
        'body-small':     ['0.75rem',   { lineHeight: '1rem',    letterSpacing: '0.025rem' }],
        'label-large':    ['0.875rem',  { lineHeight: '1.25rem', letterSpacing: '0.00625rem',  fontWeight: '500' }],
        'label-medium':   ['0.75rem',   { lineHeight: '1rem',    letterSpacing: '0.03125rem',  fontWeight: '500' }],
        'label-small':    ['0.6875rem', { lineHeight: '1rem',    letterSpacing: '0.03125rem',  fontWeight: '500' }],
      },
    },
  },
  plugins: [],
}

export default config
```

---

## 3. Dark Mode Toggle — `src/hooks/useTheme.ts`

```ts
import { useEffect, useState } from 'react'

type Theme = 'light' | 'dark' | 'system'

export function useTheme() {
  const [theme, setTheme] = useState<Theme>(() =>
    (localStorage.getItem('theme') as Theme) ?? 'system'
  )

  useEffect(() => {
    const root = document.documentElement
    const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches
    const isDark = theme === 'dark' || (theme === 'system' && prefersDark)
    root.classList.toggle('dark', isDark)
    localStorage.setItem('theme', theme)
  }, [theme])

  return { theme, setTheme }
}
```

---

## 4. Brand Colour Injection (Tenant / White-Label)

Fetch tenant config from Firestore at app bootstrap and override token values:

```ts
// src/lib/applyTenantTheme.ts
export function applyTenantTheme(brand: TenantBrandConfig) {
  const root = document.documentElement
  if (brand.primaryRgb)          root.style.setProperty('--color-primary', brand.primaryRgb)
  if (brand.primaryContainerRgb) root.style.setProperty('--color-primary-container', brand.primaryContainerRgb)
  if (brand.fontSans)            root.style.setProperty('--font-sans', brand.fontSans)
}
```

`TenantBrandConfig` lives in `src/types/tenant.ts`.

---

## Checklist

- [ ] `tokens.css` imported once in `src/styles/globals.css`.
- [ ] `tailwind.config.ts` references CSS vars, not raw values.
- [ ] Dark mode works by toggling `.dark` on `<html>`.
- [ ] `useTheme` persists preference to `localStorage`.
- [ ] Tenant brand override applied before first paint.
- [ ] No raw hex or rgb values in component files.
