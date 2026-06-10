# Claude Dev Skills Project

A comprehensive library of Claude Code skills covering the full software development lifecycle for React/Next.js + Firebase applications.

## Project Purpose

This project provides slash-command skills that guide an AI agent through every phase of building, testing, and deploying production-ready web applications. Each skill encodes best practices so that after invoking all relevant skills the resulting website is working 100%, fully tested, and production-ready.

## Tech Stack

- **Monorepo**: NX workspace (`apps/web`, `apps/functions-api`, `apps/functions-workers`, `libs/shared`)
- **Frontend**: Next.js App Router (SSR/SSG) or React SPA
- **Styling**: Tailwind CSS + Material Design 3 + Framer Motion
- **Design System**: Atomic Design + MD3 tokens + Radix UI primitives
- **State**: Zustand (client) + TanStack Query v5 (server)
- **Forms**: React Hook Form + Zod
- **Backend/BaaS**: Firebase (Auth, Firestore, RTDB, Storage, Functions v2, Remote Config, FCM)
- **Testing**: Vitest (unit), Firebase Emulator (integration), Playwright (E2E)
- **Deployment**: Firebase App Hosting (Next.js SSR) + Cloud Functions

## Scaffold Order

```
/nx-workspace → /skeleton-shared → /skeleton-web → /skeleton-functions → /scaffold-project
```

The full orchestrator is `/scaffold-project` — it invokes all 11 phases in order.

## Skills Index

### Design & UI
| Skill | File | Purpose |
|---|---|---|
| `/frontend-mobile-desktop` | commands/frontend-mobile-desktop.md | Responsive layout best practices |
| `/theming` | commands/theming.md | Theme tokens, Tailwind config, dark/light mode |
| `/material-design` | commands/material-design.md | MD3 core atoms: Button, Card, TextField, FAB |
| `/md3-components-extended` | commands/md3-components-extended.md | MD3 extended: Chip, Badge, Avatar, Nav, Tabs, AppBar |
| `/atomic-design` | commands/atomic-design.md | Component hierarchy and reusability |
| `/forms-advanced` | commands/forms-advanced.md | Select, Checkbox, Switch, FileUpload, multi-step |
| `/data-tables` | commands/data-tables.md | TanStack Table, sorting, filtering, pagination |
| `/loading-empty-states` | commands/loading-empty-states.md | Skeleton, spinner, empty, error states |
| `/animations` | commands/animations.md | Framer Motion, page transitions, reduced motion |
| `/modals-notifications` | commands/modals-notifications.md | Modal, toast, alert patterns |
| `/dashboard-charts` | commands/dashboard-charts.md | Recharts: line, bar, donut, stat cards |
| `/onboarding-ux` | commands/onboarding-ux.md | Wizard, discovery tooltips, checklist widget |

### Architecture & Patterns
| Skill | File | Purpose |
|---|---|---|
| `/project-structure` | commands/project-structure.md | File/folder naming and structure rules |
| `/frontend-architecture` | commands/frontend-architecture.md | State, routing, data-fetching patterns |
| `/backend-architecture` | commands/backend-architecture.md | API design, Cloud Functions patterns |
| `/rbac-permissions` | commands/rbac-permissions.md | Role-Based Access Control end-to-end |
| `/multi-tenancy` | commands/multi-tenancy.md | Tenant isolation patterns |
| `/session-management` | commands/session-management.md | Token lifecycle, idle timeout, concurrent sessions |

### Firebase
| Skill | File | Purpose |
|---|---|---|
| `/firebase-auth` | commands/firebase-auth.md | Firebase Authentication setup |
| `/firebase-mfa` | commands/firebase-mfa.md | TOTP + SMS Multi-Factor Authentication |
| `/firebase-firestore` | commands/firebase-firestore.md | Firestore NoSQL data modeling |
| `/firebase-storage` | commands/firebase-storage.md | Firebase Storage patterns |
| `/firebase-realtime-db` | commands/firebase-realtime-db.md | RTDB: presence, typing indicators, chat |
| `/firebase-functions` | commands/firebase-functions.md | Cloud Functions v2 patterns |
| `/firebase-fcm` | commands/firebase-fcm.md | Push notifications with FCM |
| `/firebase-remote-config` | commands/firebase-remote-config.md | Feature flags, A/B testing, maintenance mode |
| `/firebase-security` | commands/firebase-security.md | Security rules, IAM, App Check, CSP |
| `/firebase-emulator` | commands/firebase-emulator.md | Local emulator suite setup |
| `/firebase-sql` | commands/firebase-sql.md | Cloud SQL + Firestore hybrid patterns |
| `/firebase-error-handling` | commands/firebase-error-handling.md | Centralised Firebase error handling |

### Features & Integrations
| Skill | File | Purpose |
|---|---|---|
| `/auth-flows` | commands/auth-flows.md | Login, register, OTP, password reset, SSO |
| `/payments-stripe` | commands/payments-stripe.md | Stripe subscriptions, webhooks, paywall |
| `/email-service` | commands/email-service.md | Transactional email with Resend + React Email |
| `/search-algolia` | commands/search-algolia.md | Full-text search with Algolia |
| `/pwa-offline` | commands/pwa-offline.md | PWA manifest, service worker, offline mode |
| `/i18n` | commands/i18n.md | Internationalisation and localisation |
| `/seo` | commands/seo.md | SSR/SSG SEO with Next.js on Firebase |

