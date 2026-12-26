# GymTrack — Phase 0 Repository Audit (`OpenPersonalTraining`)

**Audit date:** 2026-12-26  
**Audited repository:** `c:\Users\karth\OneDrive\my projects\GYMRATIFY\OpenPersonalTraining`  
**Authoritative brief:** `GYMTRACK_MASTER_BRIEF.md`, `AGENTS.md`, `.agents/rules/architecture-and-security.md`  
**Constraint:** Read-only Phase 0 audit. No application source code, database schema, dependencies, lockfiles, routes, styles, or deployment config were modified.

---

## 1. Architecture & Source Tree

### High-Level Stack
- **Frontend:** Preact `10.29.4` (locked `^10.25.0`), TypeScript `5.9.3` (locked `^5.7.0`), Tailwind CSS v4 (`@tailwindcss/vite` `4.3.2`), Vite `6.4.3`, Radix UI primitives (via `preact/compat` alias in `vite.config.ts`), `lucide-preact` (`0.575.0`), `lucide-react` (`1.23.0`), `@phosphor-icons/react` (`2.1.10`).
- **Backend:** Hono `4.12.28` + `@hono/zod-openapi` `0.18.4` + `zod` `3.25.76` wrapped by `@clawnify/app` (`0.4.17`), running on Cloudflare Workers (`wrangler` `4.107.0`, `compatibility_date = "2025-04-01"`, `nodejs_compat`).
- **Database:** Cloudflare D1 (`DB` binding, `database_name = "open-trainer-db"`, `database_id = "local"` in `wrangler.toml`) accessed via `@clawnify/db` (`0.4.4`, wrapping `drizzle-orm` `0.45.2` + raw SQL helpers `initDB`, `query`, `get`, `run`).
- **Local Dev Topology:** `pnpm dev` runs `wrangler d1 execute open-trainer-db --local --file=src/server/schema.sql` then concurrently launches `vite` (port `5173`, proxying `/api` to `http://localhost:8787`) and `wrangler dev --port 8787`.

### Directory & File Map
```text
OpenPersonalTraining/
├── .agents/
│   ├── rules/architecture-and-security.md
│   └── skills/{db-migrations,media-upload,repo-audit}/
├── src/
│   ├── client/
│   │   ├── main.tsx                  # Entry: renders <App /> into #app, imports styles.css
│   │   ├── app.tsx                   # Root shell, router, Clawnify reportLocation, view switch
│   │   ├── context.tsx               # AppContext + useApp() hook
│   │   ├── api.ts                    # Minimal fetch wrapper: api<T>(method, path, body?)
│   │   ├── types.ts                  # Client TS interfaces (View, Client, Exercise, Workout, Session, Payment, Stats)
│   │   ├── styles.css                # Tailwind v4 @import, @theme inline, light/dark CSS vars, cn-nav overrides
│   │   ├── hooks/
│   │   │   ├── use-app.ts            # Central state/fetch/mutation hook (330 lines)
│   │   │   └── use-router.ts         # History API pushState/popstate router (43 lines)
│   │   ├── lib/
│   │   │   ├── exercise-image.ts     # jsDelivr URL builder pinned to free-exercise-db SHA
│   │   │   └── utils.ts              # cn() helper (clsx + tailwind-merge)
│   │   └── components/
│   │       ├── sidebar.tsx           # Clawnify <AppNav> wrapper
│   │       ├── shared.tsx            # PageHeader, FilterBar, EmptyState, PageSkeleton, ConfirmDelete
│   │       ├── dashboard.tsx         # KPI tiles + Today's schedule
│   │       ├── client-list.tsx       # [REMOVE] Trainer CRM list
│   │       ├── client-detail.tsx     # [REMOVE] Client profile, sessions, payments
│   │       ├── create-client.tsx     # [REMOVE] Client create/edit dialog
│   │       ├── exercise-library.tsx  # Searchable/filterable exercise grid + detail modal
│   │       ├── workout-list.tsx      # Workout template cards
│   │       ├── workout-builder.tsx   # Template editor: add/edit/reorder/remove exercises, share link modal
│   │       ├── create-workout.tsx    # Create workout template dialog
│   │       ├── schedule.tsx          # [REPLACE] Trainer session/program calendar table
│   │       ├── create-session.tsx    # [REPLACE] Session/program assignment dialog
│   │       ├── payment-list.tsx      # [REMOVE] Trainer payments ledger
│   │       ├── create-payment.tsx    # [REMOVE] Payment create/edit dialog
│   │       ├── pagination.tsx        # Page controls
│   │       ├── status-badge.tsx      # Status badge tone mapping
│   │       ├── error-banner.tsx      # Global error toast/banner
│   │       └── ui/                   # 15 shadcn-style primitives (badge, button, card, chip, dialog,
│   │                                 # dropdown-menu, input, label, scroll-area, select, separator,
│   │                                 # table, tabs, textarea, tooltip)
│   └── server/
│       ├── index.ts                  # Hono + OpenAPI routes, ensureSeeded(), share HTML/PDF renderer (1,294 lines)
│       ├── db.ts                     # Re-exports initDB, query, get, run from @clawnify/db
│       ├── schema.sql                # D1 DDL-only schema (106 lines)
│       ├── seed-exercises.ts         # 873 exercises from free-exercise-db (907 lines, ~745 KB)
│       └── seed-demo.ts              # Demo clients, workouts, workout_exercises, sessions, payments
├── index.html                        # Loads Inter from Google Fonts, mounts /src/client/main.tsx
├── package.json                      # @clawnify/open-trainer
├── pnpm-lock.yaml                    # Locked dependencies
├── pnpm-workspace.yaml               # allowBuilds (esbuild, workerd), minimumReleaseAgeExclude
├── tsconfig.json                     # strict: true, jsxImportSource: preact, path @/* -> ./src/client/*
├── vite.config.ts                    # @preact/preset-vite, @tailwindcss/vite, react->preact/compat aliases
├── wrangler.toml                     # Worker main=src/server/index.ts, D1 binding DB
├── clawnify.json                     # Clawnify manifest & public_routes: ["/api/share/*"]
├── DESIGN.md                         # Clawnify apps-tier white/coral brand layer notes
├── agent.md                          # Clawnify agent API usage guide
└── README.md / GYMTRACK_MASTER_BRIEF.md / AGENTS.md
```

