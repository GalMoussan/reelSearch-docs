# T039 — Empty State

## Meta
- **Phase:** 6 — Polish & Deploy
- **Agent Type:** frontend
- **Depends On:** T027
- **Blocks:** —
- **Branch:** `feat/T039-empty-state`

## Objective
Build an onboarding empty state that displays when no reels exist, guiding first-time users on how to use the app.

## Context
First-time users or empty libraries show a blank reel grid, which is confusing. An empty state component explains what the app does and how to get started. It should be friendly, instructional, and encourage the user to submit their first reel URL.

## Tasks
1. **Create empty state component** (`src/components/empty-state.tsx`)
   - Illustration or icon (film reel, search, or similar)
   - Heading: "No reels yet"
   - Description: brief explanation of how to use reelSearch
   - Step-by-step mini guide (1. Paste a reel URL, 2. AI processes it, 3. Search and discover)
   - Call-to-action pointing to the URL submission form
   - Visually centered and appealing

2. **Integrate into reel grid** (`src/components/reel-grid.tsx`)
   - Show empty state when data is loaded but results array is empty
   - Differentiate between "no reels at all" and "no results for current filter"
   - For filtered empty state, show "No reels match your filters" with clear filters button

## Files to Create/Modify
```
src/components/empty-state.tsx   # Onboarding empty state component
src/components/reel-grid.tsx     # Modify to show empty state when no reels
```

## Acceptance Criteria
- [ ] Empty state displays when no reels exist in the library
- [ ] Shows illustration/icon, heading, description, and mini guide
- [ ] Call-to-action guides user to submit their first reel
- [ ] Filtered empty state shows "No reels match your filters" with clear button
- [ ] Visually centered and well-designed
- [ ] Disappears once reels are loaded
