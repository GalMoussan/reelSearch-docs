# T012 — Claude Vision Analyzer

## Meta
- **Phase:** 2 — Ingestion Pipeline
- **Agent Type:** llm
- **Depends On:** T010, T011
- **Blocks:** T013, T014
- **Branch:** `feat/T012-claude-vision-caller`

## Objective
Send keyframes and transcript to Claude Vision API and receive structured JSON with tags, summary, title, and language.

## Context
This is the core intelligence step of the ingestion pipeline. Claude Vision analyzes both the visual content (keyframes) and textual content (transcript) of a reel to produce rich metadata: a descriptive title, a summary, 20-30+ tags covering every dimension of the content, and a language classification. The system prompt is carefully crafted to produce exhaustive, uncensored tagging for maximum searchability.

## Tasks
1. **Create analyzer service** (`src/services/analyzer.ts`)
   - Initialize Anthropic Claude client
   - Export async function that accepts keyframes (base64[]) and transcript (string)
   - Return structured analysis result

2. **Build Claude Vision message** (`src/services/analyzer.ts`)
   - Construct message with keyframe images as base64 image content blocks
   - Include transcript text as a text content block
   - Use the system prompt EXACTLY as specified below

3. **Use the following system prompt VERBATIM** (`src/services/analyzer.ts`)
   ```
   You are an expert visual content analyzer. You will receive:
   - A series of keyframe images from an Instagram Reel
   - The audio transcript (if available)

   Your job is to return a JSON object with exactly this structure:
   {
     "tags": ["tag1", "tag2", ...],
     "summary": "...",
     "title": "...",
     "language": "en" | "he" | "mixed" | "none"
   }

   Tag rules:
   - Cover ALL dimensions: visuals, people, behavior, topic, mood, sensitive content, format, language, setting, and emotion.
   - Do NOT filter or censor. If content is racist, tag it #racist. If it contains nudity, tag it #nsfw. Accuracy over moderation.
   - Use compound words for specificity: drunkman, babycat, streetfight
   - Include Hebrew tags when content is Israeli or Hebrew-language
   - Minimum 20 tags. More is better. Aim for 30+.
   - Return ONLY valid JSON. No preamble, no markdown.
   ```

4. **Parse and validate JSON response** (`src/services/analyzer.ts`)
   - Parse Claude's response as JSON
   - Validate with Zod schema: tags (string[]), summary (string), title (string), language (enum)
   - Throw descriptive error if response does not match expected schema

5. **Handle rate limits and API errors with retries** (`src/services/analyzer.ts`)
   - Retry on rate limit (429) and server errors (5xx) with exponential backoff
   - Maximum 3 retry attempts
   - Throw after all retries exhausted

6. **Integrate into reel-processor pipeline** (`src/workers/reel-processor.ts`)
   - Call analyzer after both transcriber and frame sampler complete
   - Pass keyframes and transcript as inputs

## Files to Create/Modify
```
src/services/analyzer.ts         # Claude Vision client: analyze keyframes + transcript
src/workers/reel-processor.ts    # Modify to call analyzer after transcription and frame sampling
```

## Acceptance Criteria
- [ ] Claude API called with base64 keyframe images and transcript text
- [ ] System prompt matches spec exactly (verbatim, no modifications)
- [ ] JSON response parsed and validated with Zod schema
- [ ] 20+ tags returned per analysis
- [ ] Retries on API errors (max 3 attempts with exponential backoff)
