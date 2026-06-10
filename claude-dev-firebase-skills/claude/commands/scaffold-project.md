# Skill: scaffold-project

You are a senior engineer executing the **full project scaffold** from an empty directory to a production-ready, fully tested NX monorepo. Follow every phase in order. Do not skip. At the end every command in the Verify phase must pass with zero errors.

---

## Usage

```
/scaffold-project
```

Gather these answers before starting:

| Prompt | Example |
|---|---|
| Project name (kebab-case) | `acme-app` |
| NX org scope | `@acme` |
| Firebase project ID | `acme-app-prod` |
| Tenancy model | `multi` / `single` |
| Auth methods | `email,google,phone` |
| i18n locales | `en,fr` (or just `en`) |
| Optional integrations | `stripe,algolia,fcm` |

---

## Phase 0 — Understand the Standards (read-only, no files yet)

Read each skill below before writing any code. They define all patterns that will be applied.

| # | Skill | Establishes |
|---|---|---|
| 0.1 | `/typescript-fundamentals` | Type patterns, `safeAsync`, branded types |
| 0.2 | `/javascript-async` | Async rules, concurrency, error enrichment |
| 0.3 | `/zod-validation` | All validation — forms, API, Firestore, env |
| 0.4 | `/api-contracts` | Response envelope, error codes, route map |
| 0.5 | `/data-modeling` | Firestore field names, base document, indexes |
| 0.6 | `/firebase-patterns` | Canonical `firebase.ts`, batch, transactions |

---

## Phase 1 — NX Workspace Initialisation

Apply `/nx-workspace` to create the monorepo structure.

```bash
npx create-nx-workspace@latest <project-name> \
  --preset=empty --packageManager=npm --nxCloud=skip
cd <project-name>

npm install -D @nx/next @nx/node @nx/js @nx/eslint @nx/playwright @nx/vite

npx nx generate @nx/next:application web \
  --directory=apps/web --style=none --appDir=true --srcDir=true --e2eTestRunner=none

npx nx generate @nx/node:application functions-api \
  --directory=apps/functions-api --framework=none --unitTestRunner=none

npx nx generate @nx/node:application functions-workers \
  --directory=apps/functions-workers --framework=none --unitTestRunner=none

npx nx generate @nx/js:library shared \
  --directory=libs/shared --bundler=tsc --unitTestRunner=vitest

mkdir -p tests/integration tests/e2e
```

Write `nx.json`, `tsconfig.base.json`, root `package.json` scripts exactly as defined in `/nx-workspace`.

---

## Phase 2 — Shared Library (`libs/shared`)

Apply `/skeleton-shared` to produce:

- `libs/shared/src/types/` — all TypeScript types (no Firebase SDK imports)
- `libs/shared/src/schemas/` — Zod Firestore document schemas
- `libs/shared/src/contracts/` — Zod API request/response schemas
- `libs/shared/src/constants/` — `ErrorCodes`, `API_ROUTES`, `ROLE_PERMISSIONS`
- `libs/shared/src/utils/` — `safeAsync`, `hasPermission`, `formatDate`, `cn`
- `libs/shared/src/index.ts` — master barrel

Verify immediately:
```bash
npx tsc --noEmit -p libs/shared/tsconfig.json
nx run shared:test
```
Both must pass before continuing.

---

## Phase 3 — Code Quality Tooling

Apply `/code-quality` to install and configure:

```bash
npm install -D eslint @typescript-eslint/eslint-plugin @typescript-eslint/parser \
  eslint-plugin-react eslint-plugin-react-hooks eslint-plugin-jsx-a11y \
  eslint-plugin-import eslint-config-next eslint-plugin-tailwindcss \
  prettier prettier-plugin-tailwindcss \
  husky lint-staged @commitlint/config-conventional @commitlint/cli
npx husky init
```

Produce: `.eslintrc.cjs`, `prettier.config.cjs`, `commitlint.config.cjs`, `.husky/pre-commit`, `.husky/commit-msg`, `.vscode/settings.json`.

---

## Phase 4 — Web App Skeleton (`apps/web`)

### 4.1 Install web dependencies

