# GYMTRACK — Product, Architecture & Implementation Brief

**Document type:** Agent-ready product requirements and technical direction  
**Working product name:** GymTrack (placeholder; validate naming/trademark before public launch)  
**Status:** Product scope confirmed; architecture decisions are recommendations pending local repository audit  
**Primary implementation environment:** Google Antigravity  
**Starter repository:** https://github.com/clawnify/OpenPersonalTraining  
**Last research review:** 26 December 2026

---

## 0. Instructions to every coding agent

Treat this document as the product source of truth. Read it before changing application code. The source repository is a starter, not a specification for the final product.

**Do not start with a wholesale rewrite.** First inspect the local checkout, document what actually exists, run the baseline build, and map the existing routes, components, API handlers, database schema, seed process, dependencies, styles, and Clawnify-specific integrations. The public GitHub repository can change; the checked-out code is authoritative for implementation work.

Do not delete or replace code until you have identified all imports, routes, API consumers, seed references, and tests that depend on it. Do not run destructive database commands against any non-local environment. Do not commit secrets, `.dev.vars`, `.env`, access tokens, or user workout/media data.

Work in small, reviewable phases. At the end of each phase:
1. Summarize files changed and why.
2. List migrations and any data impact.
3. Run the relevant typecheck, build, tests, and browser checks.
4. Report passed and failed checks honestly.
5. Stop at the phase boundary for review before starting the next major phase.

If the actual repository materially differs from this brief, do not silently improvise. Record the mismatch and recommend the least disruptive adaptation.

## 1. Product vision

GymTrack is a responsive, dark-first web application for people who want to plan strength training, learn exercise technique, log actual gym performance, and understand long-term progress. It combines:

- Hevy-style fast routine creation and set-by-set workout logging.
- Pathlete-style exercise guidance and training prescriptions.
- A substantial, searchable exercise catalogue inspired by OpenPersonalTraining's seeded exercise data.
- A reusable media library supporting external links, safe embeds, and private uploads.
- Training-program/split cover images and videos, plus exercise-specific demonstrations.
- Long-term strength, workout consistency, training-volume, and body-measurement tracking.

The product is not a personal-trainer CRM. It is not a payments, client-assignment, or trainer-scheduling system.

### Product promise

**Plan. Train. Track. Improve.**  
A user should be able to decide what to train, quickly understand how to perform each exercise, log what they actually did with minimal friction, and later see whether performance is improving.

### Primary product principles

1. **Fast in the gym:** workout logging must be usable between sets, on a phone-sized browser, with large tap targets and very little typing.
2. **Plans and results are different data:** editing a routine must never rewrite completed workout history.
3. **Private by default:** a user’s workouts, measurements, progress photos, uploaded videos, notes, and account details are private unless they deliberately share a specific item.
4. **Rich exercise data:** preserve the source exercise data and provenance; extend it instead of flattening it.
5. **Media is reusable:** the same secure media pipeline supports exercise tutorials, routine/program covers, progress photos, and future use cases.
6. **Multi-user from the beginning:** ownership and authorization are built into the schema and API, not bolted on after launch.
7. **No unnecessary complexity:** no social feed, nutrition tracker, AI coach, payments, or wearable integrations in the first release.

## 2. Confirmed product decisions

| Decision | Confirmed scope |
|---|---|
| Platform | Responsive web application |
| Audience | Multi-user application |
| Registration | Public registration; anyone can create an account |
| Privacy | Default-private account/data; user can optionally make a limited profile public |
| Routine management | Both scheduled/planned routines and flexible ad-hoc workouts |
| Exercise media | External links, permitted embeds, and uploaded files |
| Program/routine media | User can attach a cover photo or cover video when creating/editing a training split/program; routine-level media is also supported |
| Visual direction | Modern, premium, dark-first interface inspired by the earlier GymTrack concept: charcoal/black surfaces, graphite cards, restrained acid-lime accent, clean typography |
| Starter code | Adapt OpenPersonalTraining rather than blindly rebuilding it |
| Build environment | Google Antigravity with staged agent tasks and human review |

### Privacy terminology

Public registration does **not** mean public user data. New accounts and all personal records start private. A future/public profile setting controls only explicitly selected profile fields and deliberately shared programs/routines. It must never make workout history, body metrics, progress photos, personal videos, or notes public as a side effect.

The MVP may implement a profile visibility setting but should not build a social network or public activity feed. Sharing a particular routine/program must be a separate, explicit action with a revocable share link or permission. Default is private.

## 3. Starter repository assessment

Repository: https://github.com/clawnify/OpenPersonalTraining

The public README describes an early-stage personal-training/coaching application built with Preact, TypeScript, Tailwind CSS v4, Vite, Hono, and Cloudflare D1/Workers. The repository documents an exercise catalogue of 873 exercises seeded from `free-exercise-db`, a workout builder, client CRM, session scheduling, payments, and public workout-sharing links.

The documented existing data tables include:
- `clients`
- `exercises`
- `workouts`
- `workout_exercises`
- `sessions`
- `payments`

The current `exercises` schema is narrower than the full source dataset: it documents `source_id`, name, body part, target, equipment, secondary-muscle JSON, instructions, and a single image path. The current routine/template schema stores name, description, category, notes, and share token; `workout_exercises` stores order, prescribed sets, rep text, rest seconds, and notes. `sessions` are client/schedule-oriented rather than a set-by-set personal workout log.

The README says authentication and roles are provided by Clawnify, not by the application itself. Running it independently requires replacing that integration with the application's own authentication and authorization. The current product therefore must not be assumed to provide secure multi-user account ownership.

The current design file describes a Clawnify-dependent white-surface/ink design system and a coral accent (`#DF3656`). Replace the design direction with GymTrack's dark-first system; do not carry through Clawnify layout assumptions or platform components that cannot run independently.

### Repository facts to verify locally before implementation

