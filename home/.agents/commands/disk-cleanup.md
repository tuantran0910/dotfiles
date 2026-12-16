---
description: Analyze macOS disk usage and safely reclaim space (build artifacts, Docker/OrbStack, Rust toolchains, caches, and Mole `mo clean` / `mo optimize`)
---

Read and follow `~/.agents/skills/disk-cleanup/SKILL.md`.

Argument handling (`$ARGUMENTS`):
- Empty or `audit`: Run Phase 1 (fast parallel read-only audit + `mo clean --dry-run` / `mo optimize --dry-run`) and Phase 2 (summary + numbered cleanup plan). Wait for user confirmation before deleting anything.
- `mo`: Preview `mo clean --dry-run` and `mo optimize --dry-run`, run `mo clean </dev/null` and `mo optimize </dev/null`, then verify and report before/after disk space (Phase 4).
- Specific item numbers, paths, or `clean`: Follow Phases 1–4 for the requested targets, confirming any unapproved destructive actions before running them.
