# Skill: md3-components-extended

You are a UI engineer completing the full Material Design 3 component library. The base atoms (Button, Card, TextField, FAB) already exist — build the rest of the MD3 spec that every real app needs.

---

## Missing Atoms to Implement

### Chip

```tsx
// src/components/atoms/Chip/Chip.tsx
import { cn } from '@/lib/cn'

type ChipVariant = 'assist' | 'filter' | 'input' | 'suggestion'

interface ChipProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  label: string
  variant?: ChipVariant
  selected?: boolean
  leadingIcon?: React.ReactNode
  trailingIcon?: React.ReactNode
  onRemove?: () => void
}

export function Chip({
  label, variant = 'assist', selected, leadingIcon, trailingIcon, onRemove, className, ...props
}: ChipProps) {
  return (
    <button
      type="button"
      className={cn(
        'inline-flex items-center gap-1.5 px-4 h-8 rounded-full text-label-large transition-all',
        'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary',
        selected
          ? 'bg-secondary-container text-on-secondary-container'
          : 'border border-outline text-on-surface-variant hover:bg-on-surface/8',
        className,
      )}
      {...props}
    >
      {leadingIcon && <span className="h-4 w-4">{leadingIcon}</span>}
      <span>{label}</span>
      {onRemove && (
        <span
          role="button"
          aria-label={`Remove ${label}`}
          onClick={e => { e.stopPropagation(); onRemove() }}
          className="h-4 w-4 hover:text-on-surface"
        >✕</span>
      )}
      {trailingIcon && !onRemove && <span className="h-4 w-4">{trailingIcon}</span>}
    </button>
  )
}
```

### Badge

```tsx
// src/components/atoms/Badge/Badge.tsx
import { cn } from '@/lib/cn'

interface BadgeProps {
  count?: number
  dot?: boolean
  className?: string
  children: React.ReactNode
}

export function Badge({ count, dot, className, children }: BadgeProps) {
  const show = dot || (count !== undefined && count > 0)
  return (
    <div className="relative inline-flex">
      {children}
      {show && (
        <span className={cn(
          'absolute -top-1 -right-1 flex items-center justify-center',
          'bg-error text-on-error text-label-small font-semibold leading-none',
          dot ? 'h-2 w-2 rounded-full' : 'h-4 min-w-4 rounded-full px-1',
          className,
        )}>
          {!dot && (count! > 99 ? '99+' : count)}
        </span>
      )}
    </div>
  )
}
```

### Avatar

```tsx
// src/components/atoms/Avatar/Avatar.tsx
import Image from 'next/image'
import { cn } from '@/lib/cn'

interface AvatarProps {
  src?: string | null
  name?: string
  size?: 'xs' | 'sm' | 'md' | 'lg' | 'xl'
  className?: string
}

const sizes = { xs: 'h-6 w-6 text-label-small', sm: 'h-8 w-8 text-label-medium',
  md: 'h-10 w-10 text-title-small', lg: 'h-14 w-14 text-title-medium', xl: 'h-20 w-20 text-headline-small' }

function initials(name?: string) {
  if (!name) return '?'
  return name.split(' ').map(w => w[0]).join('').slice(0, 2).toUpperCase()
}

export function Avatar({ src, name, size = 'md', className }: AvatarProps) {
  const sizeClass = sizes[size]
  const px = { xs: 24, sm: 32, md: 40, lg: 56, xl: 80 }[size]
  if (src) return (
    <div className={cn('rounded-full overflow-hidden shrink-0', sizeClass, className)}>
      <Image src={src} alt={name ?? 'avatar'} width={px} height={px} className="object-cover" />
    </div>
  )
  return (
    <div className={cn(
      'rounded-full bg-primary-container text-on-primary-container',
      'flex items-center justify-center font-medium shrink-0',
      sizeClass, className,
    )}>
      {initials(name)}
    </div>
  )
}
```

### Divider

