# Skill: auth-flows

You are a senior full-stack engineer implementing all authentication user flows for a React/Next.js + Firebase application.

---

## Flows to Implement

1. Email/password registration with email verification
2. Email/password login
3. Forgot password (email reset link)
4. Email OTP / phone OTP
5. Google OAuth (popup)
6. Token refresh & session persistence
7. Logout
8. Protected route guard

---

## 1. Registration Flow

```tsx
// src/features/auth/components/RegisterForm/RegisterForm.tsx
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'
import { register as firebaseRegister } from '@/services/authService'
import { TextField } from '@/components/atoms/TextField'
import { Button } from '@/components/atoms/Button'
import { useRouter } from 'next/navigation'

const RegisterSchema = z.object({
  displayName: z.string().min(2, 'Name must be at least 2 characters'),
  email:       z.string().email('Invalid email'),
  password:    z.string().min(8, 'Password must be at least 8 characters')
    .regex(/[A-Z]/, 'Must contain uppercase')
    .regex(/[0-9]/, 'Must contain number'),
  confirm:     z.string(),
}).refine(d => d.password === d.confirm, { message: 'Passwords do not match', path: ['confirm'] })

type RegisterForm = z.infer<typeof RegisterSchema>

export function RegisterForm() {
  const router = useRouter()
  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm<RegisterForm>({
    resolver: zodResolver(RegisterSchema),
  })

  const onSubmit = async (data: RegisterForm) => {
    await firebaseRegister(data.email, data.password, data.displayName)
    router.push('/verify-email')
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="flex flex-col gap-4">
      <TextField label="Full name"     error={errors.displayName?.message} {...register('displayName')} />
      <TextField label="Email"         error={errors.email?.message}       {...register('email')} type="email" />
      <TextField label="Password"      error={errors.password?.message}    {...register('password')} type="password" />
      <TextField label="Confirm"       error={errors.confirm?.message}     {...register('confirm')} type="password" />
      <Button type="submit" loading={isSubmitting}>Create account</Button>
    </form>
  )
}
```

---

## 2. Login Flow

```tsx
// src/features/auth/components/LoginForm/LoginForm.tsx
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'
import { signIn, signInWithGoogle } from '@/services/authService'
import { useRouter } from 'next/navigation'
import { TextField } from '@/components/atoms/TextField'
import { Button } from '@/components/atoms/Button'
import { GoogleIcon } from '@/components/atoms/Icon'

const LoginSchema = z.object({
  email:    z.string().email(),
  password: z.string().min(1, 'Password required'),
})

type LoginForm = z.infer<typeof LoginSchema>

export function LoginForm() {
  const router = useRouter()
  const { register, handleSubmit, formState: { errors, isSubmitting }, setError } =
    useForm<LoginForm>({ resolver: zodResolver(LoginSchema) })

  const onSubmit = async (data: LoginForm) => {
    try {
      await signIn(data.email, data.password)
      router.push('/dashboard')
    } catch (e) {
      setError('root', { message: (e as Error).message })
    }
  }

  const handleGoogle = async () => {
    try {
      await signInWithGoogle()
      router.push('/dashboard')
    } catch (e) {
      setError('root', { message: (e as Error).message })
    }
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="flex flex-col gap-4">
      <TextField label="Email"    error={errors.email?.message}    {...register('email')} type="email" />
      <TextField label="Password" error={errors.password?.message} {...register('password')} type="password" />
      {errors.root && <p className="text-error text-body-small">{errors.root.message}</p>}
      <a href="/forgot-password" className="text-primary text-label-medium self-end">Forgot password?</a>
      <Button type="submit" loading={isSubmitting}>Sign in</Button>
      <div className="flex items-center gap-2">
        <hr className="flex-1 border-outline-variant" /><span className="text-label-small text-on-surface-variant">or</span><hr className="flex-1 border-outline-variant" />
      </div>
      <Button type="button" variant="outlined" onClick={handleGoogle}>
        <GoogleIcon className="h-5 w-5" /> Continue with Google
      </Button>
    </form>
  )
}
```

---

## 3. Forgot Password Flow

