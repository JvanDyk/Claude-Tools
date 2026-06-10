# Skill: search-algolia

You are a search engineer integrating Algolia (or Firebase Search Extension) to provide fast, typo-tolerant full-text search over Firestore data.

---

## Architecture

```
Firestore writes
       │
Cloud Function (onWrite trigger)
       │
Algolia index (indexed, searchable)
       │
Client → Algolia SearchClient → Instant results
```

**Never** index to Algolia directly from the client — always via Cloud Functions.

---

## Setup

```bash
npm install algoliasearch react-instantsearch   # frontend
cd functions && npm install algoliasearch        # functions
```

---

## 1. Cloud Function — Keep Index in Sync

```ts
// functions/src/search/syncToAlgolia.ts
import { firestore } from 'firebase-functions/v2'
import { defineSecret } from 'firebase-functions/params'
import algoliasearch from 'algoliasearch'

const algoliaAppId  = defineSecret('ALGOLIA_APP_ID')
const algoliaApiKey = defineSecret('ALGOLIA_ADMIN_API_KEY')

function getIndex(tenantId: string) {
  const client = algoliasearch(algoliaAppId.value(), algoliaApiKey.value())
  return client.initIndex(`${tenantId}_posts`)   // tenant-scoped index
}

export const syncPostToAlgolia = firestore
  .document('tenants/{tenantId}/posts/{postId}')
  .onWrite(async (change, context) => {
    const { tenantId, postId } = context.params
    const index = getIndex(tenantId)

    if (!change.after.exists) {
      await index.deleteObject(postId)
      return
    }

    const data = change.after.data()!
    await index.saveObject({
      objectID: postId,
      tenantId,
      title:      data.title,
      body:       data.body?.slice(0, 500),  // truncate for index size
      author:     data.authorName,
      tags:       data.tags ?? [],
      status:     data.status,
      createdAt:  data.createdAt?.toMillis() ?? Date.now(),
    })
  })
```

---

## 2. Algolia Index Configuration

Set in Algolia dashboard (or via admin API):

```ts
// scripts/configureAlgolia.ts — run once
import algoliasearch from 'algoliasearch'

const client = algoliasearch(process.env.ALGOLIA_APP_ID!, process.env.ALGOLIA_ADMIN_API_KEY!)
const index  = client.initIndex('default_posts')

await index.setSettings({
  searchableAttributes: ['title', 'body', 'author', 'tags'],
  attributesForFaceting: ['status', 'tags', 'tenantId'],
  customRanking: ['desc(createdAt)'],
  typoTolerance: true,
  ignorePlurals: true,
  attributesToHighlight: ['title', 'body'],
  attributesToSnippet: ['body:30'],
  filters: 'status:published',   // default filter
})
```

---

## 3. Search Service (Frontend)

```ts
// src/services/searchService.ts
import algoliasearch from 'algoliasearch'
import { env } from '@/lib/env'
import { useTenantStore } from '@/stores/tenantStore'

const client = algoliasearch(env.NEXT_PUBLIC_ALGOLIA_APP_ID, env.NEXT_PUBLIC_ALGOLIA_SEARCH_KEY)

export function getSearchIndex(tenantId: string) {
  return client.initIndex(`${tenantId}_posts`)
}

export async function searchPosts(tenantId: string, query: string, page = 0) {
  const index = getSearchIndex(tenantId)
  return index.search(query, {
    hitsPerPage: 20,
    page,
    filters: 'status:published',
    attributesToRetrieve: ['objectID', 'title', 'body', 'author', 'createdAt'],
    highlightPreTag: '<mark class="bg-primary/20 text-on-surface">',
    highlightPostTag: '</mark>',
  })
}
```

---

## 4. React InstantSearch UI

```tsx
// src/features/search/components/SearchBox/SearchBox.tsx
'use client'
import { InstantSearch, SearchBox as AlgoliaSearchBox, Hits, Highlight, Pagination, RefinementList } from 'react-instantsearch'
import algoliasearch from 'algoliasearch'
import { useTenantStore } from '@/stores/tenantStore'
import { env } from '@/lib/env'

const client = algoliasearch(env.NEXT_PUBLIC_ALGOLIA_APP_ID, env.NEXT_PUBLIC_ALGOLIA_SEARCH_KEY)

function Hit({ hit }: { hit: any }) {
  return (
    <article className="flex flex-col gap-1 p-4 rounded-xl border border-outline-variant hover:bg-on-surface/4 cursor-pointer">
      <h3 className="text-title-medium">
        <Highlight attribute="title" hit={hit} />
      </h3>
      <p className="text-body-small text-on-surface-variant line-clamp-2">
        <Highlight attribute="body" hit={hit} />
      </p>
    </article>
  )
}

export function SearchInterface() {
  const tenantId = useTenantStore(s => s.tenantId)

  return (
    <InstantSearch searchClient={client} indexName={`${tenantId}_posts`}>
      <div className="flex flex-col gap-4">
        <AlgoliaSearchBox
          classNames={{
            input: 'w-full px-4 py-3 rounded-t-sm border-b-2 border-outline bg-surface-container-highest text-body-large outline-none focus:border-primary',
          }}
          placeholder="Search…"
        />
        <div className="flex gap-6">
          <aside className="w-48 shrink-0">
            <p className="text-label-small text-on-surface-variant mb-2">Tags</p>
            <RefinementList attribute="tags" />
          </aside>
          <div className="flex-1 flex flex-col gap-3">
            <Hits hitComponent={Hit} />
            <Pagination />
          </div>
        </div>
      </div>
    </InstantSearch>
  )
}
```

---

## 5. Search as You Type Hook (without InstantSearch)

```ts
// src/hooks/useSearch.ts
import { useState, useEffect, useCallback } from 'react'
import { searchPosts } from '@/services/searchService'
import { useTenantStore } from '@/stores/tenantStore'
import { useDebounce } from '@/hooks/useDebounce'

export function useSearch() {
  const tenantId = useTenantStore(s => s.tenantId)
  const [query, setQuery]   = useState('')
  const [results, setResults] = useState<any[]>([])
  const [loading, setLoading] = useState(false)
  const debouncedQuery = useDebounce(query, 300)

  useEffect(() => {
    if (!debouncedQuery.trim() || !tenantId) { setResults([]); return }
    setLoading(true)
    searchPosts(tenantId, debouncedQuery)
      .then(r => setResults(r.hits))
      .finally(() => setLoading(false))
  }, [debouncedQuery, tenantId])

  return { query, setQuery, results, loading }
}
```

```ts
// src/hooks/useDebounce.ts
import { useState, useEffect } from 'react'
export function useDebounce<T>(value: T, delay: number): T {
  const [debounced, setDebounced] = useState(value)
  useEffect(() => { const t = setTimeout(() => setDebounced(value), delay); return () => clearTimeout(t) }, [value, delay])
  return debounced
}
```

---

## Checklist

- [ ] Algolia secrets in Firebase Secret Manager (`ALGOLIA_ADMIN_API_KEY`).
- [ ] Client uses search-only API key (`NEXT_PUBLIC_ALGOLIA_SEARCH_KEY`) — never admin key.
- [ ] Index names are tenant-scoped (`${tenantId}_posts`).
- [ ] Firestore `onWrite` trigger keeps index in sync (create, update, delete).
- [ ] Index settings configured: searchable attributes, facets, ranking.
- [ ] `status:published` filter applied — unpublished content never searchable.
- [ ] Body text truncated to ~500 chars before indexing (index size/cost control).
- [ ] Highlights rendered with `<mark>` tags styled with brand colours.
