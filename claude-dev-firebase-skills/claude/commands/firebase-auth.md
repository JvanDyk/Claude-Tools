# Skill: firebase-auth

You are a Firebase expert setting up and hardening Firebase Authentication for a multi-tenant web application.

---

## Installation & Initialisation

```bash
npm install firebase
```

```ts
// src/lib/firebase.ts
import { initializeApp, getApps } from 'firebase/app'
import { getAuth, connectAuthEmulator } from 'firebase/auth'
import { env } from '@/lib/env'

const firebaseConfig = {
  apiKey:            env.NEXT_PUBLIC_FIREBASE_API_KEY,
  authDomain:        env.NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN,
  projectId:         env.NEXT_PUBLIC_FIREBASE_PROJECT_ID,
  storageBucket:     env.NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET,
  messagingSenderId: env.NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID,
  appId:             env.NEXT_PUBLIC_FIREBASE_APP_ID,
}

const app = getApps().length ? getApps()[0] : initializeApp(firebaseConfig)
export const auth = getAuth(app)

if (process.env.NODE_ENV === 'development') {
  try { connectAuthEmulator(auth, 'http://127.0.0.1:9099', { disableWarnings: true }) } catch {}
}

export { app }
```

---

## Auth State Listener (bootstrap)

```ts
// src/lib/authListener.ts
import { onAuthStateChanged } from 'firebase/auth'
import { auth } from '@/lib/firebase'
import { useAuthStore } from '@/stores/authStore'
import { fetchUserClaims } from '@/services/authService'

export function initAuthListener() {
  return onAuthStateChanged(auth, async (firebaseUser) => {
    const { setUser, setLoading } = useAuthStore.getState()
    if (firebaseUser) {
      const tokenResult = await firebaseUser.getIdTokenResult(true)
      setUser({
        uid:        firebaseUser.uid,
        email:      firebaseUser.email ?? '',
        displayName:firebaseUser.displayName ?? '',
        photoURL:   firebaseUser.photoURL ?? '',
        tenantId:   (tokenResult.claims.tenantId as string) ?? '',
        roles:      (tokenResult.claims.roles as string[]) ?? [],
        emailVerified: firebaseUser.emailVerified,
      })
    } else {
      setUser(null)
    }
    setLoading(false)
  })
}
```

Call in root layout: `useEffect(() => initAuthListener(), [])`.

---

## Auth Service

```ts
// src/services/authService.ts
import {
  signInWithEmailAndPassword,
  createUserWithEmailAndPassword,
  signOut,
  sendPasswordResetEmail,
  sendEmailVerification,
  updateProfile,
  GoogleAuthProvider,
  signInWithPopup,
  PhoneAuthProvider,
  signInWithPhoneNumber,
  RecaptchaVerifier,
  type User,
} from 'firebase/auth'
import { auth } from '@/lib/firebase'
import { FirebaseError } from 'firebase/app'
import { mapAuthError } from '@/lib/firebaseErrors'

export async function signIn(email: string, password: string) {
  try {
    const cred = await signInWithEmailAndPassword(auth, email, password)
    return cred.user
  } catch (e) {
    throw new Error(mapAuthError(e as FirebaseError))
  }
}

export async function register(email: string, password: string, displayName: string) {
  const cred = await createUserWithEmailAndPassword(auth, email, password)
  await updateProfile(cred.user, { displayName })
  await sendEmailVerification(cred.user)
  return cred.user
}

export async function signInWithGoogle() {
  const provider = new GoogleAuthProvider()
  provider.addScope('profile')
  provider.addScope('email')
  const cred = await signInWithPopup(auth, provider)
  return cred.user
}

export async function logout() {
  await signOut(auth)
}

export async function resetPassword(email: string) {
  await sendPasswordResetEmail(auth, email)
}

export async function sendOtp(phoneNumber: string, containerId: string): Promise<string> {
  const verifier = new RecaptchaVerifier(auth, containerId, { size: 'invisible' })
  const result = await signInWithPhoneNumber(auth, phoneNumber, verifier)
  return result.verificationId
}
```

---

## Custom Claims (set via Admin SDK in Cloud Function)

```ts
// functions/src/setUserRole.ts
import * as admin from 'firebase-admin'

export async function setUserClaims(uid: string, tenantId: string, roles: string[]) {
  await admin.auth().setCustomUserClaims(uid, { tenantId, roles })
}
```

Force token refresh on client after claim update:
```ts
await auth.currentUser?.getIdToken(true)
```

---

## Security Rules (Firestore — auth checks)

```javascript
// firestore.rules — auth helper functions
function isSignedIn() {
  return request.auth != null;
}

function hasTenant(tenantId) {
  return request.auth.token.tenantId == tenantId;
}

function hasRole(role) {
  return role in request.auth.token.roles;
}

function isOwner(uid) {
  return request.auth.uid == uid;
}
```

---

## Checklist

- [ ] `initAuthListener` called once at app root.
- [ ] Auth emulator connected in `development` env only.
- [ ] `getIdTokenResult(true)` forces refresh on custom claim changes.
- [ ] All auth errors mapped through `mapAuthError` (see `/firebase-error-handling`).
- [ ] Email verification sent on registration.
- [ ] Google, email/password, and phone providers implemented.
- [ ] Custom claims include `tenantId` and `roles` array.
- [ ] reCAPTCHA invisible verifier used for phone auth.
