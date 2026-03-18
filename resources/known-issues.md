# Known Issues

## Initial Release Notes (v1.0.0)

This is the initial release of ReelSearch. The following items must be configured or may require attention during deployment:

### [ISSUE-001] yt-dlp and ffmpeg Requirements

- **Status:** Open / Configuration Required
- **Severity:** Critical
- **Affected area:** Ingestion Pipeline
- **Description:** The BullMQ worker that processes video URLs requires yt-dlp and ffmpeg to be installed on the worker machine. These are external system dependencies and are not bundled with the application.
- **Workaround:** Install via package manager:
  - macOS: `brew install yt-dlp ffmpeg`
  - Linux (Ubuntu/Debian): `sudo apt-get install yt-dlp ffmpeg`
  - Other systems: See [yt-dlp docs](https://github.com/yt-dlp/yt-dlp/wiki/Installation) and [ffmpeg docs](https://ffmpeg.org/download.html)
- **Related:** T009 (yt-dlp worker), T011 (Frame sampler)

### [ISSUE-002] Supabase Storage Bucket

- **Status:** Open / Configuration Required
- **Severity:** High
- **Affected area:** Ingestion Pipeline, File Storage
- **Description:** The application stores thumbnails and video metadata in a Supabase storage bucket. This bucket must be manually created in the Supabase dashboard before the ingestion pipeline can save files.
- **Workaround:**
  1. Log into Supabase dashboard
  2. Navigate to Storage section
  3. Create a new bucket (typically named "reel-storage" or similar)
  4. Configure bucket policies to allow authenticated users to upload/read files
  5. Update .env with the bucket name
- **Related:** T042 (Supabase storage setup)

### [ISSUE-003] Google OAuth Credentials

- **Status:** Open / Configuration Required
- **Severity:** High
- **Affected area:** Authentication
- **Description:** The application uses Google OAuth for user authentication. Google OAuth client credentials (ID and secret) must be obtained from the Google Cloud Console and configured in environment variables before authentication will work.
- **Workaround:**
  1. Go to [Google Cloud Console](https://console.cloud.google.com/)
  2. Create a new project or use existing one
  3. Enable Google+ API
  4. Create OAuth 2.0 credentials (Web application type)
  5. Add authorized redirect URIs for your deployment
  6. Set `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` in .env
- **Related:** T005 (NextAuth configuration), T033 (Login page)

### [ISSUE-004] Dead NL search API route and service

- **Status:** Open / Cleanup Needed
- **Severity:** Low
- **Affected area:** Search
- **Description:** The `POST /api/search/nl` route and `src/services/nl-search.ts` service are no longer used by the frontend after the search simplification (2026-03-18). The NL search component now calls `GET /api/reels?q=` directly. These files can be safely deleted.
- **Workaround:** No user impact — unused code.
- **Related:** T021 (Natural language search)

---

## Template

When adding issues, use this format:

### [ISSUE-ID] Short description

- **Status:** Open / In Progress / Workaround Available
- **Severity:** Critical / High / Medium / Low
- **Affected area:** (e.g., Ingestion, Search, Auth)
- **Description:** Detailed explanation of the issue.
- **Workaround:** (if applicable)
- **Related:** Links to issues, PRs, or tasks.
