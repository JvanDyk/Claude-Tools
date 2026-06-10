# Skill: md3-component-gallery

You are a UI engineer building a living component gallery — a single `/dev/components` page that showcases every MD3 component with all variants, states, and interactive controls. It is admin-gated and excluded from production builds.

Reference: https://m3.material.io/components

---

## Purpose

1. **Visual regression testing** — see all components at a glance after theme changes.
2. **Developer reference** — shows usage code alongside each component.
3. **Design sign-off** — designers review all states before launch.
4. **Theme validation** — after saving a new theme, visit this page to confirm everything looks correct.

---

## Route Setup

```tsx
// apps/web/src/app/(protected)/dev/components/page.tsx
import { PermissionGate } from '@/components/atoms/PermissionGate'
import { ComponentGallery } from '@/features/dev-tools/components/ComponentGallery'

export default function ComponentsPage() {
  if (process.env.NODE_ENV === 'production' && process.env.ENABLE_DEV_TOOLS !== 'true') {
    return null  // completely removed from prod unless explicitly enabled
  }
  return (
    <PermissionGate permission="settings:manage">
      <ComponentGallery />
    </PermissionGate>
  )
}
```

---

## Gallery Page Structure

```tsx
// apps/web/src/features/dev-tools/components/ComponentGallery/ComponentGallery.tsx
'use client'
import { useState } from 'react'
import { Tabs, TabContent } from '@/components/molecules/Tabs'

const SECTIONS = [
  'Actions', 'Communication', 'Containment',
  'Navigation', 'Selection', 'Text inputs', 'Typography', 'Elevation',
]

export function ComponentGallery() {
  return (
    <div className="max-w-6xl mx-auto p-6">
      <h1 className="text-display-small mb-2">Component Gallery</h1>
      <p className="text-body-medium text-on-surface-variant mb-8">
        All Material Design 3 components with every variant and state.
      </p>
      <Tabs tabs={SECTIONS.map(s => ({ value: s.toLowerCase().replace(' ','-'), label: s }))}>
        <TabContent value="actions">    <ActionsSection />    </TabContent>
        <TabContent value="communication"><CommunicationSection /></TabContent>
        <TabContent value="containment"><ContainmentSection /></TabContent>
        <TabContent value="navigation"> <NavigationSection /> </TabContent>
        <TabContent value="selection">  <SelectionSection />  </TabContent>
        <TabContent value="text-inputs"><TextInputsSection /> </TabContent>
        <TabContent value="typography"> <TypographySection /> </TabContent>
        <TabContent value="elevation">  <ElevationSection />  </TabContent>
      </Tabs>
    </div>
  )
}
```

---

## Section Implementations

### ActionsSection — Buttons + FAB + Icon Button

```tsx
function ActionsSection() {
  const [loading, setLoading] = useState(false)
  return (
    <GallerySection title="Buttons" spec="https://m3.material.io/components/buttons/overview">
      <GalleryRow label="Variants">
        <Button variant="filled">Filled</Button>
        <Button variant="tonal">Tonal</Button>
        <Button variant="outlined">Outlined</Button>
        <Button variant="text">Text</Button>
        <Button variant="elevated">Elevated</Button>
      </GalleryRow>
      <GalleryRow label="States">
        <Button variant="filled" disabled>Disabled</Button>
        <Button variant="filled" loading={loading} onClick={() => { setLoading(true); setTimeout(() => setLoading(false), 2000) }}>
          Loading
        </Button>
      </GalleryRow>
      <GalleryRow label="FAB">
        <FAB icon={<Plus className="h-6 w-6" />} size="small" />
        <FAB icon={<Plus className="h-6 w-6" />} size="medium" />
        <FAB icon={<Plus className="h-6 w-6" />} label="Create" />
        <FAB icon={<Plus className="h-6 w-6" />} size="large" />
      </GalleryRow>
    </GallerySection>
  )
}
```

### CommunicationSection — Badges, Progress, Snackbar/Toast

