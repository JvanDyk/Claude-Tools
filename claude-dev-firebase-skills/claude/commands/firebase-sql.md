# Skill: firebase-sql

You are a data engineer implementing relational data patterns using Firebase Data Connect (Cloud SQL + GraphQL) alongside Firestore for a hybrid data architecture.

---

## When to Use SQL vs Firestore

| Use case | Choose |
|---|---|
| Flexible, hierarchical, real-time sync | **Firestore** |
| Complex joins, aggregations, reporting | **Cloud SQL (PostgreSQL)** |
| Full-text search | **Firestore + Algolia** or **Cloud SQL pg_trgm** |
| User profiles, tenant configs | **Firestore** |
| Analytics events, audit logs | **Cloud SQL** |
| Billing / transactions (ACID) | **Cloud SQL** |

---

## Firebase Data Connect Setup (GA 2024)

```bash
firebase init dataconnect
```

This provisions a Cloud SQL PostgreSQL instance managed by Firebase.

```
dataconnect/
├── schema/
│   └── schema.gql        ← GraphQL schema = SQL table definitions
├── queries/
│   └── queries.gql       ← Named queries (generated TypeScript SDK)
├── mutations/
│   └── mutations.gql     ← Named mutations
└── dataconnect.yaml
```

---

## Schema Definition (`schema/schema.gql`)

```graphql
# Audit log — append-only, never delete
type AuditLog @table {
  id:         UUID!  @default(expr: "uuidV4()")
  tenantId:   String!
  userId:     String!
  action:     String!
  resourceId: String
  metadata:   Any
  createdAt:  Timestamp! @default(expr: "request.time")
}

# Analytics event
type AnalyticsEvent @table {
  id:         UUID!  @default(expr: "uuidV4()")
  tenantId:   String!
  sessionId:  String!
  event:      String!
  properties: Any
  createdAt:  Timestamp! @default(expr: "request.time")
}
```

---

## Queries (`queries/queries.gql`)

```graphql
# Get recent audit logs for a tenant
query GetAuditLogs($tenantId: String!, $limit: Int = 50) @auth(level: USER_EMAIL_UNVERIFIED) {
  auditLogs(
    where: { tenantId: { eq: $tenantId } }
    orderBy: [{ createdAt: DESC }]
    limit: $limit
  ) {
    id
    userId
    action
    resourceId
    createdAt
  }
}
```

---

## Mutations (`mutations/mutations.gql`)

```graphql
mutation CreateAuditLog($tenantId: String!, $userId: String!, $action: String!, $resourceId: String, $metadata: Any) @auth(level: USER_EMAIL_UNVERIFIED) {
  auditLog_insert(data: {
    tenantId:   $tenantId
    userId:     $userId
    action:     $action
    resourceId: $resourceId
    metadata:   $metadata
  })
}
```

---

## Using the Generated SDK

```bash
npx firebase dataconnect:sdk:generate
```

```ts
// src/services/auditService.ts
import { getDataConnect } from 'firebase/data-connect'
import { connectorConfig, createAuditLog, getAuditLogs } from '@firebasegen/my-connector'

const dc = getDataConnect(connectorConfig)

export async function logAction(
  tenantId: string,
  userId: string,
  action: string,
  resourceId?: string,
  metadata?: Record<string, unknown>,
) {
  await createAuditLog(dc, { tenantId, userId, action, resourceId, metadata })
}

export async function fetchAuditLogs(tenantId: string, limit = 50) {
  const result = await getAuditLogs(dc, { tenantId, limit })
  return result.data.auditLogs
}
```

---

## Alternative: Direct Cloud SQL via Cloud Functions (when Data Connect not available)

```ts
// functions/src/lib/db.ts
import { Pool } from 'pg'
import { defineSecret } from 'firebase-functions/params'

const dbUrl = defineSecret('DATABASE_URL')

let pool: Pool | null = null

export function getPool(): Pool {
  if (!pool) {
    pool = new Pool({ connectionString: dbUrl.value(), max: 5, idleTimeoutMillis: 30_000 })
  }
  return pool
}
```

```ts
// functions/src/repositories/analyticsRepository.ts
import { getPool } from '../lib/db'

export async function insertEvent(tenantId: string, event: string, properties: object) {
  const pool = getPool()
  await pool.query(
    'INSERT INTO analytics_events (tenant_id, event, properties) VALUES ($1, $2, $3)',
    [tenantId, event, JSON.stringify(properties)],
  )
}

export async function getEventCounts(tenantId: string, days: number) {
  const pool = getPool()
  const { rows } = await pool.query(`
    SELECT event, COUNT(*) as count
    FROM analytics_events
    WHERE tenant_id = $1
      AND created_at > NOW() - INTERVAL '${days} days'
    GROUP BY event
    ORDER BY count DESC
  `, [tenantId])
  return rows
}
```

---

## Hybrid Pattern: Firestore + SQL

```ts
// Write to both for a transaction-critical record
export async function createOrder(order: Order) {
  // 1. Write to Cloud SQL for ACID compliance
  await insertOrder(order)

  // 2. Write denormalized summary to Firestore for real-time UI
  await setDoc(doc(db, `tenants/${order.tenantId}/orders/${order.id}`), {
    id: order.id,
    status: order.status,
    total: order.total,
    createdAt: serverTimestamp(),
  })
}
```

---

## Checklist

- [ ] Transactional or reporting data in Cloud SQL; real-time / flexible in Firestore.
- [ ] Data Connect schema includes `tenantId` on every table.
- [ ] Generated SDK used instead of raw SQL strings on client.
- [ ] Direct Cloud SQL access only via Cloud Functions (never exposed to client).
- [ ] `DATABASE_URL` stored in Firebase Secret Manager.
- [ ] Connection pool size appropriate for function max concurrency.
- [ ] Audit log writes are non-blocking (fire-and-forget with error capture).
