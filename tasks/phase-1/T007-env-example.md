# T007 — Environment Variables & Validation

## Meta
- **Phase:** 1 — Foundation
- **Agent Type:** scaffold
- **Depends On:** T001
- **Blocks:** None
- **Branch:** `feat/T007-env-example`

## Objective
Create a comprehensive .env.example documenting all required environment variables and a Zod validation schema that catches missing or invalid vars at startup.

## Context
ReelSearch integrates multiple external services (Supabase/PostgreSQL, Redis, Google OAuth, OpenAI, Anthropic). Missing or misconfigured environment variables are a common source of runtime failures. A well-documented .env.example serves as onboarding documentation, and a Zod schema ensures the app fails fast with clear error messages rather than crashing mid-request with cryptic errors.

## Tasks
1. **Verify .env.example has all required variables** (`.env.example`)
   - DATABASE_URL — PostgreSQL connection string (Supabase pooler URL)
   - DIRECT_URL — PostgreSQL direct connection (for Prisma migrations)
   - REDIS_URL — Redis connection string
   - NEXTAUTH_SECRET — Random secret for NextAuth JWT signing
   - NEXTAUTH_URL — App base URL (http://localhost:3000 for dev)
   - GOOGLE_CLIENT_ID — Google OAuth client ID
   - GOOGLE_CLIENT_SECRET — Google OAuth client secret
   - OPENAI_API_KEY — OpenAI API key for embeddings and summarization
   - ANTHROPIC_API_KEY — Anthropic API key for alternative LLM processing
   - SUPABASE_URL — Supabase project URL
   - SUPABASE_SERVICE_ROLE_KEY — Supabase service role key for admin operations

2. **Add descriptive comments** (`.env.example`)
   - For each variable, include a comment explaining what it is and where to obtain it
   - Group variables by service (Database, Auth, AI, Supabase)

3. **Create Zod validation schema** (`src/lib/env.ts`)
   - Define a Zod object schema with all 11 environment variables as required strings
   - Use `z.string().url()` for URL-type variables where appropriate
   - Parse `process.env` against the schema at module load time
   - Export typed env object for type-safe access throughout the app
   - Provide clear error messages listing all missing/invalid variables

## Files to Create/Modify
```
.env.example     # All 11 env vars with comments explaining each
src/lib/env.ts   # Zod schema validating all required env vars, typed export
```

## Acceptance Criteria
- [ ] All 11 environment variables are documented in .env.example
- [ ] Each variable has a comment explaining its purpose and where to obtain it
- [ ] Zod validation schema catches missing variables with clear error messages
- [ ] Importing `src/lib/env.ts` fails fast if any required variable is missing
- [ ] Typed env object provides autocomplete for all variable names
