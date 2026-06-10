# Skill: email-service

You are an engineer implementing transactional email for a Firebase application using SendGrid (or Resend) triggered from Cloud Functions.

---

## Library Choice

| Provider | When to use |
|---|---|
| **Resend** | Modern API, React Email templates, easier DX |
| **SendGrid** | Enterprise volume, deliverability, IP warm-up |

Both patterns shown below — pick one.

---

## Setup

```bash
cd functions
npm install resend         # or: npm install @sendgrid/mail
npm install react-email @react-email/components   # for template rendering
```

---

## 1. Email Service (Resend)

```ts
// functions/src/services/emailService.ts
import { Resend } from 'resend'
import { defineSecret } from 'firebase-functions/params'
import { renderAsync } from '@react-email/render'

const resendKey = defineSecret('RESEND_API_KEY')

export function getEmailService() {
  return new Resend(resendKey.value())
}

export async function sendEmail({
  to, subject, template, from = 'noreply@yourapp.com',
}: {
  to: string | string[]
  subject: string
  template: React.ReactElement
  from?: string
}) {
  const resend = getEmailService()
  const html = await renderAsync(template)
  const { error } = await resend.emails.send({ from, to, subject, html })
  if (error) throw new Error(`Email send failed: ${error.message}`)
}
```

---

## 2. Email Templates (React Email)

```tsx
// functions/src/emails/WelcomeEmail.tsx
import {
  Html, Head, Body, Container, Section, Text, Button, Hr, Img,
} from '@react-email/components'

interface WelcomeEmailProps { name: string; actionUrl: string }

export function WelcomeEmail({ name, actionUrl }: WelcomeEmailProps) {
  return (
    <Html>
      <Head />
      <Body style={{ backgroundColor: '#FFFBFE', fontFamily: 'Roboto, sans-serif' }}>
        <Container style={{ maxWidth: '600px', margin: '0 auto', padding: '40px 20px' }}>
          <Section>
            <Text style={{ fontSize: '28px', fontWeight: '700', color: '#1C1B1F' }}>
              Welcome, {name}!
            </Text>
            <Text style={{ fontSize: '16px', color: '#49454F', lineHeight: '1.5' }}>
              We're excited to have you on board. Get started by verifying your email.
            </Text>
          </Section>
          <Section style={{ textAlign: 'center', margin: '32px 0' }}>
            <Button
              href={actionUrl}
              style={{
                backgroundColor: '#6750A4', color: '#FFFFFF',
                padding: '12px 32px', borderRadius: '100px',
                fontSize: '14px', fontWeight: '500', textDecoration: 'none',
              }}
            >
              Verify Email
            </Button>
          </Section>
          <Hr style={{ borderColor: '#CAC4D0' }} />
          <Text style={{ fontSize: '12px', color: '#79747E', textAlign: 'center' }}>
            If you didn't create an account, you can safely ignore this email.
          </Text>
        </Container>
      </Body>
    </Html>
  )
}
```

```tsx
// functions/src/emails/PasswordResetEmail.tsx
import { Html, Head, Body, Container, Section, Text, Button, Hr } from '@react-email/components'

export function PasswordResetEmail({ name, resetUrl }: { name: string; resetUrl: string }) {
  return (
    <Html>
      <Head />
      <Body style={{ backgroundColor: '#FFFBFE', fontFamily: 'Roboto, sans-serif' }}>
        <Container style={{ maxWidth: '600px', margin: '0 auto', padding: '40px 20px' }}>
          <Text style={{ fontSize: '24px', fontWeight: '700', color: '#1C1B1F' }}>
            Reset your password
          </Text>
          <Text style={{ color: '#49454F', lineHeight: '1.5' }}>
            Hi {name}, we received a request to reset your password. Click the button below. This link expires in 1 hour.
          </Text>
          <Section style={{ textAlign: 'center', margin: '32px 0' }}>
            <Button href={resetUrl} style={{ backgroundColor: '#6750A4', color: '#FFF', padding: '12px 32px', borderRadius: '100px', textDecoration: 'none' }}>
              Reset Password
            </Button>
          </Section>
          <Hr style={{ borderColor: '#CAC4D0' }} />
          <Text style={{ fontSize: '12px', color: '#79747E' }}>If you didn't request this, ignore this email.</Text>
        </Container>
      </Body>
    </Html>
  )
}
```

---

## 3. Trigger Emails from Firestore Triggers

```ts
// functions/src/triggers/onUserCreate.ts
import { auth } from 'firebase-functions/v2'
import { sendEmail } from '../services/emailService'
import { WelcomeEmail } from '../emails/WelcomeEmail'
import { defineSecret } from 'firebase-functions/params'

const resendKey = defineSecret('RESEND_API_KEY')

export const onUserCreate = auth.user().onCreate(async (user) => {
  if (!user.email) return
  await sendEmail({
    to: user.email,
    subject: 'Welcome to YourApp!',
    template: WelcomeEmail({
      name: user.displayName ?? user.email,
      actionUrl: `https://yourapp.com/verify-email`,
    }),
  })
})
```

---

## 4. Email Queue (Firestore Extension pattern)

For high-volume sending, use the **Trigger Email from Firestore** Firebase Extension:

```ts
// Write to the mail collection — the extension picks it up
async function queueEmail(to: string, template: string, data: Record<string, unknown>) {
  const db = admin.firestore()
  await db.collection('mail').add({
    to,
    template: { name: template, data },
    createdAt: new Date(),
  })
}
```

---

## 5. Email Types to Implement

| Email | Trigger |
|---|---|
| Welcome + verify | User registration |
| Password reset | `sendPasswordResetEmail` action |
| Email changed | Auth provider `updateEmail` |
| New device login | Auth trigger (cloud function) |
| Subscription activated | Stripe webhook |
| Subscription cancelled | Stripe webhook |
| Payment failed | Stripe webhook |
| Invitation | User action (invite member) |
| OTP code (custom) | Auth trigger |

---

## Checklist

- [ ] `RESEND_API_KEY` (or `SENDGRID_API_KEY`) in Firebase Secret Manager.
- [ ] Email templates rendered with `react-email` — not raw HTML strings.
- [ ] From address is a verified domain in Resend/SendGrid dashboard.
- [ ] Welcome email sent on user creation.
- [ ] Password reset email uses Firebase built-in link, not custom.
- [ ] All email sends are in Cloud Functions — never from client.
- [ ] Email send errors logged but never throw and crash auth/payment flows.
- [ ] Unsubscribe link present in all marketing-adjacent emails.
