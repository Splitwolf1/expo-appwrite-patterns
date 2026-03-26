---
name: image-upload-sync
description: Use this skill when implementing image upload, optimization, local caching, or cloud sync with Appwrite Storage in a React Native / Expo app. Triggers on requests like "upload image to Appwrite", "add logo upload", "sync images", "cache images locally", "image picker with upload", "signature upload", "receipt photo", "optimize image before upload", or any file storage work in Expo apps using Appwrite.

Examples:
- "Add logo upload to my settings screen"
- "Upload a signature image to Appwrite Storage"
- "Download and cache images from Appwrite"
- "Implement an image service for my Expo app"
- "Optimize images before uploading"
version: 1.0.0
---

# Image Upload + Optimization + Appwrite Storage Sync

**Stack:** React Native + Expo · Appwrite Storage · expo-image-manipulator · expo-file-system

---

## Overview

This pattern provides a complete image lifecycle:
1. **Optimize** — resize + compress with `expo-image-manipulator`
2. **Save locally** — permanent copy in `documentDirectory`
3. **Upload to Appwrite** — Storage SDK or FormData fetch (for auth header support)
4. **Cache** — download from Appwrite to local cache on first access
5. **URL generation** — view/preview/download URLs from Appwrite Storage

---

## Required Packages

```bash
npx expo install expo-image-manipulator expo-file-system expo-image-picker
```

```json
{
  "dependencies": {
    "expo-image-manipulator": "*",
    "expo-file-system": "*",
    "expo-image-picker": "*",
    "appwrite": "^17.0.0"
  }
}
```

---

## Appwrite Storage Bucket Setup

Define bucket IDs as constants — never hardcode them inline:

```typescript
// In AppwriteService.ts or a constants file
export const STORAGE_BUCKETS = {
  LOGOS:      'business_logos',
  SIGNATURES: 'digital_signatures',
  RECEIPTS:   'receipt_images',
  PDFS:       'invoice_pdfs',
} as const;
```

Create buckets in the Appwrite console with:
- **Max file size:** 10 MB (logos/sigs), 20 MB (receipts)
- **Allowed extensions:** `jpg`, `jpeg`, `png`, `webp` (no PDFs in image buckets)
- **Permissions:** authenticated users read/write their own files

---

## ImageService Implementation

