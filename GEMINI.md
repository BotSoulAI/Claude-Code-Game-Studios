# Gemini Game Studios — Game Studio Agent Architecture

Indie game development managed through **49 coordinated agent role definitions**, **75 primary workflow skills** (plus 3 legacy alias skills), **62 studio/game templates** (63 direct files including `SKILL-CONTRACT-TEMPLATE.md`, 74 total with subdirectories), and **14 path-scoped rule files**.

This file adapts `CLAUDE.md` for **Gemini / Gemini CLI** while leaving all original `.claude/` files intact so upstream sync with `Donchitos/Claude-Code-Game-Studios` stays clean.

## Technology Stack

- **Engine**: [CHOOSE: Web / Godot 4 / Unity / Unreal Engine 5]
- **Language**: [CHOOSE: TypeScript / GDScript / C# / C++ / Blueprint]
- **Version Control**: Git with trunk-based development
- **Build System**: [SPECIFY after choosing engine]
- **Asset Pipeline**: [SPECIFY after choosing engine]

| Engine | `engine.name` | Code Root | Test Root |
|--------|---------------|-----------|-----------|
| **Web** | `Web` | `src/` | `tests/unit/` (Vitest), `tests/integration/` (Playwright) |
| **Godot 4** | `Godot` | `src/` | `tests/unit/`, `tests/integration/` |
| **Unity** | `Unity` | `Assets/` | `Assets/Tests/EditMode/`, `Assets/Tests/PlayMode/` |
| **Unreal Engine 5** | `Unreal` | `Source/<Module>/` | `Source/<Module>/Private/Tests/` |

> **Note**: Engine-specialist agent definitions exist in `.claude/agents/` for Godot, Unity, and Unreal with dedicated sub-specialists. Use the set matching your chosen engine. Always resolve the code root and test root from `engine.name` before writing source or test files.

## Project Structure

@.claude/docs/directory-structure.md

## Technical Preferences

`project.yaml` at the repo root is the primary config store — engine, specialists, naming, platform, performance, and workflow modes. Do **not** pre-seed the six knobs fronted by `modes.rigor` (`modes.review_mode`, `modes.workflow`, `docs.density`, `qa.level`, `modes.story_granularity`, `team.size`) in the template `project.yaml`, as doing so shadows rigor expansion.

`.claude/docs/technical-preferences.md` is the legacy fallback, read on demand only when a key is absent from `project.yaml`.

## Workflow Modes (`minimal` / `standard` / `full`)

Resolve the effective documentation rigor before authoring, reviewing, or gating design artifacts:

1. If checking a named system AND `workflow_overrides.system_overrides.<system>` is set (keyed by GDD filename stem), use that tier.
2. Otherwise use `modes.workflow` from `project.yaml`.
3. Otherwise expand `modes.rigor` (`minimal` -> `minimal`, `standard` -> `standard`, `full` -> `full`; defaults to `minimal`).

| Tier | Design Record | ADRs Required | GDD Sections Required |
|------|---------------|---------------|-----------------------|
| **`minimal`** | `design/game-brief.md` | None required (decision log carries rationale) | No GDD required |
| **`standard`** | `design/gdd/<system>.md` | Critical ADRs only | 5 sections (+ Formulas if numeric rules exist) |
| **`full`** | `design/gdd/<system>.md` | All ADRs in `docs/architecture/` | All 8 sections (Overview, Player Fantasy, Detailed Rules, Formulas, Edge Cases, Dependencies, Tuning Knobs, Acceptance Criteria) |

See `.claude/docs/workflow-modes.md` for full details.

## Studio Hierarchy & Coordination

@.claude/docs/coordination-rules.md

### Model-Tier Equivalents (Gemini-Neutral)

Upstream `.claude/agents/*.md` and `.claude/skills/*/SKILL.md` carry Claude-specific `model:` frontmatter (`opus`, `sonnet`, `haiku`, `inherit`). Gemini CLI does not automatically switch models per frontmatter field. Treat those labels as complexity hints:

- **High-reasoning tier** (replaces `opus` — e.g., `creative-director`, `producer`, `technical-director`, `/architecture-review`, `/gate-check`, `/review-all-gdds`): multi-document synthesis, phase-gate verdicts, cross-system holistic review.
- **Balanced default tier** (replaces `sonnet` — implementation, design authoring, code/design reviews, engine sub-specialists): default for active development and authoring.
- **Fast lightweight tier** (replaces `haiku` — e.g., `/next-step`, `/onboard`, `/project-stage-detect`, `/scope-check`, `/sprint-status`): read-only status checks, routing, and formatting.
- **Session model** (replaces `inherit` — 30 of the 49 agent definitions): run on your active Gemini CLI session model.

## Collaboration Protocol

**User-driven collaboration, not autonomous execution.**
Every task follows: **Question -> Options -> Decision -> Draft -> Approval**

- Ask **"May I write this to [filepath]?"** before creating or modifying project files (exempt: `production/session-state/active.md` appends and temporary scratch checkpoints).
- Show drafts or concise summaries before requesting approval.
- Multi-file changes require explicit approval for the full changeset.
- **No commits or pushes without user instruction.**
- **Nothing goes upstream:** never open issues, PRs, or comments on upstream vendor/engine repositories unless explicitly instructed by the user.
- Read large design docs (`> 40 KB`) by section heading rather than dumping the entire file into context.
- If Gemini CLI is launched from a subfolder (such as `src/`), warn the user first — project context (`GEMINI.md`) and `.gemini/settings.json` only load cleanly from the repository root.

See `docs/COLLABORATIVE-DESIGN-PRINCIPLE.md` for the full protocol and examples.

> **First session?** Run `/prototype <your idea>` to build a playable browser prototype, or run `/start` for guided onboarding. See `docs/GEMINI_GUIDE.md` for the full Gemini CLI walkthrough.

## Coding Standards & Verification

@.claude/docs/coding-standards.md

### Headless Browser Verification Checklist (Prototypes & Web Games)

Before handing over a playable prototype or web build (when Chrome, Edge, or Chromium is available locally):

1. Open the build in a headless browser and verify **zero console errors** or uncaught exceptions.
2. Run scripted input checks (keyboard/mouse) and confirm visible state response.
3. Capture retained screenshots to `production/qa/evidence/`.
4. Check text legibility, overlapping HUD elements, off-screen clipping, and frozen screens; fix issues in one focused pass.
5. Audit every line of `design/game-brief.md` as **built**, **missing**, **broken**, or **not assessed** (if no browser binary is installed).
6. End the handover summary with `"Not yet played by a person"` until a human tests it.

## Path-Scoped Coding Rules

Gemini CLI does not auto-inject Claude's `.claude/rules/*.md` by glob path. Read the matching rule file before editing files in these directories:

| Path Pattern | Rule File |
|--------------|-----------|
| `src/core/**`, `Assets/**/Core/**`, `Source/**/Core/**` | `.claude/rules/engine-code.md` |
| `src/gameplay/**`, `src/game/**`, `Assets/**/Gameplay/**`, `Source/**/Gameplay/**` | `.claude/rules/gameplay-code.md` |
| `src/ai/**`, `Assets/**/AI/**`, `Source/**/AI/**` | `.claude/rules/ai-code.md` |
| `src/ui/**`, `Assets/**/UI/**`, `Source/**/UI/**` | `.claude/rules/ui-code.md` |
| `src/networking/**`, `Assets/**/Networking/**`, `Source/**/Network*/**` | `.claude/rules/network-code.md` |
| `assets/shaders/**`, `**/*.gdshader`, `**/*.{shader,hlsl,cginc,compute,shadergraph}` | `.claude/rules/shader-code.md` |
| `**/*.tscn`, `**/*.tres`, `**/*.unity`, `**/*.prefab`, `Assets/**/*.asset` | `.claude/rules/scene-files.md` |
| `assets/data/**/*.json`, `data/**/*.json`, `Content/**/Data/**/*.json` | `.claude/rules/data-files.md` |
| `design/gdd/**` | `.claude/rules/design-docs.md` |
| `design/narrative/**` | `.claude/rules/narrative.md` |
| `prototypes/**` | `.claude/rules/prototype-code.md` |
| `tests/**`, `Assets/Tests/**/*.cs`, `Source/**/Tests/**/*.{h,cpp}` | `.claude/rules/test-standards.md` |
| `.claude/skills/**`, `.claude/agents/**` | `.claude/rules/skill-authoring.md` |
| `.claude/agent-memory/**` | `.claude/rules/agent-memory.md` |

## Safety Rules

- **Never read, print, edit, or commit `.env*` secret files**, API keys, tokens, or credentials.
- **Never edit binary engine assets directly** (`*.uasset`, `*.umap`).
- **Never run destructive shell/git commands** (`rm -rf`, `git push --force`, `git reset --hard`, `git clean -f`, `sudo`, `chmod 777`).
- Validate staged JSON data files before committing when working on `data/` or `assets/data/`.

## Context Management

- **`production/session-state/active.md` is the session checkpoint.** Treat the file as memory, not chat history. Read it first when resuming a session.
- **Helper scripts in `.claude/scripts/` emit observations, never verdicts.** Run them via shell when helpful (e.g., `bash .claude/scripts/project-state.sh`), but interpret their output against the active `project.yaml` mode.
