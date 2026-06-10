# Skill: onboarding-ux

You are a UX engineer implementing a complete new-user onboarding flow: welcome wizard, progress tracking, empty state CTAs, and feature discovery tooltips.

---

## Onboarding Architecture

```
1. Post-registration welcome screen
2. Profile setup step (name, avatar, preferences)
3. Workspace/tenant setup (if multi-tenant)
4. Feature tour (optional, dismissible)
5. Dashboard with contextual empty states
6. Completion celebration
```

---

## 1. Onboarding State (Firestore)

```ts
// src/types/onboarding.types.ts
export interface OnboardingState {
  completed:  boolean
  currentStep: number
  steps: {
    profileSetup:    boolean
    workspaceSetup:  boolean
    inviteTeam:      boolean
    firstAction:     boolean
  }
  completedAt?: Date
}
```

```ts
// src/services/onboardingService.ts
import { doc, getDoc, setDoc, updateDoc } from 'firebase/firestore'
import { db } from '@/lib/firebase'

export async function getOnboardingState(uid: string, tenantId: string): Promise<OnboardingState | null> {
  const snap = await getDoc(doc(db, `tenants/${tenantId}/users/${uid}/meta/onboarding`))
  return snap.exists() ? snap.data() as OnboardingState : null
}

export async function initOnboarding(uid: string, tenantId: string) {
  await setDoc(doc(db, `tenants/${tenantId}/users/${uid}/meta/onboarding`), {
    completed: false, currentStep: 0,
    steps: { profileSetup: false, workspaceSetup: false, inviteTeam: false, firstAction: false },
  })
}

export async function completeStep(uid: string, tenantId: string, step: keyof OnboardingState['steps']) {
  await updateDoc(doc(db, `tenants/${tenantId}/users/${uid}/meta/onboarding`), {
    [`steps.${step}`]: true,
  })
}

export async function completeOnboarding(uid: string, tenantId: string) {
  await updateDoc(doc(db, `tenants/${tenantId}/users/${uid}/meta/onboarding`), {
    completed: true, completedAt: new Date(),
  })
}
```

---

## 2. Onboarding Wizard

```tsx
// src/features/onboarding/components/OnboardingWizard/OnboardingWizard.tsx
'use client'
import { useState } from 'react'
import { motion, AnimatePresence } from 'framer-motion'
import { useMultiStepForm } from '@/hooks/useMultiStepForm'
import { LinearProgress } from '@/components/atoms/Progress'
import { Button } from '@/components/atoms/Button'
import { ProfileSetupStep } from './steps/ProfileSetupStep'
import { WorkspaceStep }    from './steps/WorkspaceStep'
import { InviteTeamStep }   from './steps/InviteTeamStep'
import { slideInRight }     from '@/lib/motionVariants'

const STEPS = ['Profile', 'Workspace', 'Invite Team']

export function OnboardingWizard({ onComplete }: { onComplete: () => void }) {
  const form = useMultiStepForm(STEPS, {})

  const STEP_COMPONENTS = [ProfileSetupStep, WorkspaceStep, InviteTeamStep]
  const StepComponent = STEP_COMPONENTS[form.step]

  return (
    <div className="min-h-screen bg-surface flex items-center justify-center p-4">
      <div className="w-full max-w-lg">
        {/* Progress */}
        <div className="mb-8">
          <div className="flex justify-between text-label-small text-on-surface-variant mb-2">
            <span>Step {form.step + 1} of {STEPS.length}</span>
            <span>{form.stepName}</span>
          </div>
          <LinearProgress value={form.progress} />
        </div>

        {/* Step Content */}
        <AnimatePresence mode="wait">
          <motion.div key={form.step} variants={slideInRight} initial="hidden" animate="visible" exit="exit">
            <StepComponent
              onNext={(data) => {
                form.next(data)
                if (form.isLast) onComplete()
              }}
              onBack={form.back}
              isFirst={form.isFirst}
            />
          </motion.div>
        </AnimatePresence>

        {/* Skip option */}
        {!form.isLast && (
          <button onClick={onComplete} className="w-full text-center text-label-medium text-on-surface-variant hover:text-on-surface mt-6 py-2">
            Skip setup for now
          </button>
        )}
      </div>
    </div>
  )
}
```

---

## 3. Onboarding Gate

