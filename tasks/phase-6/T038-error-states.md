# T038 — Error States

## Meta
- **Phase:** 6 — Polish & Deploy
- **Agent Type:** frontend
- **Depends On:** T027
- **Blocks:** —
- **Branch:** `feat/T038-error-states`

## Objective
Build error state UI for failed reels with a red indicator, error message display, and retry button that re-enqueues the processing job.

## Context
Reels can fail during the processing pipeline (download failure, transcription error, AI timeout, etc.). Failed reels should be clearly marked in the UI so users know something went wrong. A retry mechanism allows users to re-trigger processing without re-submitting the URL.

## Tasks
1. **Modify reel card for error state** (`src/components/reel-card.tsx`)
   - When reel status is FAILED, show red border/overlay
   - Display error icon and brief error message
   - Show "Retry" button on failed cards
   - Retry button calls POST /api/reels/[id]/retry

2. **Create retry endpoint** (`src/app/api/reels/[id]/retry/route.ts`)
   - POST handler that re-enqueues the BullMQ processing job
   - Reset reel status to PENDING
   - Clear previous error message
   - Return updated reel object
   - Validate reel exists and is in FAILED state (return 400 otherwise)

## Files to Create/Modify
```
src/components/reel-card.tsx              # Modify to show error state + retry button
src/app/api/reels/[id]/retry/route.ts    # New POST handler for retry
```

## Acceptance Criteria
- [ ] Failed reels show red visual indicator
- [ ] Error message displayed on failed reel cards
- [ ] Retry button visible on failed reels only
- [ ] Retry POST resets status to PENDING and re-enqueues job
- [ ] Retry endpoint returns 400 if reel is not in FAILED state
- [ ] Card updates to show PENDING state after retry
- [ ] Non-existent reel returns 404 on retry
