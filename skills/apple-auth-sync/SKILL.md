---
name: apple-auth-sync
description: Use this skill when implementing Apple Sign-In, Email OTP auth, local SQLite + Appwrite cloud sync, multi-user isolation, offline queuing, conflict resolution, background sync, forced re-sync, login/logout lifecycle, or session management in a React Native / Expo app backed by Appwrite. This is the full corporate-standard blueprint used in Recipio and InvoiceFlowie2. Triggers on: "add Apple Sign-In", "set up auth", "sync local to cloud", "offline support", "multi-user", "logout without losing data", "force sync", "background sync", "conflict resolution", "offline queue", "second user login".
version: 2.0.0
---

# Full Auth + Local-Cloud Sync Blueprint
### The Recipio / InvoiceFlowie Corporate Standard

**Stack:** React Native + Expo · Appwrite (self-hosted or cloud) · SQLite (expo-sqlite) · AsyncStorage · NetInfo

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                      UI / Screens                       │
└────────────────────────┬────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────┐
│                    AuthContext                          │
│  (auth state · sync orchestration · premium status)    │
└──────┬──────────────────────────────────────┬───────────┘
       │                                      │
┌──────▼──────┐                    ┌──────────▼──────────┐
│ AuthService  │                    │  IncrementalSync     │
│  OTP / Apple │                    │  fullSync/quickSync  │
│  Sign-In     │                    └──┬──────────┬────────┘
└──────┬───────┘                       │          │
       │                    ┌──────────▼──┐  ┌────▼──────────┐
       │                    │  SyncService │  │ BackgroundSync│
       │                    │  per-entity  │  │ 5-min timer   │
       │                    └──────┬───────┘  └───────────────┘
       │                           │
┌──────▼───────────────────────────▼───────────────────────┐
│                     SQLite (local-first)                  │
│   All tables scoped by userId — multi-user safe          │
└──────────────────────────┬───────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────┐
│                   OfflineQueue                            │
│   AsyncStorage-persisted · auto-retry · max 3 attempts  │
└──────────────────────────┬───────────────────────────────┘
                           │ (when online)
┌──────────────────────────▼───────────────────────────────┐
│              Appwrite Cloud (Database + Storage)          │
│   All documents scoped by userId field                   │
└──────────────────────────────────────────────────────────┘
```

---

## Core Principle: Local-First, Cloud-Synced

1. **Every write hits SQLite first** — the app never waits for the network
2. **If online** → sync to Appwrite immediately
3. **If offline** → operation goes into the OfflineQueue (persisted in AsyncStorage)
4. **On reconnect** → queue drains automatically, full sync runs
5. **SQLite is scoped by userId** — multiple users on one device never collide

---

## Part 1 — Apple Sign-In Appwrite Function

### Critical Rules (learned from production failures)

| Rule | Why |
|---|---|
| Use **CommonJS** (`require`/`module.exports`), no `"type":"module"` | ESM causes node-appwrite to misroute API calls → "Route not found" |
| Use **`users.createToken()`** not `users.createSession()` | `createToken()` returns a secret the client accepts; `createSession()` returns credentials the client rejects |
| **Decode the JWT for email** — never rely on `credential.email` | Apple only sends email in the native callback on the VERY first sign-in; JWT always has it |
| **Sanitize Apple userId** to fit Appwrite's 36-char limit | Apple IDs like `000435.abc...def.0123` are 44+ chars |
| **node-appwrite `^15.0.0`** required for `createToken()` | Earlier versions don't have it |
| **`execute: ["any"]`** in function config | Empty array = nobody can call it → 401 |

### `functions/apple-signin/package.json`
```json
{
  "name": "apple-signin",
  "version": "1.0.0",
  "main": "src/main.js",
  "dependencies": {
    "node-appwrite": "^15.0.0",
    "jsonwebtoken": "^9.0.2"
  }
}
```
⚠️ **No `"type": "module"`** — must be CommonJS.

### `functions/apple-signin/src/main.js`
```js
const { Client, Users, ID } = require('node-appwrite');
const jwt = require('jsonwebtoken');
const crypto = require('crypto');
const https = require('https');

const APPLE_KEYS_URL = 'https://appleid.apple.com/auth/keys';
const APPLE_ISSUER   = 'https://appleid.apple.com';

function httpsGet(url) {
  return new Promise((resolve, reject) => {
    https.get(url, res => {
      let data = '';
      res.on('data', c => (data += c));
      res.on('end', () => {
        try { resolve({ ok: res.statusCode < 400, json: () => Promise.resolve(JSON.parse(data)) }); }
        catch (e) { reject(e); }
      });
    }).on('error', reject);
  });
}

