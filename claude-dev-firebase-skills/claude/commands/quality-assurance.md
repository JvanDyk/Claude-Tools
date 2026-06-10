# Skill: quality-assurance

You are a principal engineer running a comprehensive production-readiness review of the entire project. Work through every checklist section and report pass/fail for each item. Fix failing items before declaring the project production-ready.

---

## How to Use This Skill

Run this after all features are complete. It produces a full audit report. Fix every ❌ before deploying.

```
/quality-assurance
```

The agent will:
1. Scan all source files
2. Run all test suites
3. Run Lighthouse (if UI is accessible)
4. Check security rules
5. Produce a pass/fail report

---

## 1. Code Quality

- [ ] TypeScript strict mode on — no `any`, no `@ts-ignore` (except documented exceptions)
- [ ] ESLint passes with zero errors (`npm run lint`)
- [ ] No `console.log` in production code (only `console.error` in error boundaries)
- [ ] No commented-out code blocks
- [ ] No TODOs without issue references
- [ ] File length ≤ 200 lines (list violators)
- [ ] One primary export per non-barrel file

---

## 2. Architecture

- [ ] Atomic design hierarchy respected (no upward imports)
- [ ] `src/types/` contains all shared interfaces
- [ ] Env vars validated in `src/lib/env.ts` at startup
- [ ] Feature internals only imported via `index.ts` barrel
- [ ] No hard-coded tenant IDs, secrets, or URLs
- [ ] Service layer separates UI from Firebase SDK

---

## 3. Authentication & Security

- [ ] All protected routes behind AuthGuard
- [ ] Email verification gate on dashboard
- [ ] Firestore rules default-deny (verify with `firebase emulators:start` + rules tests)
- [ ] Storage rules default-deny
- [ ] App Check enabled for Firestore, Storage, Functions
- [ ] CORS whitelist set — no `*` in production functions
- [ ] CSP, HSTS, X-Frame-Options headers present
- [ ] Rate limiting on all public Cloud Function endpoints
- [ ] No secrets in source code or committed `.env` files
- [ ] Firebase Secret Manager used for all secrets

---

## 4. Multi-Tenancy

- [ ] Every Firestore path under `tenants/{tenantId}/`
- [ ] Tenant ID resolved from hostname or auth claim — never hard-coded
- [ ] Security rules verify `request.auth.token.tenantId == tenantId`
- [ ] Custom JWT claims include `tenantId` and `roles`
- [ ] Cross-tenant reads verified to fail (integration tests)

---

## 5. Testing Coverage

Run all test suites and verify:
```bash
npm run test:unit       # Vitest — check coverage report
npm run emulator:test   # Integration tests against emulator
npm run test:e2e        # Playwright
```

- [ ] Unit test coverage ≥ 80% lines
- [ ] All Firestore rules tested (allow + deny)
- [ ] All Storage rules tested (allow + deny)
- [ ] E2E: login, register, forgot password flows pass
- [ ] E2E: mobile viewport (375 px) — no horizontal scroll
- [ ] E2E: all critical user journeys covered

---

## 6. SEO (marketing pages only)

- [ ] Every public page has `<title>` and `<meta name="description">`
- [ ] Open Graph tags on all shareable pages
- [ ] `sitemap.ts` present and returns correct URLs
- [ ] `robots.ts` blocks `/dashboard`, `/api`, `/_next`
- [ ] JSON-LD on homepage and blog posts
- [ ] Canonical URLs set
- [ ] `<h1>` present on every page (exactly one)

---

## 7. Performance

Run `npx lighthouse http://localhost:3000 --output json`:

- [ ] Performance ≥ 90
- [ ] Accessibility ≥ 95
- [ ] Best Practices ≥ 95
- [ ] SEO ≥ 95
- [ ] LCP < 2.5 s
- [ ] CLS < 0.1
- [ ] No images missing `alt` text
- [ ] No layout shift on load
- [ ] Hero images have `priority` / preload

---

## 8. Accessibility

