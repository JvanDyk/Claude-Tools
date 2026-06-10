# Skill: deploy-firebase

You are a DevOps engineer setting up the full Firebase deployment pipeline for a Next.js + Cloud Functions application.

---

## Project Initialisation

```bash
firebase login
firebase use --add   # alias the project (e.g. "production", "staging")
```

`.firebaserc`:
```json
{
  "projects": {
    "default":    "your-project-id",
    "staging":    "your-project-id-staging",
    "production": "your-project-id"
  }
}
```

---

## `firebase.json`

```json
{
  "hosting": {
    "source": ".",
    "ignore": ["firebase.json", "**/.*", "**/node_modules/**"],
    "frameworksBackend": {
      "region": "us-central1"
    }
  },
  "functions": [
    {
      "source": "functions",
      "codebase": "default",
      "ignore": ["node_modules", ".git", "firebase-debug.log", "firebase-debug.*.log"]
    }
  ],
  "firestore": {
    "rules": "firestore.rules",
    "indexes": "firestore.indexes.json"
  },
  "storage": [
    { "rules": "storage.rules" }
  ],
  "emulators": {
    "auth":      { "port": 9099 },
    "firestore": { "port": 8080 },
    "storage":   { "port": 9199 },
    "functions": { "port": 5001 },
    "hosting":   { "port": 5000 },
    "ui":        { "enabled": true, "port": 4000 }
  }
}
```

---

## `apphosting.yaml` (Firebase App Hosting — Next.js SSR)

```yaml
runConfig:
  minInstances: 0
  maxInstances: 10
  concurrency: 80
  cpu: 1
  memoryMiB: 512
  timeoutSeconds: 60
env:
  - variable: NEXT_PUBLIC_USE_EMULATOR
    value: "false"
    availability:
      - BUILD
      - RUNTIME
```

---

## GitHub Actions CI/CD

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  NODE_VERSION: '20'

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '${{ env.NODE_VERSION }}', cache: 'npm' }
      - run: npm ci
      - run: npm run lint
      - run: npm run build
      - run: npx firebase emulators:exec --import=./emulator-data 'npm run test:unit && npm run emulator:test'
        env:
          NEXT_PUBLIC_USE_EMULATOR: 'true'
          NEXT_PUBLIC_FIREBASE_API_KEY:        ${{ secrets.FIREBASE_API_KEY }}
          NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN:    ${{ secrets.FIREBASE_AUTH_DOMAIN }}
          NEXT_PUBLIC_FIREBASE_PROJECT_ID:     ${{ secrets.FIREBASE_PROJECT_ID }}
          NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET: ${{ secrets.FIREBASE_STORAGE_BUCKET }}
          NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID: ${{ secrets.FIREBASE_MESSAGING_SENDER_ID }}
          NEXT_PUBLIC_FIREBASE_APP_ID:         ${{ secrets.FIREBASE_APP_ID }}
      - uses: actions/upload-artifact@v4
        if: failure()
        with: { name: coverage, path: coverage/ }

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '${{ env.NODE_VERSION }}', cache: 'npm' }
      - run: npm ci
      - run: cd functions && npm ci
      - uses: FirebaseExtended/action-hosting-deploy@v0
        with:
          repoToken: '${{ secrets.GITHUB_TOKEN }}'
          firebaseServiceAccount: '${{ secrets.FIREBASE_SERVICE_ACCOUNT }}'
          projectId: ${{ secrets.FIREBASE_PROJECT_ID }}
          channelId: live
      - name: Deploy Functions
        run: npx firebase deploy --only functions
        env:
          GOOGLE_APPLICATION_CREDENTIALS_JSON: ${{ secrets.FIREBASE_SERVICE_ACCOUNT }}
      - name: Deploy Firestore Rules
        run: npx firebase deploy --only firestore:rules,firestore:indexes,storage
```

---

## Deploy Commands

```bash
# Full deploy
firebase deploy

# Selective deploys
firebase deploy --only hosting
firebase deploy --only functions
firebase deploy --only firestore:rules
firebase deploy --only firestore:indexes
firebase deploy --only storage

# Preview channel (PR preview)
firebase hosting:channel:deploy pr-$PR_NUMBER --expires 7d

# Target specific alias
firebase use staging && firebase deploy
firebase use production && firebase deploy
```

---

## Environment Variable Management

Production secrets are set via Firebase Functions config:
```bash
firebase functions:secrets:set STRIPE_SECRET_KEY
firebase functions:secrets:set SENDGRID_API_KEY
firebase functions:secrets:set DATABASE_URL
```

Client-side env vars go in GitHub Secrets and are injected at build time.

---

## Rollback

```bash
# List recent hosting releases
firebase hosting:releases:list

# Rollback to previous release
firebase hosting:releases:rollback <VERSION>

# Functions: redeploy previous tag
git checkout <previous-tag>
firebase deploy --only functions
git checkout main
```

---

## Lighthouse CI in Pipeline

```yaml
# Add to deploy job after hosting deploy
- name: Lighthouse CI
  run: |
    npm install -g @lhci/cli
    lhci autorun
  env:
    LHCI_GITHUB_APP_TOKEN: ${{ secrets.LHCI_GITHUB_APP_TOKEN }}
```

```json
// lighthouserc.json
{
  "ci": {
    "collect": {
      "url": ["https://your-project.web.app/", "https://your-project.web.app/pricing"],
      "numberOfRuns": 3
    },
    "assert": {
      "assertions": {
        "categories:performance":   ["error", { "minScore": 0.9 }],
        "categories:accessibility": ["error", { "minScore": 0.95 }],
        "categories:seo":           ["error", { "minScore": 0.95 }]
      }
    }
  }
}
```

---

## Checklist

- [ ] `.firebaserc` has `default`, `staging`, `production` aliases.
- [ ] `firebase.json` covers hosting, functions, firestore, storage, emulators.
- [ ] `apphosting.yaml` configured for Next.js SSR.
- [ ] GitHub Actions: test → deploy (deploy only on `main`).
- [ ] Firebase secrets set for all production secrets.
- [ ] PR preview channels deployed for all pull requests.
- [ ] Lighthouse CI gates deployment on performance/accessibility scores.
- [ ] Rollback procedure documented and tested.
- [ ] No `.env.local` or service account JSON committed to git.
