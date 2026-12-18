# GymAI 4.0: free workout planner in English, Arabic and French

Next.js 16 (App Router) + React 19 + Tailwind CSS v4. Dark UI with neon green accents.
Open it and start training: no sign-up, no email, no password.

## What's in it

| Area | What it does |
| --- | --- |
| **No account needed** | The app opens straight to the dashboard. Workouts, plans, body weight and settings are saved in the browser (`localStorage`) and stay in step across open tabs. Settings → *Your data* downloads, copies or imports a JSON backup, which is also how you move data to another device. |
| **Detailed muscle map** | 50 muscles and muscle heads on a front and back body, each one selectable: chest (upper, middle, lower, inner, outer), all three deltoid heads, trapezius (upper, middle, lower), rhomboids, teres major and minor, infraspinatus, lats, erector spinae, biceps (long, short), brachialis, triceps (long, lateral, medial), wrist flexors and extensors, brachioradialis, upper and lower abs, external and internal obliques, transverse abdominis, serratus anterior, sternocleidomastoid, splenius, rectus femoris, the three vasti, biceps femoris, semitendinosus, semimembranosus, gluteus maximus, medius and minimus, adductors, abductors, both gastrocnemius heads, soleus and tibialis anterior. A **Surface / Deep** switch reveals the muscles that sit underneath (rhomboids, internal obliques, transverse abdominis, vastus intermedius, gluteus minimus). |
| **Muscle explorer** | Hover any muscle for its name, what it does and your sets this week; click it (or tap on a phone) for its exercises. The explorer page adds a searchable list of every muscle grouped by body part; hovering a row lights the muscle up on the body. |
| **Exercise drawer** | Opens from any muscle: what the muscle does, the exercises that train it directly and those that help, equipment filters, difficulty, a start/end photo demo, a step-by-step guide (setup, execution, breathing, common mistakes) and a **Log set** button that updates the map immediately. |
| **Equipment scanner** | Live camera (back camera, flip, torch) or photo upload. `/api/scan-equipment` asks a vision model (OpenAI, Gemini or Claude) for structured JSON with detailed muscle ids. Without a key it runs in demo mode: the user picks the machine from a list of 20. |
| **Planning and tracking** | Workout generator, nutrition calculator with meal plans, exercise library (118 exercises), tracker with rest timer, records and charts. |
| **Languages** | English, Arabic (right-to-left) and French, switched from the top bar or settings, or picked from the browser's language on first visit. See *Languages* below. |

## Run it locally

```bash
npm install
npm run dev            # http://localhost:3000
npm run build          # production build (also checks the code compiles)
npm start              # serve the production build
npm run i18n:check     # report anything missing from the Arabic or French text
```

