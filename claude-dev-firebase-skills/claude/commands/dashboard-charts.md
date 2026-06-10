# Skill: dashboard-charts

You are a data visualisation engineer implementing analytics dashboards with Recharts, following Material Design colour and typography standards.

---

## Setup

```bash
npm install recharts
npm install date-fns   # for date formatting
```

---

## Theme-Aware Chart Colours

```ts
// src/lib/chartColors.ts
export function getChartColors() {
  const style = getComputedStyle(document.documentElement)
  const rgb = (varName: string) => `rgb(${style.getPropertyValue(varName).trim()})`
  return {
    primary:           rgb('--color-primary'),
    secondary:         rgb('--color-secondary'),
    tertiary:          rgb('--color-tertiary'),
    success:           rgb('--color-success'),
    warning:           rgb('--color-warning'),
    error:             rgb('--color-error'),
    onSurfaceVariant:  rgb('--color-on-surface-variant'),
    outlineVariant:    rgb('--color-outline-variant'),
    surface:           rgb('--color-surface'),
    surfaceContainer:  rgb('--color-surface-container'),
  }
}

// Palette for multi-series charts (8 colours)
export const CHART_PALETTE = [
  'var(--color-primary)',
  'var(--color-secondary)',
  'var(--color-tertiary)',
  '#4CAF50', '#FF9800', '#00BCD4', '#9C27B0', '#FF5722',
].map(c => c.startsWith('var') ? `rgb(${getComputedStyle(document.documentElement).getPropertyValue(c.slice(4,-1)).trim()})` : c)
```

---

## 1. Line Chart

```tsx
// src/components/organisms/LineChart/LineChart.tsx
'use client'
import {
  LineChart as ReLineChart, Line, XAxis, YAxis, CartesianGrid,
  Tooltip, Legend, ResponsiveContainer,
} from 'recharts'
import { format } from 'date-fns'
import { cn } from '@/lib/cn'

interface DataPoint { date: string; [key: string]: string | number }

interface LineChartProps {
  data: DataPoint[]
  lines: { key: string; label: string; color?: string }[]
  title?: string
  xAxisFormat?: (v: string) => string
  height?: number
}

function CustomTooltip({ active, payload, label }: any) {
  if (!active || !payload?.length) return null
  return (
    <div className="bg-surface-container rounded-xl shadow-elevation2 p-3 text-body-small">
      <p className="text-label-small text-on-surface-variant mb-1.5">{label}</p>
      {payload.map((p: any) => (
        <p key={p.dataKey} style={{ color: p.color }}>
          {p.name}: <span className="font-semibold">{p.value.toLocaleString()}</span>
        </p>
      ))}
    </div>
  )
}

export function LineChart({ data, lines, title, xAxisFormat, height = 300 }: LineChartProps) {
  const colors = ['rgb(var(--color-primary))', 'rgb(var(--color-secondary))', 'rgb(var(--color-tertiary))']

  return (
    <div className="rounded-xl border border-outline-variant p-4 bg-surface">
      {title && <h3 className="text-title-medium mb-4">{title}</h3>}
      <ResponsiveContainer width="100%" height={height}>
        <ReLineChart data={data} margin={{ top: 4, right: 16, left: 0, bottom: 0 }}>
          <CartesianGrid strokeDasharray="3 3" stroke="rgb(var(--color-outline-variant))" />
          <XAxis
            dataKey="date"
            tickFormatter={xAxisFormat}
            tick={{ fontSize: 12, fill: 'rgb(var(--color-on-surface-variant))' }}
            axisLine={{ stroke: 'rgb(var(--color-outline-variant))' }}
            tickLine={false}
          />
          <YAxis
            tick={{ fontSize: 12, fill: 'rgb(var(--color-on-surface-variant))' }}
            axisLine={false}
            tickLine={false}
            width={40}
          />
          <Tooltip content={<CustomTooltip />} />
          <Legend iconType="circle" iconSize={8} wrapperStyle={{ fontSize: '12px' }} />
          {lines.map((line, i) => (
            <Line
              key={line.key}
              type="monotone"
              dataKey={line.key}
              name={line.label}
              stroke={line.color ?? colors[i % colors.length]}
              strokeWidth={2}
              dot={false}
              activeDot={{ r: 4 }}
            />
          ))}
        </ReLineChart>
      </ResponsiveContainer>
    </div>
  )
}
```

---

## 2. Bar Chart