function jwkToPem(jwk) {
  return crypto.createPublicKey({ key: { kty: 'RSA', n: jwk.n, e: jwk.e }, format: 'jwk' })
               .export({ type: 'spki', format: 'pem' });
}

async function verifyAppleToken(idToken, bundleId) {
  const header = jwt.decode(idToken, { complete: true });
  if (!header) throw new Error('Invalid identity token');
  const res = await httpsGet(APPLE_KEYS_URL);
  const { keys } = await res.json();
  const key = keys.find(k => k.kid === header.header.kid);
  if (!key) throw new Error('No matching Apple public key');
  return jwt.verify(idToken, jwkToPem(key), {
    algorithms: ['RS256'], issuer: APPLE_ISSUER, audience: bundleId,
  });
}

module.exports = async function ({ req, res, log, error }) {
  const apiKey    = process.env.APPWRITE_FUNCTION_API_KEY || process.env.APPWRITE_API_KEY;
  const endpoint  = process.env.APPWRITE_FUNCTION_ENDPOINT || process.env.APPWRITE_ENDPOINT
                    || req.headers['x-appwrite-endpoint'] || 'https://cloud.appwrite.io/v1';
  const projectId = process.env.APPWRITE_FUNCTION_PROJECT_ID || process.env.APPWRITE_PROJECT_ID
                    || req.headers['x-appwrite-project'];
  const bundleId  = process.env.APPLE_BUNDLE_ID || 'com.yourcompany.yourapp';

  if (!apiKey) return res.json({ success: false, message: 'Missing API key' }, 500);

  let body;
  try {
    const raw = typeof req.body === 'string' ? JSON.parse(req.body) : req.body;
    body = raw?.body ? (typeof raw.body === 'string' ? JSON.parse(raw.body) : raw.body) : raw;
  } catch (e) { return res.json({ success: false, message: 'Invalid request body' }, 400); }

  const { idToken } = body;
  if (!idToken) return res.json({ success: false, message: 'Missing idToken' }, 400);

  try {
    let audience = bundleId;
    if (!process.env.APPLE_BUNDLE_ID) {
      audience = jwt.decode(idToken)?.aud;
      log('Audience from token: ' + audience);
    }

    // ✅ Email always lives in the JWT — works for new AND returning users
    const decoded      = await verifyAppleToken(idToken, audience);
    const appleSubject = decoded.sub;
    const email        = decoded.email || `${appleSubject}@privaterelay.appleid.com`;

    const client = new Client().setEndpoint(endpoint).setProject(projectId).setKey(apiKey);
    const users  = new Users(client);

    // ✅ Deterministic, stable, within 36-char limit
    const sanitized   = appleSubject.substring(0, 30).replace(/[^a-zA-Z0-9]/g, '_');
    const appwriteId  = ID.custom(`apple_${sanitized}`);

    let user, isNewUser = false;
    try {
      user = await users.get(appwriteId);
      log('Existing user: ' + user.$id);
    } catch (e) {
      if (e.code === 404 || e.message?.includes('not found')) {
        user = await users.create(appwriteId, email, undefined, undefined, 'Apple User');
        isNewUser = true;
        await users.updatePrefs(user.$id, { appleSubject, authProvider: 'apple' });
        log('Created user: ' + user.$id);
      } else throw e;
    }

    if (!user.emailVerification) {
      try { await users.updateEmailVerification(user.$id, true); } catch (_) {}
    }

    // ✅ createToken() → client calls account.createSession(userId, secret)
    const token = await users.createToken(user.$id);
    return res.json({ success: true, userId: user.$id, secret: token.secret, isNewUser });

  } catch (err) {
    error('Apple Sign In failed: ' + err.message);
    if (err.stack) error(err.stack);
    return res.json({ success: false, message: err.message || 'Auth failed' }, 500);
  }
};
```

### `appwrite.json`
```json
{
  "functions": [{
    "$id": "apple-signin",
    "runtime": "node-22",
    "entrypoint": "src/main.js",
    "commands": "npm install",
    "execute": ["any"],
    "timeout": 30,
    "vars": { "APPLE_BUNDLE_ID": "com.yourcompany.yourapp" }
  }]
}
```

---

## Part 2 — Auth Service (`services/auth.ts`)

```typescript
import { account, databases, APPWRITE_CONFIG, ID, Query } from '@/lib/appwrite';
import * as AppleAuthentication from 'expo-apple-authentication';
import AsyncStorage from '@react-native-async-storage/async-storage';

const SESSION_KEY = '@app_session';