- [ ] All interactive elements keyboard-navigable
- [ ] Focus rings visible on all buttons/inputs
- [ ] Skip-to-content link present
- [ ] Colour contrast ≥ 4.5:1 for text, ≥ 3:1 for UI
- [ ] `aria-label` on all icon-only buttons
- [ ] `<main>`, `<nav>`, `<header>`, `<footer>` landmarks present
- [ ] `role="alert"` on error messages
- [ ] Reduced-motion respected

---

## 9. Firebase Configuration

- [ ] `firebase.json` targets correct project
- [ ] `.firebaserc` has `default` alias set
- [ ] `firestore.indexes.json` covers all compound queries
- [ ] `firestore.rules` deployed and tested
- [ ] `storage.rules` deployed and tested
- [ ] Functions region matches Firestore region
- [ ] Firebase App Hosting / Cloud Run configured for SSR

---

## 10. Build & Deploy

```bash
npm run build    # must complete with zero errors and warnings
```

- [ ] Build succeeds with zero TypeScript errors
- [ ] Build succeeds with zero ESLint errors
- [ ] Bundle size: initial JS < 200 KB gzipped (check `.next/analyze` or `vite-bundle-visualizer`)
- [ ] No unused dependencies in `package.json`
- [ ] `.env.example` is up-to-date and committed
- [ ] No `.env.local` or secrets committed to git
- [ ] `npm audit` — zero high/critical vulnerabilities

---

## 11. Internationalisation

- [ ] All user-facing strings use `t()` / `useTranslation` (no hard-coded English in JSX)
- [ ] `en` locale file complete and default
- [ ] Date, number, currency formatting uses `Intl` APIs with locale
- [ ] RTL layout tested if supporting Arabic/Hebrew

---

## 12. Error Handling

- [ ] `ErrorBoundary` wraps every major route
- [ ] Firebase errors mapped to user-friendly messages
- [ ] `auth/requires-recent-login` triggers re-auth, not crash
- [ ] Form submit errors displayed in UI (not just console)
- [ ] Network errors handled gracefully (offline state)

---

## 13. Fundamentals Compliance

- [ ] No `any` in TypeScript — `grep -r ': any' src/` returns zero results
- [ ] All async calls `await`ed — no `forEach(async ...)` pattern
- [ ] No floating promises — `grep -r '^\s*[a-z].*()$' src/` for bare async calls
- [ ] `safeAsync` or `tryCatch` wraps service calls in hooks
- [ ] All shared types derived with `z.infer<>` — no duplicate type definitions
- [ ] All environment variables validated in `src/lib/env.ts`
- [ ] `API_ROUTES` used — no hardcoded URL strings in components
- [ ] Response envelope `{ data } | { error, code }` on all Cloud Functions
- [ ] All Firestore documents have `createdAt`, `updatedAt`, `createdBy` base fields
- [ ] `firestore.indexes.json` covers all compound queries
- [ ] `src/lib/firebase.ts` matches canonical template from `/firebase-patterns`

---

## 14. Feature Completeness (was 13)

- [ ] Loading, empty, and error states present on every data-fetching surface
- [ ] Onboarding wizard fires for new users — has skip option
- [ ] Active sessions page in account settings
- [ ] MFA enrollment UI available (TOTP and/or SMS)
- [ ] Push notification permission flow implemented (FCM)
- [ ] Remote Config `MaintenanceGate` wraps root layout
- [ ] `DiscoveryTooltip` used for non-obvious features
- [ ] Paywall wraps all gated features (if payments enabled)

## 14. Code Quality Gates

```bash
npm run type-check   # zero errors
npm run lint         # zero warnings
npm run format:check # zero diff
```

- [ ] `npx tsc --noEmit` passes
- [ ] ESLint: zero `no-any`, zero unused vars, import order clean
- [ ] Prettier: all files formatted
- [ ] Husky pre-commit hook installed and functional
- [ ] Conventional commit format enforced via commitlint
- [ ] No `console.log` in production code

