## Why

`CLAUDE.md` and `.github/copilot-instructions.md` already mention OpenSpec, but the **branch-first** contract from `docs/agents/openspec-git-branch.md` should be **obvious and ordered** the same way in both entrypoints so Claude and Copilot load the same sequence without opening the deep playbooks first.

## What Changes

- Tighten **root `CLAUDE.md`** and **`.github/copilot-instructions.md`** so each explicitly tells agents: (1) read/follow the Git branch playbook **first** for new tracked work, (2) then the spec-driven playbook—using short bullets and stable repo-relative paths.
- Add a normative **delta** under capability **`agent-openspec-spec-driven`** so future regressions are spec-visible: those two files SHALL preserve branch-before-SDD ordering in their guidance.

## Capabilities

### New Capabilities

- _(none)_

### Modified Capabilities

- `agent-openspec-spec-driven`: Add requirements that `CLAUDE.md` and `.github/copilot-instructions.md` SHALL surface `docs/agents/openspec-git-branch.md` **before** `docs/agents/openspec-spec-driven.md` and SHALL state branch-first ordering for new tracked OpenSpec work.

## Impact

- **Affected**: `CLAUDE.md`, `.github/copilot-instructions.md`, `openspec/specs/agent-openspec-spec-driven/spec.md` (via delta merged at archive).
- **Dependencies**: None beyond markdown editing.
- **Systems**: Claude project context; GitHub Copilot workspace instructions.
