---
name: openspec-spec-driven
description: >-
  Orchestrates spec-driven development with OpenSpec for this repository: change
  artifacts, CLI status gates, and hand-offs to propose/apply/archive/explore skills.
  For new tracked work, use openspec-git-branch first. Use when the user mentions
  OpenSpec, spec-driven development, change proposals, openspec/changes,
  proposal/design/specs/tasks, or asks the agent to follow specs before coding.
license: MIT
compatibility: Requires openspec CLI.
metadata:
  author: openspec
  version: "1.0"
  generatedBy: "1.3.0"
---

# OpenSpec spec-driven workflow (Cursor entry point)

**Before new tracked OpenSpec work:** read **`.cursor/skills/openspec-git-branch/SKILL.md`** (or `docs/agents/openspec-git-branch.md`) and create/switch to branch `<name>` **before** `openspec new change` or edits under `openspec/changes/<name>/`.

**Canonical playbook (authoritative workflow prose):** `docs/agents/openspec-spec-driven.md`

## Non-negotiables (summary)

0. **Git topic branch** matches `<name>` and is checked out **before** OpenSpec scaffolding or change-path edits (see `docs/agents/openspec-git-branch.md`).
1. **Artifact order (`spec-driven`):** `proposal` → then `design` and `specs` in parallel → then `tasks` → only then implementation work tied to that change.
2. **Gate before code:** Run `openspec status --change "<name>" --json` and ensure every ID in **`applyRequires`** is **`done`** before editing production code for that change. If the change name is unknown, run `openspec list --json` first.
3. **Before writing each artifact:** Read dependency artifacts on disk; run `openspec instructions <artifact-id> --change "<name>" --json`; use `instruction`, `template`, and `outputPath`. Do not paste internal `context` / `rules` from JSON into markdown files.
4. **Specs:** Each requirement uses `### Requirement:`; each scenario uses `#### Scenario:` with **WHEN** / **THEN** lines; at least one scenario per requirement.

## Repo skills (delegate here)

| Goal | Skill |
|------|--------|
| Git topic branch before OpenSpec | `.cursor/skills/openspec-git-branch/SKILL.md` |
| Think before formalizing | `.cursor/skills/openspec-explore/SKILL.md` |
| Create proposal + design + specs + tasks in one pass | `.cursor/skills/openspec-propose/SKILL.md` |
| Implement `tasks.md` checklists | `.cursor/skills/openspec-apply-change/SKILL.md` |
| Archive a completed change | `.cursor/skills/openspec-archive-change/SKILL.md` |

For CLI tables, phase descriptions, and Copilot/Claude integration, use the **canonical playbook** linked above.
