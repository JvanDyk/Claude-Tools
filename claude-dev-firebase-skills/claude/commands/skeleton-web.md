# Skill: skeleton-web

You are a senior engineer writing the complete skeleton file tree for the `apps/web` Next.js application. Every file listed below must be created with working, non-placeholder content — stubs that compile, lint-clean, and pass type-checking. Files depend on `@<scope>/shared` from the NX shared library.

---

## How to Use

Run this skill after `/nx-workspace` and `/skeleton-shared` have been applied. Replace `<scope>` with your org name (e.g. `acme`).

---

## Complete File Tree

```
apps/web/
├── project.json                     ← NX targets (from /nx-workspace)
├── next.config.ts
├── tailwind.config.ts
├── vitest.config.ts
├── tsconfig.json
├── .env.example
├── public/
│   ├── manifest.json
│   ├── firebase-messaging-sw.js
│   └── icons/                       ← placeholder: 72/96/128/144/152/192/384/512 px PNGs
│
└── src/
    ├── middleware.ts                 ← security: IP block, suspicious paths, rate limit
    │
    ├── app/
    │   ├── layout.tsx               ← root layout: Providers, fonts, OfflineBanner
    │   ├── not-found.tsx
    │   ├── error.tsx
    │   ├── (auth)/
    │   │   ├── layout.tsx           ← redirect if already authed
    │   │   ├── login/page.tsx
    │   │   ├── register/page.tsx
    │   │   ├── forgot-password/page.tsx
    │   │   ├── verify-email/page.tsx
    │   │   └── accept-invite/page.tsx
    │   ├── (protected)/
    │   │   ├── layout.tsx           ← AuthGuard + EmailVerificationGate + OnboardingGate
    │   │   ├── dashboard/page.tsx
    │   │   ├── settings/
    │   │   │   ├── page.tsx
    │   │   │   ├── profile/page.tsx
    │   │   │   ├── security/page.tsx
    │   │   │   ├── notifications/page.tsx
    │   │   │   └── billing/page.tsx
    │   │   ├── members/
    │   │   │   └── page.tsx
    │   │   └── admin/
    │   │       ├── layout.tsx       ← requirePermission('settings:manage')
    │   │       └── page.tsx
    │   └── (marketing)/
    │       ├── layout.tsx
    │       ├── page.tsx             ← landing page
    │       ├── pricing/page.tsx
    │       └── blog/
    │           ├── page.tsx
    │           └── [slug]/page.tsx
    │
    ├── components/
    │   ├── atoms/
    │   │   ├── Alert/
    │   │   │   ├── Alert.tsx
    │   │   │   ├── Alert.test.tsx
    │   │   │   └── index.ts
    │   │   ├── Avatar/
    │   │   │   ├── Avatar.tsx
    │   │   │   ├── Avatar.test.tsx
    │   │   │   └── index.ts
    │   │   ├── Badge/
    │   │   │   ├── Badge.tsx
    │   │   │   ├── Badge.test.tsx
    │   │   │   └── index.ts
    │   │   ├── Button/
    │   │   │   ├── Button.tsx
    │   │   │   ├── Button.test.tsx
    │   │   │   └── index.ts
    │   │   ├── Card/
    │   │   │   ├── Card.tsx
    │   │   │   ├── Card.test.tsx
    │   │   │   └── index.ts
    │   │   ├── Checkbox/
    │   │   │   ├── Checkbox.tsx
    │   │   │   ├── Checkbox.test.tsx
    │   │   │   └── index.ts
    │   │   ├── Chip/
    │   │   │   ├── Chip.tsx
    │   │   │   ├── Chip.test.tsx
    │   │   │   └── index.ts
    │   │   ├── Divider/
    │   │   │   ├── Divider.tsx
    │   │   │   └── index.ts
    │   │   ├── FAB/
    │   │   │   ├── FAB.tsx
    │   │   │   └── index.ts
    │   │   ├── JsonLd/
    │   │   │   ├── JsonLd.tsx
    │   │   │   └── index.ts
    │   │   ├── PermissionGate/
    │   │   │   ├── PermissionGate.tsx
    │   │   │   ├── PermissionGate.test.tsx
    │   │   │   └── index.ts
    │   │   ├── Progress/
    │   │   │   ├── LinearProgress.tsx
    │   │   │   └── index.ts
    │   │   ├── Select/
    │   │   │   ├── Select.tsx
    │   │   │   ├── Select.test.tsx
    │   │   │   └── index.ts
    │   │   ├── Skeleton/
    │   │   │   ├── Skeleton.tsx
    │   │   │   ├── SkeletonCard.tsx
    │   │   │   ├── SkeletonTable.tsx
    │   │   │   └── index.ts
    │   │   ├── Spinner/
    │   │   │   ├── Spinner.tsx
    │   │   │   └── index.ts
    │   │   ├── Switch/
    │   │   │   ├── Switch.tsx
    │   │   │   └── index.ts
    │   │   └── TextField/
    │   │       ├── TextField.tsx
    │   │       ├── TextField.test.tsx
    │   │       └── index.ts
    │   ├── molecules/
    │   │   ├── AnimatedList/
    │   │   │   ├── AnimatedList.tsx
    │   │   │   └── index.ts
    │   │   ├── BottomNavigation/
    │   │   │   ├── BottomNavigation.tsx
    │   │   │   └── index.ts
    │   │   ├── DiscoveryTooltip/
    │   │   │   ├── DiscoveryTooltip.tsx
    │   │   │   └── index.ts
    │   │   ├── Drawer/
    │   │   │   ├── Drawer.tsx
    │   │   │   └── index.ts
    │   │   ├── EmptyState/
    │   │   │   ├── EmptyState.tsx
    │   │   │   ├── EmptyState.test.tsx
    │   │   │   └── index.ts
    │   │   ├── ErrorState/
    │   │   │   ├── ErrorState.tsx
    │   │   │   └── index.ts
    │   │   ├── FileUploadField/
    │   │   │   ├── FileUploadField.tsx
    │   │   │   └── index.ts
    │   │   ├── LocaleSwitcher/
    │   │   │   ├── LocaleSwitcher.tsx
    │   │   │   └── index.ts
    │   │   ├── NavigationRail/
    │   │   │   ├── NavigationRail.tsx
    │   │   │   └── index.ts
    │   │   ├── RowActions/
    │   │   │   ├── RowActions.tsx
    │   │   │   └── index.ts
    │   │   ├── SearchBar/
    │   │   │   ├── SearchBar.tsx
    │   │   │   └── index.ts
    │   │   ├── StatCard/
    │   │   │   ├── StatCard.tsx
    │   │   │   └── index.ts
    │   │   └── Tabs/
    │   │       ├── Tabs.tsx
    │   │       └── index.ts
    │   ├── organisms/
    │   │   ├── AppBar/
    │   │   │   ├── AppBar.tsx
    │   │   │   └── index.ts
    │   │   ├── DataTable/
    │   │   │   ├── DataTable.tsx
    │   │   │   ├── DataTable.test.tsx
    │   │   │   └── index.ts
    │   │   ├── ErrorBoundary/
    │   │   │   ├── ErrorBoundary.tsx
    │   │   │   └── index.ts
    │   │   ├── MaintenanceGate/
    │   │   │   ├── MaintenanceGate.tsx
    │   │   │   └── index.ts
    │   │   ├── ModalProvider/
    │   │   │   ├── ModalProvider.tsx
    │   │   │   └── index.ts
    │   │   ├── OfflineBanner/
    │   │   │   ├── OfflineBanner.tsx
    │   │   │   └── index.ts
    │   │   ├── OnboardingGate/
    │   │   │   ├── OnboardingGate.tsx
    │   │   │   └── index.ts
    │   │   └── ToastProvider/
    │   │       ├── ToastProvider.tsx
    │   │       └── index.ts
    │   └── templates/
    │       ├── AuthTemplate/
    │       │   ├── AuthTemplate.tsx
    │       │   └── index.ts
    │       ├── DashboardTemplate/
    │       │   ├── DashboardTemplate.tsx
    │       │   └── index.ts
    │       └── MarketingTemplate/
    │           ├── MarketingTemplate.tsx
    │           └── index.ts
    │
    ├── features/
    │   ├── auth/
    │   │   ├── components/
    │   │   │   ├── LoginForm/
    │   │   │   │   ├── LoginForm.tsx
    │   │   │   │   ├── LoginForm.test.tsx
    │   │   │   │   └── index.ts
    │   │   │   ├── RegisterForm/
    │   │   │   │   ├── RegisterForm.tsx
    │   │   │   │   ├── RegisterForm.test.tsx
    │   │   │   │   └── index.ts
    │   │   │   ├── ForgotPasswordForm/
    │   │   │   │   ├── ForgotPasswordForm.tsx
    │   │   │   │   └── index.ts
    │   │   │   ├── PhoneOtpForm/
    │   │   │   │   ├── PhoneOtpForm.tsx
    │   │   │   │   └── index.ts
    │   │   │   └── MfaDialog/
    │   │   │       ├── MfaDialog.tsx
    │   │   │       └── index.ts
    │   │   ├── hooks/
    │   │   │   └── useAuthRedirect.ts
    │   │   ├── schemas/
    │   │   │   ├── loginSchema.ts
    │   │   │   └── registerSchema.ts
    │   │   └── index.ts
    │   │
    │   ├── dashboard/
    │   │   ├── components/
    │   │   │   └── DashboardOverview/
    │   │   │       ├── DashboardOverview.tsx
    │   │   │       └── index.ts
    │   │   ├── hooks/
    │   │   │   └── useDashboardStats.ts
    │   │   └── index.ts
    │   │
    │   ├── members/
    │   │   ├── components/
    │   │   │   ├── MemberList/
    │   │   │   │   ├── MemberList.tsx
    │   │   │   │   ├── MemberList.test.tsx
    │   │   │   │   └── index.ts
    │   │   │   ├── InviteForm/
    │   │   │   │   ├── InviteForm.tsx
    │   │   │   │   ├── InviteForm.test.tsx
    │   │   │   │   └── index.ts
    │   │   │   └── UserRoleEditor/
    │   │   │       ├── UserRoleEditor.tsx
    │   │   │       └── index.ts
    │   │   ├── hooks/
    │   │   │   ├── useMembers.ts
    │   │   │   ├── useMembers.test.ts
    │   │   │   └── queryKeys.ts
    │   │   ├── services/
    │   │   │   └── memberService.ts
    │   │   └── index.ts
    │   │
    │   ├── onboarding/
    │   │   ├── components/
    │   │   │   ├── OnboardingWizard/
    │   │   │   │   ├── OnboardingWizard.tsx
    │   │   │   │   └── index.ts
    │   │   │   └── steps/
    │   │   │       ├── ProfileSetupStep.tsx
    │   │   │       ├── WorkspaceStep.tsx
    │   │   │       └── InviteTeamStep.tsx
    │   │   ├── hooks/
    │   │   │   └── useOnboarding.ts
    │   │   └── index.ts
    │   │
    │   └── settings/
    │       ├── components/
    │       │   ├── ActiveSessions/
    │       │   │   ├── ActiveSessions.tsx
    │       │   │   └── index.ts
    │       │   ├── MFASettings/
    │       │   │   ├── MFASettings.tsx
    │       │   │   └── index.ts
    │       │   └── NotificationPrefs/
    │       │       ├── NotificationPrefs.tsx
    │       │       └── index.ts
    │       └── index.ts
    │
    ├── hooks/
    │   ├── useAsyncState.ts
    │   ├── useDebounce.ts
    │   ├── useDocument.ts
    │   ├── useCollection.ts
    │   ├── useFeatureFlag.ts
    │   ├── useIdleTimeout.ts
    │   ├── useInstallPrompt.ts
    │   ├── useOnlineStatus.ts
    │   ├── usePermission.ts
    │   ├── usePresence.ts
    │   ├── useReducedMotion.ts
    │   ├── useSubscription.ts
    │   └── useTheme.ts
    │
    ├── i18n/
    │   ├── routing.ts
    │   └── request.ts
    │
    ├── lib/
    │   ├── firebase.ts              ← canonical template (see /firebase-patterns)
    │   ├── authListener.ts
    │   ├── authPersistence.ts
    │   ├── applyTenantTheme.ts
    │   ├── idleTimer.ts
    │   ├── mfaChallenge.ts
    │   ├── motionVariants.ts
    │   ├── resolveTenant.ts
    │   ├── tokenRefresh.ts
    │   ├── httpClient.ts
    │   └── env.ts                   ← Zod env validation
    │
    ├── services/
    │   ├── authService.ts
    │   ├── billingService.ts
    │   ├── chatService.ts
    │   ├── fcmService.ts
    │   ├── firestoreService.ts
    │   ├── onboardingService.ts
    │   ├── presenceService.ts
    │   ├── remoteConfigService.ts
    │   ├── searchService.ts
    │   ├── storageService.ts
    │   └── tenantService.ts
    │
    ├── stores/
    │   ├── authStore.ts
    │   ├── modalStore.ts
    │   ├── notificationStore.ts
    │   ├── remoteConfigStore.ts
    │   ├── tenantStore.ts
    │   ├── uiStore.ts
    │   └── index.ts
    │
    ├── styles/
    │   ├── globals.css
    │   └── tokens.css
    │
    └── types/
        ├── index.ts                 ← re-exports from @<scope>/shared
        └── web.types.ts             ← web-only types (component props, route params)
```

