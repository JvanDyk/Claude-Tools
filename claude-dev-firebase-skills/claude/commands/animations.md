# Skill: animations

You are a UI engineer adding purposeful, performant animations using Framer Motion and Tailwind CSS transitions — following MD3 motion principles.

---

## Library Choice

```bash
npm install framer-motion
```

Use Framer Motion for: page transitions, list item enter/exit, shared element transitions, gesture-driven interactions.
Use Tailwind `transition-*` for: hover states, colour changes, simple show/hide.
Never use `setTimeout` for animation orchestration.

---

## MD3 Motion Principles

1. **Purposeful** — animation communicates state change, not decoration.
2. **Quick** — 100–400 ms. Never > 500 ms.
3. **Decelerate on enter** (`cubic-bezier(0, 0, 0, 1)`) — content comes to rest naturally.
4. **Accelerate on exit** (`cubic-bezier(0.3, 0, 1, 1)`) — dismissal is snappy.
5. **Respect reduced motion** — always provide `prefers-reduced-motion: reduce` fallback.

---

## 1. Shared Variants (reusable)

```ts
// src/lib/motionVariants.ts
import type { Variants } from 'framer-motion'

export const fadeIn: Variants = {
  hidden:  { opacity: 0 },
  visible: { opacity: 1, transition: { duration: 0.2, ease: [0, 0, 0, 1] } },
  exit:    { opacity: 0, transition: { duration: 0.15, ease: [0.3, 0, 1, 1] } },
}

export const slideUp: Variants = {
  hidden:  { opacity: 0, y: 16 },
  visible: { opacity: 1, y: 0, transition: { duration: 0.25, ease: [0, 0, 0, 1] } },
  exit:    { opacity: 0, y: 8, transition: { duration: 0.15, ease: [0.3, 0, 1, 1] } },
}

export const slideInRight: Variants = {
  hidden:  { opacity: 0, x: 32 },
  visible: { opacity: 1, x: 0, transition: { duration: 0.3, ease: [0, 0, 0, 1] } },
  exit:    { opacity: 0, x: -16, transition: { duration: 0.2, ease: [0.3, 0, 1, 1] } },
}

export const scaleIn: Variants = {
  hidden:  { opacity: 0, scale: 0.9 },
  visible: { opacity: 1, scale: 1, transition: { duration: 0.2, ease: [0, 0, 0, 1] } },
  exit:    { opacity: 0, scale: 0.95, transition: { duration: 0.15, ease: [0.3, 0, 1, 1] } },
}

export const listItem: Variants = {
  hidden:  { opacity: 0, y: 8 },
  visible: { opacity: 1, y: 0 },
}

export const staggerContainer: Variants = {
  visible: { transition: { staggerChildren: 0.05, delayChildren: 0.1 } },
}
```

---

## 2. Page Transitions (Next.js App Router)

```tsx
// src/components/templates/PageTransition/PageTransition.tsx
'use client'
import { motion, AnimatePresence } from 'framer-motion'
import { usePathname } from 'next/navigation'
import { slideInRight } from '@/lib/motionVariants'

export function PageTransition({ children }: { children: React.ReactNode }) {
  const pathname = usePathname()
  return (
    <AnimatePresence mode="wait">
      <motion.main
        key={pathname}
        variants={slideInRight}
        initial="hidden"
        animate="visible"
        exit="exit"
      >
        {children}
      </motion.main>
    </AnimatePresence>
  )
}
```

---

## 3. Animated List

```tsx
// src/components/molecules/AnimatedList/AnimatedList.tsx
'use client'
import { motion } from 'framer-motion'
import { staggerContainer, listItem } from '@/lib/motionVariants'

interface AnimatedListProps<T> {
  items: T[]
  renderItem: (item: T, index: number) => React.ReactNode
  keyExtractor: (item: T) => string
}

export function AnimatedList<T>({ items, renderItem, keyExtractor }: AnimatedListProps<T>) {
  return (
    <motion.ul
      variants={staggerContainer}
      initial="hidden"
      animate="visible"
      className="flex flex-col gap-3"
    >
      {items.map((item, i) => (
        <motion.li key={keyExtractor(item)} variants={listItem}>
          {renderItem(item, i)}
        </motion.li>
      ))}
    </motion.ul>
  )
}
```

