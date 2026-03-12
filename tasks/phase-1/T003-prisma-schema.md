# T003 — Prisma Schema & Database Setup

## Meta
- **Phase:** 1 — Foundation
- **Agent Type:** backend
- **Depends On:** T001
- **Blocks:** T004, T008, T017, T018, T019, T022
- **Branch:** `feat/T003-prisma-schema`

## Objective
Set up the PostgreSQL connection via Prisma ORM and define the complete data schema including Reel, Tag, and User models with all relations.

## Context
ReelSearch stores Instagram reels with AI-generated metadata. The schema must support: users (via NextAuth), reels with processing status and vector embeddings for semantic search, and a many-to-many tagging system. The embedding field uses pgvector's `vector(1536)` type for OpenAI embedding compatibility. NextAuth requires Account, Session, and VerificationToken models.

## Tasks
1. **Verify prisma/schema.prisma has all models** (`prisma/schema.prisma`)
   - User model with NextAuth fields (id, name, email, emailVerified, image)
   - Account model (NextAuth adapter)
   - Session model (NextAuth adapter)
   - VerificationToken model (NextAuth adapter)
   - Reel model with fields: id, url, platform, caption, transcript, summary, status, embedding, thumbnailUrl, createdAt, updatedAt, userId
   - Tag model with fields: id, name, createdAt

2. **Verify ReelStatus enum** (`prisma/schema.prisma`)
   - Values: PENDING, PROCESSING, DONE, FAILED

3. **Verify Reel embedding field** (`prisma/schema.prisma`)
   - Use `Unsupported("vector(1536)")` type for pgvector compatibility
   - Field should be optional (nullable) since embeddings are generated async

4. **Verify relations** (`prisma/schema.prisma`)
   - Reel ↔ Tag: many-to-many (implicit join table)
   - Reel ↔ User: many-to-one (userId foreign key)
   - User ↔ Account/Session: one-to-many (NextAuth standard)

5. **Create Prisma singleton** (`src/lib/prisma.ts`)
   - Export a singleton PrismaClient instance
   - Handle development hot-reload (attach to globalThis)

6. **Add Prisma scripts to package.json** (`package.json`)
   - `"db:generate": "prisma generate"`
   - `"db:push": "prisma db push"`
   - `"db:migrate": "prisma migrate dev"`
   - `"db:studio": "prisma studio"`

## Files to Create/Modify
```
prisma/schema.prisma   # Full data model: User, Account, Session, VerificationToken, Reel, Tag
src/lib/prisma.ts      # PrismaClient singleton with hot-reload handling
package.json           # Prisma convenience scripts (db:generate, db:push, db:migrate, db:studio)
```

## Acceptance Criteria
- [ ] `prisma generate` succeeds without errors
- [ ] Schema includes all six models: User, Account, Session, VerificationToken, Reel, Tag
- [ ] ReelStatus enum has exactly four values: PENDING, PROCESSING, DONE, FAILED
- [ ] Reel.embedding uses `Unsupported("vector(1536)")` type
- [ ] Many-to-many relation exists between Reel and Tag
- [ ] Many-to-one relation exists between Reel and User
- [ ] Prisma singleton exports correctly from `src/lib/prisma.ts`
