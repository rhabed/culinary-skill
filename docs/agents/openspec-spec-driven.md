# OpenSpec spec-driven workflow (agent playbook)

This document is the **canonical** description of how AI agents (and humans) should use **OpenSpec** for spec-driven development in this repository. Cursor skills may route here for depth; GitHub Copilot and Claude setups should **link** here instead of duplicating long rules.

## Prerequisites

- **OpenSpec CLI** installed and on `PATH` (`openspec --help` should work).
- Familiarity with this repo’s change layout: `openspec/changes/<change-name>/`.
- **Git topic branch** aligned with the change name **before** scaffolding or editing that change—see **`docs/agents/openspec-git-branch.md`** (agents: read `.cursor/skills/openspec-git-branch/SKILL.md` first when starting new tracked work in Cursor).

## Git topic branch (do this before OpenSpec for new work)

For every **new** OpenSpec change `<name>`, create or switch to a **local Git branch named exactly `<name>`** *before* running `openspec new change "<name>"` or editing anything under `openspec/changes/<name>/`. All later SDD artifacts and implementation commits for that change stay on branch `<name>`.

Full commands, dirty-tree rules, and wrong-branch guards: **`docs/agents/openspec-git-branch.md`**.

## Goals of this workflow

- Establish **why** and **what** before **how** and before implementation (`proposal` → `design` / `specs` → `tasks`).
- Keep requirements **testable** (scenarios read like acceptance tests).
- Use the CLI as the source of truth for **which artifacts exist** and **what blocks apply**.

## `spec-driven` schema: artifact dependency order

For changes that use the **`spec-driven`** schema (the default in this repo’s OpenSpec config):

1. **`proposal.md`** — motivation, scope, capabilities touched. **First.**
2. **`design.md`** and **`specs/**`** — may proceed **in parallel** once `proposal` is done.
3. **`tasks.md`** — implementation checklist; **only after** both `design` and `specs` are complete for that change.
4. **Implementation** — edit application code **only after** every artifact ID listed under `applyRequires` in CLI status is **`done`**, and you are executing work from `tasks.md`.

If you are unsure of the schema for a change, run `openspec status --change "<name>" --json` and read `schemaName` and the `artifacts` array.

## Core CLI commands

Use these repeatedly; do not guess artifact paths or templates.

| Action | Command |
|--------|---------|
| New change scaffold | `openspec new change "<kebab-case-name>"` |
| List changes | `openspec list --json` |
| Artifact status | `openspec status --change "<name>" --json` |
| Instructions for one artifact | `openspec instructions <artifact-id> --change "<name>" --json` |
| Human-readable status | `openspec status --change "<name>"` |
| Apply phase (tasks + context) | `openspec instructions apply --change "<name>" --json` |

Replace `<artifact-id>` with values such as `proposal`, `design`, `specs`, `tasks`, or `apply` depending on what you are doing.

## Gate before implementation

Before editing production code for an OpenSpec-tracked feature:

1. Resolve **`<name>`** (change directory name under `openspec/changes/`).
2. Run:

   ```bash
   openspec status --change "<name>" --json
   ```

3. Parse **`applyRequires`** (for `spec-driven`, this is typically `["tasks"]` but **always** trust the JSON).
4. Confirm every artifact ID listed in `applyRequires` has **`"status": "done"`** in the `artifacts` array.
5. During implementation, use:

   ```bash
   openspec instructions apply --change "<name>" --json
   ```

   for `contextFiles`, task progress, and dynamic guidance.

If the change name is unknown, use `openspec list --json` first.

## Authoring or updating an artifact

For each artifact you create or edit:

1. Read **completed dependency artifacts** from disk (e.g. read `proposal.md` before writing `design.md`).
2. Run:

   ```bash
   openspec instructions <artifact-id> --change "<name>" --json
   ```

3. Use fields from that JSON: **`instruction`**, **`template`**, **`outputPath`**. Write to the path indicated under the change directory.
4. **Do not** paste internal fields such as `context` or `rules` from the JSON into the markdown artifact; those are constraints for the agent, not document sections.

After each write, re-run `openspec status --change "<name>" --json` to see what unblocked.

## Capability specs (`specs/<capability>/spec.md`)

When writing requirement blocks under a change:

- Each requirement: `### Requirement: <name>` followed by normative prose (prefer **SHALL** / **MUST**).
- Each scenario: `#### Scenario: <name>` (exactly **four** `#` characters — `####`).
- Under each scenario, use **WHEN** / **THEN** bullets.
- Every requirement **MUST** have at least one scenario.

## Lifecycle phases (orchestration)

Map work to these phases and prefer the existing repo skills for step-by-step detail:

| Phase | Intent | Primary artifacts / skills |
|-------|--------|----------------------------|
| **Branch** | Sync default branch; **create/switch** to topic branch `<name>` **before** OpenSpec scaffold | `docs/agents/openspec-git-branch.md`, `.cursor/skills/openspec-git-branch/SKILL.md` |
| **Orient** | Clarify intent, pick or create a change | `.cursor/skills/openspec-explore/SKILL.md` when thinking before formalizing |
| **Specify** | Lock **what** (requirements) | `proposal.md`, then `specs/**`; proposal lists capabilities |
| **Plan** | Lock **how** (design) and **work units** | `design.md`, `tasks.md` |
| **Implement** | Execute `tasks.md` checklists | `.cursor/skills/openspec-apply-change/SKILL.md` |
| **Close** | Archive completed change | `.cursor/skills/openspec-archive-change/SKILL.md` |

Bulk artifact generation for a new change (proposal + design + specs + tasks) is covered by:

- `.cursor/skills/openspec-propose/SKILL.md`

Keep phase ordering **consistent** with this playbook: do not implement production code as a substitute for missing `tasks` or incomplete `applyRequires`.

## Escape hatch

If requirements are unclear or the problem needs exploration first, use **`openspec-explore`** (see `.cursor/skills/openspec-explore/SKILL.md`) before committing to a proposal.

---

## Using this workflow from GitHub Copilot and Claude

The behavioral contract lives in **`docs/agents/openspec-spec-driven.md`** (this file). Product-specific files should stay **short** and point here.

### GitHub Copilot

- **Repository / workspace instructions**: add or extend **`.github/copilot-instructions.md`** (or the mechanism your Copilot version uses for project-scoped instructions) with a brief rule: follow this repo’s OpenSpec workflow and read `docs/agents/openspec-spec-driven.md` before substantive implementation.
- **Always-on vs depth**: keep the Copilot instruction file to high-signal bullets (gates, link to this playbook). Put long procedures here, not in Copilot-only copies.
- **Enterprise**: some organizations override or manage Copilot instructions centrally; if so, mirror the same link and gate language in the approved channel.

### Anthropic Claude

- **Project context**: add a short section to root **`CLAUDE.md`** (or your team’s equivalent project instructions file) that points to `docs/agents/openspec-spec-driven.md` as the canonical OpenSpec workflow for this repository.
- **Always-on vs depth**: `CLAUDE.md` should not duplicate this entire document; link here for the full artifact graph, CLI table, and spec formatting rules.

### Cursor

- For **new tracked changes**, use **`.cursor/skills/openspec-git-branch/SKILL.md`** first, then **`.cursor/skills/openspec-spec-driven/SKILL.md`** for OpenSpec SDD; both link to playbooks under `docs/agents/`.
