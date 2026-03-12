# T014 — Embedding Generator

## Meta
- **Phase:** 2 — Ingestion Pipeline
- **Agent Type:** backend
- **Depends On:** T012
- **Blocks:** T015, T020
- **Branch:** `feat/T014-embedding-generator`

## Objective
Generate OpenAI embeddings for reel summary text and store as pgvector.

## Context
Semantic search in ReelSearch is powered by pgvector. After Claude produces a summary for each reel, that summary is embedded into a 1536-dimensional vector using OpenAI's text-embedding-3-small model. The vector is stored in the reel's embedding column, enabling cosine similarity search across all reels. Because Prisma does not natively support PostgreSQL vector types, raw SQL queries are used for vector storage and retrieval.

## Tasks
1. **Create embedder service** (`src/services/embedder.ts`)
   - Initialize OpenAI client for embeddings API
   - Export async function that accepts text and reel ID

2. **Generate embedding vector** (`src/services/embedder.ts`)
   - Call OpenAI embeddings API with model "text-embedding-3-small"
   - Input: reel summary text
   - Output: 1536-dimensional float array

3. **Store embedding via raw SQL** (`src/services/embedder.ts`)
   - Use prisma.$executeRaw to store the vector in the reel.embedding column
   - Format the vector as a PostgreSQL vector literal (e.g., '[0.1, 0.2, ...]')
   - Prisma does not support vector types natively, so raw SQL is required

4. **Integrate into reel-processor pipeline** (`src/workers/reel-processor.ts`)
   - Call embedder after analysis step completes
   - Pass the summary text from the analysis result

## Files to Create/Modify
```
src/services/embedder.ts         # OpenAI embeddings client: generate and store vectors
src/workers/reel-processor.ts    # Modify to call embedder after analysis
```

## Acceptance Criteria
- [ ] OpenAI embedding API called with reel summary text
- [ ] 1536-dimensional vector returned from text-embedding-3-small model
- [ ] Vector stored in PostgreSQL reel.embedding column via pgvector
- [ ] Raw SQL (prisma.$executeRaw) used correctly for vector operations
