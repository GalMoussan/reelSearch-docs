# T031 — Reel Detail Modal

## Meta
- **Phase:** 4 — Frontend UI
- **Agent Type:** frontend
- **Depends On:** T026, T022
- **Blocks:** —
- **Branch:** `feat/T031-reel-detail-modal`

## Objective
Build a detail modal that opens on reel card click, displaying the full transcript, all tags, summary, original URL link, and contributor info.

## Context
When a user clicks a reel card, they need to see the complete information for that reel. The modal fetches full details from GET /api/reels/[id] (T022) and displays everything in a scrollable dialog. Using shadcn/ui Dialog ensures consistent styling and accessibility (focus trap, Escape to close).

## Tasks
1. **Create reel detail modal component** (`src/components/reel-detail-modal.tsx`)
   - Use shadcn/ui Dialog (DialogContent, DialogHeader, etc.)
   - Fetch full reel data from GET /api/reels/[id] on open
   - Display sections:
     - Thumbnail image (large)
     - Title as dialog header
     - Summary paragraph
     - All tags as badges (clickable to navigate to tag page)
     - Full transcript in scrollable container with monospace/readable font
     - Original Instagram URL as external link (opens in new tab)
     - "Added by" user name and avatar
     - Date added
   - Loading skeleton while data fetches
   - Close button and Escape key to dismiss
   - Scrollable content for long transcripts

## Files to Create/Modify
```
src/components/reel-detail-modal.tsx   # Full reel detail dialog
```

## Acceptance Criteria
- [ ] Modal opens on reel card click
- [ ] Fetches and displays full reel details from API
- [ ] Shows thumbnail, title, summary, tags, transcript, URL, user info
- [ ] Tags are clickable (navigate to /tags/[name])
- [ ] Original URL opens in new tab
- [ ] Transcript is scrollable for long content
- [ ] Loading skeleton shown while fetching
- [ ] Closes on X button, Escape key, and backdrop click
- [ ] Focus trapped within modal while open (accessibility)