export interface User {
  id: string;
  email: string;
  name?: string;
  createdAt: string;
}

class AuthService {

  // ── Apple Sign-In ─────────────────────────────────────────────────────────

  async signInWithApple(): Promise<{ success: boolean; user?: User; error?: string }> {
    try {
      const credential = await AppleAuthentication.signInAsync({
        requestedScopes: [
          AppleAuthentication.AppleAuthenticationScope.FULL_NAME,
          AppleAuthentication.AppleAuthenticationScope.EMAIL,
        ],
      });

      if (!credential.identityToken) return { success: false, error: 'No identity token' };

      // Call server function — email may be null on returning sign-ins (server reads it from JWT)
      const result = await this._callFunction('apple-signin', {
        idToken: credential.identityToken,
        authorizationCode: credential.authorizationCode,
        userId: credential.user,
        email: credential.email,         // null on returning sign-ins — server uses JWT
        fullName: credential.fullName,
      });

      if (!result.success) return { success: false, error: result.message };

      // Clear any stale session, create a real cookie-backed Appwrite session
      try { await account.deleteSession('current'); } catch {}
      await account.createSession(result.userId, result.secret);

      const user: User = {
        id: result.userId,
        email: result.email || '',
        name: result.name || '',
        createdAt: new Date().toISOString(),
      };

      await this._persistSession(user, 'apple');
      await this._createOrUpdateUserProfile(user);
      return { success: true, user };

    } catch (error: any) {
      if (error.code === 'ERR_REQUEST_CANCELED') return { success: false, error: 'Cancelled' };
      return { success: false, error: error.message };
    }
  }

  // ── Email OTP ─────────────────────────────────────────────────────────────

  async sendOTP(email: string): Promise<{ success: boolean; userId?: string; error?: string }> {
    try {
      const token = await account.createEmailToken(ID.unique(), email);
      // Store userId mapped to email for the verification step
      await AsyncStorage.setItem(`@otp_${email}`, token.userId);
      return { success: true, userId: token.userId };
    } catch (error: any) {
      return { success: false, error: error.message };
    }
  }

  async verifyOTP(email: string, otp: string): Promise<{ success: boolean; user?: User; error?: string }> {
    try {
      const userId = await AsyncStorage.getItem(`@otp_${email}`);
      if (!userId) return { success: false, error: 'No pending OTP. Request a new code.' };

      try { await account.deleteSession('current'); } catch {}
      await account.createSession(userId, otp.trim());
      await AsyncStorage.removeItem(`@otp_${email}`);

      const user: User = { id: userId, email, createdAt: new Date().toISOString() };
      await this._persistSession(user, 'email');
      await this._createOrUpdateUserProfile(user);
      return { success: true, user };

    } catch (error: any) {
      if (error.code === 401) return { success: false, error: 'Invalid or expired code.' };
      return { success: false, error: error.message };
    }
  }

  // ── Session Restore (App Startup) ─────────────────────────────────────────

  async getCurrentUser(): Promise<User | null> {
    try {
      // 1. Try live server session
      const acct = await account.get();
      const user: User = { id: acct.$id, email: acct.email, name: acct.name,
                           createdAt: acct.$createdAt };
      await this._persistSession(user, 'restored');
      return user;
    } catch {
      // 2. Offline fallback — read persisted session
      try {
        const raw = await AsyncStorage.getItem(SESSION_KEY);
        if (raw) {
          const s = JSON.parse(raw);
          if (s.userId) {
            return { id: s.userId, email: s.email || '', name: s.name || '',
                     createdAt: s.createdAt || new Date().toISOString() };
          }
        }
      } catch {}
      return null;
    }
  }

  // ── Logout ────────────────────────────────────────────────────────────────
  // IMPORTANT: Local SQLite data is NOT wiped on logout.
  // It is scoped by userId. When a different user logs in, their
  // userId-filtered queries return their own data — no collision.

  async logout(onBeforeLogout?: () => Promise<void>): Promise<void> {
    // 1. Drain the sync queue before killing the session
    if (onBeforeLogout) {
      try { await onBeforeLogout(); } catch {}
    }

    // 2. Kill Appwrite session
    try { await account.deleteSession('current'); } catch {}

    // 3. Clear auth state — NOT local data
    await AsyncStorage.removeItem(SESSION_KEY);
  }

  // ── Private Helpers ───────────────────────────────────────────────────────

  private async _callFunction(functionId: string, payload: object): Promise<any> {
    const endpoint  = APPWRITE_CONFIG.endpoint;
    const projectId = APPWRITE_CONFIG.projectId;

    const res = await fetch(`${endpoint}/functions/${functionId}/executions`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', 'X-Appwrite-Project': projectId },
      body: JSON.stringify({ body: JSON.stringify(payload) }),
    });
    if (!res.ok) throw new Error(`Function call failed: ${res.status}`);
    const exec = await res.json();

