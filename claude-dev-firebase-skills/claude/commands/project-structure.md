# Skill: project-structure

You are a software architect enforcing consistent file/folder structure, naming conventions, and code organisation rules across an NX monorepo.

---

## Canonical Monorepo Layout

```
<project-name>/                         ← NX workspace root
├── nx.json
├── tsconfig.base.json                  ← path aliases: @<scope>/shared, @web/*
├── package.json                        ← root scripts + devDeps
├── .eslintrc.cjs
├── .prettierrc
├── .firebaserc
├── firebase.json                       ← two codebases: api, workers
├── firestore.rules
├── firestore.indexes.json
├── storage.rules
├── database.rules.json
├── apphosting.yaml
├── .env.example
├── .github/workflows/
│   ├── quality.yml                     ← type-check + lint + unit tests on PR
│   └── deploy.yml                      ← integration + E2E + deploy on main
│
├── apps/
│   ├── web/                            ← Next.js App Router
│   │   ├── project.json
│   │   ├── next.config.ts
│   │   ├── tailwind.config.ts
│   │   ├── vitest.config.ts
│   │   ├── tsconfig.json
│   │   ├── public/
│   │   │   ├── manifest.json
│   │   │   └── firebase-messaging-sw.js
│   │   └── src/                        ← (see Web Structure below)
│   │
│   ├── functions-api/                  ← HTTP + Callable Cloud Functions
│   │   ├── project.json
│   │   ├── tsconfig.json
│   │   ├── package.json
│   │   └── src/                        ← (see Functions Structure below)
│   │
│   └── functions-workers/              ← Background triggers + scheduled
│       ├── project.json
│       ├── tsconfig.json
│       ├── package.json
│       └── src/
│
├── libs/
│   └── shared/                         ← Shared by web + all functions
│       ├── project.json
│       ├── tsconfig.json
│       ├── vitest.config.ts
│       └── src/
│           ├── index.ts
│           ├── types/
│           ├── schemas/
│           ├── contracts/
│           ├── constants/
│           └── utils/
│
├── tests/
│   ├── integration/                    ← Firebase Emulator rules + API tests
│   │   ├── project.json
│   │   ├── setup.ts
│   │   ├── firestore.rules.test.ts
│   │   ├── storage.rules.test.ts
│   │   └── *.api.test.ts
│   └── e2e/                            ← Playwright tests
│       ├── project.json
│       ├── playwright.config.ts
│       ├── pages/
│       ├── helpers/
│       └── specs/
│
├── scripts/
│   └── seedEmulator.ts
│
└── emulator-data/                      ← Committed emulator snapshot
```

---

## Web App Structure (`apps/web/src/`)

```
src/
├── app/
│   ├── layout.tsx                      ← root: Providers → ToastProvider → ModalProvider → MaintenanceGate
│   ├── not-found.tsx
│   ├── error.tsx
│   ├── providers.tsx                   ← QueryClient, auth listener, tenant bootstrap
│   ├── (auth)/
│   │   ├── layout.tsx                  ← redirect authed users
│   │   ├── login/page.tsx
│   │   ├── register/page.tsx
│   │   ├── forgot-password/page.tsx
│   │   ├── verify-email/page.tsx
│   │   └── accept-invite/page.tsx
│   ├── (protected)/
│   │   ├── layout.tsx                  ← AuthGuard → EmailVerificationGate → OnboardingGate
│   │   ├── dashboard/page.tsx
│   │   ├── members/page.tsx
│   │   ├── settings/
│   │   │   ├── page.tsx
│   │   │   ├── profile/page.tsx
│   │   │   ├── security/page.tsx
│   │   │   ├── notifications/page.tsx
│   │   │   └── billing/page.tsx
│   │   └── admin/
│   │       ├── layout.tsx              ← requirePermission('settings:manage')
│   │       └── page.tsx
│   └── (marketing)/
│       ├── page.tsx
│       ├── pricing/page.tsx
│       └── blog/[slug]/page.tsx
│
├── components/                         ← Atomic Design hierarchy
│   ├── atoms/                          ← Alert, Avatar, Badge, Button, Card, Checkbox, Chip,
│   │                                      Divider, FAB, JsonLd, PermissionGate, Progress,
│   │                                      Select, Skeleton, Spinner, Switch, TextField
│   ├── molecules/                      ← AnimatedList, BottomNavigation, DiscoveryTooltip,
│   │                                      Drawer, EmptyState, ErrorState, FileUploadField,
│   │                                      LocaleSwitcher, NavigationRail, RowActions, SearchBar,
│   │                                      StatCard, Tabs
│   ├── organisms/                      ← AppBar, DataTable, ErrorBoundary, MaintenanceGate,
│   │                                      ModalProvider, OfflineBanner, OnboardingGate, ToastProvider
│   └── templates/                      ← AuthTemplate, DashboardTemplate, MarketingTemplate
│
├── features/                           ← Feature slices (see Feature Slice below)
│   ├── auth/
│   ├── dashboard/
│   ├── members/
│   ├── onboarding/
│   └── settings/
│
├── hooks/                              ← Shared hooks (not feature-specific)
│   ├── useAsyncState.ts
│   ├── useCollection.ts
│   ├── useDebounce.ts
│   ├── useDocument.ts
│   ├── useFeatureFlag.ts
│   ├── useIdleTimeout.ts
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
├── lib/                                ← Pure utilities + Firebase init + config
│   ├── firebase.ts                     ← canonical template — never deviate
│   ├── authListener.ts
│   ├── authPersistence.ts
│   ├── applyTenantTheme.ts
│   ├── idleTimer.ts
│   ├── mfaChallenge.ts
│   ├── motionVariants.ts
│   ├── resolveTenant.ts
│   ├── tokenRefresh.ts
│   ├── httpClient.ts
│   └── env.ts                          ← Zod env validation (must parse on startup)
│
├── services/                           ← Firebase SDK wrappers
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
    ├── index.ts                        ← re-exports from @<scope>/shared
    └── web.types.ts                    ← web-only types (component props, route params)
```

