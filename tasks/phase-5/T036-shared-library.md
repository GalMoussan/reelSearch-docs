# T036 — Shared Library

## Meta
- **Phase:** 5 — Auth & Multi-User
- **Agent Type:** backend
- **Depends On:** T034
- **Blocks:** T040, T041, T042
- **Branch:** `feat/T036-shared-library`

## Objective
Ensure the reel library is shared across all users -- all authenticated users see all reels, and POST /api/reels stores the submitting user's identity.

## Context
reelSearch is a collaborative tool where all users contribute to and browse a shared library of reels. There is no per-user filtering or private collections. When a user submits a reel, their identity (from the NextAuth session) is stored as addedBy. All GET endpoints return all reels regardless of which user is making the request.

## Tasks
1. **Modify POST /api/reels** (`src/app/api/reels/route.ts`)
   - Extract user from NextAuth session via `getServerSession`
   - Store `addedBy` (user ID) when creating the reel record
   - Return 401 if no session (unauthenticated)

2. **Verify GET endpoints return all reels** (`src/app/api/reels/route.ts`)
   - Confirm GET /api/reels does NOT filter by user
   - Confirm GET /api/reels/[id] does NOT restrict by user
   - Add session check (return 401 if unauthenticated) to read endpoints
   - Include addedBy user data (name, image) in response via Prisma include

## Files to Create/Modify
```
src/app/api/reels/route.ts        # Modify POST to store addedBy, add auth checks
src/app/api/reels/[id]/route.ts   # Verify no per-user filtering, add auth check
```

## Acceptance Criteria
- [ ] POST /api/reels stores the session user's ID as addedBy
- [ ] POST /api/reels returns 401 when no session
- [ ] GET /api/reels returns all reels (not filtered by user)
- [ ] GET /api/reels/[id] returns any reel regardless of who added it
- [ ] GET endpoints return 401 when no session
- [ ] addedBy user info (name, image) included in reel responses