The public source files and their dependencies may change. Before coding, inspect and record:
- `package.json`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`
- `wrangler.toml` and any Cloudflare bindings/configuration
- `vite.config.ts`, `tsconfig.json`, `index.html`
- `src/server/schema.sql` and all seed/import scripts
- all files under `src/client` and `src/server`
- every import from `@clawnify/app` and `@clawnify/db`
- all references to Clawnify auth, `user(c)`, `members(env)`, `hasRole`, public routes, and app shell
- existing API route definitions and OpenAPI output
- the image URL helper and exact source commit used for exercise images
- build, dev, lint, test, and deployment commands

Do not assume README statements accurately describe every current source implementation detail. Verify with the checked-out code.

## 4. Keep / adapt / remove / add matrix

| Existing capability | Decision | Required outcome |
|---|---|---|
| Seeded exercise catalogue | KEEP + EXPAND | Preserve stable source IDs and all useful source fields; enrich schema and search |
| Exercise filters/search | KEEP + IMPROVE | Add equipment, primary/secondary muscle, body part, movement type, difficulty, tags, and favourites |
| Exercise instructions | KEEP + IMPROVE | Structured technique steps, setup, execution, breathing, common mistakes, cues, alternatives |
| Exercise demonstration images | AUDIT + ADAPT | Retain only assets with acceptable rights; add multiple image/video references |
| Workout builder | KEEP + REDESIGN | Reusable routines, folders, split/program composition, prescriptions, supersets, ordering |
| `workout_exercises` | ADAPT | Keep as routine prescription rows if migration path is safe; add planned set detail as needed |
| Client CRM | REMOVE | No trainer-managed clients in product scope |
| Client assignment | REMOVE | No coach-to-client assignment workflow |
| Payments/ledger | REMOVE | Not relevant to personal workout tracking |
| Trainer appointment scheduling | REMOVE/REPLACE | Replace with user's workout calendar and optional planned training days |
| Client sessions | REPLACE | Build user-owned workout sessions and actual performed-set records |
| Trainer revenue dashboard | REMOVE | Replace with fitness dashboard and analytics |
| Public share links | DEFER/REDESIGN | If retained later, only explicit, revocable, scoped sharing of a selected routine/program; never expose private records |
| Clawnify app shell/auth/role dependencies | REMOVE + REPLACE | Standalone app shell, public registration, session management, roles, and authorization |
| Clawnify database wrapper | AUDIT + REPLACE if needed | Use direct D1/Drizzle/native queries or another supported layer; avoid an unnecessary platform dependency |
| Existing Preact UI components | SELECTIVELY KEEP | Reuse only after checking accessibility, coupling, design fit, and maintainability |
| Existing Tailwind setup | KEEP + REDESIGN | Build design tokens for dark-first GymTrack theme |
| Existing Hono API | KEEP + EXTEND | Add auth, ownership checks, workout execution, media, admin and analytics endpoints |
| Existing D1 schema | MIGRATE | Use versioned migrations; do not destructively replace a populated database |

Do not delete the old client/payment code before verifying that it has no shared utilities or imports needed by the application. Remove feature modules in a dependency-aware sequence.

## 5. Users, roles, privacy, and admin

### Roles

**Guest**
- Can access landing, sign-up, sign-in, password reset, and optionally browse the global exercise catalogue.
- Cannot read or write personal workout data.

**Registered user**
- Can create/edit/delete their own programs, routines, workout sessions, sets, measurements, progress photos, personal exercises, and uploaded media.
- Can attach global catalogue exercises to routines.
- Can choose private/public profile visibility, but only specifically selected public fields are exposed.
- Cannot edit global catalogue records or another user's records.

**Platform admin**
- Can manage the global exercise catalogue and its canonical reference media.
- Can manage import/sync jobs, review reported content, suspend abusive accounts, review platform/storage metrics, and inspect admin audit logs.
- Cannot casually browse all users' private workout history, measurements, progress photos, or videos. Private user data access should be prohibited by default; any exceptional support/legal access requires narrow scope, explicit reason, and audit logging.

### Admin console

Create a protected `/admin` area. The first release needs a small, operational admin console, not a full enterprise back office.

Admin pages:
1. **Overview:** user count, exercise count, upload count/storage usage, reported media count, system health.
2. **Exercise catalogue:** search, add/edit/archive global exercises; manage canonical exercise metadata and reference media; view dataset provenance.
3. **Media moderation:** review reported public/global media, block/remove unsafe or infringing content, and inspect upload status. Do not expose unreported private media by default.
4. **Users:** search accounts, view account status, suspend/reactivate, revoke sessions when supported, and review aggregate usage. Never allow admin role assignment from public signup.
5. **Storage/limits:** configurable per-user upload limits, accepted file types, maximum file sizes, and platform storage usage.
6. **Audit log:** who performed a privileged action, when, what target was changed, and why.

Admin provisioning must be secure. Bootstrap the first admin via a one-time server-side script/CLI or a secret-protected environment setting; never let a client request set its own role to `admin`. Keep the role check on the server for every admin endpoint, not just in the UI.

Users can create personal custom exercises. These should be private to their owner initially. A future “submit to global library” workflow may let an admin review and promote a custom exercise; it is not required for MVP.

## 6. Product information architecture

Primary app navigation:

1. **Dashboard** — today's planned workout, start workout, weekly activity, recent PRs, last workout, quick access.
2. **Programs** — training splits/programs and their scheduled days.
3. **Routines** — reusable individual workout templates, folders, builder, duplication and archive.
4. **Exercises** — searchable global and personal library, details, video/media, favourites.
5. **History** — completed/in-progress sessions, session detail, calendar.
6. **Progress** — strength charts, volume, PRs, frequency, muscle-group sets, body metrics.
7. **Profile & Settings** — personal profile, privacy, units, preferences, media storage usage, account controls.
8. **Admin** — visible only to admins.

Navigation can be adapted to the existing app's routing approach. Keep the top-level information architecture consistent.

## 7. Core domain concepts — do not confuse them

These are separate concepts and must be separate entities or clearly separated models:

- **Exercise:** canonical movement information (e.g., Incline Dumbbell Press).
- **Routine:** a reusable single-session template (e.g., Push A) containing ordered exercises and prescriptions.
- **Training program / split:** a container or schedule composed of days/routines (e.g., 6-day PPL split). It may have a cover image/video, goals, duration, and description.
- **Program day:** an ordered training day in a program (e.g., Monday — Push A); it may point to a routine or represent a rest day.
- **Workout session:** an actual workout occurrence started by a user, optionally from a routine/program day or started empty.
- **Session exercise:** an exercise actually performed in a session. It should preserve a snapshot of the displayed name/important details so historical records remain readable if the global exercise catalogue is later edited.
- **Workout set:** an individual actual set record: weight, reps, set type, RIR/RPE and completion state.
- **Media asset:** an external URL/embed or an uploaded file with metadata and access policy. It may be attached to an exercise, program, routine, or progress record.

### Planned vs actual data rule

The routine says what the user intended to do. The session says what the user actually did. When a session begins, copy/snapshot the routine's ordered exercise prescriptions into session-exercise records. Actual weight/reps are saved only to session sets. Editing the routine later must not change previous sessions. A user may add, skip, reorder, or substitute exercises during a session without modifying the underlying routine unless they explicitly choose “update routine from this session.”

## 8. Exercise library requirements

### Import strategy

Use the OpenPersonalTraining seeded exercise catalogue as a starting point. Its README documents 873 exercises from `yuhonas/free-exercise-db`. The upstream exercise JSON dataset is released under the Unlicense/public-domain dedication. However, the upstream maintainers explicitly warn not to assume the exercise images are public domain. The agent must audit image rights before redistributing them in a public or commercial-facing application.

**Do not throw away fields.** Inspect the full upstream JSON shape and store/import all useful attributes, not just the current application's limited columns. Keep a copy of source provenance and preferably the raw source JSON payload so later schema changes do not require re-fetching or losing attributes.

Potential exercise fields (normalize fields used in search; preserve source payload for the rest):
- stable internal ID (UUID/ULID)
- source/provider and source ID
- name and optional display override
- aliases/search terms
- body part / muscle group
- primary target muscle
- secondary muscles (structured array)
- equipment (structured array if source allows multiple)
- movement pattern / mechanics (push, pull, squat, hinge, carry, rotation, etc.)
- force type (push/pull/static if present)
- category (strength, mobility, cardio, warm-up, etc.)
- difficulty/level
- instructions as ordered steps
- setup cues, execution cues, breathing cues
- common mistakes and coaching notes (curated extension fields)
- image references (only if rights reviewed)
- source attribution, license, source dataset version, imported timestamp
- visibility and ownership fields for custom exercises

Exercise search/filter:
- text search with pagination
- primary/secondary muscle filters
- equipment filters
- body-part filters
- movement-pattern and difficulty filters
- global vs personal custom library
- favourites
- recent exercises

Exercise detail page:
- title and target-muscle chips
- main tutorial media area
- equipment and difficulty metadata
- structured step-by-step instructions
- setup / execution / breathing / common mistakes sections
- secondary muscles
- alternatives/substitutions
- personal notes and personal media (private)
- training history for this user (only their own sessions)
- add to routine / start exercise action

Global catalogue data should be read-mostly for ordinary users. Admins curate global records. Personal custom exercise records are owned by a user. Avoid duplicate exercise names through a useful duplicate-warning/search step, not a hard prohibition on similar names.

## 9. Media system — one reusable implementation

### Supported media source types

Every media attachment must support:

1. **External link:** store a URL and open it externally. Do not assume every link can be embedded.
2. **Safe embed:** support an explicit provider allowlist, initially YouTube and Vimeo if the agent verifies the providers' current embed requirements. Parse and validate the provider/video ID; generate embed URLs internally. Never accept arbitrary iframe HTML from a user.
3. **Uploaded file:** user uploads an image or video to object storage. The relational database stores metadata and object keys only, not the binary payload.

A media record should also store a user-facing title/caption, thumbnail (where applicable), media type, source type, visibility, owner, status, timestamps, and the relationship/role for where it is displayed.

### Media use cases

- Exercise tutorial: one or many reference videos/images.
- Exercise personal technique recording: user-private video(s), optionally attached as personal-only media on their own exercise detail page.
- Program/split cover: optional cover image or video shown on the program card and program detail page.
- Routine cover: optional image/video for an individual workout template.
- Progress photo: private image attached to a dated body-progress entry.
- Future session attachment: optional post-workout clip or note; defer unless it fits cleanly.

Support both an image and a video where the UI allows multiple attachments; define one primary cover asset and optional gallery assets. Do not force users to upload a cover.

### Storage architecture

**Recommended first choice:** Cloudflare R2 for uploaded images and basic video files, with Cloudflare D1 storing metadata. This matches the starter repository's Cloudflare direction. Do not put video/image binaries inside D1/SQLite. D1 has a documented 2 MB maximum for a BLOB or row, which is inappropriate for media storage. R2 is object storage; D1 stores ownership, object key, size, type, privacy, and relationships.

Implementation pattern:
1. Authenticated client requests an upload intent from Hono API.
2. Server checks account ownership, allowed MIME type, configured file-size limit, account quota, entity attachment permission, and requested visibility.
3. Server generates a random object key and a short-lived presigned R2 PUT URL. Never expose the R2 secret/access key to the browser.
4. Browser uploads directly to R2 using the signed URL, with progress and cancellation UI.
5. Browser calls an authenticated completion endpoint.
6. Server verifies object existence/metadata (HEAD), ownership, size, and expected content type; then marks the media record ready.
7. Attach media using typed relationship endpoints/tables.
8. For private reads, serve through an authorized Worker endpoint or issue a short-lived presigned GET URL after checking owner/visibility. Do not make the bucket public for private user uploads.
9. On deletion, remove relationships, mark the media record pending deletion, remove the object, then finalize the record. Handle orphan cleanup.

R2 bucket should remain private by default. A public custom domain/bucket should only be used for intentionally public canonical assets after a separate access-control review. Private progress photos and personal videos must never be served from a public URL.

### File safety and quotas

- Maintain configurable limits, not magic numbers scattered through the UI.
- MVP suggested starting limits: images up to 10 MB; videos up to 100–200 MB; configure per-account total quota (for example, 500 MB or 1 GB) in environment/admin settings and tune after cost testing.
- Accept a conservative list of formats (JPEG, PNG, WebP for images; MP4/H.264 and WebM for videos initially). Verify actual file signature/content where practical; do not trust client MIME type alone.
- Generate random object keys; sanitize display filenames; prevent path traversal.
- Enforce rate limits and per-user upload quotas.
- Record upload status: pending, uploading, processing/verification, ready, failed, blocked, deleted.
- Provide retry, cancel, and failed-upload cleanup.
- Do not allow public access to private objects through guessable object keys.
- Include a future scanning/moderation hook; do not claim malware scanning exists unless implemented.
- Keep original uploads private unless the owner deliberately attaches them to an explicitly public item.

### Video playback and future video hosting

R2 is suitable for storing and delivering basic video files, but it is not a video transcoding/adaptive-streaming service. For MVP, support browser playback for accepted formats and test range requests/seek behavior on target browsers. If the product later needs reliable large uploads, adaptive bitrate HLS/DASH, automatic thumbnails/transcoding, or high-scale video playback, evaluate Cloudflare Stream. Stream direct creator uploads can issue user-specific upload URLs without exposing an API token; its direct-upload guidance distinguishes basic POST and TUS for large/unreliable uploads. Stream has a separate storage/delivery pricing model, so do not silently introduce it into the MVP or promise unlimited free video hosting.

### Embed safety

- Start with a strict provider allowlist (e.g. YouTube and Vimeo).
- Parse known URL forms; store provider and video ID separately from the normalized URL.
- Generate the embed URL in trusted application code.
- Use sandbox/referrer settings and a privacy-conscious embed variant where supported.
- Never render raw user-provided iframe/script/HTML.
- Never fetch arbitrary user URLs from the server (avoid SSRF). External links should open directly in a new tab with safe `rel` attributes.
- Provide a thumbnail and fallback link when embed playback is blocked.

## 10. Routine, program, and split builder

### Program/split builder

Users can create multiple named programs/splits, for example:
- Push / Pull / Legs — 6 days
- Upper / Lower — 4 days
- Full Body — 3 days
- Custom split

Program fields:
- name, description, goal, intended duration, difficulty, tags
- optional cover image/video
- owner and privacy/visibility
- ordered program days
- weekly repeat/rotation settings where appropriate
- active/archived status

Program day fields:
- label (e.g. Push A, Pull B, Legs)
- position/day number
- optional weekday assignment
- linked routine template (or rest day)
- notes and optional day-specific media if warranted

Do not assume every user trains on fixed weekdays. Support day order/rotation independently of weekday, with optional weekday labels.

### Routine builder

A routine is an individual workout template. It needs:
- name, description, target muscle groups, optional cover image/video
- exercise search and insertion from global or user library
- reorder by drag/drop plus accessible move controls
- per-exercise planned sets and rep range/scheme
- optional target weight (not required)
- rest time
- RIR/RPE target (optional)
- notes/cues
- superset/circuit grouping
- duplicate routine, add to folder, archive, delete with confirmation
- preview and estimated duration only if the estimate is clearly labeled

Support flexible rep schemes such as `8–12`, `AMRAP`, or timed `30s`, but keep actual completed reps numeric where possible. Use separate set prescriptions if different sets have different targets. Do not overload one free-text field with data needed for analytics.

### Flexible workout

The user can start an empty workout without choosing a routine. They can add exercises from the catalogue, log sets, rearrange session exercises, and save it as a new routine optionally after completion.

## 11. Active workout experience — highest priority UX

This is the primary in-gym workflow. Build it mobile-first even though the product is a web app.

Required behaviors:
- Start from a routine/program day or start empty.
- Create an in-progress session immediately.
- Show prior performance for the same exercise when available.
- Show exercise tutorial/media access without losing the workout state.
- Add/remove/reorder/replace exercises during the session.
- Add/remove sets.
- Log weight, reps, RIR/RPE, set type, and optional notes.
- Mark a set complete with one obvious control.
- Support warm-up, working, drop, failure, and other set types as an extensible enum.
- Rest timer with configured duration, start/pause/skip controls, and optional sound/vibration only after browser permission.
- Autosave after edits; show clear saving/saved/error state.
- Prevent accidental loss on refresh/navigation.
- Allow session pause/resume.
- Finish workout and show summary (duration, exercises, sets, volume where meaningful, PRs).
- Allow abandoning/deleting an incomplete session with confirmation and clear data consequences.

### Data capture per completed set

Minimum fields:
- set index/order
- set type (warm-up, working, drop, failure, etc.)
- actual weight as decimal; weight unit (kg/lb)
- reps (integer; optional for timed work)
- duration seconds for timed/isometric work where relevant
- completed flag and completion timestamp
- optional RIR and/or RPE
- optional rest seconds and set note

Design for future support of bodyweight, assisted, unilateral/per-side, machine-specific, and distance-based exercises. Do not let those future needs block a clean MVP, but avoid a schema that makes extension impossible.

### Offline resilience

At minimum, preserve an in-progress session in browser storage (IndexedDB preferred) and reconcile it with the API when connection returns. Never treat local storage as the long-term source of truth. Clearly handle conflict cases; avoid silently overwriting server records. If true offline-first sync is too large for MVP, first guarantee autosave and recoverable drafts, then add full offline sync as a staged enhancement.

## 12. Progress and analytics

MVP analytics:
- exercise history (date, sets, reps, weight)
- strength trend per exercise
- estimated one-rep max trend, clearly labeled as estimate and using a documented formula
- personal records (highest weight, best rep performance, volume PR where meaningful)
- total workout sessions per week/month
- total working sets by muscle group/week (based on exercise muscle metadata; make attribution explainable)
- total volume per session/week where calculation is meaningful
- body weight and measurements over time
- calendar with completed workouts and missed/planned days

Analytics principles:
- Show the time range and units.
- Let users change kg/lb display preference while storing a consistent canonical unit or explicitly storing unit per record.
- Don't compare unlike exercise variations as if identical.
- Exclude warm-up sets from working-volume totals by default, but allow the user to inspect them.
- Make PR definitions explicit.
- Avoid medical claims, body-fat certainty, or training prescriptions presented as authoritative health advice.

Body measurements:
- body weight
- chest, waist, hips (optional), upper arm, forearm, thigh, calf
- optional body-fat estimate with source/method recorded; do not treat consumer scale estimates as precise
- dated progress photos, always private by default

## 13. Recommended data model (logical target)

This is the target domain model. The implementation agent must reconcile it with existing schema and use versioned migrations. Avoid a giant destructive schema replacement.

### Authentication and profiles
- `user` / `session` / `account` / `verification` (or equivalent) — generated/managed by selected auth library.
- `user_profiles`: user_id, display_name, avatar_media_id, bio (optional), profile_visibility (`private`/`public`), default_weight_unit, timezone, created_at, updated_at.
- `user_settings`: user_id, theme preference (dark default), rest timer preference, units, notifications, privacy controls.

### Exercises
- `exercises`: id, owner_user_id nullable, source, source_id, name, normalized_name, body_part, primary_target, secondary_muscles_json, equipment_json, movement_pattern, mechanics, force_type, difficulty, category, instructions_json, source_payload_json, provenance/license fields, visibility, created_at, updated_at, archived_at.
- Global seeded catalogue rows have no user owner and are managed by admins. User custom exercises have owner_user_id and private visibility unless deliberately shared.
- Add search indexes for source ID, name, body part, target, equipment, owner, and visibility.

### Programs and routines
- `training_programs`: id, owner_user_id, name, description, goal, duration_weeks, difficulty, tags_json, cover_media_id nullable, visibility, status, created_at, updated_at.
- `program_days`: id, program_id, label, position, weekday nullable, routine_id nullable, is_rest_day, notes.
- Keep existing `workouts` as the routine/template table if that minimizes risky refactoring; otherwise migrate to `routines` only after mapping all code. A routine should have owner_user_id, name, description, target_muscles, cover_media_id nullable, folder_id nullable, visibility, timestamps and archive state.
- `workout_exercises` (or `routine_exercises`): id, routine_id/workout_id, exercise_id, position, planned_sets, rep_scheme, rest_seconds, target_weight nullable, target_rir/rpe nullable, notes, superset_group, timestamps.
- If different set prescriptions are needed per set, add `routine_exercise_sets` rather than encoding all prescription logic into a string.
- `routine_folders`: id, owner_user_id, name, position, timestamps.

### Actual sessions
- `workout_sessions`: id, owner_user_id, routine_id nullable, program_day_id nullable, title, status (`in_progress`/`completed`/`abandoned`), started_at, ended_at, duration_seconds, notes, created_at, updated_at.
- `session_exercises`: id, session_id, exercise_id nullable, exercise_name_snapshot, exercise_metadata_snapshot_json (optional), source_routine_exercise_id nullable, position, notes, substituted_from_exercise_id nullable.
- `workout_sets`: id, session_exercise_id, set_order, set_type, actual_weight, weight_unit, reps, duration_seconds, rir, rpe, completed, completed_at, rest_seconds, notes.
- Use snapshots for historical exercise labels and prescriptions; don't rely on mutable live catalogue names alone.

### Media
- `media_assets`: id, owner_user_id nullable for admin-managed canonical asset, media_type (`image`/`video`), source_type (`upload`/`external_link`/`embed`), provider, normalized_external_url, provider_media_id, storage_provider, object_key, original_filename, mime_type, file_size_bytes, width, height, duration_seconds, thumbnail_media_id nullable, title, caption, visibility, status, created_at, updated_at, deleted_at.
- Add typed relationship tables such as `exercise_media`, `program_media`, `routine_media`, and `progress_photos`. Typed tables preserve referential integrity better than a generic unvalidated `(entity_type, entity_id)` pair.
- `exercise_media`: exercise_id, media_asset_id, role (`tutorial`/`form_reference`/`thumbnail`/`personal_note`), position, created_by_user_id, is_primary.
- `program_media` and `routine_media`: attach cover/gallery items with role and order. Cover may also be stored as `cover_media_id` on parent for simple reads, but ensure deletion/attachment integrity.
- `progress_photos`: user_id, media_asset_id, taken_at, body_area, notes; always private.

### Governance / admin
- `admin_audit_logs`: actor_user_id, action, target_type, target_id, reason, metadata_json, created_at.
- `content_reports` (MVP or early follow-up): reporter_user_id, media_asset_id/exercise_id, reason, status, reviewed_by, reviewed_at.
- Do not store videos as BLOBs in D1.

### Schema rules
- Every user-owned row has an owner/user foreign key and appropriate index.
- Every API query for user data scopes by authenticated user ID on the server.
- Foreign keys and uniqueness constraints are explicit.
- Use UTC timestamps; render in the user's timezone.
- Keep migrations separate from seed/import data.
- Seed/catalogue import must be idempotent and keyed by stable source IDs.
- Never rewrite workout history during routine edits or exercise metadata import updates.

## 14. Backend/API expectations

Use the existing Hono API pattern if it remains appropriate. Use schema validation (Zod or equivalent) at API boundaries. Centralize auth middleware and ownership checks.

Representative API groups (actual naming can follow repository conventions):

**Auth/profile**
- sign-up, sign-in, sign-out, current session, email verification, password reset
- GET/PATCH `/api/profile`
- PATCH `/api/profile/privacy`

**Exercise catalogue**
- GET `/api/exercises` with search/filter/pagination
- GET `/api/exercises/:id`
- GET `/api/exercises/facets`
- POST/PATCH/DELETE `/api/my-exercises` (owner-scoped)
- Admin CRUD under `/api/admin/exercises`

**Programs/routines**
- CRUD `/api/programs`
- CRUD `/api/programs/:id/days`
- CRUD `/api/routines` (or existing `/api/workouts` retained as compatible route)
- add/edit/remove/reorder routine exercises
- duplicate routine/program

**Workout execution**
- POST `/api/workout-sessions` (from routine/program day or empty)
- GET `/api/workout-sessions/:id`
- PATCH session state/metadata
- POST/PATCH/DELETE session exercises
- POST/PATCH/DELETE workout sets
- POST `/api/workout-sessions/:id/complete`
- GET `/api/history` and `/api/exercises/:id/history`

**Media**
- POST `/api/media/upload-intents`
- POST `/api/media/:id/complete`
- GET `/api/media/:id/access` (authorize and issue short-lived access or stream through Worker)
- PATCH `/api/media/:id`
- DELETE `/api/media/:id`
- POST/DELETE typed attachment relationships for exercise/program/routine/progress photo
- Admin moderation endpoints under `/api/admin/media`

**Progress**
- GET `/api/progress/overview`
- GET `/api/progress/exercises/:id`
- GET `/api/progress/muscle-volume`
- CRUD `/api/body-metrics`
- CRUD `/api/progress-photos`

**Admin**
- users, global exercise catalogue, reports, storage metrics/config, audit logs

API requirements:
- Derive user ID from a verified server-side session, never from a request body as proof of identity.
- Validate every request and response shape where practical.
- Paginate list endpoints.
- Use consistent error format and useful status codes.
- Rate-limit public signup/login, upload-intent creation, and sensitive endpoints.
- Return only fields the caller is authorized to see.
- Do not leak whether another user's private resource ID exists; use consistent 404/403 strategy.
- Keep `/api/openapi.json` current if the current project uses OpenAPI generation.

## 15. Recommended technical direction

### Preserve the existing stack initially

Preferred starting point after repo audit:
- Frontend: Preact + TypeScript + Vite
- Styling: Tailwind CSS v4, GymTrack tokens and reusable components
- Backend: Hono + TypeScript
- Relational data: Cloudflare D1 (SQLite)
- Uploaded media: Cloudflare R2
- Hosting: Cloudflare Workers/Pages or the currently supported Workers/Vite deployment pattern used by the repo
- Validation: current Zod/OpenAPI approach if it works with the selected API structure

Do not migrate to React/Next.js merely because it is familiar if the existing Preact application can be cleanly adapted. A framework migration is justified only if the repo audit identifies a concrete blocker.

### Authentication recommendation

Evaluate **Better Auth with Cloudflare D1 + Hono** as the first option for public registration, email/password login, sessions, verification, and account recovery. Better Auth documents native D1 support and Cloudflare Worker setup. Confirm current version compatibility with the repository's Wrangler compatibility date and Node.js compatibility requirements before locking it in. If Better Auth integration proves unsuitable, compare a hosted auth provider; do not invent a bespoke password/session system.

Authentication requirements:
- secure password hashing handled by a mature auth library
- HTTP-only secure cookies for browser sessions
- correct SameSite, CSRF/origin protection, and production HTTPS
- email verification before high-risk actions (uploads, public sharing, admin promotion)
- password reset/recovery
- sign-out and session revocation
- brute-force protection/rate limiting
- secure secret management through Wrangler secrets/environment config
- server-side role checks and user scoping

### D1 and R2

D1 is the structured metadata database. R2 is binary object storage. R2 presigned URLs are appropriate for browser-to-storage uploads without exposing storage credentials. D1 documented limits include a 2 MB maximum BLOB/row, another reason not to store media binaries in D1. Keep the R2 bucket private and use application authorization for private objects.

### Avoid premature migration

Do not add Firebase, Supabase, PostgreSQL, Redis, or another framework unless the audit finds a real requirement that the current Cloudflare-based architecture cannot satisfy. Keep the first release operationally simple.

## 16. Visual design system

### Art direction

Recreate the visual direction of the earlier GymTrack concept: premium gym/strength-tracking dashboard, dark charcoal surfaces, subtle borders, generous spacing, crisp typographic hierarchy, lime/acid-green accent. It should feel focused, energetic, precise, and modern—not like a generic admin panel or a neon gaming UI.

Suggested initial design tokens (tune after visual review):

```css
:root {
  --app-bg: #0B0F0C;
  --surface-1: #111713;
  --surface-2: #171F19;
  --surface-3: #202A22;
  --border: #29342C;
  --text-primary: #F3F7F1;
  --text-secondary: #A5B0A6;
  --text-muted: #78847A;
  --accent: #C2F36B;
  --accent-hover: #B0E451;
  --accent-ink: #17200F;
  --success: #75D69A;
  --warning: #F2C36B;
  --danger: #F07878;
}
```

The accent should be used selectively for primary actions, active navigation, selected states, and key progress indicators. Do not make every border, chart, card, or heading neon green. Use readable contrast and visible focus rings.

### Layout

- Desktop: left navigation rail/sidebar, compact top header, content canvas with sensible max width, responsive two/three-column card layout.
- Tablet: collapsible sidebar or compact navigation.
- Mobile: bottom navigation or compact menu, full-width routine/session views, large controls.
- Active workout view: prioritize set logging over decoration; no deep navigation needed to mark a set complete.
- Exercise detail: large video/image panel, structured instructions, metadata chips, personal notes.
- Program detail: cover media, program description, days/routines, progress/active state.

### Component language

- Rounded but not excessively pill-shaped cards.
- Subtle one-pixel borders; avoid heavy shadows.
- Strong contrast between canvas and cards.
- Typography such as Inter or Geist; use existing fonts if already bundled and licensed.
- Small uppercase overlines only for metadata, not large blocks of uppercase copy.
- Accessible icon buttons with tooltips/labels.
- Consistent empty/loading/error states.
- Skeletons for content loading; avoid layout jumps.
- Use responsive image/video aspect ratios; never force cover videos to autoplay with sound.

### Required screens for initial design pass

1. Sign-up/sign-in.
2. Dashboard.
3. Exercise library/search.
4. Exercise detail with media and instructions.
5. Program/split card grid and detail.
6. Program builder with cover upload/link/embed.
7. Routine builder.
8. Active workout logger (mobile first).
9. Workout completion summary.
10. History/calendar.
11. Progress dashboard.
12. Body metrics/progress photos.
13. Settings/privacy/storage.
14. Admin overview/catalogue/media review.

## 17. Non-functional requirements and security

### Authorization
- All user-owned objects must be checked on every read/write API call.
- Never trust a supplied `user_id`, owner ID, role, visibility, or media object key from the browser.
- Add tests that attempt to access another user's routine, session, set, media asset, body measurement, and progress photo.
- Enforce ownership both in service/repository layer and endpoint middleware where appropriate.
- Default media and record visibility to private.
- Public routes must be explicitly allowlisted.

### Upload security
- Short-lived upload URLs scoped to one object and one operation.
- Private R2 bucket for personal files.
- Validate file type and size on server; verify upload after completion.
- No public listing or guessable object keys.
- Rate limit upload intents and enforce quotas.
- Use CORS restricted to the actual app origin(s).
- Do not render raw user-generated HTML/iframe content.

### General
- Validate inputs with Zod (or existing validation layer).
- Escape/sanitize user-generated text at rendering boundaries.
- Apply security headers and sensible CSP; permit only required media/embed domains.
- Log errors without passwords, tokens, signed URLs, private URLs, or personal workout content.
- Back up database and document restore procedure.
- Keep secrets out of source control.
- Add data export and account deletion design before public launch. Account deletion must remove user-owned database records and objects or explicitly document retention/legal hold behavior.
- Accessibility: keyboard navigation, focus indicators, semantic labels, contrast, reduced motion.
- Performance: paginate exercise library and history, lazy-load media, avoid loading every video thumbnail at once.

## 18. Development phases and acceptance criteria

### Phase 0 — Repository audit (NO PRODUCT CODE CHANGES)
Deliver `docs/REPO_AUDIT.md` containing:
- exact source tree and entry points
- framework/runtime/dependency inventory
- current frontend routes/screens/components
- backend routes and OpenAPI contract
- complete current schema and migration/seed strategy
- every Clawnify dependency and its replacement requirement
- exercise import/data shape/image source and licensing notes
- current design tokens and component reuse opportunities
- baseline commands and results (`pnpm install`, dev, build, typecheck/tests if available)
- risks, unknowns, proposed migration order
- recommendation: adapt existing stack or justify a migration

**Acceptance:** audit is complete, baseline is reproducible, no tracked product source files have been changed. If dependencies need install artifacts/lock changes to run, document before editing.

### Phase 1 — Clean standalone foundation
- Fork/clone into the user's own Git repository and create a feature branch.
- Remove Clawnify-only runtime coupling in a controlled way.
- Establish standalone app shell and API runtime.
- Add versioned D1 migrations and deterministic local seed/import process.
- Replace old branding with GymTrack theme tokens.
- Keep exercise catalogue and routine builder functioning during refactor.

**Acceptance:** app starts locally without Clawnify; existing exercise catalogue still loads; build/typecheck pass; no client/payment screens remain in primary navigation; data migration documented.

### Phase 2 — Authentication, profile, and privacy
- Add public sign-up/sign-in/sign-out, verification/recovery, session handling.
- Add profile/settings and private-by-default visibility.
- Add admin role bootstrap and server-only role middleware.
- Add ownership to user-created data and API scoping.

**Acceptance:** two separate test users cannot read or mutate each other's data; guest cannot use private APIs; user cannot self-assign admin; admin route is server-guarded.

### Phase 3 — Exercise catalogue expansion
- Import complete approved JSON data idempotently.
- Preserve source IDs, provenance, source payload, muscles, equipment, instructions, and any other useful fields.
- Audit/replace exercise images where rights are uncertain.
- Add exercise detail, search, filtering, custom exercises and favourites.

**Acceptance:** import is repeatable without duplicates; data completeness checks pass; source/license details are recorded; exercise filters and detail pages work.

### Phase 4 — Shared media platform
- Add media metadata schema and typed relationships.
- Add external-link and allowlisted embed support.
- Add R2 upload-intent, direct upload, completion, private read, delete and cleanup flow.
- Add image/video selection for exercise pages and program/routine covers.
- Add quota and file validation.

**Acceptance:** all three source types work; private uploaded asset is inaccessible to a second user; invalid type/oversized file fails; upload progress/error/retry works; program cover persists after refresh; no binary media is stored in D1.

### Phase 5 — Program, split, routine builder
- Add programs, ordered days, optional rest days and routine links.
- Add routine folders, builder, reorder, supersets, prescriptions, media covers.
- Add flexible empty-workout entry point.

**Acceptance:** user can build and edit a split, create reusable routines, add exercises, reorder, set prescriptions, attach cover media, and schedule/rotate training days.

### Phase 6 — Workout execution engine
- Add workout sessions, session exercises and per-set records.
- Add previous performance, quick logging, autosave, rest timer, pause/resume, completion summary.
- Add session snapshot behavior and optional save-as-routine workflow.

**Acceptance:** user can complete an entire routine on desktop/mobile; actual records persist; routine edits do not alter history; reload/network interruption does not silently lose a session.

### Phase 7 — Progress and body metrics
- Add exercise history, charts, estimated 1RM, PRs, training frequency, muscle-group volume, body metrics and private progress photos.

**Acceptance:** values are derived from actual set records; chart units and formulas are labelled; warm-ups are handled consistently; private photos cannot be accessed cross-account.

### Phase 8 — Admin and launch hardening
- Complete admin exercise/media/user/storage/audit screens.
- Add report flows, account export/delete design, operational logs, backup/restore procedure.
- Complete accessibility, responsive, browser, security and performance review.

**Acceptance:** admin operations audited; default privacy verified; public profile only reveals selected fields; no critical cross-account access path; production configuration documented.

## 19. Required tests

At minimum, create unit/integration/E2E coverage for:

**Authentication and privacy**
- signup, duplicate email, verification, login, logout, password reset
- guest route protection
- user A vs user B ownership tests for every user-owned resource
- private vs public profile serialization
- admin-only route protection and role bootstrap

**Exercise catalogue**
- import idempotency and stable source IDs
- search/filter combinations and pagination
- user custom exercise ownership
- archived/unavailable exercise remains visible in old session snapshots

**Routines/programs**
- add/reorder/remove exercises
- program day scheduling/order/rest-day behavior
- routine duplication
- cover media attachment and removal
- routine edit after completed session does not mutate history

**Workout execution**
- create from routine and create empty session
- sets with kg/lb, reps/timed work, RIR/RPE, set type
- add/substitute/reorder exercises mid-session
- autosave, pause/resume, completion, abandoned state
- previous performance and PR calculation

**Media**
- invalid provider rejected; arbitrary iframe HTML rejected
- upload intent requires authenticated owner
- expired/used upload URL behavior handled
- size/type/quota enforcement
- cross-user private media access denied
- object deletion/orphan cleanup
- public/global exercise media remains separate from private uploads

**Admin**
- user cannot create/promote admin role
- admin changes produce audit log
- admin cannot read private user records through normal admin APIs

## 20. Antigravity working method

Use Antigravity because this project is multi-step and benefits from codebase inspection, terminal execution, browser verification, visual review, and multiple task-specific agents. Antigravity's current documentation describes agents working across editor, terminal, and browser, with artifacts/implementation plans and reviewable diffs. Use those capabilities as review aids, not as permission to let an agent rewrite the entire repository unsupervised.

Recommended setup in the project root:
- `GYMTRACK_MASTER_BRIEF.md` — this full product specification.
- `AGENTS.md` — short, always-on project guardrails and pointers to this brief.
- `.agents/rules/architecture-and-security.md` — persistent technical invariants.
- `.agents/skills/repo-audit/SKILL.md` — repository reconnaissance workflow.
- `.agents/skills/db-migrations/SKILL.md` — safe migration workflow.
- `.agents/skills/media-upload/SKILL.md` — upload/embed security workflow.
- `docs/REPO_AUDIT.md` — generated by Phase 0.
- `docs/DECISIONS.md` — decisions and deviations.

Prefer persistent rules for invariants and skills for repeatable procedures. Current Antigravity documentation has moved away from relying on legacy IDE workflows; treat skills as the reusable multi-step mechanism and rules as persistent instructions.

### Multi-agent division (after Phase 0 only)

Agents can work in parallel on isolated tasks after the architecture and data contracts are agreed. Do not allow two agents to edit the same schema, auth middleware, or shared component files simultaneously.

- **Product/UI agent:** route map, wireframes, dark theme tokens, reusable UI components; no schema/API changes until contract is approved.
- **Backend/data agent:** D1 migrations, domain services, Hono routes, ownership tests.
- **Media agent:** R2 upload lifecycle, embed validation, typed attachment APIs; coordinate table contracts with backend agent.
- **QA/reviewer agent:** independent test plan, cross-user authorization attempts, browser screenshots, regression review; should not edit production code unless assigned a fix.

The lead agent owns merges, integration, migrations, and final validation.

### Required agent reports

At each phase, ask Antigravity for:
- implementation plan before edits
- files to be changed and why
- data migration impact
- API/schema changes
- security/privacy implications
- verification commands and actual outputs
- browser screenshots or a walkthrough for UI work
- known limitations and next phase dependencies

## 21. First prompt to paste into Antigravity

```text
You are the lead engineer for GymTrack. Read GYMTRACK_MASTER_BRIEF.md and AGENTS.md first.

