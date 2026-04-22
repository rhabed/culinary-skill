## 1. Stub alignment

- [ ] 1.1 Update root `CLAUDE.md` to use a short numbered list: (1) `docs/agents/openspec-git-branch.md` — branch `<name>` before `openspec new change` / edits under `openspec/changes/<name>/`; (2) `docs/agents/openspec-spec-driven.md` — SDD and apply gates; keep file concise
- [ ] 1.2 Update `.github/copilot-instructions.md` with the **same** ordering and obligations as `CLAUDE.md` (parallel bullets or numbered list; no playbook duplication)

## 2. Verification

- [ ] 2.1 Re-read `openspec/changes/align-claude-copilot-openspec-stubs/specs/agent-openspec-spec-driven/spec.md` and confirm both files satisfy each SHALL
- [ ] 2.2 Run `openspec instructions apply --change "align-claude-copilot-openspec-stubs" --json` and confirm apply is not `blocked`
