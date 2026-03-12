# T023 — App Shell & Layout

## Meta
- **Phase:** 4 — Frontend UI
- **Agent Type:** frontend
- **Depends On:** T002, T005
- **Blocks:** T024, T026, T033
- **Branch:** `feat/T023-app-shell`

## Objective
Build the application shell with a responsive header, mobile navigation, session-aware auth state, and provider wrappers for the entire app.

## Context
The app needs a consistent layout shell that wraps all pages. It includes a header with the reelSearch logo, authentication state display (sign in/out button), and mobile-responsive navigation. Providers for NextAuth session and TanStack Query must wrap the app to enable auth and data fetching throughout.

## Tasks
1. **Create header component** (`src/components/layout/header.tsx`)
   - Display reelSearch logo/wordmark
   - Show user avatar + name when signed in
   - Show "Sign In" button when signed out
   - Sign out button triggers NextAuth signOut
   - Responsive: collapses to hamburger on mobile

2. **Create mobile nav** (`src/components/layout/mobile-nav.tsx`)
   - Slide-out drawer or sheet (shadcn/ui Sheet component)
   - Navigation links
   - User info and sign out in mobile menu

3. **Create providers wrapper** (`src/components/providers.tsx`)
   - SessionProvider from next-auth/react
   - QueryClientProvider from TanStack Query
   - Create QueryClient with sensible defaults (staleTime, retry)
   - Wrap children in both providers

4. **Modify root layout** (`src/app/layout.tsx`)
   - Wrap app with Providers component
   - Add Header component
   - Set up main content area with proper spacing

## Files to Create/Modify
```
src/components/layout/header.tsx      # Header with logo, auth, responsive nav
src/components/layout/mobile-nav.tsx  # Mobile slide-out navigation
src/components/providers.tsx          # Session + Query providers
src/app/layout.tsx                    # Modify to include shell components
```

## Acceptance Criteria
- [ ] Header displays logo and auth state (signed in/out)
- [ ] Sign in button navigates to login, sign out triggers signOut
- [ ] Mobile nav opens as drawer/sheet on small screens
- [ ] SessionProvider wraps the app (useSession works everywhere)
- [ ] QueryClientProvider wraps the app (useQuery works everywhere)
- [ ] Layout is responsive and works on mobile and desktop
- [ ] All shadcn/ui components used follow project theming
