# T030 — Natural Language Search UI

## Meta
- **Phase:** 4 — Frontend UI
- **Agent Type:** frontend
- **Depends On:** T027, T021
- **Blocks:** —
- **Branch:** `feat/T030-nl-search`

## Objective
Build a natural language search input with a mode toggle that sends queries to the NL search endpoint and displays AI reasoning alongside results.

## Context
The NL search endpoint (T021) accepts natural language queries and returns results with AI reasoning. The frontend needs a distinct search mode where users can ask questions like "reels about productivity tips" and see both the matching reels and an explanation of how they were found. This is a separate mode from keyword search to set user expectations about the AI-powered experience.

## Tasks
1. **Create NL search component** (`src/components/nl-search.tsx`)
   - Search input with distinct styling to differentiate from keyword search
   - Mode toggle: switch between keyword search and NL search
   - Submit sends POST /api/search/nl
   - Show loading state with "AI is thinking..." message
   - Display AI reasoning in a collapsible panel above results
   - Show search plan details (what strategies were used)
   - Results render using the same reel card components
   - Handle errors gracefully (show fallback message)

## Files to Create/Modify
```
src/components/nl-search.tsx   # Natural language search with AI reasoning display
```

## Acceptance Criteria
- [ ] Toggle switches between keyword and NL search modes
- [ ] NL search input sends POST to /api/search/nl
- [ ] Loading state shows "AI is thinking..." with animation
- [ ] AI reasoning displayed in collapsible panel
- [ ] Search results displayed using reel card components
- [ ] Search plan details visible (keywords, tags, semantic query used)
- [ ] Errors show user-friendly fallback message
- [ ] Mode toggle state persists during session
