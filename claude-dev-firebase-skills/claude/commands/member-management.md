# Skill: member-management

You are a full-stack engineer implementing complete member (team) management for a multi-tenant SaaS: invitations, role assignment, removal, and the full member list UI.

---

## Data Model

```
tenants/{tenantId}/
  users/{userId}              ← member profiles (created on acceptance)
  invitations/{inviteId}      ← pending invites
  roles/{roleId}              ← optional custom role definitions
```

```ts
// src/types/member.types.ts
import type { Timestamp } from 'firebase/firestore'
import type { Role } from '@/types/rbac.types'

export interface Member {
  uid:         string
  email:       string
  displayName: string
  photoURL:    string | null
  roles:       Role[]
  tenantId:    string
  status:      'active' | 'suspended'
  joinedAt:    Timestamp
  invitedBy:   string
}

export interface Invitation {
  id:          string
  email:       string
  role:        Role
  tenantId:    string
  tenantName:  string
  invitedBy:   string
  invitedByName:string
  token:       string          // secure random token
  expiresAt:   Timestamp
  status:      'pending' | 'accepted' | 'expired' | 'revoked'
  createdAt:   Timestamp
}
```

---

## 1. Invitation Service (Cloud Function)

```ts
// functions/src/members/inviteService.ts
import * as admin from 'firebase-admin'
import * as crypto from 'crypto'
import { db } from '../lib/admin'
import { sendEmail } from '../services/emailService'
import { InvitationEmail } from '../emails/InvitationEmail'

export async function createInvitation({
  email, role, tenantId, tenantName, invitedByUid, invitedByName,
}: {
  email: string; role: string; tenantId: string; tenantName: string
  invitedByUid: string; invitedByName: string
}): Promise<string> {
  // Prevent duplicate invitations
  const existing = await db
    .collection(`tenants/${tenantId}/invitations`)
    .where('email', '==', email)
    .where('status', '==', 'pending')
    .get()
  if (!existing.empty) throw new Error('An invitation is already pending for this email.')

  const token    = crypto.randomBytes(32).toString('hex')
  const expiresAt = new Date(Date.now() + 7 * 24 * 60 * 60 * 1000)  // 7 days

  const inviteRef = db.collection(`tenants/${tenantId}/invitations`).doc()
  await inviteRef.set({
    email, role, tenantId, tenantName, token,
    invitedBy: invitedByUid, invitedByName,
    status: 'pending',
    expiresAt, createdAt: new Date(),
  })

  const inviteUrl = `${process.env.APP_URL}/accept-invite?token=${token}&invite=${inviteRef.id}`
  await sendEmail({
    to: email,
    subject: `You've been invited to ${tenantName}`,
    template: InvitationEmail({ invitedByName, tenantName, inviteUrl, role }),
  })

  return inviteRef.id
}
```

---

## 2. Accept Invitation (Cloud Function + Client)

```ts
// functions/src/members/acceptInvitation.ts
export async function acceptInvitation(uid: string, email: string, token: string, inviteId: string) {
  const inviteRef = db.doc(`tenants/${/* resolved from inviteId */}/invitations/${inviteId}`)
  const invite    = (await inviteRef.get()).data()

  if (!invite)                     throw new Error('Invitation not found.')
  if (invite.status !== 'pending') throw new Error('Invitation is no longer valid.')
  if (invite.token !== token)      throw new Error('Invalid invitation token.')
  if (invite.expiresAt.toDate() < new Date()) {
    await inviteRef.update({ status: 'expired' })
    throw new Error('Invitation has expired.')
  }
  if (invite.email.toLowerCase() !== email.toLowerCase()) {
    throw new Error('This invitation was sent to a different email address.')
  }

  const { tenantId, role } = invite

  // Create member document
  await db.doc(`tenants/${tenantId}/users/${uid}`).set({
    uid, email, roles: [role], tenantId,
    status: 'active', invitedBy: invite.invitedBy,
    joinedAt: new Date(), createdAt: new Date(), updatedAt: new Date(), createdBy: uid,
  }, { merge: true })

  // Set custom claims
  await admin.auth().setCustomUserClaims(uid, { tenantId, roles: [role] })

  // Mark invite accepted
  await inviteRef.update({ status: 'accepted', acceptedAt: new Date(), acceptedBy: uid })
}
```

---

## 3. Member Service (Frontend)

```ts
// src/features/members/services/memberService.ts
import { collection, getDocs, doc, updateDoc, deleteDoc, query, where } from 'firebase/firestore'
import { db } from '@/lib/firebase'
import { api } from '@/lib/apiClient'
import type { Member, Invitation } from '@/types/member.types'