```tsx
// src/components/atoms/Divider/Divider.tsx
import { cn } from '@/lib/cn'

interface DividerProps { orientation?: 'horizontal' | 'vertical'; className?: string }

export function Divider({ orientation = 'horizontal', className }: DividerProps) {
  return orientation === 'horizontal'
    ? <hr className={cn('border-t border-outline-variant', className)} />
    : <div className={cn('w-px self-stretch bg-outline-variant', className)} />
}
```

### LinearProgress / CircularProgress

```tsx
// src/components/atoms/Progress/LinearProgress.tsx
import { cn } from '@/lib/cn'

interface LinearProgressProps { value?: number; indeterminate?: boolean; className?: string }

export function LinearProgress({ value, indeterminate, className }: LinearProgressProps) {
  return (
    <div className={cn('h-1 w-full bg-surface-container-highest rounded-full overflow-hidden', className)}
      role="progressbar" aria-valuenow={value} aria-valuemin={0} aria-valuemax={100}>
      <div
        className={cn('h-full bg-primary rounded-full transition-all duration-300',
          indeterminate && 'animate-indeterminate-progress')}
        style={!indeterminate ? { width: `${value ?? 0}%` } : {}}
      />
    </div>
  )
}
```

Add to `tailwind.config.ts` keyframes:
```ts
keyframes: {
  'indeterminate-progress': {
    '0%':   { transform: 'translateX(-100%)' },
    '100%': { transform: 'translateX(200%)' },
  },
},
animation: {
  'indeterminate-progress': 'indeterminate-progress 1.2s ease-in-out infinite',
},
```

### Skeleton

```tsx
// src/components/atoms/Skeleton/Skeleton.tsx
import { cn } from '@/lib/cn'

interface SkeletonProps extends React.HTMLAttributes<HTMLDivElement> {
  variant?: 'text' | 'circular' | 'rectangular'
  width?: string; height?: string
}

export function Skeleton({ variant = 'text', width, height, className, ...props }: SkeletonProps) {
  return (
    <div
      className={cn(
        'animate-pulse bg-on-surface/12',
        variant === 'circular'     && 'rounded-full',
        variant === 'text'         && 'rounded h-4',
        variant === 'rectangular'  && 'rounded-lg',
        className,
      )}
      style={{ width, height }}
      {...props}
    />
  )
}
```

### NavigationRail (side — tablet/desktop)

```tsx
// src/components/molecules/NavigationRail/NavigationRail.tsx
import { cn } from '@/lib/cn'
import Link from 'next/link'

interface NavRailItem { label: string; href: string; icon: React.ReactNode; badge?: number }

export function NavigationRail({ items, active }: { items: NavRailItem[]; active: string }) {
  return (
    <nav className="hidden md:flex flex-col w-20 xl:w-60 h-screen py-4 gap-1 bg-surface-container">
      {items.map(item => (
        <Link
          key={item.href}
          href={item.href}
          className={cn(
            'flex flex-col xl:flex-row items-center gap-1 xl:gap-3 px-3 py-3 rounded-2xl mx-2 transition-colors',
            'text-label-medium xl:text-label-large',
            active === item.href
              ? 'bg-secondary-container text-on-secondary-container'
              : 'text-on-surface-variant hover:bg-on-surface/8',
          )}
        >
          <div className="relative">
            {item.icon}
            {item.badge !== undefined && item.badge > 0 && (
              <span className="absolute -top-1 -right-1 h-4 min-w-4 px-1 bg-error text-on-error text-label-small rounded-full flex items-center justify-center">
                {item.badge > 99 ? '99+' : item.badge}
              </span>
            )}
          </div>
          <span className="text-center xl:text-left">{item.label}</span>
        </Link>
      ))}
    </nav>
  )
}
```

### BottomNavigation (mobile)

