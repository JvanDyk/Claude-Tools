# Skill: security-middleware

You are a security engineer implementing server-side protective middleware: rate limiting, IP blocking, suspicious-path detection, and bot mitigation.

---

## 1. Next.js Middleware (Edge) — First Line of Defence

```ts
// src/middleware.ts
import { NextRequest, NextResponse } from 'next/server'
import { rateLimitEdge }   from './lib/edgeRateLimit'
import { isBlockedIp }     from './lib/ipBlocklist'
import { isSuspiciousPath } from './lib/suspiciousPaths'
import { isBotRequest }    from './lib/botDetection'

export const config = {
  matcher: ['/((?!_next/static|_next/image|favicon.ico).*)'],
}

export async function middleware(req: NextRequest) {
  const ip = req.ip ?? req.headers.get('x-forwarded-for')?.split(',')[0].trim() ?? 'unknown'
  const path = req.nextUrl.pathname

  // 1. Blocked IP list (stored in KV or env)
  if (await isBlockedIp(ip)) {
    return new NextResponse('Forbidden', { status: 403 })
  }

  // 2. Suspicious path probing (WordPress, phpMyAdmin, etc.)
  if (isSuspiciousPath(path)) {
    console.warn(`[Security] Suspicious path probe: ${ip} → ${path}`)
    // Add to block-candidate list; return 404 to not reveal structure
    return new NextResponse('Not found', { status: 404 })
  }

  // 3. Bot detection (missing UA or obvious scanner UA)
  if (isBotRequest(req.headers.get('user-agent') ?? '')) {
    return new NextResponse('Forbidden', { status: 403 })
  }

  // 4. Rate limiting
  const rateLimitResult = await rateLimitEdge(ip, path)
  if (!rateLimitResult.allowed) {
    return new NextResponse('Too Many Requests', {
      status: 429,
      headers: { 'Retry-After': String(rateLimitResult.retryAfter) },
    })
  }

  const res = NextResponse.next()

  // Security headers
  res.headers.set('X-Frame-Options',         'DENY')
  res.headers.set('X-Content-Type-Options',  'nosniff')
  res.headers.set('Referrer-Policy',         'strict-origin-when-cross-origin')

  return res
}
```

---

## 2. Suspicious Path Detection

```ts
// src/lib/suspiciousPaths.ts
const SUSPICIOUS_PATTERNS = [
  /\.php$/i,
  /wp-(admin|login|content|includes)/i,
  /phpMyAdmin/i,
  /\.(env|git|svn|htaccess|htpasswd)$/i,
  /\/(config|backup|dump|sql|db)\//i,
  /admin\.asp/i,
  /shell\.jsp/i,
  /eval\(/i,
  /%2e%2e/i,                    // URL-encoded ..
  /\.\.\/\.\.\//,               // path traversal
  /\/(xmlrpc|rpc)\.php/i,
]

export function isSuspiciousPath(path: string): boolean {
  return SUSPICIOUS_PATTERNS.some(p => p.test(path))
}
```

---

## 3. Bot Detection

```ts
// src/lib/botDetection.ts
const BAD_BOT_PATTERNS = [
  /sqlmap/i, /nikto/i, /nmap/i, /masscan/i, /zgrab/i,
  /python-requests/i, /go-http-client/i, /curl\//i, /wget\//i,
  /scrapy/i, /libwww/i, /lwp-trivial/i,
]

const EMPTY_UA_THRESHOLD = true   // block empty user agents in production

export function isBotRequest(ua: string): boolean {
  if (EMPTY_UA_THRESHOLD && !ua) return true
  return BAD_BOT_PATTERNS.some(p => p.test(ua))
}
```

---

## 4. Edge Rate Limiting (using Upstash Redis or Vercel KV)