### Security
| Skill | File | Purpose |
|---|---|---|
| `/security-middleware` | commands/security-middleware.md | Rate limiting, IP blocking, bot detection |

### Testing & Quality
| Skill | File | Purpose |
|---|---|---|
| `/testing-unit` | commands/testing-unit.md | Unit testing with Vitest |
| `/testing-integration` | commands/testing-integration.md | Integration testing with Emulator |
| `/testing-e2e` | commands/testing-e2e.md | End-to-end testing with Playwright |
| `/code-quality` | commands/code-quality.md | ESLint, Prettier, Husky, commitlint, CI gates |
| `/performance-optimization` | commands/performance-optimization.md | Bundle, CWV, React perf, Firestore efficiency |
| `/quality-assurance` | commands/quality-assurance.md | Full project QA checklist |

### Fundamentals & Patterns
| Skill | File | Purpose |
|---|---|---|
| `/typescript-fundamentals` | commands/typescript-fundamentals.md | Discriminated unions, generics, utility types, strict patterns |
| `/javascript-async` | commands/javascript-async.md | Promises, async/await, concurrency, error handling |
| `/zod-validation` | commands/zod-validation.md | Runtime validation — forms, APIs, Firestore, env vars |
| `/http-client` | commands/http-client.md | fetch/axios client with auth, retry, cancellation, MSW testing |
| `/tanstack-query-advanced` | commands/tanstack-query-advanced.md | Query key factories, infinite scroll, optimistic updates, Firestore bridge |
| `/state-management-advanced` | commands/state-management-advanced.md | Zustand patterns, derived state, context, cross-store coordination |
| `/memory-management` | commands/memory-management.md | Listener cleanup, re-render prevention, virtualisation, logout hygiene |
| `/data-modeling` | commands/data-modeling.md | Firestore schema, relationships, naming, indexes, counters |
| `/firebase-patterns` | commands/firebase-patterns.md | Batch, transactions, collectionGroup, callable functions, canonical file structure |
| `/api-contracts` | commands/api-contracts.md | Response envelopes, shared Zod contracts, error codes, route map |
| `/member-management` | commands/member-management.md | Invitations, role assignment, member list UI, acceptance flow |

### Security & Firebase Admin
| Skill | File | Purpose |
|---|---|---|
| `/firebase-admin-sdk` | commands/firebase-admin-sdk.md | Admin SDK vs client SDK separation, ADC, service account security, `server-only` guard |

### Error Handling & UX Feedback
| Skill | File | Purpose |
|---|---|---|
| `/error-handling-ux` | commands/error-handling-ux.md | All 40+ Firebase error codes mapped, dispatch-based `toast` singleton, re-auth modal, TanStack global error wiring |

### Large-Scale Data & Performance
| Skill | File | Purpose |
|---|---|---|
| `/large-scale-data` | commands/large-scale-data.md | Cursor pagination, infinite scroll, virtual rendering, `getCountFromServer`, lazy loading |

### MD3 Theme System
| Skill | File | Purpose |
|---|---|---|
| `/md3-theme-engine` | commands/md3-theme-engine.md | Full 29-role colour system, tonal palette generator, `applyThemeToDOM`, Firestore-persisted config |
| `/theme-admin-panel` | commands/theme-admin-panel.md | Admin-only runtime theme editor, live preview, palette swatches, font + shape pickers |
| `/md3-component-gallery` | commands/md3-component-gallery.md | Living dev-only component showcase — all MD3 components, all variants, all states |

### NX Monorepo & Skeletons
| Skill | File | Purpose |
|---|---|---|
| `/nx-workspace` | commands/nx-workspace.md | NX workspace init, project.json, targets, run-many scripts |
| `/skeleton-shared` | commands/skeleton-shared.md | Complete `libs/shared` file tree — types, schemas, contracts, utils |
| `/skeleton-web` | commands/skeleton-web.md | Complete `apps/web` file tree — all routes, components, features, hooks |
| `/skeleton-functions` | commands/skeleton-functions.md | Complete `apps/functions-api` + `apps/functions-workers` file trees |

### DevOps & Orchestrators
| Skill | File | Purpose |
|---|---|---|
| `/deploy-firebase` | commands/deploy-firebase.md | Firebase deployment pipeline, GitHub Actions |
| `/scaffold-project` | commands/scaffold-project.md | **Full 11-phase NX scaffold orchestrator** — runs all skills in order |
| `/review-project` | commands/review-project.md | Production-readiness review orchestrator |

## Key Principles (enforced by skills)

> **Conflict prevention**: skills are layered — fundamentals (typescript-fundamentals, zod-validation, api-contracts, data-modeling, firebase-patterns) are read first and define the contracts that all other skills comply with. No skill contradicts another.



1. **One export per file** — every module exports a single thing.
2. **Short files** — keep files under ~200 lines; split when needed.
3. **Types in their own folder** — `src/types/` for all shared interfaces/types.
4. **Atomic Design** — atoms → molecules → organisms → templates → pages.
5. **Theme tokens first** — never hard-code colours or spacing.
6. **Tenant-safe** — all Firestore paths are prefixed by `tenantId`.
7. **Security rules mirror code** — Firestore/Storage rules are colocated and tested.
8. **Test everything** — unit, integration (emulator), and E2E before deploy.