    // Poll until complete
    let result = exec;
    let attempts = 0;
    while (result.status === 'waiting' || result.status === 'processing') {
      if (attempts++ > 20) throw new Error('Function timeout');
      await new Promise(r => setTimeout(r, 500));
      const poll = await fetch(`${endpoint}/functions/${functionId}/executions/${exec.$id}`,
        { headers: { 'X-Appwrite-Project': projectId } });
      result = await poll.json();
    }
    if (result.status === 'failed') throw new Error(result.stderr || 'Function failed');
    return JSON.parse(result.responseBody || '{}');
  }

  private async _persistSession(user: User, provider: string): Promise<void> {
    await AsyncStorage.setItem(SESSION_KEY, JSON.stringify({
      userId: user.id, email: user.email, name: user.name,
      createdAt: user.createdAt, provider, timestamp: Date.now(),
    }));
  }

  private async _createOrUpdateUserProfile(user: User): Promise<void> {
    try {
      const existing = await databases.listDocuments(
        APPWRITE_CONFIG.databaseId, APPWRITE_CONFIG.collections.users,
        [Query.equal('userId', user.id)]
      );
      const data = { userId: user.id, email: user.email, name: user.name || '',
                     updatedAt: new Date().toISOString() };
      if (existing.documents.length > 0) {
        await databases.updateDocument(APPWRITE_CONFIG.databaseId,
          APPWRITE_CONFIG.collections.users, existing.documents[0].$id, data);
      } else {
        await databases.createDocument(APPWRITE_CONFIG.databaseId,
          APPWRITE_CONFIG.collections.users, ID.unique(),
          { ...data, createdAt: new Date().toISOString() });
      }
    } catch { /* profile sync is non-critical */ }
  }
}

export const authService = new AuthService();
```

---

## Part 3 — Multi-User SQLite Schema

**Rule: Every table that holds user data MUST have a `userId` column and an index on it.**

```typescript
// services/database.ts

await db.execAsync(`
  CREATE TABLE IF NOT EXISTS recipes (
    id          TEXT PRIMARY KEY,
    userId      TEXT NOT NULL,          -- ← scopes data to owner
    cloudId     TEXT,                   -- Appwrite document $id after sync
    title       TEXT NOT NULL,
    data        TEXT,                   -- JSON blob
    synced      INTEGER DEFAULT 0,      -- 0=pending, 1=synced
    deletedAt   TEXT,                   -- soft delete timestamp
    updatedAt   TEXT NOT NULL,
    createdAt   TEXT NOT NULL
  );
  CREATE INDEX IF NOT EXISTS idx_recipes_userId  ON recipes(userId);
  CREATE INDEX IF NOT EXISTS idx_recipes_synced  ON recipes(userId, synced);
  CREATE INDEX IF NOT EXISTS idx_recipes_deleted ON recipes(userId, deletedAt);
`);
```

**Query pattern — always filter by userId:**
```typescript
// ✅ correct — user-scoped
const rows = await db.getAllAsync(
  'SELECT * FROM recipes WHERE userId = ? AND deletedAt IS NULL ORDER BY updatedAt DESC',
  [userId]
);

// ❌ wrong — returns ALL users' data
const rows = await db.getAllAsync('SELECT * FROM recipes');
```

**When a second user logs in**, their `userId` is different. All queries automatically return only their rows. No wipe needed, no migration, no conflict.

---

## Part 4 — Auth Context (`context/AuthContext.tsx`)

```typescript
import React, { createContext, useContext, useEffect, useRef, useState } from 'react';
import NetInfo from '@react-native-community/netinfo';
import { authService, User } from '@/services/auth';
import { incrementalSync } from '@/services/incrementalSync';
import { offlineQueue } from '@/services/offlineQueue';

interface AuthContextType {
  user: User | null;
  isAuthenticated: boolean;
  isInitialized: boolean;
  isSyncing: boolean;
  lastSyncTime: number | null;
  login: (user: User) => Promise<void>;
  logout: () => Promise<void>;
  forceSync: () => Promise<void>;
}

const AuthContext = createContext<AuthContextType | null>(null);
const SYNC_INTERVAL_MS = 5 * 60 * 1000; // 5 minutes

