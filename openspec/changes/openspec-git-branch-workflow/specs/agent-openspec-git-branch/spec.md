## ADDED Requirements

### Requirement: Topic branch name matches OpenSpec change name

The workflow SHALL use a single kebab-case identifier `<name>` for both the Git topic branch and the OpenSpec change directory `openspec/changes/<name>/`. The agent SHALL NOT use a different branch name for the same change unless the user explicitly overrides and renames both consistently.

#### Scenario: Starting a new OpenSpec change

- **WHEN** the agent picks `<name>` for `openspec new change "<name>"`
- **THEN** the agent creates or switches to a local Git branch exactly named `<name>` before running the command

### Requirement: Topic branch exists before OpenSpec scaffold

The agent SHALL create or switch to the topic branch **before** running `openspec new change "<name>"` or authoring files under `openspec/changes/<name>/`.

#### Scenario: Agent scaffolds a change

- **WHEN** the agent is about to run `openspec new change "<name>"`
- **THEN** `git branch --show-current` (or equivalent) reports `<name>` first

### Requirement: All change-scoped edits occur on the topic branch

The agent SHALL apply every repository edit tied to that OpenSpec change—including files under `openspec/changes/<name>/` and application source—only while the current branch is `<name>`.

#### Scenario: Agent edits change artifacts

- **WHEN** the agent edits `openspec/changes/<name>/proposal.md` or other artifacts for that change
- **THEN** the current branch is `<name>`

#### Scenario: Agent implements tasks for the change

- **WHEN** the agent edits application code for work tracked under `openspec/changes/<name>/tasks.md`
- **THEN** the current branch is `<name>`

### Requirement: Branch verification before substantive edits

Before the first substantive write for `<name>` after switching branches, the agent SHALL verify the current branch equals `<name>` and pause to ask the user if verification fails.

#### Scenario: Wrong branch detected

- **WHEN** the current branch is not `<name>` and the agent intends to edit change-scoped paths
- **THEN** the agent stops and prompts the user to switch branches before continuing

### Requirement: Skill documents safe base-branch sync

The skill or playbook SHALL instruct the agent to update the default integration branch (e.g. `git checkout main && git pull`) before creating `<name>`, unless the user directs otherwise, and SHALL warn when the working tree has unrelated uncommitted changes instead of silently stashing.

#### Scenario: User has unrelated local changes

- **WHEN** `git status` shows modified files outside the intended change scope and the user has not asked to discard or stash them
- **THEN** the agent pauses and asks how to proceed before creating the topic branch