---

## Feature Slice Structure

Every feature follows this exact layout:

```
src/features/<name>/
├── components/
│   └── <ComponentName>/
│       ├── <ComponentName>.tsx         ← one default or named export
│       ├── <ComponentName>.test.tsx    ← co-located unit test
│       └── index.ts                   ← barrel: export { ComponentName } from './ComponentName'
├── hooks/
│   ├── use<FeatureName>.ts
│   ├── use<FeatureName>.test.ts
│   └── queryKeys.ts                   ← TanStack Query key factory
├── schemas/                            ← Zod form schemas for this feature only
│   └── <formName>.schema.ts
├── services/
│   └── <featureName>Service.ts
└── index.ts                            ← public API: only export what other features need
```

Feature internals are never imported directly from outside — only via `index.ts`.

---

## Functions Structure

```
apps/functions-api/src/
├── index.ts                            ← only file Firebase CLI reads
├── lib/
│   ├── admin.ts                        ← Admin SDK singleton
│   └── respond.ts                      ← ok(), created(), error() helpers
├── middleware/
│   ├── auth.ts                         ← requireAuth, requirePermission
│   ├── cors.ts
│   ├── validate.ts                     ← validate(schema), validateQuery(schema)
│   └── rateLimiter.ts
├── api/
│   ├── <resource>Router.ts             ← ≤ 100 lines, mounts handlers
│   └── handlers/
│       └── <verb><Resource>.ts         ← one handler per file
├── callables/
│   └── <actionName>.ts                 ← one callable per file
├── auth/
│   ├── onUserCreate.ts
│   └── onUserDelete.ts
└── services/
    ├── <featureName>Service.ts
    └── emailTemplates/
        └── <TemplateName>Email.tsx
```

---

## Naming Conventions

| Item | Convention | Example |
|---|---|---|
| Component file | PascalCase | `UserProfileCard.tsx` |
| Hook file | camelCase + `use` prefix | `useUserProfile.ts` |
| Service file | camelCase + `Service` suffix | `authService.ts` |
| Store file | camelCase + `Store` suffix | `authStore.ts` |
| Schema file | camelCase + `.schema` suffix | `loginForm.schema.ts` |
| Contract file | camelCase + `.contract` suffix | `member.contract.ts` |
| Type file | camelCase + `.types` suffix | `auth.types.ts` |
| Util file | camelCase | `formatDate.ts` |
| Test file | same as source + `.test` | `Button.test.tsx` |
| E2E file | kebab-case + `.spec` | `login-flow.spec.ts` |
| Handler file | verb + noun | `getUser.ts`, `inviteMember.ts` |
| Firestore collection | camelCase plural | `posts`, `userInvitations` |
| Firestore field | camelCase | `displayName`, `createdAt` |

---

## File Length Rules

| File type | Max lines |
|---|---|
| Component | 200 |
| Hook | 150 |
| Service / repository | 150 |
| Router (Cloud Function) | 100 |
| Handler | 80 |
| Utility | 100 |
| Test file | 300 |

Split any file that exceeds its limit — never add more code.

---

## One Export Per File Rule

- Every non-barrel file exports exactly **one** primary thing.
- Barrel `index.ts` files are the only exception.
- Co-located types (≤ 5 lines) may live in the same file; otherwise move to `src/types/`.

---

## Import Resolution

```json
// tsconfig.base.json paths (workspace root)
{
  "@<scope>/shared":    ["libs/shared/src/index.ts"],
  "@<scope>/shared/*": ["libs/shared/src/*"],
  "@web/*":            ["apps/web/src/*"]
}
```

Import order (enforced by ESLint `import/order`):
1. Node built-ins
2. External packages
3. `@<scope>/shared` (shared lib)
4. `@web/*` (absolute web alias)
5. Relative imports

---

## Checklist

- [ ] `nx graph` shows clean edges — no circular dependencies.
- [ ] All shared types imported from `@<scope>/shared` — never relative `../../libs/`.
- [ ] No feature imports another feature's internals — only via `index.ts`.
- [ ] All files within length limits.
- [ ] One primary export per non-barrel file.
- [ ] Naming conventions followed exactly.
- [ ] `firestore.indexes.json` updated for every compound query added.