export async function getMembers(tenantId: string): Promise<Member[]> {
  const snap = await getDocs(collection(db, `tenants/${tenantId}/users`))
  return snap.docs.map(d => ({ uid: d.id, ...d.data() } as Member))
}

export async function getPendingInvitations(tenantId: string): Promise<Invitation[]> {
  const snap = await getDocs(
    query(
      collection(db, `tenants/${tenantId}/invitations`),
      where('status', '==', 'pending'),
    )
  )
  return snap.docs.map(d => ({ id: d.id, ...d.data() } as Invitation))
}

export async function inviteMember(email: string, role: string) {
  return api.post('/api/members/invite', { email, role })
}

export async function updateMemberRole(tenantId: string, uid: string, roles: string[]) {
  await updateDoc(doc(db, `tenants/${tenantId}/users/${uid}`), { roles, updatedAt: new Date() })
  // Also update custom claims via Cloud Function
  return api.put(`/api/members/${uid}/roles`, { roles })
}

export async function removeMember(tenantId: string, uid: string) {
  return api.delete(`/api/members/${uid}`)
}

export async function revokeInvitation(tenantId: string, inviteId: string) {
  await updateDoc(doc(db, `tenants/${tenantId}/invitations/${inviteId}`), { status: 'revoked' })
}
```

---

## 4. Member Management Hooks

```ts
// src/features/members/hooks/useMembers.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import { getMembers, inviteMember, updateMemberRole, removeMember } from '../services/memberService'
import { useTenantStore } from '@/stores/tenantStore'
import { useNotificationStore } from '@/stores/notificationStore'

export const memberKeys = {
  all:         ()             => ['members']              as const,
  list:        (tid: string)  => ['members', 'list', tid] as const,
  invitations: (tid: string)  => ['members', 'invites', tid] as const,
}

export function useMembers() {
  const tenantId = useTenantStore(s => s.tenantId)
  return useQuery({
    queryKey: memberKeys.list(tenantId),
    queryFn:  () => getMembers(tenantId),
    staleTime: 60_000,
  })
}

export function useInviteMember() {
  const qc       = useQueryClient()
  const tenantId = useTenantStore(s => s.tenantId)
  const showSuccess = useNotificationStore(s => s.showSuccess)
  return useMutation({
    mutationFn: ({ email, role }: { email: string; role: string }) => inviteMember(email, role),
    onSuccess:  () => {
      qc.invalidateQueries({ queryKey: memberKeys.invitations(tenantId) })
      showSuccess('Invitation sent!')
    },
  })
}

export function useRemoveMember() {
  const qc       = useQueryClient()
  const tenantId = useTenantStore(s => s.tenantId)
  const showSuccess = useNotificationStore(s => s.showSuccess)
  return useMutation({
    mutationFn: (uid: string) => removeMember(tenantId, uid),
    onSuccess:  () => {
      qc.invalidateQueries({ queryKey: memberKeys.list(tenantId) })
      showSuccess('Member removed.')
    },
  })
}
```

---

## 5. Member List UI

```tsx
// src/features/members/components/MemberList/MemberList.tsx
import { useMembers, useRemoveMember } from '../hooks/useMembers'
import { DataTable } from '@/components/organisms/DataTable'
import { Avatar } from '@/components/atoms/Avatar'
import { PermissionGate } from '@/components/atoms/PermissionGate'
import { useModalStore } from '@/stores/modalStore'
import { createColumnHelper } from '@tanstack/react-table'
import type { Member } from '@/types/member.types'
import { UserRoleEditor } from './UserRoleEditor'
import { SkeletonTable } from '@/components/atoms/Skeleton'
import { ErrorState } from '@/components/molecules/ErrorState'

const col = createColumnHelper<Member>()

