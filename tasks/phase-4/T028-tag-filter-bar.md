# T028 — Tag Filter Bar

## Meta
- **Phase:** 4 — Frontend UI
- **Agent Type:** frontend
- **Depends On:** T027, T019
- **Blocks:** —
- **Branch:** `feat/T028-tag-filter-bar`

## Objective
Build a horizontally scrollable tag filter bar with multi-select chips that filter the reel grid by selected tags.

## Context
Users need to filter reels by tags to narrow down content. The tag filter bar sits above the reel grid and displays available tags fetched from GET /api/tags. Multiple tags can be selected simultaneously. Selected tags are passed as filter params to the reel grid, which re-fetches with the tag filter applied.

## Tasks
1. **Create tags data hook** (`src/hooks/use-tags.ts`)
   - Fetch from GET /api/tags using TanStack Query `useQuery`
   - Return tag list with counts
   - Set appropriate staleTime (tags change infrequently)

2. **Create tag filter bar component** (`src/components/tag-filter-bar.tsx`)
   - Horizontal scrollable container (overflow-x-auto, hide scrollbar)
   - Each tag rendered as a chip/badge (shadcn/ui Toggle or custom)
   - Multi-select: clicking toggles tag selection
   - Selected tags visually distinguished (filled vs outlined)
   - Show reel count on each chip
   - "Clear all" button when any tags are selected
   - Lift selected tags state up to parent (controlled component)
   - Smooth horizontal scroll with optional drag-to-scroll on mobile

## Files to Create/Modify
```
src/hooks/use-tags.ts              # TanStack Query hook for tags
src/components/tag-filter-bar.tsx  # Scrollable multi-select tag chips
```

## Acceptance Criteria
- [ ] Displays all tags from GET /api/tags as chips
- [ ] Chips show tag name and reel count
- [ ] Multiple tags can be selected/deselected
- [ ] Selected tags are visually distinct from unselected
- [ ] Selected tags filter the reel grid
- [ ] "Clear all" button resets selection
- [ ] Horizontally scrollable on overflow
- [ ] Works well on mobile (touch scroll)