---

## 4. Drawer / Sheet Animation

```tsx
// src/components/molecules/Drawer/Drawer.tsx
'use client'
import { motion, AnimatePresence } from 'framer-motion'
import { useEffect } from 'react'

interface DrawerProps {
  open: boolean
  onClose: () => void
  side?: 'left' | 'right' | 'bottom'
  children: React.ReactNode
}

const variants = {
  left:   { hidden: { x: '-100%' }, visible: { x: 0 }, exit: { x: '-100%' } },
  right:  { hidden: { x: '100%' },  visible: { x: 0 }, exit: { x: '100%' } },
  bottom: { hidden: { y: '100%' },  visible: { y: 0 }, exit: { y: '100%' } },
}

export function Drawer({ open, onClose, side = 'left', children }: DrawerProps) {
  useEffect(() => {
    const handler = (e: KeyboardEvent) => e.key === 'Escape' && onClose()
    document.addEventListener('keydown', handler)
    return () => document.removeEventListener('keydown', handler)
  }, [onClose])

  const v = variants[side]

  return (
    <AnimatePresence>
      {open && (
        <>
          <motion.div
            key="overlay"
            initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }}
            transition={{ duration: 0.2 }}
            className="fixed inset-0 bg-black/50 z-40"
            onClick={onClose}
          />
          <motion.aside
            key="drawer"
            variants={v}
            initial="hidden"
            animate="visible"
            exit="exit"
            transition={{ duration: 0.3, ease: [0, 0, 0, 1] }}
            className={`fixed z-50 bg-surface shadow-elevation3 ${
              side === 'bottom' ? 'bottom-0 inset-x-0 rounded-t-2xl max-h-[85vh] overflow-y-auto pb-safe' :
              side === 'right'  ? 'right-0 inset-y-0 w-80 overflow-y-auto' :
              'left-0 inset-y-0 w-80 overflow-y-auto'
            }`}
            role="dialog"
            aria-modal="true"
          >
            {children}
          </motion.aside>
        </>
      )}
    </AnimatePresence>
  )
}
```

---

## 5. Number Counter Animation

```tsx
// src/components/atoms/AnimatedNumber/AnimatedNumber.tsx
'use client'
import { motion, useMotionValue, useTransform, animate } from 'framer-motion'
import { useEffect } from 'react'

interface AnimatedNumberProps { value: number; format?: (n: number) => string }

export function AnimatedNumber({ value, format = n => n.toFixed(0) }: AnimatedNumberProps) {
  const mv = useMotionValue(0)
  const display = useTransform(mv, n => format(Math.round(n)))

  useEffect(() => {
    animate(mv, value, { duration: 0.8, ease: [0, 0, 0, 1] })
  }, [value, mv])

  return <motion.span>{display}</motion.span>
}
```

---

## 6. Reduced Motion Hook

```ts
// src/hooks/useReducedMotion.ts
import { useEffect, useState } from 'react'

export function useReducedMotion() {
  const [reduced, setReduced] = useState(false)
  useEffect(() => {
    const mq = window.matchMedia('(prefers-reduced-motion: reduce)')
    setReduced(mq.matches)
    const handler = (e: MediaQueryListEvent) => setReduced(e.matches)
    mq.addEventListener('change', handler)
    return () => mq.removeEventListener('change', handler)
  }, [])
  return reduced
}
```

Usage:
```tsx
const reducedMotion = useReducedMotion()
<motion.div
  animate={reducedMotion ? {} : { y: [-4, 0, -4] }}
  transition={{ repeat: Infinity, duration: 2 }}
/>
```

---

## Checklist

- [ ] `useReducedMotion` disables non-functional animations.
- [ ] All enter animations use decelerate easing (`[0,0,0,1]`).
- [ ] All exit animations use accelerate easing (`[0.3,0,1,1]`).
- [ ] Page transitions use `AnimatePresence mode="wait"`.
- [ ] Animated lists use `staggerChildren` for cascade entrance.
- [ ] No animation durations > 400 ms (except counter/number roll).
- [ ] GPU-accelerated properties only: `transform`, `opacity`. No `width`/`height`/`top`/`left`.
