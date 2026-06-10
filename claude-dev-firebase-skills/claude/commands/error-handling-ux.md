# Skill: error-handling-ux

You are a reliability engineer building the complete error handling system: every Firebase error code mapped to a user-friendly message, a dispatch-based toast system wired into the root layout, automatic re-authentication prompts, and error boundary integration.

---

## Architecture

```
Error occurs anywhere in the app
         ↓
mapError(error) → friendly string
         ↓
dispatch({ type: 'SHOW_TOAST', ... })
         ↓
notificationStore (Zustand) updates
         ↓
<ToastProvider> in root layout renders toast
```

The key insight: **the same `dispatch` function works everywhere** — in components, hooks, services, and event handlers — without prop drilling or importing React context.

---

## 1. Complete Firebase Error Code Map

```ts
// apps/web/src/lib/firebaseErrors.ts
import { FirebaseError } from 'firebase/app'

// ─── Auth ──────────────────────────────────────────────────────────────────
const AUTH_ERRORS: Record<string, string> = {
  // Email / password
  'auth/email-already-in-use':          'This email is already registered. Try signing in instead.',
  'auth/invalid-email':                 'Please enter a valid email address.',
  'auth/invalid-credential':            'Incorrect email or password.',
  'auth/user-not-found':                'No account found with this email address.',
  'auth/wrong-password':                'Incorrect password. Forgot it?',
  'auth/weak-password':                 'Password must be at least 8 characters with a number and uppercase letter.',
  // Account state
  'auth/user-disabled':                 'Your account has been disabled. Please contact support.',
  'auth/account-exists-with-different-credential':
    'An account already exists with this email. Try signing in with a different method.',
  'auth/credential-already-in-use':     'These credentials are already linked to another account.',
  // Session / token
  'auth/requires-recent-login':         'For security, please sign in again to continue.',
  'auth/invalid-user-token':            'Your session has expired. Please sign in again.',
  'auth/user-token-expired':            'Your session has expired. Please sign in again.',
  'auth/session-cookie-expired':        'Your session has expired. Please sign in again.',
  'auth/id-token-expired':              'Your session has expired. Please sign in again.',
  'auth/id-token-revoked':              'Your session has been revoked. Please sign in again.',
  // OAuth / popup
  'auth/popup-closed-by-user':          'Sign-in was cancelled. Please try again.',
  'auth/popup-blocked':                 'Sign-in popup was blocked. Please allow popups for this site.',
  'auth/cancelled-popup-request':       'Sign-in was cancelled.',
  'auth/redirect-cancelled-by-user':    'Sign-in was cancelled.',
  'auth/unauthorized-domain':           'This domain is not authorised for sign-in.',
  // Phone / OTP
  'auth/invalid-verification-code':     'Invalid verification code. Please try again.',
  'auth/invalid-verification-id':       'Verification session expired. Please request a new code.',
  'auth/missing-verification-code':     'Please enter the verification code.',
  'auth/code-expired':                  'Verification code has expired. Please request a new one.',
  'auth/invalid-phone-number':          'Please enter a valid phone number with country code.',
  'auth/missing-phone-number':          'Please enter your phone number.',
  'auth/quota-exceeded':                'SMS quota exceeded. Please try again later.',
  'auth/captcha-check-failed':          'reCAPTCHA verification failed. Please try again.',
  // Action codes (email verification, password reset)
  'auth/expired-action-code':           'This link has expired. Please request a new one.',
  'auth/invalid-action-code':           'This link is invalid or has already been used.',
  'auth/firebase-app-check-token-is-invalid': 'Security check failed. Please refresh the page.',
  // Network / config
  'auth/network-request-failed':        'Network error. Check your internet connection and try again.',
  'auth/too-many-requests':             'Too many attempts. Please wait a few minutes and try again.',
  'auth/operation-not-allowed':         'This sign-in method is not available right now.',
  'auth/internal-error':                'Authentication service error. Please try again.',
  'auth/app-not-authorised':            'This app is not authorised to use Firebase Authentication.',
  'auth/invalid-api-key':               'Configuration error. Please contact support.',
  // MFA
  'auth/multi-factor-auth-required':    'Please complete two-factor verification.',
  'auth/second-factor-already-in-use':  'This second factor is already enrolled.',
  'auth/maximum-second-factor-count-exceeded': 'Maximum number of second factors reached.',
  'auth/unsupported-first-factor':      'Cannot enroll a second factor with this sign-in method.',
  'auth/unverified-email':              'Please verify your email before enrolling a second factor.',
}

// ─── Firestore ─────────────────────────────────────────────────────────────
const FIRESTORE_ERRORS: Record<string, string> = {
  'permission-denied':   'You don\'t have permission to perform this action.',
  'not-found':           'The requested item could not be found.',
  'already-exists':      'This item already exists.',
  'resource-exhausted':  'Too many requests. Please slow down and try again.',
  'failed-precondition': 'Operation failed. The item may have been modified. Please refresh.',
  'aborted':             'Operation was interrupted. Please try again.',
  'out-of-range':        'Invalid data range.',
  'unimplemented':       'This feature is not available yet.',
  'internal':            'An internal error occurred. Please try again.',
  'unavailable':         'Service temporarily unavailable. Please try again in a moment.',
  'data-loss':           'Data error. Please contact support.',
  'unauthenticated':     'Please sign in to continue.',
  'deadline-exceeded':   'Request timed out. Please check your connection and try again.',
  'cancelled':           'Operation was cancelled.',
}

// ─── Storage ───────────────────────────────────────────────────────────────
const STORAGE_ERRORS: Record<string, string> = {
  'storage/unknown':              'An unknown error occurred. Please try again.',
  'storage/object-not-found':     'File not found.',
  'storage/bucket-not-found':     'Storage configuration error. Please contact support.',
  'storage/project-not-found':    'Storage configuration error. Please contact support.',
  'storage/quota-exceeded':       'Storage quota exceeded. Please contact support.',
  'storage/unauthenticated':      'Please sign in to upload files.',
  'storage/unauthorized':         'You are not authorised to access this file.',
  'storage/retry-limit-exceeded': 'Upload failed after multiple retries. Please try again.',
  'storage/invalid-checksum':     'File was corrupted during upload. Please try again.',
  'storage/canceled':             'Upload was cancelled.',
  'storage/invalid-url':          'Invalid file URL.',
  'storage/cannot-slice-blob':    'File could not be read. Please try a different file.',
  'storage/server-file-wrong-size': 'Upload size mismatch. Please try again.',
}

// ─── RTDB ──────────────────────────────────────────────────────────────────
const RTDB_ERRORS: Record<string, string> = {
  'PERMISSION_DENIED':  'You don\'t have permission to access this data.',
  'DISCONNECTED':       'You are offline. Please check your connection.',
  'EXPIRED_TOKEN':      'Your session has expired. Please sign in again.',
  'INVALID_TOKEN':      'Authentication error. Please sign in again.',
  'MAX_RETRIES':        'Connection failed after multiple attempts.',
  'OVERRIDDEN_BY_SET':  'Data was overwritten by another operation.',
  'NETWORK_ERROR':      'Network error. Please check your connection.',
  'WRITE_CANCELED':     'Write operation was cancelled.',
}

// ─── HTTP (Cloud Functions) ─────────────────────────────────────────────────
const HTTP_ERRORS: Record<number, string> = {
  400: 'Invalid request. Please check your input.',
  401: 'Please sign in to continue.',
  403: 'You don\'t have permission to perform this action.',
  404: 'The requested resource was not found.',
  409: 'Conflict: this item already exists or has been modified.',
  422: 'Invalid data. Please check your input and try again.',
  429: 'Too many requests. Please wait a moment and try again.',
  500: 'Server error. Please try again in a moment.',
  503: 'Service temporarily unavailable. Please try again shortly.',
}

// ─── Mapping Functions ──────────────────────────────────────────────────────
export function mapFirebaseError(error: unknown, context?: 'auth' | 'firestore' | 'storage' | 'rtdb'): string {
  if (!(error instanceof FirebaseError)) {
    if (error instanceof Error) return error.message || 'An unexpected error occurred.'
    return 'An unexpected error occurred.'
  }

  const code = error.code

  if (context === 'auth' || code.startsWith('auth/'))    return AUTH_ERRORS[code]     ?? `Authentication error (${code})`
  if (context === 'storage' || code.startsWith('storage/')) return STORAGE_ERRORS[code]  ?? `Storage error (${code})`
  if (context === 'rtdb')                                return RTDB_ERRORS[code]     ?? `Database error (${code})`
  return FIRESTORE_ERRORS[code] ?? `Database error (${code})`
}

export function mapHttpError(status: number, serverMessage?: string): string {
  return HTTP_ERRORS[status] ?? serverMessage ?? 'An unexpected error occurred.'
}

export function isAuthError(error: unknown, code: string): boolean {
  return error instanceof FirebaseError && error.code === code
}

export function requiresRecentLogin(error: unknown): boolean {
  return isAuthError(error, 'auth/requires-recent-login')
}

export function isSessionExpired(error: unknown): boolean {
  return error instanceof FirebaseError && [
    'auth/invalid-user-token',
    'auth/user-token-expired',
    'auth/id-token-expired',
    'auth/id-token-revoked',
    'auth/session-cookie-expired',
  ].includes(error.code)
}
```