```tsx
// src/components/organisms/OnboardingGate/OnboardingGate.tsx
'use client'
import { useEffect, useState } from 'react'
import { getOnboardingState, initOnboarding } from '@/services/onboardingService'
import { useAuthStore }   from '@/stores/authStore'
import { useTenantStore } from '@/stores/tenantStore'
import { OnboardingWizard } from '@/features/onboarding/components/OnboardingWizard'

export function OnboardingGate({ children }: { children: React.ReactNode }) {
  const uid      = useAuthStore(s => s.user?.uid)
  const tenantId = useTenantStore(s => s.tenantId)
  const [showOnboarding, setShow] = useState<boolean | null>(null)

  useEffect(() => {
    if (!uid || !tenantId) return
    getOnboardingState(uid, tenantId).then(state => {
      if (!state) { initOnboarding(uid, tenantId); setShow(true) }
      else setShow(!state.completed)
    })
  }, [uid, tenantId])

  if (showOnboarding === null) return null   // loading
  if (showOnboarding) return (
    <OnboardingWizard onComplete={() => setShow(false)} />
  )
  return <>{children}</>
}
```

---

## 4. Feature Discovery Tooltip

```tsx
// src/components/molecules/DiscoveryTooltip/DiscoveryTooltip.tsx
'use client'
import * as Tooltip from '@radix-ui/react-tooltip'
import { useState, useEffect } from 'react'
import { Button } from '@/components/atoms/Button'

interface DiscoveryTooltipProps {
  id: string          // unique id — stored in localStorage when dismissed
  title: string
  description: string
  children: React.ReactNode
  side?: 'top' | 'right' | 'bottom' | 'left'
}

export function DiscoveryTooltip({ id, title, description, children, side = 'bottom' }: DiscoveryTooltipProps) {
  const [visible, setVisible] = useState(false)

  useEffect(() => {
    if (!localStorage.getItem(`discovery-dismissed-${id}`)) {
      const t = setTimeout(() => setVisible(true), 1500)  // delay to not overwhelm
      return () => clearTimeout(t)
    }
  }, [id])

  const dismiss = () => {
    setVisible(false)
    localStorage.setItem(`discovery-dismissed-${id}`, '1')
  }

  return (
    <Tooltip.Provider>
      <Tooltip.Root open={visible}>
        <Tooltip.Trigger asChild>{children}</Tooltip.Trigger>
        <Tooltip.Portal>
          <Tooltip.Content
            side={side}
            sideOffset={8}
            className="bg-inverse-surface text-inverse-on-surface rounded-xl p-4 max-w-xs shadow-elevation3 z-50"
          >
            <p className="text-label-large mb-1">{title}</p>
            <p className="text-body-small mb-3">{description}</p>
            <Button size="sm" variant="tonal" onClick={dismiss}>Got it</Button>
            <Tooltip.Arrow className="fill-inverse-surface" />
          </Tooltip.Content>
        </Tooltip.Portal>
      </Tooltip.Root>
    </Tooltip.Provider>
  )
}
```

---

## 5. Onboarding Checklist Widget

```tsx
// src/components/organisms/OnboardingChecklist/OnboardingChecklist.tsx
import { CheckCircle, Circle } from 'lucide-react'
import { cn } from '@/lib/cn'

interface ChecklistItem { id: string; label: string; done: boolean; action?: () => void }

export function OnboardingChecklist({ items, onDismiss }: { items: ChecklistItem[]; onDismiss?: () => void }) {
  const doneCount = items.filter(i => i.done).length
  const allDone   = doneCount === items.length

  if (allDone && onDismiss) return null

  return (
    <div className="rounded-xl border border-outline-variant bg-surface p-4 flex flex-col gap-3">
      <div className="flex items-center justify-between">
        <h3 className="text-title-medium">Get started</h3>
        <span className="text-label-small text-on-surface-variant">{doneCount}/{items.length} done</span>
      </div>
      <div className="h-1.5 bg-surface-container-highest rounded-full overflow-hidden">
        <div className="h-full bg-primary rounded-full transition-all" style={{ width: `${(doneCount/items.length)*100}%` }} />
      </div>
      {items.map(item => (
        <button
          key={item.id}
          onClick={item.action}
          disabled={item.done || !item.action}
          className="flex items-center gap-3 text-left disabled:cursor-default"
        >
          {item.done
            ? <CheckCircle className="h-5 w-5 text-success shrink-0" />
            : <Circle className="h-5 w-5 text-outline shrink-0" />
          }
          <span className={cn('text-body-medium', item.done && 'line-through text-on-surface-variant')}>
            {item.label}
          </span>
        </button>
      ))}
      {allDone && onDismiss && (
        <Button variant="tonal" onClick={onDismiss} className="mt-2">Dismiss</Button>
      )}
    </div>
  )
}
```

---

## Checklist

- [ ] `OnboardingGate` wraps protected layout — fires only for new users.
- [ ] Onboarding state stored in Firestore — not localStorage (cross-device).
- [ ] Wizard has "Skip" option — never trap users.
- [ ] Multi-step form preserves data on Back.
- [ ] `DiscoveryTooltip` dismissed state persisted to localStorage.
- [ ] Checklist widget shown on dashboard until all steps complete.
- [ ] Onboarding completed = `completedAt` timestamp set in Firestore.
