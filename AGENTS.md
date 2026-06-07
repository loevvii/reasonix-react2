# AGENTS.md — Project Guide for AI Assistants

> This file is pinned as authoritative context for every turn. AI agents **must** follow the rules, versions, and conventions documented here.

## Project Identity

- **Name:** `reasonix-react`
- **Stack:** Next.js 16 + React 19 + TypeScript + Tailwind CSS v4
- **Bootstrap:** `create-next-app` — default scaffold, heavily customizable
- **Package manager:** npm (`package-lock.json` present)
- **Runtime:** Node.js (modern LTS assumed, >=20)

## Version-Specific Notes

### Next.js 16.2.7 — Bleeding Edge

Breaking changes and behavioral differences from Next.js 13/14/15 are common. **Do not assume API compatibility with training data.** Consult the actual installed package before migrating or adding features:

- Check `node_modules/next/dist/docs/` for migration guides and RFCs.
- New conventions supersede old ones: if a newer API exists, prefer it.
- Deprecation warnings are production blockers — heed them.

### React 19.2.4

- React 19's stable API surface is in effect (Actions, `use()`, improved SSR, etc.).
- `useTransition`, `useOptimistic`, `useActionState` are stable — prefer them over manual loading states.
- Server Components ("use server") and Client Components ("use client") boundaries work at the module level.

### Tailwind CSS v4

- Tailwind v4 uses a new configuration approach — **no `tailwind.config.js`**. CSS-based configuration via `@import "tailwindcss"` and `@theme` directives in `app/globals.css`.
- The `@tailwind` directive is replaced by `@import "tailwindcss"`.
- Custom theme values go into `@theme { ... }` blocks, not a JS config file.
- Default classes are mostly the same, but some utilities were renamed — test frequently.

### TypeScript 5.x

- `strict: true` is on — no implicit any, no unchecked index access.
- `moduleResolution: "bundler"` — resolves with Node-like semantics but no Node module extensions.
- Path alias `@/*` maps to project root.

## Project Structure

```
├── app/                  # Next.js App Router pages and layouts
│   ├── globals.css       # Global styles (Tailwind v4 directives live here)
│   ├── layout.tsx        # Root layout (html/body wrappers, fonts, metadata)
│   └── page.tsx          # Home/page route
├── public/               # Static assets
├── next.config.ts        # Next.js configuration (ESM)
├── tsconfig.json         # TypeScript configuration
├── package.json
└── postcss.config.mjs    # PostCSS config (Tailwind plugin)
```

## Coding Conventions

### General

- **Prefer functional components** with hooks — no class components.
- **Server-first.** Components default to Server Components; add `"use client"` only when browser APIs, state, or event handlers are required.
- **React 19 patterns:** use `useActionState` for form actions, `useOptimistic` for optimistic UI, `useTransition` for async UI transitions.
- **Avoid prop drilling.** Use React's built-in composition or (if complexity warrants) React Context — avoid adding external state libraries unless clearly needed.

### TypeScript

- Use `type` for type aliases, `interface` for object shapes that may extend.
- Prefer `Readonly<{ ... }>` for props patterns.
- Use `satisfies` operator over raw type assertions when narrowing.
- Export types alongside components from the same module (colocate).

### Styling (Tailwind v4)

- All styling via Tailwind utility classes — no CSS modules, no styled-components.
- Custom theme values (colors, spacing, breakpoints) go into `@theme { }` in `globals.css`.
- Use `cn()` (or a tiny class merger like `clsx` + `twMerge`) for conditional classes — do not hand-join strings.

### File & Module Organization

- Colocate route components in `app/` by route segment.
- Shared UI components go in `app/_components/` (private folder, not routable).
- Utility functions go in `app/_lib/`.
- Server action files end in `.ts` (not `.tsx`) and start each action with `"use server"`.

## Development Workflow

| Command | Purpose |
|---|---|
| `npm run dev` | Start dev server (Next.js) — runs on `localhost:3000` |
| `npm run build` | Production build |
| `npm run lint` | ESLint check (Next.js ESLint config) |
| `npm start` | Start production server |

### Commit Discipline

- Keep commits small and focused.
- Prefix commit messages: `feat:` / `fix:` / `chore:` / `refactor:` / `style:` / `docs:`.
- No direct pushes to `main` — use branches + PRs.

## Rules for AI Agents

1. **Before writing any Next.js code**, check `node_modules/next/dist/docs/` for relevant API docs — training data may be stale.
2. **Never add packages that aren't needed.** This app starts lean. Every dependency must earn its place.
3. **Tailwind v4 has no `tailwind.config.js`.** Do not create one. All customization goes in `globals.css` via `@theme`.
4. **Test the build** (`npm run build`) before concluding any feature work — type errors and deprecation warnings are not optional.
5. **No Jest/Vitest yet.** When tests are added, prefer `vitest` + `@testing-library/react`.
6. **CLAUDE.md** references this file (`@AGENTS.md`) and is the main entry point. Both files evolve together.
7. **Keep the App Router** — do not suggest migrating to Pages Router.

## Planned / Future State

This is a greenfield project. The following are **not yet implemented** but expected to come:
- Authentication (Auth.js / NextAuth v5)
- Database integration (likely Drizzle ORM + SQLite/Postgres)
- API routes via Next.js Route Handlers (`app/api/`)
- UI component library (likely shadcn/ui via its new Tailwind v4 support)
- End-to-end tests (Playwright)