---

## 2. Frontend Route & Component Map

Routing is handled client-side in `src/client/hooks/use-router.ts` via `window.history.pushState` and `popstate` (first path segment → `View`, second segment → `id`).

| Path | `View` | Component | GymTrack Disposition | Notes |
|---|---|---|---|---|
| `/`, `/dashboard` | `dashboard` | `Dashboard` (`dashboard.tsx`) | **ADAPT** | Currently shows trainer KPIs (clients, revenue, sessions today). Replace with personal fitness dashboard (today's planned workout, quick start, weekly stats). |
| `/clients` | `clients` | `ClientList` (`client-list.tsx`) | **REMOVE** | Trainer CRM. |
| `/clients/:id` | `clients` + `id` | `ClientDetail` (`client-detail.tsx`) | **REMOVE** | Trainer client profile + payments/sessions. |
| `/exercises` | `exercises` | `ExerciseLibrary` (`exercise-library.tsx`) | **KEEP + EXPAND** | 2–4 col grid, search + 3 facet selects (`body_part`, `target`, `equipment`), detail `<Dialog>`. Needs dedicated detail route/page, rich fields, media, favourites, custom exercises. |
| `/workouts` | `workouts` | `WorkoutList` (`workout-list.tsx`) | **ADAPT** | Reusable workout templates; rename/integrate as **Routines** (with folders & program links). |
| `/workouts/:id` | `workouts` + `id` | `WorkoutBuilder` (`workout-builder.tsx`) | **ADAPT** | Template editor (add/edit/reorder/delete exercises, share modal). Adapt for routine builder (supersets, target RIR/RPE, media) & keep separate from active workout logger. |
| `/schedule` | `schedule` | `Schedule` (`schedule.tsx`) | **REPLACE** | Trainer appointment table (`session`/`program`/`consult`/`assessment`). Replace with **Programs** + **History/Calendar**. |
| `/payments` | `payments` | `PaymentList` (`payment-list.tsx`) | **REMOVE** | Trainer payments ledger. |

### Reusable UI & Hooks
- **Keep & retheme:** `src/client/components/shared.tsx` (`PageHeader`, `FilterBar`, `EmptyState`, `PageSkeleton`, `ConfirmDelete`), `pagination.tsx`, `error-banner.tsx`, `status-badge.tsx`, `src/client/hooks/use-router.ts`, `src/client/api.ts`, `src/client/lib/utils.ts`, and `src/client/components/ui/*` (note: `ui/*` imports `react` and relies on `vite.config.ts` `preact/compat` alias, which currently breaks `tsc --noEmit` — see Section 8).
- **Refactor:** `src/client/hooks/use-app.ts` currently eagerly fetches clients, sessions, payments, workouts, exercises, and stats in a single monolithic context. Split into domain hooks/queries once auth and new entities are introduced.

---

## 3. Backend API Map

Defined in `src/server/index.ts` using `createApp` + `createRoute` (`@hono/zod-openapi` re-exported from `@clawnify/app`), plus 3 plain Hono routes for sharing.

- **Discovery (auto-mounted by `createApp`):** `GET /api/openapi.json`, `GET /llms.txt`
- **Dashboard:** `GET /api/stats` (counts for clients, active_clients, workouts, exercises, sessions_today, upcoming_sessions, completed_sessions, revenue, outstanding)
- **Clients [REMOVE]:**
  - `GET /api/clients` (`page`, `limit`, `search`, `status`)
  - `GET /api/clients/{id}` (client + sessions + payments)
  - `POST /api/clients`, `PATCH /api/clients/{id}`, `DELETE /api/clients/{id}`
- **Exercises [KEEP + EXTEND]:**
  - `GET /api/exercises` (`page`, `limit`, `search`, `body_part`, `target`, `equipment`)
  - `GET /api/exercises/facets` (`body_parts`, `targets`, `equipment`)
  - `GET /api/exercises/{id}`
- **Workouts (Routines) [ADAPT]:**
  - `GET /api/workouts` (`search`, `category`), `GET /api/workouts/{id}`
  - `POST /api/workouts`, `PATCH /api/workouts/{id}`, `DELETE /api/workouts/{id}`
  - `POST /api/workouts/{id}/exercises`, `PATCH /api/workouts/{id}/exercises/{weId}`, `PUT /api/workouts/{id}/exercises/order`, `DELETE /api/workouts/{id}/exercises/{weId}`
- **Sessions [REPLACE]:**
  - `GET /api/sessions` (`date`, `from`, `to`, `client_id`, `status`, `session_type`)
  - `POST /api/sessions`, `PATCH /api/sessions/{id}`, `DELETE /api/sessions/{id}`
- **Payments [REMOVE]:**
  - `GET /api/payments` (`client_id`, `status`), `POST /api/payments`, `PATCH /api/payments/{id}`, `DELETE /api/payments/{id}`
- **Workout Sharing [DEFER / REDESIGN]:**
  - `POST /api/workouts/:id/share` (mints UUID `share_token`)
  - `DELETE /api/workouts/:id/share` (clears `share_token`)
  - `GET /api/share/:token` (public HTML view; `?format=pdf` calls `https://services.clawnify.com/pdf/render` using `c.env.CLAWNIFY_TOKEN`)

---

## 4. Complete Schema & Seed/Import Lifecycle

Defined in `src/server/schema.sql` (DDL only; no `INSERT` statements because Clawnify deploy rejects DML in `schema.sql`):

1. **`clients`** (`id` TEXT PK, `name`, `email`, `phone`, `goal`, `status` default `'active'`, `notes`, `created_at`, `updated_at`) — indexes on `status`, `name`. **[REMOVE]**
2. **`exercises`** (`id` TEXT PK, `source_id` UNIQUE, `name`, `body_part`, `target`, `equipment`, `secondary_muscles` JSON array string, `instructions`, `image`, `created_at`) — indexes on `source_id` (unique), `body_part`, `target`, `equipment`, `name`. **[KEEP + EXPAND]**
3. **`workouts`** (`id` TEXT PK, `name`, `description`, `category`, `notes`, `share_token`, `created_at`, `updated_at`) — partial unique index `idx_workouts_share_token` where `share_token != ''`. **[ADAPT as routines]**
4. **`workout_exercises`** (`id` TEXT PK, `workout_id` FK→`workouts` CASCADE, `exercise_id` FK→`exercises` CASCADE, `position`, `sets`, `reps` TEXT default `'10'`, `rest_seconds` default `60`, `notes`) — index on `workout_id`. **[ADAPT]**
5. **`sessions`** (`id` TEXT PK, `client_id` FK→`clients` CASCADE, `workout_id` FK→`workouts` SET NULL, `title`, `session_type`, `scheduled_date`, `start_time`, `end_time`, `status`, `notes`, `created_at`, `updated_at`) — indexes on `client_id`, `scheduled_date`, `status`. **[REPLACE with user-owned `workout_sessions`, `session_exercises`, `workout_sets`]**
6. **`payments`** (`id` TEXT PK, `client_id` FK→`clients` CASCADE, `amount` REAL, `description`, `method`, `status`, `paid_date`, `created_at`) — indexes on `client_id`, `status`. **[REMOVE]**

### Seed Lifecycle
- `src/server/index.ts` runs `app.use("*", ...)` middleware calling `ensureSeeded()` on the first request per Worker isolate (`let seeded = false`).
- Checks `SELECT COUNT(*) v FROM exercises`: if `0`, batch-inserts **873** rows from `EXERCISE_SEED` (`src/server/seed-exercises.ts`) in chunks respecting D1's `MAX_BOUND_PARAMS = 100` using `INSERT OR IGNORE`.
- Checks `SELECT COUNT(*) v FROM clients`: if `0`, inserts `DEMO_SEED` (`src/server/seed-demo.ts`: 4 clients, 2 workouts, 6 workout_exercises, 4 sessions, 3 payments).
- **Gap:** No versioned D1 migrations (`wrangler d1 migrations`) exist yet; `pnpm dev` / `pnpm seed` re-executes `src/server/schema.sql` directly. Also, runtime seeding on every cold isolate's first request adds latency and should move to an explicit idempotent CLI/migration/import script.

---

## 5. Clawnify Dependencies & Replacement Plan

| Location | Clawnify Dependency | Role in Starter | Replacement Plan |
|---|---|---|---|
| `package.json`, `pnpm-workspace.yaml` | `@clawnify/app` (`^0.4.17`), `@clawnify/db` (`^0.4.4`), `minimumReleaseAgeExclude` | App wrapper, OpenAPI, Nav, DB wrapper | Remove in Phase 1; use `hono`, `@hono/zod-openapi`, `@cloudflare/workers-types`, and direct D1 (or `drizzle-orm/d1`). |
| `clawnify.json`, `agent.md`, `DESIGN.md` | Platform manifest, public route config, Clawnify branding | Platform deployment & agent docs | Archive/remove Clawnify-specific manifest in Phase 1; replace with GymTrack docs. |
| `src/server/index.ts` | `createApp`, `createRoute`, `z` from `@clawnify/app` | Hono OpenAPI app + `initDB` middleware + `/api/openapi.json` | Replace with `new OpenAPIHono<Env>()` from `@hono/zod-openapi` + `zod` + explicit D1 binding middleware. |
| `src/server/db.ts` | `initDB, query, get, run` from `@clawnify/db` | Async D1/Drizzle SQL helpers | Replace with lightweight local `src/server/db.ts` wrapping `c.env.DB.prepare(...).bind(...)` (or `drizzle-orm/d1`). |
| `src/server/index.ts` (L1277–1289) | `c.env.CLAWNIFY_TOKEN` + `https://services.clawnify.com/pdf/render` | Server-side PDF export on `/api/share/:token?format=pdf` | Remove Clawnify PDF service call; keep browser print/PDF or defer. |
| `src/client/components/sidebar.tsx` | `AppNav` from `@clawnify/app/client` | Renders standalone sidebar & embedded host nav | Replace with standalone GymTrack responsive sidebar / mobile bottom nav. |
| `src/client/app.tsx` | `reportLocation` from `@clawnify/app/client` | Syncs iframe URL with Clawnify host | Remove. |
| `src/client/styles.css` (L273–362) | `aside.cn-nav ...` CSS overrides | Styles `@clawnify/app`'s injected `<aside class="cn-nav">` | Remove alongside `AppNav` replacement. |

---

## 6. Exercise Dataset Fields, Provenance & Image-Rights Risks

- **Source:** `yuhonas/free-exercise-db` (documented in `README.md`, `seed-exercises.ts`, and `src/client/lib/exercise-image.ts`).
- **Row count:** **873** exercises in `src/server/seed-exercises.ts`.
- **Current stored columns:** `id` (UUID), `source_id` (e.g., `"Barbell_Bench_Press_-_Medium_Grip"`), `name`, `body_part`, `target`, `equipment`, `secondary_muscles` (JSON array string), `instructions` (flattened single string), `image` (single path, e.g., `"Barbell_Bench_Press_-_Medium_Grip/0.jpg"`).
- **Dropped upstream fields:** Upstream `free-exercise-db` JSON typically includes `force`, `level` (difficulty), `mechanic`, `category`, `primaryMuscles` / `secondaryMuscles`, multi-step `instructions` array, and multiple `images` (`0.jpg`, `1.jpg`), plus raw JSON payload. The current schema flattens `instructions` into one string and keeps only `0.jpg`.
- **Image URL handling & provenance:**
  - `src/client/lib/exercise-image.ts` and `SHARE_IMG_BASE` in `src/server/index.ts` hardcode:  
    `https://cdn.jsdelivr.net/gh/yuhonas/free-exercise-db@b0eed061e1c832b3ed815fbaa4b45b3cdc14df49/exercises/<image>`
  - **Image-Rights Risk (HIGH):** Both `src/client/lib/exercise-image.ts` and `README.md` erroneously claim the images are *"public domain (Unlicense)"*. Per `GYMTRACK_MASTER_BRIEF.md` Section 8, `yuhonas/free-exercise-db` releases the **JSON dataset** under the Unlicense, **not** the exercise photographs (which originate from third-party fitness sites). Redistributing or hotlinking those images in a public/commercial app carries copyright risk.
  - **Mitigation:** Audit image rights before public launch; treat `free-exercise-db` JSON metadata as usable under Unlicense, keep `source_id` + full raw payload in Phase 3, and prepare to replace or self-host rights-cleared demonstration media via the GymTrack media pipeline.

---

## 7. Design-System Audit

- **Current theme (`src/client/styles.css`, `DESIGN.md`):**
  - Light-first (`:root` white `#ffffff` background, `#1b1a19` ink primary button, `#f7f7f5` sunken surface, `#df3656` Clawnify coral `--accent-brand`).
  - Includes a `@media (prefers-color-scheme: dark)` block (`#100f0e` background, `#161615` card, `#e4415d` coral), but has no explicit dark-mode toggle or GymTrack charcoal/acid-lime palette.
  - Typography: `Inter` loaded from Google Fonts in `index.html`; tabular numerals (`.tabular`) and clean `1px` inset ring card edges (`--edge-rest`).
  - Mobile: forces `input, select, textarea { font-size: 16px !important; }` below `767px` to prevent iOS zoom; `data-agent` attribute enlarges touch targets (`min-height: 2.75rem`).
- **Alignment with GymTrack:**
  - Replace Clawnify light/coral tokens with GymTrack's dark-first charcoal/graphite palette (`#0B0F0C` canvas, `#111713` / `#171F19` / `#202A22` surfaces, `#29342C` border, `#C2F36B` acid-lime accent) in Phase 1.
  - Retain the `shadcn`-style `@theme inline` token mapping and `src/client/components/ui/*` primitives, updating token values rather than rewriting component APIs.

---

## 8. Baseline Command Results

Executed on 2026-12-26 in `OpenPersonalTraining` (`node v22.14.0`, `pnpm v11.0.9`).

| Command | Result | Exact Output Summary |
|---|---|---|
| `pnpm install --frozen-lockfile` | **PASS** (exit 0, 37.9s) | `Lockfile is up to date, resolution step is skipped`, `Packages: +221`, `esbuild` & `workerd` postinstalls completed. |
| `pnpm exec tsc --noEmit` | **FAIL** (exit 2) | Fails with `TS2307: Cannot find module 'react' or its corresponding type declarations` across `src/client/components/ui/*.tsx`, cascading `TS7031`/`TS7006` implicit `any` errors, and `src/server/index.ts(6,30): error TS2552: Cannot find name 'D1Database'`. Root cause: `tsconfig.json` lacks `@types/react` / `react` path mapping to `preact/compat` and lacks `@cloudflare/workers-types`. |
| `pnpm build` (`vite build`) | **PASS** (exit 0, 6.34s) | `8114 modules transformed`, emitted `dist/index.html` (`0.91 kB`), `dist/assets/index-Bvh8PyPA.css` (`40.55 kB`), `dist/assets/index-vYXImsgF.js` (`415.09 kB`). |
| `pnpm dev` / `wrangler dev` / tests | **NOT RUN** | No test suite exists in `package.json`. `pnpm dev` starts long-running servers + executes `schema.sql` locally; deferred to Phase 1. |
| `git status -s` | **CLEAN** | Zero tracked files modified; only untracked brief/agent kit files (`AGENTS.md`, `GYMTRACK_MASTER_BRIEF.md`, `.agents/`, etc.). |

---

## 9. Security & Multi-User Gaps

1. **Zero In-App Authentication:** There is no `users` table, no login/signup, no session cookies, and no password/token verification. All routes (except `/api/share/:token` in Clawnify's perimeter config) assume an external Clawnify proxy enforces access. Running standalone exposes **all** API endpoints publicly.
2. **Zero Multi-User Scoping / Ownership:** None of `clients`, `workouts`, `workout_exercises`, `sessions`, or `payments` have an `owner_user_id` column. Every `GET`/`PATCH`/`DELETE` queries by `id` alone (IDOR by design in single-tenant mode).
3. **No Role-Based Access Control:** No `admin` role or server-side authorization middleware; anyone who can reach the API can read/mutate/delete all records.
4. **No Media Storage / Upload Pipeline:** `clawnify.json` sets `"storage": false`. No R2 binding, no upload-intent validation, no embed allowlist, and no private media authorization exist.
5. **Public Share Route Dependency:** `/api/share/:token` relies on `CLAWNIFY_TOKEN` and `services.clawnify.com/pdf/render`.

---

## 10. Staged Migration Plan (Recommendation: Adapt Existing Stack)

**Recommendation:** **Adapt the existing stack** (Preact + TypeScript + Tailwind v4 + Vite + Hono + D1 + R2). Do not rewrite to React/Next.js—the Vite/Preact/Hono/D1 foundation builds cleanly in 6.3s, and fixing `tsconfig.json` (`preact/compat` + `@cloudflare/workers-types`) is trivial.

1. **Phase 1 — Clean Standalone Foundation:** Remove `@clawnify/app`, `@clawnify/db`, `clawnify.json`, `clients`/`payments` UI & APIs; replace `AppNav` with GymTrack navigation; fix `tsconfig.json` so `tsc --noEmit` passes; introduce versioned `migrations/` + deterministic CLI seeding; apply GymTrack dark-first tokens.
2. **Phase 2 — Auth, Profile & Privacy:** Integrate Better Auth with D1 + Hono (after verifying `nodejs_compat` / Wrangler compatibility); add `user_profiles`, `user_settings`, owner-scoping on all user tables, admin bootstrap, and cross-user auth tests.
3. **Phase 3 — Enriched Exercise Library:** Expand `exercises` schema (`force`, `level`, `mechanic`, `category`, structured instructions, `source_payload_json`, `owner_user_id`, `visibility`), idempotent import, search/facets/favourites/custom exercises, and address image-rights mitigation.
4. **Phase 4 — Reusable Media System:** Add R2 binding, upload intents, presigned PUT/GET, completion verification, quotas, YouTube/Vimeo embed allowlist, and typed attachment tables.
5. **Phase 5 — Programs, Splits & Routine Builder:** Add `training_programs`, `program_days`, `routine_folders`, cover media, and routine prescriptions.
6. **Phase 6 — Active Workout Engine:** Add `workout_sessions`, `session_exercises` (snapshots), `workout_sets`, mobile-first logger, rest timer, autosave/IndexedDB draft recovery.
7. **Phase 7 — Progress Analytics & Body Tracking:** Strength/1RM trends, PRs, muscle-group volume, calendar, body metrics, private progress photos.
8. **Phase 8 — Admin Console & Launch Hardening:** `/admin` pages, moderation, audit logs, security headers/CSP, rate limits, export/deletion, full QA.

---

## 11. Unresolved Mismatches & Open Questions

1. **`tsconfig.json` vs `vite.config.ts` mismatch:** `vite.config.ts` aliases `react` → `preact/compat`, allowing `src/client/components/ui/*.tsx` to build under Vite, but `tsconfig.json` lacks this mapping and `@cloudflare/workers-types`, causing `tsc --noEmit` to fail out of the box.
2. **Exercise Image Licensing Mismatch:** Starter code (`README.md`, `exercise-image.ts`) labels `free-exercise-db` images as Unlicense/public domain; the brief flags that only the JSON is Unlicense and images require separate rights clearance or replacement before public launch.
3. **Better Auth + Preact + Cloudflare D1 Compatibility:** Needs a quick spike in Phase 2 to confirm Better Auth's current version works cleanly with Wrangler's `2025-04-01` `compatibility_date` and D1 adapter without pulling heavy Node-only dependencies.
4. **`workouts` vs `routines` naming:** Existing schema/API uses `workouts` and `workout_exercises` for templates. Decide in Phase 1/5 whether to keep `workouts` table/route names internally or migrate to `routines` + `routine_exercises`.
5. **Share Links:** `GYMTRACK_MASTER_BRIEF.md` defers/redesigns public share links; Phase 1 should either disable `/api/share/:token` or strip the `services.clawnify.com` PDF dependency until revocable scoped sharing is designed.
