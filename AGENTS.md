# GymTrack — Agent Operating Rules

Read `GYMTRACK_MASTER_BRIEF.md` before planning or changing product code. It is the authoritative product and implementation brief.

## Non-negotiable rules

1. Do not rewrite the starter repository wholesale. Audit first; preserve working code and data.
2. Phase 0 is read-only. No application code, schema, dependency, or deployment edits until the repository audit is reviewed.
3. Keep plans/templates separate from actual workout sessions and set records. Editing a routine must never mutate historical sessions.
4. Every user-owned API read/write must be scoped to the authenticated user on the server. Never trust client-supplied owner IDs or role values.
5. All personal records and uploads are private by default. Public registration does not imply public records.
6. Do not store media binaries in D1/SQLite. Store files in R2 (or an approved object store) and metadata/object keys in D1.
7. Never expose storage credentials to the browser. Use authenticated upload intents and short-lived, object-scoped upload URLs.
8. Never render raw user-supplied iframe/HTML. Use a strict provider allowlist for embeds.
9. Preserve source exercise fields, stable IDs, provenance, and licensing metadata. Audit exercise image rights separately from JSON data rights.
10. Admin roles must be assigned server-side through a controlled bootstrap procedure. Public signup cannot set roles.
11. Use versioned, reversible D1 migrations where possible. Never run destructive migrations against production without an explicit reviewed plan and backup.
12. Validate external data and API input. Prefer existing project conventions and avoid unnecessary dependencies.
13. Do not commit secrets, `.env`, `.dev.vars`, signed URLs, or private user data.
14. Run typecheck/build/tests after changes. Report actual results; do not claim tests passed unless executed.
15. Work in small phases. Provide a file-level plan and wait at agreed phase gates.

## Preferred architecture

Unless the audit proves otherwise, retain Preact + TypeScript + Vite + Tailwind v4 + Hono + Cloudflare D1/Workers. Use Cloudflare R2 for file storage. Evaluate Better Auth for authentication with D1/Hono. Do not migrate frameworks/providers without a documented reason and an approved plan.

## Design guardrails

Dark-first charcoal/graphite interface with restrained acid-lime accent, excellent contrast, responsive layouts, keyboard accessibility, and mobile-first workout logging. Do not retain the starter app's Clawnify coral/white design assumptions.

## Agent workflow

- Start with repository audit only.
- Keep a `docs/DECISIONS.md` log for architecture decisions and deviations.
- Do not let parallel agents edit the same schema/auth/shared component files.
- At phase end, summarize changes, migration risk, verification commands/results, browser screenshots for UI work, limitations, and next dependencies.