---

## Stub File Contents

The agent must create each file with working content — not empty stubs. For files already defined in other skills, use those exact implementations. For page files, use this pattern:

```tsx
// apps/web/src/app/(protected)/dashboard/page.tsx
import type { Metadata } from 'next'
import { getTranslations } from 'next-intl/server'
import { DashboardOverview } from '@/features/dashboard'

export async function generateMetadata(): Promise<Metadata> {
  const t = await getTranslations('dashboard')
  return { title: t('title') }
}

export default function DashboardPage() {
  return <DashboardOverview />
}
```

For missing pages (admin, billing, etc.), use this minimal pattern until the feature is built:

```tsx
// apps/web/src/app/(protected)/settings/billing/page.tsx
export default function BillingPage() {
  return (
    <div className="p-6">
      <h1 className="text-headline-medium">Billing</h1>
    </div>
  )
}
```

---

## Root Layout

```tsx
// apps/web/src/app/layout.tsx
import type { Metadata } from 'next'
import { Roboto } from 'next/font/google'
import { Providers }     from '@/app/providers'
import { ToastProvider } from '@/components/organisms/ToastProvider'
import { ModalProvider }  from '@/components/organisms/ModalProvider'
import { OfflineBanner }  from '@/components/organisms/OfflineBanner'
import { MaintenanceGate }from '@/components/organisms/MaintenanceGate'
import '@/styles/globals.css'

const roboto = Roboto({ subsets: ['latin'], weight: ['300','400','500','700'], variable: '--font-sans', display: 'swap' })

export const metadata: Metadata = {
  manifest: '/manifest.json',
  themeColor: 'rgb(var(--color-primary))',
}

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html suppressHydrationWarning>
      <body className={roboto.variable}>
        <Providers>
          <ToastProvider>
            <ModalProvider>
              <MaintenanceGate>
                <OfflineBanner />
                {children}
              </MaintenanceGate>
            </ModalProvider>
          </ToastProvider>
        </Providers>
      </body>
    </html>
  )
}
```

