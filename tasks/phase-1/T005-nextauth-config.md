# T005 — NextAuth.js Configuration

## Meta
- **Phase:** 1 — Foundation
- **Agent Type:** backend
- **Depends On:** T001
- **Blocks:** T023, T033
- **Branch:** `feat/T005-nextauth-config`

## Objective
Configure NextAuth.js with Google OAuth provider and Prisma adapter, enabling user authentication across the application.

## Context
ReelSearch requires user authentication so that reels are scoped per user. NextAuth.js (Auth.js) provides a turnkey OAuth flow with session management. The Prisma adapter persists users, accounts, and sessions to PostgreSQL. Google OAuth is the primary sign-in method. The auth configuration must expose both a route handler and server-side session utilities for use in API routes and Server Components.

## Tasks
1. **Create NextAuth config** (`src/lib/auth.ts`)
   - Configure NextAuth with Google OAuth provider
   - Use PrismaAdapter connected to the Prisma singleton
   - Set session strategy (JWT or database)
   - Configure callbacks for session and JWT if needed
   - Export `authOptions` for reuse across the app

2. **Create route handler** (`src/app/api/auth/[...nextauth]/route.ts`)
   - Import authOptions from `src/lib/auth.ts`
   - Export GET and POST handlers via NextAuth

3. **Create auth utilities** (`src/lib/auth-utils.ts`)
   - Export `getServerSession` helper wrapping NextAuth's getServerSession with authOptions
   - Export `requireAuth` helper that throws/redirects if not authenticated
   - Export type definitions for session user

4. **Add environment variable validation** (`src/lib/env.ts`)
   - Add NEXTAUTH_SECRET, NEXTAUTH_URL, GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET to the Zod schema
   - All four must be required strings

## Files to Create/Modify
```
src/lib/auth.ts                           # NextAuth config with Google provider + PrismaAdapter
src/app/api/auth/[...nextauth]/route.ts   # NextAuth API route handler
src/lib/auth-utils.ts                     # getServerSession helper, requireAuth, session types
src/lib/env.ts                            # Add auth-related env vars to validation schema
```

## Acceptance Criteria
- [ ] NextAuth route handler responds at `/api/auth/*` endpoints
- [ ] Google OAuth provider is configured with client ID and secret from env vars
- [ ] Prisma adapter is connected and can persist user records
- [ ] `getServerSession` helper retrieves the current session in Server Components and API routes
- [ ] Environment variables are validated at startup (missing vars cause clear error)
