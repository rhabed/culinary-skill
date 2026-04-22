## ADDED Requirements

### Requirement: Claude stub mandates branch-first playbook order

Root `CLAUDE.md` SHALL present guidance so that **`docs/agents/openspec-git-branch.md` appears before `docs/agents/openspec-spec-driven.md`** in the reading order (e.g. numbered steps 1 then 2, or explicitly labeled “First” / “Then”), and SHALL state that agents MUST follow the Git branch playbook before OpenSpec scaffolding for **new** tracked changes.

#### Scenario: Claude reads project context

- **WHEN** an agent loads root `CLAUDE.md` for this repository
- **THEN** it sees the Git branch playbook referenced first and the spec-driven playbook second, with explicit branch-first wording for new tracked OpenSpec work

### Requirement: Copilot stub mandates branch-first playbook order

The file `.github/copilot-instructions.md` SHALL present the same ordering obligation as root `CLAUDE.md`: **`docs/agents/openspec-git-branch.md` before `docs/agents/openspec-spec-driven.md`**, with explicit branch-first wording for new tracked OpenSpec work.

#### Scenario: Copilot loads workspace instructions

- **WHEN** GitHub Copilot applies repository instructions for this workspace
- **THEN** `.github/copilot-instructions.md` instructs branch-first reading using the two playbook paths in that order
