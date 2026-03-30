# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup          # Install deps + generate Prisma client + run migrations
npm run dev            # Start dev server (Next.js with Turbopack) on :3000
npm run build          # Production build
npm run lint           # ESLint (extends next config)
npm test               # Run all tests (vitest)
npx vitest run src/lib/__tests__/file-system.test.ts   # Run a single test file
npx prisma generate    # Regenerate Prisma client after schema changes
npx prisma migrate dev # Apply schema migrations
npm run db:reset       # Reset database (destructive)
```

## Architecture

**AI-powered React component generator** — users describe components in chat, Claude generates code, and a live preview renders it in-browser via a virtual file system (no files written to disk).

### Key layers

- **`src/app/`** — Next.js 15 App Router. Main page creates a project then redirects to `/[projectId]`. API route at `api/chat/route.ts` handles streaming AI responses via Vercel AI SDK + Anthropic provider.
- **`src/lib/`** — Core logic:
  - `auth.ts` — JWT-based auth using `jose`, session verification
  - `file-system.ts` — In-memory virtual file system that stores generated component files
  - `prompts/generation.tsx` — System prompt for Claude component generation
  - `tools/` — AI SDK tool definitions (`file-manager.ts`, `str-replace.ts`) that let the AI create/edit files in the virtual FS
  - `transform/jsx-transformer.ts` — Transforms JSX/TSX to executable JS using Babel standalone (runs in browser)
  - `contexts/` — React contexts for chat state and file system state
  - `anon-work-tracker.ts` — Tracks anonymous user work limits
- **`src/components/`** — UI split into: `chat/` (chat interface, message rendering, markdown), `editor/` (code editor with Monaco, file tree), `preview/` (live component preview via iframe), `auth/` (login/signup dialogs), `ui/` (shadcn/ui primitives)
- **`src/actions/`** — Next.js Server Actions for project CRUD
- **`prisma/`** — SQLite database with `User` and `Project` models. Prisma client is generated to `src/generated/prisma/` — do not edit generated files.
- **`src/middleware.ts`** — Protects `/api/projects` and `/api/filesystem` routes

### Data flow

1. User sends message → chat context → POST to `/api/chat` with streaming
2. AI responds with tool calls (file-manager/str-replace) that modify the virtual file system
3. File system context updates → editor shows files, preview iframe re-renders using Babel-transformed JSX

### UI component library

Uses shadcn/ui (new-york style) with Radix primitives. Config in `components.json`. Path alias `@/` maps to `src/`.

## Testing

- Vitest with jsdom environment, React Testing Library for component tests
- Tests live in `__tests__/` directories alongside the code they test
- Path aliases (`@/`) work in tests via `vite-tsconfig-paths`

## Environment

- `ANTHROPIC_API_KEY` in `.env` — optional; without it, static code is returned instead of AI generation
- SQLite database at `prisma/dev.db`
