# T035 — User Attribution

## Meta
- **Phase:** 5 — Auth & Multi-User
- **Agent Type:** frontend
- **Depends On:** T034
- **Blocks:** —
- **Branch:** `feat/T035-user-attribution`

## Objective
Display the name and avatar of the user who added each reel on both the reel card and detail modal.

## Context
With multi-user support, each reel is associated with the user who submitted it (stored as addedBy in the database). The reel card and detail modal need to show this attribution so users can see who contributed each piece of content. Google profile data (name, avatar image) is available through NextAuth.

## Tasks
1. **Modify reel card** (`src/components/reel-card.tsx`)
   - Add small user avatar (circular, 24px) and name below the date
   - Use Next.js Image component for avatar with fallback initials
   - Handle missing user data gracefully (show "Unknown" or hide)

2. **Modify reel detail modal** (`src/components/reel-detail-modal.tsx`)
   - Add "Added by" section with larger avatar (32px) and full name
   - Display alongside the date added
   - Handle missing user data gracefully

## Files to Create/Modify
```
src/components/reel-card.tsx          # Add user avatar + name
src/components/reel-detail-modal.tsx  # Add "Added by" section
```

## Acceptance Criteria
- [ ] Reel card shows small user avatar and name
- [ ] Detail modal shows "Added by" with avatar and name
- [ ] Avatar uses Google profile image via Next.js Image
- [ ] Fallback displayed when user data is missing
- [ ] Avatar images are properly sized and circular
- [ ] No layout shift when avatar loads
