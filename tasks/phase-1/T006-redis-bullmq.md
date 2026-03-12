# T006 — Redis & BullMQ Queue Setup

## Meta
- **Phase:** 1 — Foundation
- **Agent Type:** backend
- **Depends On:** T001
- **Blocks:** T008, T009
- **Branch:** `feat/T006-redis-bullmq`

## Objective
Set up the Redis connection and BullMQ job queue infrastructure with a reel-processing queue and worker skeleton.

## Context
ReelSearch processes reels asynchronously: when a user submits a reel URL, a job is enqueued and processed in the background (transcript extraction, summarization, embedding generation). BullMQ provides reliable job queuing on top of Redis with retry logic, concurrency control, and job lifecycle events. The worker runs as a separate process alongside the Next.js server.

## Tasks
1. **Create Redis connection singleton** (`src/lib/redis.ts`)
   - Use IORedis to create a connection from REDIS_URL env var
   - Export singleton instance with reconnection strategy
   - Handle connection errors gracefully with logging

2. **Create BullMQ Queue** (`src/lib/queue.ts`)
   - Create a `reel-processing` queue using the Redis connection
   - Configure default job options: attempts (3), backoff (exponential), removeOnComplete (100), removeOnFail (50)
   - Export the queue instance and a typed `addReelJob` helper function

3. **Create Worker skeleton** (`src/workers/reel-processor.ts`)
   - Create a BullMQ Worker listening on the `reel-processing` queue
   - Implement a placeholder processor that logs the job data and resolves
   - Add graceful shutdown handling (SIGTERM, SIGINT)
   - Add job lifecycle event listeners (completed, failed, error)

4. **Add worker script to package.json** (`package.json`)
   - Add `"worker": "npx tsx src/workers/reel-processor.ts"` script
   - Add `"worker:dev": "npx tsx watch src/workers/reel-processor.ts"` for development

## Files to Create/Modify
```
src/lib/redis.ts                # IORedis connection singleton
src/lib/queue.ts                # BullMQ Queue for 'reel-processing', addReelJob helper
src/workers/reel-processor.ts   # BullMQ Worker with placeholder processor, graceful shutdown
package.json                    # Worker scripts (worker, worker:dev)
```

## Acceptance Criteria
- [ ] Redis connection establishes successfully when REDIS_URL is valid
- [ ] BullMQ Queue `reel-processing` is created without errors
- [ ] Worker starts without errors and listens for jobs
- [ ] A job can be added via `addReelJob` and is picked up by the worker
- [ ] Worker shuts down gracefully on SIGTERM/SIGINT
- [ ] Default job options include 3 retry attempts with exponential backoff
