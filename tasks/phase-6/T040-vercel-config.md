# T040 — Vercel Deployment Config

## Meta
- **Phase:** 6 — Polish & Deploy
- **Agent Type:** infra
- **Depends On:** T036
- **Blocks:** T043
- **Branch:** `feat/T040-vercel-config`

## Objective
Configure Vercel deployment with build settings, environment variable documentation, and Next.js framework preset.

## Context
The Next.js web app deploys to Vercel for the frontend and API routes. Vercel needs configuration for the build process, environment variables, and any custom settings. The BullMQ worker runs separately on Railway (T041), so Vercel only handles the web tier.

## Tasks
1. **Create Vercel config** (`vercel.json`)
   - Set framework preset to "nextjs"
   - Configure build command and output directory if non-default
   - Set function regions (e.g., iad1 for US East, close to Supabase)
   - Configure max duration for API routes that call external services (Claude, embedding)
   - Add headers for security (X-Frame-Options, etc.)

2. **Document environment variables** (docs update)
   - List all required env vars for Vercel deployment:
     - DATABASE_URL (Supabase connection pooler)
     - DIRECT_URL (Supabase direct connection)
     - NEXTAUTH_SECRET
     - NEXTAUTH_URL
     - GOOGLE_CLIENT_ID / GOOGLE_CLIENT_SECRET
     - ANTHROPIC_API_KEY
     - OPENAI_API_KEY (for embeddings)
     - REDIS_URL
     - SUPABASE_URL / SUPABASE_ANON_KEY
   - Note which are required vs optional

## Files to Create/Modify
```
vercel.json   # Vercel deployment configuration
```

## Acceptance Criteria
- [ ] vercel.json created with Next.js framework preset
- [ ] Function regions configured appropriately
- [ ] API route max duration set for long-running AI calls
- [ ] Security headers configured
- [ ] All required environment variables documented
- [ ] Deployment works with `vercel deploy`
