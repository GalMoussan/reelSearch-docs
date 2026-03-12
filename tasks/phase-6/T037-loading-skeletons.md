# T037 — Loading Skeletons

## Meta
- **Phase:** 6 — Polish & Deploy
- **Agent Type:** frontend
- **Depends On:** T027
- **Blocks:** —
- **Branch:** `feat/T037-loading-skeletons`

## Objective
Build shimmer-animated skeleton cards that display while reel data is loading, preventing layout shift and improving perceived performance.

## Context
When the reel grid first loads or re-fetches data, users see a blank area. Skeleton loading states provide visual continuity and reduce perceived wait time. The skeletons should match the exact dimensions of real reel cards to prevent layout shift when data arrives.

## Tasks
1. **Create reel card skeleton** (`src/components/reel-card-skeleton.tsx`)
   - Match exact dimensions and layout of ReelCard
   - Placeholder areas for: thumbnail, title (2 lines), tags (3 small rectangles), date, user
   - Shimmer animation using CSS gradient animation
   - Use shadcn/ui Skeleton component as base

2. **Integrate skeletons into reel grid** (`src/components/reel-grid.tsx`)
   - Show 6-8 skeleton cards during initial load (`isLoading` state)
   - Show 2-3 skeleton cards at bottom during next page fetch (`isFetchingNextPage`)
   - Smooth transition from skeletons to real content

## Files to Create/Modify
```
src/components/reel-card-skeleton.tsx  # Skeleton loading component
src/components/reel-grid.tsx           # Modify to show skeletons during loading
```

## Acceptance Criteria
- [ ] Skeleton cards match real card dimensions and layout
- [ ] Shimmer animation runs smoothly
- [ ] 6-8 skeletons shown during initial load
- [ ] 2-3 skeletons shown at grid bottom during pagination
- [ ] No layout shift when real cards replace skeletons
- [ ] Skeletons disappear once data loads
