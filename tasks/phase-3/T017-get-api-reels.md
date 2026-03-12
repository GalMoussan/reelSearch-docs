# T017 — GET /api/reels Endpoint

## Meta
- **Phase:** 3 — Search Layer
- **Agent Type:** backend
- **Depends On:** T003
- **Blocks:** T021, T027
- **Branch:** `feat/T017-get-api-reels`

## Objective
Implement a paginated GET /api/reels endpoint that supports tag filtering and keyword search via query parameters.

## Context
The reel data is stored in PostgreSQL via Prisma (set up in T003). Consumers need a flexible listing endpoint that supports pagination, filtering by tags, and keyword search to power the frontend reel grid and search features.

## Tasks
1. **Add GET handler** (`src/app/api/reels/route.ts`)
   - Parse query params: `page` (default 1), `limit` (default 20), `tags` (comma-separated string), `q` (keyword search string)
   - Validate params (page >= 1, limit between 1-100)
   - Build Prisma query with dynamic where clause
   - Filter by tags using relation filter (reels that have ALL specified tags)
   - Filter by keyword using Prisma `contains` on title/summary fields
   - Return paginated response with `{ data: Reel[], meta: { page, limit, total, totalPages } }`
   - Include tags relation in response
   - Sort by `createdAt` descending (newest first)

## Files to Create/Modify
```
src/app/api/reels/route.ts   # Add GET handler alongside existing POST handler
```

## Acceptance Criteria
- [ ] GET /api/reels returns paginated reel list with tags included
- [ ] `page` and `limit` query params control pagination
- [ ] `tags` param filters reels by one or more tags (comma-separated)
- [ ] `q` param filters reels by keyword in title/summary
- [ ] Response includes pagination metadata (page, limit, total, totalPages)
- [ ] Invalid params return 400 with descriptive error
- [ ] Empty results return `{ data: [], meta: { ... } }` (not 404)
