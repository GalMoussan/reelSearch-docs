# System Overview

## High-Level Architecture

reelSearch follows a 4-layer pipeline architecture. Each layer is decoupled via a job queue (BullMQ), allowing the system to handle slow AI processing without blocking the user interface.

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT (Browser)                         │
│  Next.js 15 App Router + React 19 + shadcn/ui + Tailwind CSS   │
└──────────────────────────────┬──────────────────────────────────┘
                               │ HTTPS
┌──────────────────────────────▼──────────────────────────────────┐
│                     NEXT.JS API ROUTES                          │
│  Auth (NextAuth.js) │ URL Submit │ Search │ Tag Management      │
└───────┬──────────────────┬──────────────────┬───────────────────┘
        │                  │                  │
        ▼                  ▼                  ▼
┌──────────────┐  ┌────────────────┐  ┌──────────────────────────┐
│  NextAuth.js │  │   BullMQ       │  │  PostgreSQL 16           │
│  Google OAuth│  │   Job Queue    │  │  + Prisma ORM            │
│              │  │   (Redis)      │  │  + pgvector              │
└──────────────┘  └───────┬────────┘  └──────────────────────────┘
                          │
        ┌─────────────────▼─────────────────────┐
        │         BACKGROUND WORKERS             │
        │                                        │
        │  ┌─────────┐  ┌────────┐  ┌────────┐  │
        │  │ yt-dlp   │→│Whisper │→│ Claude  │  │
        │  │ Download │  │ API    │  │ Vision  │  │
        │  └─────────┘  └────────┘  └────────┘  │
        └───────────────────┬────────────────────┘
                            │
                   ┌────────▼────────┐
                   │ Supabase Storage│
                   │ (videos/thumbs) │
                   └─────────────────┘
```

## 4-Layer Data Pipeline

### Layer 1: Ingestion

The user pastes an Instagram Reel URL into the web UI. The API route validates the URL format, checks for duplicates in the database, and if new, creates a `reel` record with status `PENDING` and enqueues a download job.

### Layer 2: Download

A BullMQ worker picks up the job and uses `yt-dlp` to download the reel video and extract metadata (caption, duration, author). The video file is uploaded to Supabase Storage. A thumbnail is extracted and also uploaded. The reel record is updated to status `DOWNLOADED`.

### Layer 3: AI Analysis

Two sequential AI steps run:

1. **Transcription** -- The audio is sent to OpenAI Whisper API, producing a timestamped transcript. If the reel contains Hebrew speech, Whisper handles it natively. The transcript is stored in both the original language and English translation.

2. **Vision + Tagging** -- Key frames are extracted from the video and sent to Claude Vision along with the transcript. Claude generates 20-40 semantic tags covering: topic, activity, objects, people, mood, language, setting, and any domain-specific categories. Tags are stored with confidence scores.

The reel record is updated to status `PROCESSED`.

### Layer 4: Storage & Search

All data (metadata, transcript, tags, embeddings) is stored in PostgreSQL. The `pgvector` extension enables semantic similarity search. Users can search by:
- Text query (matched against tags and transcript via full-text search)
- Semantic similarity (query embedding vs. stored tag embeddings)
- Tag filter (exact tag match)
- Combined filters

## Component Responsibilities

| Component | Responsibility |
|-----------|---------------|
| Next.js App Router | SSR pages, API routes, auth middleware |
| React 19 + shadcn/ui | Interactive UI, search interface, reel cards, collections |
| NextAuth.js | Google OAuth login, session management |
| TanStack Query | Client-side data fetching, infinite scroll pagination |
| BullMQ + Redis | Job queue for async video processing pipeline |
| yt-dlp | Instagram Reel video download and metadata extraction |
| OpenAI Whisper API | Audio-to-text transcription (multilingual) |
| Anthropic Claude API | Vision analysis + semantic tag generation (ingestion only — not used in search) |
| OpenAI Embeddings | text-embedding-3-small for reel content + search query embedding |
| PostgreSQL + Prisma | Relational data storage, schema migrations, full-text search (GIN index) |
| pgvector | Vector similarity search with HNSW index for semantic queries |
| Supabase Storage | S3-compatible object storage for thumbnails |

## Tech Rationale

- **Next.js 15 App Router** -- Server components reduce client JS, API routes co-locate backend logic, built-in auth integration.
- **BullMQ over direct processing** -- Video download + AI analysis takes 30-90 seconds per reel. Queue-based processing prevents request timeouts, enables retries, and allows horizontal scaling of workers.
- **PostgreSQL + pgvector over dedicated vector DB** -- Single database for relational data and vector search. Avoids operational complexity of running Pinecone/Weaviate alongside Postgres.
- **yt-dlp over Instagram API** -- Instagram's official API does not support Reel video download. yt-dlp is the standard open-source tool for this.
- **Whisper API over local Whisper** -- API is simpler to deploy, handles Hebrew well, and avoids GPU requirements on the server.
- **Claude Vision over GPT-4V** -- Strong multilingual understanding (Hebrew + English), reliable structured output for tag generation.
