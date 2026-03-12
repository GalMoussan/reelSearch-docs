# Test Plan

## Strategy

reelSearch uses a three-tier testing strategy: unit tests for isolated logic, integration tests for API routes and database operations, and E2E tests for critical user flows. The coverage target is 80%+ across the codebase.

## Testing Tools

| Tool | Scope | Purpose |
|------|-------|---------|
| Vitest | Unit + Integration | Fast TypeScript-native test runner. Used for pure functions, hooks, utilities, API route handlers, and database operations. |
| Playwright | E2E | Browser-based testing for full user flows. Tests the app as a real user would interact with it. |
| MSW (Mock Service Worker) | API mocking | Intercepts HTTP requests in tests to mock external APIs (Whisper, Claude, Supabase) without hitting real services. |
| Prisma (test DB) | Database | Tests run against a separate test database with migrations applied. Each test suite gets a clean state via transactions. |

## Coverage Target

- **Overall:** 80%+
- **Critical paths (AI pipeline, search, auth):** 90%+
- **UI components:** 70%+ (focus on interactive components, skip pure layout)

## Unit Tests (Vitest)

Test isolated functions and modules with no external dependencies.

| Area | What to Test |
|------|-------------|
| URL validation | Valid/invalid Instagram Reel URLs, edge cases (query params, shortlinks) |
| Tag parsing | Claude API response parsing, confidence score extraction, deduplication |
| Transcript formatting | Timestamp parsing, language detection, EN/HE transcript merging |
| Search query building | Full-text query construction, vector query construction, hybrid scoring |
| Zod schemas | Input validation for all API endpoints |
| Utility functions | URL normalization, slug generation, pagination math |
| Status state machine | Valid and invalid state transitions for reel processing |

## Integration Tests (Vitest + Prisma)

Test API routes and database operations with a real test database. External APIs (Whisper, Claude) are mocked with MSW.

| Area | What to Test |
|------|-------------|
| POST /api/reels | URL submission, duplicate detection, job enqueueing |
| GET /api/search | Text search, semantic search, tag filter, pagination |
| GET /api/reels/[id] | Reel detail retrieval, 404 handling |
| GET /api/tags | Tag listing, frequency counts |
| Auth middleware | Protected routes reject unauthenticated requests |
| BullMQ worker | Job processing pipeline with mocked external services |
| Database operations | Prisma queries, transactions, pgvector similarity queries |

## E2E Tests (Playwright)

Test critical user flows in a real browser against a running dev server.

| Flow | Steps |
|------|-------|
| Sign in | Load app, click Sign In, complete Google OAuth (mocked), verify session |
| Submit reel | Sign in, paste URL, submit, see processing status, wait for completion |
| Search reels | Sign in, type search query, verify results appear, click a result |
| Browse tags | Sign in, navigate to tags view, click a tag, verify filtered results |
| Reel detail | Sign in, navigate to a processed reel, verify transcript and tags display |
| Error handling | Submit invalid URL, verify error message. Submit deleted reel URL, verify failure state. |

## Test Commands

| Command | Purpose |
|---------|---------|
| `pnpm test` | Run all Vitest tests |
| `pnpm test:watch` | Run Vitest in watch mode |
| `pnpm test:coverage` | Run Vitest with coverage report |
| `pnpm test:e2e` | Run Playwright E2E tests |
| `pnpm test:e2e:ui` | Run Playwright with interactive UI |
| `pnpm test:e2e:headed` | Run Playwright in headed browser |

## Test Database Setup

```bash
# Create test database
createdb reelsearch_test

# Enable pgvector
psql reelsearch_test -c 'CREATE EXTENSION IF NOT EXISTS vector;'

# Apply migrations
DATABASE_URL="postgresql://localhost:5432/reelsearch_test" pnpm prisma migrate deploy
```

Tests use the `DATABASE_URL` from `.env.test` which points to `reelsearch_test`.

## Mocking External Services

All external API calls are mocked in tests:

- **Whisper API** -- MSW handler returns a fixed transcript JSON
- **Claude API** -- MSW handler returns a fixed tag array with confidence scores
- **Supabase Storage** -- MSW handler returns mock public URLs
- **yt-dlp** -- Child process is mocked to return a sample video file path

This ensures tests are fast, deterministic, and do not incur API costs.

## CI Integration

Tests run on every push and PR via GitHub Actions:

1. Install dependencies (`pnpm install`)
2. Set up test database (PostgreSQL service container)
3. Run migrations
4. Run unit + integration tests (`pnpm test:coverage`)
5. Run E2E tests (`pnpm test:e2e`)
6. Upload coverage report
7. Fail the build if coverage drops below 80%
