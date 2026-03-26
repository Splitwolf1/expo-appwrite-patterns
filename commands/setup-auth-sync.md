---
description: Scaffold the full Appwrite auth + local SQLite sync stack into an Expo app. Implements Apple Sign-In, Email OTP, offline queue, background sync, multi-user isolation, and conflict resolution using the Recipio/InvoiceFlowie2 corporate blueprint.
argument-hint: <app-name> [bundle-id]
allowed-tools: [Read, Write, Edit, Bash, Glob, Grep]
---

You are scaffolding the full production auth + local-cloud sync stack into an Expo app using the Recipio/InvoiceFlowie2 blueprint. This is the corporate standard for all apps in this portfolio.

## What to implement

The user has run: `/setup-auth-sync $ARGUMENTS`

Parse `$ARGUMENTS`:
- First word = app name (used for naming, comments)
- Second word (optional) = Apple bundle ID (e.g. `com.company.appname`)
- If bundle ID not provided, use `com.yourcompany.appname` as placeholder and tell the user to replace it

## Steps

### 1. Read the project first
- Check what already exists: `services/`, `context/`, `lib/`, `hooks/`
- Identify the Appwrite config file (`lib/appwrite.ts` or similar)
- Identify existing SQLite setup if any
- Identify existing auth if any

### 2. What to create / update

**Always create (if not exists):**
- `services/auth.ts` — AuthService with Apple Sign-In + OTP
- `services/offlineQueue.ts` — AsyncStorage-persisted offline operation queue
- `services/incrementalSync.ts` — Bidirectional sync: quickSync + fullSync
- `services/database.ts` — SQLite helpers with userId scoping
- `context/AuthContext.tsx` — Auth state + 5-min background sync + network listener
- `functions/apple-signin/src/main.js` — CJS Appwrite function (JWT verify, createToken)
- `functions/apple-signin/package.json` — node-appwrite ^15, jsonwebtoken ^9

**Always update (if exists):**
- `appwrite.json` — add apple-signin function with `"runtime": "node-22"`, `"execute": ["any"]`, `"timeout": 30`
- Root `_layout.tsx` — wrap with `<AuthProvider>`, restore session on startup

### 3. Core rules to follow (NON-NEGOTIABLE)

**Function rules:**
- NO `"type": "module"` in package.json → CommonJS only
- `users.createToken()` NOT `users.createSession()`
- Decode JWT for email → never rely on `credential.email` from native (only sent once)
- Apple userId → `ID.custom('apple_' + subject.substring(0,30).replace(/[^a-zA-Z0-9]/g,'_'))`
- `execute: ["any"]` in appwrite.json

**Sync rules:**
- SQLite write FIRST, then cloud → never wait for network
- Every table has `userId TEXT NOT NULL` + index
- Queries always filter `WHERE userId = ?`
- Soft delete only: set `deletedAt` timestamp, never hard-delete rows
- Offline queue persisted in AsyncStorage, auto-retries on reconnect
- quickSync on logout (upload pending), fullSync on login + every 5 min

**Session rules:**
- Persist session in AsyncStorage under `@app_session` key
- On startup: try `account.get()` first, fall back to AsyncStorage (offline mode)
- On logout: call `account.deleteSession('current')`, clear `@app_session`, do NOT wipe SQLite

### 4. Generate the files

Use the exact code patterns from the `apple-auth-sync` skill. Adapt collection names, bucket names, and entity types to match what already exists in the project.

Tell the user:
1. Which files were created/updated
2. The deploy command for the Appwrite function
3. Which env vars need to be set (`APPLE_BUNDLE_ID` in function vars)
4. What to replace in the code (bundle ID, collection names, etc.)
5. Any missing packages to install: `expo-apple-authentication @react-native-community/netinfo expo-sqlite`
