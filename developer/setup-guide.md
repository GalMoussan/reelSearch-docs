# Setup Guide

## Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| Node.js | 18+ (20 LTS recommended) | [nodejs.org](https://nodejs.org) or `nvm install 20` |
| pnpm | 9+ | `npm install -g pnpm` |
| PostgreSQL | 16+ | `brew install postgresql@16` (macOS) |
| Redis | 7+ | `brew install redis` (macOS) |
| yt-dlp | latest | `brew install yt-dlp` or `pip install yt-dlp` |
| ffmpeg | latest | `brew install ffmpeg` (required for audio extraction) |

## Clone Repositories

```bash
cd ~/projects/claude/reelSearch
git clone <code-repo-url> reelsearch
git clone <docs-repo-url> reelsearch-docs
```

## Install Dependencies

```bash
cd reelsearch
pnpm install
```

## Environment Variables

Copy the example env file and fill in your values:

```bash
cp .env.example .env.local
```

Required variables in `.env.local`:

```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/reelsearch"
DIRECT_URL="postgresql://user:password@localhost:5432/reelsearch"

# Redis (BullMQ)
REDIS_URL="redis://localhost:6379"

# Auth
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="generate-with-openssl-rand-base64-32"
GOOGLE_CLIENT_ID="your-google-oauth-client-id"
GOOGLE_CLIENT_SECRET="your-google-oauth-client-secret"

# AI APIs
OPENAI_API_KEY="sk-..."
ANTHROPIC_API_KEY="sk-ant-..."

# Supabase Storage
NEXT_PUBLIC_SUPABASE_URL="https://your-project.supabase.co"
SUPABASE_SERVICE_ROLE_KEY="your-service-role-key"
SUPABASE_STORAGE_BUCKET="reels"

# App
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

> **Note:** Prisma reads from `.env`, not `.env.local`. For Prisma commands, copy the file: `cp .env.local .env`

## Database Setup

```bash
# Create the database
createdb reelsearch

# Enable pgvector extension (run in psql)
psql reelsearch -c 'CREATE EXTENSION IF NOT EXISTS vector;'

# Run Prisma migrations
cp .env.local .env
pnpm prisma migrate dev

# (Optional) Seed with sample data
pnpm prisma db seed
```

## Start Services

```bash
# Terminal 1: Start Redis
redis-server

# Terminal 2: Start the Next.js dev server
pnpm dev

# Terminal 3: Start the BullMQ worker
pnpm worker:dev
```

The app will be available at `http://localhost:3000`.

## Dev Commands

| Command | Purpose |
|---------|---------|
| `pnpm dev` | Start Next.js dev server (port 3000) |
| `pnpm worker:dev` | Start BullMQ worker in watch mode |
| `pnpm build` | Production build |
| `pnpm start` | Start production server |
| `pnpm lint` | Run ESLint |
| `pnpm format` | Run Prettier |
| `pnpm typecheck` | Run TypeScript compiler check |
| `pnpm test` | Run Vitest unit tests |
| `pnpm test:e2e` | Run Playwright E2E tests |
| `pnpm prisma studio` | Open Prisma Studio (DB GUI) |
| `pnpm prisma migrate dev` | Create and apply migrations |
| `pnpm prisma generate` | Regenerate Prisma Client |

## Google OAuth Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project or select existing
3. Navigate to APIs & Services > Credentials
4. Create OAuth 2.0 Client ID (Web application)
5. Add authorized redirect URI: `http://localhost:3000/api/auth/callback/google`
6. Copy Client ID and Client Secret to `.env.local`

## Supabase Storage Setup

1. Create a Supabase project at [supabase.com](https://supabase.com)
2. Go to Storage and create a bucket named `reels`
3. Set bucket to public (for video playback) or configure signed URLs
4. Copy the project URL and service role key to `.env.local`

## Verify Installation

```bash
# Check all tools are available
node --version    # Should be 18+
pnpm --version    # Should be 9+
yt-dlp --version  # Should output version
ffmpeg -version   # Should output version
redis-cli ping    # Should return PONG

# Check database connection
pnpm prisma db pull

# Run the test suite
pnpm test
```
