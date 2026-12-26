# GymTrack — Antigravity Task Prompt Pack

Use these prompts one at a time. Review the agent's report and diffs between phases. Do not ask a swarm of agents to edit the same files concurrently.

## 0 — Audit only (first prompt)

```text
You are the lead engineer for GymTrack. Read GYMTRACK_MASTER_BRIEF.md and AGENTS.md first.

We are adapting https://github.com/clawnify/OpenPersonalTraining into GymTrack, a multi-user, dark-first strength-training web application. The product scope and engineering constraints are in the brief.

TASK: Perform Phase 0 — Repository Audit ONLY.

Do not change application source code, database schema, dependencies, lockfiles, routes, styles, or deployment configuration. Do not delete anything. Do not implement features yet.

Inspect the entire checked-out repository, including source tree, package configuration, Clawnify imports, frontend routes, backend routes, schema, seed scripts, exercise dataset shape, image URL handling, design tokens, Wrangler configuration, and README/agent instructions. Run existing baseline install/build/typecheck/tests only when safe and record exact results. Do not access or modify any remote production resources.

Create docs/REPO_AUDIT.md with: (1) architecture/source tree; (2) frontend route/component map; (3) backend API map; (4) complete schema and seed/import lifecycle; (5) Clawnify dependencies and replacement plan; (6) exercise dataset fields/provenance/image-rights risks; (7) design-system audit; (8) baseline command results; (9) security and multi-user gaps; (10) staged migration plan; (11) unresolved mismatches.

Then stop. Summarize findings, show command outputs, and wait for review before modifying application code.
```

## 1 — Standalone foundation

```text
Implement Phase 1 from GYMTRACK_MASTER_BRIEF.md using docs/REPO_AUDIT.md as the factual source. First present a file-level plan and identify all Clawnify imports/data dependencies. Remove Clawnify runtime coupling only in a dependency-aware sequence. Preserve the working exercise catalogue and routine builder. Add versioned D1 migrations and deterministic local seeding. Replace Clawnify branding/design tokens with GymTrack dark-first tokens. Do not build auth, media uploads, or workout logging yet. Run build/typecheck/tests and browser smoke tests; report all changed files and data migration risk.
```

## 2 — Auth, roles, and privacy

```text
Implement public registration, authentication, profile/privacy settings, and roles from Phase 2. Evaluate Better Auth with Cloudflare D1/Hono against current installed versions and Wrangler compatibility settings before committing. Use mature auth primitives; do not hand-roll password hashing or session cookies. Make all user-owned APIs server-side owner-scoped. Add cross-account integration tests. Bootstrap admin securely outside public signup. Do not add social features.
```

## 3 — Exercise catalogue

```text
Implement the enriched exercise library. Inspect the complete upstream dataset before schema design. Preserve stable source IDs, raw source payload/provenance, primary/secondary muscles, equipment, all useful instructions, and other valuable attributes. Make import idempotent. Audit image licensing before redistributing existing images; do not assume image rights from the data license. Add search, filters, detail pages, favourites, and owner-private custom exercises. Add admin-only global catalogue management.
```

## 4 — Media platform

```text
Implement the reusable media system in Section 9. Support external links, allowlisted YouTube/Vimeo embeds, and uploaded files. Use R2 for uploaded binary files and D1 for metadata only. Implement authenticated upload intents, scoped short-lived presigned URLs, direct browser upload, completion verification, private reads, quotas, type/size checks, deletion cleanup, and typed exercise/program/routine media relationships. Reject raw iframe HTML and arbitrary URL fetching. Add cross-user private-media tests. Do not use Cloudflare Stream in MVP unless the owner approves the additional cost and streaming requirement.
```

## 5 — Programs and routine builder

```text
Implement training programs/splits, program days, routine folders, and routine builder. Keep routines reusable and keep active session data separate. Support cover image/video on programs and optional routine media. Support ad-hoc workout start as a separate entry point. Add data validation and user ownership tests. Do not implement analytics yet.
```

## 6 — Workout execution

```text
Implement workout execution and actual set logging. Create sessions from routines/program days or empty. Snapshot planned exercises when a session begins. Save actual set rows independently. Add previous-performance display, warm-up/working/drop/failure set types, weight/reps, RIR/RPE, rest timer, autosave, pause/resume, exercise replacement, and completion summary. Ensure changing a routine never changes historical sessions. Optimize active logger for a 360px mobile viewport and quick one-handed use.
```

## 7 — Progress and body metrics

```text
Implement progress analytics and body tracking from actual workout set records. Add exercise history, strength trends, documented estimated-1RM calculation, PRs, weekly workout frequency, working sets by muscle group, volume, weight/measurements, calendar, and private progress photos. Label estimates and units; never infer clinical body-fat accuracy. Add query tests with seeded sessions and cross-account private-photo tests.
```

## 8 — Admin and release hardening

```text
Complete admin dashboard and launch hardening. Add global exercise catalogue controls, reported-media review, account status controls, configurable upload limits/storage metrics, admin audit log, account export/deletion design, security headers, rate limits, backups/restore documentation, accessibility and browser testing. Verify public profiles expose only explicitly approved fields. Perform a full cross-user authorization review and provide a release-readiness report.
```

## Independent reviewer prompt

```text
Act as an independent reviewer. Read GYMTRACK_MASTER_BRIEF.md, docs/REPO_AUDIT.md, docs/DECISIONS.md, and the current diff. Do not implement new product features. Review for: accidental destructive changes; unremoved Clawnify coupling; broken exercise import; loss of exercise fields; user ownership gaps; private media exposure; unsafe embeds; admin escalation; historical workout mutation; schema migration safety; inaccessible active workout controls; responsive layout issues; missing tests. Run relevant tests and browser checks if safe. Return findings ordered by severity with exact file/line references and reproduction steps. Do not claim a test passed unless you ran it.
```
