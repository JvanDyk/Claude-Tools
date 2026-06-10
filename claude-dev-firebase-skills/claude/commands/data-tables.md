# Skill: data-tables

You are a UI engineer implementing feature-rich data tables with sorting, filtering, pagination, and row actions using TanStack Table v8.

---

## Setup

```bash
npm install @tanstack/react-table
```

---

## 1. Column Definitions Pattern

```tsx
// src/components/organisms/DataTable/columns.tsx
import { createColumnHelper, type ColumnDef } from '@tanstack/react-table'
import { Avatar } from '@/components/atoms/Avatar'
import { Badge } from '@/components/atoms/Badge'
import { Button } from '@/components/atoms/Button'
import { MoreVertical, Edit, Trash2 } from 'lucide-react'

const col = createColumnHelper<UserProfile>()

export const userColumns: ColumnDef<UserProfile, any>[] = [
  col.accessor('displayName', {
    header: 'Name',
    cell: info => (
      <div className="flex items-center gap-3">
        <Avatar src={info.row.original.photoURL} name={info.getValue()} size="sm" />
        <div>
          <p className="text-body-medium font-medium">{info.getValue()}</p>
          <p className="text-body-small text-on-surface-variant">{info.row.original.email}</p>
        </div>
      </div>
    ),
    enableSorting: true,
  }),
  col.accessor('roles', {
    header: 'Role',
    cell: info => (
      <div className="flex gap-1 flex-wrap">
        {info.getValue<string[]>().map(r => (
          <span key={r} className="px-2 py-0.5 rounded-full text-label-small bg-secondary-container text-on-secondary-container">
            {r}
          </span>
        ))}
      </div>
    ),
    enableSorting: false,
  }),
  col.accessor('createdAt', {
    header: 'Joined',
    cell: info => new Intl.DateTimeFormat('en', { dateStyle: 'medium' }).format(info.getValue()?.toDate?.() ?? info.getValue()),
    enableSorting: true,
  }),
  col.display({
    id: 'actions',
    header: '',
    cell: info => <RowActions row={info.row.original} />,
  }),
]
```

---

## 2. DataTable Component

```tsx
// src/components/organisms/DataTable/DataTable.tsx
'use client'
import {
  flexRender, getCoreRowModel, getSortedRowModel, getFilteredRowModel,
  getPaginationRowModel, useReactTable,
  type ColumnDef, type SortingState,
} from '@tanstack/react-table'
import { useState } from 'react'
import { ChevronUp, ChevronDown, ChevronsUpDown } from 'lucide-react'
import { cn } from '@/lib/cn'
import { TextField } from '@/components/atoms/TextField'
import { Button } from '@/components/atoms/Button'
import { Skeleton } from '@/components/atoms/Skeleton'

interface DataTableProps<T> {
  data: T[]
  columns: ColumnDef<T, any>[]
  loading?: boolean
  searchPlaceholder?: string
  pageSize?: number
}

export function DataTable<T>({ data, columns, loading, searchPlaceholder, pageSize = 20 }: DataTableProps<T>) {
  const [sorting, setSorting]   = useState<SortingState>([])
  const [globalFilter, setGlobalFilter] = useState('')

  const table = useReactTable({
    data,
    columns,
    state:    { sorting, globalFilter },
    onSortingChange: setSorting,
    onGlobalFilterChange: setGlobalFilter,
    getCoreRowModel:       getCoreRowModel(),
    getSortedRowModel:     getSortedRowModel(),
    getFilteredRowModel:   getFilteredRowModel(),
    getPaginationRowModel: getPaginationRowModel(),
    initialState: { pagination: { pageSize } },
  })

  return (
    <div className="flex flex-col gap-4">
      {/* Search */}
      {searchPlaceholder && (
        <TextField
          label=""
          placeholder={searchPlaceholder}
          value={globalFilter}
          onChange={e => setGlobalFilter(e.target.value)}
        />
      )}

      {/* Table */}
      <div className="overflow-x-auto rounded-xl border border-outline-variant">
        <table className="w-full border-collapse text-body-medium">
          <thead className="bg-surface-container">
            {table.getHeaderGroups().map(hg => (
              <tr key={hg.id}>
                {hg.headers.map(header => (
                  <th
                    key={header.id}
                    className={cn(
                      'px-4 py-3 text-left text-label-small text-on-surface-variant',
                      header.column.getCanSort() && 'cursor-pointer select-none hover:text-on-surface',
                    )}
                    onClick={header.column.getToggleSortingHandler()}
                  >
                    <div className="flex items-center gap-1">
                      {flexRender(header.column.columnDef.header, header.getContext())}
                      {header.column.getCanSort() && (
                        header.column.getIsSorted() === 'asc'  ? <ChevronUp className="h-3.5 w-3.5" /> :
                        header.column.getIsSorted() === 'desc' ? <ChevronDown className="h-3.5 w-3.5" /> :
                        <ChevronsUpDown className="h-3.5 w-3.5 opacity-40" />
                      )}
                    </div>
                  </th>
                ))}
              </tr>
            ))}
          </thead>
          <tbody className="divide-y divide-outline-variant">
            {loading
              ? Array.from({ length: 5 }).map((_, i) => (
                  <tr key={i}>
                    {columns.map((_, j) => (
                      <td key={j} className="px-4 py-4">
                        <Skeleton height="1rem" />
                      </td>
                    ))}
                  </tr>
                ))
              : table.getRowModel().rows.map(row => (
                  <tr key={row.id} className="hover:bg-on-surface/4 transition-colors">
                    {row.getVisibleCells().map(cell => (
                      <td key={cell.id} className="px-4 py-3">
                        {flexRender(cell.column.columnDef.cell, cell.getContext())}
                      </td>
                    ))}
                  </tr>
                ))
            }
          </tbody>
        </table>
      </div>

      {/* Pagination */}
      <div className="flex items-center justify-between gap-4">
        <span className="text-body-small text-on-surface-variant">
          Page {table.getState().pagination.pageIndex + 1} of {table.getPageCount()}
          {' '}({table.getFilteredRowModel().rows.length} rows)
        </span>
        <div className="flex gap-2">
          <Button variant="outlined" onClick={() => table.previousPage()} disabled={!table.getCanPreviousPage()}>Previous</Button>
          <Button variant="outlined" onClick={() => table.nextPage()} disabled={!table.getCanNextPage()}>Next</Button>
        </div>
      </div>
    </div>
  )
}
```

