# T009 — yt-dlp Download Worker

## Meta
- **Phase:** 2 — Ingestion Pipeline
- **Agent Type:** backend
- **Depends On:** T006
- **Blocks:** T010, T011, T015
- **Branch:** `feat/T009-ytdlp-worker`

## Objective
Implement yt-dlp download worker that downloads video, audio, and thumbnail to temp storage.

## Context
After a reel is submitted and a BullMQ job is enqueued, the first processing step is downloading the media. yt-dlp is the industry-standard tool for downloading Instagram reels. The worker downloads three assets (video, audio, thumbnail) to a per-reel temp directory, uploads the thumbnail to Supabase Storage for persistent access, and updates the reel record with the thumbnail URL.

## Tasks
1. **Create downloader service** (`src/services/downloader.ts`)
   - Wrap yt-dlp CLI via child_process.execFile for safe command execution
   - Accept reel URL and reel ID as parameters
   - Return paths to downloaded files

2. **Download video** (`src/services/downloader.ts`)
   - Download video to /tmp/reelsearch/{reelId}/video.mp4
   - Create temp directory if it does not exist

3. **Extract audio** (`src/services/downloader.ts`)
   - Extract audio to /tmp/reelsearch/{reelId}/audio.mp3 using yt-dlp --extract-audio
   - Use --audio-format mp3 flag for consistent output format

4. **Download thumbnail** (`src/services/downloader.ts`)
   - Download thumbnail to /tmp/reelsearch/{reelId}/thumb.jpg
   - Use yt-dlp --write-thumbnail flag

5. **Upload thumbnail to Supabase Storage** (`src/services/downloader.ts`)
   - Upload thumb.jpg to Supabase Storage bucket
   - Get public URL for the uploaded thumbnail

6. **Update reel record** (`src/services/downloader.ts`)
   - Update reel.thumbnailUrl with the Supabase Storage public URL
   - Integrate download step into reel-processor worker pipeline

## Files to Create/Modify
```
src/services/downloader.ts        # yt-dlp wrapper: download video, audio, thumbnail
src/workers/reel-processor.ts     # Modify to call downloader as first pipeline step
```

## Acceptance Criteria
- [ ] yt-dlp downloads video successfully to temp directory
- [ ] Audio extracted as MP3 to temp directory
- [ ] Thumbnail uploaded to Supabase Storage with public URL
- [ ] reel.thumbnailUrl updated in database
- [ ] Temp directory created per reel ID at /tmp/reelsearch/{reelId}/
