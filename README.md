# skills-library

A personal, portable, version-controlled library of Agent Skills (`SKILL.md`) maintained in one canonical repository and deployed across machines, projects, and AI coding harnesses (OpenCode, Claude Code, Cursor, Codex, and any tool following the Agent Skills directory convention).

---

## Core Principles

1. **One Canonical Source of Truth**
   Every skill lives once under `skills/<name>/`. Improvements made while working in a real project are pulled back into this repo, validated, and committed—so your best engineering workflows compound over time instead of scattering across machines.

2. **Link Globally, Vendor Locally**
   - **Machine-wide (global) installs use symlinks (`link`):** `~/.config/opencode/skills/<name>` points directly into your local clone of `skills-library`. Running `git pull` updates every linked skill on that machine instantly.
   - **Project-level installs use vendored copies (`install`):** `<project>/.opencode/skills/<name>` is copied as a self-contained directory so teammates, CI, and other machines never depend on `skills-library` being cloned locally. Each vendored copy records a `.skill-source` manifest (git commit + SHA-256 hash) for drift detection and safe upgrades.

3. **Progressive Disclosure by Default**
   Keep `SKILL.md` lean (~100–200 lines) as a routing and orchestration entry point. Put deep domain knowledge, rubrics, checklists, and pluggable frameworks in `references/` so agents load only the exact modules needed for the task at hand—and so new bodies of knowledge can be added without bloating the core prompt.

4. **Harness-Agnostic & Zero-Dependency Portability**
   Skills avoid hardcoded machine paths and proprietary tool assumptions, using standard file/search/shell concepts and graceful fallbacks. The management CLI (`bin/skills`) is plain Bash with zero runtime dependencies (no Node, Python, or build step required) so it works on any macOS or Linux machine out of the box.

5. **Validated Before Commit**
   Every skill is checked mechanically via `./bin/skills validate` (valid YAML frontmatter, folder name matches `name`, and no broken relative paths to `references/`, `scripts/`, or `assets/`).

---

## Repository Layout

```text
skills-library/
├── bin/
│   └── skills                 # Zero-dependency CLI: list, validate, link, install, update, pull, status, new
├── skills/                    # Canonical source of truth (one folder per skill)
│   └── swe-framework/
│       ├── SKILL.md           # Lean trigger + orchestrator + Knowledge Registry
│       └── references/        # Modular knowledge loaded on demand
│           ├── audit-rubric.md
│           └── lenses/
│               ├── _template.md
│               └── poteto-agentic-swe.md
└── templates/
    └── skill-template/        # Starter scaffold for `bin/skills new <name>`
```

---

## Setup on a New Machine

```bash
# 1. Clone the library
git clone https://github.com/yuxichau/skills-library ~/scripts/skills-library
cd ~/scripts/skills-library

# 2. (Optional) Put the CLI on your PATH
mkdir -p ~/.local/bin
ln -sf "$(pwd)/bin/skills" ~/.local/bin/skills

# 3. Link all skills globally for OpenCode (live updates on `git pull`)
./bin/skills link --all --target opencode-global
```

Updating all global skills on any machine is then just:

```bash
cd ~/scripts/skills-library && git pull
```

---

## Versioning & Installing Specific Versions

Git tags and commit SHAs *are* your skill versions—no npm registry or package publishing required.

- **Library-wide tags:** `v1.0.0`, `v1.1.0`
- **Per-skill tags:** `swe-framework@v1.0.0`, `swe-framework@v1.1.0`

```bash
# Tag a version in this repo
git tag swe-framework@v1.0.0
git push origin swe-framework@v1.0.0
```

**Avoid manual `cp -r`**—a raw copy loses version provenance and drift detection. Instead, use `bin/skills install` with `--ref` and `--dest` (or `--project`). Under the hood it uses `git archive` to extract the exact tag or commit **without changing your current branch**, and writes a `.skill-source` manifest (`git_ref`, `git_commit`, `sha256`, `installed_at`):

```bash
# Install a specific version into a project
./bin/skills install swe-framework --ref swe-framework@v1.0.0 --project ~/code/my-app

# Install a specific version into any arbitrary directory
./bin/skills install swe-framework --ref v1.0.0 --dest /any/specific/path

# Later, check if that pinned copy is untouched, locally modified, or behind main
./bin/skills status --dest /any/specific/path

# Upgrade to a newer pinned tag (or omit --ref for latest)
./bin/skills update swe-framework --ref swe-framework@v1.1.0 --dest /any/specific/path
```

---

## CLI Reference (`bin/skills`)

### Target Presets

Use `--target <preset>` or `--dest <custom-path>`:

| Preset | Destination |
| :--- | :--- |
| `opencode-global` *(default for `link`)* | `~/.config/opencode/skills` |
| `opencode-project` *(default for `install`)* | `<project>/.opencode/skills` |
| `agents-global` | `~/.agents/skills` |
| `agents-project` | `<project>/.agents/skills` |
| `claude-global` | `~/.claude/skills` |
| `claude-project` | `<project>/.claude/skills` |

### Common Commands

```bash
# List all skills in the library
./bin/skills list

# Validate frontmatter, naming, and relative links
./bin/skills validate

# Link one or all skills globally (symlink)
./bin/skills link swe-framework --target opencode-global
./bin/skills link --all --target opencode-global

# Vendor (copy) a skill into a project repo with version metadata
./bin/skills install swe-framework --project ~/code/my-app

# Check drift status ([linked], [current], [outdated], [modified], [diverged])
./bin/skills status --project ~/code/my-app
./bin/skills status --target opencode-global

# Upgrade a vendored skill (blocks if locally modified unless --force)
./bin/skills update swe-framework --project ~/code/my-app

# Pull local improvements from a project back into this library to commit
./bin/skills pull swe-framework --project ~/code/my-app

# Scaffold a new skill with progressive-disclosure layout
./bin/skills new my-new-skill
```

---

## Authoring Checklist

1. Folder name matches YAML frontmatter `name` (`skills/<name>/SKILL.md`).
2. `description` uses third-person routing language (`"Use when..."`) and states explicit exclusions (`When NOT to Use`).
3. Keep `SKILL.md` concise; place deep checklists, rubrics, and modular lenses in `references/`.
4. Run `./bin/skills validate` before committing.
