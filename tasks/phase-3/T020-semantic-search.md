# T020 — Semantic Search Endpoint

## Meta
- **Phase:** 3 — Search Layer
- **Agent Type:** backend
- **Depends On:** T014
- **Blocks:** T021
- **Branch:** `feat/T020-semantic-search`

## Objective
Implement a semantic search endpoint that uses pgvector cosine similarity to find reels with similar meaning to a user's natural language query.

## Context
The AI pipeline (T014) generates embeddings for each reel's transcript/summary and stores them via pgvector. This endpoint embeds the user's query text using the same embedding model, then finds the nearest reels by cosine similarity. This enables meaning-based search beyond keyword matching.

## Tasks
1. **Add semantic search endpoint** (`src/app/api/search/semantic/route.ts`)
   - POST handler accepting `{ query: string, limit?: number }`
   - Validate query is non-empty string, limit between 1-50 (default 10)
   - Generate embedding for the query text using the same model as T014
   - Query pgvector using cosine distance operator (`<=>`)
   - Return top N reels with similarity scores
   - Set a minimum similarity threshold (e.g., 0.3) to filter irrelevant results
   - Include tags in response

2. **Extend search service** (`src/services/search.ts`)
   - Add `semanticSearch(query: string, options?: { limit, threshold })` function
   - Encapsulate embedding generation + pgvector query
   - Return `{ data: Array<Reel & { similarity: number }> }`

## Files to Create/Modify
```
src/app/api/search/semantic/route.ts   # New POST handler for semantic search
src/services/search.ts                 # Add semanticSearch function
```

## Acceptance Criteria
- [ ] POST /api/search/semantic accepts a query string and returns similar reels
- [ ] Query text is embedded using the same model as reel embeddings
- [ ] Results are ranked by cosine similarity (highest first)
- [ ] Minimum similarity threshold filters out irrelevant results
- [ ] Each result includes a similarity score
- [ ] Empty query returns 400 error
- [ ] No matching results returns empty array (not error)
