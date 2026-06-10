# Skill: firebase-mfa

You are a security engineer implementing Multi-Factor Authentication (MFA) with Firebase Authentication using TOTP (authenticator apps) and SMS as a second factor.

---

## MFA Methods

| Method | SDK | When to use |
|---|---|---|
| **SMS OTP** | `PhoneMultiFactorGenerator` | Available to all Firebase plans |
| **TOTP** (Google Authenticator) | `TotpMultiFactorGenerator` | Firebase v10+ |

---

## 1. Check MFA Enrollment Status

```ts
// src/services/mfaService.ts
import {
  multiFactor, PhoneAuthProvider, PhoneMultiFactorGenerator,
  TotpMultiFactorGenerator, TotpSecret,
  RecaptchaVerifier, type User, type MultiFactorError,
} from 'firebase/auth'
import { auth } from '@/lib/firebase'

export function getMFAStatus(user: User) {
  const enrolled = multiFactor(user).enrolledFactors
  return {
    enrolled,
    hasPhone: enrolled.some(f => f.factorId === PhoneMultiFactorGenerator.FACTOR_ID),
    hasTotp:  enrolled.some(f => f.factorId === TotpMultiFactorGenerator.FACTOR_ID),
    count:    enrolled.length,
  }
}
```

---

## 2. Enroll TOTP (Authenticator App)

```ts
export async function startTotpEnrollment(user: User): Promise<{ secret: TotpSecret; qrCodeUrl: string }> {
  const mfaUser  = multiFactor(user)
  const session  = await mfaUser.getSession()
  const secret   = await TotpMultiFactorGenerator.generateSecret(session)
  const qrCodeUrl = secret.generateQrCodeUrl(user.email ?? 'user', 'YourApp')
  return { secret, qrCodeUrl }
}

export async function completeTotpEnrollment(user: User, secret: TotpSecret, otp: string, displayName = 'Authenticator App') {
  const mfaUser   = multiFactor(user)
  const credential = TotpMultiFactorGenerator.assertionForEnrollment(secret, otp)
  await mfaUser.enroll(credential, displayName)
}
```

---

## 3. Enroll SMS

```ts
export async function startSmsEnrollment(user: User, phoneNumber: string, containerId: string) {
  const mfaUser  = multiFactor(user)
  const session  = await mfaUser.getSession()
  const verifier = new RecaptchaVerifier(auth, containerId, { size: 'invisible' })
  const provider = new PhoneAuthProvider(auth)
  const verificationId = await provider.verifyPhoneNumber({ phoneNumber, session }, verifier)
  return verificationId
}

export async function completeSmsEnrollment(user: User, verificationId: string, otp: string, displayName = 'Phone') {
  const mfaUser   = multiFactor(user)
  const credential = PhoneAuthProvider.credential(verificationId, otp)
  const assertion  = PhoneMultiFactorGenerator.assertion(credential)
  await mfaUser.enroll(assertion, displayName)
}
```

---

## 4. Handle MFA Challenge on Login

```ts
// src/lib/mfaChallenge.ts
import {
  getMultiFactorResolver, PhoneAuthProvider, PhoneMultiFactorGenerator,
  TotpMultiFactorGenerator, RecaptchaVerifier, type MultiFactorError,
} from 'firebase/auth'
import { auth } from '@/lib/firebase'

export async function resolveMfaWithTotp(error: MultiFactorError, otp: string) {
  const resolver   = getMultiFactorResolver(auth, error)
  const assertion  = TotpMultiFactorGenerator.assertionForSignIn(
    resolver.hints[0].uid, otp
  )
  return resolver.resolveSignIn(assertion)
}

export async function startMfaSmsChallenge(error: MultiFactorError, containerId: string) {
  const resolver   = getMultiFactorResolver(auth, error)
  const verifier   = new RecaptchaVerifier(auth, containerId, { size: 'invisible' })
  const phoneHint  = resolver.hints.find(h => h.factorId === PhoneMultiFactorGenerator.FACTOR_ID)
  if (!phoneHint) throw new Error('No phone factor enrolled')
  const provider   = new PhoneAuthProvider(auth)
  const verificationId = await provider.verifyPhoneNumber({ multiFactorHint: phoneHint, session: resolver.session }, verifier)
  return { verificationId, resolver }
}

export async function resolveMfaWithSms(resolver: any, verificationId: string, otp: string) {
  const credential = PhoneAuthProvider.credential(verificationId, otp)
  const assertion  = PhoneMultiFactorGenerator.assertion(credential)
  return resolver.resolveSignIn(assertion)
}
```

---

## 5. MFA-Aware Login Flow

