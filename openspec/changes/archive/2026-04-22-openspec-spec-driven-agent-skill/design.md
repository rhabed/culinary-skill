## Context

This repository already ships OpenSpec-oriented Cursor skills (`openspec-propose`, `openspec-apply-change`, `openspec-archive-change`, `openspec-explore`) that map to concrete CLI steps. The user wants the **same behavioral contract** available in **Cursor**, **GitHub Copilot**, and **Anthropic Claude**, not only as a Cursor skill.

Those three surfaces differ in **how** context is injected (Cursor skills with `description` routing vs Copilot instruction files vs Claude `CLAUDE.md` / project docs), but they agree on **what** should happen: follow OpenSpec artifacts and CLI-backed gates before implementation.

## Goals / Non-Goals

**Goals:**

- Maintain **one canonical playbook** in-repo that any agent (or human) can read without Cursor metadata.
- Provide a **Cursor skill** that routes well and **links** to the playbook so two sources do not drift.
- Document **Copilot** and **Claude** integration as: short always-on text + link to the playbook; call out official file locations where applicable.
- Keep CLI guidance identical across agents: `openspec new change`, `openspec status --change … --json`, `openspec instructions … --json`, `openspec list --json`, `openspec instructions apply … --json`.

**Non-Goals:**

- Other IDEs or agents (e.g. AWS Kiro) in this change’s scope.
- Changing OpenSpec CLI behavior, schemas, or `openspec/config.yaml`.
- Org-wide Copilot policy configuration outside the repository.

## Decisions

1. **Canonical playbook path: `docs/agents/openspec-spec-driven.md`**  
   *Rationale*: Clear, reviewable, not tied to a product folder; easy to link from Copilot/Claude/Cursor. *Alternatives considered*: only `.cursor/skills/` (rejected: not portable); `AGENTS.md` as canonical (rejected: often kept short and always-on).

2. **Cursor skill = router + repo conventions, playbook = depth**  
   *Rationale*: Minimizes duplication; Cursor `description` stays in the skill; long prose lives once. *Alternatives considered*: full duplicate in skill (rejected: drift).

3. **Copilot: prefer `.github/copilot-instructions.md` in docs**  
   *Rationale*: Common workspace convention; users without write access to org policies can still commit repo-level instructions. Note enterprise overrides in playbook briefly.

4. **Claude: prefer root `CLAUDE.md` pointer section in docs**  
   *Rationale*: Widely used for Claude Code / project context; same pointer pattern as Copilot.

5. **Escape hatch: `openspec-explore` when intent is unclear**  
   *Rationale*: Already in repo; referenced from playbook and/or skill.

## Risks / Trade-offs

- **[Risk] Playbook and skill diverge** → **Mitigation**: Skill MUST link to playbook path; review checklist in tasks.
- **[Risk] Copilot/Claude context limits** → **Mitigation**: Always-on files stay short; deep rules only in playbook.
- **[Trade-off] Optional stub files** → Some teams avoid committing `CLAUDE.md`; playbook documents pattern even if files are not committed.

## Migration Plan

1. Add `docs/agents/openspec-spec-driven.md` (canonical).
2. Add `.cursor/skills/openspec-spec-driven/SKILL.md` linking to that file.
3. Optionally add minimal `.github/copilot-instructions.md` and/or `CLAUDE.md` stubs that only point to the playbook (team choice).
4. Verify triggers and links.

## Open Questions

- Whether this repo should commit stub instruction files or only document paths (left to implementer preference; tasks cover both).
