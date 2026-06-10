# Skill: payments-stripe

You are a payments engineer integrating Stripe with Firebase for subscription billing, one-time payments, and webhook processing.

---

## Architecture

```
Client                    Firebase Functions         Stripe
  │                             │                       │
  ├─ Create checkout ──────────►│─── createSession ────►│
  │◄── session URL ─────────────│◄── session obj ───────│
  │
  ├─ Redirect to Stripe Checkout
  │
  │                             │◄── webhook events ────│
  │                             ├─ Update Firestore ──►
  │◄── Real-time update (Firestore listener)
```

**Never** call Stripe API from the client. Always via Cloud Functions.

---

## Setup

```bash
npm install stripe  # in functions/
npm install @stripe/stripe-js  # in web app
```

---

## 1. Cloud Function — Create Checkout Session

```ts
// functions/src/payments/createCheckoutSession.ts
import { onRequest } from 'firebase-functions/v2/https'
import { defineSecret } from 'firebase-functions/params'
import Stripe from 'stripe'
import express from 'express'
import { requireAuth } from '../middleware/auth'
import { corsMiddleware } from '../middleware/cors'
import { db } from '../lib/admin'

const stripeSecret = defineSecret('STRIPE_SECRET_KEY')

const app = express()
app.use(corsMiddleware)
app.use(requireAuth)

app.post('/checkout', async (req, res) => {
  const stripe = new Stripe(stripeSecret.value(), { apiVersion: '2024-09-30.acacia' })
  const { priceId, successUrl, cancelUrl } = req.body
  const uid      = res.locals.user.uid as string
  const tenantId = res.locals.user.tenantId as string
  const email    = res.locals.user.email as string

  // Get or create Stripe customer
  let customerId: string
  const customerSnap = await db.doc(`tenants/${tenantId}/users/${uid}/billing/stripe`).get()
  if (customerSnap.exists) {
    customerId = customerSnap.data()!.customerId
  } else {
    const customer = await stripe.customers.create({ email, metadata: { uid, tenantId } })
    customerId = customer.id
    await db.doc(`tenants/${tenantId}/users/${uid}/billing/stripe`).set({ customerId })
  }

  const session = await stripe.checkout.sessions.create({
    customer: customerId,
    mode: 'subscription',
    line_items: [{ price: priceId, quantity: 1 }],
    success_url: `${successUrl}?session_id={CHECKOUT_SESSION_ID}`,
    cancel_url: cancelUrl,
    metadata: { uid, tenantId },
    subscription_data: { metadata: { uid, tenantId } },
  })

  res.json({ data: { url: session.url } })
})

export const paymentsApi = onRequest({ secrets: [stripeSecret], region: 'us-central1' }, app)
```

---

## 2. Stripe Webhook Handler

```ts
// functions/src/payments/stripeWebhook.ts
import { onRequest } from 'firebase-functions/v2/https'
import { defineSecret } from 'firebase-functions/params'
import Stripe from 'stripe'
import { db } from '../lib/admin'

const stripeSecret        = defineSecret('STRIPE_SECRET_KEY')
const stripeWebhookSecret = defineSecret('STRIPE_WEBHOOK_SECRET')

export const stripeWebhook = onRequest(
  { secrets: [stripeSecret, stripeWebhookSecret], region: 'us-central1', rawBody: true },
  async (req, res) => {
    const stripe = new Stripe(stripeSecret.value(), { apiVersion: '2024-09-30.acacia' })
    let event: Stripe.Event

    try {
      event = stripe.webhooks.constructEvent(
        req.rawBody!, req.headers['stripe-signature']!, stripeWebhookSecret.value()
      )
    } catch {
      return res.status(400).send('Webhook signature verification failed')
    }

    const { uid, tenantId } = (event.data.object as any).metadata ?? {}
    if (!uid || !tenantId) return res.json({ received: true })

    switch (event.type) {
      case 'customer.subscription.created':
      case 'customer.subscription.updated': {
        const sub = event.data.object as Stripe.Subscription
        await db.doc(`tenants/${tenantId}/users/${uid}/billing/subscription`).set({
          status:           sub.status,
          priceId:          sub.items.data[0]?.price.id,
          currentPeriodEnd: new Date(sub.current_period_end * 1000),
          cancelAtPeriodEnd:sub.cancel_at_period_end,
          updatedAt:        new Date(),
        }, { merge: true })
        // Update tenant plan
        await db.doc(`tenants/${tenantId}`).update({ plan: sub.status === 'active' ? 'pro' : 'free' })
        break
      }
      case 'customer.subscription.deleted': {
        await db.doc(`tenants/${tenantId}/users/${uid}/billing/subscription`).update({ status: 'canceled' })
        await db.doc(`tenants/${tenantId}`).update({ plan: 'free' })
        break
      }
      case 'invoice.payment_failed': {
        await db.doc(`tenants/${tenantId}/users/${uid}/billing/subscription`).update({
          status: 'past_due', updatedAt: new Date(),
        })
        break
      }
    }

    res.json({ received: true })
  }
)
```

