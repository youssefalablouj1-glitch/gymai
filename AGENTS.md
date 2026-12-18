<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

## GymAI project guide

A free, client-only workout planner (Next.js 16 App Router, React 19, Tailwind v4, plain JavaScript/JSX). No accounts, no database: all user data lives in `localStorage`. Read `README.md` for the feature tour and `CHANGES.md` for what changed in 4.0.

**Commands**: `npm run dev`, `npm run build`, `npm run i18n:check`. Run the build and the i18n check before you finish any change.

**Ground rules**

- Every UI string goes through `t('English text')` from `useI18n()` (or `tx()` in shared primitives). English text is the key. When you add or change a string, add the Arabic and French versions in `src/i18n/messages/ar.js` and `fr.js`; `npm run i18n:check` lists anything missing. Arabic plurals use `P(zero, one, two, few, many, other)`.
- Layouts must work right-to-left: use logical utilities (`ps-`/`pe-`, `ms-`/`me-`, `start-`/`end-`, `text-start`, `border-s`) instead of `pl-`/`pr-`/`left-`/`right-`, and add `rtl:` variants where order matters.
- Muscle ids are defined once in `src/data/muscles.js`. An id used in exercises, equipment, the vision prompt or the drawing must exist there. Translations for each muscle (name, short, anatomy, role) live in `src/i18n/content/{ar,fr}/base.js`.
- `src/data/anatomy.js` is generated: change shapes in `tools/anatomy/build.py` and regenerate (see `tools/anatomy/README.md`).
- New exercises need English text in `src/data/exercises.js`, muscle targets in its `M` table, and Arabic and French text in `src/i18n/content/{ar,fr}/exercises-*.js`. Photos go in `public/exercises/<id>/0.webp` and `1.webp`, with the id listed in `src/data/media.json`.
- Pages other than the dashboard are lazy-loaded in `src/client/App.jsx`. Keep heavy, rarely used code out of the dashboard and `Layout` imports.
- Effects must not return values: write `useEffect(() => { doThing() }, [])`, not `useEffect(() => doThing(), [])`.
- Never commit `.env` or `.env.local`; `.env.example` documents the optional variables.
