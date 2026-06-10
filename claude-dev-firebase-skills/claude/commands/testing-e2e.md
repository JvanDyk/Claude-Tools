# Skill: testing-e2e

You are a QA engineer writing end-to-end tests with Playwright that cover the full user journey from browser through Firebase.

---

## Setup

```bash
npm install -D @playwright/test
npx playwright install
```

```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test'

export default defineConfig({
  testDir: './tests/e2e',
  fullyParallel: true,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: [['html', { open: 'never' }], ['list']],
  use: {
    baseURL: 'http://localhost:3000',
    trace:   'on-first-retry',
    video:   'on-first-retry',
    screenshot: 'only-on-failure',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'mobile-chrome', use: { ...devices['Pixel 5'] } },
    { name: 'mobile-safari', use: { ...devices['iPhone 12'] } },
  ],
  webServer: {
    command: 'npm run dev',
    url:     'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
})
```

---

## Page Object Model

```ts
// tests/e2e/pages/LoginPage.ts
import type { Page, Locator } from '@playwright/test'

export class LoginPage {
  readonly emailInput:    Locator
  readonly passwordInput: Locator
  readonly submitButton:  Locator
  readonly googleButton:  Locator
  readonly errorMessage:  Locator
  readonly forgotLink:    Locator

  constructor(private page: Page) {
    this.emailInput    = page.getByLabel('Email')
    this.passwordInput = page.getByLabel('Password')
    this.submitButton  = page.getByRole('button', { name: /sign in/i })
    this.googleButton  = page.getByRole('button', { name: /google/i })
    this.errorMessage  = page.getByRole('alert')
    this.forgotLink    = page.getByText(/forgot password/i)
  }

  async goto() { await this.page.goto('/login') }

  async login(email: string, password: string) {
    await this.emailInput.fill(email)
    await this.passwordInput.fill(password)
    await this.submitButton.click()
  }
}
```

```ts
// tests/e2e/pages/DashboardPage.ts
import type { Page, Locator } from '@playwright/test'

export class DashboardPage {
  readonly heading:    Locator
  readonly navItems:   Locator
  readonly userMenu:   Locator

  constructor(private page: Page) {
    this.heading  = page.getByRole('heading', { level: 1 })
    this.navItems = page.getByRole('navigation').getByRole('link')
    this.userMenu = page.getByLabel(/user menu/i)
  }

  async goto() { await this.page.goto('/dashboard') }
}
```

---

## Auth Setup Helper (bypass UI for non-auth tests)

```ts
// tests/e2e/helpers/auth.ts
import type { BrowserContext } from '@playwright/test'

export async function loginViaApi(context: BrowserContext, email = 'admin@demo.com', password = 'password123') {
  const res = await context.request.post(
    'http://127.0.0.1:9099/identitytoolkit.googleapis.com/v1/accounts:signInWithPassword?key=test-key',
    { data: { email, password, returnSecureToken: true } }
  )
  const { idToken, localId } = await res.json()
  await context.addCookies([{ name: 'firebase-auth-token', value: idToken, url: 'http://localhost:3000' }])
  return { idToken, uid: localId }
}
```

---

## E2E Test Suites

### Login flow

```ts
// tests/e2e/auth/login.spec.ts
import { test, expect } from '@playwright/test'
import { LoginPage } from '../pages/LoginPage'
import { DashboardPage } from '../pages/DashboardPage'

test.describe('Login', () => {
  test('successful email/password login redirects to dashboard', async ({ page }) => {
    const login = new LoginPage(page)
    await login.goto()
    await login.login('admin@demo.com', 'password123')
    await expect(page).toHaveURL('/dashboard')
    await expect(new DashboardPage(page).heading).toBeVisible()
  })

  test('shows error for wrong password', async ({ page }) => {
    const login = new LoginPage(page)
    await login.goto()
    await login.login('admin@demo.com', 'wrongpassword')
    await expect(login.errorMessage).toContainText('Incorrect password')
  })

  test('validates email format', async ({ page }) => {
    const login = new LoginPage(page)
    await login.goto()
    await login.emailInput.fill('not-an-email')
    await login.submitButton.click()
    await expect(page.getByText(/invalid email/i)).toBeVisible()
  })

  test('redirects authenticated users away from login', async ({ page, context }) => {
    await loginViaApi(context)
    await page.goto('/login')
    await expect(page).toHaveURL('/dashboard')
  })
})
```

### Registration flow

```ts
// tests/e2e/auth/register.spec.ts
import { test, expect } from '@playwright/test'

test('completes registration and shows verify email page', async ({ page }) => {
  await page.goto('/register')
  await page.getByLabel('Full name').fill('Test User')
  await page.getByLabel('Email').fill(`test+${Date.now()}@demo.com`)
  await page.getByLabel('Password').fill('Password1!')
  await page.getByLabel('Confirm').fill('Password1!')
  await page.getByRole('button', { name: /create account/i }).click()
  await expect(page).toHaveURL('/verify-email')
  await expect(page.getByText(/verify your email/i)).toBeVisible()
})
```

### Mobile responsiveness

```ts
// tests/e2e/responsive/mobile.spec.ts
import { test, expect } from '@playwright/test'

test.use({ viewport: { width: 375, height: 812 } })

test('bottom navigation visible on mobile dashboard', async ({ page, context }) => {
  await loginViaApi(context)
  await page.goto('/dashboard')
  await expect(page.getByRole('navigation').filter({ hasText: /home/i })).toBeVisible()
})

test('no horizontal scroll on mobile', async ({ page }) => {
  await page.goto('/')
  const docWidth  = await page.evaluate(() => document.documentElement.scrollWidth)
  const viewWidth = await page.evaluate(() => document.documentElement.clientWidth)
  expect(docWidth).toBeLessThanOrEqual(viewWidth)
})
```

---

## CI Integration

```yaml
# .github/workflows/e2e.yml
jobs:
  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npx firebase emulators:exec --import=./emulator-data 'npx playwright test'
        env:
          NEXT_PUBLIC_USE_EMULATOR: 'true'
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

---

## Checklist

- [ ] Page Object Model used — no raw selectors in test files.
- [ ] Auth tests cover: success, wrong credentials, validation, already-authed redirect.
- [ ] Mobile viewport tests for all critical flows.
- [ ] No horizontal scroll on 375 px viewport.
- [ ] E2E tests run against emulator in CI.
- [ ] Failed test artifacts (screenshots, traces, videos) uploaded in CI.
- [ ] `loginViaApi` helper bypasses UI login for non-auth feature tests.
