# Skill: modals-notifications

> **Dispatch pattern**: use `toast.success(msg)` / `toast.error(msg)` / `toast.warning(msg)` / `toast.info(msg)` imported directly from `@/stores/notificationStore` — no hook or React context required. This works in services, event handlers, and anywhere outside React. See `/error-handling-ux` for the complete `notificationStore` with `dispatch`, `toast`, action buttons, and the full `<ToastProvider>` implementation. This skill documents the underlying architecture.

You are a UI engineer implementing a unified modal, toast notification, and alert system using Radix UI and Zustand.

---

## Architecture

```
Zustand notificationStore  ← manages toast queue
Zustand modalStore         ← manages single modal stack

Toast (Radix Toast)        ← non-blocking feedback
Modal/Dialog (Radix Dialog)← blocking confirmations
Alert Banner               ← inline contextual alerts
Snackbar                   ← Material Design bottom notification
```

---

## 1. Notification Store

```ts
// src/stores/notificationStore.ts
import { create } from 'zustand'

export type ToastVariant = 'success' | 'error' | 'warning' | 'info'

export interface Toast {
  id:       string
  message:  string
  variant:  ToastVariant
  duration?: number
}

interface NotificationState {
  toasts:      Toast[]
  showToast:   (message: string, variant?: ToastVariant, duration?: number) => void
  showSuccess: (message: string) => void
  showError:   (message: string) => void
  showWarning: (message: string) => void
  showInfo:    (message: string) => void
  dismiss:     (id: string) => void
}

export const useNotificationStore = create<NotificationState>()((set) => ({
  toasts: [],
  showToast: (message, variant = 'info', duration = 4000) =>
    set(s => ({
      toasts: [...s.toasts, { id: crypto.randomUUID(), message, variant, duration }],
    })),
  showSuccess: (m) => useNotificationStore.getState().showToast(m, 'success'),
  showError:   (m) => useNotificationStore.getState().showToast(m, 'error', 6000),
  showWarning: (m) => useNotificationStore.getState().showToast(m, 'warning'),
  showInfo:    (m) => useNotificationStore.getState().showToast(m, 'info'),
  dismiss: (id) => set(s => ({ toasts: s.toasts.filter(t => t.id !== id) })),
}))
```

---

## 2. Toast Component

```tsx
// src/components/organisms/ToastProvider/ToastProvider.tsx
'use client'
import * as RadixToast from '@radix-ui/react-toast'
import { useNotificationStore } from '@/stores/notificationStore'
import { cn } from '@/lib/cn'
import { CheckCircle, XCircle, AlertTriangle, Info, X } from 'lucide-react'

const variantConfig = {
  success: { icon: CheckCircle, classes: 'bg-success/10 border-success text-on-surface' },
  error:   { icon: XCircle,     classes: 'bg-error-container border-error text-on-error-container' },
  warning: { icon: AlertTriangle, classes: 'bg-warning/10 border-warning text-on-surface' },
  info:    { icon: Info,        classes: 'bg-primary/10 border-primary text-on-surface' },
}

export function ToastProvider({ children }: { children: React.ReactNode }) {
  const { toasts, dismiss } = useNotificationStore()

  return (
    <RadixToast.Provider swipeDirection="right">
      {children}
      {toasts.map(toast => {
        const { icon: Icon, classes } = variantConfig[toast.variant]
        return (
          <RadixToast.Root
            key={toast.id}
            duration={toast.duration}
            onOpenChange={open => !open && dismiss(toast.id)}
            className={cn(
              'flex items-center gap-3 rounded-lg border px-4 py-3 shadow-elevation2 min-w-64 max-w-sm',
              'data-[state=open]:animate-slide-in data-[state=closed]:animate-fade-out',
              classes,
            )}
          >
            <Icon className="h-5 w-5 shrink-0" />
            <RadixToast.Description className="text-body-medium flex-1">
              {toast.message}
            </RadixToast.Description>
            <RadixToast.Action asChild altText="Dismiss">
              <button onClick={() => dismiss(toast.id)} className="text-on-surface-variant hover:text-on-surface">
                <X className="h-4 w-4" />
              </button>
            </RadixToast.Action>
          </RadixToast.Root>
        )
      })}
      <RadixToast.Viewport className="fixed bottom-4 right-4 flex flex-col gap-2 z-50 md:bottom-8 md:right-8 pb-safe" />
    </RadixToast.Provider>
  )
}
```

---

## 3. Modal Store

```ts
// src/stores/modalStore.ts
import { create } from 'zustand'

interface ModalConfig {
  id:          string
  title:       string
  description?: string
  content?:    React.ReactNode
  confirmLabel?: string
  cancelLabel?:  string
  onConfirm?:  () => void | Promise<void>
  destructive?: boolean
}

interface ModalState {
  stack:   ModalConfig[]
  open:    (config: Omit<ModalConfig, 'id'>) => void
  close:   () => void
  closeAll:() => void
}

export const useModalStore = create<ModalState>()(set => ({
  stack: [],
  open:    (config) => set(s => ({ stack: [...s.stack, { ...config, id: crypto.randomUUID() }] })),
  close:   ()       => set(s => ({ stack: s.stack.slice(0, -1) })),
  closeAll:()       => set({ stack: [] }),
}))
```

