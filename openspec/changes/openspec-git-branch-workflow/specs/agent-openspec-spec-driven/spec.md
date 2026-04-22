## ADDED Requirements

### Requirement: Spec-driven playbook mandates branch-first ordering

The canonical playbook at `docs/agents/openspec-spec-driven.md` SHALL state that agents MUST follow the `agent-openspec-git-branch` workflow (documented in `docs/agents/openspec-git-branch.md` and the `openspec-git-branch` Cursor skill) **before** running `openspec new change` or editing `openspec/changes/<name>/`, and SHALL list the order: sync default branch → create/switch topic branch `<name>` → OpenSpec SDD → implementation, all on branch `<name>`.

#### Scenario: Reader follows updated playbook

- **WHEN** a maintainer reads `docs/agents/openspec-spec-driven.md` for end-to-end guidance
- **THEN** the document explicitly places Git topic-branch creation ahead of OpenSpec scaffolding for new tracked changes

### Requirement: Spec-driven capability references git-branch artifacts

The repository’s agent-facing documentation for OpenSpec SHALL link to the git-branch playbook (`docs/agents/openspec-git-branch.md`) from `docs/agents/openspec-spec-driven.md` and from `.cursor/skills/openspec-spec-driven/SKILL.md` so agents load branching rules before deep SDD steps.

#### Scenario: Cursor agent opens spec-driven skill

- **WHEN** the agent reads `.cursor/skills/openspec-spec-driven/SKILL.md`
- **THEN** it finds a pointer to the git-branch playbook or skill covering branch-before-OpenSpec rules
