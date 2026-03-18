# Data Flow

## Flow 1: URL Submission

```
User                    Frontend              API Route           Database          BullMQ
 │                        │                      │                   │                │
 │  Paste reel URL        │                      │                   │                │
 │───────────────────────>│                      │                   │                │
 │                        │  POST /api/reels     │                   │                │
 │                        │─────────────────────>│                   │                │
 │                        │                      │  Validate URL     │                │
 │                        │                      │  format            │                │
 │                        │                      │                   │                │
 │                        │                      │  Check duplicate  │                │
 │                        │                      │──────────────────>│                │
 │                        │                      │  Not found        │                │
 │                        │                      │<──────────────────│                │
 │                        │                      │                   │                │
 │                        │                      │  Create reel      │                │
 │                        │                      │  status=PENDING   │                │
 │                        │                      │──────────────────>│                │
 │                        │                      │  reel.id          │                │
 │                        │                      │<──────────────────│                │
 │                        │                      │                   │                │
 │                        │                      │  Enqueue job      │                │
 │                        │                      │─────────────────────────────────-->│
 │                        │                      │                   │                │
 │                        │  202 Accepted        │                   │                │
 │                        │  { reelId, status }  │                   │                │
 │                        │<─────────────────────│                   │                │
 │  Show "Processing..."  │                      │                   │                │
 │<───────────────────────│                      │                   │                │
```

**Duplicate handling:** If the URL already exists in the database, the API returns the existing reel record with its current status (200 OK) instead of creating a new job.

## Flow 2: Background Processing Pipeline

```
BullMQ Worker          yt-dlp         Supabase       Whisper API     Claude API      Database
     │                   │               │               │               │              │
     │  Download reel    │               │               │               │              │
     │──────────────────>│               │               │               │              │
     │  video + metadata │               │               │               │              │
     │<──────────────────│               │               │               │              │
     │                   │               │               │               │              │
     │  Upload video + thumbnail         │               │               │              │
     │──────────────────────────────────>│               │               │              │
     │  public URLs                      │               │               │              │
     │<──────────────────────────────────│               │               │              │
     │                   │               │               │               │              │
     │  Update reel: status=DOWNLOADED, videoUrl, thumbnailUrl           │              │
     │─────────────────────────────────────────────────────────────────────────────────>│
     │                   │               │               │               │              │
     │  Extract audio    │               │               │               │              │
     │  Send to Whisper  │               │               │               │              │
     │──────────────────────────────────────────────────>│               │              │
     │  transcript (timestamped, multilingual)           │               │              │
     │<──────────────────────────────────────────────────│               │              │
     │                   │               │               │               │              │
     │  Extract key frames from video    │               │               │              │
     │  Send frames + transcript to Claude               │               │              │
     │──────────────────────────────────────────────────────────────────>│              │
     │  { tags[], summary, language }    │               │               │              │
     │<──────────────────────────────────────────────────────────────────│              │
     │                   │               │               │               │              │
     │  Store transcript, tags, embeddings               │               │              │
     │  Update reel: status=PROCESSED    │               │               │              │
     │─────────────────────────────────────────────────────────────────────────────────>│
     │                   │               │               │               │              │
```

### Pipeline Steps in Detail

| Step | Input | Output | Duration |
|------|-------|--------|----------|
| 1. Download | Instagram URL | MP4 video + metadata JSON | 5-15s |
| 2. Upload | MP4 + thumbnail | Supabase public URLs | 2-5s |
| 3. Transcribe | Audio track | Timestamped transcript (EN + HE) | 5-20s |
| 4. Analyze | Key frames + transcript | 20-40 tags + summary | 10-30s |
| 5. Store | All outputs | Database records | <1s |

**Total pipeline time:** 25-70 seconds per reel.

### Error Handling

- Each step has independent retry logic (3 attempts with exponential backoff).
- If yt-dlp fails (e.g., private reel, deleted reel), the reel status is set to `FAILED` with an error message.
- If Whisper or Claude fails, the pipeline retries. After 3 failures, the reel is marked `FAILED` and the user is notified.
- Partial results are preserved: if transcription succeeds but tagging fails, the transcript is saved and only tagging is retried.

### Reel Status State Machine

```
PENDING → DOWNLOADING → DOWNLOADED → TRANSCRIBING → TAGGING → PROCESSED
    │          │              │             │            │
    └──────────┴──────────────┴─────────────┴────────────┴──→ FAILED
```

## Flow 3: Search Query

```
User                Frontend              API Route            Database
 │                    │                      │                    │
 │  Type search       │                      │                    │
 │  "yoga routine"    │                      │                    │
 │───────────────────>│                      │                    │
 │                    │  GET /api/search      │                    │
 │                    │  ?q=yoga+routine      │                    │
 │                    │  &tags=fitness        │                    │
 │                    │─────────────────────>│                    │
 │                    │                      │                    │
 │                    │                      │  Full-text search  │
 │                    │                      │  on transcript +   │
 │                    │                      │  tags              │
 │                    │                      │──────────────────>│
 │                    │                      │                    │
 │                    │                      │  Vector similarity │
 │                    │                      │  on query embedding│
 │                    │                      │──────────────────>│
 │                    │                      │                    │
 │                    │                      │  Merge + rank      │
 │                    │                      │  results           │
 │                    │                      │<──────────────────│
 │                    │                      │                    │
 │                    │  200 OK              │                    │
 │                    │  { reels[], total }  │                    │
 │                    │<─────────────────────│                    │
 │  Display results   │                      │                    │
 │<───────────────────│                      │                    │
```