export function MemberList() {
  const { data: members = [], isLoading, isError, refetch } = useMembers()
  const removeMember = useRemoveMember()
  const { open } = useModalStore()

  const confirmRemove = (member: Member) =>
    open({
      title: `Remove ${member.displayName}?`,
      description: 'They will lose access immediately.',
      confirmLabel: 'Remove', destructive: true,
      onConfirm: () => removeMember.mutate(member.uid),
    })

  const columns = [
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
    }),
    col.accessor('roles', {
      header: 'Role',
      cell: info => (
        <PermissionGate permission="users:write"
          fallback={<span className="text-label-medium">{info.getValue().join(', ')}</span>}>
          <UserRoleEditor userId={info.row.original.uid} currentRole={info.getValue()[0]} />
        </PermissionGate>
      ),
    }),
    col.accessor('joinedAt', {
      header: 'Joined',
      cell: info => info.getValue()?.toDate().toLocaleDateString(),
    }),
    col.display({
      id: 'actions',
      cell: info => (
        <PermissionGate permission="users:delete">
          <button
            onClick={() => confirmRemove(info.row.original)}
            className="text-error text-label-medium hover:underline"
          >
            Remove
          </button>
        </PermissionGate>
      ),
    }),
  ]

  if (isLoading) return <SkeletonTable rows={5} cols={4} />
  if (isError)   return <ErrorState onRetry={refetch} compact />

  return <DataTable data={members} columns={columns} searchPlaceholder="Search members…" />
}
```

---

## 6. Invite Member Form

```tsx
// src/features/members/components/InviteForm/InviteForm.tsx
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'
import { useInviteMember } from '../hooks/useMembers'
import { TextField } from '@/components/atoms/TextField'
import { Select } from '@/components/atoms/Select'
import { Button } from '@/components/atoms/Button'

const Schema = z.object({
  email: z.string().email('Valid email required'),
  role:  z.enum(['admin', 'manager', 'member', 'viewer']),
})

export function InviteForm({ onDone }: { onDone: () => void }) {
  const invite = useInviteMember()
  const { register, handleSubmit, control, formState: { errors } } = useForm({
    resolver: zodResolver(Schema),
    defaultValues: { role: 'member' as const },
  })

  return (
    <form onSubmit={handleSubmit(d => invite.mutate(d, { onSuccess: onDone }))} className="flex flex-col gap-4">
      <TextField label="Email address" error={errors.email?.message} {...register('email')} type="email" />
      <Select label="Role"
        options={[
          { value: 'viewer',  label: 'Viewer — read only' },
          { value: 'member',  label: 'Member — read & write' },
          { value: 'manager', label: 'Manager' },
          { value: 'admin',   label: 'Admin — full access' },
        ]}
        {...register('role')}
        error={errors.role?.message}
      />
      <Button type="submit" loading={invite.isPending}>Send invitation</Button>
    </form>
  )
}
```

---

## Firestore Rules (members)

```javascript
match /tenants/{tenantId}/users/{userId} {
  allow read:  if isSignedIn() && hasTenant(tenantId);
  allow create: if isSignedIn() && hasTenant(tenantId) && hasRole('admin');
  allow update: if isSignedIn() && hasTenant(tenantId)
                && (isOwner(userId) || hasRole('admin'));
  allow delete: if isSignedIn() && hasTenant(tenantId) && hasRole('admin')
                && !isOwner(userId);  // cannot remove yourself
}

match /tenants/{tenantId}/invitations/{inviteId} {
  allow read:  if isSignedIn() && hasTenant(tenantId);
  allow create: if isSignedIn() && hasTenant(tenantId) && hasRole('admin');
  allow update: if isSignedIn() && hasTenant(tenantId) && hasRole('admin');
  allow delete: if false;   // never delete — revoke instead
}
```

---

## Checklist

- [ ] Invitation tokens are 32-byte cryptographic random — not UUIDs.
- [ ] Duplicate invite check before creating.
- [ ] Invites expire after 7 days — `expiresAt` checked on acceptance.
- [ ] Email match enforced on acceptance — can't accept someone else's invite.
- [ ] Custom claims updated when role changes.
- [ ] Member cannot remove themselves.
- [ ] Admin-only operations behind `PermissionGate permission="users:delete"`.
- [ ] Revoke replaces delete — audit trail preserved.
