# T029 — Keyword Search Bar

## Meta
- **Phase:** 4 — Frontend UI
- **Agent Type:** frontend
- **Depends On:** T027, T018
- **Blocks:** —
- **Branch:** `feat/T029-keyword-search`

## Objective
Build a debounced keyword search bar that filters the reel grid in real-time using the full-text search query parameter.

## Context
Users need to search for reels by keywords found in transcripts and summaries. The search bar sends the query as the `q` parameter to GET /api/reels, which uses the full-text search index (T018) on the backend. Debouncing at 300ms prevents excessive API calls while typing.

## Tasks
1. **Create search bar component** (`src/components/search-bar.tsx`)
   - Text input with search icon (magnifying glass)
   - Placeholder: "Search reels..."
   - Debounce input by 300ms before updating filter state
   - Clear button (X icon) when input has text
   - Lift debounced value to parent via onChange callback
   - Show subtle loading indicator while query is in-flight
   - Accessible: proper label, ARIA attributes

## Files to Create/Modify
```
src/components/search-bar.tsx   # Debounced keyword search input
```

## Acceptance Criteria
- [ ] Input field with search icon and placeholder text
- [ ] Typing debounces at 300ms before triggering search
- [ ] Debounced value passed to reel grid as `q` filter param
- [ ] Reel grid re-fetches and displays filtered results
- [ ] Clear button resets search and shows all reels
- [ ] Loading state visible while search request is pending
- [ ] No unnecessary API calls during rapid typing
- [ ] Accessible with proper ARIA labeling
