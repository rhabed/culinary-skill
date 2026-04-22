## 1. Canonical git-branch playbook

- [x] 1.1 Add `docs/agents/openspec-git-branch.md` documenting branch-first ordering (sync default branch → `git switch -c <name>` or `git switch <name>` → verify `git branch --show-current` → `openspec new change "<name>"`), dirty-tree pause rules, and that all edits for the change (including `openspec/changes/<name>/`) occur only on branch `<name>`
- [x] 1.2 Update `docs/agents/openspec-spec-driven.md` to place **Git topic branch** steps **before** OpenSpec scaffolding in the lifecycle, link to `docs/agents/openspec-git-branch.md`, and restate that implementation and change artifacts stay on `<name>`

## 2. Cursor skills

- [x] 2.1 Create `.cursor/skills/openspec-git-branch/SKILL.md` with frontmatter (`name`, `description`, same optional metadata pattern as other `openspec-*` skills) and body that links to `docs/agents/openspec-git-branch.md` plus a minimal non-negotiable checklist (branch name == change name, branch before `openspec new change`, verify branch before edits)
- [x] 2.2 Update `.cursor/skills/openspec-spec-driven/SKILL.md` to instruct agents to read **`openspec-git-branch` first** for new tracked changes and link `docs/agents/openspec-git-branch.md`

## 3. Optional agent stubs

- [x] 3.1 Optionally add one line to `.github/copilot-instructions.md` and `CLAUDE.md` pointing to `docs/agents/openspec-git-branch.md` (skip if you want only playbook + Cursor updates)

## 4. Verification

- [x] 4.1 Re-read `openspec/changes/openspec-git-branch-workflow/specs/**/*.md` and confirm implemented files satisfy each SHALL (or note intentional deferrals)
- [x] 4.2 Run `openspec instructions apply --change "openspec-git-branch-workflow" --json` and confirm `state` is `ready` (not `blocked`)
