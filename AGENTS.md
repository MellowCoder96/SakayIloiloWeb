# Next.js

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

## Setup
- Scaffold: `pnpm create next-app@latest` (TypeScript, App Router, Tailwind, ESLint, `src/`, `@/*` alias).
- Check the installed Next.js version in `package.json` before using any API. Follow that version's docs.
- Scripts to use: `pnpm dev`, `pnpm lint`, `pnpm typecheck` (`tsc --noEmit`), `pnpm build`.

## Architecture
- App Router only. No `pages/` directory.
- Server Components by default. Add `"use client"` only for state, effects, event handlers, or browser APIs, and push it to the smallest leaf component.
- Fetch data in Server Components or route handlers, not in `useEffect`.
- Mutations: Server Actions (validate input with Zod on the server, never trust the client).
- `params`, `searchParams`, `cookies()`, and `headers()` are async in current versions: `await` them.
- Co-locate by feature: `src/features/<name>/{components,actions,queries,schemas}`. Shared UI in `src/components`.
- Use `next/image`, `next/font`, and the Metadata API. Add `loading.tsx` and `error.tsx` for each route segment with data.

## TypeScript
- `strict: true`. No `any`; use `unknown` and narrow.
- Validate all external input (forms, params, API responses, env) with Zod. Parse env once in `src/env.ts`.
- Infer types from schemas (`z.infer`) instead of duplicating them.

## Data (if the project uses it)
- tRPC / Drizzle / Prisma access lives only in server code. Never import DB clients into client components.
- URL state (filters, pagination) via `nuqs`, not local state.

## Don't
- No secrets in `NEXT_PUBLIC_*`.
- No `useEffect` for derived state.
- No barrel files that pull server code into client bundles.