export function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser]               = useState<User | null>(null);
  const [isInitialized, setInit]      = useState(false);
  const [isSyncing, setIsSyncing]     = useState(false);
  const [lastSyncTime, setLastSync]   = useState<number | null>(null);
  const syncIntervalRef               = useRef<ReturnType<typeof setInterval> | null>(null);
  const isOnlineRef                   = useRef(true);

  // ── App startup — restore session ────────────────────────────────────────
  useEffect(() => {
    (async () => {
      const restored = await authService.getCurrentUser();
      if (restored) {
        setUser(restored);
        _startSyncLoop(restored);
        // Initial sync after restore (non-blocking)
        _doSync(restored.id).catch(() => {});
      }
      setInit(true);
    })();
  }, []);

  // ── Network awareness — force sync on reconnect ───────────────────────────
  useEffect(() => {
    const unsub = NetInfo.addEventListener(state => {
      const wasOffline = !isOnlineRef.current;
      isOnlineRef.current = !!state.isConnected;

      if (wasOffline && isOnlineRef.current && user) {
        console.log('[Auth] Network restored — draining queue + syncing');
        offlineQueue.process(user.id).catch(() => {});
        _doSync(user.id).catch(() => {});
      }
    });
    return unsub;
  }, [user]);

  // ── Login ─────────────────────────────────────────────────────────────────
  const login = async (loggedInUser: User) => {
    setUser(loggedInUser);
    _startSyncLoop(loggedInUser);
    await _doSync(loggedInUser.id);
  };

  // ── Logout ────────────────────────────────────────────────────────────────
  const logout = async () => {
    _stopSyncLoop();
    await authService.logout(async () => {
      // Quick sync before session is destroyed
      if (user && isOnlineRef.current) {
        await incrementalSync.quickSync(user.id);
      }
    });
    setUser(null);
    setLastSync(null);
    // ✅ Local SQLite data is preserved — scoped by userId
    // Next user who logs in will only see their own rows
  };

  // ── Force sync (pull-to-refresh, manual trigger) ──────────────────────────
  const forceSync = async () => {
    if (!user || isSyncing || !isOnlineRef.current) return;
    await _doSync(user.id);
  };

  // ── Internal ──────────────────────────────────────────────────────────────
  const _doSync = async (userId: string) => {
    if (isSyncing) return;
    setIsSyncing(true);
    try {
      await offlineQueue.process(userId);
      await incrementalSync.fullSync(userId);
      setLastSync(Date.now());
    } catch (e) {
      console.warn('[Auth] Sync failed:', e);
    } finally {
      setIsSyncing(false);
    }
  };

  const _startSyncLoop = (u: User) => {
    _stopSyncLoop();
    syncIntervalRef.current = setInterval(() => {
      if (isOnlineRef.current) _doSync(u.id).catch(() => {});
    }, SYNC_INTERVAL_MS);
  };

  const _stopSyncLoop = () => {
    if (syncIntervalRef.current) {
      clearInterval(syncIntervalRef.current);
      syncIntervalRef.current = null;
    }
  };

  return (
    <AuthContext.Provider value={{
      user, isAuthenticated: !!user, isInitialized,
      isSyncing, lastSyncTime, login, logout, forceSync,
    }}>
      {children}
    </AuthContext.Provider>
  );
}

export const useAuth = () => {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error('useAuth must be inside AuthProvider');
  return ctx;
};
```

---

## Part 5 — Offline Queue (`services/offlineQueue.ts`)

```typescript
import AsyncStorage from '@react-native-async-storage/async-storage';

const QUEUE_KEY = '@offline_queue';
const MAX_RETRIES = 3;

export interface QueuedOperation {
  id: string;
  type: 'create' | 'update' | 'delete';
  entity: 'recipe' | 'grocery' | 'mealPlan' | 'settings';
  userId: string;
  data: any;
  timestamp: number;
  retryCount: number;
  lastError?: string;
}

class OfflineQueue {
  private _load = async (): Promise<QueuedOperation[]> => {
    try {
      const raw = await AsyncStorage.getItem(QUEUE_KEY);
      return raw ? JSON.parse(raw) : [];
    } catch { return []; }
  };

  private _save = async (ops: QueuedOperation[]) =>
    AsyncStorage.setItem(QUEUE_KEY, JSON.stringify(ops));

  async enqueue(op: Omit<QueuedOperation, 'id' | 'timestamp' | 'retryCount'>): Promise<void> {
    const queue = await this._load();
    queue.push({ ...op, id: `${Date.now()}_${Math.random()}`, timestamp: Date.now(), retryCount: 0 });
    await this._save(queue);
  }