```tsx
// src/features/auth/components/LoginForm/LoginForm.tsx (MFA additions)
import { FirebaseError } from 'firebase/app'
import { startMfaSmsChallenge, resolveMfaWithSms, resolveMfaWithTotp } from '@/lib/mfaChallenge'
import type { MultiFactorError } from 'firebase/auth'

// In the submit handler:
const onSubmit = async (data: LoginForm) => {
  try {
    await signIn(data.email, data.password)
    router.push('/dashboard')
  } catch (e) {
    const err = e as FirebaseError
    if (err.code === 'auth/multi-factor-auth-required') {
      setMfaError(err as MultiFactorError)
      setShowMfaDialog(true)
    } else {
      setError('root', { message: mapAuthError(err) })
    }
  }
}
```

```tsx
// src/features/auth/components/MfaDialog/MfaDialog.tsx
'use client'
import { useState } from 'react'
import * as Dialog from '@radix-ui/react-dialog'
import { TextField } from '@/components/atoms/TextField'
import { Button } from '@/components/atoms/Button'
import { resolveMfaWithTotp, startMfaSmsChallenge, resolveMfaWithSms } from '@/lib/mfaChallenge'
import type { MultiFactorError } from 'firebase/auth'
import { useRouter } from 'next/navigation'

export function MfaDialog({ error, onClose }: { error: MultiFactorError; onClose: () => void }) {
  const [otp, setOtp] = useState('')
  const [loading, setLoading] = useState(false)
  const [err, setErr] = useState('')
  const router = useRouter()

  const verify = async () => {
    setLoading(true)
    setErr('')
    try {
      await resolveMfaWithTotp(error, otp)
      router.push('/dashboard')
    } catch {
      setErr('Invalid code. Please try again.')
    } finally {
      setLoading(false)
    }
  }

  return (
    <Dialog.Root open onOpenChange={onClose}>
      <Dialog.Portal>
        <Dialog.Overlay className="fixed inset-0 bg-black/50 z-40" />
        <Dialog.Content className="fixed z-50 top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 bg-surface rounded-2xl p-6 w-80 shadow-elevation3">
          <Dialog.Title className="text-headline-small mb-2">Two-factor verification</Dialog.Title>
          <Dialog.Description className="text-body-medium text-on-surface-variant mb-4">
            Enter the 6-digit code from your authenticator app.
          </Dialog.Description>
          <div id="recaptcha-mfa" />
          <TextField label="Verification code" value={otp} onChange={e => setOtp(e.target.value)} maxLength={6} inputMode="numeric" />
          {err && <p className="text-error text-body-small mt-1">{err}</p>}
          <div className="flex justify-end gap-3 mt-6">
            <Button variant="text" onClick={onClose}>Cancel</Button>
            <Button onClick={verify} loading={loading}>Verify</Button>
          </div>
        </Dialog.Content>
      </Dialog.Portal>
    </Dialog.Root>
  )
}
```

---

## 6. MFA Settings Page

```tsx
// src/features/settings/components/MFASettings/MFASettings.tsx
import { getMFAStatus } from '@/services/mfaService'
import { useAuthStore } from '@/stores/authStore'
import { Shield, ShieldCheck } from 'lucide-react'
import { Button } from '@/components/atoms/Button'
import { auth } from '@/lib/firebase'

export function MFASettings() {
  const user = auth.currentUser
  if (!user) return null
  const { hasTotp, hasPhone, count } = getMFAStatus(user)

  return (
    <div className="flex flex-col gap-4">
      <div className="flex items-center gap-3 p-4 rounded-xl border border-outline-variant">
        {count > 0 ? <ShieldCheck className="h-6 w-6 text-success" /> : <Shield className="h-6 w-6 text-on-surface-variant" />}
        <div className="flex-1">
          <p className="text-body-large font-medium">{count > 0 ? `${count} factor(s) enrolled` : 'No MFA enrolled'}</p>
          <p className="text-body-small text-on-surface-variant">
            {count > 0 ? 'Your account is protected with MFA.' : 'Add a second factor to secure your account.'}
          </p>
        </div>
      </div>
      {!hasTotp && <Button variant="outlined" onClick={() => { /* open TOTP enroll modal */ }}>Add authenticator app</Button>}
      {!hasPhone && <Button variant="outlined" onClick={() => { /* open SMS enroll modal */ }}>Add phone number</Button>}
    </div>
  )
}
```

---

## Checklist

- [ ] TOTP enrollment generates QR code — test with Google Authenticator.
- [ ] SMS enrollment uses invisible reCAPTCHA.
- [ ] Login catches `auth/multi-factor-auth-required` and shows MFA dialog.
- [ ] MFA dialog handles both TOTP and SMS flows.
- [ ] Unenroll only after re-authentication (`requires-recent-login`).
- [ ] MFA settings page shows enrolled factors and allows adding/removing.
- [ ] Admin can require MFA for all users — checked server-side in Cloud Function.