```tsx
function CommunicationSection() {
  return (
    <GallerySection title="Badges" spec="https://m3.material.io/components/badges/overview">
      <GalleryRow label="Dot badge">
        <Badge dot><Button variant="outlined">Inbox</Button></Badge>
      </GalleryRow>
      <GalleryRow label="Number badge">
        <Badge count={5}><Button variant="outlined">Messages</Button></Badge>
        <Badge count={99}><Button variant="outlined">99</Button></Badge>
        <Badge count={100}><Button variant="outlined">99+</Button></Badge>
      </GalleryRow>
      <GallerySection title="Progress indicators" spec="https://m3.material.io/components/progress-indicators/overview">
        <GalleryRow label="Linear — determinate">
          <div className="w-full"><LinearProgress value={30} /></div>
          <div className="w-full"><LinearProgress value={65} /></div>
          <div className="w-full"><LinearProgress value={100} /></div>
        </GalleryRow>
        <GalleryRow label="Linear — indeterminate">
          <div className="w-full"><LinearProgress indeterminate /></div>
        </GalleryRow>
      </GallerySection>
      <GallerySection title="Snackbar / Toast" spec="https://m3.material.io/components/snackbar/overview">
        <GalleryRow label="Trigger toasts">
          <Button variant="tonal" onClick={() => toast.success('Profile saved!')}>Success</Button>
          <Button variant="tonal" onClick={() => toast.error('Upload failed.')}>Error</Button>
          <Button variant="tonal" onClick={() => toast.warning('Session expiring.')}>Warning</Button>
          <Button variant="tonal" onClick={() => toast.info('New update available.')}>Info</Button>
          <Button variant="tonal" onClick={() => toast.error('Payment failed.', { label: 'Retry', onClick: () => {} })}>With action</Button>
        </GalleryRow>
      </GallerySection>
    </GallerySection>
  )
}
```

### ContainmentSection — Cards, Dialogs, Dividers, Lists

```tsx
function ContainmentSection() {
  const { open } = useModalStore()
  return (
    <>
      <GallerySection title="Cards" spec="https://m3.material.io/components/cards/overview">
        <GalleryRow label="Variants" wrap>
          <Card variant="elevated"  className="w-48 p-4"><p className="text-body-medium">Elevated</p></Card>
          <Card variant="filled"    className="w-48 p-4"><p className="text-body-medium">Filled</p></Card>
          <Card variant="outlined"  className="w-48 p-4"><p className="text-body-medium">Outlined</p></Card>
        </GalleryRow>
      </GallerySection>
      <GallerySection title="Dialogs" spec="https://m3.material.io/components/dialogs/overview">
        <GalleryRow label="Basic dialog">
          <Button variant="tonal" onClick={() => open({ title: 'Basic dialog', description: 'A simple dialog with two actions.', confirmLabel: 'OK' })}>
            Open dialog
          </Button>
        </GalleryRow>
        <GalleryRow label="Destructive dialog">
          <Button variant="tonal" onClick={() => open({ title: 'Delete item?', description: 'This cannot be undone.', confirmLabel: 'Delete', destructive: true, onConfirm: async () => {} })}>
            Destructive
          </Button>
        </GalleryRow>
      </GallerySection>
      <GallerySection title="Divider" spec="https://m3.material.io/components/divider/overview">
        <Divider />
        <div className="flex h-16 gap-4">
          <span>Left</span>
          <Divider orientation="vertical" />
          <span>Right</span>
        </div>
      </GallerySection>
    </>
  )
}
```

### SelectionSection — Checkbox, Radio, Switch, Chips

```tsx
function SelectionSection() {
  const [checked, setChecked] = useState(false)
  const [switched, setSwitched] = useState(false)
  return (
    <>
      <GallerySection title="Checkboxes" spec="https://m3.material.io/components/checkbox/overview">
        <GalleryRow label="States">
          <Checkbox label="Unchecked"  checked={false} />
          <Checkbox label="Checked"    checked={true}  />
          <Checkbox label="Interactive" checked={checked} onCheckedChange={setChecked} />
          <Checkbox label="Disabled"   checked={false} disabled />
          <Checkbox label="Error state" checked={false} error="This field is required" />
        </GalleryRow>
      </GallerySection>
      <GallerySection title="Switch" spec="https://m3.material.io/components/switch/overview">
        <GalleryRow label="States">
          <Switch label="Off"          checked={false} />
          <Switch label="On"           checked={true}  />
          <Switch label="Interactive"  checked={switched} onCheckedChange={setSwitched} />
          <Switch label="Disabled"     checked={false} disabled />
        </GalleryRow>
      </GallerySection>
      <GallerySection title="Chips" spec="https://m3.material.io/components/chips/overview">
        <GalleryRow label="Variants">
          <Chip label="Assist" />
          <Chip label="Filter" selected />
          <Chip label="Filter unselected" selected={false} />
          <Chip label="Input" onRemove={() => {}} />
          <Chip label="Suggestion" />
        </GalleryRow>
      </GallerySection>
    </>
  )
}
```