  /** Called on network restore or login — processes all queued ops for a user */
  async process(userId: string, handlers: Record<string, Record<string, (op: QueuedOperation) => Promise<void>>> = {}): Promise<void> {
    const queue = await this._load();
    const pending = queue.filter(op => op.userId === userId && op.retryCount < MAX_RETRIES);
    const remaining: QueuedOperation[] = [];

    for (const op of pending) {
      try {
        const handler = handlers?.[op.entity]?.[op.type];
        if (handler) await handler(op);
        // Success — don't add back to remaining
      } catch (e: any) {
        op.retryCount++;
        op.lastError = e.message;
        remaining.push(op);
      }
    }

    // Keep ops from other users + failed ops (under retry limit)
    const otherUsers = queue.filter(op => op.userId !== userId);
    await this._save([...otherUsers, ...remaining]);
  }

  async clear(userId: string): Promise<void> {
    const queue = await this._load();
    await this._save(queue.filter(op => op.userId !== userId));
  }

  async count(userId: string): Promise<number> {
    const queue = await this._load();
    return queue.filter(op => op.userId === userId).length;
  }
}

export const offlineQueue = new OfflineQueue();
```

---

## Part 6 — Incremental Sync (`services/incrementalSync.ts`)

```typescript
import AsyncStorage from '@react-native-async-storage/async-storage';
import { databases, APPWRITE_CONFIG, ID, Query } from '@/lib/appwrite';
import { recipeDB, groceryDB, mealPlanDB } from './database';

const LAST_SYNC_KEY = (userId: string) => `@lastSync_${userId}`;

class IncrementalSync {

  // ── Quick Sync — called on logout, app background ─────────────────────────
  // Only uploads unsynced local changes. Fast.
  async quickSync(userId: string): Promise<void> {
    await Promise.allSettled([
      this._uploadUnsynced('recipes', userId),
      this._uploadUnsynced('grocery', userId),
      this._uploadUnsynced('mealPlans', userId),
    ]);
  }

  // ── Full Sync — called on login, every 5 min, on reconnect ────────────────
  // Bidirectional: uploads local changes + downloads cloud updates.
  async fullSync(userId: string): Promise<void> {
    const lastSync = await AsyncStorage.getItem(LAST_SYNC_KEY(userId));
    const since    = lastSync ? new Date(parseInt(lastSync)) : new Date(0);

    await Promise.allSettled([
      this._syncEntity('recipes',   userId, since),
      this._syncEntity('grocery',   userId, since),
      this._syncEntity('mealPlans', userId, since),
      this._syncSettings(userId),
    ]);

    await AsyncStorage.setItem(LAST_SYNC_KEY(userId), Date.now().toString());
  }

  // ── Per-Entity Bidirectional Sync ─────────────────────────────────────────
  private async _syncEntity(entity: string, userId: string, since: Date): Promise<void> {
    // 1. Upload local changes first
    await this._uploadUnsynced(entity, userId);

    // 2. Pull cloud changes since last sync
    const cloudDocs = await databases.listDocuments(
      APPWRITE_CONFIG.databaseId, entity,
      [
        Query.equal('userId', userId),
        Query.greaterThan('updatedAt', since.toISOString()),
        Query.orderDesc('updatedAt'),
        Query.limit(500),
      ]
    );

    // 3. Merge into local SQLite
    for (const doc of cloudDocs.documents) {
      await this._mergeCloudDoc(entity, userId, doc);
    }

    // 4. Handle soft-deleted records
    await this._syncDeletions(entity, userId, since);
  }

  // ── Upload local unsynced rows ────────────────────────────────────────────
  private async _uploadUnsynced(entity: string, userId: string): Promise<void> {
    const db       = this._getDB(entity);
    const unsynced = await db.getUnsynced(userId); // rows where synced = 0, deletedAt IS NULL

    for (const row of unsynced) {
      try {
        const data = { ...JSON.parse(row.data || '{}'), userId, updatedAt: row.updatedAt };

        if (row.cloudId) {
          // Update existing cloud document
          await databases.updateDocument(APPWRITE_CONFIG.databaseId, entity, row.cloudId, data);
        } else {
          // Create new cloud document
          const doc = await databases.createDocument(
            APPWRITE_CONFIG.databaseId, entity, ID.unique(), data
          );
          await db.markSynced(row.id, doc.$id);
        }
      } catch (e: any) {
        console.warn(`[Sync] Failed to upload ${entity} ${row.id}:`, e.message);
      }
    }
  }

