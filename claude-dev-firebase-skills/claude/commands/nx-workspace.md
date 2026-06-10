# Skill: nx-workspace

You are a monorepo architect setting up an NX workspace that hosts a Next.js web app, multiple Firebase Cloud Function packages, a shared library, and all test suites — wired together so a single command starts everything locally and a single command runs all tests.

---

## Why NX

| Problem | NX Solution |
|---|---|
| Running web + functions + emulator together | `nx run-many --target=serve --all` |
| Only rebuild what changed | Affected commands (`nx affected`) |
| Shared types between web and functions | `@<scope>/shared` library |
| Consistent scripts across packages | `project.json` targets |
| Caching expensive builds | NX computation cache |

---

## 1. Initialise the NX Workspace

```bash
npx create-nx-workspace@latest <project-name> \
  --preset=empty \
  --packageManager=npm \
  --nxCloud=skip
cd <project-name>
```

Install plugins:
```bash
npm install -D @nx/next @nx/node @nx/js @nx/eslint @nx/playwright @nx/vite
npx nx generate @nx/next:application web \
  --directory=apps/web \
  --style=none \
  --appDir=true \
  --srcDir=true \
  --e2eTestRunner=none
npx nx generate @nx/node:application functions-api \
  --directory=apps/functions-api \
  --framework=none \
  --unitTestRunner=none
npx nx generate @nx/js:library shared \
  --directory=libs/shared \
  --bundler=tsc \
  --unitTestRunner=vitest
```

---

## 2. Workspace Layout

```
<project-name>/                      ← NX workspace root
├── nx.json                          ← NX config
├── package.json                     ← root devDeps + workspace scripts
├── tsconfig.base.json               ← path aliases for all packages
├── .eslintrc.json                   ← root ESLint config
├── .prettierrc                      ← root Prettier config
├── .firebaserc
├── firebase.json
├── firestore.rules
├── firestore.indexes.json
├── storage.rules
├── database.rules.json
├── apphosting.yaml
│
├── apps/
│   ├── web/                         ← Next.js App Router
│   │   ├── project.json             ← NX targets: build, serve, test, lint
│   │   ├── next.config.ts
│   │   ├── tailwind.config.ts
│   │   ├── src/
│   │   │   ├── app/
│   │   │   ├── components/
│   │   │   ├── features/
│   │   │   ├── hooks/
│   │   │   ├── lib/
│   │   │   ├── services/
│   │   │   ├── stores/
│   │   │   ├── styles/
│   │   │   └── types/
│   │   └── public/
│   │
│   ├── functions-api/               ← Express HTTP + Callable functions
│   │   ├── project.json
│   │   ├── tsconfig.json
│   │   └── src/
│   │       ├── index.ts
│   │       ├── lib/admin.ts
│   │       ├── api/
│   │       ├── auth/
│   │       ├── triggers/
│   │       ├── scheduled/
│   │       ├── middleware/
│   │       ├── services/
│   │       └── emails/
│   │
│   └── functions-workers/           ← Heavy background triggers (separate deploy unit)
│       ├── project.json
│       ├── tsconfig.json
│       └── src/
│           ├── index.ts
│           ├── lib/admin.ts
│           ├── search/              ← Algolia sync triggers
│           ├── notifications/       ← FCM triggers
│           └── billing/             ← Stripe webhook
│
├── libs/
│   └── shared/                      ← Shared by web + all functions
│       ├── project.json
│       ├── tsconfig.json
│       └── src/
│           ├── index.ts             ← barrel — re-export everything
│           ├── types/
│           │   ├── base.types.ts
│           │   ├── user.types.ts
│           │   ├── tenant.types.ts
│           │   ├── rbac.types.ts
│           │   └── api.types.ts
│           ├── contracts/           ← Zod request/response schemas
│           │   ├── member.contract.ts
│           │   ├── post.contract.ts
│           │   └── index.ts
│           ├── schemas/             ← Firestore document Zod schemas
│           │   ├── userProfile.schema.ts
│           │   ├── post.schema.ts
│           │   └── index.ts
│           ├── constants/
│           │   ├── errorCodes.ts
│           │   ├── apiRoutes.ts
│           │   └── roles.ts
│           └── utils/
│               ├── safeAsync.ts
│               └── cn.ts
│
└── tests/
    ├── integration/                 ← Firebase Emulator rules + function tests
    │   ├── project.json
    │   ├── setup.ts
    │   ├── firestore.rules.test.ts
    │   ├── storage.rules.test.ts
    │   └── members.api.test.ts
    └── e2e/                         ← Playwright
        ├── project.json
        ├── playwright.config.ts
        ├── pages/
        └── specs/
```

---

## 3. `nx.json` Configuration

```json
{
  "$schema": "./node_modules/nx/schemas/nx-schema.json",
  "defaultBase": "main",
  "namedInputs": {
    "default": ["{projectRoot}/**/*", "sharedGlobals"],
    "production": [
      "default",
      "!{projectRoot}/**/*.test.{ts,tsx}",
      "!{projectRoot}/tests/**/*"
    ],
    "sharedGlobals": ["{workspaceRoot}/tsconfig.base.json"]
  },
  "targetDefaults": {
    "build":  { "dependsOn": ["^build"], "inputs": ["production", "^production"], "cache": true },
    "test":   { "inputs": ["default", "^production"], "cache": true },
    "lint":   { "inputs": ["default"], "cache": true },
    "serve":  { "dependsOn": ["build"] }
  },
  "plugins": ["@nx/next/plugin", "@nx/vite/plugin", "@nx/playwright/plugin"]
}
```

