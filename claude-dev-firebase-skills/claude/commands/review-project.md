# Skill: review-project

You are a principal engineer conducting a final production-readiness review of the entire project. This is the last gate before deployment. Be thorough — a missed issue in this review could cause a production incident.

---

## Usage

```
/review-project
```

The agent reads the entire codebase, runs all tests, runs Lighthouse, checks security rules, and produces a report with every issue ranked by severity.

---

## Phase 1: Static Analysis

```bash
npx tsc --noEmit 2>&1
npm run lint 2>&1
```

Report every error. Do not proceed to Phase 2 until both pass.

---

## Phase 2: Test Suite

```bash
npm run test:unit -- --reporter=verbose --coverage 2>&1
```

Check:
- Zero failing tests
- Coverage thresholds met (lines ≥ 80%, functions ≥ 80%, branches ≥ 70%)

```bash
npm run emulator:test 2>&1
```

Check:
- All Firestore rules tests pass (allow + deny)
- All Storage rules tests pass
- All Cloud Function endpoint tests pass

```bash
npm run test:e2e 2>&1
```

Check:
- Login flow passes on desktop and mobile
- Register flow passes
- Forgot password flow passes
- No horizontal scroll at 375 px

---

## Phase 3: Build Analysis

```bash
npm run build 2>&1
```

If Next.js: inspect `.next/analyze/` (install `@next/bundle-analyzer`):
- Initial JS bundle < 200 KB gzipped
- No unexpectedly large chunks

---

## Phase 4: Security Audit

For each item, read the relevant source file and verify:

**Firebase Rules**
- Read `firestore.rules` — verify default-deny at top level
- Read `storage.rules` — verify default-deny at top level
- Verify `tenantId` checks in every significant rule block
- Verify field validation (required fields, size limits, type checks)

**Secrets**
- `grep -r "apiKey\|secret\|password\|token" src/ --include="*.ts" --include="*.tsx"` — no hard-coded secrets
- `git log --all --full-history -- "*.env*"` — no env files in history

**Middleware**
- Read `src/middleware.ts` — verify IP block check, suspicious path check, rate limit
- Read `next.config.ts` — verify security headers (CSP, HSTS, X-Frame-Options)

**App Check**
- Verify `initializeAppCheck` called in root layout
- Verify App Check enforcement enabled in Firebase Console (manual step — note in report)

---

## Phase 5: SEO Audit (marketing pages only)

Visit each marketing page and verify:
- `<title>` present and descriptive (< 60 chars)
- `<meta name="description">` present (120–160 chars)
- Open Graph `og:title`, `og:description`, `og:image` present
- `<h1>` exactly once per page
- Canonical URL set
- Structured data (JSON-LD) on homepage

```bash
curl -s http://localhost:3000 | grep -E '<title>|<meta name="description"'
```

---

## Phase 6: Accessibility Audit

```bash
npx lighthouse http://localhost:3000 --only-categories=accessibility --output json 2>&1 | \
  node -e "const d=JSON.parse(require('fs').readFileSync('/dev/stdin','utf8')); console.log('Accessibility:', d.categories.accessibility.score * 100)"
```

Target: ≥ 95.

Manually check:
- Tab through login form — all fields reachable
- Focus ring visible on active element
- Screen reader test with VoiceOver/NVDA (note findings)

---

## Phase 7: Performance Audit

```bash
npx lighthouse http://localhost:3000 --output json 2>&1 | \
  node -e "
    const d=JSON.parse(require('fs').readFileSync('/dev/stdin','utf8'));
    const cats = d.categories;
    console.log('Performance:',   cats.performance.score   * 100);
    console.log('Accessibility:', cats.accessibility.score * 100);
    console.log('Best Practices:',cats['best-practices'].score * 100);
    console.log('SEO:',           cats.seo.score           * 100);
    const audits = d.audits;
    console.log('LCP:', audits['largest-contentful-paint'].displayValue);
    console.log('CLS:', audits['cumulative-layout-shift'].displayValue);
  "
```

Targets: Performance ≥ 90, Accessibility ≥ 95, Best Practices ≥ 95, SEO ≥ 95.

---

## Phase 8: Dependencies

```bash
npm audit --audit-level=high 2>&1
```

Zero high or critical vulnerabilities required to pass.

```bash
npx depcheck 2>&1
```

Remove unused dependencies.

---

## Phase 9: Final Checklist

Walk through the full `/quality-assurance` checklist and record the result of each item.

---

## Report Format

Produce a full report at the end:

```markdown
# Production Readiness Report

**Date:** <date>
**Project:** <name>
**Reviewer:** Claude Code
**Verdict:** READY TO DEPLOY / BLOCKED

---

## Critical Issues (must fix before deploy)

### [C1] <Title>
**File:** src/...
**Issue:** <description>
**Fix:** <specific fix>

---

## Major Issues (fix before deploy)

### [M1] <Title>
...

---

## Minor Issues / Warnings (can ship, fix soon)

### [W1] <Title>
...

---

## Passed Checks

- ✅ TypeScript: 0 errors
- ✅ ESLint: 0 errors
- ✅ Unit coverage: 84% lines
- ✅ Integration tests: 18/18 pass
- ✅ E2E tests: 12/12 pass
- ✅ Build: successful
- ✅ Bundle: 142 KB gzipped initial JS
- ✅ Lighthouse Performance: 93
- ✅ Lighthouse Accessibility: 97
- ✅ Lighthouse SEO: 96
- ✅ npm audit: 0 high/critical
- ✅ No hardcoded secrets found
- ✅ Firestore rules: default-deny + tenant isolation verified
- ✅ Storage rules: default-deny verified

---

## Manual Steps Required Before Deploy

1. Enable App Check enforcement in Firebase Console for Firestore, Storage, Functions.
2. Set Firebase Secrets for STRIPE_SECRET_KEY, SENDGRID_API_KEY.
3. Add custom domain in Firebase Hosting console.
4. Configure Upstash Redis URL + token in GitHub Secrets.

---

## Estimated Time to Fix Critical Issues

<N hours>
```

---

## Checklist

- [ ] All 9 phases completed.
- [ ] Zero TypeScript and ESLint errors.
- [ ] All test suites pass.
- [ ] No critical or high npm vulnerabilities.
- [ ] Lighthouse targets met.
- [ ] No hard-coded secrets found.
- [ ] Security rules verified default-deny with tenant isolation.
- [ ] Full report produced with verdict and next steps.
