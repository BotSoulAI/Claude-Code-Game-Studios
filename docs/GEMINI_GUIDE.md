# Using This Studio with Gemini CLI

This fork adds a **Gemini / Gemini CLI** compatibility layer on top of `Donchitos/Claude-Code-Game-Studios` without modifying any original `.claude/` files, so pulling upstream updates remains straightforward.

## What's Inside the Studio

Exact repository inventory (verified at `framework.version: 1.3.0`):

| Component | Path | Count | How to Use in Gemini CLI |
|-----------|------|-------|--------------------------|
| **Master Context** | `GEMINI.md` | 1 | Loaded automatically via `.gemini/settings.json` when you launch `gemini` from the repo root. |
| **Slash Commands** | `.gemini/commands/*.toml` | 12 | Pre-wired core entry workflows (`/start`, `/prototype`, `/brainstorm`, `/next-step`, `/design-system`, `/setup-engine`, `/project-stage-detect`, `/create-stories`, `/dev-story`, `/story-done`, `/code-review`, `/design-review`). |
| **Agent Definitions** | `.claude/agents/*.md` | 49 | Reference any role in chat (e.g., *"Act as `@.claude/agents/game-designer.md` and review my core loop"*). Includes 30 `inherit`, 16 `sonnet`, and 3 `opus` tier hints in upstream frontmatter. |
| **Workflow Skills** | `.claude/skills/*/SKILL.md` | 75 primary + 3 aliases (78 dirs) | For skills not yet wrapped in `.gemini/commands/`, invoke them directly by reading the skill spec (e.g., *"Follow `.claude/skills/balance-check/SKILL.md` for my combat economy"*). Legacy aliases: `/help` -> `/next-step`, `/settings` -> `/project-settings`, `/changelog` -> `/write-changelog`. |
| **Templates** | `.claude/docs/templates/` | 62 studio/game templates + `SKILL-CONTRACT-TEMPLATE.md` (63 direct files; 74 total with `guidance/` and `one-shot-lean/`) | Point Gemini CLI at the template when drafting docs (e.g., `game-brief.md`, `game-design-document.md`, `story.md`, `architecture-decision-record.md`). |
| **Path-Scoped Rules** | `.claude/rules/*.md` | 14 | Read automatically when instructed by `GEMINI.md` or explicitly referenced before editing matching paths (see the mapping table in `GEMINI.md`). |
| **Helper Scripts** | `.claude/scripts/*` | 54 | Usable directly from shell (e.g., `bash .claude/scripts/project-state.sh`). They emit observations, never verdicts. |
| **Upstream Hooks** | `.claude/hooks/*.sh` | 18 | Claude Code lifecycle hooks — preserved untouched for upstream sync, not auto-executed by Gemini CLI. |

## Quick Start

1. **Install prerequisites**: Git, [Gemini CLI](https://github.com/google-gemini/gemini-cli), Python 3, Bash (Git Bash on Windows), and optionally Chrome/Edge/Chromium + Node.js for browser prototypes and web builds.
2. **Launch Gemini CLI from the repository root** (the folder containing `GEMINI.md` and `project.yaml`):
   ```bash
   gemini
   ```
3. **Run a core slash command**:
   - `/prototype a cozy fishing game where rare fish only bite at dusk`
   - `/start` — guided onboarding
   - `/next-step` — identify the single best next step
   - `/brainstorm` — explore new game concepts
   - `/setup-engine godot` — configure Web, Godot 4, Unity, or Unreal Engine 5
   - `/project-stage-detect` — analyze an existing codebase

## Available Gemini CLI Slash Commands

| Command | Purpose | Upstream Skill |
|---------|---------|----------------|
| `/start` | Guided onboarding flow | `.claude/skills/start/SKILL.md` |
| `/prototype` | Q&A -> `design/game-brief.md` -> playable browser prototype | `.claude/skills/prototype/SKILL.md` |
| `/brainstorm` | Game concept exploration | `.claude/skills/brainstorm/SKILL.md` |
| `/next-step` | Single recommended next step | `.claude/skills/next-step/SKILL.md` |
| `/design-system` | Section-by-section GDD authoring | `.claude/skills/design-system/SKILL.md` |
| `/setup-engine` | Pin engine & configure `project.yaml` | `.claude/skills/setup-engine/SKILL.md` |
| `/project-stage-detect` | Detect current project stage & gaps | `.claude/skills/project-stage-detect/SKILL.md` |
| `/create-stories` | Break an epic into stories with acceptance criteria | `.claude/skills/create-stories/SKILL.md` |
| `/dev-story` | Implement one story with tests | `.claude/skills/dev-story/SKILL.md` |
| `/story-done` | Verify acceptance criteria & close story | `.claude/skills/story-done/SKILL.md` |
| `/code-review` | Architectural & coding-standards review | `.claude/skills/code-review/SKILL.md` |
| `/design-review` | Design document review | `.claude/skills/design-review/SKILL.md` |

## What Does NOT Map 1:1 from Claude Code

Because Gemini CLI and Claude Code have different runtime architectures, keep these real differences in mind:

1. **Lifecycle Hooks (`.claude/hooks/*.sh`, `.claude/settings.json`)**:
   Claude Code's `SessionStart`, `PreToolUse`, `PostToolUse`, `PreCompact`, `SubagentStart`, `SubagentStop`, and `Stop` hooks (18 shell scripts) do **not** run automatically in Gemini CLI. You can still run helper scripts in `.claude/scripts/` manually when verifying state or data files.
2. **Model-Tier Frontmatter (`opus` / `sonnet` / `haiku` / `inherit`)**:
   Upstream agent and skill files include Claude-specific `model:` aliases (e.g., 3 `opus` directors, 16 `sonnet` leads/specialists, 30 `inherit` agents; 3 `opus` skills, 6 `haiku` skills). Gemini CLI ignores these frontmatter fields and runs on your active session model. Use them as complexity hints (switch models manually in Gemini CLI if you want faster vs. deeper reasoning).
3. **Daily GitHub Update Check (`.claude/hooks/update-check.sh`)**:
   The upstream `SessionStart` update check pings `Donchitos/Claude-Code-Game-Studios` once a day when cached data is stale. It does not run under Gemini CLI, and `.gemini/settings.json` disables usage statistics and telemetry by default.
4. **Status Line (`.claude/statusline.sh`)**:
   Claude Code's custom status line script is not used by Gemini CLI.
5. **Claude-Specific Deny Rules & Secret Protection**:
   Instead of `.claude/settings.json` `permissions.deny` rules, this repo adds `.geminiignore` (blocking `.env*`, keys, certificates, `*.uasset`, `*.umap`, and local overrides) with `respectGeminiIgnore: true` and `respectGitIgnore: true` in `.gemini/settings.json`.
6. **Subagent Spawning**:
   Upstream `team-*` skills spawn parallel Claude Code subagents via the `Agent` tool. In Gemini CLI, run those workflows sequentially by adopting each agent role file in `.claude/agents/` one step at a time (or across separate Gemini CLI sessions).