```bash
cd apps/web

# Firebase
npm install firebase

# State & data
npm install zustand @tanstack/react-query @tanstack/react-query-devtools

# Forms & validation
npm install react-hook-form @hookform/resolvers zod

# UI primitives
npm install @radix-ui/react-dialog @radix-ui/react-toast @radix-ui/react-dropdown-menu \
  @radix-ui/react-select @radix-ui/react-checkbox @radix-ui/react-switch \
  @radix-ui/react-tabs @radix-ui/react-tooltip @radix-ui/react-separator \
  @radix-ui/react-popover @radix-ui/react-radio-group

# Animation & charts
npm install framer-motion recharts @tanstack/react-virtual @tanstack/react-table

# i18n, PWA, icons, utils
npm install next-intl next-pwa lucide-react clsx tailwind-merge date-fns

# MD3 tonal palette generation
npm install @material/material-color-utilities

# Rate limiting (if using Upstash)
npm install @upstash/ratelimit @upstash/redis

# Dev
npm install -D vitest @testing-library/react @testing-library/user-event \
  @testing-library/jest-dom jsdom @vitejs/plugin-react msw vite-tsconfig-paths \
  @next/bundle-analyzer

cd ../..
```

### 4.2 Apply all UI/design skills (in order)

Apply each skill to produce real working files, not empty stubs:

1. `/md3-theme-engine` → `src/styles/tokens.css` (all 29 MD3 roles, light + dark), `tailwind.config.ts` with full role mapping, `src/lib/generateTheme.ts`, `src/hooks/useLiveTheme.ts`
1b. `/theming` → dark mode toggle hook, `applyTenantTheme`, `useTheme`
2. `/material-design` → atoms: Button, Card, TextField, FAB
3. `/md3-components-extended` → atoms: Chip, Badge, Avatar, Progress, Skeleton, Spinner, Divider
4. `/md3-components-extended` → molecules: NavigationRail, BottomNavigation, Tabs
5. `/md3-components-extended` → organism: AppBar
6. `/forms-advanced` → atoms: Select, Checkbox, Switch; molecules: FileUploadField
7. `/loading-empty-states` → EmptyState, ErrorState, SkeletonCard, SkeletonTable
8. `/animations` → `src/lib/motionVariants.ts`, PageTransition, Drawer, AnimatedList
9. `/modals-notifications` → ToastProvider, ModalProvider, Alert, stores
10. `/atomic-design` → molecule shells: SearchBar, StatCard, DiscoveryTooltip; `src/lib/cn.ts`
11. `/dashboard-charts` → LineChart, BarChart, DonutChart, StatCard

### 4.3 Apply architecture skills

12. `/frontend-architecture` → Providers, Zustand stores (auth, tenant, ui, remoteConfig)
13. `/rbac-permissions` → `src/lib/rbac.ts`, PermissionGate, `usePermission`
14. `/firebase-admin-sdk` → ESLint rule blocking `firebase-admin` imports in web, `import 'server-only'` guard, emulator safety, `.gitignore` patterns
15. `/firebase-auth` → `src/lib/firebase.ts` (canonical), `src/lib/authListener.ts`
16. `/firebase-mfa` → `src/lib/mfaChallenge.ts`, MfaDialog
17. `/firebase-firestore` → `src/services/firestoreService.ts`
18. `/firebase-storage` → `src/services/storageService.ts`
19. `/firebase-realtime-db` → `src/services/presenceService.ts`, `src/hooks/usePresence.ts`
20. `/error-handling-ux` → `src/lib/firebaseErrors.ts` (all codes), `src/stores/notificationStore.ts` (dispatch + toast), `src/hooks/useFirebaseError.ts`, `src/hooks/useReAuthModal.ts`, `src/features/auth/components/ReAuthForm`, `<ToastProvider>` wired in root layout
21. `/firebase-fcm` → `src/services/fcmService.ts`, `public/firebase-messaging-sw.js`
21. `/firebase-remote-config` → `src/services/remoteConfigService.ts`, `src/stores/remoteConfigStore.ts`, MaintenanceGate
22. `/http-client` → `src/lib/httpClient.ts`, `src/hooks/useApiError.ts`
23. `/tanstack-query-advanced` → `src/test-utils/queryWrapper.tsx`, feature query key files
24. `/state-management-advanced` → audit stores; ensure `useShallow`, logout hygiene
25. `/memory-management` → audit all hooks; ensure cleanup, virtualizer for large lists

### 4.4 Apply feature skills

