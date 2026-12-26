# Architecture and Security Invariants

- The server derives the authenticated user from a verified session. Never accept an owner ID or role from the browser as authorization proof.
- Every query for private user-owned data must include the authenticated owner's ID. Add cross-user tests when adding a resource.
- Default visibility for accounts, routines, programs, sessions, measurements, progress photos, and user-uploaded media is private.
- Public profile visibility is a narrow presentation preference. It must not make workouts, measurements, sessions, photos, or videos public automatically.
- Keep global seeded exercises separate from user-owned custom exercises. Only admin endpoints may mutate global catalogue records.
- A routine is a reusable plan. A workout session is an actual occurrence. Session exercises and set records must snapshot enough data to preserve history when templates/catalogue entries change.
- Media binaries live in private object storage, not D1. D1 stores metadata and object keys. Uploads require auth, quota checks, content-type/size validation, short-lived scoped URLs, and completion verification.
- Never expose R2 credentials or use a public bucket for private personal uploads.
- Only allow known embed providers. Never render user-supplied iframe HTML or server-fetch arbitrary URLs.
- Keep database migrations versioned and separate from seed/import scripts. Make exercise imports idempotent by stable source ID.
- Do not add a new framework, database, storage provider, state manager, or UI kit without explaining why existing project tooling is inadequate.
- Use GymTrack's dark-first charcoal/graphite/acid-lime design tokens. Keep focus states and text contrast accessible.
- Active workout logging is mobile-first and must be optimized for quick use between sets.
