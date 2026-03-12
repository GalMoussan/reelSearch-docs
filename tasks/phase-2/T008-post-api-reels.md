# T008 — POST /api/reels Endpoint

## Meta
- **Phase:** 2 — Ingestion Pipeline
- **Agent Type:** backend
- **Depends On:** T003, T006
- **Blocks:** T016, T024
- **Branch:** `feat/T008-post-api-reels`

## Objective
Create POST /api/reels endpoint that accepts a URL, creates a PENDING reel record, and enqueues a BullMQ job.

## Context
This is the entry point for the ingestion pipeline. Users submit an Instagram reel URL, and the system validates it, checks for duplicates, persists a PENDING record, and enqueues a background processing job. The endpoint must handle idempotency (returning existing reels for duplicate URLs) and validate that URLs match expected Instagram patterns.

## Tasks
1. **Create POST handler** (`src/app/api/reels/route.ts`)
   - Export async POST function following Next.js App Router conventions
   - Parse request body and validate with Zod schema
   - Return 201 with created reel data on success

2. **Validate URL with Zod** (`src/lib/validators.ts`)
   - URL must be a valid instagram.com/reel/ or instagram.com/p/ URL
   - Reject all other URL patterns with descriptive error message
   - Export reusable Zod schema for reel submission

3. **Check for duplicate URLs** (`src/app/api/reels/route.ts`)
   - Query database for existing reel with same URL
   - If found, return existing reel data (200) instead of creating duplicate

4. **Create Reel record with status PENDING** (`src/app/api/reels/route.ts`)
   - Insert new Reel via Prisma with status set to PENDING
   - Associate with authenticated user if available

5. **Enqueue BullMQ job** (`src/app/api/reels/route.ts`)
   - Add job to 'reel-processing' queue with reel ID as payload
   - Use the shared BullMQ queue instance from T006

6. **Return 201 with reel data** (`src/app/api/reels/route.ts`)
   - Return JSON response with created reel object
   - Include reel ID, URL, status, and timestamps

## Files to Create/Modify
```
src/app/api/reels/route.ts   # POST handler: validate, dedupe, create, enqueue
src/lib/validators.ts        # Zod schema for Instagram URL validation
```

## Acceptance Criteria
- [ ] POST /api/reels returns 201 with reel data on valid submission
- [ ] Reel record created with PENDING status in database
- [ ] BullMQ job enqueued to 'reel-processing' queue with reel ID
- [ ] Duplicate URLs return existing reel instead of creating new record
- [ ] Invalid URLs rejected with 400 and descriptive error message
