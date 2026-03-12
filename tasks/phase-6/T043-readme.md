# T043 — Comprehensive README

## Meta
- **Phase:** 6 — Polish & Deploy
- **Agent Type:** docs
- **Depends On:** T040, T041, T042
- **Blocks:** —
- **Branch:** `feat/T043-readme`

## Objective
Write a comprehensive README.md with setup guide, prerequisites, environment configuration, database setup, running instructions, and deployment documentation for new contributors.

## Context
The project needs a single-source-of-truth README that enables a new developer to go from zero to running the full stack locally and understand how to deploy. It covers the Next.js web app, BullMQ worker, database setup, and external service configuration.

## Tasks
1. **Rewrite README.md** (`README.md`)
   - **Header**: Project name, one-line description, tech stack badges
   - **Overview**: What reelSearch does (2-3 sentences)
   - **Prerequisites**: Node.js 20+, Docker, Supabase account, Google Cloud project, Anthropic API key, OpenAI API key
   - **Quick Start**: Step-by-step from clone to running
   - **Environment Setup**:
     - Copy `.env.example` to `.env.local`
     - Document every environment variable with description
     - Which are required vs optional
   - **Database Setup**:
     - Supabase project creation
     - Enable pgvector extension
     - Run Prisma migrations
     - Create storage bucket
   - **Running Locally**:
     - `docker-compose up -d` for Redis + Postgres (or use Supabase)
     - `npm run dev` for Next.js
     - `npm run worker` for BullMQ worker
   - **Deployment**:
     - Vercel for web app
     - Railway for worker
     - Environment variables needed per platform
   - **Project Structure**: Brief directory tree with descriptions
   - **Contributing**: Branch naming, commit format, PR process

## Files to Create/Modify
```
README.md   # Complete rewrite with comprehensive setup guide
```

## Acceptance Criteria
- [ ] New developer can set up the project by following README alone
- [ ] All prerequisites listed
- [ ] All environment variables documented with descriptions
- [ ] Database setup instructions are complete
- [ ] Local development instructions cover web app and worker
- [ ] Deployment instructions cover Vercel and Railway
- [ ] Project structure overview included
- [ ] Contributing guidelines included
