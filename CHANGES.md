# Changes

## 4.0.0

### Summary

- **Free and open, no login.** There is no sign-in, sign-up, email code, password, session, database or auth route anywhere in the code (removed in 3.0 and confirmed for 4.0). The app opens straight to the dashboard.
- **Detailed muscle anatomy.** The 22-region body map is replaced by a drawn anatomical body with 50 individually selectable muscles and muscle heads, front and back, in a surface and a deep layer. Hovering shows the muscle's name, what it does and this week's sets; clicking or tapping opens its exercises.
- **Muscle explorer page.** Bigger map with a Surface / Deep switch, a searchable list of every muscle grouped by body part (hovering a row highlights it on the body), weekly sets per muscle and plan targets.
- **Refreshed UI.** Compact muscle summaries on cards ("Quads, Glute max" instead of five anatomical names), the muscle's function in its drawer, a "Deep:" list under highlight maps for muscles hidden under the surface, a loading skeleton for pages, one scan button on desktop, and toasts in the corner on desktop.
- **Faster.** First-visit JavaScript for English down from 277 KB to 218 KB (gzipped), with the app's own code down from 137 KB to 81 KB despite the bigger anatomy and more exercises. Each language other than English is its own chunk (Arabic 34 KB, French 31 KB gzipped), and pages and the scanner load on demand with idle prefetch. Exercise photos converted to WebP: 9.6 MB → 4.4 MB.
- **Fixed:** on phones in Arabic, tapping a muscle sometimes did nothing. The hover card made the right-to-left page scroll sideways between finger down and finger up. Taps now open the muscle directly, the card stays inside the map, and the page can't scroll sideways.
- **Content:** 8 new exercises so every muscle has direct work (cable and side-lying external rotations, scapular push-up, hip abduction and adduction machines, side-lying hip abduction, Copenhagen plank, dumbbell sumo squat), a 20th scanner machine (hip abduction / adduction), all fully translated into Arabic and French along with every muscle's name, anatomy and function.
- **Dependencies:** Next.js 16.5.3, lucide-react 1.94.0. Version 4.0.0.

### Muscle ids

| Group | Ids |
| --- | --- |
| Chest | `chest-upper` `chest-middle` `chest-lower` `chest-inner` `chest-outer` `serratus` |
| Back | `traps-middle` `traps-lower` `rhomboids`* `infraspinatus` `teres-minor` `teres-major` `lats` `erector-spinae` |
| Shoulders | `delt-front` `delt-side` `delt-rear` |
| Biceps | `biceps-long` `biceps-short` `brachialis` |
| Triceps | `triceps-long` `triceps-lateral` `triceps-medial` |
| Forearms | `wrist-flexors` `wrist-extensors` `brachioradialis` |
| Abs | `abs-upper` `abs-lower` `obliques-external` `obliques-internal`* `transverse-abdominis`* |
| Neck & traps | `sternocleidomastoid` `splenius` `traps-upper` |
| Quads | `rectus-femoris` `vastus-lateralis` `vastus-medialis` `vastus-intermedius`* |
| Hamstrings | `biceps-femoris` `semitendinosus` `semimembranosus` |
| Glutes & hips | `glute-max` `glute-med` `glute-min`* `adductors` `abductors` |
| Calves | `gastroc-medial` `gastroc-lateral` `soleus` `tibialis` |

\* deep layer. The 12 training groups (used by the generator and filters) keep their 3.0 ids; "Glutes" is now "Glutes & hips".

`LEGACY_REGIONS` and `expandRegions()` in `src/data/muscles.js` translate the 22 ids of 3.0 (`upper-chest`, `quads`, `upper-back`…) and group ids to the new ones. The scanner endpoint uses them, so a vision model that answers with broad names still produces valid detailed ids.

### Files

