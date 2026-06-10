# Skill: forms-advanced

You are a forms engineer implementing advanced form patterns with React Hook Form, Zod, and reusable controlled field components.

---

## Core Dependencies

```bash
npm install react-hook-form @hookform/resolvers zod
npm install @radix-ui/react-select @radix-ui/react-checkbox @radix-ui/react-switch \
  @radix-ui/react-radio-group @radix-ui/react-slider
```

---

## 1. Controlled Select

```tsx
// src/components/atoms/Select/Select.tsx
'use client'
import * as RadixSelect from '@radix-ui/react-select'
import { forwardRef } from 'react'
import { ChevronDown, Check } from 'lucide-react'
import { cn } from '@/lib/cn'

export interface SelectOption { value: string; label: string; disabled?: boolean }

interface SelectProps {
  label: string
  options: SelectOption[]
  value?: string
  onChange?: (value: string) => void
  placeholder?: string
  error?: string
  disabled?: boolean
}

export const Select = forwardRef<HTMLButtonElement, SelectProps>(
  ({ label, options, value, onChange, placeholder = 'Select…', error, disabled }, ref) => (
    <div className="flex flex-col gap-1">
      <label className="text-label-small text-on-surface-variant">{label}</label>
      <RadixSelect.Root value={value} onValueChange={onChange} disabled={disabled}>
        <RadixSelect.Trigger
          ref={ref}
          className={cn(
            'flex items-center justify-between px-4 py-3 rounded-t-sm border-b-2 bg-surface-container-highest',
            'text-body-large text-on-surface focus:outline-none focus:border-primary',
            error ? 'border-error' : 'border-outline',
            'disabled:opacity-38',
          )}
          aria-label={label}
        >
          <RadixSelect.Value placeholder={placeholder} />
          <ChevronDown className="h-4 w-4 text-on-surface-variant" />
        </RadixSelect.Trigger>
        <RadixSelect.Portal>
          <RadixSelect.Content className="z-50 bg-surface-container rounded-xl shadow-elevation2 overflow-hidden min-w-[var(--radix-select-trigger-width)]">
            <RadixSelect.Viewport className="p-1">
              {options.map(opt => (
                <RadixSelect.Item
                  key={opt.value}
                  value={opt.value}
                  disabled={opt.disabled}
                  className={cn(
                    'flex items-center px-3 py-2.5 rounded-lg text-body-large cursor-pointer',
                    'text-on-surface hover:bg-on-surface/8 focus:bg-on-surface/8 outline-none',
                    'data-[disabled]:opacity-38 data-[disabled]:pointer-events-none',
                  )}
                >
                  <RadixSelect.ItemText>{opt.label}</RadixSelect.ItemText>
                  <RadixSelect.ItemIndicator className="ml-auto">
                    <Check className="h-4 w-4 text-primary" />
                  </RadixSelect.ItemIndicator>
                </RadixSelect.Item>
              ))}
            </RadixSelect.Viewport>
          </RadixSelect.Content>
        </RadixSelect.Portal>
      </RadixSelect.Root>
      {error && <p className="text-body-small text-error px-4">{error}</p>}
    </div>
  )
)
Select.displayName = 'Select'
```

---

## 2. Checkbox with RHF Controller

```tsx
// src/components/atoms/Checkbox/Checkbox.tsx
'use client'
import * as RadixCheckbox from '@radix-ui/react-checkbox'
import { Check } from 'lucide-react'
import { cn } from '@/lib/cn'
import { forwardRef } from 'react'

interface CheckboxProps {
  label: string
  description?: string
  checked?: boolean
  onCheckedChange?: (checked: boolean) => void
  error?: string
  disabled?: boolean
  id?: string
}

export const Checkbox = forwardRef<HTMLButtonElement, CheckboxProps>(
  ({ label, description, checked, onCheckedChange, error, disabled, id: idProp }, ref) => {
    const id = idProp ?? `checkbox-${label.toLowerCase().replace(/\s+/g, '-')}`
    return (
      <div className="flex flex-col gap-1">
        <div className="flex items-start gap-3">
          <RadixCheckbox.Root
            ref={ref}
            id={id}
            checked={checked}
            onCheckedChange={onCheckedChange}
            disabled={disabled}
            className={cn(
              'h-5 w-5 rounded border-2 bg-surface shrink-0 transition-colors',
              'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary',
              checked ? 'bg-primary border-primary' : (error ? 'border-error' : 'border-outline'),
              'disabled:opacity-38',
            )}
          >
            <RadixCheckbox.Indicator className="flex items-center justify-center">
              <Check className="h-3 w-3 text-on-primary" strokeWidth={3} />
            </RadixCheckbox.Indicator>
          </RadixCheckbox.Root>
          <label htmlFor={id} className="flex flex-col cursor-pointer">
            <span className="text-body-large text-on-surface">{label}</span>
            {description && <span className="text-body-small text-on-surface-variant">{description}</span>}
          </label>
        </div>
        {error && <p className="text-body-small text-error pl-8">{error}</p>}
      </div>
    )
  }
)
Checkbox.displayName = 'Checkbox'
```

---

## 3. Switch / Toggle