```typescript
// src/services/ImageService.ts
import * as FileSystem from 'expo-file-system/legacy';
import * as ImageManipulator from 'expo-image-manipulator';
import { ID } from 'appwrite';
import AppwriteService, { STORAGE_BUCKETS } from './AppwriteService';

const IMAGE_CONFIG = {
  maxWidth: 1200,
  maxHeight: 1200,
  quality: 0.8,
  thumbnailWidth: 300,
  thumbnailQuality: 0.6,
};

export interface ImageUploadResult {
  success: boolean;
  fileId?: string;
  url?: string;
  localPath?: string;
  error?: string;
}

export const imageService = {

  // ── Optimization ─────────────────────────────────────────────────────────

  async optimize(
    uri: string,
    options?: { maxWidth?: number; maxHeight?: number; quality?: number }
  ): Promise<{ uri: string; width: number; height: number }> {
    try {
      return await ImageManipulator.manipulateAsync(
        uri,
        [{ resize: {
          width:  options?.maxWidth  ?? IMAGE_CONFIG.maxWidth,
          height: options?.maxHeight ?? IMAGE_CONFIG.maxHeight,
        }}],
        { compress: options?.quality ?? IMAGE_CONFIG.quality,
          format: ImageManipulator.SaveFormat.JPEG }
      );
    } catch (error) {
      console.warn('[ImageService] Optimization failed, using original:', error);
      return { uri, width: 0, height: 0 };
    }
  },

  // ── Local Storage ─────────────────────────────────────────────────────────

  /** Copy image to permanent local directory. Returns the stable local path. */
  async saveToLocal(tempUri: string, subDir = 'images'): Promise<string> {
    const dir = `${FileSystem.documentDirectory}${subDir}/`;
    const info = await FileSystem.getInfoAsync(dir);
    if (!info.exists) {
      await FileSystem.makeDirectoryAsync(dir, { intermediates: true });
    }
    const dest = `${dir}${subDir}_${Date.now()}.jpg`;
    await FileSystem.copyAsync({ from: tempUri, to: dest });
    return dest;
  },

  // ── Upload ────────────────────────────────────────────────────────────────

  /**
   * Optimize + upload an image to an Appwrite bucket.
   * Set optimize=false for signatures (SVG-based) and PDFs.
   */
  async upload(
    uri: string,
    bucketId: string,
    fileName?: string,
    optimize = true
  ): Promise<ImageUploadResult> {
    try {
      let imageUri = uri;
      if (optimize) {
        const result = await this.optimize(uri);
        imageUri = result.uri;
      }

      const info = await FileSystem.getInfoAsync(imageUri);
      if (!info.exists) return { success: false, error: 'File not found' };

      const name = fileName || `image_${Date.now()}.jpg`;
      const storage = AppwriteService.getStorage();

      const response = await storage.createFile(
        bucketId,
        ID.unique(),
        { name, type: 'image/jpeg', size: (info as any).size || 0, uri: imageUri } as any
      );

      const fileId = response.$id;
      const url = storage.getFileView(bucketId, fileId).toString();

      console.log(`[ImageService] Uploaded ${fileId} to ${bucketId}`);
      return { success: true, fileId, url, localPath: imageUri };

    } catch (error: any) {
      // Fallback: try FormData upload (better for auth header support)
      return this.uploadViaFormData(uri, bucketId, fileName);
    }
  },

  /** FormData upload — use when SDK upload fails due to auth issues */
  async uploadViaFormData(uri: string, bucketId: string, fileName?: string): Promise<ImageUploadResult> {
    try {
      const fileId  = ID.unique();
      const name    = fileName || `image_${Date.now()}.jpg`;
      const form    = new FormData();
      form.append('fileId', fileId);
      form.append('file', { uri, name, type: 'image/jpeg' } as any);

      const { endpoint, projectId, sessionSecret } = await AppwriteService.getUploadHeaders();
      const headers: Record<string, string> = { 'X-Appwrite-Project': projectId };
      if (sessionSecret) headers['X-Appwrite-Session'] = sessionSecret;

      const res = await fetch(`${endpoint}/storage/buckets/${bucketId}/files`, {
        method: 'POST', headers, body: form,
      });
      if (!res.ok) {
        const err = await res.json().catch(() => ({}));
        throw new Error(err.message || `Upload failed: ${res.status}`);
      }
      const result = await res.json();
      return { success: true, fileId: result.$id };
    } catch (error: any) {
      console.error('[ImageService] FormData upload failed:', error);
      return { success: false, error: error.message };
    }
  },

  // ── Typed upload helpers ─────────────────────────────────────────────────

  async uploadLogo(uri: string): Promise<ImageUploadResult> {
    return this.upload(uri, STORAGE_BUCKETS.LOGOS, `logo_${Date.now()}.jpg`);
  },

  async uploadSignature(uri: string): Promise<ImageUploadResult> {
    return this.upload(uri, STORAGE_BUCKETS.SIGNATURES, `sig_${Date.now()}.png`, false);
  },

  async uploadReceipt(uri: string): Promise<ImageUploadResult> {
    return this.upload(uri, STORAGE_BUCKETS.RECEIPTS, `receipt_${Date.now()}.jpg`);
  },

  // ── URL Generation ────────────────────────────────────────────────────────

  getFileUrl(fileId: string, bucketId: string): string {
    try { return AppwriteService.getStorage().getFileView(bucketId, fileId).toString(); }
    catch { return ''; }
  },

  getPreviewUrl(fileId: string, bucketId: string, width = 600, height = 600, quality = 80): string {
    try {
      return AppwriteService.getStorage()
        .getFilePreview(bucketId, fileId, width, height, undefined as any, quality)
        .toString();
    } catch { return ''; }
  },

  // ── Cache (local download) ────────────────────────────────────────────────

  getCacheDir(): string {
    return `${FileSystem.documentDirectory}imageCache/`;
  },

  getCachedPath(fileId: string): string {
    return `${this.getCacheDir()}${fileId}.jpg`;
  },

  /** Download from Appwrite to local cache. Returns local path or null. */
  async downloadToLocal(fileId: string, bucketId: string, localPath?: string): Promise<string | null> {
    try {
      const url  = AppwriteService.getStorage().getFileDownload(bucketId, fileId).toString();
      const dest = localPath || this.getCachedPath(fileId);

      const dir = dest.substring(0, dest.lastIndexOf('/') + 1);
      if (!(await FileSystem.getInfoAsync(dir)).exists) {
        await FileSystem.makeDirectoryAsync(dir, { intermediates: true });
      }

      const result = await FileSystem.downloadAsync(url, dest);
      return result.status === 200 ? result.uri : null;
    } catch (error) {
      console.error('[ImageService] Download failed:', error);
      return null;
    }
  },

  /**
   * Cache-first image fetch.
   * Returns local path if cached, otherwise downloads from Appwrite.
   */
  async cacheImage(fileId: string, bucketId: string): Promise<string | null> {
    const localPath = this.getCachedPath(fileId);
    if ((await FileSystem.getInfoAsync(localPath)).exists) return localPath;
    return this.downloadToLocal(fileId, bucketId, localPath);
  },

  async cacheLogo(fileId: string): Promise<string | null> {
    return this.cacheImage(fileId, STORAGE_BUCKETS.LOGOS);
  },

  async cacheSignature(fileId: string): Promise<string | null> {
    return this.cacheImage(fileId, STORAGE_BUCKETS.SIGNATURES);
  },

  // ── Cache Management ──────────────────────────────────────────────────────

  async clearCache(): Promise<void> {
    try {
      const dir = this.getCacheDir();
      if ((await FileSystem.getInfoAsync(dir)).exists) {
        await FileSystem.deleteAsync(dir, { idempotent: true });
      }
    } catch (error) { console.warn('[ImageService] clearCache failed:', error); }
  },

  async getCacheSize(): Promise<number> {
    try {
      const dir = this.getCacheDir();
      if (!(await FileSystem.getInfoAsync(dir)).exists) return 0;
      const files = await FileSystem.readDirectoryAsync(dir);
      let total = 0;
      for (const f of files) {
        const info = await FileSystem.getInfoAsync(`${dir}${f}`);
        if (info.exists) total += (info as any).size || 0;
      }
      return total;
    } catch { return 0; }
  },

  formatFileSize(bytes: number): string {
    if (bytes === 0) return '0 B';
    const k = 1024, sizes = ['B', 'KB', 'MB', 'GB'];
    const i = Math.floor(Math.log(bytes) / Math.log(k));
    return `${parseFloat((bytes / Math.pow(k, i)).toFixed(1))} ${sizes[i]}`;
  },
};

export default imageService;
```