---

## 3. Billing Service (Frontend)

```ts
// src/services/billingService.ts
import { api } from '@/lib/apiClient'

export async function createCheckoutSession(priceId: string): Promise<{ url: string }> {
  const origin = window.location.origin
  return api.post('/paymentsApi/checkout', {
    priceId,
    successUrl: `${origin}/billing/success`,
    cancelUrl:  `${origin}/billing`,
  })
}

export async function createPortalSession(): Promise<{ url: string }> {
  return api.post('/paymentsApi/portal', {})
}
```

---

## 4. Subscription Hook

```ts
// src/hooks/useSubscription.ts
import { doc, onSnapshot } from 'firebase/firestore'
import { useEffect, useState } from 'react'
import { db } from '@/lib/firebase'
import { useAuthStore } from '@/stores/authStore'
import { useTenantStore } from '@/stores/tenantStore'

interface Subscription { status: string; priceId: string; currentPeriodEnd: Date; cancelAtPeriodEnd: boolean }

export function useSubscription() {
  const uid      = useAuthStore(s => s.user?.uid)
  const tenantId = useTenantStore(s => s.tenantId)
  const [sub, setSub] = useState<Subscription | null>(null)

  useEffect(() => {
    if (!uid || !tenantId) return
    return onSnapshot(
      doc(db, `tenants/${tenantId}/users/${uid}/billing/subscription`),
      snap => setSub(snap.exists() ? snap.data() as Subscription : null),
    )
  }, [uid, tenantId])

  const isPro    = sub?.status === 'active'
  const isPastDue = sub?.status === 'past_due'

  return { subscription: sub, isPro, isPastDue }
}
```

---

## 5. Paywall Component

```tsx
// src/components/organisms/Paywall/Paywall.tsx
import { useSubscription } from '@/hooks/useSubscription'
import { Button } from '@/components/atoms/Button'
import { createCheckoutSession } from '@/services/billingService'
import { Lock } from 'lucide-react'

interface PaywallProps { children: React.ReactNode; feature?: string }

export function Paywall({ children, feature = 'this feature' }: PaywallProps) {
  const { isPro } = useSubscription()
  if (isPro) return <>{children}</>

  const upgrade = async () => {
    const { url } = await createCheckoutSession(process.env.NEXT_PUBLIC_PRO_PRICE_ID!)
    window.location.href = url
  }

  return (
    <div className="flex flex-col items-center gap-4 py-12 px-4 text-center">
      <div className="h-16 w-16 rounded-full bg-primary-container flex items-center justify-center">
        <Lock className="h-8 w-8 text-on-primary-container" />
      </div>
      <h3 className="text-title-large">Upgrade to access {feature}</h3>
      <p className="text-body-medium text-on-surface-variant max-w-sm">
        This feature is available on the Pro plan.
      </p>
      <Button onClick={upgrade}>Upgrade to Pro</Button>
    </div>
  )
}
```

---

## Checklist

- [ ] Stripe secret keys in Firebase Secret Manager — never in env files.
- [ ] Webhook signature verified with `stripe.webhooks.constructEvent`.
- [ ] Customer created once per user — stored in Firestore.
- [ ] Subscription status updated via webhook only — not optimistically.
- [ ] Plan field on tenant document updated when subscription changes.
- [ ] `Paywall` component wraps all Pro-only features.
- [ ] Stripe Customer Portal wired to billing settings page.
- [ ] `invoice.payment_failed` marks subscription `past_due` and notifies user.