```tsx
// src/features/auth/components/ForgotPasswordForm/ForgotPasswordForm.tsx
import { useState } from 'react'
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'
import { resetPassword } from '@/services/authService'
import { TextField } from '@/components/atoms/TextField'
import { Button } from '@/components/atoms/Button'

const Schema = z.object({ email: z.string().email() })
type Form = z.infer<typeof Schema>

export function ForgotPasswordForm() {
  const [sent, setSent] = useState(false)
  const { register, handleSubmit, formState: { errors, isSubmitting } } =
    useForm<Form>({ resolver: zodResolver(Schema) })

  const onSubmit = async (data: Form) => {
    await resetPassword(data.email)
    setSent(true)
  }

  if (sent) return (
    <div className="text-center">
      <p className="text-body-large">Check your inbox — a reset link has been sent.</p>
    </div>
  )

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="flex flex-col gap-4">
      <TextField label="Email" error={errors.email?.message} {...register('email')} type="email" />
      <Button type="submit" loading={isSubmitting}>Send reset link</Button>
    </form>
  )
}
```

---

## 4. Phone OTP Flow

```tsx
// src/features/auth/components/PhoneOtpForm/PhoneOtpForm.tsx
import { useState, useRef } from 'react'
import { sendOtp } from '@/services/authService'
import { PhoneAuthProvider, signInWithCredential } from 'firebase/auth'
import { auth } from '@/lib/firebase'
import { TextField } from '@/components/atoms/TextField'
import { Button } from '@/components/atoms/Button'
import { useRouter } from 'next/navigation'

export function PhoneOtpForm() {
  const [phone, setPhone]           = useState('')
  const [otp, setOtp]               = useState('')
  const [verificationId, setVerId]  = useState<string | null>(null)
  const [error, setError]           = useState('')
  const router = useRouter()

  const sendCode = async () => {
    try {
      const vid = await sendOtp(phone, 'recaptcha-container')
      setVerId(vid)
    } catch (e) { setError((e as Error).message) }
  }

  const verifyCode = async () => {
    if (!verificationId) return
    try {
      const credential = PhoneAuthProvider.credential(verificationId, otp)
      await signInWithCredential(auth, credential)
      router.push('/dashboard')
    } catch (e) { setError((e as Error).message) }
  }

  return (
    <div className="flex flex-col gap-4">
      <div id="recaptcha-container" />
      {!verificationId ? (
        <>
          <TextField label="Phone number" value={phone} onChange={e => setPhone(e.target.value)} type="tel" />
          <Button onClick={sendCode}>Send OTP</Button>
        </>
      ) : (
        <>
          <TextField label="OTP code" value={otp} onChange={e => setOtp(e.target.value)} />
          <Button onClick={verifyCode}>Verify</Button>
        </>
      )}
      {error && <p className="text-error text-body-small">{error}</p>}
    </div>
  )
}
```

---

## 5. Email Verification Gate

```tsx
// src/components/organisms/EmailVerificationGate/EmailVerificationGate.tsx
import { sendEmailVerification } from 'firebase/auth'
import { auth } from '@/lib/firebase'
import { useAuthStore } from '@/stores/authStore'
import { Button } from '@/components/atoms/Button'

export function EmailVerificationGate({ children }: { children: React.ReactNode }) {
  const user = useAuthStore(s => s.user)
  if (!user || user.emailVerified) return <>{children}</>

  const resend = async () => {
    if (auth.currentUser) await sendEmailVerification(auth.currentUser)
  }

  return (
    <div className="flex flex-col items-center gap-4 p-8 text-center">
      <h2 className="text-headline-small">Verify your email</h2>
      <p className="text-body-medium text-on-surface-variant">
        We sent a verification link to <strong>{user.email}</strong>.
      </p>
      <Button variant="tonal" onClick={resend}>Resend email</Button>
    </div>
  )
}
```

---

## Route Map

| Route | Component | Guard |
|---|---|---|
| `/login` | LoginForm | Redirect to /dashboard if authed |
| `/register` | RegisterForm | Redirect to /dashboard if authed |
| `/forgot-password` | ForgotPasswordForm | Public |
| `/verify-email` | EmailVerificationGate | Requires auth, not verified |
| `/login/phone` | PhoneOtpForm | Public |
| `/dashboard` | DashboardPage | Requires auth + verified |

---

## Checklist

- [ ] All form fields validated with Zod schema before submission.
- [ ] Root-level errors displayed below form.
- [ ] Email verification gate wraps all protected pages.
- [ ] OTP `recaptcha-container` div present on phone auth page.
- [ ] Google sign-in uses `signInWithPopup` (not redirect on web).
- [ ] Successful auth always redirects — never stays on auth page.
- [ ] Auth loading state prevents flash of wrong content.
