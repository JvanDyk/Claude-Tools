# Skill: rbac-permissions

You are a security architect implementing Role-Based Access Control (RBAC) across client, server, and Firestore security rules.

---

## Role Model

```
super-admin   → full access to all tenants (internal staff only)
admin         → full access within their tenant
manager       → read/write most resources, cannot delete or manage users
member        → read/write own resources
viewer        → read-only
```

Roles stored in custom JWT claims: `{ tenantId: "acme", roles: ["admin"] }`

---

## 1. Role Types

```ts
// src/types/rbac.types.ts
export type Role = 'super-admin' | 'admin' | 'manager' | 'member' | 'viewer'

export type Permission =
  | 'users:read' | 'users:write' | 'users:delete' | 'users:invite'
  | 'content:read' | 'content:write' | 'content:delete' | 'content:publish'
  | 'billing:read' | 'billing:manage'
  | 'settings:read' | 'settings:manage'
  | 'analytics:read'
  | 'tenant:manage'

export interface RoleDefinition {
  permissions: Permission[]
  inherits?: Role
}
```

---

## 2. Permission Map

```ts
// src/lib/rbac.ts
import type { Role, Permission } from '@/types/rbac.types'

const ROLE_PERMISSIONS: Record<Role, Permission[]> = {
  'super-admin': ['tenant:manage', 'users:delete', 'billing:manage', 'settings:manage'],
  'admin':    [
    'users:read', 'users:write', 'users:delete', 'users:invite',
    'content:read', 'content:write', 'content:delete', 'content:publish',
    'billing:read', 'billing:manage',
    'settings:read', 'settings:manage',
    'analytics:read',
  ],
  'manager':  [
    'users:read', 'users:invite',
    'content:read', 'content:write', 'content:publish',
    'billing:read', 'settings:read', 'analytics:read',
  ],
  'member':   ['content:read', 'content:write', 'users:read'],
  'viewer':   ['content:read', 'users:read', 'analytics:read'],
}

export function hasPermission(roles: Role[], permission: Permission): boolean {
  return roles.some(role => {
    const perms = ROLE_PERMISSIONS[role] ?? []
    return perms.includes(permission)
  })
}

export function hasAnyPermission(roles: Role[], permissions: Permission[]): boolean {
  return permissions.some(p => hasPermission(roles, p))
}

export function hasAllPermissions(roles: Role[], permissions: Permission[]): boolean {
  return permissions.every(p => hasPermission(roles, p))
}
```

---

## 3. usePermission Hook

```ts
// src/hooks/usePermission.ts
import { useAuthStore } from '@/stores/authStore'
import { hasPermission, hasAnyPermission } from '@/lib/rbac'
import type { Permission, Role } from '@/types/rbac.types'

export function usePermission(permission: Permission): boolean {
  const roles = useAuthStore(s => s.user?.roles ?? []) as Role[]
  return hasPermission(roles, permission)
}

export function usePermissions(...permissions: Permission[]): boolean {
  const roles = useAuthStore(s => s.user?.roles ?? []) as Role[]
  return hasAnyPermission(roles, permissions)
}

export function useUserRoles(): Role[] {
  return (useAuthStore(s => s.user?.roles ?? []) as Role[])
}
```

---

## 4. PermissionGate Component

```tsx
// src/components/atoms/PermissionGate/PermissionGate.tsx
import { usePermission } from '@/hooks/usePermission'
import type { Permission } from '@/types/rbac.types'

interface PermissionGateProps {
  permission: Permission
  fallback?: React.ReactNode
  children: React.ReactNode
}

export function PermissionGate({ permission, fallback = null, children }: PermissionGateProps) {
  const allowed = usePermission(permission)
  return allowed ? <>{children}</> : <>{fallback}</>
}
```

Usage:
```tsx
<PermissionGate permission="users:delete">
  <Button variant="text" onClick={onDelete}>Delete user</Button>
</PermissionGate>

<PermissionGate permission="billing:manage" fallback={<p>Contact your admin to manage billing.</p>}>
  <BillingSettings />
</PermissionGate>
```

---

## 5. Route-Level Permission Guard

```tsx
// src/app/(protected)/admin/layout.tsx
'use client'
import { usePermission } from '@/hooks/usePermission'
import { useRouter } from 'next/navigation'
import { useEffect } from 'react'

export default function AdminLayout({ children }: { children: React.ReactNode }) {
  const canManage = usePermission('settings:manage')
  const router = useRouter()

  useEffect(() => {
    if (!canManage) router.replace('/dashboard')
  }, [canManage, router])

  if (!canManage) return null
  return <>{children}</>
}
```

---

## 6. Server-Side Check (Cloud Functions)

```ts
// functions/src/middleware/permissions.ts
import type { Request, Response, NextFunction } from 'express'
import type { Permission } from '../../src/types/rbac.types'
import { hasPermission } from '../../src/lib/rbac'

export function requirePermission(permission: Permission) {
  return (req: Request, res: Response, next: NextFunction) => {
    const roles = res.locals.user?.roles ?? []
    if (!hasPermission(roles, permission)) {
      return res.status(403).json({ error: 'Insufficient permissions' })
    }
    next()
  }
}
```

Usage:
```ts
userRouter.delete('/:id', requireAuth, requirePermission('users:delete'), deleteUserHandler)
```

---

## 7. Firestore Rules — Role Checks

```javascript
// firestore.rules additions
function hasPermission(permission) {
  // roles stored as array in JWT claims
  return permission == 'users:read'   ? request.auth.token.roles.hasAny(['admin','manager','member','viewer']) :
         permission == 'users:write'  ? request.auth.token.roles.hasAny(['admin','manager']) :
         permission == 'users:delete' ? request.auth.token.roles.hasAny(['admin']) :
         permission == 'content:delete' ? request.auth.token.roles.hasAny(['admin','manager']) :
         false;
}
```

---

## 8. Role Management UI

```tsx
// src/features/admin/components/UserRoleEditor/UserRoleEditor.tsx
import { useMutation, useQueryClient } from '@tanstack/react-query'
import { api } from '@/lib/apiClient'
import { Select } from '@/components/atoms/Select'
import { PermissionGate } from '@/components/atoms/PermissionGate'
import type { Role } from '@/types/rbac.types'

const ROLE_OPTIONS = [
  { value: 'viewer',  label: 'Viewer'  },
  { value: 'member',  label: 'Member'  },
  { value: 'manager', label: 'Manager' },
  { value: 'admin',   label: 'Admin'   },
]

export function UserRoleEditor({ userId, currentRole }: { userId: string; currentRole: Role }) {
  const qc = useQueryClient()
  const mutation = useMutation({
    mutationFn: (role: string) => api.put(`/api/users/${userId}/role`, { role }),
    onSuccess: () => qc.invalidateQueries({ queryKey: ['users'] }),
  })

  return (
    <PermissionGate permission="users:write">
      <Select
        label="Role"
        options={ROLE_OPTIONS}
        value={currentRole}
        onChange={role => mutation.mutate(role)}
      />
    </PermissionGate>
  )
}
```

---

## Checklist

- [ ] `Role` and `Permission` types defined in `src/types/rbac.types.ts`.
- [ ] `ROLE_PERMISSIONS` map covers all app permissions.
- [ ] `usePermission` hook used in components — never raw role string checks.
- [ ] `PermissionGate` used for all UI elements that require specific permissions.
- [ ] Route layouts check permissions and redirect unauthorized users.
- [ ] Cloud Function routes use `requirePermission` middleware.
- [ ] Firestore rules have helper functions for permission checks.
- [ ] Role changes only possible by `admin` or `manager` — never self-assign admin.