**New**
- `src/data/anatomy.js`: the anatomical body drawing (generated).
- `tools/anatomy/` (`build.py`, `emit.py`, `geom.py`, `requirements.txt`, `README.md`): the Python builder that generates it.
- `src/i18n/packs/ar.js`, `src/i18n/packs/fr.js`: one on-demand chunk per language.
- `src/i18n/detect.js`: starting-language detection without React, used before the app loads.
- `CHANGES.md`: this file.

**Removed**
- `src/data/musclePaths.js` (the old 22-region map).
- Exercise photos as `.jpg` (now `.webp`).

**Rewritten**
- `src/data/muscles.js`: 50 muscles with anatomical name, function (`role`), group and layer; helpers `muscleShort`, `musclesSummary`, `expandRegions`, `LEGACY_REGIONS`.
- `src/client/components/MuscleMap.jsx`: new anatomical renderer with layers, fibre texture, focus, hover card with function, `LayerToggle`, deep-muscle list.
- `src/client/views/MuscleMapPage.jsx`: muscle explorer.
- `README.md`.

**Updated**
- `src/data/exercises.js`: every exercise mapped to detailed heads; 8 new exercises; `accessory` flag keeps rehab-style moves out of generated plans; photo URLs now `.webp`.
- `src/data/equipment.js`: machines mapped to detailed heads; new hip abduction / adduction machine.
- `src/data/media.json`, `public/exercises/`: 5 new photo pairs, all photos WebP.
- `src/server/vision.js`: prompt lists the 50 muscle ids; results expanded from group and legacy ids; up to 4 primary and 8 secondary muscles.
- `src/lib/generator.js`: skips `accessory` exercises.
- `src/client/App.jsx`: lazy pages, loading skeleton, idle prefetch of pages and scanner.
- `src/client/ClientRoot.jsx`: loads the app and the starting language in parallel.
- `src/client/components/Layout.jsx`: scanner loaded only when opened.
- `src/client/components/MuscleDrawer.jsx`: shows the muscle's function and anatomy; deep muscles shown on the deep layer.
- `src/client/components/ExerciseParts.jsx`, `ExerciseDetail.jsx`, `ScannerModal.jsx`, `Toast.jsx`, `LanguageSwitcher.jsx`, `views/Dashboard.jsx`, `Generator.jsx`, `Library.jsx`, `Tracker.jsx`: compact muscle summaries, image hints, toast position, language prefetch, untrained groups on the dashboard, single scan button on desktop.
- `src/i18n/runtime.js`, `I18nProvider.jsx`: languages loaded on demand.
- `src/i18n/messages/{ar,fr}.js`, `src/i18n/content/{ar,fr}/base.js`, `content/{ar,fr}/exercises-4.js`: all new text.
- `src/app/globals.css`: muscle map styles, no horizontal page scroll.
- `next.config.mjs`: cache headers for exercise photos.
- `scripts/i18n-check.mjs`: also checks each muscle's function and flags stale muscle translations.
- `package.json`: version 4.0.0, Next.js 16.5.3, lucide-react 1.94.0.

### Environment variables

Unchanged from 3.0 and all optional: `OPENAI_API_KEY`, `GEMINI_API_KEY`, `ANTHROPIC_API_KEY`, `OPENAI_VISION_MODEL`, `GEMINI_VISION_MODEL`, `ANTHROPIC_VISION_MODEL`, `VISION_PROVIDER`, `SCAN_LIMIT_PER_MINUTE`, `SCAN_LIMIT_PER_DAY`. See `.env.example`.

### Setup

```bash
npm install
npm run dev            # http://localhost:3000
npm run build && npm start
npm run i18n:check
```

### Verified

- `npm run build` succeeds from a clean install; `npm run i18n:check` reports Arabic and French complete (535 interface strings, 118 exercises, 50 muscles, 20 machines).
- End-to-end runs in English, Arabic and French on desktop and phone sizes: dashboard, muscle drawer, explorer (surface and deep layers, search), generator, nutrition, library search, tracker, scanner and settings, with no console errors and no untranslated text on Arabic screens. Live language switching and reload tested.