### TextInputsSection — TextField variants

```tsx
function TextInputsSection() {
  return (
    <GallerySection title="Text fields" spec="https://m3.material.io/components/text-fields/overview">
      <GalleryRow label="States" wrap>
        <TextField label="Empty"        value=""            onChange={() => {}} />
        <TextField label="Filled"       value="Hello"       onChange={() => {}} />
        <TextField label="Focused"      value=""            onChange={() => {}} autoFocus />
        <TextField label="Error"        value="bad input"   onChange={() => {}} error="This value is invalid" />
        <TextField label="Disabled"     value="Can't edit"  onChange={() => {}} disabled />
        <TextField label="Supporting text" value=""         onChange={() => {}} supportingText="Optional hint" />
        <TextField label="With icons"   value=""            onChange={() => {}} leadingIcon={<Search />} trailingIcon={<X />} />
      </GalleryRow>
      <GalleryRow label="Select">
        <Select label="Choose option" options={[{ value: 'a', label: 'Option A' }, { value: 'b', label: 'Option B' }]} />
      </GalleryRow>
    </GallerySection>
  )
}
```

### TypographySection

```tsx
function TypographySection() {
  return (
    <GallerySection title="Type scale" spec="https://m3.material.io/styles/typography/type-scale-tokens">
      {[
        ['Display Large',  'text-display-large'],
        ['Display Medium', 'text-display-medium'],
        ['Display Small',  'text-display-small'],
        ['Headline Large', 'text-headline-large'],
        ['Headline Medium','text-headline-medium'],
        ['Headline Small', 'text-headline-small'],
        ['Title Large',    'text-title-large'],
        ['Title Medium',   'text-title-medium'],
        ['Title Small',    'text-title-small'],
        ['Body Large',     'text-body-large'],
        ['Body Medium',    'text-body-medium'],
        ['Body Small',     'text-body-small'],
        ['Label Large',    'text-label-large'],
        ['Label Medium',   'text-label-medium'],
        ['Label Small',    'text-label-small'],
      ].map(([name, cls]) => (
        <div key={name} className="flex items-baseline gap-4 py-2 border-b border-outline-variant">
          <span className="text-label-small text-on-surface-variant w-36 shrink-0">{name}</span>
          <p className={cls}>The quick brown fox</p>
        </div>
      ))}
    </GallerySection>
  )
}
```

---

## Gallery Helpers

```tsx
// apps/web/src/features/dev-tools/components/GallerySection/GallerySection.tsx
import { ExternalLink } from 'lucide-react'

interface GallerySectionProps {
  title:    string
  spec?:    string
  children: React.ReactNode
}

export function GallerySection({ title, spec, children }: GallerySectionProps) {
  return (
    <section className="flex flex-col gap-4 py-6 border-b border-outline-variant last:border-0">
      <div className="flex items-center gap-3">
        <h3 className="text-title-large">{title}</h3>
        {spec && (
          <a href={spec} target="_blank" rel="noopener noreferrer"
            className="text-primary flex items-center gap-1 text-label-medium hover:underline">
            MD3 spec <ExternalLink className="h-3 w-3" />
          </a>
        )}
      </div>
      {children}
    </section>
  )
}

export function GalleryRow({ label, children, wrap }: { label: string; children: React.ReactNode; wrap?: boolean }) {
  return (
    <div className="flex flex-col gap-2">
      <span className="text-label-small text-on-surface-variant">{label}</span>
      <div className={`flex items-center gap-3 ${wrap ? 'flex-wrap' : ''}`}>{children}</div>
    </div>
  )
}
```

---

## Checklist

- [ ] Gallery only renders in `NODE_ENV !== 'production'` or when `ENABLE_DEV_TOOLS=true`.
- [ ] Route behind `PermissionGate permission="settings:manage"`.
- [ ] Every MD3 component shown with all documented variants.
- [ ] All interactive states shown: default, hover, pressed, focused, disabled, error.
- [ ] Toasts can be triggered from the gallery to test the notification system.
- [ ] Modals/dialogs triggerable from gallery.
- [ ] MD3 spec links on each section open in new tab.
- [ ] Typography section shows all 15 type scale roles.
- [ ] Gallery reflects the live theme — changing theme updates gallery instantly.
