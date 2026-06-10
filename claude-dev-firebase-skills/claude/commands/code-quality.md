# Skill: code-quality

You are a staff engineer enforcing code quality tooling: ESLint, Prettier, TypeScript strictness, Husky pre-commit hooks, and CI quality gates.

---

## 1. ESLint Config

```bash
npm install -D eslint @typescript-eslint/eslint-plugin @typescript-eslint/parser \
  eslint-plugin-react eslint-plugin-react-hooks eslint-plugin-jsx-a11y \
  eslint-plugin-import eslint-config-next eslint-plugin-tailwindcss
```

```js
// .eslintrc.cjs
/** @type {import('eslint').Linter.Config} */
module.exports = {
  root: true,
  extends: [
    'next/core-web-vitals',
    'plugin:@typescript-eslint/recommended',
    'plugin:jsx-a11y/recommended',
    'plugin:import/recommended',
    'plugin:import/typescript',
    'plugin:tailwindcss/recommended',
  ],
  parser: '@typescript-eslint/parser',
  parserOptions: { project: './tsconfig.json' },
  plugins: ['@typescript-eslint', 'jsx-a11y', 'import', 'react-hooks', 'tailwindcss'],
  rules: {
    // TypeScript
    '@typescript-eslint/no-explicit-any':              'error',
    '@typescript-eslint/no-non-null-assertion':        'warn',
    '@typescript-eslint/no-unused-vars':               ['error', { argsIgnorePattern: '^_' }],
    '@typescript-eslint/consistent-type-imports':      ['error', { prefer: 'type-imports' }],
    '@typescript-eslint/no-floating-promises':         'error',

    // React
    'react-hooks/rules-of-hooks':    'error',
    'react-hooks/exhaustive-deps':   'warn',
    'react/self-closing-comp':       'warn',
    'react/jsx-curly-brace-presence':['warn', { props: 'never', children: 'never' }],

    // Imports
    'import/order': ['error', {
      groups: ['builtin', 'external', 'internal', 'parent', 'sibling', 'index'],
      'newlines-between': 'always',
      alphabetize: { order: 'asc' },
    }],
    'import/no-cycle':              'error',
    'import/no-default-export':     'off',   // Next.js pages need default exports
    'no-console':                   ['warn', { allow: ['error', 'warn'] }],

    // A11y
    'jsx-a11y/anchor-is-valid':     'error',
    'jsx-a11y/click-events-have-key-events': 'warn',
  },
  settings: {
    'import/resolver': { typescript: { project: './tsconfig.json' } },
    react: { version: 'detect' },
  },
}
```

---

## 2. Prettier Config

```bash
npm install -D prettier prettier-plugin-tailwindcss
```

```js
// prettier.config.cjs
/** @type {import('prettier').Config} */
module.exports = {
  semi: false,
  singleQuote: true,
  trailingComma: 'all',
  printWidth: 100,
  tabWidth: 2,
  plugins: ['prettier-plugin-tailwindcss'],  // auto-sorts Tailwind classes
}
```

---

## 3. TypeScript Strict Config

```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "exactOptionalPropertyTypes": true,
    "forceConsistentCasingInFileNames": true,
    "verbatimModuleSyntax": true,
    "baseUrl": ".",
    "paths": { "@/*": ["src/*"] },
    "target": "ES2022",
    "lib": ["dom", "dom.iterable", "ES2022"],
    "moduleResolution": "bundler",
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }]
  }
}
```

---

## 4. Husky + lint-staged

```bash
npm install -D husky lint-staged
npx husky init
```

```json
// package.json
{
  "lint-staged": {
    "*.{ts,tsx}": [
      "eslint --fix --max-warnings 0",
      "prettier --write"
    ],
    "*.{js,json,css,md}": "prettier --write"
  }
}
```

```sh
# .husky/pre-commit
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"
npx lint-staged
npx tsc --noEmit
```

---

## 5. Commit Message Convention

```bash
npm install -D @commitlint/config-conventional @commitlint/cli
```

```js
// commitlint.config.cjs
module.exports = { extends: ['@commitlint/config-conventional'] }
```

```sh
# .husky/commit-msg
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"
npx --no -- commitlint --edit "${1}"
```

Commit format: `type(scope): description`
Types: `feat`, `fix`, `chore`, `docs`, `style`, `refactor`, `test`, `perf`, `ci`

---

## 6. Package.json Scripts

```json
{
  "scripts": {
    "dev":             "next dev",
    "build":           "next build",
    "start":           "next start",
    "lint":            "next lint --max-warnings 0",
    "lint:fix":        "next lint --fix",
    "format":          "prettier --write .",
    "format:check":    "prettier --check .",
    "type-check":      "tsc --noEmit",
    "test:unit":       "vitest run --coverage",
    "test:unit:watch": "vitest",
    "test:e2e":        "playwright test",
    "emulator":        "firebase emulators:start --import=./emulator-data --export-on-exit",
    "emulator:test":   "firebase emulators:exec --import=./emulator-data 'vitest run tests/integration'",
    "dev:full":        "concurrently \"npm run emulator\" \"npm run dev\"",
    "seed":            "tsx scripts/seedEmulator.ts",
    "analyze":         "ANALYZE=true npm run build"
  }
}
```

---

## 7. VSCode Settings (project)

```json
// .vscode/settings.json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit",
    "source.organizeImports": "never"
  },
  "tailwindCSS.experimental.classRegex": [
    ["cn\\(([^)]*)\\)", "'([^']*)'"],
    ["cva\\(([^)]*)\\)", "[\"'`]([^\"'`]*).*?[\"'`]"]
  ],
  "typescript.tsdk": "node_modules/typescript/lib",
  "typescript.enablePromptUseWorkspaceTsdk": true
}
```

---

## 8. CI Quality Gate

```yaml
# .github/workflows/quality.yml
name: Quality
on: [push, pull_request]
jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20', cache: 'npm' }
      - run: npm ci
      - run: npm run type-check
      - run: npm run lint
      - run: npm run format:check
      - run: npm run test:unit
```

---

## Checklist

- [ ] ESLint: `no-any`, no unused vars, import order enforced.
- [ ] Prettier auto-sorts Tailwind classes.
- [ ] TypeScript `strict: true` + `noUncheckedIndexedAccess`.
- [ ] `husky` pre-commit runs lint-staged + tsc.
- [ ] Conventional commits enforced via commitlint.
- [ ] VSCode settings committed to repo for team consistency.
- [ ] CI runs type-check, lint, format-check, unit tests.
- [ ] `npm run lint` and `npm run build` produce zero warnings/errors.