### Search Modes

| Mode | Mechanism | Use Case |
|------|-----------|----------|
| Text search | PostgreSQL `tsvector` full-text search on title + transcript + summary (English dictionary with 'simple' fallback for Hebrew) | Exact keyword matching |
| Semantic search | pgvector cosine similarity on query embedding (OpenAI text-embedding-3-small, HNSW index) | Conceptual/fuzzy matching |
| Tag filter | AND-match on tag names (reel must have ALL selected tags) | Browsing by category |
| Hybrid | Text + semantic scores combined with RRF (Reciprocal Rank Fusion, K=60) | Default search mode |
| ILIKE fallback | Case-insensitive substring match on title, summary, transcript | Last resort when FTS + semantic return nothing |

All search modes go through a single endpoint: `GET /api/reels?q=&tags=`. There is no separate Claude-based NL decomposition step — the hybrid search (FTS + semantic embedding) handles natural language queries directly.

### Pagination

Results use offset-based pagination (page + limit). Default page size is 20 reels.

- **Without search query:** Ordered by `createdAt DESC`, paginated via Prisma `skip/take`.
- **With search query (hybrid):** Ranked IDs are computed first via RRF, then sliced to the requested page. Only the page's IDs are fetched from Prisma, preserving rank order.

## Flow 4: Bulk Import

```
User                Frontend              API Route           Database          BullMQ
 │                    │                      │                   │                │
 │  Paste multiple    │                      │                   │                │
 │  URLs              │                      │                   │                │
 │───────────────────>│                      │                   │                │
 │                    │  POST /api/reels/bulk│                   │                │
 │                    │  { urls: [...] }     │                   │                │
 │                    │─────────────────────>│                   │                │
 │                    │                      │                   │                │
 │                    │                      │  For each URL:    │                │
 │                    │                      │  Validate format  │                │
 │                    │                      │  Check duplicate  │                │
 │                    │                      │──────────────────>│                │
 │                    │                      │                   │                │
 │                    │                      │  Create reel      │                │
 │                    │                      │  (if new)         │                │
 │                    │                      │──────────────────>│                │
 │                    │                      │                   │                │
 │                    │                      │  Enqueue job      │                │
 │                    │                      │  (if new)         │                │
 │                    │                      │─────────────────────────────────-->│
 │                    │                      │                   │                │
 │                    │  200 OK              │                   │                │
 │                    │  { created, skipped }│                   │                │
 │                    │<─────────────────────│                   │                │
 │  Show summary      │                      │                   │                │
 │<───────────────────│                      │                   │                │
```

**Behavior:** Each URL is validated and deduplicated independently. Already-existing URLs are skipped. New URLs are created as `PENDING` and enqueued for background processing. The response includes counts of created and skipped URLs.

## Flow 5: Collections CRUD

```
User                Frontend              API Route           Database
 │                    │                      │                   │
 │  Create collection │                      │                   │
 │───────────────────>│                      │                   │
 │                    │  POST /api/collections                   │
 │                    │  { name, color }     │                   │
 │                    │─────────────────────>│                   │
 │                    │                      │  Create record    │
 │                    │                      │──────────────────>│
 │                    │  201 { collection }  │                   │
 │                    │<─────────────────────│                   │
 │                    │                      │                   │
 │  Add reel to       │                      │                   │
 │  collection        │                      │                   │
 │───────────────────>│                      │                   │
 │                    │  POST /api/collections/:id/reels         │
 │                    │  { reelId }          │                   │
 │                    │─────────────────────>│                   │
 │                    │                      │  Create join      │
 │                    │                      │  record           │
 │                    │                      │──────────────────>│
 │                    │  200 OK              │                   │
 │                    │<─────────────────────│                   │
 │                    │                      │                   │
 │  Filter by         │                      │                   │
 │  collection        │                      │                   │
 │───────────────────>│                      │                   │
 │                    │  GET /api/reels      │                   │
 │                    │  ?collectionId=xyz   │                   │
 │                    │─────────────────────>│                   │
 │                    │                      │  Filter reels     │
 │                    │                      │  by collection    │
 │                    │                      │──────────────────>│
 │                    │  200 { reels[] }     │                   │
 │                    │<─────────────────────│                   │
 │  Display filtered  │                      │                   │
 │<───────────────────│                      │                   │
```

**Data model:** Collections belong to a user and have a many-to-many relationship with reels. A reel can belong to multiple collections. Filtering by collection is supported as an additional condition on `GET /api/reels`.
