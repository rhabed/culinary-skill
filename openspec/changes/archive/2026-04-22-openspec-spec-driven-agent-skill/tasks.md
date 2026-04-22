## 1. Canonical playbook

- [x] 1.1 Create directory `docs/agents/`
- [x] 1.2 Add `docs/agents/openspec-spec-driven.md` with the full agent-agnostic OpenSpec spec-driven workflow (CLI commands, `spec-driven` artifact order, gates on `applyRequires`, spec authoring rules, composition with `openspec-explore`, `openspec-propose`, `openspec-apply-change`, `openspec-archive-change`), **including** a section **“Using this workflow from GitHub Copilot and Claude”** that covers `.github/copilot-instructions.md` (or current Copilot workspace-instructions mechanism), root `CLAUDE.md` (or team-standard equivalent), short always-on text vs deep playbook, and a one-line note on enterprise Copilot overrides where relevant

## 2. Cursor skill (thin adapter)

- [x] 2.1 Create directory `.cursor/skills/openspec-spec-driven/`
- [x] 2.2 Add `SKILL.md` with YAML frontmatter (`name`, `description`) matching existing OpenSpec skills in this repo; body MUST link to `docs/agents/openspec-spec-driven.md` as the source of truth and MUST NOT omit the CLI gate and dependency-order rules entirely (summarize or quote briefly, but playbook holds depth)

## 3. Copilot and Claude (optional stubs)

- [x] 3.1 Optionally add minimal `.github/copilot-instructions.md` and/or root `CLAUDE.md` that only point to `docs/agents/openspec-spec-driven.md` (skip if the team prefers documentation-only)

## 4. Verification

- [x] 4.1 Cross-check `docs/agents/openspec-spec-driven.md` and `.cursor/skills/openspec-spec-driven/SKILL.md` against `openspec/changes/openspec-spec-driven-agent-skill/specs/agent-openspec-spec-driven/spec.md` and adjust until every SHALL is operationalized
- [x] 4.2 Run `openspec instructions apply --change "openspec-spec-driven-agent-skill" --json` and confirm the apply flow is not blocked by missing artifacts
