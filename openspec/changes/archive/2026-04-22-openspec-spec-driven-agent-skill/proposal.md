## Why

AI agents often jump straight to code without a shared contract for behavior, which leads to rework, missed requirements, and drift from team conventions. Teams also use more than one assistant (Cursor in-IDE, GitHub Copilot, Claude in other contexts). This change adds **one canonical, agent-agnostic OpenSpec playbook** plus **thin integration patterns** for **Cursor**, **GitHub Copilot**, and **Anthropic Claude**, so the same spec-driven workflow is portable without rewriting prose per vendor.

## What Changes

- Add a **canonical markdown playbook** (full workflow: OpenSpec CLI, artifact order, guardrails, composition with existing `openspec-*` skills) stored under `docs/agents/` for review and reuse outside any single product.
- Add a **Cursor Agent Skill** (`.cursor/skills/.../SKILL.md`) with routing-friendly frontmatter that **points to the canonical playbook** as the source of truth rather than duplicating long sections.
- Document **GitHub Copilot** usage via repository/workspace custom instructions (typically `.github/copilot-instructions.md` or equivalent), recommending a **short always-on layer** that links to the playbook.
- Document **Claude** usage via project-level instructions (e.g. root `CLAUDE.md` or team-standard project docs), same “short pointer + deep playbook” pattern.
- No runtime code or **BREAKING** API changes; documentation-only deliverables.

## Capabilities

### New Capabilities

- `agent-openspec-spec-driven`: Defines normative guidance for using OpenSpec for spec-driven development across Cursor, Copilot, and Claude (canonical playbook, artifact order, CLI gates, and integration patterns).

### Modified Capabilities

- _(none — `openspec/specs/` has no existing capability specs yet.)_

## Impact

- **Affected**: `docs/agents/` (new playbook), `.cursor/skills/` (Cursor skill), and optionally `.github/copilot-instructions.md` and/or root `CLAUDE.md` if the repo chooses to commit minimal stubs (otherwise the playbook alone documents the recommended paths).
- **Dependencies**: OpenSpec CLI available in environments where agents run terminal commands.
- **Systems**: Cursor skill discovery; Copilot workspace instructions; Claude project instructions — no application services.