---

## 2. Dispatch-Based Toast System

The `dispatch` function is a stable singleton — importable anywhere, no React context needed.

```ts
// apps/web/src/stores/notificationStore.ts
import { create } from 'zustand'

export type ToastVariant = 'success' | 'error' | 'warning' | 'info'

export interface ToastAction {
  label:   string
  onClick: () => void
}

export interface Toast {
  id:       string
  message:  string
  variant:  ToastVariant
  duration: number
  action?:  ToastAction
  title?:   string
}

interface NotificationState {
  toasts: Toast[]
  add:    (toast: Omit<Toast, 'id'>) => void
  remove: (id: string) => void
  clear:  () => void
}

export const useNotificationStore = create<NotificationState>()(set => ({
  toasts: [],
  add:   (toast) => set(s => ({ toasts: [...s.toasts, { ...toast, id: crypto.randomUUID() }] })),
  remove:(id)    => set(s => ({ toasts: s.toasts.filter(t => t.id !== id) })),
  clear: ()      => set({ toasts: [] }),
}))

// ── dispatch: the single callable from anywhere ─────────────────────────────
export type ToastPayload = {
  message:  string
  variant?: ToastVariant
  duration?: number
  title?:   string
  action?:  ToastAction
}

export function dispatch(payload: ToastPayload): void {
  useNotificationStore.getState().add({
    message:  payload.message,
    variant:  payload.variant ?? 'info',
    duration: payload.duration ?? (payload.variant === 'error' ? 6000 : 4000),
    title:    payload.title,
    action:   payload.action,
  })
}

// ── Convenience shortcuts ────────────────────────────────────────────────────
export const toast = {
  success: (message: string, action?: ToastAction) => dispatch({ message, variant: 'success', action }),
  error:   (message: string, action?: ToastAction) => dispatch({ message, variant: 'error',   action }),
  warning: (message: string, action?: ToastAction) => dispatch({ message, variant: 'warning', action }),
  info:    (message: string, action?: ToastAction) => dispatch({ message, variant: 'info',    action }),
  custom:  (payload: ToastPayload)                 => dispatch(payload),
}
```