26. `/auth-flows` → LoginForm, RegisterForm, ForgotPasswordForm, PhoneOtpForm, EmailVerificationGate
27. `/auth-flows` → auth schemas in `src/features/auth/schemas/`
28. `/session-management` → `src/lib/idleTimer.ts`, `src/lib/authPersistence.ts`, `src/lib/tokenRefresh.ts`, `useIdleTimeout`
29. `/multi-tenancy` → `src/stores/tenantStore.ts`, `src/lib/resolveTenant.ts`, `src/lib/applyTenantTheme.ts`
30. `/member-management` → `src/features/members/` (MemberList, InviteForm, hooks, services)
31. `/onboarding-ux` → `src/features/onboarding/`, OnboardingGate, OnboardingChecklist
32. `/security-middleware` → `src/middleware.ts`
33. `/data-tables` → DataTable, InfiniteTable, RowActions
34. `/large-scale-data` → `src/services/paginationService.ts`, `src/hooks/useInfiniteCollection.ts`, `src/hooks/useInfiniteScroll.ts`, `src/components/organisms/InfiniteList`, `src/components/organisms/VirtualTable`
35. `/seo` → marketing page metadata, `sitemap.ts`, `robots.ts`, JsonLd
35. `/i18n` → `messages/en.json`, `src/i18n/routing.ts`, `src/i18n/request.ts`, LocaleSwitcher
36. `/frontend-mobile-desktop` → audit all components for responsiveness
37. `/performance-optimization` → `next.config.ts` with bundle analyzer, dynamic imports
38. `/pwa-offline` → `public/manifest.json`, next-pwa config, OfflineBanner, `useOnlineStatus`

### 4.5 Dev tools (admin-gated, excluded from prod)

39. `/theme-admin-panel` → `src/app/(protected)/admin/theme/page.tsx`, ThemeEditorPage, PalettePreview, ComponentPreview, `useThemeEditor`, `src/services/themeService.ts`
40. `/md3-component-gallery` → `src/app/(protected)/dev/components/page.tsx`, ComponentGallery with all MD3 sections

### 4.6 Apply skeleton-web

39. `/skeleton-web` → produce every file in the full tree:
    - All route pages with correct layout wiring
    - All component folders with index.ts barrels
    - All stores, services, hooks files
    - Root layout → Providers → ToastProvider → ModalProvider → MaintenanceGate
    - Protected layout → AuthGuard → EmailVerificationGate → OnboardingGate
    - Auth layout → redirect if authed

---

## Phase 5 — Cloud Functions Skeleton

### 5.1 Install function dependencies

```bash
cd apps/functions-api
npm install firebase-functions firebase-admin express cors zod resend react react-dom @react-email/components @react-email/render
npm install -D typescript @types/node @types/express

cd ../functions-workers
npm install firebase-functions firebase-admin zod
npm install -D typescript @types/node

cd ../..
```

### 5.2 Apply skills

40. `/backend-architecture` → `apps/functions-api/src/lib/respond.ts`, express router pattern, handler/service/repository layers
41. `/firebase-functions` → complete `functions-api` with auth middleware, routers, callable functions
42. `/email-service` → `src/services/emailService.ts`, all email templates
43. `/member-management` → Cloud Function invitation service, `onUserCreate` trigger
44. `/skeleton-functions` → produce every file in both packages including:
    - All router files and handler stubs
    - All callable function stubs
    - `onUserCreate`, `onUserDelete` auth triggers
    - All Firestore triggers (`onPostWrite`, `onInvitationCreate`, `onNotificationCreate`)
    - All scheduled functions
    - `stripeWebhook` (if Stripe selected)

---

## Phase 6 — Firebase Config

45. `/firebase-security` → `firestore.rules`, `storage.rules`, `database.rules.json`, CSP headers in `next.config.ts`
46. `/firebase-emulator` → `firebase.json`, `.firebaserc`, emulator seed script
47. `/data-modeling` → `firestore.indexes.json` for all compound queries

Verify rules syntax:
```bash
firebase firestore:rules --check ./firestore.rules
```

---

## Phase 7 — Optional Integrations

Apply only if selected at start:

| Integration | Skills to apply |
|---|---|
| Stripe payments | `/payments-stripe` |
| Email (Resend) | already in Phase 5 |
| Algolia search | `/search-algolia` |
| FCM push | already in Phase 4 |
| MFA | already in Phase 4 |

---

## Phase 8 — Testing

### 8.1 Unit tests (`apps/web` + `libs/shared`)

Apply `/testing-unit`:
```bash
npm install -D vitest @testing-library/react @testing-library/user-event \
  @testing-library/jest-dom jsdom @vitejs/plugin-react msw vite-tsconfig-paths
```

Produce:
- `apps/web/vitest.config.ts`
- `tests/unit/setup.ts` (Firebase mock + MSW server)
- `tests/unit/mocks/handlers.ts` (all API routes)
- Co-located `*.test.tsx` for every atom component
- `*.test.ts` for all stores, hooks, utils
- `src/test-utils/queryWrapper.tsx`

### 8.2 Integration tests (Firebase Emulator)

Apply `/testing-integration`:
```bash
npm install -D @firebase/rules-unit-testing firebase-admin
```

