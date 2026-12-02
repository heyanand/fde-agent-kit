---
name: sync
description: >-
  Audits, prunes, and synchronizes global and project-scoped agent skill
  symlinks across Google Antigravity, Gemini CLI, Claude Code, and OpenAI Codex,
  and manages optional local skill overlays. Use when setting up a machine,
  switching between mounted and unmounted overlay environments, pruning broken
  symlinks, or attaching/detaching JIT skills and packs in a project workspace.
  Don't use for authoring new skills (use skill-forge) or for deciding which
  skill fits a task (use catalog).
---

# Skill Synchronization & Environment Manager (`sync`)

Wraps `<skill-dir>/scripts/sync_skills.py` to keep global and project-scoped skill symlinks clean across all agent harnesses without duplicating files.

## Supported Harnesses & Directory Layout

`sync_skills.py` reads `skills.manifest.json` (and optional gitignored `skills.manifest.local.json`) and manages:
- **Global Skill Targets:**
  - Google Antigravity: `~/.gemini/config/skills`
  - Gemini CLI: `~/.gemini/skills`
  - Claude Code: `~/.claude/skills`
  - OpenAI Codex: `~/.codex/skills`
- **Global Rule Targets (`--sync-rules`):**
  - `~/.gemini/GEMINI.md` -> `rules/AGENTS.md` (an existing regular file is backed up to `.bak`; if a `.bak` already exists, a timestamped `.bak.<YYYYmmdd-HHMMSS>` is written instead, so no earlier backup is ever overwritten)
  - `~/.claude/CLAUDE.md` -> `rules/AGENTS.md`
  - `~/.codex/AGENTS.md` -> `rules/AGENTS.md`
