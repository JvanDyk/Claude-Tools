# Skill: material-design

You are a UI engineer implementing Material Design 3 (Material You) components using Tailwind CSS. Apply these patterns to any component the user specifies.

---

## Core MD3 Concepts

1. **Dynamic colour** — theme adapts to brand/user preference. Always use semantic tokens (see `/theming`).
2. **Elevation via tonal overlay** — dark-mode elevation uses colour tint, not shadow.
3. **Motion** — purposeful, quick (150–300 ms). Decelerate on enter, accelerate on exit.
4. **Shape** — rounded corners are functional signals. Use scale from tokens.
5. **Typography** — strictly use the MD3 type scale (defined in `tailwind.config.ts`).

---

## Component Library Choice

Use **Radix UI primitives + Tailwind** (headless + styled). Do NOT import Material Web or MUI unless explicitly asked.

```bash
npm install @radix-ui/react-dialog @radix-ui/react-dropdown-menu \
  @radix-ui/react-select @radix-ui/react-toast @radix-ui/react-checkbox \
  @radix-ui/react-switch @radix-ui/react-tabs @radix-ui/react-tooltip \
  @radix-ui/react-popover @radix-ui/react-separator
```

---

## Component Patterns

### Button

```tsx
// src/components/atoms/Button/Button.tsx
import { forwardRef } from 'react'
import { cn } from '@/lib/cn'

type Variant = 'filled' | 'tonal' | 'outlined' | 'text' | 'elevated'

interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: Variant
  loading?: boolean
}

const variantStyles: Record<Variant, string> = {
  filled:   'bg-primary text-on-primary hover:shadow-elevation1 active:shadow-none',
  tonal:    'bg-secondary-container text-on-secondary-container hover:shadow-elevation1',
  outlined: 'border border-outline text-primary hover:bg-primary/8',
  text:     'text-primary hover:bg-primary/8',
  elevated: 'bg-surface-container text-primary shadow-elevation1 hover:shadow-elevation2',
}

export const Button = forwardRef<HTMLButtonElement, ButtonProps>(
  ({ variant = 'filled', loading, className, children, disabled, ...props }, ref) => (
    <button
      ref={ref}
      disabled={disabled || loading}
      className={cn(
        'inline-flex items-center justify-center gap-2 px-6 py-2.5 rounded-full',
        'text-label-large transition-all duration-150',
        'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2',
        'disabled:opacity-38 disabled:pointer-events-none',
        variantStyles[variant],
        className,
      )}
      {...props}
    >
      {loading && <span className="h-4 w-4 animate-spin rounded-full border-2 border-current border-t-transparent" />}
      {children}
    </button>
  )
)
Button.displayName = 'Button'
```

### Card

```tsx
// src/components/atoms/Card/Card.tsx
import { cn } from '@/lib/cn'

type CardVariant = 'elevated' | 'filled' | 'outlined'

interface CardProps extends React.HTMLAttributes<HTMLDivElement> {
  variant?: CardVariant
}

const variantStyles: Record<CardVariant, string> = {
  elevated: 'bg-surface shadow-elevation1 hover:shadow-elevation2 transition-shadow',
  filled:   'bg-surface-container-highest',
  outlined: 'bg-surface border border-outline-variant',
}

export function Card({ variant = 'elevated', className, children, ...props }: CardProps) {
  return (
    <div
      className={cn('rounded-xl p-4', variantStyles[variant], className)}
      {...props}
    >
      {children}
    </div>
  )
}
```

### TextField

```tsx
// src/components/atoms/TextField/TextField.tsx
import { forwardRef } from 'react'
import { cn } from '@/lib/cn'

interface TextFieldProps extends React.InputHTMLAttributes<HTMLInputElement> {
  label: string
  error?: string
  supportingText?: string
  leadingIcon?: React.ReactNode
  trailingIcon?: React.ReactNode
}

export const TextField = forwardRef<HTMLInputElement, TextFieldProps>(
  ({ label, error, supportingText, leadingIcon, trailingIcon, className, id, ...props }, ref) => {
    const inputId = id ?? label.toLowerCase().replace(/\s+/g, '-')
    return (
      <div className="flex flex-col gap-1">
        <div className={cn(
          'relative flex items-center rounded-t-sm border-b-2 bg-surface-container-highest px-4 pt-4 pb-2 transition-colors',
          error ? 'border-error' : 'border-outline focus-within:border-primary',
        )}>
          {leadingIcon && <span className="mr-3 text-on-surface-variant">{leadingIcon}</span>}
          <div className="flex flex-1 flex-col">
            <label
              htmlFor={inputId}
              className={cn(
                'text-label-small transition-all',
                error ? 'text-error' : 'text-on-surface-variant',
              )}
            >
              {label}
            </label>
            <input
              ref={ref}
              id={inputId}
              className={cn(
                'bg-transparent text-body-large text-on-surface outline-none placeholder-on-surface-variant/50',
                className,
              )}
              {...props}
            />
          </div>
          {trailingIcon && <span className="ml-3 text-on-surface-variant">{trailingIcon}</span>}
        </div>
        {(error || supportingText) && (
          <p className={cn('text-body-small px-4', error ? 'text-error' : 'text-on-surface-variant')}>
            {error ?? supportingText}
          </p>
        )}
      </div>
    )
  }
)
TextField.displayName = 'TextField'
```

### FAB (Floating Action Button)

```tsx
// src/components/atoms/FAB/FAB.tsx
import { cn } from '@/lib/cn'

interface FABProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  icon: React.ReactNode
  label?: string
  size?: 'small' | 'medium' | 'large'
}

const sizeStyles = {
  small:  'h-10 w-10 rounded-lg',
  medium: 'h-14 w-14 rounded-2xl',
  large:  'h-24 w-24 rounded-3xl',
}

export function FAB({ icon, label, size = 'medium', className, ...props }: FABProps) {
  return (
    <button
      aria-label={label ?? 'action'}
      className={cn(
        'flex items-center justify-center bg-primary-container text-on-primary-container',
        'shadow-elevation3 hover:shadow-elevation2 transition-shadow',
        'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary',
        sizeStyles[size],
        label && 'gap-2 px-4 w-auto',
        className,
      )}
      {...props}
    >
      {icon}
      {label && <span className="text-label-large">{label}</span>}
    </button>
  )
}
```

---

## Motion Tokens (extend Tailwind config)

```ts
// in tailwind.config.ts → theme.extend
transitionTimingFunction: {
  'md-standard':     'cubic-bezier(0.2, 0, 0, 1)',
  'md-decelerate':   'cubic-bezier(0, 0, 0, 1)',
  'md-accelerate':   'cubic-bezier(0.3, 0, 1, 1)',
  'md-emphasized':   'cubic-bezier(0.2, 0, 0, 1)',
},
transitionDuration: {
  short1: '50ms', short2: '100ms', short3: '150ms', short4: '200ms',
  medium1: '250ms', medium2: '300ms', medium3: '350ms', medium4: '400ms',
  long1: '450ms', long2: '500ms', long3: '550ms', long4: '600ms',
},
```

---

## Checklist

- [ ] All buttons use the Button atom — no raw `<button>` in organism/page layers.
- [ ] Colour tokens referenced by semantic name only.
- [ ] Elevation transitions on interactive cards/surfaces.
- [ ] Focus rings visible on all interactive elements.
- [ ] MD3 type scale classes used for all typography.
- [ ] Motion duration ≤ 300 ms for functional animations.