Usage anywhere (no React, no hooks required):
```ts
import { toast } from '@/stores/notificationStore'

// In a service
toast.success('Profile updated.')
toast.error('Upload failed. Please try again.')

// In a Cloud Function response handler
const result = await safeAsync(() => updateUser(data))
if (!result.ok) toast.error(result.error)

// With an action button
toast.error('Payment failed.', { label: 'Retry', onClick: () => retryPayment() })
```

---

## 3. `useFirebaseError` Hook (wraps map + dispatch)

```ts
// apps/web/src/hooks/useFirebaseError.ts
import { useCallback } from 'react'
import { toast } from '@/stores/notificationStore'
import { mapFirebaseError, requiresRecentLogin, isSessionExpired } from '@/lib/firebaseErrors'
import { useReAuthModal } from '@/hooks/useReAuthModal'
import { logout } from '@/services/authService'

export function useFirebaseError(context?: 'auth' | 'firestore' | 'storage' | 'rtdb') {
  const openReAuth = useReAuthModal()

  return useCallback((error: unknown) => {
    // Session expired → sign out
    if (isSessionExpired(error)) {
      toast.warning('Your session has expired. Please sign in again.')
      logout()
      return
    }

    // Sensitive operation → re-authenticate
    if (requiresRecentLogin(error)) {
      openReAuth()
      return
    }

    const message = mapFirebaseError(error, context)
    toast.error(message)
    console.error('[Firebase Error]', error)
  }, [context, openReAuth])
}
```

