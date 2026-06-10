# Skill: seo

You are an SEO engineer implementing server-side SEO for a Next.js application deployed to Firebase Hosting + Cloud Run.

---

## Framework Decision

| Scenario | Choice | Why |
|---|---|---|
| Content/marketing pages needing indexing | **Next.js App Router (SSR/SSG)** | Server renders full HTML — Googlebot indexes without JS |
| Auth-gated SPA dashboard | React SPA (CRA/Vite) | Behind login — no public indexing needed |
| Hybrid (landing + app) | Next.js (route groups) | `(marketing)` group SSR, `(app)` group client-only |

---

## Next.js Metadata API (App Router)

### Static metadata

```ts
// src/app/(marketing)/page.tsx
import type { Metadata } from 'next'

export const metadata: Metadata = {
  title: 'YourApp — Tagline',
  description: 'Short description under 160 chars',
  keywords: ['keyword1', 'keyword2'],
  openGraph: {
    title:       'YourApp — Tagline',
    description: 'Short description',
    url:         'https://yourapp.com',
    siteName:    'YourApp',
    images: [{ url: 'https://yourapp.com/og-image.png', width: 1200, height: 630 }],
    type: 'website',
  },
  twitter: {
    card:        'summary_large_image',
    title:       'YourApp — Tagline',
    description: 'Short description',
    images:      ['https://yourapp.com/og-image.png'],
  },
  alternates: {
    canonical: 'https://yourapp.com',
  },
  robots: {
    index: true,
    follow: true,
    googleBot: { index: true, follow: true, 'max-image-preview': 'large' },
  },
}
```

### Dynamic metadata (per page)

```ts
// src/app/(marketing)/blog/[slug]/page.tsx
import type { Metadata } from 'next'

export async function generateMetadata({ params }: { params: { slug: string } }): Promise<Metadata> {
  const post = await getPost(params.slug)
  return {
    title: `${post.title} | YourApp Blog`,
    description: post.excerpt,
    openGraph: {
      title: post.title,
      description: post.excerpt,
      images: [{ url: post.coverImageUrl }],
    },
    alternates: { canonical: `https://yourapp.com/blog/${params.slug}` },
  }
}
```

---

## Structured Data (JSON-LD)

```tsx
// src/components/atoms/JsonLd/JsonLd.tsx
interface JsonLdProps { data: Record<string, unknown> }

export function JsonLd({ data }: JsonLdProps) {
  return (
    <script
      type="application/ld+json"
      dangerouslySetInnerHTML={{ __html: JSON.stringify(data) }}
    />
  )
}
```

```tsx
// Usage in a page component
<JsonLd data={{
  '@context': 'https://schema.org',
  '@type': 'WebSite',
  name: 'YourApp',
  url: 'https://yourapp.com',
  potentialAction: {
    '@type': 'SearchAction',
    target: 'https://yourapp.com/search?q={search_term_string}',
    'query-input': 'required name=search_term_string',
  },
}} />
```

---

## Sitemap (auto-generated)

```ts
// src/app/sitemap.ts
import type { MetadataRoute } from 'next'

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const posts = await getAllPublishedPosts()
  return [
    { url: 'https://yourapp.com', lastModified: new Date(), changeFrequency: 'weekly', priority: 1 },
    { url: 'https://yourapp.com/pricing', changeFrequency: 'monthly', priority: 0.8 },
    ...posts.map(post => ({
      url:            `https://yourapp.com/blog/${post.slug}`,
      lastModified:   post.updatedAt,
      changeFrequency: 'weekly' as const,
      priority:        0.7,
    })),
  ]
}
```

---

## Robots.txt

```ts
// src/app/robots.ts
import type { MetadataRoute } from 'next'

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [
      { userAgent: '*', allow: '/', disallow: ['/dashboard/', '/api/', '/_next/'] },
    ],
    sitemap: 'https://yourapp.com/sitemap.xml',
  }
}
```

---

## Deploy to Firebase (Next.js SSR)

Next.js SSR on Firebase requires **Cloud Run** or the `@firebase/app-hosting-adapter`:

```bash
npm install @firebase/app-hosting-adapter
# or deploy via Cloud Run with a Dockerfile
```

**`firebase.json`** for App Hosting (Firebase App Hosting — GA 2024):
```json
{
  "hosting": {
    "source": ".",
    "ignore": ["firebase.json", "**/.*", "**/node_modules/**"]
  }
}
```

**`apphosting.yaml`**:
```yaml
runConfig:
  minInstances: 0
  maxInstances: 10
  concurrency: 80
  cpu: 1
  memoryMiB: 512
```

---

## Core Web Vitals Checklist

| Metric | Target | Tactic |
|---|---|---|
| LCP | < 2.5 s | `priority` on hero images; font preload |
| CLS | < 0.1 | Size all images/embeds; no dynamic content above fold |
| INP | < 200 ms | Remove long tasks; debounce inputs |
| TTFB | < 600 ms | SSG for static pages; CDN caching |

---

## Checklist

- [ ] Every public page has `<title>`, `<meta name="description">`, OG tags.
- [ ] `sitemap.ts` and `robots.ts` present and returning correct URLs.
- [ ] JSON-LD added to homepage, pricing, and blog posts.
- [ ] Hero images use `<Image priority />`.
- [ ] All images have `alt` text.
- [ ] Canonical URLs set on all pages.
- [ ] No `<h1>` on marketing pages contains keyword stuffing.
- [ ] Core Web Vitals measured with Lighthouse CI in CI/CD pipeline.
- [ ] 404 page returns HTTP 404 (not 200 with blank content).
- [ ] Firebase App Hosting or Cloud Run configured for SSR.
