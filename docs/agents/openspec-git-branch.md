# Git topic branch before OpenSpec (agent playbook)

Use this document **before** running `openspec new change` or editing `openspec/changes/<name>/` for **new tracked work**. It pairs with **`docs/agents/openspec-spec-driven.md`**: branch discipline comes **first**, then OpenSpec SDD and implementation—all on the **same** branch name as the change.

## Rule in one sentence

Pick a kebab-case **`<name>`** once; use it for **both** the Git topic branch and the OpenSpec change directory `openspec/changes/<name>/`, and **never** author change-scoped files unless `git branch --show-current` prints `<name>`.

## Prerequisites

- **Git** available in the shell (`git --version`).
- A clean-enough story for your **default integration branch** (commonly `main`; your team may use another name—substitute below).

## Standard sequence (new change)

1. **Sync the default branch**

   ```bash
   git switch main   # or your team's default branch name
   git pull --ff-only
   ```

2. **Choose `<name>`** (kebab-case). It will be both the **branch name** and the argument to `openspec new change "<name>"`.

3. **Handle a dirty working tree**

   - Run `git status`.
   - If there are **uncommitted changes not part of this change**, **stop** and ask the user whether to stash, commit elsewhere, or discard. Do **not** silently stash.

4. **Create or switch to the topic branch**

   ```bash
   git switch -c <name>     # first time
   # or, if the branch already exists locally:
   git switch <name>
   ```

5. **Verify**

   ```bash
   git branch --show-current
   ```

   The output **MUST** exactly equal `<name>` before you touch OpenSpec files for that change.

6. **Scaffold OpenSpec on this branch**

   ```bash
   openspec new change "<name>"
   ```

7. **Continue SDD** per `docs/agents/openspec-spec-driven.md` (`proposal` → `design` / `specs` → `tasks` → apply). **All** edits under `openspec/changes/<name>/` and **all** application code for this change **MUST** be committed on branch `<name>`.

## Ongoing work on an existing change

- If `openspec/changes/<name>/` already exists, run `git switch <name>` (creating the branch from the updated default branch if needed) **before** further edits.
- If a **different** local branch name was used by mistake, **stop** and align with the user (rename branch or change name)—do not diverge branch name from `<name>` without explicit agreement.

## Wrong-branch guard

Before the **first substantive edit** in a session for change `<name>`:

```bash
git branch --show-current
```

If the result is not `<name>`, **do not edit** `openspec/changes/<name>/` or related product paths; prompt to switch branches first.

## Branch name clashes

If `git switch -c <name>` fails because the branch exists:

- If it tracks **this same** OpenSpec change, use `git switch <name>` and continue.
- If it is **unrelated**, pick a new `<name>` **or** retire the old branch with user guidance—never reuse a mismatched pair.

## Relationship to OpenSpec

- **This doc**: Git constraints and ordering **before** and **during** a change.
- **`docs/agents/openspec-spec-driven.md`**: Artifact graph, CLI commands, spec format, apply/archive—**after** you are on branch `<name>`.

Cursor: **`.cursor/skills/openspec-git-branch/SKILL.md`** is the in-IDE entry point; it points here for full detail.
