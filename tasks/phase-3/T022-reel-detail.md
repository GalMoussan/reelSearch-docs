# T022 — Reel Detail Endpoint

## Meta
- **Phase:** 3 — Search Layer
- **Agent Type:** backend
- **Depends On:** T003
- **Blocks:** T031
- **Branch:** `feat/T022-reel-detail`

## Objective
Implement GET /api/reels/[id] endpoint that returns full reel details including all tags, transcript, and complete metadata.

## Context
The reel grid displays summary cards, but when a user clicks a reel they need the full detail view. This endpoint provides the complete data for a single reel including the full transcript, all tags, summary, original URL, processing status, and metadata.

## Tasks
1. **Add GET handler for single reel** (`src/app/api/reels/[id]/route.ts`)
   - Parse and validate the `id` param (must be valid UUID or numeric ID)
   - Query reel by ID with all relations included (tags, user who added it)
   - Return full reel object with `{ data: Reel }`
   - Return 404 with descriptive message if reel not found
   - Include `addedBy` user info (name, image) if available

## Files to Create/Modify
```
src/app/api/reels/[id]/route.ts   # New GET handler for single reel detail
```

## Acceptance Criteria
- [ ] GET /api/reels/[id] returns full reel details
- [ ] Response includes all tags as an array
- [ ] Response includes full transcript text
- [ ] Response includes summary, original URL, and all metadata
- [ ] Response includes addedBy user info (name, image)
- [ ] Invalid ID returns 400 error
- [ ] Non-existent reel returns 404 with message
