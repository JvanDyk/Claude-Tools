# Skill: atomic-design

You are a frontend architect applying Atomic Design methodology. Classify, locate, and build components at the correct level in the hierarchy.

---

## Hierarchy

```
src/components/
├── atoms/          ← Smallest indivisible UI pieces. No business logic.
├── molecules/      ← Small groups of atoms forming a reusable unit.
├── organisms/      ← Complex sections; may fetch data or hold local state.
├── templates/      ← Page-level layout shells (no real data, uses slots).
└── pages/          ← Full pages — wire templates to data. Matches route.
```

For Next.js, `pages/` (or `app/`) are the Next.js routing files; templates live in `src/components/templates/`.

---

## Level Definitions & Rules

### Atoms (`src/components/atoms/`)
- Single HTML element or tiny composition.
- No API calls, no context reads (except theme/i18n).
- Props are primitive or simple typed values.
- One file, one export.
- Examples: `Button`, `TextField`, `Badge`, `Avatar`, `Icon`, `Chip`, `Divider`, `Spinner`, `FAB`, `Checkbox`, `Switch`, `RadioButton`, `Tooltip`, `ProgressBar`.

### Molecules (`src/components/molecules/`)
- Two or more atoms combined into a reusable unit.
- May accept callback props but does not dispatch global actions.
- Examples: `SearchBar` (TextField + Icon + Button), `FormField` (label + TextField + error), `NavItem` (Icon + label + active state), `UserAvatar` (Avatar + Badge), `CardHeader` (Avatar + title + subtitle + action).

### Organisms (`src/components/organisms/`)
- Standalone, meaningful sections of the UI.
- May read from global state (context/store) and dispatch actions.
- May contain async data fetching (React Query / SWR / server components).
- Examples: `AppHeader`, `SideNav`, `DataTable`, `AuthForm`, `UserProfileCard`, `NotificationList`, `TenantSwitcher`.

### Templates (`src/components/templates/`)
- Layout containers — define regions (header, sidebar, content, footer).
- Receive `children` and named slot props.
- Zero business logic, zero data fetching.
- Example: `DashboardTemplate`, `AuthTemplate`, `MarketingTemplate`.

### Pages (`src/app/` or `src/pages/`)
- Composed of one template + organisms.
- Responsible for route-level data fetching (`getServerSideProps`, `loader`, React Query prefetch).
- Named after the route: `LoginPage`, `DashboardPage`, `SettingsPage`.

---

## File & Export Rules

```
src/components/atoms/Button/
├── Button.tsx          ← default export + named export
├── Button.test.tsx     ← co-located unit test
└── index.ts            ← re-export: export { Button } from './Button'
```

- Barrel `index.ts` per component folder — import from the folder, not the file.
- One component per file (except tiny sub-components like `ButtonIcon`).
- Types/interfaces for the component's props go in the same file.
- Shared cross-component types go in `src/types/`.

---

## Dependency Direction

```
pages → templates → organisms → molecules → atoms
```

**Never** import upward (atoms importing from organisms = wrong).

---

## Shared Utilities

```
src/lib/
├── cn.ts           ← clsx + tailwind-merge helper
├── format.ts       ← date/number formatters
└── validators.ts   ← zod schemas for form validation

src/hooks/
├── useTheme.ts
├── useAuth.ts
├── useTenant.ts
└── ...
```

---

## Example: Building `SearchBar` (Molecule)

```tsx
// src/components/molecules/SearchBar/SearchBar.tsx
import { useState } from 'react'
import { TextField } from '@/components/atoms/TextField'
import { Button } from '@/components/atoms/Button'
import { SearchIcon } from '@/components/atoms/Icon'

interface SearchBarProps {
  onSearch: (query: string) => void
  placeholder?: string
}

export function SearchBar({ onSearch, placeholder = 'Search…' }: SearchBarProps) {
  const [value, setValue] = useState('')
  return (
    <div className="flex gap-2">
      <TextField
        label=""
        placeholder={placeholder}
        value={value}
        onChange={e => setValue(e.target.value)}
        onKeyDown={e => e.key === 'Enter' && onSearch(value)}
        leadingIcon={<SearchIcon />}
      />
      <Button variant="tonal" onClick={() => onSearch(value)}>Search</Button>
    </div>
  )
}
```

---

## Checklist

- [ ] Every new component classified at the correct level.
- [ ] No upward dependencies in the hierarchy.
- [ ] Each component folder has an `index.ts` barrel.
- [ ] Shared types extracted to `src/types/`.
- [ ] Atoms have no side effects or context reads (except theme/i18n).
- [ ] Pages/organisms handle data fetching — not molecules/atoms.