---

## Protected Layout

```tsx
// apps/web/src/app/(protected)/layout.tsx
'use client'
import { useEffect } from 'react'
import { useRouter } from 'next/navigation'
import { useAuthStore } from '@/stores/authStore'
import { OnboardingGate } from '@/components/organisms/OnboardingGate'
import { EmailVerificationGate } from '@/features/auth'
import { useIdleTimeout } from '@/hooks/useIdleTimeout'
import { initTokenRefreshOnFocus } from '@/lib/tokenRefresh'
import { DashboardTemplate } from '@/components/templates/DashboardTemplate'

export default function ProtectedLayout({ children }: { children: React.ReactNode }) {
  const { user, loading } = useAuthStore()
  const router = useRouter()

  useIdleTimeout()
  useEffect(() => { initTokenRefreshOnFocus() }, [])
  useEffect(() => { if (!loading && !user) router.replace('/login') }, [user, loading, router])

  if (loading) return <div className="min-h-screen flex items-center justify-center"><span className="animate-spin h-8 w-8 rounded-full border-2 border-primary border-t-transparent" /></div>
  if (!user) return null

  return (
    <EmailVerificationGate>
      <OnboardingGate>
        <DashboardTemplate>{children}</DashboardTemplate>
      </OnboardingGate>
    </EmailVerificationGate>
  )
}
```