```tsx
// src/components/atoms/Switch/Switch.tsx
'use client'
import * as RadixSwitch from '@radix-ui/react-switch'
import { cn } from '@/lib/cn'
import { forwardRef } from 'react'

interface SwitchProps {
  label: string
  description?: string
  checked?: boolean
  onCheckedChange?: (v: boolean) => void
  disabled?: boolean
}

export const Switch = forwardRef<HTMLButtonElement, SwitchProps>(
  ({ label, description, checked, onCheckedChange, disabled }, ref) => {
    const id = `switch-${label.toLowerCase().replace(/\s+/g, '-')}`
    return (
      <div className="flex items-center justify-between gap-4">
        <label htmlFor={id} className="flex flex-col cursor-pointer">
          <span className="text-body-large text-on-surface">{label}</span>
          {description && <span className="text-body-small text-on-surface-variant">{description}</span>}
        </label>
        <RadixSwitch.Root
          ref={ref}
          id={id}
          checked={checked}
          onCheckedChange={onCheckedChange}
          disabled={disabled}
          className={cn(
            'h-7 w-12 rounded-full transition-colors relative',
            'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary',
            checked ? 'bg-primary' : 'bg-surface-variant border border-outline',
            'disabled:opacity-38',
          )}
        >
          <RadixSwitch.Thumb className={cn(
            'block h-5 w-5 rounded-full shadow-elevation1 transition-transform duration-200',
            checked ? 'bg-on-primary translate-x-6' : 'bg-outline translate-x-1',
          )} />
        </RadixSwitch.Root>
      </div>
    )
  }
)
Switch.displayName = 'Switch'
```

---

## 4. Multi-Step Form Pattern

```tsx
// src/hooks/useMultiStepForm.ts
import { useState } from 'react'

export function useMultiStepForm<T>(steps: string[], initial: T) {
  const [step, setStep]     = useState(0)
  const [data, setData]     = useState<T>(initial)

  const next = (partial: Partial<T>) => {
    setData(prev => ({ ...prev, ...partial }))
    if (step < steps.length - 1) setStep(s => s + 1)
  }
  const back    = () => setStep(s => Math.max(0, s - 1))
  const goTo    = (i: number) => setStep(i)
  const isFirst = step === 0
  const isLast  = step === steps.length - 1
  const progress = ((step + 1) / steps.length) * 100

  return { step, stepName: steps[step], data, next, back, goTo, isFirst, isLast, progress }
}
```

---

## 5. File Upload Field

```tsx
// src/components/molecules/FileUploadField/FileUploadField.tsx
import { useRef, useState } from 'react'
import { Upload } from 'lucide-react'
import { cn } from '@/lib/cn'

interface FileUploadFieldProps {
  label: string
  accept?: string
  maxSizeMb?: number
  onFile: (file: File) => void
  error?: string
  uploading?: boolean
  progress?: number
}

export function FileUploadField({ label, accept, maxSizeMb = 5, onFile, error, uploading, progress }: FileUploadFieldProps) {
  const ref = useRef<HTMLInputElement>(null)
  const [dragOver, setDragOver] = useState(false)

  const handleFile = (file: File) => {
    if (file.size > maxSizeMb * 1_048_576) return
    onFile(file)
  }

  return (
    <div className="flex flex-col gap-2">
      <label className="text-label-small text-on-surface-variant">{label}</label>
      <div
        onClick={() => ref.current?.click()}
        onDragOver={e => { e.preventDefault(); setDragOver(true) }}
        onDragLeave={() => setDragOver(false)}
        onDrop={e => { e.preventDefault(); setDragOver(false); const f = e.dataTransfer.files[0]; if (f) handleFile(f) }}
        className={cn(
          'flex flex-col items-center justify-center gap-2 border-2 border-dashed rounded-xl p-8 cursor-pointer transition-colors',
          dragOver ? 'border-primary bg-primary/8' : 'border-outline-variant hover:border-primary hover:bg-primary/4',
          error && 'border-error',
        )}
      >
        <Upload className="h-8 w-8 text-on-surface-variant" />
        <p className="text-body-medium text-on-surface-variant text-center">
          Drag & drop or <span className="text-primary font-medium">browse</span>
        </p>
        <p className="text-body-small text-on-surface-variant">Max {maxSizeMb} MB</p>
      </div>
      <input ref={ref} type="file" accept={accept} className="hidden" onChange={e => { const f = e.target.files?.[0]; if (f) handleFile(f) }} />
      {uploading && progress !== undefined && (
        <div className="h-1 bg-surface-container-highest rounded-full overflow-hidden">
          <div className="h-full bg-primary transition-all" style={{ width: `${progress}%` }} />
        </div>
      )}
      {error && <p className="text-body-small text-error">{error}</p>}
    </div>
  )
}
```

---

## 6. RHF + Zod Pattern for Complex Forms

```tsx
// Pattern for any complex form
import { useForm, Controller } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'

const Schema = z.object({
  role:       z.string().min(1, 'Select a role'),
  notify:     z.boolean(),
  department: z.string().optional(),
})

type FormData = z.infer<typeof Schema>

export function ExampleForm() {
  const { control, handleSubmit, formState: { errors } } = useForm<FormData>({
    resolver: zodResolver(Schema),
    defaultValues: { role: '', notify: false },
  })

  return (
    <form onSubmit={handleSubmit(console.log)} className="flex flex-col gap-4">
      <Controller name="role" control={control} render={({ field }) => (
        <Select label="Role" options={roleOptions} {...field} error={errors.role?.message} />
      )} />
      <Controller name="notify" control={control} render={({ field }) => (
        <Switch label="Email notifications" checked={field.value} onCheckedChange={field.onChange} />
      )} />
    </form>
  )
}
```

---

## Checklist

- [ ] Select uses Radix portal — renders above other content.
- [ ] All controlled fields forward ref (needed for RHF Controller).
- [ ] File upload validates size client-side before passing to storage hook.
- [ ] Multi-step form preserves accumulated data across steps.
- [ ] All form fields accessible: label tied to input via `htmlFor`/`id`.
- [ ] Error messages have `role="alert"` or are associated with input via `aria-describedby`.