---

## 4. Re-Authentication Modal

```ts
// apps/web/src/hooks/useReAuthModal.ts
import { useModalStore } from '@/stores/modalStore'
import { ReAuthForm } from '@/features/auth/components/ReAuthForm'

export function useReAuthModal() {
  const { open } = useModalStore()
  return () => open({
    title:       'Confirm your identity',
    description: 'For security, please re-enter your password to continue.',
    content:     <ReAuthForm />,
    cancelLabel: 'Cancel',
  })
}
```

```tsx
// apps/web/src/features/auth/components/ReAuthForm/ReAuthForm.tsx
'use client'
import { useState } from 'react'
import { EmailAuthProvider, reauthenticateWithCredential } from 'firebase/auth'
import { auth } from '@/lib/firebase'
import { useAuthStore } from '@/stores/authStore'
import { useModalStore } from '@/stores/modalStore'
import { toast } from '@/stores/notificationStore'
import { TextField } from '@/components/atoms/TextField'
import { Button } from '@/components/atoms/Button'

export function ReAuthForm() {
  const [password, setPassword] = useState('')
  const [loading, setLoading]   = useState(false)
  const [error, setError]       = useState('')
  const user  = useAuthStore(s => s.user)
  const close = useModalStore(s => s.close)

  const submit = async () => {
    if (!auth.currentUser || !user?.email) return
    setLoading(true)
    setError('')
    try {
      const cred = EmailAuthProvider.credential(user.email, password)
      await reauthenticateWithCredential(auth.currentUser, cred)
      toast.success('Identity confirmed.')
      close()
    } catch {
      setError('Incorrect password.')
    } finally {
      setLoading(false)
    }
  }

  return (
    <div className="flex flex-col gap-4 mt-2">
      <TextField
        label="Password"
        type="password"
        value={password}
        onChange={e => setPassword(e.target.value)}
        onKeyDown={e => e.key === 'Enter' && submit()}
        error={error}
        autoFocus
      />
      <Button onClick={submit} loading={loading}>Confirm</Button>
    </div>
  )
}
```

---

## 5. Global Error Boundary Integration

```tsx
// apps/web/src/components/organisms/ErrorBoundary/ErrorBoundary.tsx
import { Component, type ErrorInfo, type ReactNode } from 'react'
import { toast } from '@/stores/notificationStore'
import { captureError } from '@/lib/monitoring'

interface Props { children: ReactNode; fallback?: ReactNode }
interface State { hasError: boolean; error?: Error }

export class ErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error }
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    toast.error('Something went wrong. The team has been notified.')
    captureError(error, { componentStack: info.componentStack })
  }

  render() {
    if (!this.state.hasError) return this.props.children
    return this.props.fallback ?? (
      <div role="alert" className="flex flex-col items-center gap-4 py-16 px-4 text-center">
        <p className="text-headline-small text-error">Something went wrong.</p>
        <button className="text-primary text-label-large" onClick={() => this.setState({ hasError: false })}>
          Try again
        </button>
      </div>
    )
  }
}
```

---

## 6. TanStack Query Error Integration

```ts
// apps/web/src/app/providers.tsx — wire toast to query errors globally
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      throwOnError: false,
      // Log and toast on background refetch failures
      onError: (error: unknown) => {
        const msg = mapFirebaseError(error)
        if (msg !== 'An unexpected error occurred.') toast.error(msg)
      },
    },
    mutations: {
      onError: (error: unknown) => {
        toast.error(mapFirebaseError(error))
      },
    },
  },
})
```

---

## 7. ToastProvider (root layout — renders the queue)

The `<ToastProvider>` reads from `notificationStore` and renders all active toasts. It lives in the root layout so it catches toasts from any level.

