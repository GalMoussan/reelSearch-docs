# T032 — Tag Page

## Meta
- **Phase:** 4 — Frontend UI
- **Agent Type:** frontend
- **Depends On:** T019
- **Blocks:** —
- **Branch:** `feat/T032-tag-page`

## Objective
Build a dedicated tag page at /tags/[name] that displays all reels associated with a specific tag, reusing the reel grid with a pre-applied tag filter.

## Context
Users can navigate to a tag page by clicking a tag badge on a reel card or in the detail modal. This page shows all reels with that specific tag, providing a focused browsing experience. It reuses the existing reel grid component (T027) with the tag filter pre-applied.

## Tasks
1. **Create tag page** (`src/app/tags/[name]/page.tsx`)
   - Dynamic route using Next.js App Router `[name]` param
   - Display tag name as page heading
   - Show reel count for the tag
   - Render ReelGrid with tag filter pre-set to the route param
   - Back navigation to return to main page
   - Handle non-existent tags gracefully (show "No reels found with this tag")
   - SEO: set page title to "reelSearch | #tagname"

## Files to Create/Modify
```
src/app/tags/[name]/page.tsx   # Tag-filtered reel listing page
```

## Acceptance Criteria
- [ ] /tags/[name] route renders correctly
- [ ] Page heading shows the tag name
- [ ] Reel grid displays only reels with the specified tag
- [ ] Reel count for the tag is displayed
- [ ] Back navigation available to return to main page
- [ ] Non-existent tag shows empty state message
- [ ] Page title includes tag name for SEO
- [ ] Infinite scroll works on the filtered grid