```ts
// src/lib/edgeRateLimit.ts
// Using Upstash Redis for distributed rate limiting at the Edge
import { Ratelimit } from '@upstash/ratelimit'
import { Redis }     from '@upstash/redis'

const redis = new Redis({
  url:   process.env.UPSTASH_REDIS_REST_URL!,
  token: process.env.UPSTASH_REDIS_REST_TOKEN!,
})

const limiter = new Ratelimit({
  redis,
  limiter: Ratelimit.slidingWindow(60, '1 m'),   // 60 req/min per IP
  analytics: true,
})

const strictLimiter = new Ratelimit({
  redis,
  limiter: Ratelimit.slidingWindow(10, '1 m'),   // strict for auth endpoints
  analytics: true,
})

export async function rateLimitEdge(ip: string, path: string) {
  const isAuthPath = /^\/(api\/)?(login|register|forgot-password|verify)/.test(path)
  const lim = isAuthPath ? strictLimiter : limiter
  const result = await lim.limit(ip)
  return {
    allowed: result.success,
    remaining: result.remaining,
    retryAfter: Math.round((result.reset - Date.now()) / 1000),
  }
}
```

**Fallback (no Redis)** — in-memory for single-instance dev:
```ts
// For local dev without Redis: use a simple Map (not distributed)
const hits = new Map<string, { count: number; windowStart: number }>()

export async function rateLimitEdge(ip: string, _path: string) {
  const now = Date.now()
  const entry = hits.get(ip)
  if (!entry || now - entry.windowStart > 60_000) {
    hits.set(ip, { count: 1, windowStart: now })
    return { allowed: true, remaining: 59, retryAfter: 0 }
  }
  entry.count++
  const allowed = entry.count <= 60
  return { allowed, remaining: Math.max(0, 60 - entry.count), retryAfter: allowed ? 0 : 60 }
}
```

---

## 5. IP Blocklist (Cloud Functions)

```ts
// functions/src/middleware/ipBlocklist.ts
import * as admin from 'firebase-admin'

export async function addToBlocklist(ip: string, reason: string, ttlHours = 24) {
  const db = admin.firestore()
  await db.doc(`security/blocklist/ips/${ip.replace(/\./g, '_')}`).set({
    ip, reason, blockedAt: new Date(),
    expiresAt: new Date(Date.now() + ttlHours * 3600_000),
  })
}

export async function isBlockedIp(ip: string): Promise<boolean> {
  const db = admin.firestore()
  const snap = await db.doc(`security/blocklist/ips/${ip.replace(/\./g, '_')}`).get()
  if (!snap.exists) return false
  const data = snap.data()!
  if (data.expiresAt.toDate() < new Date()) {
    await snap.ref.delete()
    return false
  }
  return true
}
```

Auto-block IPs after repeated suspicious path probes (Cloud Function trigger):

```ts
// functions/src/triggers/onSuspiciousActivity.ts
export const onSuspiciousActivity = firestore
  .document('security/activity/events/{eventId}')
  .onCreate(async (snap) => {
    const { ip, type } = snap.data()
    if (type !== 'suspicious-path') return

    const db = admin.firestore()
    const countRef = db.doc(`security/activity/counts/${ip.replace(/\./g, '_')}`)
    const countSnap = await countRef.get()
    const current = countSnap.data()?.count ?? 0

    if (current + 1 >= 5) {
      await addToBlocklist(ip, 'Repeated suspicious path probing', 72)
    } else {
      await countRef.set({ count: current + 1, ip }, { merge: true })
    }
  })
```

---

## 6. Security Headers Summary

| Header | Value |
|---|---|
| `Content-Security-Policy` | See `/firebase-security` |
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains; preload` |
| `X-Frame-Options` | `DENY` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` |

---

## Checklist

- [ ] `src/middleware.ts` present and matched to all routes.
- [ ] Suspicious path probe returns 404 (not 200 or 500).
- [ ] Empty/bad user-agents blocked in production.
- [ ] Rate limiter: 60 req/min general, 10 req/min auth routes.
- [ ] IP blocklist Firestore collection has TTL policy enabled.
- [ ] Auto-block fires after 5 suspicious probes from same IP.
- [ ] Security headers set on all responses.
- [ ] `isBlockedIp` check in Next.js middleware and Cloud Function middleware.
