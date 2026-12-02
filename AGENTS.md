# `fde-agent-kit` — Repository Agent Guide (`AGENTS.md`)

> **Scope Note:** This root `AGENTS.md` is the **repository-scoped operator and contributor guide** loaded when working inside `fde-agent-kit`. Global operating rules symlinked to `~/.gemini/GEMINI.md`, `~/.claude/CLAUDE.md`, and `~/.codex/AGENTS.md` live separately in [rules/AGENTS.md](rules/AGENTS.md). Keep both files under 180 lines (`distill_session.py --check-budget .`).

## 1. Repository Overview & Layout

`fde-agent-kit` is a portable, zero-dependency (Python 3.10+ stdlib) multi-harness Agent Skills forge supporting **Google Antigravity**, **Gemini CLI**, **Claude Code**, and **OpenAI Codex** across laptops, servers, and Cloud Workstations.

| Path | Role |
| :--- | :--- |
| `skills.manifest.json` | Single source of truth for harnesses, clusters (8 Core, 9 JIT), 4 public packs (`adk`, `arch`, `devrel`, `audit`), and pinned upstream sources |
| `skills.lock.json` | Lockfile recording upstream repo refs; must stay in sync with `skills.manifest.json` (enforced by tests) |
| `skills.manifest.local.example.json` | Template for optional gitignored `skills.manifest.local.json` local overlay (`local_overlay.skills`, `local_overlay.jit_skills`, local `packs`) |
| `scripts/sync_skills.py` | Root CLI wrapper delegating to `skills/sync/scripts/sync_skills.py` (target of `~/.local/bin/fde-sync`) |
| `skills/<name>/SKILL.md` | Agent-facing skill instructions only (no provenance or cluster rationale in body) |
| `skills/<name>/README.md` | Human-facing provenance, attribution, and cluster budget rationale (required for every skill) |
| `rules/AGENTS.md` | Global operating rules symlinked across assistant harnesses via `--sync-rules` |
| `tests/test_scripts.py` | Automated unit, integration, inventory, negative-verifier, and publication sanitization test suite |

### Skill Clusters & Progressive Disclosure
- **Cluster 1 — Global Core (8 skills, always linked globally):** `catalog`, `sync`, `idea-refine`, `grill-and-spec`, `code-review-and-quality`, `git-workflow-and-versioning`, `verify`, `unslop`.
- **Cluster 2 — Project JIT (9 skills, attach on demand):** `documentation-and-adrs`, `sdlc-and-portal`, `image-gen`, `continuous-alignment`, `work`, `codelab`, `gcp-sovereign-arch`, `google-oss`, `skill-forge`.
- **Cluster 3 — Public Preset Packs (`--pack`):** `adk` (1 local + 7 upstream ADK skills), `arch` (5 local), `devrel` (4 local), `audit` (2 local + 3 upstream). Upstream skills are auto-fetched via `npx skills` into `~/.cache/fde-agent-kit/upstream/skills`.
- **Cluster 4 — Optional Local Overlay (`skills.manifest.local.json`, gitignored):** Never commit private paths or overlay files. On workstations using native harness plugins for private skills, keep this overlay absent or deduplicated so skills are not double-loaded.

---

## 2. Installation & Everyday Workflows

### A. Fresh Machine / Cloud Workstation Bootstrap
```bash
git clone https://github.com/heyanand/fde-agent-kit.git
cd fde-agent-kit

# 1. Read-only audit of current symlinks across all 4 harnesses
python3 scripts/sync_skills.py

# 2. Preview, then link 8 Global Core skills, sync global AGENTS.md rules,
#    prune broken links, and install ~/.local/bin/fde-sync
python3 scripts/sync_skills.py --fix --prune --sync-rules --install-cli --dry-run
python3 scripts/sync_skills.py --fix --prune --sync-rules --install-cli
```

### B. Loading & Detaching Skills in Any Workspace
```bash
# Inspect all available repo + local overlay packs and attachable skills
fde-sync --list

# Attach a pack or individual skills into a project workspace (auto-updates .git/info/exclude)
fde-sync --project . --pack arch
fde-sync --project . --skills gcp-sovereign-arch,sdlc-and-portal
fde-sync --project . --skill-path /path/to/any/skill-dir   # ad-hoc skill without editing manifests

# Global on-demand attach/detach (when local project symlinks are unwanted)
fde-sync --global --pack adk
fde-sync --global --detach-pack adk   # or `--global --detach all` (preserves Core + Tier 1 overlay)

# Clean up a project workspace when finished
fde-sync --project . --detach-pack arch
fde-sync --project . --detach all
```

