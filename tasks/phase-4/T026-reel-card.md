# T026 — Reel Card Component

## Meta
- **Phase:** 4 — Frontend UI
- **Agent Type:** frontend
- **Depends On:** T023
- **Blocks:** T027, T031
- **Branch:** `feat/T026-reel-card`

## Objective
Build a reusable reel card component that displays a thumbnail, title, top tags, date added, and contributor name, with click-to-open detail functionality.

## Context
The reel card is the primary content unit displayed in the reel grid. It must be visually appealing, information-dense but not cluttered, and mobile-first. Cards are clickable to open the detail modal (T031). The design should work well in both grid and list layouts.

## Tasks
1. **Create reel card component** (`src/components/reel-card.tsx`)
   - Thumbnail image (with fallback placeholder if no thumbnail)
   - Title text (truncated to 2 lines with ellipsis)
   - Top 5 tags displayed as small badges (shadcn/ui Badge)
   - Date added (relative format: "2 days ago")
   - "Added by" user name
   - Clickable: entire card triggers onClick handler
   - Hover state with subtle elevation/shadow change
   - Mobile-first responsive design
   - Accessible: proper ARIA roles, keyboard focusable

## Files to Create/Modify
```
src/components/reel-card.tsx   # Reel card display component
```

## Acceptance Criteria
- [ ] Card displays thumbnail, title, tags, date, and user name
- [ ] Thumbnail has fallback for missing images
- [ ] Title truncates gracefully at 2 lines
- [ ] Shows up to 5 tags as badges, with "+N more" if more exist
- [ ] Date displays in relative format
- [ ] Card is clickable with hover visual feedback
- [ ] Mobile-first: looks good on small screens
- [ ] Keyboard accessible (focusable, Enter/Space triggers click)