```tsx
// src/components/organisms/BarChart/BarChart.tsx
'use client'
import { BarChart as ReBarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer, Cell } from 'recharts'

interface BarChartProps {
  data: { label: string; value: number; color?: string }[]
  title?: string
  horizontal?: boolean
  height?: number
}

export function BarChart({ data, title, horizontal, height = 300 }: BarChartProps) {
  return (
    <div className="rounded-xl border border-outline-variant p-4 bg-surface">
      {title && <h3 className="text-title-medium mb-4">{title}</h3>}
      <ResponsiveContainer width="100%" height={height}>
        <ReBarChart
          data={data}
          layout={horizontal ? 'vertical' : 'horizontal'}
          margin={{ top: 4, right: 16, left: 0, bottom: 0 }}
        >
          <CartesianGrid strokeDasharray="3 3" stroke="rgb(var(--color-outline-variant))" />
          {horizontal
            ? <><YAxis type="category" dataKey="label" width={80} tick={{ fontSize: 12, fill: 'rgb(var(--color-on-surface-variant))' }} tickLine={false} axisLine={false} />
               <XAxis type="number" tick={{ fontSize: 12, fill: 'rgb(var(--color-on-surface-variant))' }} tickLine={false} axisLine={false} /></>
            : <><XAxis dataKey="label" tick={{ fontSize: 12, fill: 'rgb(var(--color-on-surface-variant))' }} tickLine={false} axisLine={false} />
               <YAxis tick={{ fontSize: 12, fill: 'rgb(var(--color-on-surface-variant))' }} tickLine={false} axisLine={{ stroke: 'rgb(var(--color-outline-variant))' }} width={40} /></>
          }
          <Tooltip
            contentStyle={{ background: 'rgb(var(--color-surface-container))', border: 'none', borderRadius: '12px', fontSize: '12px' }}
            cursor={{ fill: 'rgb(var(--color-on-surface) / 0.04)' }}
          />
          <Bar dataKey="value" radius={[4, 4, 0, 0]} maxBarSize={48}>
            {data.map((entry, i) => (
              <Cell key={i} fill={entry.color ?? 'rgb(var(--color-primary))'} />
            ))}
          </Bar>
        </ReBarChart>
      </ResponsiveContainer>
    </div>
  )
}
```

---

## 3. Donut Chart

```tsx
// src/components/organisms/DonutChart/DonutChart.tsx
'use client'
import { PieChart, Pie, Cell, Tooltip, ResponsiveContainer, Legend } from 'recharts'

interface DonutChartProps {
  data: { name: string; value: number; color?: string }[]
  title?: string
  centerLabel?: string
  height?: number
}

const COLORS = [
  'rgb(var(--color-primary))', 'rgb(var(--color-secondary))', 'rgb(var(--color-tertiary))',
  'rgb(var(--color-success))', 'rgb(var(--color-warning))', 'rgb(var(--color-error))',
]

export function DonutChart({ data, title, centerLabel, height = 280 }: DonutChartProps) {
  const total = data.reduce((s, d) => s + d.value, 0)
  return (
    <div className="rounded-xl border border-outline-variant p-4 bg-surface">
      {title && <h3 className="text-title-medium mb-4">{title}</h3>}
      <ResponsiveContainer width="100%" height={height}>
        <PieChart>
          <Pie data={data} cx="50%" cy="50%" innerRadius="55%" outerRadius="75%"
            paddingAngle={2} dataKey="value" strokeWidth={0}>
            {data.map((_, i) => <Cell key={i} fill={_.color ?? COLORS[i % COLORS.length]} />)}
          </Pie>
          <Tooltip
            contentStyle={{ background: 'rgb(var(--color-surface-container))', border: 'none', borderRadius: '12px', fontSize: '12px' }}
            formatter={(v: number) => [`${((v / total) * 100).toFixed(1)}%  (${v.toLocaleString()})`, '']}
          />
          <Legend iconType="circle" iconSize={8} wrapperStyle={{ fontSize: '12px' }} />
        </PieChart>
      </ResponsiveContainer>
      {centerLabel && (
        <p className="text-center text-title-large -mt-2 mb-2">{centerLabel}</p>
      )}
    </div>
  )
}
```

---

## 4. Stat Cards

```tsx
// src/components/molecules/StatCard/StatCard.tsx
import { cn } from '@/lib/cn'
import { TrendingUp, TrendingDown, Minus } from 'lucide-react'

interface StatCardProps {
  label: string
  value: string | number
  change?: number   // percent change (+/-)
  prefix?: string
  suffix?: string
  icon?: React.ReactNode
}

export function StatCard({ label, value, change, prefix, suffix, icon }: StatCardProps) {
  const isPositive = change !== undefined && change > 0
  const isNegative = change !== undefined && change < 0
  return (
    <div className="rounded-xl border border-outline-variant p-5 bg-surface flex flex-col gap-2">
      <div className="flex items-center justify-between">
        <span className="text-label-medium text-on-surface-variant">{label}</span>
        {icon && <div className="text-on-surface-variant">{icon}</div>}
      </div>
      <p className="text-display-small font-semibold">
        {prefix}<span>{typeof value === 'number' ? value.toLocaleString() : value}</span>{suffix}
      </p>
      {change !== undefined && (
        <div className={cn('flex items-center gap-1 text-label-medium',
          isPositive ? 'text-success' : isNegative ? 'text-error' : 'text-on-surface-variant')}>
          {isPositive ? <TrendingUp className="h-4 w-4" /> : isNegative ? <TrendingDown className="h-4 w-4" /> : <Minus className="h-4 w-4" />}
          {Math.abs(change).toFixed(1)}% vs last period
        </div>
      )}
    </div>
  )
}
```

---

## Checklist

- [ ] Charts use CSS variable colours — they update on dark mode toggle.
- [ ] All charts are wrapped in `ResponsiveContainer` for mobile support.
- [ ] Tooltips styled with surface-container + no border.
- [ ] `StatCard` shows trend indicator coloured green/red/neutral.
- [ ] Charts are dynamically imported (heavy library — code split).
- [ ] Loading state shows `<SkeletonCard />` at same height as chart.
- [ ] Chart data fetched with TanStack Query — stale-while-revalidate.