```tsx
// src/components/molecules/BottomNavigation/BottomNavigation.tsx
import Link from 'next/link'
import { cn } from '@/lib/cn'

interface BottomNavItem { label: string; href: string; icon: React.ReactNode; badge?: number }

export function BottomNavigation({ items, active }: { items: BottomNavItem[]; active: string }) {
  return (
    <nav className="md:hidden fixed bottom-0 inset-x-0 h-16 pb-safe bg-surface-container border-t border-outline-variant flex z-30">
      {items.map(item => {
        const isActive = active === item.href
        return (
          <Link
            key={item.href}
            href={item.href}
            className="flex flex-1 flex-col items-center justify-center gap-1 relative"
          >
            <div className={cn(
              'relative flex items-center justify-center h-8 w-16 rounded-full transition-colors',
              isActive && 'bg-secondary-container',
            )}>
              <span className={isActive ? 'text-on-secondary-container' : 'text-on-surface-variant'}>
                {item.icon}
              </span>
              {item.badge !== undefined && item.badge > 0 && (
                <span className="absolute top-0 right-1 h-4 min-w-4 px-1 bg-error text-on-error text-label-small rounded-full flex items-center justify-center">
                  {item.badge > 99 ? '99+' : item.badge}
                </span>
              )}
            </div>
            <span className={cn('text-label-small', isActive ? 'text-on-surface font-semibold' : 'text-on-surface-variant')}>
              {item.label}
            </span>
          </Link>
        )
      })}
    </nav>
  )
}
```

### Tabs (Radix)

```tsx
// src/components/molecules/Tabs/Tabs.tsx
'use client'
import * as RadixTabs from '@radix-ui/react-tabs'
import { cn } from '@/lib/cn'

interface TabItem { value: string; label: string; icon?: React.ReactNode; badge?: number }

interface TabsProps {
  tabs: TabItem[]
  defaultValue?: string
  value?: string
  onChange?: (v: string) => void
  children: React.ReactNode
}

export function Tabs({ tabs, defaultValue, value, onChange, children }: TabsProps) {
  return (
    <RadixTabs.Root defaultValue={defaultValue ?? tabs[0]?.value} value={value} onValueChange={onChange}>
      <RadixTabs.List className="flex border-b border-outline-variant gap-0">
        {tabs.map(tab => (
          <RadixTabs.Trigger
            key={tab.value}
            value={tab.value}
            className={cn(
              'flex items-center gap-2 px-4 py-3 text-label-large transition-colors',
              'border-b-2 border-transparent -mb-px',
              'text-on-surface-variant hover:text-on-surface hover:bg-on-surface/8',
              'data-[state=active]:border-primary data-[state=active]:text-primary',
              'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-inset',
            )}
          >
            {tab.icon}
            {tab.label}
            {tab.badge !== undefined && tab.badge > 0 && (
              <span className="bg-error text-on-error text-label-small rounded-full h-4 min-w-4 px-1 flex items-center justify-center">
                {tab.badge}
              </span>
            )}
          </RadixTabs.Trigger>
        ))}
      </RadixTabs.List>
      {children}
    </RadixTabs.Root>
  )
}

export const TabContent = RadixTabs.Content
```

### AppBar / TopAppBar

```tsx
// src/components/organisms/AppBar/AppBar.tsx
import { cn } from '@/lib/cn'

interface AppBarProps {
  title: string
  leadingIcon?: React.ReactNode
  trailingActions?: React.ReactNode
  scrolled?: boolean
  className?: string
}

export function AppBar({ title, leadingIcon, trailingActions, scrolled, className }: AppBarProps) {
  return (
    <header className={cn(
      'sticky top-0 z-20 flex items-center gap-3 px-4 h-16 bg-surface transition-shadow',
      scrolled && 'shadow-elevation2',
      className,
    )}>
      {leadingIcon && <div className="shrink-0">{leadingIcon}</div>}
      <h1 className="flex-1 text-title-large text-on-surface truncate">{title}</h1>
      {trailingActions && <div className="flex items-center gap-1">{trailingActions}</div>}
    </header>
  )
}
```

---

## Checklist

- [ ] All atoms have co-located unit tests.
- [ ] NavigationRail hidden on mobile; BottomNavigation hidden on ≥ md.
- [ ] Badge shows 99+ when count > 99.
- [ ] Skeleton used in every loading state instead of spinners on layout sections.
- [ ] Chip onRemove stops click propagation.
- [ ] Avatar falls back to initials when `src` is null/undefined.
- [ ] Tabs keyboard navigable (Radix handles arrow keys).