---

## Image Picker Integration

```typescript
import * as ImagePicker from 'expo-image-picker';

async function pickAndUploadLogo(onSuccess: (fileId: string, localPath: string) => void) {
  const { status } = await ImagePicker.requestMediaLibraryPermissionsAsync();
  if (status !== 'granted') {
    alert('Permission required to access photos');
    return;
  }

  const result = await ImagePicker.launchImageLibraryAsync({
    mediaTypes: ImagePicker.MediaTypeOptions.Images,
    allowsEditing: true,
    aspect: [1, 1],      // square crop for logos
    quality: 1,           // keep original — ImageService will optimize
  });

  if (!result.canceled && result.assets[0]) {
    const uri = result.assets[0].uri;

    // Save permanently to local storage first
    const localPath = await imageService.saveToLocal(uri, 'logos');

    // Upload to Appwrite in background
    const uploadResult = await imageService.uploadLogo(localPath);
    if (uploadResult.success && uploadResult.fileId) {
      onSuccess(uploadResult.fileId, localPath);
    }
  }
}
```

---

## Sync Pattern: Logo + Signature in Business Settings

```typescript
// In UnifiedStorageService — sync image files when pulling cloud data

async resolveBusinessSettingsImages(settings: BusinessSettings): Promise<BusinessSettings> {
  const resolved = { ...settings };

  // Resolve logo: if we have a cloud fileId but no local path, download it
  if (settings.logoFileId && !settings.logo) {
    const localPath = await imageService.cacheLogo(settings.logoFileId);
    if (localPath) resolved.logo = localPath;
  }

  // Resolve signature
  if (settings.signatureFileId && !settings.signature) {
    const localPath = await imageService.cacheSignature(settings.signatureFileId);
    if (localPath) resolved.signature = localPath;
  }

  return resolved;
}
```

---

## Storing Image References in Data Models

Always store **two fields** per image — local path + cloud fileId:

```typescript
interface BusinessSettings {
  logo?: string;          // local path: file:///data/.../logos/logo_123.jpg
  logoFileId?: string;    // Appwrite fileId: abc123def456
  signature?: string;     // local path
  signatureFileId?: string;
}
```

On save:
```typescript
// When user picks a new logo
const localPath  = await imageService.saveToLocal(pickedUri, 'logos');
const upload     = await imageService.uploadLogo(localPath);

await saveBusinessSettings({
  ...existingSettings,
  logo: localPath,                          // for immediate local display
  logoFileId: upload.fileId ?? undefined,   // for cloud sync/download
});
```

On cloud sync download:
```typescript
// After downloading settings from Appwrite, resolve image paths
const withImages = await resolveBusinessSettingsImages(cloudSettings);
await DatabaseService.saveBusinessSettings(withImages);
```

---

## Displaying Images

```typescript
// In your React component
function LogoDisplay({ settings }: { settings: BusinessSettings }) {
  const logoUri = settings.logo
    ?? (settings.logoFileId
        ? imageService.getPreviewUrl(settings.logoFileId, STORAGE_BUCKETS.LOGOS, 300, 300)
        : null);

  if (!logoUri) return <Placeholder />;
  return <Image source={{ uri: logoUri }} style={{ width: 100, height: 100 }} />;
}
```

---

## Common Gotchas

| Problem | Cause | Fix |
|---|---|---|
| Upload works in dev but fails in prod | Missing auth header | Use `uploadViaFormData` with session token |
| Image shows on local device but not after re-install | Stored absolute path, not relative | Store fileId, reconstruct path from `documentDirectory` |
| Logo disappears after cloud sync | Resolved local path not saved back | Call `resolveBusinessSettingsImages()` after cloud download |
| Slow image loading | Downloading from Appwrite every time | Use `cacheImage()` — returns local path if already downloaded |
| Upload fails silently | Error swallowed | Always check `uploadResult.success` and log `uploadResult.error` |
| `expo-file-system` import issue | Legacy vs new API | Use `expo-file-system/legacy` for full FileSystem API |
| Large images OOM crash | No optimization before upload | Always call `imageService.optimize()` or pass `optimize=true` |
