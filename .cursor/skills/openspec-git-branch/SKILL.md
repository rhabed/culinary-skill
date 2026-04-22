---
name: openspec-git-branch
description: >-
  Enforces Git topic-branch workflow before OpenSpec: sync default branch, create
  or switch to branch <name> matching the OpenSpec change name, verify current
  branch before any edits under openspec/changes/<name>/ or related code. Use when
  starting new tracked work, before openspec new change, or when the user mentions
  branches, git switch, topic branch, or keeping OpenSpec work off main.
license: MIT
compatibility: Requires git CLI. Pairs with OpenSpec CLI for subsequent steps.
metadata:
  author: openspec
  version: "1.0"
  generatedBy: "1.3.0"
---

# Git branch before OpenSpec (Cursor entry point)

**Canonical playbook (full commands and edge cases):** `docs/agents/openspec-git-branch.md`

## Non-negotiables (summary)

1. **One identifier `<name>`** — kebab-case string shared by the Git topic branch **and** `openspec new change "<name>"` / `openspec/changes/<name>/`.
2. **Branch before scaffold** — run `git switch -c <name>` (or `git switch <name>`) **before** `openspec new change "<name>"`.
3. **Verify before edits** — `git branch --show-current` MUST print `<name>` before modifying `openspec/changes/<name>/` or application files for that change.
4. **Dirty tree** — if `git status` shows unrelated local changes, **pause** and ask the user; do not silently stash.

## After branching

Continue with **`docs/agents/openspec-spec-driven.md`** and `.cursor/skills/openspec-spec-driven/SKILL.md` for OpenSpec SDD and apply/archive flows.
