# T010 — Whisper Transcription Integration

## Meta
- **Phase:** 2 — Ingestion Pipeline
- **Agent Type:** llm
- **Depends On:** T009
- **Blocks:** T012
- **Branch:** `feat/T010-whisper-integration`

## Objective
Integrate OpenAI Whisper API to transcribe audio and detect language (EN/HE).

## Context
After yt-dlp downloads the reel media, the audio file needs to be transcribed to provide text context for the Claude Vision analysis step. Whisper handles automatic language detection, which is critical for ReelSearch since content may be in English, Hebrew, or a mix of both. The transcript and detected language are passed downstream to the Claude analyzer.

## Tasks
1. **Create transcriber service** (`src/services/transcriber.ts`)
   - Initialize OpenAI client for Whisper API access
   - Export async function that accepts audio file path and returns transcript + language

2. **Read audio file** (`src/services/transcriber.ts`)
   - Read audio from /tmp/reelsearch/{reelId}/audio.mp3
   - Create readable stream for Whisper API upload

3. **Call Whisper API with auto language detection** (`src/services/transcriber.ts`)
   - Use openai.audio.transcriptions.create with model "whisper-1"
   - Enable automatic language detection (do not force a language)
   - Return raw transcript text

4. **Determine language classification** (`src/services/transcriber.ts`)
   - Classify detected language as 'en', 'he', 'mixed', or 'none'
   - Use Whisper's detected language metadata when available
   - Return both transcript text and language code

5. **Handle edge cases** (`src/services/transcriber.ts`)
   - No audio track: return empty transcript with language 'none'
   - Unintelligible speech: return whatever Whisper produces, mark as detected language
   - Mixed languages: detect based on content analysis, return 'mixed'

6. **Integrate into reel-processor pipeline** (`src/workers/reel-processor.ts`)
   - Call transcriber after download step completes
   - Pass transcript and language to subsequent pipeline steps

## Files to Create/Modify
```
src/services/transcriber.ts      # OpenAI Whisper client: transcribe audio, detect language
src/workers/reel-processor.ts    # Modify to call transcriber after download step
```

## Acceptance Criteria
- [ ] Whisper API called with audio file from temp directory
- [ ] Transcript returned as string
- [ ] Language detected correctly as 'en', 'he', 'mixed', or 'none'
- [ ] Graceful handling when no speech detected (empty transcript, language 'none')
