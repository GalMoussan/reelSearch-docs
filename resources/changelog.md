# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.0.0] - 2026-03-12

### Added

#### Phase 1 — Foundation
- Next.js 15 with TypeScript strict mode
- Tailwind CSS + shadcn/ui component library
- PostgreSQL with Prisma ORM (Reel/Tag/User schema)
- pgvector extension for semantic search
- NextAuth.js with Google OAuth provider
- Redis + BullMQ for async job processing

#### Phase 2 — Ingestion Pipeline
- POST /api/reels endpoint for URL submission
- yt-dlp worker for video download and metadata extraction
- Whisper integration for audio transcription with language detection (EN/HE)
- Frame sampler extracting 5 keyframes as base64 from videos
- Claude Vision integration for structured analysis
- Tag normalizer (lowercase, deduplicate, upsert)
- Embedding generator using OpenAI API
- Cleanup worker for temporary file management
- Error handling with failed reel tracking

#### Phase 3 — Search & Discovery
- GET /api/reels with pagination, tag filtering, and keyword search
- PostgreSQL tsvector full-text search on transcript + summary
- Tag cloud endpoint (GET /api/tags) with reel counts
- Semantic search using pgvector cosine similarity
- Natural language search endpoint (POST /api/search/nl) with Claude interpretation
- Single reel detail endpoint (GET /api/reels/:id)

#### Phase 4 — Frontend UI
- App shell with header, auth state, and mobile navigation
- URL submission form with instant feedback
- Processing status indicator with live polling
- Reel card component with thumbnail, title, tags, and date
- Reel grid/feed with pagination and infinite scroll
- Tag filter bar with horizontal scrolling and multi-select
- Keyword search bar with debounced real-time results
- Natural language search mode with AI reasoning display
- Reel detail modal with transcript, tags, and original URL
- Tag page showing all reels for selected tag

#### Phase 5 — Auth & Multi-User
- Login page with Google OAuth integration
- Protected routes with unauthenticated user redirect
- User attribution display (shows who added each reel)
- Shared library (all authenticated users see all reels)

#### Phase 6 — Polish & Deploy
- Loading skeletons for reel cards during fetch
- Error states with retry options for failed reels
- Empty state with first-time user onboarding message
- Vercel deployment configuration
- Docker support for BullMQ worker deployment
- Supabase storage bucket setup for thumbnails
- Comprehensive README with contributor setup guide

### Changed

### Fixed

### Removed

---

## [Unreleased] - 2026-03-18

### Added
- Bulk import endpoint (POST /api/reels/bulk)
- Language filter endpoint (GET /api/reels/languages)
- Filter bar component with language, date range, and status filters
- Collection sidebar and collection sheet for organizing reels
- Rediscover section for random reel surfacing (semantic ranking of unseen reels)
- Reel notes — per-reel personal notes with auto-save (debounced PUT /api/reels/:id/notes)
- Reel export — download reel as Markdown file (title, tags, summary, transcript, notes)
- Reel detail page — dedicated /reels/:id page alongside existing modal view
- Retry endpoint (POST /api/reels/:id/retry) for re-processing failed reels
- Rate limiting utility — Redis-based sliding window rate limiter on API routes
- Backfill script for generating embeddings on existing reels
- HNSW vector index for faster semantic search (migration 0006)
- Full-text search now includes title field (migration 0005)

### Changed
- Search architecture simplified: removed Claude NL decomposition from search flow, AI Search mode now uses the same hybrid search (FTS + semantic embedding + RRF) as keyword search — faster, cheaper, same quality
- Multi-tag filtering now uses AND logic (reel must have ALL selected tags) instead of OR logic (any one tag matched)
- Hybrid search pagination fixed: ranked IDs are now paginated before querying Prisma, so page 2+ returns correct results in rank order
- NL search toggle simplified to a single "AI Search" button instead of a broken dual-button toggle

### Fixed
- Tag filtering was not narrowing results — `some: { name: { in: tags } }` returned reels matching ANY tag, now uses per-tag conditions ANDed together
- Hybrid search pages 2+ returned wrong results — Prisma pagination (`skip/take`) was applied in `createdAt` order before JS re-sort by relevance
- NL search "Keyword" button incorrectly activated AI mode (both buttons called `handleModeChange(true)`)

### Removed
- Claude API call from search flow (was in POST /api/search/nl via `naturalLanguageSearch` → `decompose`)
- AI reasoning panel and search plan display from NL search results UI