We are adapting https://github.com/clawnify/OpenPersonalTraining into GymTrack, a multi-user, dark-first strength-training web application. The product scope and engineering constraints are in the brief.

TASK: Perform PHASE 0 — REPOSITORY AUDIT ONLY.

Do not change application source code, database schema, dependencies, lockfiles, routes, styles, or deployment configuration. Do not delete anything. Do not implement features yet.

Inspect the entire checked-out repository, including source tree, package configuration, Clawnify imports, frontend routes, backend routes, schema, seed scripts, exercise dataset shape, image URL handling, design tokens, Wrangler configuration, and README/agent instructions. Run the existing baseline install/build/typecheck/tests only when safe and record exact results. Do not access or modify any remote production resources.

Create docs/REPO_AUDIT.md with:
1. exact current architecture and source-tree map;
2. frontend screens/routes/components and reusable UI;
3. backend route/API map;
4. complete schema and seed/import lifecycle;
5. every Clawnify-specific dependency and replacement plan;
6. exercise dataset field inventory, provenance, image rights risk;
7. design-system audit;
8. current build/test status;
9. security and multi-user ownership gaps;
10. recommended low-risk migration plan by phase;
11. unresolved questions or repository mismatches with this brief.

Then stop. Return a concise audit summary, list the created report, show the baseline command results, and wait for review before modifying application code.
```

## 22. Follow-up Antigravity prompts by phase

Only use each prompt after reviewing the previous phase's output.

**Phase 1 prompt:**
```text
Implement Phase 1 from GYMTRACK_MASTER_BRIEF.md using docs/REPO_AUDIT.md as the factual source. First present a file-level plan and identify all Clawnify imports and data dependencies. Remove Clawnify runtime coupling only in a dependency-aware sequence. Preserve the working exercise catalogue and routine builder. Add versioned D1 migrations and deterministic local seeding. Replace Clawnify branding/design tokens with GymTrack dark-first tokens. Do not build authentication, media uploads, or workout logging yet. Run build/typecheck/tests and browser smoke tests; report every changed file and any data migration risk.
```

**Phase 2 prompt:**
```text
Implement public registration, authentication, profile/privacy settings, and role-based access from Phase 2. Evaluate Better Auth with Cloudflare D1/Hono against current installed versions and Wrangler compatibility settings before committing. Use mature auth primitives; do not hand-roll password hashing or session cookies. Make all user-owned APIs server-side owner-scoped. Add cross-account integration tests. Bootstrap admin securely outside public signup. Do not add social features.
```

**Phase 3 prompt:**
```text
Implement the enriched exercise library. Inspect the complete upstream dataset before schema design. Preserve stable source IDs, raw source payload/provenance, primary/secondary muscles, equipment, all useful instructions and other attributes. Make import idempotent. Audit image licensing before redistributing existing images; do not assume image rights from the data license. Add search, filters, detail pages, favourites, and owner-private custom exercises. Add admin-only global catalogue management.
```

**Phase 4 prompt:**
```text
Implement the reusable media system in Section 9. Support external links, allowlisted YouTube/Vimeo embeds, and uploaded files. Use R2 for uploaded binary files and D1 for metadata only. Implement authenticated upload intents, scoped short-lived presigned URLs, direct browser upload, completion verification, private reads, quotas, type/size checks, deletion cleanup, and typed exercise/program/routine media relationships. Reject raw iframe HTML and arbitrary URL fetching. Add cross-user private-media tests. Do not use Cloudflare Stream in MVP unless the owner approves the additional cost and streaming requirement.
```

**Phase 5 prompt:**
```text
Implement training programs/splits, program days, routine folders, and routine builder. Keep routines reusable and keep the active session data separate. Support cover image/video on programs and optional routine media. Support ad-hoc workout start as a separate entry point. Add data validation and user ownership tests. Do not implement analytics yet.
```

**Phase 6 prompt:**
```text
Implement the workout execution engine and actual set logging. Create sessions from routines/program days or empty. Snapshot planned exercises when a session begins. Save actual set rows independently. Add previous-performance display, warm-up/working/drop/failure set types, weight/reps, RIR/RPE, rest timer, autosave, pause/resume, exercise replacement, and completion summary. Ensure changing a routine never changes historical sessions. Optimize active logger for a 360px mobile viewport and fast one-handed use.
```

**Phase 7 prompt:**
```text
Implement progress analytics and body tracking from actual workout set records. Add exercise history, strength trends, documented estimated-1RM calculation, PRs, weekly workout frequency, working sets by muscle group, volume, weight/measurements, calendar, and private progress photos. Label estimates and units; never infer clinical body-fat accuracy. Add query tests with seeded sessions and cross-account private-photo tests.
```

**Phase 8 prompt:**
```text
Complete admin dashboard and launch hardening. Add global exercise catalogue controls, reported-media review, account status controls, configurable upload limits/storage metrics, admin audit log, account export/deletion design, security headers, rate limits, backups/restore documentation, accessibility and browser testing. Verify public profiles expose only explicitly approved fields. Perform a full cross-user authorization review and provide a release-readiness report.
```

## 23. Definition of MVP complete

The first useful release is complete when a registered user can:
1. Sign up publicly and have a private-by-default account.
2. Browse a rich exercise catalogue and see clear movement details.
3. Add external links, permitted embeds, or upload their own exercise media.
4. Create a training split/program with a cover image or video.
5. Create reusable routines and arrange them into program days/folders.
6. Start a planned or empty workout.
7. Log actual weight, reps, set type, and optionally RIR/RPE for every set.
8. See previous performance while training.
9. Finish the workout and find it in history.
10. See basic strength, volume, and consistency trends.
11. Track body measurements and private progress photos.
12. Trust that another account cannot access their private records or media.

An administrator can manage the global exercise catalogue and moderate/report content without being able to casually browse private user fitness records.

---

## 24. Research references for agents

Use official/current documentation and re-check versions before implementation:

- [OpenPersonalTraining repository](https://github.com/clawnify/OpenPersonalTraining)
- [OpenPersonalTraining schema](https://github.com/clawnify/OpenPersonalTraining/blob/main/src/server/schema.sql)
- [OpenPersonalTraining design notes](https://github.com/clawnify/OpenPersonalTraining/blob/main/DESIGN.md)
- [OpenPersonalTraining agent/API notes](https://github.com/clawnify/OpenPersonalTraining/blob/main/agent.md)
- [Free Exercise DB dataset](https://github.com/yuhonas/free-exercise-db)
- [Free Exercise DB licensing notes](https://github.com/yuhonas/free-exercise-db#license--attribution)
- [Google Antigravity product overview](https://www.antigravity.google/product/antigravity-ide/)
- [Antigravity rules](https://antigravity.google/docs/rules/)
- [Antigravity agent skills](https://antigravity.google/docs/skills/)
- [Antigravity agent workflow/how agents work](https://antigravity.google/docs/learn/how-agents-work/)
- [Better Auth Cloudflare guide](https://better-auth.com/docs/guides/cloudflare)
- [Better Auth D1 support announcement](https://better-auth.com/blog/1-5)
- [Cloudflare R2 presigned URLs](https://developers.cloudflare.com/r2/api/s3/presigned-urls/)
- [Cloudflare R2 pricing](https://developers.cloudflare.com/r2/pricing/)
- [Cloudflare D1 limits](https://developers.cloudflare.com/d1/platform/limits/)
- [Cloudflare Stream direct creator uploads](https://developers.cloudflare.com/stream/uploading-videos/direct-creator-uploads/)
- [Cloudflare Stream pricing](https://developers.cloudflare.com/stream/pricing/)

**Final instruction:** build a dependable workout tracker first. Keep the exercise catalogue rich, make the workout logger excellent, make privacy non-negotiable, and treat media as a secure reusable platform capability.
