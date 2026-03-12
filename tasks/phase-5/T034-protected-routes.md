# T034 — Protected Routes Middleware

## Meta
- **Phase:** 5 — Auth & Multi-User
- **Agent Type:** frontend
- **Depends On:** T033
- **Blocks:** T035, T036
- **Branch:** `feat/T034-protected-routes`

## Objective
Implement Next.js middleware that redirects unauthenticated users to /login, protecting all routes except /login and /api/auth/*.

## Context
With authentication in place (T005, T033), the app needs route protection to ensure only signed-in users can access the main functionality. Next.js middleware runs before every request and can check the session token to determine authentication state. Public routes (/login, /api/auth/*) must remain accessible for the OAuth flow to work.

## Tasks
1. **Create middleware** (`src/middleware.ts`)
   - Check for NextAuth session token in request cookies
   - If no token and route is protected, redirect to /login with callbackUrl
   - Public routes (no redirect): `/login`, `/api/auth/*`
   - Configure middleware matcher to exclude static assets (_next/static, _next/image, favicon.ico)
   - Preserve the original URL as callbackUrl so user returns to intended page after login

## Files to Create/Modify
```
src/middleware.ts   # Next.js middleware for route protection
```

## Acceptance Criteria
- [ ] Unauthenticated users are redirected to /login
- [ ] /login is accessible without authentication
- [ ] /api/auth/* routes are accessible without authentication
- [ ] callbackUrl is preserved so user returns to intended page after login
- [ ] Static assets are not affected by middleware
- [ ] Authenticated users can access all routes normally
- [ ] Middleware does not interfere with API routes used by the worker
