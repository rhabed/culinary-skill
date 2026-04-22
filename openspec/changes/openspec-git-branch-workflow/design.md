## Context

This repository already documents OpenSpec spec-driven development in `docs/agents/openspec-spec-driven.md` and Cursor skills under `.cursor/skills/openspec-*`. None of those artifacts currently **mandate** a Git topic branch whose name matches the OpenSpec change before work begins. Agents therefore routinely run `openspec new change` or edit files while still on `main`, which blurs review boundaries and complicates rollback.

## Goals / Non-Goals

**Goals:**

- Define a **strict ordering**: resolve the OpenSpec **change name** (kebab-case) → **create or switch** to a Git branch with the **identical** name → only then run `openspec new change "<name>"` and subsequent SDD/implementation edits so **all** tracked files for that change (including `openspec/changes/<name>/`) exist only on that branch’s commits.
- Ship a **Cursor skill** plus **playbook updates** so the rule is discoverable and composes with `openspec-spec-driven` and `openspec-propose` / `openspec-apply-change`.
- Keep commands **portable** (`git` CLI) without requiring GitHub-specific APIs for the baseline workflow.

**Non-Goals:**

- Replacing team Git hosting policies, required checks, or protected-branch automation (only document hand-offs).
- Choosing a global branching model (e.g. GitFlow vs trunk) beyond “topic branch per OpenSpec change name.”
- Handling merge/rebase to `main` (normal Git review flow; out of scope except mentioning PR expectation in the skill).

## Decisions

1. **Branch name equals OpenSpec change directory name**  
   *Rationale*: One string is the key for humans, CLI paths, and CI. *Alternatives considered*: prefix `feature/` (optional team convention documented as an extension, not default to avoid mismatch with `openspec/changes/<name>`).

2. **Branch exists before `openspec new change`**  
   *Rationale*: Ensures the scaffold never lands only on `main`. *Alternatives considered*: branch after scaffold (rejected: first commit could still be on `main` if agent forgets).

3. **Verification step before substantive edits**  
   *Rationale*: Agents run `git branch --show-current` (or equivalent) and compare to `<name>` before editing `openspec/changes/<name>/` or product code. Cheap guardrail.

4. **Playbook owns ordering; skill owns Cursor discovery**  
   *Rationale*: Matches the existing split between `docs/agents/openspec-spec-driven.md` and `.cursor/skills/openspec-spec-driven/SKILL.md`. The new git skill links both ways.

5. **Dirty working tree**  
   *Rationale*: Skill instructs to stop and ask the user if there are uncommitted changes unrelated to the current change, rather than stashing automatically (surprising side effects).

## Risks / Trade-offs

- **[Risk] Branch name clashes** with an unrelated existing branch → **Mitigation**: document checking `git branch --list <name>`; if exists, confirm same OpenSpec change or pick a new change name.
- **[Risk] Agents skip Git when sandbox forbids** → **Mitigation**: state that without branch verification the workflow is incomplete; surface pause in skill.
- **[Trade-off] Forks / multi-remote** → Keep examples local-first; advanced remotes left to team docs.

## Migration Plan

1. Land skill + playbook delta + spec deltas under this change; implement via `tasks.md`.
2. Announce in README or team channel that new work should follow branch-first order (optional, not required by this design).
3. No data migration.

## Open Questions

- Whether to standardize on `main` vs `master` as default base in examples (skill will reference “default branch” and suggest `git symbolic-ref refs/remotes/origin/HEAD` or team convention).
