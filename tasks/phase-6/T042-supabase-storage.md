# T042 — Supabase Storage Setup

## Meta
- **Phase:** 6 — Polish & Deploy
- **Agent Type:** infra
- **Depends On:** T036
- **Blocks:** T043
- **Branch:** `feat/T042-supabase-storage`

## Objective
Document Supabase storage bucket creation for thumbnails and create a helper utility for uploading files and generating public URLs.

## Context
Reel thumbnails need to be stored somewhere accessible via public URL for display in the frontend. Supabase Storage provides an S3-compatible object store with built-in CDN. A 'thumbnails' bucket set to public allows direct URL access without signed URLs, simplifying the frontend image loading.

## Tasks
1. **Create Supabase storage utility** (`src/lib/supabase.ts`)
   - Initialize Supabase client with service role key (for server-side uploads)
   - `uploadThumbnail(reelId: string, buffer: Buffer, contentType: string)` function
     - Upload to 'thumbnails' bucket with path: `thumbnails/{reelId}.jpg`
     - Return public URL
   - `getThumbnailUrl(reelId: string)` function
     - Generate public URL for a thumbnail
   - Error handling for upload failures
   - Create a separate browser client export (anon key) for client-side usage

2. **Document bucket setup** (docs update)
   - Instructions for creating 'thumbnails' bucket in Supabase dashboard
   - Set bucket to public
   - Configure allowed MIME types (image/jpeg, image/png, image/webp)
   - Set max file size (5MB)

## Files to Create/Modify
```
src/lib/supabase.ts   # Supabase client + storage helper utilities
```

## Acceptance Criteria
- [ ] Supabase client initialized with proper credentials
- [ ] uploadThumbnail uploads to correct bucket and path
- [ ] getThumbnailUrl returns valid public URL
- [ ] Upload errors handled gracefully with descriptive messages
- [ ] Bucket setup documented (create, set public, MIME types, size limit)
- [ ] Separate server and browser client exports