## 15. Performance

```bash
ANALYZE=true npm run build
```

- [ ] Initial JS bundle < 200 KB gzipped
- [ ] All heavy components (charts, editor, PDF) are dynamically imported
- [ ] All images use `next/image` with explicit sizes
- [ ] Fonts loaded with `next/font` and `display: swap`
- [ ] Zustand selectors are granular (not reading whole store objects)
- [ ] TanStack Query uses `staleTime` — not refetching on every mount
- [ ] Firestore queries always have `limit()`

## 16. PWA & Offline

- [ ] `public/manifest.json` present with all icon sizes
- [ ] `theme_color` matches brand primary
- [ ] Firestore offline persistence enabled
- [ ] `OfflineBanner` shows when `navigator.onLine === false`
- [ ] `firebase-messaging-sw.js` present for push notifications
- [ ] Lighthouse PWA score ≥ 90

---

## 17. Firebase Admin SDK Separation

- [ ] No `firebase-admin` import in `apps/web/src/` — ESLint rule enforces this
- [ ] All Next.js server files using Admin SDK have `import 'server-only'`
- [ ] No service account JSON files committed — `git log --all --full-history -- "*.json" | grep -i "service\|account\|credential"` returns empty
- [ ] `.gitignore` blocks `*service-account*.json`, `*serviceAccount*.json`
- [ ] `NEXT_PUBLIC_USE_EMULATOR=false` in `.env.production`
- [ ] CI/CD uses Workload Identity or ephemeral SA key (deleted after deploy)

## 18. Error Handling

```bash
grep -rn "error.code\|FirebaseError\|console.error" apps/web/src --include="*.tsx" | grep -v "firebaseErrors\|monitoring\|ErrorBoundary\|useFirebaseError"
```
- [ ] Zero raw Firebase error codes shown in UI (no `error.code` in JSX)
- [ ] `toast.error` / `useFirebaseError` used — no inline `alert()` or bare `console.error` in component files
- [ ] `isSessionExpired` → auto logout + warning toast
- [ ] `requiresRecentLogin` → opens re-auth modal (not a crash)
- [ ] `<ToastProvider>` in root layout with `z-[100]`
- [ ] TanStack Query `defaultOptions.mutations.onError` calls `toast.error`

## 19. Large-Scale Data

- [ ] No Firestore query without `limit()` — `grep -rn "getDocs(query" apps/web/src | grep -v "limit("` returns empty
- [ ] `getCountFromServer` used for counts — not `getDocs().size`
- [ ] Lists > 50 items use `InfiniteList` or `VirtualTable`
- [ ] `useInfiniteScroll` IntersectionObserver loads next page — no scroll event listeners
- [ ] All heavy components (charts, editor, PDF) are `dynamic()` imported

## 20. Theme System

- [ ] All 29 MD3 colour roles defined in `tokens.css` (light + dark)
- [ ] Tailwind maps every role — `grep "mdColor" tailwind.config.ts | wc -l` ≥ 29
- [ ] No hex values in component files — `grep -rn "#[0-9a-fA-F]\{3,6\}" apps/web/src/components` returns empty
- [ ] `useLiveTheme()` called in Providers — Firestore `onSnapshot` updates CSS vars live
- [ ] `/admin/theme` route behind `PermissionGate permission="settings:manage"`
- [ ] `/dev/components` returns `null` in production build (unless `ENABLE_DEV_TOOLS=true`)
- [ ] `themeAdminEnabled` Remote Config flag gates theme admin in production

---

## Report Template

After auditing, produce:

```
## Quality Assurance Report

**Date:** <date>
**Project:** <name>
**Overall:** PASS / FAIL

### Summary
- ✅ <N> checks passed
- ❌ <N> checks failed
- ⚠️ <N> warnings

### Failures (must fix before deploy)
1. [Section] Item — Details of the failure

### Warnings (should fix)
1. [Section] Item — Details

### Next Steps
<ordered list of fixes>
```
