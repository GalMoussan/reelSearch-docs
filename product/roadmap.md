# Roadmap

## Build Phases

### Phase 1: Foundation

**Theme:** Project scaffold, database, auth, and basic UI shell.

- Initialize Next.js 15 project with TypeScript, Tailwind CSS, shadcn/ui
- Set up PostgreSQL with Prisma schema (users, reels, tags, transcripts)
- Enable pgvector extension and vector column
- Configure NextAuth.js with Google OAuth
- Build app layout: header, sidebar, main content area
- Set up Redis and BullMQ infrastructure

### Phase 2: Ingestion Pipeline

**Theme:** URL submission and background video processing.

- Build URL submission form with validation
- Implement yt-dlp download worker (video + metadata extraction)
- Set up Supabase Storage upload (video files + thumbnails)
- Build BullMQ job queue with retry logic and error handling
- Implement reel status tracking (PENDING through PROCESSED/FAILED)
- Create real-time status updates for the user (polling or SSE)

### Phase 3: AI Analysis

**Theme:** Transcription, vision analysis, and tag generation.

- Integrate OpenAI Whisper API for audio transcription
- Build audio extraction step (ffmpeg)
- Integrate Claude Vision API for frame analysis
- Implement key frame extraction logic
- Build tag generation prompt and structured output parsing
- Store transcripts (EN + HE) and tags with confidence scores
- Generate and store embeddings for semantic search

### Phase 4: Search & Discovery

**Theme:** Full-text search, semantic search, tag browsing.

- Implement PostgreSQL full-text search on transcripts and tags
- Implement pgvector semantic search with query embedding
- Build hybrid search (RRF score fusion)
- Build search UI: search bar, filters, result grid
- Build tag cloud / tag list browsing view
- Implement cursor-based pagination
- Build reel detail page (player, transcript, tags)

### Phase 5: Polish & UX

**Theme:** Loading states, error handling, responsive design, performance.

- Add skeleton loaders and Suspense boundaries
- Implement toast notifications for processing status
- Responsive design for mobile and tablet
- Optimistic UI updates
- Error boundary components
- Empty states and onboarding flow
- Keyboard shortcuts for power users

### Phase 6: Production

**Theme:** Deployment, monitoring, and hardening.

- Set up production environment (Vercel + managed Postgres + Redis)
- Configure rate limiting on API routes
- Add request logging and error monitoring (Sentry)
- Set up BullMQ dashboard (Bull Board) for job monitoring
- Performance optimization (query caching, image optimization)
- Security audit (input sanitization, auth checks, CORS)
- Write deployment runbook

## Future Versions

| Version | Focus | Timeline |
|---------|-------|----------|
| v1.1 | Collections | Post-launch |
| v1.2 | Smart suggestions & recommendations | Post-launch + 2 weeks |
| v1.3 | Sharing & export | Post-launch + 4 weeks |
| v1.4 | Advanced filters | Post-launch + 6 weeks |
| v1.5 | Bulk operations | Post-launch + 8 weeks |
| v2.0 | TikTok & YouTube Shorts support | TBD |
