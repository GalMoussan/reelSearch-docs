# T024 — URL Submission Form

## Meta
- **Phase:** 4 — Frontend UI
- **Agent Type:** frontend
- **Depends On:** T023, T008
- **Blocks:** T025
- **Branch:** `feat/T024-url-submission-form`

## Objective
Build a URL submission form where users paste an Instagram Reel URL, validate it client-side, submit it to POST /api/reels, and receive instant feedback via toast notification.

## Context
The primary user action is submitting an Instagram Reel URL for processing. The form should be prominent on the home page, validate the URL format before submission, and provide immediate feedback. After successful submission, the processing status indicator (T025) takes over to show progress.

## Tasks
1. **Create reel submission form** (`src/components/reel-form.tsx`)
   - Input field with placeholder "Paste Instagram Reel URL..."
   - Client-side URL validation (must match Instagram reel URL pattern)
   - Submit button with loading state
   - POST to /api/reels on submit
   - Show success toast with "Processing started" on 201 response
   - Show error toast with message on failure
   - Clear input after successful submission
   - Disable submit while processing

2. **Add form to home page** (`src/app/page.tsx`)
   - Place reel form prominently at top of page
   - Brief instructional text above form

## Files to Create/Modify
```
src/components/reel-form.tsx   # URL input form with validation and submission
src/app/page.tsx               # Modify to include reel form
```

## Acceptance Criteria
- [ ] Input accepts and validates Instagram Reel URLs
- [ ] Invalid URLs show inline validation error (before submit)
- [ ] Submit sends POST /api/reels with the URL
- [ ] Success shows toast: "Processing started"
- [ ] Error shows toast with error message from API
- [ ] Button shows loading spinner during submission
- [ ] Input clears after successful submission
- [ ] Form is keyboard-accessible (Enter to submit)
