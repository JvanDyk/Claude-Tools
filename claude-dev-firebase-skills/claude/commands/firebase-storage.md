# Skill: firebase-storage

You are a Firebase expert implementing secure, multi-tenant file storage with Firebase Storage.

---

## Setup

```ts
// src/lib/firebase.ts (additions)
import { getStorage, connectStorageEmulator } from 'firebase/storage'

export const storage = getStorage(app)
if (process.env.NODE_ENV === 'development') {
  try { connectStorageEmulator(storage, '127.0.0.1', 9199) } catch {}
}
```

---

## Storage Path Convention (tenant-isolated)

```
tenants/{tenantId}/users/{userId}/avatar.jpg
tenants/{tenantId}/documents/{docId}/{filename}
tenants/{tenantId}/public/{filename}       ← world-readable within tenant
```

**Never** store files at root paths without a `tenantId` prefix.

---

## Storage Service

```ts
// src/services/storageService.ts
import {
  ref, uploadBytesResumable, getDownloadURL, deleteObject, listAll,
  type UploadTaskSnapshot,
} from 'firebase/storage'
import { storage } from '@/lib/firebase'

export interface UploadProgress { bytesTransferred: number; totalBytes: number; percent: number }

export async function uploadFile(
  path: string,
  file: File,
  onProgress?: (p: UploadProgress) => void,
): Promise<string> {
  const storageRef = ref(storage, path)
  const task = uploadBytesResumable(storageRef, file, {
    contentType: file.type,
    customMetadata: { originalName: file.name },
  })

  return new Promise((resolve, reject) => {
    task.on(
      'state_changed',
      (snap: UploadTaskSnapshot) => {
        onProgress?.({
          bytesTransferred: snap.bytesTransferred,
          totalBytes: snap.totalBytes,
          percent: Math.round((snap.bytesTransferred / snap.totalBytes) * 100),
        })
      },
      reject,
      async () => resolve(await getDownloadURL(task.snapshot.ref)),
    )
  })
}

export async function deleteFile(path: string): Promise<void> {
  await deleteObject(ref(storage, path))
}

export async function getFileUrl(path: string): Promise<string> {
  return getDownloadURL(ref(storage, path))
}

export async function listFiles(folderPath: string): Promise<string[]> {
  const result = await listAll(ref(storage, folderPath))
  return Promise.all(result.items.map(item => getDownloadURL(item)))
}
```

---

## File Upload Hook

```ts
// src/hooks/useFileUpload.ts
import { useState, useCallback } from 'react'
import { uploadFile, type UploadProgress } from '@/services/storageService'
import { useAuthStore } from '@/stores/authStore'
import { useTenantStore } from '@/stores/tenantStore'

interface UseFileUploadOptions {
  path: (tenantId: string, uid: string) => string
  maxSizeMb?: number
  allowedTypes?: string[]
}

export function useFileUpload({ path, maxSizeMb = 5, allowedTypes }: UseFileUploadOptions) {
  const [progress, setProgress] = useState<UploadProgress | null>(null)
  const [url, setUrl] = useState<string | null>(null)
  const [error, setError] = useState<string | null>(null)
  const [uploading, setUploading] = useState(false)
  const uid = useAuthStore(s => s.user?.uid)
  const tenantId = useTenantStore(s => s.tenantId)

  const upload = useCallback(async (file: File) => {
    if (allowedTypes && !allowedTypes.includes(file.type)) {
      setError(`File type ${file.type} not allowed`)
      return
    }
    if (file.size > maxSizeMb * 1_048_576) {
      setError(`File exceeds ${maxSizeMb} MB limit`)
      return
    }
    setError(null)
    setUploading(true)
    try {
      const downloadUrl = await uploadFile(
        path(tenantId!, uid!),
        file,
        setProgress,
      )
      setUrl(downloadUrl)
    } catch (e) {
      setError((e as Error).message)
    } finally {
      setUploading(false)
    }
  }, [path, tenantId, uid, maxSizeMb, allowedTypes])

  return { upload, progress, url, error, uploading }
}
```

---

## Storage Security Rules

```javascript
// storage.rules
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {

    // Tenant isolation — all paths require matching tenantId claim
    match /tenants/{tenantId}/{allPaths=**} {
      allow read:  if request.auth != null && request.auth.token.tenantId == tenantId;
      allow write: if request.auth != null
                   && request.auth.token.tenantId == tenantId
                   && request.resource.size < 10 * 1024 * 1024  // 10 MB max
                   && request.resource.contentType.matches('image/.*|application/pdf');
    }

    // User's own avatar only
    match /tenants/{tenantId}/users/{userId}/avatar.jpg {
      allow write: if request.auth != null
                   && request.auth.uid == userId
                   && request.auth.token.tenantId == tenantId
                   && request.resource.size < 2 * 1024 * 1024   // 2 MB
                   && request.resource.contentType.matches('image/.*');
    }
  }
}
```

---

## Checklist

- [ ] Storage emulator connected in `development`.
- [ ] All paths use `tenants/{tenantId}/` prefix.
- [ ] File size and content-type validated before upload (client + rules).
- [ ] Upload progress surfaced to UI via `onProgress` callback.
- [ ] Storage rules test file added in `tests/integration/storage.rules.test.ts`.
- [ ] `deleteFile` called when user removes their file (no orphaned blobs).
