## Context

The repository ships canonical playbooks under `docs/agents/` and Cursor skills under `.cursor/skills/`. Anthropic Claude and GitHub Copilot typically only see **stub** files (`CLAUDE.md`, `.github/copilot-instructions.md`). Those stubs were updated lightly during `openspec-git-branch-workflow`; this change makes their **ordering and obligations** explicit and identical across both products.

## Goals / Non-Goals

**Goals:**

- Match stub content **structure** (numbered steps, same two paths, branch-first wording).
- Keep files **short** (no full playbook paste); links + imperative lines only.
- Record the obligation in **`agent-openspec-spec-driven`** so archive merges the rule into main specs.

**Non-Goals:**

- Rewriting `docs/agents/openspec-spec-driven.md` or `docs/agents/openspec-git-branch.md` beyond a tiny cross-reference if needed.
- CI enforcement or lint scripts for stub format.

## Decisions

1. **Numbered list in both stubs** — *Rationale*: Copilot and Claude both parse step lists reliably. *Alternative*: single paragraph (rejected: weaker ordering signal).

2. **Repo-relative paths only** — *Rationale*: Works in all clones; no URLs.

## Risks / Trade-offs

- **[Risk] Drift between stubs and playbooks** → **Mitigation**: stubs only point to paths; playbooks remain source of truth.

## Migration Plan

1. Land markdown edits and spec delta under this change; implement via `tasks.md`.
2. Archive when ready so `openspec/specs/agent-openspec-spec-driven/spec.md` picks up the ADDED requirements.

## Open Questions

- None.
