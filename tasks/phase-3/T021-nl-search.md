# T021 — Natural Language Search

## Meta
- **Phase:** 3 — Search Layer
- **Agent Type:** llm
- **Depends On:** T017, T020
- **Blocks:** T030
- **Branch:** `feat/T021-nl-search`

## Objective
Implement a natural language search endpoint where Claude interprets the user's intent and orchestrates keyword, tag, and semantic search to return the best results with reasoning.

## Context
Users want to search using natural language like "that reel about negotiation tips from the guy with glasses" or "cooking videos from last week." Claude analyzes the query to determine which search strategies to use (keyword, tag filter, semantic, or a combination), executes them, and returns a merged, ranked result set with an explanation of its reasoning.

## Tasks
1. **Create NL search service** (`src/services/nl-search.ts`)
   - Accept a natural language query string
   - Send query to Claude API with a system prompt that instructs it to decompose the query into:
     - Keywords for full-text search
     - Tag names for tag filtering
     - Semantic query for meaning-based search
   - Use structured output (tool_use or JSON mode) to get a search plan
   - Execute the search plan by calling the appropriate services (fullTextSearch, semanticSearch, tag filter via Prisma)
   - Merge and deduplicate results, re-rank based on Claude's priority hints
   - Return results with Claude's reasoning explanation

2. **Add NL search endpoint** (`src/app/api/search/nl/route.ts`)
   - POST handler accepting `{ query: string }`
   - Validate query is non-empty
   - Call NL search service
   - Return `{ data: Reel[], reasoning: string, searchPlan: object }`
   - Handle Claude API errors gracefully (fall back to keyword search)

## Files to Create/Modify
```
src/app/api/search/nl/route.ts    # POST handler for natural language search
src/services/nl-search.ts         # NL search orchestration service
```

## Acceptance Criteria
- [ ] POST /api/search/nl accepts natural language queries
- [ ] Claude decomposes query into keyword, tag, and semantic search components
- [ ] Multiple search strategies are executed and results merged
- [ ] Response includes reasoning explaining how results were found
- [ ] Duplicate reels across search strategies are deduplicated
- [ ] Falls back to keyword search if Claude API is unavailable
- [ ] Empty query returns 400 error
