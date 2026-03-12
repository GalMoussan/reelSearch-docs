# T013 — Tag Normalizer

## Meta
- **Phase:** 2 — Ingestion Pipeline
- **Agent Type:** backend
- **Depends On:** T012
- **Blocks:** T015
- **Branch:** `feat/T013-tag-normalizer`

## Objective
Normalize tags (lowercase, no spaces) and upsert them to the database with reel relations.

## Context
Tags produced by the Claude analyzer may have inconsistent casing, spaces, or special characters. Before persisting, all tags must be normalized to a canonical form (lowercase, no spaces, no special characters) to ensure consistent search and deduplication. Each tag is upserted (created if new, found if existing) and connected to the reel via the many-to-many relation. The reel's metadata fields (title, summary, transcript, language) are also updated in this step.

## Tasks
1. **Create tag normalizer service** (`src/services/tag-normalizer.ts`)
   - Export async function that accepts analysis result and reel ID
   - Handle the full normalize-upsert-connect flow

2. **Normalize tag strings** (`src/services/tag-normalizer.ts`)
   - Lowercase all tags
   - Remove spaces and special characters (keep alphanumeric and Hebrew characters)
   - Deduplicate tags that normalize to the same string

3. **Upsert tags to database** (`src/services/tag-normalizer.ts`)
   - For each normalized tag, create if not exists or find existing
   - Use Prisma upsert or connectOrCreate for atomic operations

4. **Connect tags to reel** (`src/services/tag-normalizer.ts`)
   - Link all tags to the reel via the many-to-many relation
   - Use Prisma connect to establish relations

5. **Update reel metadata** (`src/services/tag-normalizer.ts`)
   - Update reel with title, summary, transcript, and language from analysis result
   - Perform all updates in a single Prisma transaction where possible

## Files to Create/Modify
```
src/services/tag-normalizer.ts    # Normalize, upsert, and connect tags to reel
src/workers/reel-processor.ts     # Modify to call tag normalizer after analysis
```

## Acceptance Criteria
- [ ] Tags stored as lowercase with no spaces or special characters
- [ ] Duplicate tags handled via upsert (no duplicate tag records)
- [ ] Reel connected to all its tags via many-to-many relation
- [ ] Reel metadata (title, summary, transcript, language) updated in database
