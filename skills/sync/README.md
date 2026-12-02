# `sync` — Skill Synchronization & Environment Manager

## Provenance & Attribution
- Inspired by [`ksprashu/agent-skill-forge/skills/sync`](https://github.com/ksprashu/agent-skill-forge/tree/main/skills/sync), extended for multi-harness support (Google Antigravity, Gemini CLI, Claude Code, and OpenAI Codex) and optional mounted local skill overlays.

## Cluster & Context Budget Rationale
- **Cluster:** Cluster 1 — Global Core Skill (Always Active Globally)
- **Why Global Core:** Always active globally so that from any working directory on the machine, the agent or engineer can audit symlink health, prune broken symlinks when external mounts are unavailable, or JIT-attach domain skills into the current project via `sync_skills.py`.

## Directory Contents
- [`SKILL.md`](SKILL.md): Agent-facing CLI workflow, local overlay configuration guide, and troubleshooting rules.
- [`scripts/sync_skills.py`](scripts/sync_skills.py): Zero-dependency Python synchronization engine (`--fix`, `--prune`, `--sync-rules`, `--install-cli`, `--list`, `--project`, `--global`, `--skills`, `--pack`, `--skill-path`, `--detach`, `--detach-pack`, `--pull-upstream`, `--dry-run`).
