# ReelSearch — Task Board

## Task Lifecycle

```
PENDING → IN_PROGRESS → IN_REVIEW → DONE
                ↓
             BLOCKED (waiting on dependency)
```

- **PENDING** — Ready to start (all dependencies met) or waiting for earlier tasks
- **IN_PROGRESS** — Actively being worked on by an assigned agent
- **IN_REVIEW** — Implementation complete, undergoing code review
- **DONE** — Merged and verified
- **BLOCKED** — Cannot proceed until dependency tasks are completed

### Agent Assignment

Each task is assigned to a specialized agent:

| Agent | Scope |
|-------|-------|
| scaffold | Project initialization, config files, environment setup |
| frontend | React components, pages, UI logic, styling |
| backend | API routes, database operations, workers, business logic |
| llm | AI integrations (Whisper, Claude Vision, embeddings) |
| infra | Deployment, CI/CD, cloud service configuration |
| docs | Documentation, README, contributor guides |

---

## Phase 1 — Foundation

| Task | Status | Agent | Depends On | Description |
|------|--------|-------|------------|-------------|
| T001 | PENDING | scaffold | — | Initialize Next.js 15 project with pnpm + TypeScript strict |
| T002 | PENDING | frontend | T001 | Configure Tailwind CSS + shadcn/ui component library |
| T003 | PENDING | backend | T001 | Set up PostgreSQL + Prisma with Reel/Tag/User schema |
| T004 | PENDING | backend | T003 | Add pgvector extension to Postgres migration |
| T005 | PENDING | backend | T001 | Configure NextAuth.js with Google OAuth provider |
| T006 | PENDING | backend | T001 | Set up Redis + BullMQ — define reel-processing queue |
| T007 | PENDING | scaffold | T001 | Create .env.example with all required env var keys |

---

## Phase 2 — Ingestion Pipeline

| Task | Status | Agent | Depends On | Description |
|------|--------|-------|------------|-------------|
| T008 | PENDING | backend | T003, T006 | POST /api/reels — accepts URL, creates PENDING reel, enqueues job |
| T009 | PENDING | backend | T006 | yt-dlp worker — downloads video + audio + thumbnail to /tmp |
| T010 | PENDING | llm | T009 | Whisper integration — transcribe MP3, detect EN vs HE |
| T011 | PENDING | backend | T009 | Frame sampler — extract 5 keyframes as base64 from video |
| T012 | PENDING | llm | T010, T011 | Claude Vision caller — send frames + transcript, receive structured JSON |
| T013 | PENDING | backend | T012 | Tag normalizer — lowercase, deduplicate, upsert tags to DB |
| T014 | PENDING | backend | T012 | Embedding generator — embed summary via OpenAI, store as vector |
| T015 | PENDING | backend | T013, T014 | Cleanup worker — delete temp files after successful processing |
| T016 | PENDING | backend | T008 | Error handling — mark reel FAILED with error message on any step failure |

---

## Phase 3 — Search Layer

| Task | Status | Agent | Depends On | Description |
|------|--------|-------|------------|-------------|
| T017 | PENDING | backend | T003 | GET /api/reels — paginated list with tag filter + keyword search |
| T018 | PENDING | backend | T003 | Full-text search on transcript + summary using PostgreSQL tsvector |
| T019 | PENDING | backend | T003 | Tag cloud endpoint — GET /api/tags with reel count per tag |
| T020 | PENDING | backend | T014 | Semantic search — cosine similarity via pgvector |
| T021 | PENDING | llm | T017, T020 | Natural language search — POST /api/search/nl — Claude interprets query |
| T022 | PENDING | backend | T003 | GET /api/reels/:id — single reel detail with all tags + transcript |

---

## Phase 4 — Frontend UI

| Task | Status | Agent | Depends On | Description |
|------|--------|-------|------------|-------------|
| T023 | PENDING | frontend | T002, T005 | App shell — header with auth state + mobile nav |
| T024 | PENDING | frontend | T023, T008 | URL submission form — paste field + submit button + instant feedback |
| T025 | PENDING | frontend | T024 | Processing status indicator — live polling PENDING → DONE |
| T026 | PENDING | frontend | T023 | Reel card component — thumbnail + title + top 5 tags + date |
| T027 | PENDING | frontend | T026, T017 | Reel grid / feed — paginated, infinite scroll on mobile |
| T028 | PENDING | frontend | T027, T019 | Tag filter bar — horizontal scrollable chips, multi-select |
| T029 | PENDING | frontend | T027, T018 | Keyword search bar — debounced, real-time results |
| T030 | PENDING | frontend | T027, T021 | Natural language search input — separate mode, shows AI reasoning |
| T031 | PENDING | frontend | T026, T022 | Reel detail modal — full transcript + all tags + original URL |
| T032 | PENDING | frontend | T019 | Tag page — click any tag to see all reels with that tag |

---

## Phase 5 — Auth & Multi-User

| Task | Status | Agent | Depends On | Description |
|------|--------|-------|------------|-------------|
| T033 | PENDING | frontend | T023, T005 | Login page — Google OAuth sign-in button |
| T034 | PENDING | frontend | T033 | Protected routes — redirect unauthenticated users to login |
| T035 | PENDING | frontend | T034 | User attribution — show who added each reel |
| T036 | PENDING | backend | T034 | Shared library — all authenticated users see all reels |

---

## Phase 6 — Polish & Deploy

| Task | Status | Agent | Depends On | Description |
|------|--------|-------|------------|-------------|
| T037 | PENDING | frontend | T027 | Loading skeletons for reel cards during fetch |
| T038 | PENDING | frontend | T027 | Error states — failed reels show retry option |
| T039 | PENDING | frontend | T027 | Empty state — first-time user onboarding message |
| T040 | PENDING | infra | T036 | Vercel deployment config — vercel.json + env vars documentation |
| T041 | PENDING | infra | T036, T009 | Railway deployment — Dockerfile for BullMQ worker + Redis |
| T042 | PENDING | infra | T036 | Supabase storage bucket setup for thumbnails |
| T043 | PENDING | docs | T040, T041, T042 | README.md — setup guide for new contributors |

---

## Summary

| Phase | Name | Tasks | Count |
|-------|------|-------|-------|
| 1 | Foundation | T001-T007 | 7 |
| 2 | Ingestion Pipeline | T008-T016 | 9 |
| 3 | Search Layer | T017-T022 | 6 |
| 4 | Frontend UI | T023-T032 | 10 |
| 5 | Auth & Multi-User | T033-T036 | 4 |
| 6 | Polish & Deploy | T037-T043 | 7 |
| **Total** | | **T001-T043** | **43** |