---

## 4. Modal Component

```tsx
// src/components/organisms/ModalProvider/ModalProvider.tsx
'use client'
import * as Dialog from '@radix-ui/react-dialog'
import { useModalStore } from '@/stores/modalStore'
import { Button } from '@/components/atoms/Button'
import { useState } from 'react'
import { cn } from '@/lib/cn'

export function ModalProvider({ children }: { children: React.ReactNode }) {
  const { stack, close } = useModalStore()
  const modal = stack[stack.length - 1]

  return (
    <>
      {children}
      <Dialog.Root open={!!modal} onOpenChange={open => !open && close()}>
        <Dialog.Portal>
          <Dialog.Overlay className="fixed inset-0 bg-black/50 backdrop-blur-sm z-40 animate-fade-in" />
          <Dialog.Content
            className={cn(
              'fixed z-50 bg-surface rounded-2xl shadow-elevation3 p-6',
              'top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2',
              'w-[calc(100vw-2rem)] max-w-md',
              'animate-scale-in',
              'focus:outline-none',
            )}
          >
            {modal && (
              <>
                <Dialog.Title className="text-headline-small mb-2">{modal.title}</Dialog.Title>
                {modal.description && (
                  <Dialog.Description className="text-body-medium text-on-surface-variant mb-6">
                    {modal.description}
                  </Dialog.Description>
                )}
                {modal.content && <div className="mb-6">{modal.content}</div>}
                <div className="flex justify-end gap-3">
                  <Button variant="text" onClick={close}>{modal.cancelLabel ?? 'Cancel'}</Button>
                  {modal.onConfirm && (
                    <ConfirmButton
                      label={modal.confirmLabel ?? 'Confirm'}
                      destructive={modal.destructive}
                      onConfirm={modal.onConfirm}
                      onDone={close}
                    />
                  )}
                </div>
              </>
            )}
          </Dialog.Content>
        </Dialog.Portal>
      </Dialog.Root>
    </>
  )
}

function ConfirmButton({ label, destructive, onConfirm, onDone }: {
  label: string; destructive?: boolean; onConfirm: () => void | Promise<void>; onDone: () => void
}) {
  const [loading, setLoading] = useState(false)
  const handleClick = async () => {
    setLoading(true)
    try { await onConfirm() } finally { setLoading(false); onDone() }
  }
  return (
    <Button
      variant={destructive ? 'filled' : 'tonal'}
      className={destructive ? 'bg-error text-on-error' : ''}
      loading={loading}
      onClick={handleClick}
    >
      {label}
    </Button>
  )
}
```

---

## 5. Alert Banner (inline)

```tsx
// src/components/atoms/Alert/Alert.tsx
import { cn } from '@/lib/cn'
import { CheckCircle, XCircle, AlertTriangle, Info } from 'lucide-react'

type AlertVariant = 'success' | 'error' | 'warning' | 'info'

interface AlertProps {
  variant: AlertVariant
  title?: string
  children: React.ReactNode
  onDismiss?: () => void
}

const config = {
  success: { icon: CheckCircle, classes: 'bg-success/10 border-success/30 text-on-surface' },
  error:   { icon: XCircle,     classes: 'bg-error-container border-error/30 text-on-error-container' },
  warning: { icon: AlertTriangle, classes: 'bg-warning/10 border-warning/30 text-on-surface' },
  info:    { icon: Info,        classes: 'bg-primary/10 border-primary/30 text-on-surface' },
}

export function Alert({ variant, title, children, onDismiss }: AlertProps) {
  const { icon: Icon, classes } = config[variant]
  return (
    <div role="alert" className={cn('flex gap-3 rounded-lg border p-4', classes)}>
      <Icon className="h-5 w-5 mt-0.5 shrink-0" />
      <div className="flex-1">
        {title && <p className="text-label-large mb-1">{title}</p>}
        <div className="text-body-medium">{children}</div>
      </div>
    </div>
  )
}
```

---

## Usage

```tsx
// Trigger a toast
const { showSuccess, showError } = useNotificationStore()
showSuccess('Profile updated successfully.')
showError('Failed to save. Please try again.')

// Open a confirmation modal
const { open } = useModalStore()
open({
  title: 'Delete account',
  description: 'This action cannot be undone. All your data will be permanently deleted.',
  confirmLabel: 'Delete',
  destructive: true,
  onConfirm: () => deleteAccount(),
})
```

---

## Root Layout Wiring

```tsx
// src/app/layout.tsx
import { ToastProvider } from '@/components/organisms/ToastProvider'
import { ModalProvider }  from '@/components/organisms/ModalProvider'

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        <ToastProvider>
          <ModalProvider>
            {children}
          </ModalProvider>
        </ToastProvider>
      </body>
    </html>
  )
}
```

---

## Checklist

- [ ] `ToastProvider` and `ModalProvider` in root layout.
- [ ] All four toast variants working (success, error, warning, info).
- [ ] Modal `onConfirm` supports async operations with loading state.
- [ ] Destructive modals use red confirm button.
- [ ] Toasts auto-dismiss after `duration` (error = 6 s, others = 4 s).
- [ ] Modals trap focus (Radix handles this).
- [ ] Modals close on Escape key (Radix handles this).
- [ ] `role="alert"` on error toasts and alert banners.
