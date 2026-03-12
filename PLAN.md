# ReelSearch — Master Plan

## Vision

ReelSearch is a multi-user web application where users paste Instagram Reel URLs to build a shared, searchable video knowledge base. The app downloads videos via yt-dlp, runs AI analysis (OpenAI Whisper for transcription + Claude Vision for structured tagging with 20-40 tags across 9 dimensions), and stores everything in a shared PostgreSQL database with pgvector for semantic search. Users can find any reel instantly through keyword search, tag filtering, or natural language queries powered by AI.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 15 + React 19 + Tailwind CSS + shadcn/ui |
| Backend | Next.js API Routes + BullMQ job queue |
| Database | PostgreSQL 16 + Prisma ORM + pgvector |
| Job Worker | BullMQ + Redis |
| Video Download | yt-dlp (Node child_process) |
| Transcription | OpenAI Whisper API |
| AI Analysis | Claude API (claude-sonnet-4-20250514) |
| Semantic Search | pgvector + OpenAI embeddings |
| Auth | NextAuth.js + Google OAuth |
| Storage | Supabase Storage (thumbnails) |

---

## Key Features

1. **URL Ingestion** — Paste any Instagram Reel URL to add it to the shared library
2. **Background Processing via BullMQ** — Jobs run asynchronously so the UI stays responsive
3. **yt-dlp Video Download + Thumbnail** — Reliable extraction of video, audio, and thumbnail assets
4. **Whisper Transcription (EN/HE)** — Automatic speech-to-text with English and Hebrew support
5. **Claude Vision Tagging (20-40 tags, 9 dimensions)** — Structured AI analysis of visual and audio content
6. **PostgreSQL + Prisma + pgvector** — Relational storage with vector similarity for semantic search
7. **Dual Search (keyword+tag + natural language)** — Find reels by traditional filters or conversational queries
8. **Multi-User Auth (NextAuth + Google)** — Google OAuth sign-in with shared library access
9. **Mobile-First Responsive UI** — Touch-friendly design with infinite scroll and swipeable tag chips
10. **Real-Time Status Polling** — Live feedback as reels move through the processing pipeline

---

## Phase Overview

### Phase 1 — Foundation (T001-T007)

Scaffold the Next.js 15 monorepo with TypeScript strict mode, configure Tailwind CSS + shadcn/ui, define the Prisma schema (Reel, Tag, User models), enable pgvector extension, set up NextAuth.js with Google OAuth, initialize Redis + BullMQ with the reel-processing queue, and create the `.env.example` with all required keys.

### Phase 2 — Ingestion Pipeline (T008-T016)

Build the POST endpoint that accepts a Reel URL, creates a PENDING record, and enqueues a BullMQ job. The worker pipeline downloads video via yt-dlp, transcribes audio with Whisper, samples keyframes, sends frames + transcript to Claude Vision for structured tagging, normalizes and persists tags, generates OpenAI embeddings for the summary, cleans up temp files, and handles errors gracefully.

### Phase 3 — Search Layer (T017-T022)

Expose paginated GET endpoints with tag filtering and keyword search, implement PostgreSQL full-text search via tsvector on transcripts and summaries, build a tag cloud endpoint with reel counts, enable semantic search through pgvector cosine similarity, add a natural language search endpoint where Claude interprets the query, and provide a single-reel detail endpoint.

### Phase 4 — Frontend UI (T023-T032)

Create the app shell with auth-aware header and mobile navigation, build the URL submission form with instant feedback, add a processing status indicator with live polling, design the reel card component (thumbnail + title + top 5 tags), assemble the paginated grid with infinite scroll, implement tag filter chips, keyword search bar, natural language search input, reel detail modal, and tag-based browsing page.

### Phase 5 — Auth & Multi-User (T033-T036)

Build the Google OAuth login page, protect routes with authentication middleware, display user attribution on each reel, and ensure the shared library model where all authenticated users see all reels.

### Phase 6 — Polish & Deploy (T037-T043)

Add loading skeletons, error states with retry, and empty-state onboarding. Configure Vercel deployment for the Next.js app, Railway deployment for the BullMQ worker + Redis, Supabase storage bucket for thumbnails, and write a contributor README.
