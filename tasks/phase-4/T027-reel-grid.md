# T027 — Reel Grid / Feed

## Meta
- **Phase:** 4 — Frontend UI
- **Agent Type:** frontend
- **Depends On:** T026, T017
- **Blocks:** T028, T029, T030, T037, T038, T039
- **Branch:** `feat/T027-reel-grid`

## Objective
Build a paginated reel grid with infinite scroll on mobile, powered by TanStack Query fetching from GET /api/reels.

## Context
The reel grid is the main content area of the app, displaying reel cards in a responsive grid layout. It uses TanStack Query's `useInfiniteQuery` for data fetching with automatic pagination. On mobile, infinite scroll loads more reels as the user scrolls down. On desktop, traditional pagination or infinite scroll can be used.

## Tasks
1. **Create reels data hook** (`src/hooks/use-reels.ts`)
   - Use TanStack Query `useInfiniteQuery` to fetch from GET /api/reels
   - Accept filter params: tags, keyword query (q)
   - Handle pagination via `getNextPageParam` using API's pagination meta
   - Expose `fetchNextPage`, `hasNextPage`, `isFetchingNextPage`
   - Flatten pages into single reel array for consumption

2. **Create reel grid component** (`src/components/reel-grid.tsx`)
   - Responsive CSS Grid: 1 column mobile, 2 tablet, 3-4 desktop
   - Render ReelCard for each reel
   - Infinite scroll: IntersectionObserver on sentinel element at bottom
   - Show loading indicator when fetching next page
   - Handle empty state (delegate to empty state component, T039)

3. **Integrate grid into home page** (`src/app/page.tsx`)
   - Add ReelGrid below the submission form
   - Pass filter state down (will be connected to search/filter components later)

## Files to Create/Modify
```
src/hooks/use-reels.ts       # TanStack Query hook for paginated reel fetching
src/components/reel-grid.tsx  # Responsive grid with infinite scroll
src/app/page.tsx              # Modify to include reel grid
```

## Acceptance Criteria
- [ ] Grid displays reel cards in responsive columns (1/2/3-4 based on viewport)
- [ ] Data fetched from GET /api/reels via TanStack Query
- [ ] Infinite scroll loads next page when scrolling near bottom
- [ ] Loading indicator shown while fetching next page
- [ ] Filter params (tags, q) are passed to the API query
- [ ] Grid re-fetches when filter params change
- [ ] Empty state handled gracefully (placeholder for T039)
- [ ] No layout shift when new pages load
