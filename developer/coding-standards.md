# Coding Standards

## TypeScript Configuration

- Strict mode enabled (`"strict": true` in tsconfig.json)
- No `any` types unless explicitly justified with a comment
- Use `unknown` instead of `any` for untyped external data
- Prefer `interface` for object shapes, `type` for unions and intersections
- Use `as const` for literal types and enums

## File Naming

| Type | Convention | Example |
|------|-----------|---------|
| Components | PascalCase | `ReelCard.tsx` |
| Pages/routes | kebab-case (Next.js convention) | `app/reels/[id]/page.tsx` |
| Utilities | camelCase | `parseReelUrl.ts` |
| Types | camelCase with `.types` suffix | `reel.types.ts` |
| Constants | camelCase with `.constants` suffix | `tags.constants.ts` |
| Server actions | camelCase with `.actions` suffix | `reel.actions.ts` |
| API routes | Next.js convention | `app/api/reels/route.ts` |
| Tests | mirror source with `.test` suffix | `parseReelUrl.test.ts` |
| Workers | camelCase with `.worker` suffix | `reelProcessor.worker.ts` |

## File Organization

- **Target: 200-400 lines per file**, hard max 800 lines
- One component per file
- Co-locate tests next to source files (`__tests__/` or `.test.ts` alongside)
- Group by feature/domain, not by type:

```
src/
  features/
    reels/
      components/
        ReelCard.tsx
        ReelGrid.tsx
      hooks/
        useReelSearch.ts
      actions/
        submitReel.actions.ts
      reel.types.ts
    search/
      components/
        SearchBar.tsx
        SearchResults.tsx
      hooks/
        useSearch.ts
    tags/
      components/
        TagChip.tsx
        TagCloud.tsx
  lib/
    db/
      prisma.ts
    ai/
      whisper.ts
      claude.ts
    storage/
      supabase.ts
    queue/
      bullmq.ts
```

## Code Style

### Immutability

Always create new objects instead of mutating:

```typescript
// WRONG
reel.status = "PROCESSED";
tags.push(newTag);

// CORRECT
const updatedReel = { ...reel, status: "PROCESSED" as const };
const updatedTags = [...tags, newTag];
```

### Functions

- Keep functions under 50 lines
- Use early returns to avoid deep nesting (max 4 levels)
- Prefer named functions over anonymous for better stack traces
- Use `async/await` over `.then()` chains

### Error Handling

- Handle errors explicitly at every level
- Use typed error responses from API routes
- Never silently swallow errors
- Log detailed context server-side, return user-friendly messages client-side

```typescript
// API route error pattern
try {
  const result = await processReel(reelId);
  return NextResponse.json({ data: result });
} catch (error) {
  console.error("Failed to process reel", { reelId, error });
  return NextResponse.json(
    { error: "Failed to process reel. Please try again." },
    { status: 500 }
  );
}
```

### Input Validation

- Validate all user input at API boundaries using Zod schemas
- Validate URL format before enqueuing download jobs
- Never trust external data (API responses, user input)

```typescript
import { z } from "zod";

const submitReelSchema = z.object({
  url: z.string().url().regex(/instagram\.com\/reel\//),
});
```

## Import Conventions

Use path aliases configured in `tsconfig.json`:

```typescript
// CORRECT - path alias
import { ReelCard } from "@/features/reels/components/ReelCard";
import { prisma } from "@/lib/db/prisma";

// WRONG - relative paths across features
import { ReelCard } from "../../../reels/components/ReelCard";
```

Import order (enforced by ESLint):
1. React / Next.js
2. Third-party libraries
3. Internal aliases (`@/`)
4. Relative imports (same feature only)
5. Type imports (`import type`)

## Component Conventions

- Use Server Components by default (Next.js App Router)
- Add `"use client"` only when the component needs interactivity or browser APIs
- Prefer `server actions` over API routes for form mutations
- Use `Suspense` boundaries with skeleton fallbacks for async data

## Constants

- No hardcoded strings or magic numbers in business logic
- Define constants in dedicated `.constants.ts` files
- Use environment variables for configuration (validated at startup with Zod)

## Database

- All queries go through Prisma Client (no raw SQL unless for pgvector operations)
- Use Prisma transactions for multi-step mutations
- Always select only needed fields (`select` or `include`) -- avoid fetching entire rows
