---
name: gymtrack-db-migrations
description: Designs and applies safe, versioned D1/SQLite schema migrations for GymTrack. Use when adding or changing tables, indexes, constraints, ownership fields, or seed/import structure. Do not use for ad-hoc read-only queries.
---

# Safe GymTrack Database Migration Procedure

1. Read the master brief, repo audit, current schema, and existing migration convention.
2. Identify all app/API references to affected tables and fields before changing them.
3. Write a forward migration with explicit constraints and indexes; provide a rollback/restore strategy where feasible.
4. Keep migrations separate from exercise seed/import scripts.
5. Make import scripts idempotent using stable source IDs and explicit dataset version/provenance.
6. Never delete or rename a table/column until dependent code and data migration are mapped.
7. Add owner foreign keys and owner-scoped indexes for all user-owned data.
8. Ensure routine/template edits cannot mutate historical session snapshots or set rows.
9. Never store media binary data in D1. Store metadata and object keys only.
10. Test migrations against a clean local DB and a copy of an existing local DB. Never target production by default.
11. Add tests for foreign-key behavior, uniqueness, query ownership, and seed idempotency.
12. Report schema diffs, data impact, verification output, and any destructive operation requiring explicit approval.