---

## 3. Row Actions Menu

```tsx
// src/components/molecules/RowActions/RowActions.tsx
'use client'
import * as DropdownMenu from '@radix-ui/react-dropdown-menu'
import { MoreVertical, Edit, Trash2 } from 'lucide-react'
import { cn } from '@/lib/cn'

interface Action<T> { label: string; icon: React.ReactNode; onClick: (row: T) => void; destructive?: boolean }

export function RowActions<T>({ row, actions }: { row: T; actions: Action<T>[] }) {
  return (
    <DropdownMenu.Root>
      <DropdownMenu.Trigger asChild>
        <button className="p-1.5 rounded-full hover:bg-on-surface/8 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary" aria-label="Row actions">
          <MoreVertical className="h-4 w-4 text-on-surface-variant" />
        </button>
      </DropdownMenu.Trigger>
      <DropdownMenu.Portal>
        <DropdownMenu.Content align="end" sideOffset={4}
          className="bg-surface-container rounded-xl shadow-elevation2 overflow-hidden min-w-40 z-50 p-1">
          {actions.map(action => (
            <DropdownMenu.Item
              key={action.label}
              onClick={() => action.onClick(row)}
              className={cn(
                'flex items-center gap-3 px-3 py-2.5 rounded-lg text-body-large cursor-pointer outline-none',
                action.destructive
                  ? 'text-error hover:bg-error-container'
                  : 'text-on-surface hover:bg-on-surface/8',
              )}
            >
              {action.icon}
              {action.label}
            </DropdownMenu.Item>
          ))}
        </DropdownMenu.Content>
      </DropdownMenu.Portal>
    </DropdownMenu.Root>
  )
}
```

---

## 4. Infinite Scroll Table (Firestore cursor)

```tsx
// src/components/organisms/InfiniteTable/InfiniteTable.tsx
import { useRef, useCallback, useEffect } from 'react'
import { Spinner } from '@/components/atoms/Spinner'

interface InfiniteTableProps<T> {
  items: T[]
  hasMore: boolean
  onLoadMore: () => void
  loading: boolean
  renderRow: (item: T) => React.ReactNode
  headers: string[]
}

export function InfiniteTable<T>({ items, hasMore, onLoadMore, loading, renderRow, headers }: InfiniteTableProps<T>) {
  const sentinelRef = useRef<HTMLDivElement>(null)

  const observer = useRef<IntersectionObserver | null>(null)
  const sentinelCallback = useCallback((node: HTMLDivElement | null) => {
    if (observer.current) observer.current.disconnect()
    if (!node) return
    observer.current = new IntersectionObserver(entries => {
      if (entries[0].isIntersecting && hasMore && !loading) onLoadMore()
    })
    observer.current.observe(node)
  }, [hasMore, loading, onLoadMore])

  return (
    <div>
      <table className="w-full border-collapse text-body-medium">
        <thead className="bg-surface-container">
          <tr>{headers.map(h => <th key={h} className="px-4 py-3 text-left text-label-small text-on-surface-variant">{h}</th>)}</tr>
        </thead>
        <tbody className="divide-y divide-outline-variant">
          {items.map((item, i) => <tr key={i} className="hover:bg-on-surface/4 transition-colors">{renderRow(item)}</tr>)}
        </tbody>
      </table>
      <div ref={sentinelCallback} />
      {loading && <div className="flex justify-center py-4"><Spinner /></div>}
    </div>
  )
}
```

---

## Checklist

- [ ] Columns sortable where data type supports it.
- [ ] Global search filters all visible columns.
- [ ] Loading state shows skeleton rows (not blank).
- [ ] Row actions use dropdown — no inline buttons cluttering rows.
- [ ] Destructive actions styled red in dropdown.
- [ ] Pagination shows page count and total rows.
- [ ] Infinite scroll table uses IntersectionObserver — no scroll event listeners.
- [ ] Table is horizontally scrollable on mobile (`overflow-x-auto`).