---

## 4. Root `package.json` Scripts

```json
{
  "scripts": {
    "dev":            "nx run-many --target=serve --projects=web,emulator --parallel",
    "build":          "nx run-many --target=build --all",
    "lint":           "nx run-many --target=lint --all",
    "type-check":     "nx run-many --target=type-check --all",
    "test":           "nx run-many --target=test --all",
    "test:unit":      "nx run web:test && nx run shared:test",
    "test:integration":"nx run tests-integration:test",
    "test:e2e":       "nx run tests-e2e:e2e",
    "test:all":       "npm run test:unit && npm run test:integration && npm run test:e2e",
    "emulator":       "firebase emulators:start --import=./emulator-data --export-on-exit",
    "emulator:exec":  "firebase emulators:exec --import=./emulator-data",
    "seed":           "tsx scripts/seedEmulator.ts",
    "deploy":         "nx run-many --target=deploy --all",
    "deploy:web":     "nx run web:deploy",
    "deploy:functions":"firebase deploy --only functions",
    "affected":       "nx affected --target=test",
    "graph":          "nx graph"
  }
}
```

---

## 5. `tsconfig.base.json` (path aliases for shared lib)

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true,
    "moduleResolution": "bundler",
    "paths": {
      "@<scope>/shared":          ["libs/shared/src/index.ts"],
      "@<scope>/shared/*":        ["libs/shared/src/*"],
      "@web/*":                   ["apps/web/src/*"]
    }
  }
}
```

Replace `<scope>` with your org name (e.g. `@acme`).

---

## 6. Per-App `project.json` Targets

### `apps/web/project.json`

```json
{
  "name": "web",
  "$schema": "../../node_modules/nx/schemas/project-schema.json",
  "projectType": "application",
  "sourceRoot": "apps/web/src",
  "targets": {
    "build":       { "executor": "@nx/next:build", "options": { "outputPath": "dist/apps/web" } },
    "serve":       { "executor": "@nx/next:server", "options": { "buildTarget": "web:build", "dev": true, "port": 3000 } },
    "lint":        { "executor": "@nx/eslint:lint", "options": { "lintFilePatterns": ["apps/web/**/*.{ts,tsx}"] } },
    "test":        { "executor": "@nx/vite:test",   "options": { "config": "apps/web/vitest.config.ts" } },
    "type-check":  { "executor": "nx:run-commands","options": { "command": "tsc --noEmit -p apps/web/tsconfig.json" } },
    "deploy":      { "executor": "nx:run-commands","options": { "command": "firebase deploy --only hosting" } }
  }
}
```

### `apps/functions-api/project.json`

```json
{
  "name": "functions-api",
  "projectType": "application",
  "targets": {
    "build":      { "executor": "@nx/js:tsc", "options": { "outputPath": "dist/apps/functions-api", "tsConfig": "apps/functions-api/tsconfig.json" } },
    "serve":      { "executor": "nx:run-commands", "options": { "command": "npm run emulator", "cwd": "{workspaceRoot}" } },
    "lint":       { "executor": "@nx/eslint:lint" },
    "type-check": { "executor": "nx:run-commands", "options": { "command": "tsc --noEmit -p apps/functions-api/tsconfig.json" } },
    "deploy":     { "executor": "nx:run-commands", "options": { "command": "firebase deploy --only functions:api" } }
  }
}
```

### `tests/integration/project.json`

```json
{
  "name": "tests-integration",
  "projectType": "application",
  "targets": {
    "test": {
      "executor": "nx:run-commands",
      "options": {
        "command": "firebase emulators:exec --import=./emulator-data 'npx vitest run tests/integration'",
        "cwd": "{workspaceRoot}"
      }
    }
  }
}
```

### `tests/e2e/project.json`

```json
{
  "name": "tests-e2e",
  "projectType": "application",
  "targets": {
    "e2e": {
      "executor": "@nx/playwright:playwright",
      "options": {
        "config": "tests/e2e/playwright.config.ts"
      }
    }
  }
}
```

---

## 7. Starting Everything Locally

```bash
# Terminal 1 — emulator + web together
npm run dev

# OR split panes:
npm run emulator          # Terminal 1
nx run web:serve          # Terminal 2

# Seed emulator with test data
npm run seed

# Open NX project graph
npm run graph
```

---

## 8. Running All Tests

```bash
# All tests (unit + integration + E2E)
npm run test:all

# Only what changed since last commit
npm run affected

# Just unit tests (fast, no emulator)
npm run test:unit

# Integration only (needs emulator)
npm run test:integration

# E2E only
npm run test:e2e
```

---

## 9. Generating New Feature Code

```bash
# Add a new feature slice to web app
npx nx generate @nx/next:page post-detail --project=web --directory=app/posts/[id]

# Add a new Cloud Function
npx nx generate @nx/node:lib payment-webhook --project=functions-workers

# Add shared type
# → create libs/shared/src/types/payment.types.ts manually, export from index.ts
```

---

## Checklist

- [ ] `nx.json` configured with `targetDefaults` and `namedInputs`.
- [ ] `tsconfig.base.json` has `@<scope>/shared` path alias.
- [ ] All apps import shared types from `@<scope>/shared` — not relative `../../libs/`.
- [ ] `npm run dev` starts web + emulator in parallel.
- [ ] `npm run test:all` runs unit → integration → E2E in sequence.
- [ ] `npm run affected` only runs tests for changed projects.
- [ ] NX computation cache enabled — repeated `nx build` returns instantly.
- [ ] `nx graph` shows correct dependency edges between apps and `shared`.
