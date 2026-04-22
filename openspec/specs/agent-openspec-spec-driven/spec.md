# agent-openspec-spec-driven Specification

## Purpose
TBD - created by archiving change openspec-spec-driven-agent-skill. Update Purpose after archive.
## Requirements
### Requirement: Cursor skill is discoverable and references the canonical playbook

The Cursor Agent Skill (`SKILL.md`) SHALL include YAML frontmatter compatible with Cursor Agent Skills: `name`, `description`, and enough trigger phrases that routing can match requests about spec-driven development, OpenSpec workflows, or steering an agent before coding. The skill body SHALL state the repository-relative path to the canonical playbook and SHALL instruct agents to treat that playbook as the authoritative copy of full workflow prose.

#### Scenario: User asks for spec-driven OpenSpec guidance in Cursor

- **WHEN** the user requests help with spec-driven development using OpenSpec or asks the agent to follow OpenSpec before coding
- **THEN** the agent identifies and reads this skill as the primary entry point for that request in Cursor

#### Scenario: Agent needs detailed workflow rules

- **WHEN** the agent is following this workflow and needs rules beyond routing metadata
- **THEN** the agent opens the canonical playbook path referenced from the skill and follows that document

### Requirement: Repository ships a canonical agent-agnostic playbook

The repository SHALL include a markdown file at `docs/agents/openspec-spec-driven.md` that documents the complete OpenSpec spec-driven workflow for this repository (phases, artifact dependency order for the `spec-driven` schema, CLI commands, guardrails, and composition with existing `openspec-*` skills) without requiring Cursor-specific skill routing.

#### Scenario: Maintainer uses Copilot or Claude only

- **WHEN** a maintainer opens the canonical playbook in the repository
- **THEN** they can follow the full workflow guidance without reading `.cursor/skills/` metadata

### Requirement: GitHub Copilot and Claude integration patterns are documented

The canonical playbook SHALL include a section that documents how to apply the same workflow from **GitHub Copilot** and **Anthropic Claude**: recommended files (e.g. `.github/copilot-instructions.md` for Copilot; root `CLAUDE.md` or equivalent for Claude), the pattern of keeping always-on instructions short, and linking to `docs/agents/openspec-spec-driven.md` for depth.

#### Scenario: User configures Copilot in a new clone

- **WHEN** the user wants Copilot to follow this OpenSpec workflow
- **THEN** the playbook explains where to place or extend workspace instructions and that the link to the playbook carries the behavioral contract

### Requirement: Skill mandates consulting OpenSpec change status before implementation

The canonical playbook (and the Cursor skill as applicable) SHALL instruct the agent to run `openspec status --change "<name>" --json` (or equivalent discovery via `openspec list --json` when the change is unknown) and to treat `applyRequires` from that output as the gate for starting implementation.

#### Scenario: Agent about to edit application code

- **WHEN** the agent is preparing to implement a user request that maps to an OpenSpec change
- **THEN** the agent verifies via CLI JSON that every artifact ID listed in `applyRequires` is complete (`status: "done"`) before writing production code for that change

### Requirement: Skill encodes the spec-driven artifact dependency order

The canonical playbook SHALL state the dependency order for the `spec-driven` schema used in this repository: `proposal` first; then `design` and `specs` in parallel once `proposal` is done; then `tasks` after both `design` and `specs` are done; implementation follows completed `tasks`.

#### Scenario: Agent creates or continues a change

- **WHEN** the agent authors or updates OpenSpec change artifacts
- **THEN** the agent respects the dependency order above and does not treat downstream artifacts as complete while required upstream artifacts are incomplete

### Requirement: Skill requires reading dependency artifacts and instruction JSON

The canonical playbook SHALL require that before writing any artifact file, the agent reads completed dependency artifacts from disk and fetches `openspec instructions <artifact-id> --change "<name>" --json`, using `template`, `instruction`, and `outputPath` from that output without copying internal `context` or `rules` blocks into user-facing files.

#### Scenario: Agent writes design.md

- **WHEN** the agent creates `design.md` for a change
- **THEN** the agent has read `proposal.md` for that change and followed the CLI `instruction` for the `design` artifact

### Requirement: Skill defines lifecycle phases and hand-offs to existing skills

The canonical playbook SHALL document phases: orient and select or create a change; specify behavior in `specs/` per capability names from the proposal; capture technical decisions in `design.md`; derive executable work in `tasks.md`; implement by executing tasks and checking items complete; close by archiving when appropriate. The playbook SHALL reference existing repo skills (`openspec-propose`, `openspec-apply-change`, `openspec-archive-change`, `openspec-explore`) as the preferred detailed procedures where they apply.

#### Scenario: User runs a propose-style command

- **WHEN** the user invokes a workflow equivalent to proposing a new change with all artifacts
- **THEN** the agent follows or defers to `openspec-propose` per that skill’s steps while keeping this orchestration workflow’s phase ordering consistent

### Requirement: Skill forbids skipping normative requirements in specs

The canonical playbook SHALL state that capability specs MUST use `### Requirement:` headings and at least one `#### Scenario:` per requirement with **WHEN** / **THEN** bullets, matching OpenSpec spec conventions expected by tooling in this repo.

#### Scenario: Agent drafts a new capability spec

- **WHEN** the agent writes `specs/<capability>/spec.md` under a change
- **THEN** every requirement block includes at least one scenario formatted with exactly four hashtags on scenario headers and **WHEN** / **THEN** lines under each scenario

