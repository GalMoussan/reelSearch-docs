# T025 — Processing Status Indicator

## Meta
- **Phase:** 4 — Frontend UI
- **Agent Type:** frontend
- **Depends On:** T024
- **Blocks:** —
- **Branch:** `feat/T025-status-indicator`

## Objective
Build a processing status indicator that polls the reel detail endpoint after URL submission and displays animated progress states until processing completes or fails.

## Context
After a user submits a Reel URL, the backend processes it asynchronously through multiple pipeline stages (download, transcribe, summarize, tag, embed). The user needs visual feedback showing the current processing state. Polling GET /api/reels/[id] every 2 seconds provides status updates.

## Tasks
1. **Create status polling hook** (`src/hooks/use-reel-status.ts`)
   - Accept reel ID, start polling GET /api/reels/[id] every 2 seconds
   - Use TanStack Query with `refetchInterval` for polling
   - Stop polling when status is DONE or FAILED
   - Return current status, reel data, and error state

2. **Create status indicator component** (`src/components/processing-status.tsx`)
   - Show animated states for each pipeline stage:
     - PENDING: "Queued..." with spinner
     - DOWNLOADING: "Downloading reel..." with progress animation
     - TRANSCRIBING: "Transcribing audio..." with waveform animation
     - ANALYZING: "AI analyzing content..." with brain/sparkle animation
     - DONE: Success checkmark with "Ready!" message
     - FAILED: Error icon with error message
   - Smooth transitions between states
   - Auto-dismiss after DONE (with delay for user to see success)

## Files to Create/Modify
```
src/hooks/use-reel-status.ts          # Polling hook for reel processing status
src/components/processing-status.tsx  # Animated status indicator component
```

## Acceptance Criteria
- [ ] Polls GET /api/reels/[id] every 2 seconds after submission
- [ ] Displays distinct visual state for each processing stage
- [ ] Animations are smooth and non-jarring
- [ ] Polling stops when status reaches DONE or FAILED
- [ ] DONE state shows success feedback
- [ ] FAILED state shows error message with context
- [ ] Component cleans up polling on unmount
