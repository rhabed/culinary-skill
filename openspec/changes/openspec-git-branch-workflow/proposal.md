## Why

OpenSpec keeps intent and implementation aligned, but work still lands on whatever Git branch happens to be checked out—so agents can accidentally author changes under `main` or the wrong topic branch. This adds explicit **git discipline before SDD**: pick the OpenSpec change name, create or switch to a **matching topic branch**, then run OpenSpec and apply **all** repository edits for that change (including files under `openspec/changes/<name>/` and application code) only on that branch.

## What Changes

- Add a **new** Cursor Agent Skill (and supporting doc updates) that agents read **before** the OpenSpec spec-driven playbook when starting tracked work: verify clean sync with the base branch, create/switch to `/<change-name>/`-style topic branch identical to the OpenSpec change directory name, then proceed with `openspec new change` / propose / apply.
- Extend the **canonical** OpenSpec agent playbook so ordering is unambiguous: **branch first**, then OpenSpec SDD, then implementation—no substantive edits for the change off-branch.
- Add normative requirements under a **new** capability spec for git-branch workflow, plus an **ADDED** delta under **`agent-openspec-spec-driven`** so the existing spec-driven playbook capability explicitly requires coordination with the branch workflow.

## Capabilities

### New Capabilities

- `agent-openspec-git-branch`: Branch naming, creation, and switching rules tied to OpenSpec change names; forbids applying change-scoped edits on the wrong branch; integrates with agents that follow `docs/agents/openspec-spec-driven.md`.

### Modified Capabilities

- `agent-openspec-spec-driven`: Add requirements that the canonical playbook SHALL mandate topic-branch workflow (via `agent-openspec-git-branch` or equivalent) before SDD and that change-scoped file edits SHALL occur only on the branch named for that change.

## Impact

- **Affected**: `.cursor/skills/` (new skill), `docs/agents/openspec-spec-driven.md` (ordering + cross-links), `openspec/specs/agent-openspec-spec-driven/spec.md` (via delta at archive time), optional pointers in `CLAUDE.md` / `.github/copilot-instructions.md` if we extend them in implementation.
- **Dependencies**: Git CLI; agents with shell access for `git` commands.
- **Systems**: Developer workflow only; no runtime services.