  // ── Conflict resolution: timestamp wins ───────────────────────────────────
  private async _mergeCloudDoc(entity: string, userId: string, cloudDoc: any): Promise<void> {
    const db       = this._getDB(entity);
    const localRow = await db.getByCloudId(cloudDoc.$id);

    if (!localRow) {
      // Not in local DB — insert it
      await db.upsertFromCloud(cloudDoc);
      return;
    }

    const localTime = new Date(localRow.updatedAt).getTime();
    const cloudTime = new Date(cloudDoc.updatedAt).getTime();

    if (cloudTime > localTime) {
      // Cloud is newer — overwrite local
      await db.upsertFromCloud(cloudDoc);
    }
    // else: local is newer — skip (it will be uploaded in next _uploadUnsynced pass)
  }

  // ── Deletion sync ─────────────────────────────────────────────────────────
  // Soft deletes: local rows have deletedAt set. Cloud deletes use a deletedAt field.
  private async _syncDeletions(entity: string, userId: string, since: Date): Promise<void> {
    const db = this._getDB(entity);

    // 1. Upload locally deleted rows to cloud (set deletedAt on cloud doc)
    const localDeleted = await db.getDeletedSince(userId, since);
    for (const row of localDeleted) {
      if (row.cloudId) {
        try {
          await databases.updateDocument(APPWRITE_CONFIG.databaseId, entity, row.cloudId,
            { deletedAt: row.deletedAt });
        } catch {}
      }
    }

    // 2. Pull cloud deletions and apply locally
    const cloudDeleted = await databases.listDocuments(
      APPWRITE_CONFIG.databaseId, entity,
      [
        Query.equal('userId', userId),
        Query.isNotNull('deletedAt'),
        Query.greaterThan('deletedAt', since.toISOString()),
        Query.limit(200),
      ]
    );
    for (const doc of cloudDeleted.documents) {
      await db.softDeleteByCloudId(doc.$id);
    }
  }

  private _getDB(entity: string) {
    return { recipes: recipeDB, grocery: groceryDB, mealPlans: mealPlanDB }[entity]!;
  }

  private async _syncSettings(userId: string): Promise<void> {
    // Settings sync: last-write wins based on updatedAt timestamp
    try {
      const local = await databases.listDocuments(
        APPWRITE_CONFIG.databaseId, 'user-settings',
        [Query.equal('userId', userId)]
      ).catch(() => ({ documents: [] }));

      // ... merge local vs cloud settings by timestamp
    } catch {}
  }
}

export const incrementalSync = new IncrementalSync();
```

---

## Part 7 — Write Operations (the full lifecycle)

### Create
```typescript
async function createRecipe(userId: string, recipe: Recipe): Promise<void> {
  const row = {
    id: ID.unique(), userId,
    data: JSON.stringify(recipe),
    synced: 0, cloudId: null,
    updatedAt: new Date().toISOString(),
    createdAt: new Date().toISOString(),
  };

  // 1. SQLite first — always succeeds
  await recipeDB.insert(row);

  // 2. Try cloud immediately
  const online = await NetInfo.fetch().then(s => s.isConnected);
  if (online) {
    try {
      const doc = await databases.createDocument(
        APPWRITE_CONFIG.databaseId, 'recipes', ID.unique(),
        { ...recipe, userId, updatedAt: row.updatedAt }
      );
      await recipeDB.markSynced(row.id, doc.$id);
    } catch {
      // Cloud failed — offline queue picks it up
      await offlineQueue.enqueue({ type: 'create', entity: 'recipe', userId, data: row });
    }
  } else {
    await offlineQueue.enqueue({ type: 'create', entity: 'recipe', userId, data: row });
  }
}
```

### Update
```typescript
async function updateRecipe(userId: string, id: string, changes: Partial<Recipe>): Promise<void> {
  const updatedAt = new Date().toISOString();

  // 1. Update local first
  await recipeDB.update(id, { ...changes, updatedAt, synced: 0 });

  // 2. Try cloud
  const row    = await recipeDB.getById(id);
  const online = await NetInfo.fetch().then(s => s.isConnected);

  if (online && row.cloudId) {
    try {
      await databases.updateDocument(
        APPWRITE_CONFIG.databaseId, 'recipes', row.cloudId,
        { ...changes, userId, updatedAt }
      );
      await recipeDB.markSynced(id, row.cloudId);
    } catch {
      await offlineQueue.enqueue({ type: 'update', entity: 'recipe', userId, data: { id, changes } });
    }
  } else {
    await offlineQueue.enqueue({ type: 'update', entity: 'recipe', userId, data: { id, changes } });
  }
}
```

### Delete (Soft Delete)
```typescript
// ✅ Always soft-delete — never hard-delete immediately
// This ensures the deletion propagates to other devices via sync

