# GymTrack Antigravity Starter Kit

This kit contains the product brief and Antigravity project instructions for adapting OpenPersonalTraining into GymTrack.

## Files

- `GYMTRACK_MASTER_BRIEF.md` — complete product scope, technical direction, data model, security, media architecture, visual system, phases, and acceptance criteria.
- `AGENTS.md` — always-on agent guardrails.
- `.agents/rules/architecture-and-security.md` — persistent architecture/privacy invariants.
- `.agents/skills/repo-audit/SKILL.md` — read-only repository audit procedure.
- `.agents/skills/db-migrations/SKILL.md` — safe D1 migration procedure.
- `.agents/skills/media-upload/SKILL.md` — safe media upload/embed procedure.
- `ANTIGRAVITY_TASK_PROMPTS.md` — prompts for the staged development sequence.

## How to use

1. Fork/clone the starter repository into your own GitHub account and clone your fork locally.
2. Create a new feature branch and make sure the working tree is clean.
3. Copy the files/folders from this kit into the repository root. Preserve existing source files. If an `AGENTS.md` or `.agents/` directory already exists, merge instructions instead of overwriting them.
4. Open the repository as a workspace in Google Antigravity.
5. Ask the agent to read `GYMTRACK_MASTER_BRIEF.md` and `AGENTS.md`.
6. Paste Phase 0 from `ANTIGRAVITY_TASK_PROMPTS.md`. The first task is read-only. Review `docs/REPO_AUDIT.md` before authorizing Phase 1.
7. Proceed one phase at a time. Commit each reviewed phase separately.

Do not put secrets or production credentials in these files. Use local secret files ignored by Git and Cloudflare Wrangler secrets for deployed environments.