Produce:
- `tests/integration/setup.ts`
- `tests/integration/firestore.rules.test.ts` — every allow AND deny case
- `tests/integration/storage.rules.test.ts` — every allow AND deny case
- `tests/integration/members.api.test.ts` — invite + accept flow via emulator
- `tests/integration/project.json` (NX target)

### 8.3 E2E tests (Playwright)

Apply `/testing-e2e`:
```bash
cd tests/e2e && npx playwright install && cd ../..
```

Produce:
- `tests/e2e/playwright.config.ts` — desktop Chrome + mobile Safari + Pixel 5
- `tests/e2e/pages/LoginPage.ts`, `RegisterPage.ts`, `DashboardPage.ts`
- `tests/e2e/helpers/auth.ts` — `loginViaApi` bypass
- `tests/e2e/specs/auth/login.spec.ts` — success, wrong password, validation, authed redirect
- `tests/e2e/specs/auth/register.spec.ts`
- `tests/e2e/specs/responsive/mobile.spec.ts` — 375 px no horizontal scroll
- `tests/e2e/specs/members/invite.spec.ts`
- `tests/e2e/project.json` (NX target)

---

## Phase 9 — Deployment Config

Apply `/deploy-firebase`:
- `.github/workflows/quality.yml` — type-check + lint + format + unit tests on every PR
- `.github/workflows/deploy.yml` — integration + E2E + deploy on merge to `main`
- `apphosting.yaml`
- `.env.example` — every required env var with description

---

## Phase 10 — Verify Everything

Run these commands in sequence. **All must pass before the project is considered scaffolded.**

```bash
# 1. Type-check all packages
nx run-many --target=type-check --all

# 2. Lint all packages
nx run-many --target=lint --all

# 3. Build all packages
nx run-many --target=build --all

# 4. Unit tests
nx run shared:test
nx run web:test

# 5. Integration tests (emulator)
npm run seed        # populate emulator with test data
npm run test:integration

# 6. E2E tests
npm run test:e2e

# 7. Bundle analysis
ANALYZE=true nx run web:build
```

Expected results:
- Zero TypeScript errors across all packages
- Zero ESLint errors or warnings
- Build succeeds with initial JS < 200 KB gzipped
- Unit test coverage ≥ 80% lines, 80% functions, 70% branches
- All Firestore rule allow + deny cases pass
- E2E: login, register, mobile viewport all green

---

## Phase 11 — Initial Commit

```bash
git init
git add .
git commit -m "$(cat <<'EOF'
feat: initial NX monorepo scaffold

- apps/web: Next.js App Router, Tailwind MD3, Firebase SDK, Zustand, TanStack Query
- apps/functions-api: Cloud Functions v2 HTTP + callable, auth triggers
- apps/functions-workers: Background triggers, scheduled jobs, Stripe webhook
- libs/shared: Zod schemas, TypeScript types, RBAC, API contracts
- tests/integration: Firebase Emulator rules + function tests
- tests/e2e: Playwright — auth, members, responsive
- CI: quality gate (PR) + deploy pipeline (main)

Co-Authored-By: Claude Sonnet 4.6 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

## Final Checklist

**Structure**
- [ ] NX workspace with `apps/web`, `apps/functions-api`, `apps/functions-workers`, `libs/shared`, `tests/integration`, `tests/e2e`
- [ ] `libs/shared` imports work in both web and functions via `@<scope>/shared`
- [ ] No circular dependencies (`nx graph` shows clean edges)

**Quality**
- [ ] `nx run-many --target=type-check --all` → 0 errors
- [ ] `nx run-many --target=lint --all` → 0 warnings
- [ ] `npm run format:check` → 0 diff
- [ ] Husky pre-commit hook installed

**Testing**
- [ ] Unit coverage ≥ 80%
- [ ] Firestore + Storage rules fully tested (allow AND deny)
- [ ] Cloud Function endpoints tested with valid + invalid tokens
- [ ] E2E login, register, forgot-password, mobile viewport pass

**Firebase**
- [ ] `firebase.json` has two function codebases (api + workers)
- [ ] `firestore.rules`, `storage.rules`, `database.rules.json` deployed to emulator
- [ ] `firestore.indexes.json` covers all compound queries
- [ ] Emulator seed script creates test tenant + admin + member

**Deploy**
- [ ] `.env.example` complete
- [ ] GitHub Actions quality + deploy workflows present
- [ ] `apphosting.yaml` configured

**Production Readiness**
- [ ] Initial JS bundle < 200 KB gzipped
- [ ] Lighthouse Performance ≥ 90, Accessibility ≥ 95, SEO ≥ 95
- [ ] Security headers set (CSP, HSTS, X-Frame-Options)
- [ ] All protected routes behind AuthGuard
- [ ] Firestore rules default-deny with tenant isolation
