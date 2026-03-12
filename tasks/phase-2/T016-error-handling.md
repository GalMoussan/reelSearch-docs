# T016 — Error Handling & Retry Logic

## Meta
- **Phase:** 2 — Ingestion Pipeline
- **Agent Type:** backend
- **Depends On:** T008
- **Blocks:** None
- **Branch:** `feat/T016-error-handling`

## Objective
Implement comprehensive error handling — mark reel FAILED with error message on any step failure.

## Context
The ingestion pipeline has multiple steps that can fail: yt-dlp download, Whisper transcription, frame extraction, Claude analysis, tag normalization, and embedding generation. Any failure at any step must be caught, logged with context, and reflected in the reel's status. Temp files must be cleaned up even on failure to prevent disk leaks. BullMQ retry options provide automatic retry for transient failures before marking a reel as permanently failed.

## Tasks
1. **Wrap pipeline in try/catch** (`src/workers/reel-processor.ts`)
   - Wrap the entire reel-processor pipeline in a try/catch block
   - Catch all errors from any pipeline step

2. **Update reel on failure** (`src/workers/reel-processor.ts`)
   - On failure: set reel.status to FAILED
   - Store error message in reel record for debugging
   - Include the pipeline step that failed in the error message

3. **Add errorMessage field to Reel model** (`prisma/schema.prisma`)
   - Add optional errorMessage String field to Reel model if not already present
   - Run prisma generate after schema change

4. **Clean up temp files on failure** (`src/workers/reel-processor.ts`)
   - Call cleanup service in the catch block to remove temp files
   - Cleanup errors during failure handling should be swallowed (logged but not thrown)

5. **Configure BullMQ retry options** (`src/workers/reel-processor.ts`)
   - Set max 2 retries with exponential backoff
   - Configure backoff delay (e.g., 5 seconds initial, doubling each retry)
   - Only mark as FAILED after all retries exhausted

6. **Log errors with context** (`src/workers/reel-processor.ts`)
   - Log reel ID, pipeline step that failed, and full error message
   - Use structured logging format for easy debugging

## Files to Create/Modify
```
src/workers/reel-processor.ts    # Modify: try/catch wrapper, error status, retry config
prisma/schema.prisma             # Add errorMessage field to Reel model if needed
```

## Acceptance Criteria
- [ ] Failed reels have status FAILED in database
- [ ] Error message stored in reel.errorMessage field
- [ ] Temp files cleaned up even on failure
- [ ] BullMQ retries configured (max 2 retries with exponential backoff)
- [ ] Errors logged with reel ID, failed step, and error details
