# T018 — Full-Text Search

## Meta
- **Phase:** 3 — Search Layer
- **Agent Type:** backend
- **Depends On:** T003
- **Blocks:** T029
- **Branch:** `feat/T018-fulltext-search`

## Objective
Implement full-text search on reel transcripts and summaries using PostgreSQL tsvector, supporting both English and Hebrew text.

## Context
Reels contain transcripts (from Whisper) and AI-generated summaries. Users need to search across this content efficiently. PostgreSQL's built-in tsvector/tsquery provides fast full-text search without external dependencies. Hebrew requires the 'simple' dictionary since PostgreSQL lacks a dedicated Hebrew stemmer.

## Tasks
1. **Create Prisma migration for tsvector index** (`prisma/migrations/`)
   - Add a generated tsvector column or create a GIN index using raw SQL
   - Use `to_tsvector('english', coalesce(transcript, '') || ' ' || coalesce(summary, ''))` for English
   - Add a second index with `to_tsvector('simple', ...)` for Hebrew text support
   - Create migration via `prisma migrate dev`

2. **Implement search service** (`src/services/search.ts`)
   - Create `fullTextSearch(query: string, options?: { page, limit })` function
   - Use `to_tsquery` with proper escaping and sanitization of user input
   - Support multi-word queries (AND by default)
   - Rank results using `ts_rank` or `ts_rank_cd`
   - Fall back to 'simple' dictionary when English stemming returns no results (handles Hebrew)
   - Return reels with relevance score

## Files to Create/Modify
```
src/services/search.ts                    # Full-text search service
prisma/migrations/xxx_add_fts_index/      # Migration for tsvector GIN index
```

## Acceptance Criteria
- [ ] GIN index created on transcript + summary columns
- [ ] Full-text search returns relevant reels ranked by relevance
- [ ] English text is properly stemmed (e.g., "running" matches "run")
- [ ] Hebrew text is searchable via simple dictionary fallback
- [ ] Multi-word queries use AND logic by default
- [ ] User input is sanitized to prevent SQL injection
- [ ] Search returns empty array (not error) for no matches
