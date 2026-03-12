# T002 — Tailwind CSS & shadcn/ui Setup

## Meta
- **Phase:** 1 — Foundation
- **Agent Type:** frontend
- **Depends On:** T001
- **Blocks:** T023
- **Branch:** `feat/T002-tailwind-shadcn`

## Objective
Configure Tailwind CSS and install shadcn/ui component library, providing the design system and reusable UI primitives for all frontend work.

## Context
ReelSearch uses Tailwind CSS for utility-first styling and shadcn/ui for accessible, composable UI components. The shadcn/ui setup requires CSS variables for theming (light/dark mode support) and a components.json configuration file. All future UI tasks rely on these components being available.

## Tasks
1. **Verify tailwind.config.ts has shadcn/ui theme config** (`tailwind.config.ts`)
   - Extend theme with shadcn/ui color tokens (background, foreground, primary, secondary, muted, accent, destructive, card, popover, border, input, ring)
   - Configure content paths to include `src/**/*.{ts,tsx}`
   - Add animation and keyframes for shadcn/ui components

2. **Set up globals.css with CSS variables** (`src/app/globals.css`)
   - Define `:root` CSS variables for light theme
   - Define `.dark` CSS variables for dark theme
   - Include Tailwind directives: `@tailwind base`, `@tailwind components`, `@tailwind utilities`

3. **Initialize shadcn/ui components** (`src/components/ui/`)
   - Add core components: button, input, card, dialog, badge, scroll-area
   - Ensure each component is properly exported

4. **Create components.json** (`components.json`)
   - Configure shadcn/ui with correct aliases, style (default or new-york), and TypeScript paths

## Files to Create/Modify
```
tailwind.config.ts         # shadcn/ui theme extension, content paths
postcss.config.js          # PostCSS with tailwindcss and autoprefixer
src/app/globals.css        # CSS variables for light/dark themes, Tailwind directives
src/components/ui/button.tsx      # shadcn/ui Button component
src/components/ui/input.tsx       # shadcn/ui Input component
src/components/ui/card.tsx        # shadcn/ui Card component
src/components/ui/dialog.tsx      # shadcn/ui Dialog component
src/components/ui/badge.tsx       # shadcn/ui Badge component
src/components/ui/scroll-area.tsx # shadcn/ui ScrollArea component
components.json            # shadcn/ui configuration
```

## Acceptance Criteria
- [ ] Tailwind classes render correctly in the browser
- [ ] All six shadcn/ui components are importable from `@/components/ui/*`
- [ ] Dark mode CSS variables are present in globals.css
- [ ] `components.json` exists with valid shadcn/ui configuration
- [ ] `pnpm build` still succeeds after all changes
