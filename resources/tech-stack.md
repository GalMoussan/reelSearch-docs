# Tech Stack

## Core Stack

| Technology | Version | Role | Rationale |
|-----------|---------|------|-----------|
| Next.js | 15 | Full-stack framework | App Router with RSC, API routes, built-in optimizations. Single deployment unit for frontend + backend. |
| React | 19 | UI library | Server Components reduce client bundle. Concurrent features for responsive UI during heavy rendering. |
| TypeScript | 5 | Language | Strict type safety across the full stack. Catches errors at compile time, improves DX with autocomplete. |
| Tailwind CSS | 4 | Styling | Utility-first CSS with zero runtime overhead. Fast iteration, consistent design tokens. |
| shadcn/ui | latest | Component library | Copy-paste components built on Radix primitives. Full control over styling, no dependency lock-in. |

## Database & ORM

| Technology | Version | Role | Rationale |
|-----------|---------|------|-----------|
| PostgreSQL | 16 | Primary database | Mature relational DB with full-text search, JSONB, and pgvector support. Single DB for all data needs. |
| Prisma | latest | ORM | Type-safe database client generated from schema. Migrations, seeding, and studio for visual inspection. |
| pgvector | latest | Vector search | Adds vector similarity search to PostgreSQL. Avoids running a separate vector database. |

## Queue & Background Processing

| Technology | Version | Role | Rationale |
|-----------|---------|------|-----------|
| BullMQ | latest | Job queue | Reliable Redis-backed queue with retries, backoff, concurrency control, and job prioritization. |
| Redis | 7+ | Queue backend | Fast in-memory store for BullMQ. Also usable for caching if needed. |

## AI Services

| Technology | Version | Role | Rationale |
|-----------|---------|------|-----------|
| OpenAI Whisper API | latest | Audio transcription | Best-in-class multilingual transcription. Handles Hebrew natively. API avoids GPU infra. |
| Anthropic Claude API | latest | Vision + tagging | Strong multilingual understanding, reliable structured output. Claude Vision analyzes video frames. |
| OpenAI Embeddings | text-embedding-3-small | Semantic search | Generates embeddings for reel content and search queries. Powers hybrid search via pgvector cosine similarity. |

## Auth

| Technology | Version | Role | Rationale |
|-----------|---------|------|-----------|
| NextAuth.js | 5 (Auth.js) | Authentication | Integrates natively with Next.js. Supports Google OAuth out of the box. Session management built-in. |
| Google OAuth | 2.0 | Identity provider | Most users have Google accounts. Simple setup, trusted provider. |

## Storage

| Technology | Version | Role | Rationale |
|-----------|---------|------|-----------|
| Supabase Storage | latest | Object storage | S3-compatible storage with generous free tier. Public URL support for video playback. |

## Video Processing

| Technology | Version | Role | Rationale |
|-----------|---------|------|-----------|
| yt-dlp | latest | Video download | Standard tool for downloading Instagram Reels. Active maintenance, handles auth/rate limits. |
| ffmpeg | latest | Audio/frame extraction | Industry-standard multimedia tool. Extracts audio for Whisper, key frames for Claude Vision. |

## Data Fetching

| Technology | Version | Role | Rationale |
|-----------|---------|------|-----------|
| TanStack Query | v5 | Client-side data fetching | Declarative data fetching with caching, refetching, and infinite scroll support. Used for reels, tags, collections, and notes queries. |

## Validation

| Technology | Version | Role | Rationale |
|-----------|---------|------|-----------|
| Zod | latest | Schema validation | TypeScript-first validation. Shared schemas between client and server. Infers types from schemas. |

## Testing

| Technology | Version | Role | Rationale |
|-----------|---------|------|-----------|
| Vitest | latest | Unit + integration tests | Fast, Vite-native test runner. Compatible with Jest API. Built-in coverage reporting. |
| Playwright | latest | E2E tests | Cross-browser testing with reliable selectors. Handles async UI well. |
| MSW | latest | API mocking | Mock Service Worker intercepts network requests in tests. No server changes needed for mocking. |

## Dev Tools

| Technology | Version | Role | Rationale |
|-----------|---------|------|-----------|
| pnpm | 9+ | Package manager | Fast, disk-efficient. Strict dependency resolution prevents phantom dependencies. |
| ESLint | latest | Linting | Catches code quality issues. Configured with Next.js and TypeScript rules. |
| Prettier | latest | Formatting | Consistent code formatting. No debates about style. |
| Prisma Studio | latest | DB GUI | Visual database browser for development. Ships with Prisma. |
