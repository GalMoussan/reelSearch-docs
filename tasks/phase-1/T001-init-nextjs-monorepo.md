# T001 — Init Next.js Monorepo

## Meta
- **Phase:** 1 — Foundation
- **Agent Type:** scaffold
- **Depends On:** —
- **Blocks:** T002, T003, T005, T006, T007
- **Branch:** `feat/T001-init-nextjs-monorepo`

## Objective
Initialize a Next.js 15 project with pnpm and TypeScript strict mode, establishing the foundational project structure all other tasks build upon.

## Context
ReelSearch is a full-stack Next.js 15 application. This task sets up the monorepo root with correct dependency versions (Next.js 15 + React 19), strict TypeScript configuration, and the App Router directory structure. Every subsequent Phase 1 task depends on this scaffold being in place.

## Tasks
1. **Verify/update package.json** (`package.json`)
   - Ensure Next.js 15 and React 19 are specified as dependencies
   - Ensure devDependencies include TypeScript, @types/node, @types/react, @types/react-dom
   - Set `"packageManager": "pnpm"` field if applicable

2. **Ensure tsconfig.json has strict mode and paths** (`tsconfig.json`)
   - Set `"strict": true`
   - Configure path aliases: `"@/*": ["./src/*"]`
   - Include appropriate `lib`, `target`, and `module` settings for Next.js 15

3. **Create src/app directory structure** (`src/app/`)
   - Create `src/app/layout.tsx` with root HTML structure, metadata export
   - Create `src/app/page.tsx` with a minimal landing page component

4. **Run pnpm install and verify build** (terminal)
   - Execute `pnpm install` to generate lockfile
   - Execute `pnpm build` to confirm zero errors

## Files to Create/Modify
```
package.json          # Next.js 15 + React 19 deps, scripts, packageManager
tsconfig.json         # strict: true, path aliases
next.config.mjs       # Next.js 15 config (App Router defaults)
src/app/layout.tsx    # Root layout with html/body, metadata
src/app/page.tsx      # Minimal home page component
```

## Acceptance Criteria
- [ ] `pnpm install` succeeds with no errors
- [ ] `pnpm build` succeeds with no errors
- [ ] TypeScript strict mode is enabled (`"strict": true` in tsconfig.json)
- [ ] `src/app/` directory exists with layout.tsx and page.tsx
- [ ] Path alias `@/*` resolves to `./src/*`
