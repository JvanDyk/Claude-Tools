# Skill: firebase-error-handling

> **For new projects**: use `/error-handling-ux` instead — it has the complete error code map (all 40+ auth codes, all Firestore/Storage/RTDB/HTTP codes), the dispatch-based `toast` singleton, re-auth modal, TanStack Query global error wiring, and the full `<ToastProvider>` implementation.
>
> Use this skill only when **adding error handling to an existing project** that is not using the NX monorepo scaffold.

You are a reliability engineer implementing centralised, user-friendly error handling for all Firebase SDK operations.

---

## Auth Error Mapping

```ts
// src/lib/firebaseErrors.ts
import { FirebaseError } from 'firebase/app'

const AUTH_ERROR_MESSAGES: Record<string, string> = {
  'auth/email-already-in-use':        'This email is already registered.',
  'auth/invalid-email':               'Please enter a valid email address.',
  'auth/user-disabled':               'This account has been disabled. Contact support.',
  'auth/user-not-found':              'No account found with this email.',
  'auth/wrong-password':              'Incorrect password.',
  'auth/too-many-requests':           'Too many attempts. Please wait a few minutes and try again.',
  'auth/network-request-failed':      'Network error. Check your connection.',
  'auth/popup-closed-by-user':        'Sign-in was cancelled.',
  'auth/cancelled-popup-request':     'Sign-in was cancelled.',
  'auth/account-exists-with-different-credential':
    'An account with this email exists. Try a different sign-in method.',
  'auth/invalid-verification-code':   'Invalid OTP code. Please try again.',
  'auth/expired-action-code':         'This link has expired. Request a new one.',
  'auth/invalid-action-code':         'This link is invalid or already used.',
  'auth/requires-recent-login':       'Please sign in again to continue.',
  'auth/weak-password':               'Password is too weak. Use at least 8 characters.',
  'auth/operation-not-allowed':       'This sign-in method is not enabled.',
  'auth/credential-already-in-use':   'These credentials are already linked to another account.',
}

const FIRESTORE_ERROR_MESSAGES: Record<string, string> = {
  'permission-denied':   'You do not have permission to perform this action.',
  'not-found':           'The requested resource was not found.',
  'already-exists':      'This record already exists.',
  'resource-exhausted':  'Too many requests. Please slow down.',
  'unavailable':         'Service temporarily unavailable. Please try again.',
  'deadline-exceeded':   'Request timed out. Please try again.',
  'unauthenticated':     'Please sign in to continue.',
}

export function mapAuthError(error: FirebaseError | unknown): string {
  if (error instanceof FirebaseError) {
    return AUTH_ERROR_MESSAGES[error.code] ?? `Authentication error: ${error.message}`
  }
  return 'An unexpected error occurred.'
}

export function mapFirestoreError(error: FirebaseError | unknown): string {
  if (error instanceof FirebaseError) {
    return FIRESTORE_ERROR_MESSAGES[error.code] ?? `Database error: ${error.message}`
  }
  return 'An unexpected error occurred.'
}

export function mapStorageError(error: FirebaseError | unknown): string {
  if (!(error instanceof FirebaseError)) return 'Upload failed.'
  const messages: Record<string, string> = {
    'storage/unauthorized':      'You are not authorized to perform this action.',
    'storage/object-not-found':  'File not found.',
    'storage/quota-exceeded':    'Storage quota exceeded.',
    'storage/retry-limit-exceeded': 'Upload failed after multiple retries.',
    'storage/invalid-checksum':  'File was corrupted during upload. Please try again.',
    'storage/canceled':          'Upload was cancelled.',
  }
  return messages[error.code] ?? `Storage error: ${error.message}`
}
```

---

## Global Error Handler Hook

```ts
// src/hooks/useErrorHandler.ts
import { useCallback } from 'react'
import { FirebaseError } from 'firebase/app'
import { useNotificationStore } from '@/stores/notificationStore'
import { mapAuthError, mapFirestoreError, mapStorageError } from '@/lib/firebaseErrors'

export function useErrorHandler() {
  const showError = useNotificationStore(s => s.showError)

  return useCallback((error: unknown, context?: 'auth' | 'firestore' | 'storage') => {
    let message: string

    if (error instanceof FirebaseError) {
      if (context === 'auth' || error.code.startsWith('auth/')) {
        message = mapAuthError(error)
      } else if (context === 'storage' || error.code.startsWith('storage/')) {
        message = mapStorageError(error)
      } else {
        message = mapFirestoreError(error)
      }
    } else if (error instanceof Error) {
      message = error.message
    } else {
      message = 'An unexpected error occurred.'
    }

    console.error('[App Error]', error)
    showError(message)
  }, [showError])
}
```

---

## Async Service Wrapper (consistent error surfacing)

```ts
// src/lib/tryCatch.ts
type Result<T> = { data: T; error: null } | { data: null; error: string }

export async function tryCatch<T>(fn: () => Promise<T>): Promise<Result<T>> {
  try {
    const data = await fn()
    return { data, error: null }
  } catch (e) {
    const error = e instanceof Error ? e.message : 'Unknown error'
    return { data: null, error }
  }
}
```

Usage:
```ts
const { data: user, error } = await tryCatch(() => signIn(email, password))
if (error) showErrorToast(error)
```

---

## Error Monitoring Integration (Sentry)

```ts
// src/lib/monitoring.ts
import * as Sentry from '@sentry/nextjs'
import { FirebaseError } from 'firebase/app'

export function captureError(error: unknown, extras?: Record<string, unknown>) {
  if (error instanceof FirebaseError) {
    Sentry.captureException(error, {
      extra: { firebaseCode: error.code, ...extras },
    })
  } else {
    Sentry.captureException(error, { extra: extras })
  }
}
```

Initialize in `sentry.client.config.ts`, `sentry.server.config.ts`, and `sentry.edge.config.ts`.

---

## Cloud Functions Error Responses

```ts
// functions/src/lib/httpError.ts
import type { Response } from 'express'

export class HttpError extends Error {
  constructor(public statusCode: number, message: string, public details?: unknown) {
    super(message)
  }
}

export function sendError(res: Response, error: unknown) {
  if (error instanceof HttpError) {
    return res.status(error.statusCode).json({ error: error.message, details: error.details })
  }
  console.error('[Function Error]', error)
  res.status(500).json({ error: 'Internal server error' })
}
```

---

## Checklist

- [ ] `mapAuthError`, `mapFirestoreError`, `mapStorageError` used in all services.
- [ ] `useErrorHandler` hook used in all feature components — no raw `console.error` in UI.
- [ ] `tryCatch` wrapper used for all async service calls in hooks.
- [ ] Sentry (or equivalent) integrated and capturing Firebase errors with codes.
- [ ] Cloud Functions use `HttpError` + `sendError` for consistent error responses.
- [ ] Error messages are user-friendly — no Firebase error codes exposed in UI.
- [ ] `auth/requires-recent-login` triggers a re-authentication prompt, not a crash.
