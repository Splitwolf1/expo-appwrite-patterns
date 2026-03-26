# expo-appwrite-patterns

Production-tested patterns for Expo + Appwrite apps.
Battle-tested in **InvoiceFlowie2** and **Recipio (MyRecipeBook)**.
This is the corporate standard for all new apps in this portfolio.

---

## Skills (auto-triggered by context)

### `apple-auth-sync`
The complete blueprint for auth + local-cloud sync. Auto-activates when you ask about Apple Sign-In, OTP auth, SQLite sync, offline support, multi-user, logout, background sync, or conflict resolution.

Covers:
- Apple Sign-In Appwrite function (CommonJS, JWT decode, `users.createToken`)
- Email OTP flow
- Session persistence + offline fallback (AsyncStorage)
- Multi-user SQLite isolation by `userId` — no data collision on user switch
- Local-first writes: SQLite → offline queue → cloud
- Soft delete with `deletedAt` propagation to cloud
- `quickSync` on logout, `fullSync` on login / every 5 min / on reconnect
- Forced sync: pull-to-refresh, app foreground, network restore
- Conflict resolution: `updatedAt` timestamp wins
- Full `AuthContext` with background sync loop + NetInfo listener

### `image-upload-sync`
Complete image lifecycle. Auto-activates on logo upload, image picker, receipt photo, signature, or image caching tasks.

Covers:
- `expo-image-manipulator` optimization before upload
- `expo-file-system` permanent local copy + download cache
- Appwrite Storage SDK upload + FormData fallback
- Cache-first download (`cacheImage` returns local if exists)
- `localPath` + `fileId` two-field pattern in data models
- Logo/signature resolution after cloud sync pull

---

## Slash Commands (manual)

### `/setup-auth-sync <app-name> [bundle-id]`
Scaffolds the full auth + sync stack into a new Expo app — auth service, offline queue, incremental sync, AuthContext, and the Appwrite function.

### `/deploy-function <function-id>`
Packages and deploys an Appwrite function to `appwrite.manyaradev.com`. Validates CJS format, uploads, polls until ready.

### `/sync-status [userId]`
Diagnoses sync health: pending queue items, unsynced SQLite rows, last sync time, cloud document counts.

---

## Key Rules (always applied)

| Rule | Why |
|---|---|
| CommonJS only for Appwrite functions | ESM breaks node-appwrite route resolution |
| `users.createToken()` not `users.createSession()` | Only token secret works with client `account.createSession()` |
| Decode JWT for email — never rely on `credential.email` | Apple only sends email on the very first sign-in |
| Every SQLite table has `userId TEXT NOT NULL` + index | Multi-user isolation without any data wipe |
| SQLite write first, cloud second | App works offline; cloud is always async |
| Soft delete only — set `deletedAt`, never hard-delete | Deletions must propagate to other devices via sync |
| Offline queue persisted in AsyncStorage | Queue survives app kills and restarts |

---

## Apps using these patterns
- **InvoiceFlowie2** — `/Users/wolves/Desktop/InvoiceFlowie2`
- **MyRecipeBook / Recipio** — `/Users/wolves/Desktop/MyRecipeBook`