```tsx
// apps/web/src/components/organisms/ToastProvider/ToastProvider.tsx
'use client'
import * as RadixToast from '@radix-ui/react-toast'
import { useNotificationStore, type Toast } from '@/stores/notificationStore'
import { cn } from '@/lib/cn'
import { CheckCircle2, XCircle, AlertTriangle, Info, X } from 'lucide-react'

const CONFIG = {
  success: { icon: CheckCircle2, classes: 'border-l-4 border-success bg-surface text-on-surface' },
  error:   { icon: XCircle,      classes: 'border-l-4 border-error   bg-error-container text-on-error-container' },
  warning: { icon: AlertTriangle,classes: 'border-l-4 border-warning bg-surface text-on-surface' },
  info:    { icon: Info,         classes: 'border-l-4 border-primary bg-surface text-on-surface' },
}

function ToastItem({ toast }: { toast: Toast }) {
  const remove = useNotificationStore(s => s.remove)
  const { icon: Icon, classes } = CONFIG[toast.variant]
  return (
    <RadixToast.Root
      duration={toast.duration}
      onOpenChange={open => !open && remove(toast.id)}
      className={cn(
        'flex items-start gap-3 rounded-xl p-4 shadow-elevation2 max-w-sm w-full',
        'data-[state=open]:animate-slide-in-right data-[state=closed]:animate-fade-out',
        classes,
      )}
    >
      <Icon className="h-5 w-5 mt-0.5 shrink-0" />
      <div className="flex-1 min-w-0">
        {toast.title && <RadixToast.Title className="text-label-large mb-0.5">{toast.title}</RadixToast.Title>}
        <RadixToast.Description className="text-body-medium">{toast.message}</RadixToast.Description>
        {toast.action && (
          <button onClick={toast.action.onClick} className="text-label-medium text-primary hover:underline mt-1">
            {toast.action.label}
          </button>
        )}
      </div>
      <RadixToast.Action asChild altText="Dismiss">
        <button onClick={() => remove(toast.id)} aria-label="Dismiss" className="text-on-surface-variant hover:text-on-surface">
          <X className="h-4 w-4" />
        </button>
      </RadixToast.Action>
    </RadixToast.Root>
  )
}

export function ToastProvider({ children }: { children: React.ReactNode }) {
  const toasts = useNotificationStore(s => s.toasts)
  return (
    <RadixToast.Provider swipeDirection="right">
      {children}
      {toasts.map(t => <ToastItem key={t.id} toast={t} />)}
      <RadixToast.Viewport className="fixed bottom-4 right-4 flex flex-col gap-2 z-[100] outline-none pb-safe md:bottom-8 md:right-8" />
    </RadixToast.Provider>
  )
}
```

---

## 8. Usage Patterns Reference

```ts
// ─── From a service (no React) ──────────────────────────────────────────────
import { toast } from '@/stores/notificationStore'
import { mapFirebaseError } from '@/lib/firebaseErrors'

async function updateProfile(data: ProfileData) {
  try {
    await updateDoc(docRef, data)
    toast.success('Profile saved.')
  } catch (e) {
    toast.error(mapFirebaseError(e, 'firestore'))
  }
}

// ─── From a React mutation (TanStack) ───────────────────────────────────────
const mutation = useMutation({
  mutationFn: updateProfile,
  onSuccess:  () => toast.success('Profile saved.'),
  onError:    (e) => toast.error(mapFirebaseError(e, 'firestore')),
})

// ─── From a component event handler ─────────────────────────────────────────
const handleError = useFirebaseError('auth')
try { await signIn(email, password) } catch (e) { handleError(e) }

// ─── With retry action ───────────────────────────────────────────────────────
toast.error('Upload failed.', { label: 'Retry', onClick: () => retryUpload() })

// ─── Programmatic from outside React ────────────────────────────────────────
// In a Cloud Function response interceptor in httpClient.ts:
if (status === 429) toast.warning('Rate limited. Please wait a moment.')
```

---

## Checklist

- [ ] Every Firebase error code mapped — no raw codes shown to user.
- [ ] `dispatch` / `toast.*` imported directly — no `useNotificationStore` in services.
- [ ] `useFirebaseError` hook used in all form `catch` blocks.
- [ ] `isSessionExpired` triggers auto-logout + warning toast.
- [ ] `requiresRecentLogin` opens re-auth modal — not a toast + crash.
- [ ] `<ToastProvider>` in root layout — renders above everything via `z-[100]`.
- [ ] TanStack Query `defaultOptions.mutations.onError` wired to `toast.error`.
- [ ] `<ErrorBoundary>` catches render errors and toasts "team has been notified".
- [ ] Action buttons on error toasts for retry flows.
- [ ] No Firebase error codes visible in any UI element.