- **Project JIT Targets (`--project <dir>`):**
  - `<dir>/.gemini/skills`, `<dir>/.claude/skills`, `<dir>/.codex/skills`, and `<dir>/.agents/skills` (automatically added to the repository's `info/exclude` so symlinks never pollute `git status`; linked worktrees and submodules whose `.git` is a file are resolved to the shared git directory).
- **Isolated Upstream Cache:**
  - `~/.cache/fde-agent-kit/upstream/skills` (isolated from `~/.agents/skills` so Gemini CLI and Codex do not globally auto-load upstream pack skills).

---

## Core Workflows & Commands

In all commands below, `<skill-dir>` is the directory containing this `SKILL.md` (e.g., `~/.gemini/config/skills/sync` or `skills/sync` inside `fde-agent-kit`).

### 1. Audit Environment & Symlink Health (Read-Only)
```bash
python3 <skill-dir>/scripts/sync_skills.py
```
Reports local overlay mount status (`MOUNTED` vs. `UNMOUNTED`), active skills per harness tagged `[CORE]`, `[JIT]`, `[OVERLAY]`, `[OVL-JIT]`, or `[EXT]`, and any dangling symlinks.

### 2. Repair Global Core Links, Prune Broken Links & Sync Rules
```bash
# Preview changes first without modifying disk
python3 <skill-dir>/scripts/sync_skills.py --fix --prune --sync-rules --dry-run

# Apply changes
python3 <skill-dir>/scripts/sync_skills.py --fix --prune --sync-rules
```
- Links all 8 **Cluster 1 Global Core** skills into every global harness target.
- If a local overlay mount is configured in `skills.manifest.local.json` and mounted on disk, links configured global overlay skills (`local_overlay.skills`).
- When an external mount is unavailable, `--prune` cleanly removes dangling overlay symlinks so agent discovery never stalls on unreachable paths.

### 3. Discover & Attach/Detach JIT Skills & Packs (Project or Global)
```bash
# List all available repo packs, local overlay packs, and attachable skills
python3 <skill-dir>/scripts/sync_skills.py --list

# Install ~/.local/bin/fde-sync once so you can run `fde-sync` from any directory
python3 <skill-dir>/scripts/sync_skills.py --install-cli

# Attach a preset pack (repo pack like arch/adk or local overlay pack) into a project workspace
fde-sync --project /path/to/workspace --pack arch

# Attach specific Cluster 2 JIT skills or registered overlay JIT skills (underscores supported)
fde-sync --project /path/to/workspace --skills gcp-sovereign-arch,sdlc-and-portal

# Attach any ad-hoc skill directory on disk without editing a manifest
fde-sync --project /path/to/workspace --skill-path /path/to/custom-skill

# Attach/detach a pack across global harnesses (useful in workspaces where local symlinks are unwanted)
fde-sync --global --pack arch
fde-sync --global --detach-pack arch

# Detach specific JIT skills, a whole pack, or 'all' when finished
fde-sync --project /path/to/workspace --detach gcp-sovereign-arch,sdlc-and-portal
fde-sync --project /path/to/workspace --detach-pack arch
fde-sync --project /path/to/workspace --detach all
```
- `--detach all` removes only symlinks pointing into this kit's `skills/` directory, the upstream cache, or configured local overlay paths; symlinks you created by hand are reported as `[SKIP]` and left in place. Under `--global --detach all`, Cluster 1 Global Core and Tier 1 Global Overlay skills are preserved automatically. Naming a skill explicitly (`--detach sdlc-and-portal`) removes that symlink regardless of its target.
- Add `--dry-run` to any attach or detach command to preview it first.

### 4. Configure Optional Local Overlay (`skills.manifest.local.json`)
Private or machine-specific paths must never be committed to `skills.manifest.json`. To enable automatic global overlay skill linking and on-demand overlay JIT packs on a workstation, copy `skills.manifest.local.example.json` to `skills.manifest.local.json` (which is gitignored) and populate:
- `local_overlay.mount_check_paths`: Directories checked to distinguish `MOUNTED` vs. `UNMOUNTED`.
- `local_overlay.skills`: High-frequency global overlay skills linked automatically across all global harnesses on `--fix` (and pruned on `--prune` when unmounted).
- `local_overlay.jit_skills`: On-demand overlay skills that stay out of global context until attached via `--skills <name>` or a local pack.
- `packs`: Optional local-only preset packs (`overlay_skills`, `local_skills`, `upstream_skills`) merged with the repository packs and attachable from any workspace via `--pack <name>`.
- Each `local_overlay` entry needs a `name` matching `^[a-z0-9][a-z0-9_-]*$` (underscores allowed, as in `team_charter`; no `/`, `..`, or leading dot) and a `path`. Malformed entries are skipped with a `[WARN]` instead of aborting the run.
- Set `FDE_LOCAL_MANIFEST=/path/to/overlay.json` to point at an overlay stored outside the repository (for example, in a dotfiles repo).

### 5. Pull / Update Pinned Upstream Pack Skills
```bash
python3 <skill-dir>/scripts/sync_skills.py --pull-upstream
```
Note: When attaching `--pack adk` or `--pack audit` via `--project`, `sync_skills.py` automatically checks `~/.cache/fde-agent-kit/upstream/skills` and pulls any missing upstream skills via `npx -y skills add <repo>@<ref> --skill <name>` on demand. `--pull-upstream` replaces any cached copy with the freshly pulled pinned ref, so re-run it after bumping a `ref` in `skills.manifest.json`.

---

## Troubleshooting

- **`[CONFLICT] Existing non-symlink at ...`:** A real directory or file already exists at the destination path. `sync_skills.py` never deletes real directories; inspect and remove or move the directory manually if you want it replaced by a symlink.
- **`Error: Skill(s) not found ...`:** Verify the skill name matches `^[a-z0-9][a-z0-9_-]*$` and exists in `skills/`, `local_overlay`, or `upstream_sources` in `skills.manifest.json`.
- **`[ERROR] 'npx' not found on PATH`:** Install Node.js 18+ (which provides `npx`), or attach only local skills with `--skills` until Node.js is available.
- **`Error: Malformed JSON in ... (line N, column M)`:** Fix the reported position in `skills.manifest.json` or `skills.manifest.local.json` (a trailing comma is the usual cause).
- **`[INFO] Replacing existing symlink ~/.gemini/GEMINI.md -> ...`:** `--sync-rules` found a rules symlink pointing somewhere else (for example, a dotfiles repo). The old target is printed so you can restore it if needed.

## Common Rationalizations

| Rationalization | Reality |
| :--- | :--- |
| "I'll `cp -r` the skill folder into the customer project" | Copying forks the skill, pollutes customer git status, and misses upstream bug fixes. Always symlink via `--project`. |
| "I'll put private workstation paths directly in `skills.manifest.json`" | Tracked private paths fail `google-oss` sanitization and leak local structure when pushed to GitHub. Use `skills.manifest.local.json`. |
| "I'll delete an existing directory in `~/.gemini/skills` automatically" | Automatically `rmtree`-ing a non-symlink directory risks destroying user-authored local skills. Report `[CONFLICT]` and skip. |

## Red Flags

- Running `cp -r` or `ln -s` manually instead of `sync_skills.py`
- Committing `.gemini/skills/` or `.claude/skills/` symlinks into a customer repository
- Leaving broken overlay symlinks in `~/.gemini/config/skills` when an external mount is unavailable
- Passing `--skills`, `--pack`, or `--skill-path` without `--project <path>` or `--global`

## Verification

- [ ] `python3 <skill-dir>/scripts/sync_skills.py` reports `Broken Symlinks: 0 (Clean)` across all global harnesses
- [ ] All 8 Global Core skills are active in `~/.gemini/config/skills`, `~/.gemini/skills`, `~/.claude/skills`, and `~/.codex/skills`
- [ ] Project JIT links are listed in `<project>/.git/info/exclude`