Requires Node.js 20.9 or newer. No settings are required. `.env.example` lists the optional ones (a vision key for AI scanning and the scanner's per-visitor limits). The camera needs HTTPS or `localhost`.

## Deploy to Vercel

1. Push this folder to a GitHub repository and import it in Vercel (framework: Next.js, no build settings needed).
2. Deploy. There is no database, email provider or secret to set up.
3. Optional: add `OPENAI_API_KEY`, `GEMINI_API_KEY` or `ANTHROPIC_API_KEY` in **Project → Settings → Environment Variables** to recognise machines from photos, then redeploy.

| Variable | Default | Notes |
| --- | --- | --- |
| `OPENAI_API_KEY` / `GEMINI_API_KEY` / `ANTHROPIC_API_KEY` | none | Any one turns on AI scanning. |
| `OPENAI_VISION_MODEL` / `GEMINI_VISION_MODEL` / `ANTHROPIC_VISION_MODEL` | see `.env.example` | Model used by each provider. |
| `VISION_PROVIDER` | first key found | `openai`, `gemini` or `anthropic`, when several keys are set. |
| `SCAN_LIMIT_PER_MINUTE`, `SCAN_LIMIT_PER_DAY` | 10, 100 | AI scans allowed per visitor IP, so an open app can't run up your vision bill. |

The home page is prerendered as a static page; only the scanner endpoint runs on the server.

## How it's built

- **Client-only app.** `src/app/page.jsx` renders `ClientRoot`, which loads the app in the browser (`next/dynamic`, `ssr: false`) because all data lives in `localStorage`. Pages are switched by the URL hash (`#map`, `#library/<exercise-id>`…), see `src/client/hooks/useHashRoute.js`.
- **Loading.** The dashboard ships with the app; every other page and the scanner are separate chunks fetched on first visit and prefetched once the browser is idle. Each language other than English is its own chunk, fetched in parallel with the app at start-up (for the saved language) or when the language menu is opened.
- **State.** `src/client/context/AppStore.jsx`: one reducer, saved to `localStorage` (debounced, flushed when the tab is hidden) and synced across tabs. Old 2.x/3.x data is migrated on load.
- **Muscles.** `src/data/muscles.js` is the single list of muscle ids, with name, anatomical name, function (`role`), training group and layer. `src/data/anatomy.js` is the body drawing (generated, see `tools/anatomy/`). `src/data/exercises.js` maps every exercise to primary and secondary muscle ids; `src/data/equipment.js` does the same for the scanner's machines.
- **Body map component.** `src/client/components/MuscleMap.jsx`: modes `heat` (sets per muscle), `select` (filters) and `highlight` (primary/secondary), a `layer` prop for surface/deep, `focus` to light a muscle from outside, and a hover card that is moved without re-rendering the figure.

## Languages

- **Engine**: `src/i18n/`. English text is the translation key (`t('Start workout')`), so the English UI needs no dictionary. `messages/ar.js` and `messages/fr.js` hold interface strings; `content/ar*` and `content/fr*` hold exercise guides and muscle, machine, food and meal names. `packs/<code>.js` bundles both for on-demand loading.
- **Plurals** use `Intl.PluralRules` (Arabic has six forms). Placeholders such as `{count}` are filled with numbers in the active language's format.
- **Direction**: an inline script in `app/layout.jsx` sets `<html lang dir>` from the saved choice before the page paints, so Arabic never flashes left-to-right. Layouts use logical Tailwind utilities (`ps-`, `pe-`, `ms-`, `start-`, `end-`, `text-start`…) and `rtl:` variants.
- **Your text stays yours**: names you type are shown as typed. Names the app creates follow the language, even for workouts saved earlier.
- **Search** matches both the active language and English, so "squat" still finds exercises in Arabic or French.
- **Check**: `npm run i18n:check` lists any interface string or content item (exercise, muscle, machine…) missing from Arabic or French, and placeholder mismatches. It exits with an error when something is missing, so it can run in CI.

To add a language: add it to `src/i18n/config.js`, create `messages/<code>.js`, `content/<code>.js` and `packs/<code>.js` (copy the French ones), add the pack to `PACKS` in `src/i18n/runtime.js`, and run the check.

## Security notes

- There are no accounts, passwords or personal data on the server. Everything a user enters stays in their browser.
- The scanner endpoint rejects requests from other sites, limits photo size, rate-limits each IP (in memory, per server instance; back it with Redis such as Upstash for strict limits across instances), and filters vision results to known muscle ids before they reach the browser.
- Security headers: `X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options`, and a `Permissions-Policy` that allows the camera on this site only.

## Project structure

```
src/
  app/
    layout.jsx                 html shell, fonts, language/direction boot script
    page.jsx                   renders the client app
    globals.css                Tailwind v4 theme tokens, animations, muscle map styles
    api/scan-equipment/        vision scanner endpoint (the only server code path)
  server/
    http.js                    JSON helpers, origin check, per-IP rate limiter
    vision.js                  OpenAI / Gemini / Claude providers, prompt, result clean-up
    config.js                  environment flags
  client/
    ClientRoot.jsx             loads the app and the starting language in parallel
    ClientApp.jsx              providers: language, store, toasts
    App.jsx                    hash routing, lazy pages, idle prefetch
    components/
      MuscleMap.jsx            interactive anatomical body (heat / select / highlight, surface / deep)
      MuscleDrawer.jsx         muscle or machine drawer with exercises, guides and quick logging
      ExerciseParts.jsx        photo demo, step-by-step guide, quick log form
      ExerciseDetail.jsx       full exercise page
      ScannerModal.jsx         camera / upload scanner (lazy-loaded)
      Layout.jsx               sidebar, top bar, mobile tab bar, settings, rest timer
      LanguageSwitcher.jsx     language menu and settings toggle
      Toast.jsx, charts.jsx, ui.jsx
    context/AppStore.jsx       state, browser storage, backups, migrations
    hooks/useHashRoute.js      #page/param routing
    views/                     Dashboard, MuscleMapPage (explorer), Generator, Nutrition, Library, Tracker
  data/
    muscles.js                 50 muscles: names, anatomy, function, group, layer; helpers
    anatomy.js                 body drawing (GENERATED by tools/anatomy)
    exercises.js               118 exercises with detailed muscle targets and guides
    equipment.js               20 gym machines for the scanner
    foods.js                   foods and meal templates for the nutrition plan
    media.json                 which exercises have photos (source: free-exercise-db)
  i18n/                        config, runtime, provider, detection, dictionaries, translated content, packs
  lib/                         workout generator, nutrition maths, tracker maths, formatting, plan text
scripts/
  i18n-check.mjs               missing-translation check (npm run i18n:check)
  i18n-extra-keys.json         dynamic keys the checker can't see in the source
tools/anatomy/                 Python builder for src/data/anatomy.js (optional, see its README)
public/exercises/<id>/         start (0.webp) and end (1.webp) photos for 111 exercises
```

## Upgrading

- **From 3.0**: nothing to do. Workouts, plans and settings carry over unchanged. Muscle volume is worked out from each logged exercise, so past workouts appear on the detailed map straight away. See `CHANGES.md`.
- **From 2.0** (accounts): on first open, data an earlier version left in the same browser is picked up. Data that only lived on a 2.0 server isn't copied: export it from the old version's settings and import it here.

## Notes

- Exercise photos come from [free-exercise-db](https://github.com/yuhonas/free-exercise-db), released into the public domain, converted to WebP. Each exercise has a start and an end photo; the demo loops between them.
- Seven exercises have no photos (pike push-up, prone Y-T raise, pogo hops, wall tibialis raise, scapular push-up, side-lying hip abduction, Copenhagen plank); their cards show the highlighted body map instead.
- Browsers can clear site storage (private windows, "clear browsing data", long inactivity on iOS). The app asks the browser to keep its storage, but a backup is the safe copy.
- The muscle map is a training aid, not a medical anatomy reference.
