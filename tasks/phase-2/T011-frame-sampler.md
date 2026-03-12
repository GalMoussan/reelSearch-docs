# T011 — Frame Sampler

## Meta
- **Phase:** 2 — Ingestion Pipeline
- **Agent Type:** backend
- **Depends On:** T009
- **Blocks:** T012
- **Branch:** `feat/T011-frame-sampler`

## Objective
Extract 5 keyframes from downloaded video as base64 JPEG images.

## Context
Claude Vision requires image inputs to analyze the visual content of a reel. Rather than sending the full video, we extract 5 evenly-spaced keyframes that represent the visual progression of the reel. These frames are encoded as base64 JPEG strings and passed to the Claude analyzer alongside the transcript text. ffmpeg is the standard tool for frame extraction.

## Tasks
1. **Create frame sampler service** (`src/services/frame-sampler.ts`)
   - Export async function that accepts video file path and returns base64 frame array
   - Use ffmpeg via child_process for frame extraction

2. **Extract 5 evenly-spaced frames** (`src/services/frame-sampler.ts`)
   - Probe video duration using ffprobe
   - Calculate 5 evenly-spaced timestamps across the video duration
   - Use ffmpeg to extract a JPEG frame at each timestamp

3. **Convert frames to base64 JPEG strings** (`src/services/frame-sampler.ts`)
   - Read each extracted frame file
   - Convert to base64 string
   - Return array of 5 base64 image strings

4. **Handle short videos** (`src/services/frame-sampler.ts`)
   - Videos shorter than 5 seconds: extract fewer frames (1 per second minimum)
   - Return as many frames as possible without duplicating timestamps
   - Never fail due to short video duration

## Files to Create/Modify
```
src/services/frame-sampler.ts   # ffmpeg frame extraction: 5 keyframes as base64 JPEG
```

## Acceptance Criteria
- [ ] 5 frames extracted from video at evenly-spaced intervals
- [ ] Frames returned as base64 JPEG strings
- [ ] Handles short videos (< 5 seconds) gracefully with fewer frames
- [ ] ffmpeg errors caught and reported with descriptive messages
