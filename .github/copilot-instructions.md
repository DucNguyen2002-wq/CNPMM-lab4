# Copilot Instructions

## Project

Next.js 16 portfolio/lab project — part of the CNPMM course (CTK44). UI content is in Vietnamese.

> ⚠️ **Next.js 16 has breaking changes** from previous versions. APIs, conventions, and file structure may differ from training data. Read `node_modules/next/dist/docs/` before writing code. Heed deprecation notices.

## Commands

```bash
npm run dev       # Start dev server at http://localhost:3000
npm run build     # Production build
npm run lint      # ESLint (eslint.config.mjs)
```

There is no test suite.

## Architecture

- **App Router** (`app/`) — all pages use the Next.js App Router with React Server Components by default.
- **Server Actions** live in `actions.ts` files co-located next to the page that uses them (e.g., `app/guestbook/actions.ts`). Mark with `"use server"` at the top.
- **Route Handlers** go in `app/api/<resource>/route.ts` and `app/api/<resource>/[id]/route.ts`.
- **In-memory data** — all data is stored in plain TypeScript arrays exported from `data/` (e.g., `data/guestbook.ts`). There is no database.
- **Types** are defined in `types/` (e.g., `types/post.ts`) and imported with `@/types/`.
- **UI components** (`components/`) are split into page-level components (root) and primitive components (`components/ui/`) from shadcn.

## Key Conventions

### `proxy.ts` replaces `middleware.ts` (Next.js 16 breaking change)
`middleware.ts` is deprecated in Next.js 16. Use `src/proxy.ts` with a `proxy` named export:

```ts
// src/proxy.ts
export async function proxy(request: NextRequest) { ... }
export const config = { matcher: [...] }
```

### Path aliases
All imports use `@/` as the root alias (maps to the project root). Never use relative paths that go up more than one level.

```ts
import { cn } from "@/lib/utils";
import { Button } from "@/components/ui/button";
```

### Class merging
Always use the `cn()` helper from `@/lib/utils` to merge Tailwind classes:

```ts
import { cn } from "@/lib/utils";
<div className={cn("base-class", conditional && "extra-class")} />
```

### Zod validation in Server Actions
Server Actions validate input with Zod and return a typed `ActionState` object:

```ts
export interface ActionState {
  success: boolean;
  errors?: { [field: string]: string[] };
}
```

Use `schema.safeParse()` and `result.error.flatten().fieldErrors` for field-level errors.

### shadcn/ui
- Style: `base-nova`, base color: `neutral`, CSS variables enabled.
- Add components via: `npx shadcn add <component>`
- Icon library: `lucide-react`

### Tailwind CSS v4
This project uses Tailwind v4 with `@tailwindcss/postcss`. Config is CSS-based (in `app/globals.css`), not `tailwind.config.js`.

### Language
UI-facing strings and comments are in **Vietnamese** (`lang="vi"` on `<html>`).
