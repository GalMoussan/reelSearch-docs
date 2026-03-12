# T033 — Login Page

## Meta
- **Phase:** 5 — Auth & Multi-User
- **Agent Type:** frontend
- **Depends On:** T023, T005
- **Blocks:** T034
- **Branch:** `feat/T033-login-page`

## Objective
Build a branded login page at /login with Google OAuth sign-in that redirects to the home page after successful authentication.

## Context
Authentication is handled by NextAuth.js (configured in T005) with Google as the OAuth provider. The login page serves as the entry point for unauthenticated users. It should be simple, branded, and guide the user to sign in with Google. After successful sign-in, the user is redirected to the home page.

## Tasks
1. **Create login page** (`src/app/login/page.tsx`)
   - Centered card layout with reelSearch logo/branding
   - Brief tagline explaining the app
   - "Sign in with Google" button using NextAuth `signIn('google')`
   - Google icon on the button for recognition
   - Handle callbackUrl to redirect after sign-in (default: "/")
   - If user is already signed in, redirect to home immediately
   - Minimal, clean design using shadcn/ui Card component

## Files to Create/Modify
```
src/app/login/page.tsx   # Login page with Google OAuth button
```

## Acceptance Criteria
- [ ] /login route renders a branded login page
- [ ] reelSearch logo/wordmark displayed prominently
- [ ] "Sign in with Google" button triggers OAuth flow
- [ ] Successful sign-in redirects to home page (or callbackUrl)
- [ ] Already-authenticated users redirect to home immediately
- [ ] Page is visually clean and centered
- [ ] Works on mobile and desktop
