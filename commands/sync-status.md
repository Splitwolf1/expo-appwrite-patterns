---
description: Check the sync health of an Expo Appwrite app — shows pending offline queue items, last sync time, unsynced SQLite rows, and cloud document counts. Use when debugging why data isn't syncing.
argument-hint: [userId]
allowed-tools: [Read, Bash, Glob, Grep]
---

Diagnose the sync state of the current Expo Appwrite app.

## What to check

### 1. Offline queue
Read `AsyncStorage` (look in the app's source for the queue key, typically `@offline_queue`).
Count pending operations by entity type and user.

### 2. Unsynced SQLite rows
Search for `synced = 0` or `synced: false` queries in the database service.
Report which entities have pending local changes.

### 3. Last sync time
Look for `@lastSync_<userId>` in AsyncStorage usage.

### 4. Cloud document counts (via Appwrite API)
If credentials are available, query each collection:
```bash
curl -s "https://appwrite.manyaradev.com/v1/databases/<dbId>/collections/<collection>/documents?queries[]=equal('userId','<userId>')&queries[]=limit(1)" \
  -H "x-appwrite-project: <projectId>" \
  -H "x-appwrite-key: <apiKey>"
```
Report `total` count per collection.

### 5. Common issues to flag
- Queue items with `retryCount >= 3` → permanently stuck, need manual intervention
- `cloudId` is null for many rows → upload never ran
- `lastSync` is null → full sync never completed
- Collections returning 401 → function permissions issue
- Zero cloud docs but local data exists → sync never ran or wrong userId

## Output format
```
Sync Status Report
──────────────────
Offline Queue:   3 pending (2 create recipe, 1 delete grocery)
Unsynced Rows:   recipes=5, grocery=0, mealPlans=2
Last Full Sync:  2 hours ago (or Never)
Cloud Docs:      recipes=47, grocery=12, mealPlans=8
──────────────────
Issues found:    [list any]
Recommended fix: [specific action]
```