### C. Enabling an Optional Local Overlay
```bash
cp skills.manifest.local.example.json skills.manifest.local.json   # gitignored
# Edit mount_check_paths, local_overlay.skills, local_overlay.jit_skills, and optional local packs
fde-sync --fix --prune
# Override path from another location (e.g., dotfiles repo):
export FDE_LOCAL_MANIFEST=/path/to/overlay.json
```

---

## 3. Repository Contribution & Verification Gates

Run all gates from the repository root before committing or pushing any change:
```bash
python3 -m unittest discover -s tests -v
python3 skills/verify/scripts/verify_static.py --mode skill skills/
python3 skills/verify/scripts/verify_static.py --mode prose --profile technical AGENTS.md skills/
python3 skills/verify/scripts/verify_static.py --mode prose --profile narrative README.md rules/AGENTS.md
python3 skills/continuous-alignment/scripts/distill_session.py --check-budget .
```

### Non-Negotiable Repo Invariants
1. **Strict `SKILL.md` vs `README.md` Split:** Every directory under `skills/` must ship both files. Keep provenance (`Inspired by ...`, `Adapted from ...`) strictly in `README.md`.
2. **Multi-Harness Command Paths:** Never hardcode `~/.gemini/config/skills/` in runnable `python3` commands inside `SKILL.md`; use `<skill-dir>/...` or `<skill-dir>/../<sibling>/...`.
3. **Zero Internal Identifiers in Tracked Files:** `TestRepoSanitization` blocks private repo paths, internal shortlinks, and internal tool names across all tracked files.
4. **Manifest & Lockfile Parity:** When adding a skill or bumping an upstream `ref`, update `skills.manifest.json` and `skills.lock.json` together, and run `fde-sync --pull-upstream` to refresh the cache.

---

## 4. Troubleshooting Playbook

| Symptom / Error | Cause | Fix |
| :--- | :--- | :--- |
| `fde-sync: command not found` | `~/.local/bin` is not on `PATH` or `--install-cli` was not run | Run `python3 scripts/sync_skills.py --install-cli` and ensure `export PATH="$HOME/.local/bin:$PATH"`, or call `python3 ~/.gemini/config/skills/sync/scripts/sync_skills.py`. |
| `[CONFLICT] Existing non-symlink at ...` | A real directory/file already exists where a symlink belongs (`sync_skills.py` never deletes user directories) | Inspect the directory, back up or move it out of the way, then re-run `fde-sync --fix`. |
| `BROKEN Symlinks` reported in audit | External mount is unavailable or a target directory moved | Run `fde-sync --prune` (or `fde-sync --fix --prune`) to clean dangling links safely. |
| `Error: Local overlay skill(s) require the overlay mount to be active (currently UNMOUNTED)` | Requested a local overlay skill/pack while `mount_check_paths` is unmounted | Switch to portable packs (`arch`, `adk`, `devrel`, `audit`), or mount the overlay path and retry. |
| `[ERROR] 'npx' not found on PATH` | Node.js (>=18) is missing when attaching an uncached Cluster 3 upstream pack | Install Node.js 18+, pre-populate `~/.cache/fde-agent-kit/upstream/skills/`, or attach local `--skills` instead. |
| Skill loads twice or ignores plugin toggle | Same skill exists both as a loose symlink in `~/.gemini/config/skills/` and inside an enabled harness plugin | Remove the duplicate from `skills.manifest.local.json` and unlink the loose symlink from `~/.gemini/config/skills/`. |
| Existing `GEMINI.md` / `CLAUDE.md` overwritten by `--sync-rules` | `--sync-rules` backs up regular files before linking | Restore from `<file>.bak` (or `<file>.bak.<YYYYmmdd-HHMMSS>`); earlier backups are never clobbered. |
| `Error: Malformed JSON in ...` | Syntax error (usually a trailing comma) in `skills.manifest.json` or `skills.manifest.local.json` | Fix the exact line and column printed in the error message. |
| `verify_static.py` fails `[PROSE_BACKTICK_CLUTTER]` or `[SKILL_PROVENANCE_IN_BODY]` | Too many inline code spans in narrative prose (`README.md`, `rules/AGENTS.md`) or provenance inside `SKILL.md` | Reduce inline backticks to `<= 3` per narrative line and move attribution lines into `skills/<name>/README.md`. |