async function deleteRecipe(userId: string, id: string): Promise<void> {
  const deletedAt = new Date().toISOString();

  // 1. Soft-delete locally (sets deletedAt, UI hides immediately)
  await recipeDB.softDelete(id, deletedAt);

  // 2. Propagate to cloud
  const row    = await recipeDB.getById(id);
  const online = await NetInfo.fetch().then(s => s.isConnected);

  if (online && row.cloudId) {
    try {
      // Option A: Soft delete on cloud (recommended — preserves audit trail)
      await databases.updateDocument(
        APPWRITE_CONFIG.databaseId, 'recipes', row.cloudId, { deletedAt }
      );
      // Option B: Hard delete (use only when GDPR wipe is needed)
      // await databases.deleteDocument(APPWRITE_CONFIG.databaseId, 'recipes', row.cloudId);
    } catch {
      await offlineQueue.enqueue({ type: 'delete', entity: 'recipe', userId,
                                   data: { id, cloudId: row.cloudId, deletedAt } });
    }
  } else {
    await offlineQueue.enqueue({ type: 'delete', entity: 'recipe', userId,
                                 data: { id, cloudId: row.cloudId, deletedAt } });
  }
}
```

---

## Part 8 — Multi-User Lifecycle (Two Users, One Device)

```
User A logs in
  → session stored in AsyncStorage as { userId: 'userA', ... }
  → sync loop started for userA
  → all reads: WHERE userId = 'userA'

User A logs out
  → quickSync uploads any pending data for userA
  → Appwrite session deleted
  → AsyncStorage session cleared
  → sync loop stopped
  → SQLite untouched (userA's rows still there, filtered by userId)

User B logs in
  → session stored as { userId: 'userB', ... }
  → sync loop started for userB
  → all reads: WHERE userId = 'userB' → returns ONLY userB's data
  → userA's rows invisible to userB (different userId filter)

User B creates a recipe
  → inserted with userId = 'userB'
  → completely separate from userA's recipes

User A logs back in
  → reads WHERE userId = 'userA' → their data is still there, unchanged
```

**No data migration. No wipe. No collision. By design.**

---

## Part 9 — Force Sync / Persistent Online Push

### Manual trigger (pull-to-refresh)
```typescript
// In any screen
const { forceSync, isSyncing } = useAuth();

<RefreshControl refreshing={isSyncing} onRefresh={forceSync} />
```

### Force sync on app foreground
```typescript
// In AuthContext or _layout.tsx
import { AppState } from 'react-native';

useEffect(() => {
  const sub = AppState.addEventListener('change', state => {
    if (state === 'active' && user && isOnlineRef.current) {
      _doSync(user.id).catch(() => {});
    }
  });
  return () => sub.remove();
}, [user]);
```

### Force sync on network restore (already in AuthContext)
```typescript
NetInfo.addEventListener(state => {
  if (wasOffline && state.isConnected && user) {
    offlineQueue.process(user.id).catch(() => {});
    _doSync(user.id).catch(() => {});
  }
});
```

### Persistent background sync (every 5 minutes)
```typescript
// Auto-started in AuthContext on login, stopped on logout
syncIntervalRef.current = setInterval(() => {
  if (isOnlineRef.current) _doSync(user.id).catch(() => {});
}, 5 * 60 * 1000);
```

---

## Part 10 — Common Gotchas

| Problem | Cause | Fix |
|---|---|---|
| "Route not found" in Appwrite function | `"type":"module"` in package.json | Remove it — must be CommonJS |
| "Invalid token" on Apple Sign-In | `users.createSession()` instead of `users.createToken()` | Use `createToken()` |
| Email missing on returning Apple users | Apple only sends email once | Decode JWT — email is always in claims |
| Second user sees first user's data | No `userId` filter on queries | Add `WHERE userId = ?` to every query |
| Deleted item reappears after sync | Hard delete locally but cloud still has it | Always soft-delete; propagate `deletedAt` to cloud |
| Offline op lost after app kill | Storing queue in memory | Use AsyncStorage to persist the queue |
| Sync runs for logged-out user | Interval not cleared on logout | Call `clearInterval` in logout, stop via `_stopSyncLoop()` |
| Conflict: both local and cloud updated | No timestamp comparison | Use `updatedAt` — later timestamp wins |
| Data not loading after force sync | UI not listening to SQLite changes | Emit an event / use reactive store after sync writes |
| Apple userId too long for Appwrite | Apple IDs are 44+ chars | `appleSubject.substring(0,30).replace(/[^a-zA-Z0-9]/g,'_')` |
| Cold start timeout on first call | Runtime container warming up | Set function `timeout: 30` |
| 401 on function call | `execute: []` in config | Set `execute: ["any"]` |
