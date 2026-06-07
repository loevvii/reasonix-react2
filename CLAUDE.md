# reasonix-react

## Quick Reference

| Key | Value |
|---|---|
| Framework | Next.js 16.2.7 + React 19.2.4 (App Router) |
| Styling | Tailwind CSS v4 |
| Language | TypeScript 5.x (strict mode) |
| Package mgr | npm |

## Rules

- **Read `AGENTS.md` before any work** — it is the authoritative project guide with version-specific rules, conventions, and documentation.
- **Next.js 16 has breaking changes** from prior versions. Check `node_modules/next/dist/docs/` before implementing framework features.
- **Tailwind v4** uses `@import "tailwindcss"` and `@theme inline {}` in CSS — no `tailwind.config.js`.
- **Server-first.** Default to Server Components; add `"use client"` only where necessary.
- **Keep it lean.** No dependencies without justification.

## Quick Commands

```sh
npm run dev    # dev server → localhost:3000
npm run build  # production build (type-check + bundle)
npm run lint   # ESLint
```

See **[AGENTS.md](./AGENTS.md)** for the full guide.
