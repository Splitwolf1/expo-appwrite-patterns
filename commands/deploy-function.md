---
description: Deploy or redeploy an Appwrite function from the current project. Packages, uploads, and activates the deployment. Use when you need to push a new version of apple-signin or any other Appwrite function.
argument-hint: <function-id> [project-path]
allowed-tools: [Read, Bash, Glob]
---

Deploy an Appwrite function to the self-hosted Appwrite instance at `appwrite.manyaradev.com`.

## Arguments
Parse `$ARGUMENTS`:
- First word = function ID (e.g. `apple-signin`)
- Second word (optional) = path to the app folder (defaults to current directory)

## Steps

### 1. Find the function directory
Look for `functions/<function-id>/` in the project path. If not found, check `appwrite/functions/<function-id>/`.

### 2. Read credentials
Look for credentials in this order:
1. `.env` file in project root — look for `EXPO_PUBLIC_APPWRITE_PROJECT_ID` and `EXPO_PUBLIC_APPWRITE_API_KEY`
2. `appwrite.json` in project root — read `projectId`
3. Ask user if not found

**Appwrite endpoint is always:** `https://appwrite.manyaradev.com/v1`

### 3. Validate the function
Before deploying, check:
- `package.json` has no `"type": "module"` (must be CommonJS)
- `node-appwrite` is `^15.0.0` or higher
- `entrypoint` file exists (`src/main.js` or similar)
- `module.exports` is used (not `export default`)

If any check fails, fix it before deploying.

### 4. Package and deploy

```bash
# Package (exclude node_modules)
cd <function-dir>
tar -czf /tmp/<function-id>-deploy.tar.gz --exclude=node_modules --exclude=.git .

# Deploy
curl -s -X POST \
  "https://appwrite.manyaradev.com/v1/functions/<function-id>/deployments" \
  -H "x-appwrite-project: <project-id>" \
  -H "x-appwrite-key: <api-key>" \
  -F "entrypoint=src/main.js" \
  -F "commands=npm install" \
  -F "activate=true" \
  -F "code=@/tmp/<function-id>-deploy.tar.gz;type=application/x-gzip"
```

### 5. Poll for build completion
Poll every 15s up to 3 minutes:
```bash
curl -s "https://appwrite.manyaradev.com/v1/functions/<function-id>/deployments/<deployment-id>" \
  -H "x-appwrite-project: <project-id>" \
  -H "x-appwrite-key: <api-key>"
```

Report: deployment ID, status (waiting/building/ready/failed), build duration, size.

### 6. Report result
- ✅ ready → tell user the function is live
- ❌ failed → show the last 500 chars of `buildLogs` to diagnose
