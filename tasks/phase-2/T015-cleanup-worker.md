# T015 — Cleanup Worker

## Meta
- **Phase:** 2 — Ingestion Pipeline
- **Agent Type:** backend
- **Depends On:** T013, T014
- **Blocks:** None
- **Branch:** `feat/T015-cleanup-worker`

## Objective
Delete temporary files from /tmp after successful processing and mark reel as DONE.

## Context
Throughout the ingestion pipeline, media files (video, audio, thumbnail, frames) are stored in /tmp/reelsearch/{reelId}/. After all processing steps complete successfully (download, transcription, frame sampling, analysis, tag normalization, embedding), these temporary files must be cleaned up to prevent disk space exhaustion. The reel status is updated to DONE to indicate successful completion of the entire pipeline.

## Tasks
1. **Create cleanup service** (`src/services/cleanup.ts`)
   - Export async function that accepts reel ID
   - Handle directory deletion and status update

2. **Delete temp directory** (`src/services/cleanup.ts`)
   - Remove /tmp/reelsearch/{reelId}/ directory recursively
   - Use fs.rm with recursive and force options
   - Do not throw if directory does not exist

3. **Update reel status to DONE** (`src/services/cleanup.ts`)
   - Set reel.status to DONE via Prisma update
   - Record completion timestamp

4. **Log completion with timing info** (`src/services/cleanup.ts`)
   - Log total processing duration (from PENDING to DONE)
   - Include reel ID and URL in log output

5. **Integrate as final pipeline step** (`src/workers/reel-processor.ts`)
   - Call cleanup as the last step in the reel-processor pipeline
   - Only call after all other steps complete successfully

## Files to Create/Modify
```
src/services/cleanup.ts          # Delete temp files and mark reel DONE
src/workers/reel-processor.ts    # Modify to call cleanup as final pipeline step
```

## Acceptance Criteria
- [ ] Temp files deleted from /tmp/reelsearch/{reelId}/ after processing
- [ ] Reel status updated to DONE in database
- [ ] No orphaned temp files left after successful processing
- [ ] Errors during cleanup do not fail the reel (cleanup failures are non-fatal)
