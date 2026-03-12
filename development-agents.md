# Development Agents

## Agent Types

| Agent Type | Specialty | Model | Tasks |
|-----------|-----------|-------|-------|
| scaffold | Project initialization, config files, boilerplate | haiku | T001, T007 |
| frontend | React components, UI, styling, client-side logic | haiku | T002, T023-T032, T033-T035, T037-T039 |
| backend | API routes, services, database, middleware, workers | haiku | T003-T006, T008-T009, T011, T013-T016, T017-T019, T020, T022, T036 |
| llm | AI integrations (Whisper, Claude Vision, embeddings, NL search) | sonnet | T010, T012, T014, T021 |
| infra | Deployment configs, Docker, CI/CD | haiku | T040-T042 |
| docs | Documentation, README, guides | haiku | T043 |

## Batch Execution Plan

### Phase 1 — Foundation (7 tasks)
- **Batch 1.1:** T001 (scaffold) — must complete first, everything depends on it
- **Batch 1.2:** T002 (frontend), T003 (backend), T005 (backend), T006 (backend), T007 (scaffold) — all parallel after T001
- **Batch 1.3:** T004 (backend) — after T003

### Phase 2 — Ingestion Pipeline (9 tasks)
- **Batch 2.1:** T008 (backend), T009 (backend) — parallel after Phase 1
- **Batch 2.2:** T010 (llm), T011 (backend), T016 (backend) — T010 and T011 after T009, T016 after T008
- **Batch 2.3:** T012 (llm) — after T010 and T011
- **Batch 2.4:** T013 (backend), T014 (backend) — parallel after T012
- **Batch 2.5:** T015 (backend) — after T013 and T014

### Phase 3 — Search Layer (6 tasks)
- **Batch 3.1:** T017 (backend), T018 (backend), T019 (backend), T022 (backend) — all parallel after Phase 1
- **Batch 3.2:** T020 (backend) — after T014
- **Batch 3.3:** T021 (llm) — after T017 and T020

### Phase 4 — Frontend UI (10 tasks)
- **Batch 4.1:** T023 (frontend) — after T002 and T005
- **Batch 4.2:** T024 (frontend), T026 (frontend), T032 (frontend) — parallel after T023
- **Batch 4.3:** T025 (frontend), T027 (frontend), T031 (frontend) — after their deps
- **Batch 4.4:** T028 (frontend), T029 (frontend), T030 (frontend) — parallel after T027

### Phase 5 — Auth & Multi-User (4 tasks)
- **Batch 5.1:** T033 (frontend) — after T023 and T005
- **Batch 5.2:** T034 (frontend) — after T033
- **Batch 5.3:** T035 (frontend), T036 (backend) — parallel after T034

### Phase 6 — Polish & Deploy (7 tasks)
- **Batch 6.1:** T037 (frontend), T038 (frontend), T039 (frontend) — parallel after T027
- **Batch 6.2:** T040 (infra), T041 (infra), T042 (infra) — parallel after T036
- **Batch 6.3:** T043 (docs) — after T040, T041, T042

## Coverage Matrix

| Agent Type | Tasks | Phase Coverage |
|-----------|-------|----------------|
| scaffold | T001, T007 | Phase 1 |
| frontend | T002, T023-T032, T033-T035, T037-T039 | Phase 1, 4, 5, 6 |
| backend | T003-T006, T008-T009, T011, T013-T016, T017-T019, T020, T022, T036 | Phase 1, 2, 3, 5 |
| llm | T010, T012, T014, T021 | Phase 2, 3 |
| infra | T040-T042 | Phase 6 |
| docs | T043 | Phase 6 |

## Agent Configuration

All agents use the `haiku` model by default for cost efficiency, except:
- **llm agent** uses `sonnet` for AI integration tasks requiring deeper reasoning about prompt engineering, API integration patterns, and structured output parsing

Each agent has access to the full codebase but should only modify files listed in its task spec's "Files to Create/Modify" section.
