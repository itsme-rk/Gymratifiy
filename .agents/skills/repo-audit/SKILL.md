---
name: gymtrack-repo-audit
description: Audits the OpenPersonalTraining starter repository before GymTrack changes. Use for initial reconnaissance, architecture mapping, dependency inventory, schema/seed review, baseline commands, and migration planning. Do not use this skill to implement features.
---

# GymTrack Repository Audit

1. Read `GYMTRACK_MASTER_BRIEF.md` and `AGENTS.md`.
2. Map the full source tree and identify app entry points.
3. Inspect package manifests, lockfile, Vite, TypeScript, Wrangler, scripts, and environment bindings.
4. Find all Clawnify imports and auth/role/runtime assumptions. Search for `@clawnify/app`, `@clawnify/db`, `user(c)`, `members(env)`, `hasRole`, `clawnify`, `public_routes`.
5. Map Preact routes/screens/components and identify dependencies that can be reused independently.
6. Map Hono routes, validators, OpenAPI generation, error handling, and API callers.
7. Read the complete schema. Find seed scripts, seed data, exercise JSON structure, stable IDs, image helper and pinned dataset revision.
8. Record exercise data fields and licensing/provenance. Treat image rights separately from dataset JSON rights.
9. Inspect current design tokens, CSS and component assumptions.
10. Run only safe local baseline commands. Do not touch remote production resources or destructive DB commands.
11. Create `docs/REPO_AUDIT.md` with findings, exact file references, baseline outputs, risks, and low-risk phase plan.
12. Do not modify application source, schema, dependencies, lockfiles, styles, routes, or deployment config. Stop after reporting.
