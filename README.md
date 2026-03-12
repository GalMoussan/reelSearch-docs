# reelSearch

**Save, tag, and search Instagram Reels using AI.**

reelSearch is a multi-user web app where users paste an Instagram Reel URL and the system automatically downloads the video, generates a full transcript (English + Hebrew), and produces 20-40 semantic tags using AI vision and language models. All data is stored in a shared PostgreSQL database with vector search, enabling fast semantic discovery across all saved reels.

## Vision

Instagram Reels contain rich, searchable knowledge -- cooking techniques, fitness routines, product reviews, tutorials -- but Instagram's own search is limited to hashtags and captions. reelSearch unlocks the actual content of every reel by combining speech transcription (Whisper) with visual understanding (Claude Vision) to generate dense, meaningful tags and full transcripts that make any reel findable.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 15, React 19, TypeScript 5, Tailwind CSS, shadcn/ui |
| Backend | Next.js API Routes, BullMQ + Redis |
| Database | PostgreSQL 16, Prisma ORM, pgvector |
| AI | OpenAI Whisper API (transcription), Anthropic Claude API (vision + tagging) |
| Auth | NextAuth.js + Google OAuth |
| Storage | Supabase Storage (video files + thumbnails) |
| Video Download | yt-dlp |

## Repositories

| Repo | Path | Purpose |
|------|------|---------|
| `reelsearch` | `../reelsearch/` | Application code |
| `reelsearch-docs` | `./` (this repo) | Documentation (GitBook-compatible) |

## Documentation

See [SUMMARY.md](SUMMARY.md) for the full table of contents.

### Quick Links

- [System Architecture](architecture/system-overview.md)
- [Data Flow](architecture/data-flow.md)
- [Setup Guide](developer/setup-guide.md)
- [Coding Standards](developer/coding-standards.md)
- [Features](product/features.md)
- [Roadmap](product/roadmap.md)
- [Tech Stack](resources/tech-stack.md)
- [Test Plan](testing/test-plan.md)