---

## Providers

```tsx
// apps/web/src/app/providers.tsx
'use client'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'
import { useEffect, useState } from 'react'
import { initAuthListener }          from '@/lib/authListener'
import { useTenantStore }            from '@/stores/tenantStore'
import { useRemoteConfigStore }      from '@/stores/remoteConfigStore'
import { getTenantConfig }           from '@/services/tenantService'
import { applyTenantTheme }          from '@/lib/applyTenantTheme'
import { resolveTenantFromHostname } from '@/lib/resolveTenant'

const queryClient = new QueryClient({
  defaultOptions: {
    queries:   { staleTime: 60_000, retry: 2 },
    mutations: { retry: 0 },
  },
})

export function Providers({ children }: { children: React.ReactNode }) {
  const [ready, setReady] = useState(false)

  useEffect(() => {
    const tenantId = resolveTenantFromHostname(window.location.hostname)
    Promise.all([
      getTenantConfig(tenantId).then(cfg => {
        if (cfg) {
          useTenantStore.getState().setTenant(tenantId, cfg)
          applyTenantTheme(cfg.brand)
        }
      }),
      useRemoteConfigStore.getState().refresh(),
    ]).finally(() => setReady(true))

    return initAuthListener()
  }, [])

  if (!ready) return null

  return (
    <QueryClientProvider client={queryClient}>
      {children}
      <ReactQueryDevtools initialIsOpen={false} buttonPosition="bottom-right" />
    </QueryClientProvider>
  )
}
```

---

## Checklist

- [ ] Every file in the tree above has been created.
- [ ] Root layout wires Providers → ToastProvider → ModalProvider → MaintenanceGate.
- [ ] Protected layout has auth guard, idle timeout, token refresh, verification gate, onboarding gate.
- [ ] Auth layout redirects already-authenticated users to `/dashboard`.
- [ ] All atom components have co-located `.test.tsx` files.
- [ ] Feature `index.ts` barrels export only the public API.
- [ ] `src/types/index.ts` re-exports from `@<scope>/shared`.
- [ ] `src/lib/firebase.ts` uses canonical template from `/firebase-patterns`.
- [ ] `npx tsc --noEmit -p apps/web/tsconfig.json` passes with zero errors.
