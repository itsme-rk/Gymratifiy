---
name: gymtrack-media-upload
description: Implements GymTrack's secure media system for external links, provider embeds, and private R2 uploads. Use when working on uploads, media metadata, exercise videos, program/routine covers, thumbnails, or private media access.
---

# GymTrack Media Workflow

1. Read Section 9 of `GYMTRACK_MASTER_BRIEF.md` and inspect current Cloudflare/R2 bindings.
2. Model metadata in D1; keep binary objects in R2 (or an explicitly approved object store).
3. Require an authenticated user and server-side ownership check before creating an upload intent.
4. Validate media kind, allowed content types, configured file-size limit, user quota, and target attachment permissions.
5. Create random, non-guessable object keys. Never accept an object key from the browser as proof of ownership.
6. Issue a short-lived presigned URL scoped to one object and one operation. Never expose R2 access keys/secrets.
7. Upload directly from browser to object storage; support progress, cancellation, retry, and failed-upload cleanup.
8. Verify the uploaded object server-side before marking the media record ready.
9. Keep personal assets private. Authorize every read and issue short-lived read access or stream through an authorized Worker.
10. For embeds, allowlist providers, parse known URL formats, store provider/video ID, and generate embed URLs in trusted code. Never accept raw iframe HTML or fetch arbitrary URLs server-side.
11. Implement deletion of object and metadata with safe cleanup for orphaned objects.
12. Test expired upload URLs, wrong MIME/size, quota exhaustion, cross-user access denial, private read authorization, and deletion.
13. Document that R2 is storage, not automatic transcoding/adaptive streaming. Evaluate Cloudflare Stream only if approved for cost and required playback capability.
