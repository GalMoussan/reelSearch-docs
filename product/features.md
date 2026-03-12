# Features

## Core Features (v1.0)

### 1. URL-Based Reel Ingestion

Users paste an Instagram Reel URL into a simple input field. The system validates the URL, checks for duplicates, and begins the processing pipeline. No login to Instagram required from the user -- the server handles download via yt-dlp.

### 2. Automatic Video Download

The background worker downloads the reel video using yt-dlp, extracts a thumbnail frame, and uploads both to Supabase Storage. Metadata (author handle, caption, duration) is extracted and stored.

### 3. AI Transcription (Multilingual)

Audio is extracted from the video and sent to OpenAI Whisper API. The system produces a timestamped transcript supporting both English and Hebrew. For Hebrew content, an English translation is also generated and stored.

### 4. AI Vision Analysis

Key frames are extracted from the video and sent to Claude Vision along with the transcript. Claude analyzes the visual content -- objects, people, activities, text overlays, settings -- to understand the full context of the reel.

### 5. Semantic Tag Generation

Based on the combined transcript and vision analysis, Claude generates 20-40 semantic tags per reel. Tags span categories: topic, activity, objects, people, mood, language, setting, and domain-specific labels. Each tag includes a confidence score.

### 6. Full-Text Search

Users can search across all saved reels using text queries. The search runs against both tags and transcripts using PostgreSQL full-text search (tsvector/tsquery), returning ranked results.

### 7. Semantic Search

For conceptual or fuzzy queries ("something about morning routines"), the system generates an embedding for the query and uses pgvector cosine similarity to find semantically related reels, even if the exact words don't appear in tags or transcript.

### 8. Tag Browsing

Users can browse all tags in a cloud or list view, see tag frequency counts, and click any tag to filter reels. Tags are the primary discovery mechanism alongside search.

### 9. Reel Detail View

Each reel has a detail page showing: video player, thumbnail, original caption, full transcript (with timestamps), all generated tags, processing metadata, and the author handle.

### 10. Multi-User Access (Google OAuth)

Users sign in with Google. All reels are shared across the user base -- when one user submits a reel, it becomes searchable by everyone. User accounts track who submitted each reel.

## Planned Features

### v1.1 -- Collections

- Users can create named collections (e.g., "Recipes", "Workout Ideas")
- Save reels to one or more collections
- Browse and search within a collection

### v1.2 -- Smart Suggestions

- "Related reels" based on tag and embedding similarity
- Auto-suggest collections based on saved reel patterns
- "You might like" recommendations using collaborative filtering

### v1.3 -- Sharing & Export

- Share a collection via public link
- Export reel metadata (tags, transcript) as CSV or JSON
- Embed reel cards in other apps via iframe

### v1.4 -- Advanced Filters

- Filter by date range, duration, language, author
- Combine multiple tag filters with AND/OR logic
- Save filter presets

### v1.5 -- Bulk Operations

- Submit multiple URLs at once (one per line or CSV upload)
- Bulk add reels to a collection
- Bulk export

### v2.0 -- Other Platforms

- Support TikTok URLs
- Support YouTube Shorts URLs
- Platform-agnostic video analysis pipeline
